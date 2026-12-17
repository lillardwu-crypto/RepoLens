# RepoLens 数据模型设计文档（DATA_MODEL）

**版本：** v0.2 正式设计基线\
**数据库：** PostgreSQL\
**向量扩展：** pgvector（按需启用）\
**图谱存储：** PostgreSQL 关系表\
**首发语言：** Java

## 1. 设计目标

数据模型必须同时满足：

1.  **可扩展性：** 支持未来增加
    Python、Go、TypeScript、多模型、多分析器及图数据库投影。
2.  **高可靠性：** 支持任务持久化、Worker
    恢复、消息重复投递、幂等写入、版本隔离和事务发布。
3.  **准确性：** 每个符号、关系和 AI 解释都能追溯到
    Commit、文件、行号及证据；静态事实与 AI 推断分离。
4.  **成本可控：** 单次 Analysis Run 的 AI 预算不超过 USD
    3，支持预留、结算、缓存和对账。

## 2. 核心设计原则

### 2.1 分层模型

  数据域              职责
  ------------------- ------------------------------------
  Workspace           匿名身份、会话和双端配对
  Repository          GitHub 仓库身份和元数据
  Snapshot            不可变 Git 代码快照
  Analysis            分析执行、阶段、任务和尝试
  Code Intelligence   文件、类、方法、符号及静态关系
  Knowledge Graph     图节点、图边及关系证据
  AI Intelligence     AI 解释、总结、流程、模型和 Prompt
  Usage & Budget      预算账户、预留、Token 和费用
  Conversation        对话、消息及源码引用

### 2.2 版本隔离

Repository 表示逻辑仓库；Snapshot 表示固定 Commit
的不可变代码输入；Analysis Run 表示基于该 Snapshot
和特定分析配置的一次分析执行；Artifact 表示本次分析生成的产物。

同一个 Commit 可以因为 Parser、Analyzer、Prompt、Model 或 Schema
版本变化而拥有多次 Analysis Run。不能把 Git Commit 与 AI
分析版本合并为同一概念。

### 2.3 不可变原则

Snapshot、已发布 Analysis Run、正式分析产物、已结算 Usage
和模型价格版本原则上不可原地修改。需要更新时创建新版本或新执行记录。任务状态、预算预留和运行日志属于可更新的运行时数据。

### 2.4 证据优先

每个关键结论都应能回答：来自哪个仓库、哪个
Commit、哪次分析、哪个文件、哪段代码、由哪个分析器或模型生成、是否经过校验、属于事实还是推断。

## 3. ER 关系概览

``` mermaid
erDiagram
    WORKSPACE ||--o{ WORKSPACE_SESSION : owns
    WORKSPACE ||--o{ PAIRING_SESSION : creates
    WORKSPACE ||--o{ REPOSITORY : owns
    REPOSITORY ||--o{ REPOSITORY_SNAPSHOT : contains
    REPOSITORY_SNAPSHOT ||--o{ SOURCE_FILE : contains
    REPOSITORY_SNAPSHOT ||--o{ ANALYSIS_RUN : analyzed_by
    ANALYSIS_RUN ||--o{ ANALYSIS_STAGE : contains
    ANALYSIS_RUN ||--o{ ANALYSIS_TASK : schedules
    ANALYSIS_TASK ||--o{ TASK_ATTEMPT : attempts
    ANALYSIS_RUN ||--o{ CODE_SYMBOL : produces
    SOURCE_FILE ||--o{ CODE_SYMBOL : defines
    CODE_SYMBOL ||--o{ SYMBOL_RELATION : participates
    ANALYSIS_RUN ||--o{ GRAPH_NODE : produces
    ANALYSIS_RUN ||--o{ GRAPH_EDGE : produces
    GRAPH_EDGE ||--o{ GRAPH_EDGE_EVIDENCE : supported_by
    ANALYSIS_RUN ||--|| BUDGET_ACCOUNT : owns
    BUDGET_ACCOUNT ||--o{ BUDGET_RESERVATION : reserves
    BUDGET_RESERVATION ||--o{ USAGE_RECORD : settles
    WORKSPACE ||--o{ CONVERSATION : owns
    CONVERSATION ||--o{ CHAT_MESSAGE : contains
    CHAT_MESSAGE ||--o{ MESSAGE_CITATION : cites
```

