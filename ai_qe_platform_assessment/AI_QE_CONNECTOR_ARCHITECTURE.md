# AI QE Platform — Connector Architecture

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29

## 1. 设计原则

1. 所有外部访问只经 **Connector Gateway**（平台内模块），或经 **Tenant Runner**（客户网络内）。
2. Agent / LLM 不持有 Token，不直接发起外部调用。
3. 每次调用写 `audit_logs`（租户、调用者、connector、操作、目标、结果、耗时；不写响应正文中的个人信息）。
4. 每个 connector 声明**操作白名单**与风险级别：`READ`（直接执行）、`WRITE_LOW`（如评论草稿，需审批）、`WRITE_HIGH`（建 Bug、Push、DB 写，需审批，DB 写首版永久禁用）。
5. DB 只读双保险：账号 / 实例本身只读 + 网关 SQL 白名单（直接复用 `core/readonly.py: check_read_only_sql`）。

## 2. 接口

```python
class Connector(Protocol):
    kind: str
    def health(self) -> HealthResult: ...
    def operations(self) -> dict[str, Risk]: ...            # 白名单
    def call(self, op: str, args: dict, ctx: TenantContext) -> ConnectorResult: ...

class ConnectorGateway:
    def invoke(self, ctx: TenantContext, connector_id: UUID, op: str, args: dict,
               approval_id: UUID | None = None) -> ConnectorResult:
        # 1 校验 connector.tenant_id == ctx.tenant_id（不信任调用方传入的 tenant_id）
        # 2 校验 ctx.user 角色有该 op 的权限
        # 3 风险 >= WRITE_LOW 时校验 approval（内容哈希匹配、未过期）
        # 4 速率限制（每租户 / 每 connector）
        # 5 解密凭证 → 调用 → 立即丢弃明文
        # 6 输出脱敏（复用 core/redact.py 的规则）、截断
        # 7 写 audit_logs
```

## 3. 各 Connector 评估（以 collection 为试点）

| Connector | MVP 操作 | 认证方式 | 现有可复用 | collection 现状 / 阻塞项 | 结论 |
|---|---|---|---|---|---|
| Jira Cloud | 读 issue、AC、评论、附件列表、JQL；**草稿**评论 / Bug（审批后写） | API Token（Basic）或 OAuth 2.0 (3LO) | 无代码；工作流知识（提交为本人、附件上传方式） | 目前用本人 Chrome 会话 REST；Jira MCP 连接器 有 403 记录且显示 "Claude with ..." | **Fully Achievable**，需公司批准一个 API Token / OAuth App（Day 0 依赖） |
| GitHub | 读 repo、PR、diff、commit；创建分支 / PR（审批后） | Fine-grained PAT（MVP）→ GitHub App（多客户） | 无代码；push 流程经验 | PAT 可用，无 `workflow` scope | **Fully Achievable**（读）；写操作走审批 |
| SQL Query Platform（collection 的 DB 入口） | `SELECT` / `SHOW` / `DESCRIBE` | 当前为 SSO cookie | `db/sqlquery_client.py`（140 行） + `readonly.py` | 实例本身只读（`uat-readonly-db`）；cookie 会过期，**需服务账号或由 Runner 侧持有会话** | **Achievable with Limitations**：建议放在 Tenant Runner 侧执行 |
| MySQL / PostgreSQL 直连 | 只读查询 | 只读 DB 用户 | `readonly.py` | collection 不提供直连账号 | **Fully Achievable**（技术），供其他租户使用 |
| Kibana | 按 index / 时间 / 关键字查日志 | API Key 或 SSO 会话 | `db/kibana_client.py`、`core/kibana_logs.py`、`deploy_watch.py` | **无 service API key**，靠保存的 SSO 登录，过期后退出码 4 | **High Risk**：MVP 中放在 Runner 侧、标注 "会话需人工续期"；申请 API Key 作为 Day 0 依赖 |
| CI/CD（GitHub Actions / Jenkins） | 读 run 状态 | 同 GitHub | 无 | PAT 无 workflow scope | **Not Recommended for MVP** |
| CRM 被测系统本身（Keycloak） | 不属于 Connector；属于 Runner Pack 的被测对象登录 | Keycloak 用户名密码 / storage state | `core/auth.py`、`scripts/login.py` | 不得新建测试账号；临时角色方案已有 | 保持在 Runner 内 |

## 4. 两种连接位置

```
Control Plane Connector Gateway  ──►  公网可达 SaaS：Jira Cloud、GitHub
Tenant Runner（客户网络 / VPN 内）──►  内网系统：UAT 应用、SQL Query、Kibana、内部 DB
```

- Runner 侧调用同样上报审计事件（批量上传到平台 `audit_logs`，带 Runner 签名）。
- 平台给 Runner 的 job 中只带"操作与参数"，不带凭证；Runner 的凭证在客户侧（本机 `.env` / secret store）。
- 这恰好匹配 collection：UAT、SQL Query、Kibana 都需要公司 VPN。

## 5. Health Check

每个 connector 定时（默认 15 分钟）与手动触发：

