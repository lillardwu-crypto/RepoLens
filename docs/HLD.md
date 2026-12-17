# RepoLens 高层设计文档（HLD）

**版本：** v0.2 正式设计基线\
**架构风格：** 模块化单体起步 + 异步 Worker\
**核心基础设施：** PostgreSQL、Redis、RabbitMQ、对象存储（按需）\
**首版模型：** OpenAI API

## 1. 架构目标与约束

### 1.1 目标

-   可扩展：支持后续多语言、多模型、多分析器和图数据库投影。
-   高可靠：任务可恢复、消息可重投、产物幂等、分析结果版本隔离。
-   高准确：静态事实优先，AI 推断必须有来源和置信边界。
-   成本可控：每次 Analysis Run 的 AI 费用硬上限 USD 3。
-   易交付：第一版由小团队开发，避免过早拆分微服务。

### 1.2 已确认产品约束

-   首版仅分析 GitHub Public Repository。
-   首发语言 Java。
-   Chrome Extension + Web Dashboard。
-   不要求用户注册；匿名 Workspace 支持双端配对。
-   仓库读取采用 Hybrid。
-   云端统一调用 OpenAI API，但通过 Provider/Model Adapter
    预留多模型能力。
-   知识图谱初期保存在 PostgreSQL 关系表。

## 2. 系统上下文

``` mermaid
flowchart LR
    U[开发者] --> CE[Chrome Extension]
    U --> WD[Web Dashboard]
    CE --> API[RepoLens Backend API]
    WD --> API
    API --> GH[GitHub Public API / Git Transport]
    API --> PG[(PostgreSQL)]
    API --> R[(Redis)]
    API --> MQ[(RabbitMQ)]
    MQ --> W[Analysis Workers]
    W --> GH
    W --> PG
    W --> OBJ[(Object Storage)]
    W --> AI[AI Gateway]
    AI --> OAI[OpenAI API]
    API --> PG
```

## 3. 逻辑架构

系统按职责划分为以下层次：

### 3.1 Client Layer

**Chrome Extension** - 识别当前 GitHub 仓库 URL。 -
展示分析入口、任务状态和轻量结果。 - 将用户交互转发给后端 API。 - 不保存
OpenAI API Key，不直接调用模型。

**Web Dashboard** -
展示完整仓库总览、架构图、调用图、文件树和详情面板。 -
支持图谱筛选、展开、搜索、源码定位和问答。 - 与 Chrome Extension
通过匿名 Workspace 配对同步。

### 3.2 API Layer

职责： - 匿名 Workspace 会话验证与配对。 - 仓库 URL 规范化和访问校验。 -
创建 Analysis Run、预算账户和任务。 - 查询分析进度及已发布产物。 -
提供图谱、符号、文件和对话 API。 - 实施限流、配额、输入校验和审计。

首版可采用 Spring Boot 模块化单体，不按业务域拆成多个独立服务。

### 3.3 Orchestration Layer

职责： - 管理 Analysis Run 生命周期。 - 根据阶段依赖生成任务 DAG。 -
通过 Outbox 发布任务事件。 - 管理重试、超时、租约和任务恢复。 -
维护阶段进度与最终发布门禁。

### 3.4 Repository Ingestion

采用 Hybrid： 1. GitHub API 获取仓库元数据、分支/Commit 和文件信息。 2.
对适合 API 获取的文件使用 Contents/Git Trees API。 3.
当文件数量、内容获取效率或 API 限流不适合时，使用受控浅克隆/归档下载。
4. 所有输入固定到同一个 Commit SHA。 5. 记录纳入/排除策略、Blob
SHA、内容 Hash 和获取状态。

不得执行仓库中的构建脚本、插件或代码。下载和解压过程必须限制文件数量、总字节数、路径穿越、压缩炸弹和符号链接风险。

### 3.5 Static Analysis Engine

首版 Java 分析： - 使用 JavaParser 或 Eclipse JDT 作为 AST
基础设施；最终选型通过 Spike 验证。 -
解析包、类、接口、枚举、记录、方法、字段、注解和源码位置。 - 对
Maven/Gradle 项目提取依赖声明；不执行构建。 -
基于符号解析和规则识别调用、继承、实现、注入及常见 Spring 结构。 -
无法解析的引用写入 unresolved 记录，不能推断成确定关系。

### 3.6 Knowledge Graph Builder

-   将静态符号映射为图节点。
-   将依赖、调用、包含、注入、发布/订阅等关系映射为图边。
-   每条边关联一种或多种 Evidence。
-   AI 生成的语义关系与静态确认关系分开标记。
-   PostgreSQL 为首版事实存储；未来可将图谱投影到 Neo4j 等图数据库。

### 3.7 AI Gateway

统一封装模型调用： - Provider Adapter：首版 OpenAI。 - Model
Router：按任务类型选择模型，首版配置为单模型或少量模型。 - Prompt
Registry：Prompt 版本化。 - Structured Output Validator：校验 JSON
Schema。 - Budget Guard：每次调用前预算预留。 - Usage Meter：记录
Token、模型、价格版本和实际费用。 - Cache：以输入 Hash、上下文
Hash、Prompt 版本、模型和参数生成缓存键。

AI 不负责确定 AST
事实；其主要任务是解释职责、概括模块、提炼业务流程、生成上手指南和回答问题。

## 4. 分析流水线