## 4. 命名与类型规范

-   表名、字段名统一使用小写蛇形命名。
-   主键统一 UUID；建议使用 UUIDv7。
-   时间统一 `TIMESTAMPTZ`，数据库按 UTC 处理。
-   金额使用 `NUMERIC`，禁止使用浮点数。
-   Token 和字节数使用 `BIGINT`。
-   行号使用 `INTEGER`。
-   核心关系使用外键；JSONB 仅用于扩展属性和结构化模型输出。
-   UUID、Commit SHA、Content Hash、Idempotency Key
    是不同概念，不可互相替代。

## 5. Workspace 数据域

### 5.1 anonymous_workspaces

  字段                   类型          约束       说明
  ---------------------- ------------- ---------- --------------------------
  id                     UUID          PK         Workspace ID
  installation_id_hash   BYTEA         UNIQUE     安装身份 Hash
  status                 VARCHAR(20)   NOT NULL   ACTIVE/SUSPENDED/EXPIRED
  created_at             TIMESTAMPTZ   NOT NULL   创建时间
  last_active_at         TIMESTAMPTZ              最近活动
  expires_at             TIMESTAMPTZ              过期时间
  deleted_at             TIMESTAMPTZ              删除时间

安装标识不是认证凭证；认证必须依赖随机生成、可撤销的会话凭证。

### 5.2 workspace_sessions

  字段              类型          说明
  ----------------- ------------- --------------------------------
  id                UUID PK       Session ID
  workspace_id      UUID FK       所属 Workspace
  client_type       VARCHAR(30)   CHROME_EXTENSION/WEB_DASHBOARD
  credential_hash   BYTEA         凭证 Hash
  status            VARCHAR(20)   ACTIVE/REVOKED/EXPIRED
  created_at        TIMESTAMPTZ   创建时间
  expires_at        TIMESTAMPTZ   过期时间
  revoked_at        TIMESTAMPTZ   撤销时间

### 5.3 pairing_sessions

  字段           类型           说明
  -------------- -------------- ----------------------------------
  id             UUID PK        配对 ID
  workspace_id   UUID FK        Workspace
  code_hash      BYTEA UNIQUE   配对码 Hash
  status         VARCHAR(20)    CREATED/CONSUMED/EXPIRED/REVOKED
  created_at     TIMESTAMPTZ    创建时间
  expires_at     TIMESTAMPTZ    过期时间
  consumed_at    TIMESTAMPTZ    消费时间

配对码短期有效、单次使用；消费操作必须事务化，防止并发重复消费。

## 6. Repository 数据域

### 6.1 repositories

  字段             类型           说明
  ---------------- -------------- ----------------
  id               UUID PK        Repository ID
  workspace_id     UUID FK        所属 Workspace
  provider         VARCHAR(30)    首版 GITHUB
  owner            VARCHAR(255)   Owner
  name             VARCHAR(255)   仓库名
  canonical_url    TEXT           标准 URL
  default_branch   VARCHAR(255)   默认分支
  visibility       VARCHAR(20)    首版 PUBLIC
  metadata         JSONB          补充元数据
  created_at       TIMESTAMPTZ    创建时间
  updated_at       TIMESTAMPTZ    更新时间

唯一约束：`(workspace_id, provider, owner, name)`。

