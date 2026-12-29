# AI QE Platform — Tenant & Project Configuration Specification

> 状态：DESIGN（架构设计，未实现）· 2026-12-29 · PENDING INDEPENDENT REVIEW

## 1. 原则

1. **客户差异全部配置化**：平台核心代码中不出现任何客户名、项目名、环境地址、账号或业务规则。
2. **分层继承**：`Platform Defaults → Tenant → Project → Environment`，下层覆盖上层。
3. **安全字段只能收紧（Strictest Wins）**：标记为 `security` 的字段，下层只能设置为更严格的值。例如 Tenant 规定 `prod.allowed = false`，Project 无法改成 `true`；`retention_days` 下层只能更短（若是合规最短保留则只能更长，字段 Schema 中声明方向）。
4. **缺省最严格**：未配置的安全字段取最严格值（只读、禁写、全部审批、LLM 只收脱敏数据）。
5. **配置即证据**：配置有版本、有作者、有审批；每次执行记录所用配置版本的哈希。
6. **凭证不进配置**：配置中只能出现凭证**引用**（`secret_ref`），值在客户侧 Worker 的 secret store 或中央 Vault 的租户分区中。

## 2. Tenant 与 Project 的配置归属

| 配置域 | Tenant 级（客户统一） | Project 级（每个项目） | Environment 级 |
|---|---|---|---|
| Environment Configuration | 允许的环境类型（例如禁止 PROD） | 环境列表、base_url、目标构建识别方式 | 具体地址、变量 |
| Authentication Rules | 身份提供方（SSO / 本地）、MFA 要求、平台用户会话时长 | 被测系统登录方式（Keycloak、OAuth、表单） | 登录地址 |
| Test Account Configuration | 是否允许新建测试账号、账号命名规则 | 账号别名列表、每账号的角色 / 用途、并发上限 | 账号引用（`secret_ref`） |
| Database Permission Rules | DB 只读强制（security）、是否允许直连 | 允许的实例 / schema / 表、查询行数上限、PII 列清单 | 实例地址 |
| Test Execution Policies | 允许的执行时间窗、写操作是否允许（security）、最大并发 | 默认选择、超时、重试次数、写用例需审批 | 环境级写开关 |
| AI Data Handling Policies | 是否允许外部 LLM（security）、允许的模型 / 区域、脱敏级别、Token 月度配额 | 额外脱敏字段、可送往 LLM 的数据范围 | — |
| Bug Creation Approval | 是否需审批（security，默认需要）、审批角色 | Jira 项目键、Bug 模板、语言、默认指派 / @ 对象 | — |
| Evidence Retention | 保留期、存储位置（区域 / bucket）、是否允许原始 PII 截图 | 项目级更短保留期（只能更短） | — |
| Runner Selection | 允许使用的 Runner Pack 列表 | 选用的 Runner Pack + 固定版本 | — |
| Connector Selection | 启用的 Connector 插件类型 | 实际 Connector 实例与操作白名单 | Connector 实例地址 |
| Customer-specific Business Rules | 行业词汇表、通用业务规则、报告语言 | 产品 / 模块列表、AC 约定、已知 by-design 行为 | — |

## 3. 配置 Schema（节选）

每个配置域都有 JSON Schema，用于校验、UI 表单生成和合并规则。字段级注解：

| 注解 | 含义 |
|---|---|
| `x-aiqe-level` | 允许出现的层级：`tenant`、`project`、`environment` |
| `x-aiqe-security` | `true` 时适用 Strictest Wins |
| `x-aiqe-strict-direction` | `false_is_stricter`、`true_is_stricter`、`lower_is_stricter`、`higher_is_stricter`、`subset_is_stricter` |
| `x-aiqe-change-approval` | 修改该字段需要的审批角色 |

示例（Test Execution Policy）：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.aiqe.local/config/execution-policy/1.0.json",
  "type": "object",
  "properties": {
    "allow_writes": {
      "type": "boolean", "default": false,
      "x-aiqe-level": ["tenant", "project", "environment"],
      "x-aiqe-security": true, "x-aiqe-strict-direction": "false_is_stricter",
      "x-aiqe-change-approval": "tenant_admin"
    },
    "writes_require_approval": {
      "type": "boolean", "default": true,
      "x-aiqe-security": true, "x-aiqe-strict-direction": "true_is_stricter"
    },
    "max_parallel_executions": {
      "type": "integer", "minimum": 1, "default": 1,
      "x-aiqe-security": true, "x-aiqe-strict-direction": "lower_is_stricter"
    },
    "timeout_seconds": { "type": "integer", "minimum": 60, "maximum": 86400, "default": 3600 },
    "max_attempts": { "type": "integer", "minimum": 1, "maximum": 3, "default": 2 },
    "allowed_windows": {
      "type": "array",
      "items": { "type": "string", "description": "cron 风格时间窗，例如 'Mon-Fri 08:00-20:00 UTC+04:00'" }
    }
  }
}
```

## 4. 合并算法

```
effective = platform_defaults
for layer in [tenant, project, environment]:
    for field, value in layer:
        if field.level 不允许出现在该层: 配置校验失败
        if field.security:
            if value 比 effective[field] 更宽松: 配置校验失败（不是静默忽略）
        effective[field] = value
