# RepoLens 低层设计文档（LLD）

**版本：** v0.2 正式设计基线\
**技术方向：** Java 21 + Spring Boot 3.x\
**数据层：** PostgreSQL + Flyway\
**异步：** RabbitMQ\
**缓存：** Redis\
**AI：** OpenAI API Adapter

## 1. 目的与范围

本文将 HLD
中的模块边界细化为可实现的后端模块、接口、任务流程、状态机、错误处理和关键算法。首版目标是可交付的模块化单体
API + 独立 Worker，而不是一开始拆成大量微服务。

## 2. 推荐代码结构

``` text
repolens/
├── apps/
│   ├── api/
│   └── worker/
├── modules/
│   ├── workspace/
│   ├── repository/
│   ├── snapshot/
│   ├── analysis/
│   ├── ingestion/
│   ├── java-analyzer/
│   ├── graph/
│   ├── ai/
│   ├── budget/
│   ├── conversation/
│   └── query/
├── infrastructure/
│   ├── persistence/
│   ├── messaging/
│   ├── cache/
│   ├── github/
│   └── observability/
├── contracts/
│   ├── events/
│   └── schemas/
└── docs/
```

每个模块采用 `api / application / domain / infrastructure`
分层。模块间优先通过应用服务接口或领域事件交互，禁止跨模块直接修改对方
Repository。

## 3. 核心领域对象

### Workspace

-   `WorkspaceId`
-   `WorkspaceStatus`
-   `InstallationIdentityHash`
-   `createdAt / lastActiveAt / expiresAt`

### Repository

-   `RepositoryId`
-   `WorkspaceId`
-   `provider / owner / name / canonicalUrl`
-   `defaultBranch`

### RepositorySnapshot

-   `SnapshotId`
-   `RepositoryId`
-   `commitSha / treeSha`
-   `manifestHash`
-   `totalFiles / totalBytes`
-   `ingestionStatus`

Snapshot 一经完成不可变。若目标 Commit 不同，必须创建新 Snapshot。

### AnalysisRun

-   `AnalysisRunId`
-   `SnapshotId`
-   `runNumber`
-   `parserVersion / analyzerConfigVersion`
-   `promptBundleVersion / modelConfigVersion / schemaVersion`
-   `overallStatus / staticStatus / aiStatus / validationStatus`

AnalysisRun 是一次分析配置和产物的边界。一个 Snapshot 可关联多个
AnalysisRun。

### AnalysisTask

-   `TaskId`
-   `AnalysisRunId`
-   `taskType / stageType / target`
-   `idempotencyKey / inputHash`
-   `status / retryCount / maxRetries`

### CodeSymbol / GraphNode / GraphEdge

所有代码符号、图节点、图边均属于一个 AnalysisRun。GraphEdge 必须关联
Evidence；静态关系与 AI 推断关系通过 evidence/provenance 类型区分。

## 4. 分析状态机

### 4.1 Analysis Run 状态

``` text
CREATED
  -> INGESTING
  -> STATIC_ANALYZING
  -> GRAPH_BUILDING
  -> AI_ANALYZING
  -> VALIDATING
  -> PUBLISHED

任意阶段 -> PARTIAL（达到可发布的降级标准）
任意阶段 -> FAILED（不可恢复或超过策略阈值）
```

建议状态定义： - `CREATED`：Run 已创建，尚未执行。 -
`RUNNING`：至少一个阶段执行中；具体阶段由 stage 状态表示。 -
`PARTIAL`：有明确失败/跳过项，但满足降级发布规则。 -
`SUCCEEDED`：所有必需阶段通过。 - `FAILED`：无法产生可信可用结果。 -
`CANCELLED`：用户或系统取消。

不要仅靠单一 overall status 推导所有细节；阶段状态和计数单独存储。

### 4.2 Stage 状态

`PENDING -> RUNNING -> SUCCEEDED | PARTIAL | FAILED | SKIPPED`

### 4.3 Task 状态

`PENDING -> QUEUED -> RUNNING -> SUCCEEDED | RETRY_WAIT | FAILED | CANCELLED`

任务必须通过数据库条件更新或租约机制领取，避免多个 Worker
同时成功领取同一任务。

## 5. 全仓库分析编排

### 5.1 创建分析

1.  校验 Workspace Session。
2.  规范化 GitHub URL，确认仓库为 public。
3.  解析目标 Commit SHA。
4.  创建或复用 Repository。
5.  创建或复用 RepositorySnapshot。
6.  创建 AnalysisRun 和 BudgetAccount（USD 3）。
7.  创建 INGESTION 阶段任务及 Outbox Event。
8.  返回 `analysisRunId` 和状态查询地址。

### 5.2 获取仓库