### 6.2 repository_snapshots

  字段               类型           说明
  ------------------ -------------- ------------------------------
  id                 UUID PK        Snapshot ID
  repository_id      UUID FK        仓库
  commit_sha         VARCHAR(64)    Git Commit SHA
  tree_sha           VARCHAR(64)    Git Tree SHA
  branch_name        VARCHAR(255)   获取时分支，仅作元数据
  source_type        VARCHAR(30)    GITHUB_API/GIT_CLONE/ARCHIVE
  manifest_hash      VARCHAR(64)    文件清单 Hash
  total_files        INTEGER        文件总数
  eligible_files     INTEGER        纳入文件数
  excluded_files     INTEGER        排除文件数
  total_bytes        BIGINT         文件总大小
  ingestion_status   VARCHAR(30)    获取状态
  created_at         TIMESTAMPTZ    创建时间

唯一约束：`(repository_id, commit_sha)`。Branch 不是 Snapshot 身份。

### 6.3 source_files

  字段               类型          说明
  ------------------ ------------- --------------------------
  id                 UUID PK       File ID
  snapshot_id        UUID FK       Snapshot
  path               TEXT          仓库相对路径
  language           VARCHAR(50)   Java/XML/YAML 等
  file_type          VARCHAR(50)   SOURCE/CONFIG/DOC
  content_hash       VARCHAR(64)   内容 Hash
  blob_sha           VARCHAR(64)   Git Blob SHA（可空）
  size_bytes         BIGINT        大小
  line_count         INTEGER       行数
  encoding           VARCHAR(30)   编码
  inclusion_status   VARCHAR(20)   INCLUDED/EXCLUDED/FAILED
  exclusion_reason   TEXT          排除原因
  object_key         TEXT          对象存储 Key（可空）
  created_at         TIMESTAMPTZ   创建时间

唯一约束：`(snapshot_id, path)`。源码内容可保存在受控临时存储/对象存储；数据库保存元数据和
Hash。

## 7. Analysis 数据域

### 7.1 analysis_runs

  字段                      类型          说明
  ------------------------- ------------- -------------------
  id                        UUID PK       Analysis Run ID
  workspace_id              UUID FK       Workspace
  repository_id             UUID FK       Repository
  snapshot_id               UUID FK       固定 Snapshot
  run_number                INTEGER       仓库内序号
  analysis_type             VARCHAR(30)   FULL/INCREMENTAL
  parser_version            VARCHAR(50)   Parser 版本
  analyzer_config_version   VARCHAR(50)   Analyzer 配置版本
  prompt_bundle_version     VARCHAR(50)   Prompt 版本
  model_config_version      VARCHAR(50)   模型配置版本
  schema_version            VARCHAR(50)   输出 Schema 版本
  overall_status            VARCHAR(40)   总状态
  static_status             VARCHAR(40)   静态分析状态
  ai_status                 VARCHAR(40)   AI 状态
  validation_status         VARCHAR(40)   全局校验状态
  started_at                TIMESTAMPTZ   开始时间
  completed_at              TIMESTAMPTZ   完成时间
  published_at              TIMESTAMPTZ   发布时间
  created_at                TIMESTAMPTZ   创建时间

唯一约束：`(repository_id, run_number)`。

### 7.2 analysis_stages

  字段              类型          说明
  ----------------- ------------- ------------------------------------------
  id                UUID PK       ID
  analysis_run_id   UUID FK       Analysis Run
  stage_type        VARCHAR(40)   INGESTION/STATIC/GRAPH/AI/VALIDATION
  status            VARCHAR(30)   PENDING/RUNNING/SUCCEEDED/PARTIAL/FAILED
  total_items       BIGINT        总数
  completed_items   BIGINT        完成数
  failed_items      BIGINT        失败数
  skipped_items     BIGINT        跳过数
  started_at        TIMESTAMPTZ   开始
  completed_at      TIMESTAMPTZ   结束
  error_summary     TEXT          错误摘要

唯一约束：`(analysis_run_id, stage_type)`。