effective_hash = sha256(canonical_json(effective))
```

- 校验失败的配置不能保存；UI 显示被哪一层的哪条规则限制。
- 每次执行、每次 AI 调用都记录 `effective_hash` 和各层配置版本号。

## 5. 配置变更治理

| 变更类型 | 审批 | 生效 |
|---|---|---|
| 收紧安全字段 | 无需审批（记录审计） | 立即 |
| 放宽安全字段（在上层允许范围内） | 对应角色审批 | 审批后 |
| 修改 Connector / Runner 版本 | 项目 QE Lead 审批 + 兼容性回归通过 | 回归通过后 |
| 修改业务规则 / 词汇表 | 项目 QE | 立即，新 AI 调用生效 |

配置存储：PostgreSQL `config_versions(tenant_id, project_id, env, domain, version, body_json, author, approval_id, created_at)`，只追加。可选导出为 Git 仓库（Config as Code）以便客户审阅。

## 6. 示例：Customer A — Collection（UAT 试点）

```yaml
tenant: customer-a-collection
tenant_config:
  environments:
    allowed_types: [sit, uat]            # PROD 不允许（security）
  auth:
    platform_login: sso                  # 平台用户登录方式
  test_accounts:
    allow_create_new: false              # 不得新建测试账号（security）
  database:
    enforce_read_only: true              # security
    allow_direct_connection: false       # 只经 SQL Query Platform
  execution:
    allow_writes: true                   # 允许在 UAT 写，但项目 / 环境可再收紧
    writes_require_approval: true
    max_parallel_executions: 1           # 只有 2 个 UAT 账号
  ai_data:
    external_llm_allowed: pending_approval   # 等待公司合规批准；未批准前等同 false
    redaction_level: strict
    monthly_token_quota: 3000000
  bug_creation:
    require_approval: true
    approver_roles: [qe_lead]
  evidence:
    retention_days: 180
    raw_pii_screenshots: false
  runners_allowed: [collection-runner]
  connectors_enabled: [jira, github, sql_query, kibana]
  business_rules:
    language_for_reports: en
    glossary_ref: config/customer-a/glossary.yaml

projects:
  collection-crm:
    runner: { name: collection-runner, version: "1.0.0" }
    connectors:
      jira:      { instance: jira-customer-a, project_key: PROJ, operations: [read_issue, search, draft_comment, draft_issue] }
      github:    { instance: gh-customer-a, repos: [example-org/qa-automation] }
      sql_query: { instance: sql-gateway-uat, location: worker, allowed_instances: [uat-readonly-db], row_limit: 500 }
      kibana:    { instance: kibana-uat, location: worker, session_mode: sso_session }   # 无 API key，已标注限制
    environments:
      uat:
        base_url_ref: env/uat/crm_base_url
        writes: opt_in                    # 写用例需显式选择（收紧 tenant 的 allow_writes）
        accounts:
          - { alias: uat-account-1, secret_ref: worker://uat/account1, roles: [role-a, role-b, role-c] }
          - { alias: uat-account-2, secret_ref: worker://uat/account2, roles: [limited] }
    bug_creation:
      jira_project: PROJ
      post_as: requesting_user
      mention: [developer_of_story]
    business_rules:
      products: [Product-A, Product-B, Product-C, Product-D, Product-E]
      known_by_design_ref: config/customer-a/by-design.yaml
```

> 示例中的账号别名、`secret_ref` 均为占位，不含真实值。

## 7. 示例：Customer B — Banking（Mobile / API，假设）

```yaml
tenant_config:
  environments: { allowed_types: [uat] }
  ai_data: { external_llm_allowed: false }      # 银行可能不允许外部 LLM → AI 功能关闭或改用客户自有模型端点
  evidence: { retention_days: 90, raw_pii_screenshots: false, storage: customer_bucket }
  runners_allowed: [banking-mobile-runner]
  connectors_enabled: [gitlab, azure_devops, postgres, loki]
  worker: { location: customer_network, central_can_initiate: false }
```

该例说明：同一套平台，客户 B 的配置可以关闭外部 LLM、要求证据存客户自己的 bucket、使用完全不同的 Connector 组合，均不需要改代码。若客户要求接入其自有 LLM 端点，需要一个 LLM Provider 插件（插件类型可在 SDK 中预留）。