-   优先通过 GitHub API 获取 metadata、tree 和文件内容。
-   对 API 不适合的仓库使用浅克隆或归档下载回退。
-   所有请求固定到 commit SHA，不能在分析过程中跟随分支移动。
-   文件路径必须规范化；拒绝绝对路径、`..` 路径穿越和危险符号链接。
-   设置最大仓库字节数、文件数、单文件大小和下载超时。
-   记录每个文件的 inclusion status、reason、blob SHA 和 content hash。

### 5.3 静态解析

-   按文件类型和扩展名路由 Java Analyzer。
-   使用 JavaParser 或 Eclipse JDT；先做技术 Spike
    比较解析能力、符号解析和许可证/部署成本。
-   AST 解析与符号解析分离：语法树可解析不代表所有调用目标都能解析。
-   解析器输出统一中间模型（IR），避免上层直接依赖某个 AST 库类型。
-   每个符号记录文件、起止行列、限定名、签名、修饰符和内容 Hash。
-   解析失败记录错误分类，不丢弃文件状态。

### 5.4 图谱构建

-   CodeSymbol 映射为 GraphNode。
-   静态调用、继承、实现、注入、包含等映射为 GraphEdge。
-   同一条 Edge 可由多条 Evidence 支持。
-   动态分派、反射、Spring 容器解析不完整时使用 `PARTIAL` 或
    `UNRESOLVED`。
-   不允许用 AI 猜测补齐静态调用边并标记为已验证。

### 5.5 AI 分析

推荐分层： 1. Repository Summary：仓库用途、技术栈、启动入口和主要模块。
2. Module Summary：模块职责、边界、依赖和关键流程。 3. Class
Summary：类职责、协作对象和重要注解。 4. Method
Explanation：关键方法的输入、输出、副作用、调用关系和异常路径。 5.
Workflow Synthesis：基于已有静态关系和证据归纳业务流程。

AI
输入应采用最小必要上下文：符号元数据、代码片段、调用邻居、相关配置和已验证证据。禁止无差别将整个仓库重复塞入每个
Prompt。

每个输出要求： - JSON Schema 版本。 - 明确的结论类型（FACT / INFERENCE /
UNKNOWN）。 - 引用文件和行号。 - 不确定性说明。 -
不得输出未被上下文支持的符号 ID。

## 6. 预算控制实现

### 6.1 预算约束

每个 AnalysisRun 的 AI 成本上限为 USD
3。所有模型请求必须先预留预算，再调用供应商。

### 6.2 预留算法

在事务中： 1. `SELECT ... FOR UPDATE` 锁定 BudgetAccount。 2. 计算
`settled_amount + reserved_amount + estimated_cost`。 3. 若超过
`budget_limit`，拒绝调用并标记预算不足。 4. 插入唯一 idempotency key 的
BudgetReservation。 5. 增加 reserved_amount。 6. 提交事务后才调用模型。

调用结束后： - 成功且有 usage：按固定 pricing version
计算实际成本，reservation 结算，释放差额。 - 明确未发送请求：释放
reservation。 - 超时且供应商是否接收请求未知：标记
UNKNOWN，保留风险额度并进入对账/超时策略。 -
结算必须幂等，重复回调不能重复计费。

### 6.3 成本公式

`cost = input_tokens / 1,000,000 * input_price + output_tokens / 1,000,000 * output_price + cached_input_tokens / 1,000,000 * cached_input_price`

价格使用请求发生时的不可变 pricing
version。具体价格从供应商官方价格配置同步，不写死在业务代码中。

## 7. 幂等、重试与并发

-   Task 创建时生成稳定 `idempotencyKey`。
-   同一 AnalysisRun 内该 Key 唯一。
-   Worker 领取任务使用数据库原子更新或 `FOR UPDATE SKIP LOCKED`。
-   每次执行创建 TaskAttempt，记录 worker、开始结束时间和错误。
-   可重试错误采用指数退避并加入随机抖动。
-   不可重试错误直接 FAILED。
-   超过最大重试次数进入 DLQ，等待人工或策略处理。
-   写入产物时使用唯一约束和 upsert/insert-on-conflict 策略。
-   任务状态完成与产物写入应在同一事务内提交。

## 8. Outbox 与消息契约

### Outbox

任务记录与 Outbox Event 必须同一数据库事务写入。Publisher
定期扫描未发布事件，发送 RabbitMQ
后标记已发布。发送成功但标记失败可能导致重复消息，因此消费者必须幂等。

### 示例事件

``` json
{
  "eventId": "uuid",
  "eventType": "analysis.task.requested",
  "occurredAt": "2026-01-01T00:00:00Z",
  "analysisRunId": "uuid",
  "taskId": "uuid",
  "taskType": "JAVA_PARSE_FILE",
  "schemaVersion": "1"
}
```

事件只携带标识和必要路由信息；Worker
从数据库读取可信任务输入，不把完整源码塞进消息队列。

## 9. API 设计草案

统一前缀：`/api/v1`

### Workspace