### 7.3 analysis_tasks

  ----------------------------------------------------------------------------------------------------
  字段                    类型                    说明
  ----------------------- ----------------------- ----------------------------------------------------
  id                      UUID PK                 Task ID

  analysis_run_id         UUID FK                 分析版本

  parent_task_id          UUID FK                 父任务，可空

  stage_type              VARCHAR(40)             阶段

  task_type               VARCHAR(50)             任务类型

  target_type             VARCHAR(40)             FILE/CLASS/METHOD/MODULE

  target_id               UUID                    目标 ID，可空

  idempotency_key         VARCHAR(128)            幂等键

  input_hash              VARCHAR(64)             输入 Hash

  status                  VARCHAR(30)             PENDING/QUEUED/RUNNING/RETRY_WAIT/SUCCEEDED/FAILED

  priority                INTEGER                 优先级

  retry_count             INTEGER                 已重试次数

  max_retries             INTEGER                 最大重试次数

  scheduled_at            TIMESTAMPTZ             计划执行时间

  started_at              TIMESTAMPTZ             开始时间

  completed_at            TIMESTAMPTZ             完成时间

  error_code              VARCHAR(100)            错误码

  error_message           TEXT                    错误信息

  created_at              TIMESTAMPTZ             创建时间
  ----------------------------------------------------------------------------------------------------

唯一约束：`(analysis_run_id, idempotency_key)`。

### 7.4 task_attempts

  字段             类型           说明
  ---------------- -------------- --------------------------
  id               UUID PK        Attempt ID
  task_id          UUID FK        Task
  attempt_number   INTEGER        执行序号
  worker_id        VARCHAR(100)   Worker
  status           VARCHAR(30)    RUNNING/SUCCEEDED/FAILED
  started_at       TIMESTAMPTZ    开始
  finished_at      TIMESTAMPTZ    结束
  duration_ms      BIGINT         耗时
  error_code       VARCHAR(100)   错误码
  error_detail     TEXT           错误详情
  created_at       TIMESTAMPTZ    创建时间

唯一约束：`(task_id, attempt_number)`。

### 7.5 analysis_task_dependencies

  字段                 类型          说明
  -------------------- ------------- -------------------
  id                   UUID PK       ID
  task_id              UUID FK       当前任务
  depends_on_task_id   UUID FK       前置任务
  dependency_type      VARCHAR(30)   REQUIRED/OPTIONAL
  created_at           TIMESTAMPTZ   创建时间

唯一约束：`(task_id, depends_on_task_id)`；应用层需检测循环依赖。

## 8. Code Intelligence 数据域

### 8.1 code_symbols

  字段                类型           说明
  ------------------- -------------- ---------------------------------
  id                  UUID PK        Symbol ID
  analysis_run_id     UUID FK        分析版本
  source_file_id      UUID FK        来源文件
  parent_symbol_id    UUID FK        父级符号，可空
  language            VARCHAR(50)    语言
  symbol_type         VARCHAR(40)    CLASS/METHOD/FIELD/INTERFACE 等
  name                VARCHAR(500)   名称
  qualified_name      TEXT           限定名
  signature           TEXT           签名
  visibility          VARCHAR(30)    可见性
  return_type         TEXT           返回类型
  modifiers           JSONB          修饰符
  annotations         JSONB          注解
  start_line          INTEGER        起始行
  end_line            INTEGER        结束行
  start_column        INTEGER        起始列
  end_column          INTEGER        结束列
  content_hash        VARCHAR(64)    代码片段 Hash
  resolution_status   VARCHAR(30)    解析状态
  created_at          TIMESTAMPTZ    创建时间

建议唯一约束：`(analysis_run_id, source_file_id, qualified_name, signature)`。不同语言的特殊属性放扩展字段，但核心身份和定位字段统一。

### 8.2 symbol_parameters

  字段              类型           说明
  ----------------- -------------- --------------
  id                UUID PK        参数 ID
  symbol_id         UUID FK        方法符号
  parameter_index   INTEGER        参数顺序
  name              VARCHAR(255)   参数名
  type_name         TEXT           参数类型
  annotations       JSONB          注解
  is_varargs        BOOLEAN        是否可变参数