| kind | 检查 |
|---|---|
| Jira | `GET /rest/api/3/myself` + 对配置项目的 `browse` 权限 |
| GitHub | `GET /user` + 配置 repo 可读 |
| SQL Query / DB | `SELECT 1` + 尝试一条写语句**必须被拒**（证明只读在账号层生效，不只在代码层） |
| Kibana | `_security/_authenticate` 或一次 1 条结果的查询；会话剩余有效期 |

## 6. 隔离测试（Phase 2 验收必须包含）

- 用租户 A 的用户令牌调用租户 B 的 connector id → 403，且审计记录被拒。
- 伪造请求体中的 `tenant_id` → 被忽略（以令牌为准）。
- DB connector 提交 `UPDATE` / 多语句 / `SELECT ... INTO OUTFILE` → 网关拒绝；绕过网关直接用账号写 → 数据库拒绝。
- 撤销凭证后立即调用 → 失败。

## 7. v2 更新：标准 Connector 插件（2026-12-29）

> 本节把第 2–6 节的设计正式化为插件。插件机制本身见 `AI_QE_PLUGIN_ARCHITECTURE.md`。

### 7.1 统一插件接口

```python
class ConnectorPlugin(Protocol):
    manifest: PluginManifest                      # 名称、版本、category、execution_location、operations 风险级别

    # Authentication
    def authenticate(self, cred: Credential, cfg: ConnectorConfig) -> AuthSession: ...
    def refresh(self, session: AuthSession) -> AuthSession: ...

    # Connection Health Check
    def health(self, session: AuthSession) -> HealthResult: ...          # ok / degraded / down + 延迟 + 证据

    # Permission Validation
    def validate_permissions(self, session: AuthSession, required_ops: list[str]) -> PermissionReport: ...
    #   返回实际权限、缺少的权限、"超出所需"的权限（例如 DB 账号可写、Token 有管理员权限）

    # Data Retrieval（只能通过已声明的 operation 调用）
    def call(self, session: AuthSession, op: str, args: dict) -> ConnectorResult: ...

    # Audit Logging（插件提供摘要，网关负责写入，插件不能跳过）
    def audit_summary(self, op: str, args: dict, result: ConnectorResult) -> AuditSummary: ...

    # Error Handling
    def map_error(self, exc: Exception) -> ConnectorError: ...
    #   统一分类：AUTH_EXPIRED / FORBIDDEN / NOT_FOUND / RATE_LIMITED / UNAVAILABLE / INVALID_REQUEST / UNKNOWN，含 retriable

    # Rate Limiting
    def rate_limits(self) -> RateLimitSpec: ...    # 例如 Jira 每租户 N 次/分；网关按 租户 × 实例 执行令牌桶
```

网关调用顺序固定：租户校验 → RBAC → 审批（写操作）→ 限流 → `authenticate` / 复用会话 → `call` → 输出脱敏 → `audit_summary` 写审计 → `map_error`。插件无法绕过其中任何一步，因为调用入口只在网关中。

### 7.2 五个标准插件

| 插件 | category | 执行位置 | 认证 | 标准操作（风险） | 权限校验要点 | 限流默认 |
|---|---|---|---|---|---|---|
| `jira` | requirement | central | API Token / OAuth 3LO | `get_issue`、`search`（READ）；`draft_comment`、`draft_issue`（本地草稿，无外部写）；`post_comment`、`create_issue`（WRITE_HIGH，需审批） | Token 用户无项目管理员权限；可访问配置的项目键 | 每租户 60 次/分 |
| `github` | scm | central | Fine-grained PAT → GitHub App | `get_pull_request`、`get_diff`、`get_file`、`list_commits`（READ）；`create_branch`、`open_pr`（WRITE_HIGH） | 只对配置的 repo 有权限；无 admin / workflow 权限（除非配置要求） | 遵循 GitHub 返回的配额头 |
| `postgres` | database | worker（默认）/ central | 只读 DB 用户 | `query`（READ） | `has_table_privilege` 检查无 INSERT / UPDATE / DELETE；自检 C4 尝试无害写必须失败 | 每租户并发 2，单查询超时 30 s，行数上限 |
| `mysql` | database | worker / central | 只读 DB 用户（或 SQL Query Platform 适配器 `sql_query`） | `query`（READ） | `SHOW GRANTS` 仅 SELECT；C4 同上 | 同上 |
| `kibana` | logs | worker | API Key（推荐）/ SSO 会话（标注 PARTIAL） | `search`（READ） | Key 只读角色、只限配置的 index pattern | 每租户 30 次/分 |

`sql_query`（collection 使用的 SQL Query Platform）作为 `database` 类的第六个插件，复用 `db/sqlquery_client.py` 的调用逻辑与 `core/readonly.py` 的 SQL 白名单。

### 7.3 未来插件（新增插件即可，不改核心业务代码）

| 系统 | category | 估计工作量 |
|---|---|---|
| GitLab | scm（+ ci） | 1.5–3 天 |
| Azure DevOps | requirement + scm + ci | 每个 category 1.5–3 天 |
| Grafana（Loki 数据源 / 查询 API） | logs | 1.5–3 天 |
| Loki | logs | 1.5–2.5 天 |
| Jenkins / GitLab CI | ci | 1.5–2.5 天 |

能力类别不变时，Agent 模板与工作流无需任何修改（例如 Agent D 调用 `LogSearch.search`，不关心是 Kibana 还是 Loki）。