-   `POST /workspaces/anonymous`：创建匿名 Workspace。
-   `POST /workspaces/pairing`：创建双端配对码。
-   `POST /workspaces/pairing/consume`：消费配对码。
-   `DELETE /workspaces/sessions/current`：撤销当前会话。

### Repository / Analysis

-   `POST /analyses`：创建全仓库分析。
-   `GET /analyses/{analysisRunId}`：查询分析状态。
-   `GET /analyses/{analysisRunId}/progress`：查询阶段进度。
-   `POST /analyses/{analysisRunId}/retry`：按策略重试失败任务。
-   `GET /repositories/{repositoryId}/analyses`：列出历史分析。

### Code Intelligence

-   `GET /analyses/{id}/files`：文件树。
-   `GET /analyses/{id}/symbols`：符号搜索。
-   `GET /analyses/{id}/symbols/{symbolId}`：符号详情。
-   `GET /analyses/{id}/symbols/{symbolId}/relations`：调用方/被调用方和其他关系。

### Graph

-   `GET /analyses/{id}/graph`：按节点类型、层级和范围查询图谱。
-   `GET /analyses/{id}/graph/nodes/{nodeId}`：节点详情。
-   `GET /analyses/{id}/graph/edges/{edgeId}`：关系及 Evidence。

### AI / Conversation

-   `POST /analyses/{id}/questions`：仓库级问答。
-   `POST /analyses/{id}/symbols/{symbolId}/questions`：对象级问答。
-   `GET /conversations/{id}`：获取对话。
-   `GET /conversations/{id}/messages`：获取消息和引用。

所有读接口必须验证 Workspace 对目标 Repository/AnalysisRun
的访问权；未发布 Run 的正式结果不可通过公共查询接口读取。

## 10. 错误处理

统一错误结构：

``` json
{
  "code": "ANALYSIS_BUDGET_EXHAUSTED",
  "message": "本次分析的 AI 预算已用完。",
  "requestId": "uuid",
  "retryable": false
}
```

建议错误码： - `REPOSITORY_NOT_FOUND` - `REPOSITORY_NOT_PUBLIC` -
`GITHUB_RATE_LIMITED` - `SNAPSHOT_FETCH_FAILED` -
`REPOSITORY_LIMIT_EXCEEDED` - `JAVA_PARSE_FAILED` -
`ANALYSIS_TASK_TIMEOUT` - `ANALYSIS_BUDGET_EXHAUSTED` -
`AI_PROVIDER_UNAVAILABLE` - `AI_OUTPUT_SCHEMA_INVALID` -
`GRAPH_VALIDATION_FAILED` - `WORKSPACE_SESSION_INVALID`

## 11. 全局校验与发布门禁

发布前至少检查： 1. 每个纳入文件有处理状态。 2. 符号的文件引用属于当前
Snapshot。 3. 行号范围合法，且对应内容 Hash。 4. GraphNode 和 GraphEdge
均属于当前 AnalysisRun。 5. Edge 的起点、终点和 Evidence 引用完整。 6.
AI Artifact 的 Prompt/Model/Input Hash 均存在。 7. AI
引用的符号和行号真实存在。 8. 预算账本无负数、无超限。 9. Stage 统计与
Task 统计一致。

通过后在事务中设置 `published_at`
和最终状态。失败时保留诊断信息，不发布不完整的正式结果。

## 12. 可观测性

必须记录： -
`workspaceId / repositoryId / snapshotId / analysisRunId / taskId / attemptId` -
各阶段耗时、文件数、符号数、关系数、失败数。 - GitHub API
请求次数、限流和回退情况。 - AI
provider/model、Token、成本、缓存命中率和请求 ID。 - Worker
租约、重试次数、DLQ 数量。

日志避免记录完整源码、密钥、匿名凭证和不必要的用户内容。

## 13. 首版技术验证（Spike）

正式大规模编码前，完成以下小型验证： 1. JavaParser 与 Eclipse JDT 对真实
Spring Boot 仓库的解析和符号解析对比。 2. GitHub Tree API
与浅克隆在中大型仓库的耗时、限流和文件完整性对比。 3. OpenAI Structured
Outputs 的 Schema 能力、成本和超时行为验证。 4. PostgreSQL
图谱查询在预估节点/边规模下的性能验证。 5. RabbitMQ 重投、Worker 崩溃和
Outbox 重复投递测试。 6. USD 3 预算在并发 AI 请求下的原子性测试。

## 14. 实施顺序

1.  Workspace、Repository、Snapshot 和 Flyway Schema。
2.  GitHub Public Repository ingestion。
3.  AnalysisRun、Task、Outbox、Worker。
4.  Java AST 与统一 Symbol IR。
5.  静态关系和 Evidence。
6.  PostgreSQL Knowledge Graph。
7.  AI Gateway、Prompt Registry、Budget Ledger。
8.  全局校验和发布。
9.  查询 API、Conversation API。
10. Chrome Extension 与 Web Dashboard 联调。