唯一约束：`(symbol_id, parameter_index)`。

### 8.3 symbol_relations

  -------------------------------------------------------------------------------------------------------------------------
  字段                    类型                    说明
  ----------------------- ----------------------- -------------------------------------------------------------------------
  id                      UUID PK                 Relation ID

  analysis_run_id         UUID FK                 分析版本

  source_symbol_id        UUID FK                 起点符号

  target_symbol_id        UUID FK                 目标符号，可空

  relation_type           VARCHAR(50)             CALLS/EXTENDS/IMPLEMENTS/INJECTS/IMPORTS/READS/WRITES/OVERRIDES/CREATES

  resolution_status       VARCHAR(30)             RESOLVED/PARTIAL/UNRESOLVED

  dispatch_type           VARCHAR(30)             STATIC/VIRTUAL/UNKNOWN

  evidence_file_id        UUID FK                 证据文件

  start_line              INTEGER                 起始行

  end_line                INTEGER                 结束行

  extractor_version       VARCHAR(50)             提取器版本

  created_at              TIMESTAMPTZ             创建时间
  -------------------------------------------------------------------------------------------------------------------------

未解析目标不应伪造 target_symbol_id；详细信息存入
unresolved_references。

### 8.4 unresolved_references

  字段                类型          说明
  ------------------- ------------- ---------------------
  id                  UUID PK       ID
  analysis_run_id     UUID FK       分析版本
  source_symbol_id    UUID FK       来源符号
  reference_type      VARCHAR(40)   CALL/IMPORT/TYPE 等
  target_expression   TEXT          原始表达式
  source_file_id      UUID FK       来源文件
  start_line          INTEGER       行号
  resolution_status   VARCHAR(30)   UNRESOLVED/PARTIAL
  reason              TEXT          失败原因

必须区分"不存在关系"和"存在引用但无法解析"。

## 9. Knowledge Graph 数据域

### 9.1 graph_nodes

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  字段                    类型                    说明
  ----------------------- ----------------------- -----------------------------------------------------------------------------------------------------------------
  id                      UUID PK                 Node ID

  analysis_run_id         UUID FK                 分析版本

  node_type               VARCHAR(50)             REPOSITORY/MODULE/PACKAGE/FILE/CLASS/METHOD/API_ENDPOINT/DATABASE_TABLE/MESSAGE_TOPIC/EXTERNAL_SERVICE/WORKFLOW

  entity_ref_type         VARCHAR(40)             对应实体类型

  entity_ref_id           UUID                    对应实体 ID

  stable_key              VARCHAR(500)            稳定身份键

  display_name            VARCHAR(500)            展示名称

  description             TEXT                    节点说明

  properties              JSONB                   扩展属性

  created_at              TIMESTAMPTZ             创建时间
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------

唯一约束：`(analysis_run_id, stable_key)`。多态 entity_ref
需通过应用层校验，或在关键类型上使用显式关联表。

### 9.2 graph_edges

  -------------------------------------------------------------------------------------------------------------------------------------------------
  字段                    类型                    说明
  ----------------------- ----------------------- -------------------------------------------------------------------------------------------------
  id                      UUID PK                 Edge ID

  analysis_run_id         UUID FK                 分析版本

  source_node_id          UUID FK                 起点

  target_node_id          UUID FK                 终点

  relation_type           VARCHAR(50)             CONTAINS/DEFINES/DEPENDS_ON/CALLS/INJECTS/READS/WRITES/PUBLISHES/SUBSCRIBES/TRIGGERS/IMPLEMENTS

  stable_key              VARCHAR(500)            稳定关系键

  properties              JSONB                   关系属性

  created_at              TIMESTAMPTZ             创建时间
  -------------------------------------------------------------------------------------------------------------------------------------------------

唯一约束：`(analysis_run_id, stable_key)`。应用层/触发器需保证两端节点属于同一
Analysis Run。