``` mermaid
flowchart TD
    A[创建 Analysis Run] --> B[固定 Commit Snapshot]
    B --> C[获取文件清单与源码]
    C --> D[静态解析 Java]
    D --> E[生成 Symbols 与 Relations]
    E --> F[构建 Knowledge Graph]
    F --> G[生成 AI 分析任务]
    G --> H[预算检查与 AI 调用]
    H --> I[结构校验与证据绑定]
    I --> J[全局一致性校验]
    J --> K{校验通过?}
    K -->|是| L[发布 Analysis Run]
    K -->|否| M[标记失败/部分完成]
```

内部允许分批和并行，但用户体验上是一轮全仓库分析。每个阶段均有独立状态、计数和错误摘要。

## 5. 核心组件与职责边界

  组件                    主要职责                       不负责
  ----------------------- ------------------------------ --------------
  Repository Service      仓库身份、Commit、文件清单     AI 解释
  Snapshot Service        固定不可变源码输入             分析结果
  Analysis Orchestrator   DAG、阶段、重试、发布          解析源码
  Java Analyzer           AST、符号、静态关系            自然语言总结
  Graph Builder           节点、边、证据                 模型调用
  AI Gateway              模型路由、Prompt、预算、用量   决定静态事实
  Query Service           搜索、图谱和上下文组装         修改分析结果
  Conversation Service    对话及引用                     改写知识图谱

## 6. 数据与存储架构

### PostgreSQL

保存： - Workspace、Session、Pairing。 - Repository、Snapshot、Source
File 元数据。 - Analysis Run、Stage、Task、Attempt。 - Code
Symbol、Symbol Relation、Unresolved Reference。 - Graph Node、Graph
Edge、Evidence。 - AI Artifact、Prompt/Model/Price 版本引用。 -
Budget、Reservation、Usage。 - Conversation、Message、Citation。

### Redis

用于： - 短期缓存和限流计数。 - Worker 协调的辅助状态。 -
高频查询缓存。 - 不作为任务或分析结果的唯一持久化来源。

### RabbitMQ

用于： - 异步分析任务分发。 - Outbox 事件投递。 - 重试队列和死信队列。 -
消息至少一次投递，消费者必须幂等。

### Object Storage（按需）

保存： - 临时源码快照或压缩归档。 - 大型中间产物。 - 导出文件。
数据库只保存对象 Key、Hash、大小和生命周期信息。

## 7. 可靠性设计

-   PostgreSQL 为任务和分析状态的持久化事实来源。
-   任务创建和 Outbox Event 在同一事务提交。
-   Worker 使用租约/心跳；租约过期可重新领取。
-   每个任务有 Idempotency Key，结果写入有唯一约束。
-   每次执行写入 Task Attempt，不覆盖历史执行记录。
-   失败采用指数退避和最大重试次数；不可恢复错误进入 DLQ。
-   Analysis Run 通过全局校验后原子发布，前端只读取已发布结果。
-   AI 请求超时且费用未知时保留预算风险预留，避免超支。

## 8. 安全边界

-   首版只允许公共仓库 URL；拒绝 localhost、私网 IP、非 GitHub
    域名和重定向到内部地址，防止 SSRF。
-   不执行仓库代码，不运行 Maven/Gradle 生命周期。
-   限制压缩包路径、大小、文件数、递归深度和符号链接。
-   仓库内容和 README 视为不可信数据，AI Prompt 中明确隔离引用内容。
-   匿名 Workspace 使用随机凭证、短期会话和速率限制。
-   API Key 仅在服务端密钥管理设施中。
-   日志不输出访问凭证、完整敏感源码或模型密钥。

## 9. 部署视图

首版建议： - Backend API：Spring Boot。 -
Worker：同一代码库独立进程/容器部署。 - PostgreSQL：托管 PostgreSQL。 -
Redis：托管 Redis。 - RabbitMQ：托管消息队列或单独容器。 -
Frontend：Chrome Extension + 静态 Web Dashboard。 - AI：OpenAI API。 -
对象存储：按仓库规模和数据保留需求启用。

初期采用模块化单体 + 独立
Worker，不急于拆微服务。模块边界和事件契约先稳定，达到吞吐或团队规模瓶颈后再拆分。

## 10. 架构演进路径

  阶段    演进
  ------- --------------------------------------------------
  MVP     Java、OpenAI、PostgreSQL 图谱、单体 API + Worker
  v0.x    增量分析、更多 Java 框架规则、缓存优化
  v1.x    Python/Go/TypeScript Analyzer 插件、多模型路由
  v1.x+   pgvector 检索、跨版本影响分析、图查询优化
  v2.x    图数据库投影、企业账号/私有仓库、团队权限

## 11. 关键架构决策（ADR 摘要）

1.  **一次全仓库分析，内部异步分片：**
    保证用户上手效率，同时控制单任务资源峰值。
2.  **Snapshot 与 Analysis Run 分离：** 同一 Commit
    可用不同分析器、Prompt 或模型重复分析。
3.  **静态事实与 AI 推断分离：** 防止模型幻觉污染代码事实。
4.  **PostgreSQL 先行：** 降低 MVP 运维复杂度，保留图数据库投影路径。
5.  **预算预留与结算：** 并发模型调用时仍保证 USD 3 硬上限。
6.  **不执行仓库代码：** 降低不可信代码执行和供应链风险。