### 9.3 graph_edge_evidence

  ------------------------------------------------------------------------------------------
  字段                    类型                    说明
  ----------------------- ----------------------- ------------------------------------------
  id                      UUID PK                 Evidence ID

  edge_id                 UUID FK                 对应关系

  evidence_type           VARCHAR(40)             STATIC/FRAMEWORK/AI_INFERRED/DOC/RUNTIME

  source_file_id          UUID FK                 来源文件

  start_line              INTEGER                 起始行

  end_line                INTEGER                 结束行

  source_symbol_id        UUID FK                 来源符号，可空

  evidence_hash           VARCHAR(64)             证据 Hash

  extractor_version       VARCHAR(50)             提取器版本

  explanation             TEXT                    证据说明

  created_at              TIMESTAMPTZ             创建时间
  ------------------------------------------------------------------------------------------

一条边可有多条证据。AI_INFERRED 不能展示为 STATIC_VERIFIED。

## 10. AI Intelligence 数据域

### 10.1 ai_artifacts

  ------------------------------------------------------------------------------------------------------------------------------
  字段                    类型                    说明
  ----------------------- ----------------------- ------------------------------------------------------------------------------
  id                      UUID PK                 Artifact ID

  analysis_run_id         UUID FK                 分析版本

  artifact_type           VARCHAR(40)             METHOD_EXPLANATION/CLASS_SUMMARY/MODULE_SUMMARY/REPOSITORY_OVERVIEW/WORKFLOW

  target_type             VARCHAR(40)             METHOD/CLASS/MODULE/REPOSITORY

  target_id               UUID                    目标对象

  provider                VARCHAR(50)             OPENAI

  model                   VARCHAR(100)            模型名称/版本

  prompt_version          VARCHAR(50)             Prompt 版本

  input_hash              VARCHAR(64)             输入 Hash

  context_hash            VARCHAR(64)             上下文 Hash

  output_schema_version   VARCHAR(50)             输出 Schema 版本

  content                 JSONB                   结构化结果

  content_hash            VARCHAR(64)             输出 Hash

  validation_status       VARCHAR(30)             校验状态

  created_at              TIMESTAMPTZ             创建时间
  ------------------------------------------------------------------------------------------------------------------------------

缓存键至少包含输入 Hash、上下文 Hash、Prompt 版本、模型、参数和输出
Schema 版本。

### 10.2 ai_artifact_evidence

  字段               类型          说明
  ------------------ ------------- ----------------------------------
  id                 UUID PK       ID
  artifact_id        UUID FK       AI 产物
  source_file_id     UUID FK       来源文件
  source_symbol_id   UUID FK       来源符号，可空
  start_line         INTEGER       起始行
  end_line           INTEGER       结束行
  evidence_role      VARCHAR(30)   SUPPORTING/CONTRADICTING/CONTEXT
  evidence_hash      VARCHAR(64)   证据 Hash

### 10.3 workflows / workflow_nodes

`workflows`
保存流程名称、描述、入口节点、完整性和证据类型；`workflow_nodes`
保存流程步骤、对应图节点、顺序组、条件表达式和说明。条件分支必须显式表达，不可强行合并成单一路径。

## 11. 模型与 Prompt 版本

建议建立： - `model_providers`：供应商身份及启用状态。 -
`model_catalog`：模型标识、上下文窗口、结构化输出能力。 -
`prompt_versions`：Prompt 名称、版本、内容 Hash、输出 Schema 版本。 -
`model_pricing_versions`：模型价格版本、生效区间、输入/输出/缓存输入单价。

价格记录不可覆盖；历史 Usage 必须引用当时使用的 pricing version。Prompt
正文可保存在版本化配置文件或配置存储中，数据库保存版本引用和 Hash。

## 12. 预算与 Usage 数据域

### 12.1 budget_accounts

  字段              类型             说明
  ----------------- ---------------- -------------------------
  id                UUID PK          Budget ID
  analysis_run_id   UUID UNIQUE FK   Analysis Run
  currency          CHAR(3)          USD
  budget_limit      NUMERIC(12,6)    上限，首版 3.000000
  reserved_amount   NUMERIC(12,6)    当前预留
  settled_amount    NUMERIC(12,6)    已结算累计费用
  status            VARCHAR(20)      ACTIVE/EXHAUSTED/CLOSED
  created_at        TIMESTAMPTZ      创建时间
  updated_at        TIMESTAMPTZ      更新时间

### 12.2 budget_reservations

  字段                类型            说明
  ------------------- --------------- -----------------------------------
  id                  UUID PK         Reservation ID
  budget_account_id   UUID FK         预算账户
  analysis_task_id    UUID FK         对应任务
  idempotency_key     VARCHAR(128)    幂等键
  estimated_amount    NUMERIC(12,6)   预估金额
  reserved_amount     NUMERIC(12,6)   实际预留
  settled_amount      NUMERIC(12,6)   本次结算金额
  status              VARCHAR(20)     RESERVED/SETTLED/RELEASED/UNKNOWN
  expires_at          TIMESTAMPTZ     预留过期时间
  created_at          TIMESTAMPTZ     创建时间
  settled_at          TIMESTAMPTZ     结算时间

### 12.3 usage_records

  字段                  类型            说明
  --------------------- --------------- ------------------------
  id                    UUID PK         Usage ID
  reservation_id        UUID FK         预算预留
  analysis_run_id       UUID FK         Analysis Run
  provider_id           UUID FK         Provider
  model_id              UUID FK         Model
  pricing_version_id    UUID FK         价格版本
  input_tokens          BIGINT          输入 Token
  output_tokens         BIGINT          输出 Token
  cached_input_tokens   BIGINT          缓存输入 Token
  actual_cost           NUMERIC(12,6)   实际成本
  currency              CHAR(3)         USD
  request_id            VARCHAR(255)    供应商请求 ID
  status                VARCHAR(20)     SUCCESS/FAILED/UNKNOWN
  created_at            TIMESTAMPTZ     创建时间

关键不变量：`reserved_amount >= 0`、`settled_amount >= 0`、`reserved_amount + settled_amount <= budget_limit`。所有预算预留在事务中锁定账户并原子更新。费用未知时保留风险预留，直到确认。

## 13. Conversation 数据域

-   `conversations`：Workspace、Repository、AnalysisRun、上下文类型/ID、标题和时间。
-   `chat_messages`：Conversation、角色、内容、模型、Token、状态和时间。
-   `message_citations`：Message、SourceFile、CodeSymbol、行号和引用类型。

对话必须绑定 AnalysisRun；旧 Commit 的上下文不能自动混入新 Commit
的回答。

## 14. Embedding（按需启用）

`embedding_records` 保存 AnalysisRun、目标类型/ID、Embedding
模型、维度、输入 Content
Hash、向量和创建时间。不同模型和不同维度必须隔离；内容变化时重新计算。首版可先不启用向量检索，待关键词/符号/图查询效果验证后再引入
pgvector。

## 15. 索引建议

``` sql
CREATE UNIQUE INDEX uk_repository_workspace
ON repositories (workspace_id, provider, owner, name);

CREATE UNIQUE INDEX uk_snapshot_commit
ON repository_snapshots (repository_id, commit_sha);

CREATE UNIQUE INDEX uk_source_file_path
ON source_files (snapshot_id, path);

CREATE UNIQUE INDEX uk_analysis_run_number
ON analysis_runs (repository_id, run_number);

CREATE INDEX idx_analysis_snapshot
ON analysis_runs (snapshot_id, created_at DESC);

CREATE UNIQUE INDEX uk_task_idempotency
ON analysis_tasks (analysis_run_id, idempotency_key);

CREATE INDEX idx_task_pending
ON analysis_tasks (status, priority, created_at);

CREATE INDEX idx_symbol_qualified_name
ON code_symbols (analysis_run_id, qualified_name);

CREATE INDEX idx_symbol_file_line
ON code_symbols (source_file_id, start_line);

CREATE INDEX idx_graph_edge_source
ON graph_edges (analysis_run_id, source_node_id);

CREATE INDEX idx_graph_edge_target
ON graph_edges (analysis_run_id, target_node_id);

CREATE UNIQUE INDEX uk_budget_analysis
ON budget_accounts (analysis_run_id);

CREATE UNIQUE INDEX uk_reservation_idempotency
ON budget_reservations (budget_account_id, idempotency_key);

CREATE INDEX idx_usage_analysis
ON usage_records (analysis_run_id, created_at);
```

生产环境需根据真实查询计划补充索引，避免无依据地给所有字段建立索引。

## 16. 事务与一致性

必须使用事务的操作： - 创建 AnalysisRun、预算账户、首批任务和 Outbox
Event。 - 预算预留与结算。 - 任务领取和租约更新。 -
产物写入与任务成功状态更新。 - 配对码消费。 - AnalysisRun 发布。

采用 Outbox Pattern：业务记录和待发送事件在同一事务写入；Publisher
负责投递 RabbitMQ。消息可能重复，因此消费者必须幂等。

分析结果先写入未发布状态；全局校验通过后，在事务中设置发布状态和时间。

## 17. 生命周期与清理

-   临时源码、中间文件和临时产物按策略清理。
-   Snapshot、已发布 AnalysisRun、AI Artifact 和 Usage 按保留策略保存。
-   删除 Workspace
    时先撤销会话、停止任务、清理分析数据和对象存储，再完成删除。
-   清理过程必须可重试、幂等；不能只删数据库记录而遗留对象存储文件。
-   需要保留的最少审计信息应去标识化并遵循适用的数据保留要求。

## 18. 扩展策略

### 多语言

CodeSymbol
采用统一核心字段，语言专属语法信息放扩展属性或语言扩展表。每种语言实现独立
Analyzer Adapter，输出统一 Symbol IR。

### 多模型

通过 Provider、Model Catalog、Prompt Version 和 Model Config
解耦模型供应商。分析、摘要、Embedding、问答可配置不同模型。

### 图数据库

PostgreSQL 继续保存核心事实和事务数据。未来图数据库只作为 Graph
Node/Edge 的查询投影，不成为第二个互相冲突的事实来源。

### 分区

初期不对所有表分区。数据量和查询负载证明有必要后，再考虑对
usage_records、task_attempts、chat_messages 等按时间分区。

## 19. 验收标准

-   [ ] Workspace 与数据归属边界明确。
-   [ ] Repository、Snapshot、AnalysisRun 分离。
-   [ ] 同一 Commit 支持多次 AnalysisRun。
-   [ ] Task 与 TaskAttempt 分离，支持幂等和恢复。
-   [ ] 多语言 Symbol 模型可扩展。
-   [ ] GraphEdge 与 Evidence 分离。
-   [ ] 静态事实和 AI 推断可区分。
-   [ ] AI Artifact 绑定模型、Prompt、输入 Hash 和证据。
-   [ ] 每个 AnalysisRun 有独立 USD 3 预算账户。
-   [ ] 预算预留、结算和未知费用处理具备事务保护。
-   [ ] 发布前执行全局一致性校验。
-   [ ] Conversation 绑定具体 AnalysisRun。

## 20. 最终结论

RepoLens 以 Workspace 为数据归属边界，以 RepositorySnapshot
为不可变代码输入，以 AnalysisRun 为分析执行边界，以 CodeSymbol 和
KnowledgeGraph 为代码理解基础，以 Evidence 为准确性保障，以 AIArtifact
为语义产物，以 BudgetAccount 为成本控制边界。

核心原则：数据可追溯、分析可重复、任务可恢复、关系有证据、AI
成本可控制。
