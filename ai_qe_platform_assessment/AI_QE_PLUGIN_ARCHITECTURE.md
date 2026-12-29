# AI QE Platform — Plugin Architecture

> 状态：DESIGN（架构设计，未实现）· 2026-12-29 · PENDING INDEPENDENT REVIEW
> 关联：`AI_QE_RUNNER_CONTRACT_SPEC.md`、`AI_QE_CONNECTOR_ARCHITECTURE.md`、`AI_QE_TENANT_CONFIGURATION_SPEC.md`、`AI_QE_CUSTOMER_WORKER_ARCHITECTURE.md`

## 0. 目标架构总览（最终形态）

```
┌──────────────────────────── 中央 AI QE Control Center（所有客户共用，一套代码）────────────────────────────┐
│                                                                                                         │
│  共享 Agent 模板                     可扩展 Connector                    平台核心                         │
│  需求分析 / 测试设计 / 失败诊断       GitHub · Jira · GitLab ·            租户 · RBAC · 审计 · 工作流 ·      │
│  / 质量评估（Prompt + Schema 版本化） PostgreSQL · MySQL · Kibana ·       证据中心 · 报告 · 审批 ·           │
│                                     Azure DevOps · Grafana · Loki …     配置引擎 · 接入流程 · 自检          │
│                                     （插件，按需安装）                                                    │
└───────────────┬───────────────────────────────┬───────────────────────────────┬─────────────────────────┘
                │ 签名 job / 结果回传（出站）      │                               │
┌───────────────▼──────────────┐ ┌──────────────▼───────────────┐ ┌─────────────▼────────────────┐
│ Customer A — Collection      │ │ Customer B — Banking          │ │ Customer C — Fintech          │
│ Web / API                    │ │ Mobile / API                  │ │ Web / API                     │
│ Runner Pack: collection-     │ │ Runner Pack: banking-mobile-  │ │ Runner Pack: fintech-web-     │
│   runner（crm_regression）    │ │   runner（pytest+Appium）      │ │   runner（例如 Cypress / TS）   │
│ Worker A（客户网络 / VPN 内）  │ │ Worker B（银行内网）            │ │ Worker C                      │
│ 凭证 A · 证据 A · 配置 A       │ │ 凭证 B · 证据 B · 配置 B        │ │ 凭证 C · 证据 C · 配置 C        │
└──────────────────────────────┘ └───────────────────────────────┘ └───────────────────────────────┘
           独立客户隔离：权限、凭证、Worker、证据在客户之间互不可见
```

### 0.1 共享与独立的划分

| 类别 | 归属 | 内容 | 新客户是否需要开发 |
|---|---|---|---|
| 平台核心 | **共享** | 租户、RBAC、审计、工作流引擎、证据中心、报告、审批、配置引擎、接入流程、自检 | 否 |
| Agent 模板 | **共享** | 需求分析、测试设计、失败诊断、质量评估的 Prompt 模板、输出 Schema、校验规则 | 否；可选择性加入客户业务词汇表与业务规则（配置，不是代码） |
| Connector 插件 | **共享**（插件目录） | GitHub、Jira、GitLab、PostgreSQL、MySQL、Kibana… | 已有类型：否；新类型：新增一个插件 |
| 结果适配器 | **共享**（插件目录） | JUnit XML、Allure、TestNG、Cypress → Runner Contract | 已有框架：否；新框架：新增一个适配器 |
| Runner Pack | **每个项目独立** | 被测系统专属的自动化代码（定位器 / POM、API 封装、登录、测试数据） | **是**，这是每个项目唯一必须开发的部分 |
| Worker | **每个客户独立** | 部署在客户网络，只为该客户执行 | 部署与登记，不开发 |
| 凭证 | **每个客户独立** | 存在客户侧 Worker 或中央 Vault 的租户分区 | 配置 |
| 证据 | **每个客户独立** | 对象存储按租户前缀 / 独立 bucket | 否 |
| 配置 | **每个客户 / 项目独立** | 环境、账号、权限、策略、业务规则 | 配置 |

**复用结论**：从第二个客户起，新增工作 = 配置 + 部署 Worker + 一个 Runner Pack（若技术栈已支持）。只有出现新的外部系统类型或新的自动化框架时，才需要新增插件；任何情况都不改平台核心。

## 1. 插件类型

| 插件类型 | 作用 | 运行位置 | 接口 / 契约 |
|---|---|---|---|
| **Runner Pack** | 执行某个项目的自动化测试 | 客户侧 Worker 的沙箱容器 | Runner Contract（Manifest / Job / Result） |
| **Connector** | 访问外部系统（需求、代码、DB、日志、CI） | 中央 Gateway（公网 SaaS）或客户侧 Worker（内网系统） | `ConnectorPlugin` 接口 + 能力接口 |
| **Result Adapter** | 把某框架的原生报告转换为 Runner Contract | Worker（Runner 结束后） | `adapt(raw_dir) -> result.json` |
| **Agent Template** | 一个 AI 步骤的 Prompt、Schema、校验 | 中央 LLM Gateway | `AgentTemplate`（版本化） |
| **Report Template** | 报告版式（例如英文 Jira 评论、PDF、客户自定义格式） | 中央 | `render(report_snapshot) -> files` |
| **Policy Rule Pack** | 可复用的策略集合（例如"金融行业默认：PROD 禁止、PII 全脱敏"） | 中央配置引擎 | 配置 Schema 片段 |

## 2. 插件包结构与注册

所有插件采用同一套打包规则：

```
<plugin>/
├── plugin.json            # 插件 Manifest：类型、名称、版本、SDK 版本、能力、权限、签名
├── src/ 或镜像             # Python 插件用 entry point；Runner Pack 用容器镜像
├── schemas/               # 配置 Schema（JSON Schema），供配置引擎与 UI 自动生成表单
└── conformance/           # 合规测试的 fixtures
```

`plugin.json`（通用部分）：

```json
{
  "plugin_type": "connector",
  "name": "gitlab",
  "version": "1.0.0",
  "sdk_version": "^1.0",
  "category": "scm",
  "execution_location": ["central", "worker"],
  "operations": { "get_merge_request": "READ", "get_diff": "READ", "create_branch": "WRITE_HIGH" },
  "config_schema": "schemas/config.json",
  "credential_schema": "schemas/credential.json",
  "signature": { "alg": "ed25519", "key_id": "aiqe-plugins-2026", "value": "..." }
}
```

注册流程：

```
上传 / 安装插件 → 校验签名与 SDK 版本 → 运行合规测试（conformance）→ 平台管理员批准
→ 进入插件目录（状态 AVAILABLE）→ 租户管理员在自己的租户中启用 → 项目选择使用
```

- **核心代码只依赖 SDK**（`aiqe-sdk`：接口、Schema、错误类型），插件也只依赖 SDK。SDK 独立版本化，平台承诺同一 MAJOR 内兼容。
- Python 插件通过 entry point（`aiqe.connectors`、`aiqe.adapters`、`aiqe.agent_templates`、`aiqe.report_templates`）被发现；Runner Pack 通过 Manifest + 镜像注册。
- 插件只能使用 SDK 提供的能力（例如 `ctx.http`、`ctx.secrets.get(name)`、`ctx.audit`），不能直接访问平台数据库或其他租户上下文。

## 3. 插件隔离

| 风险 | 控制 |
|---|---|
| 插件读取其他租户数据 | 插件调用时只收到当前 `TenantContext`；数据访问只能通过 SDK，SDK 内部带租户过滤；插件无数据库连接 |
| 插件窃取凭证 | 凭证按 Manifest 声明的字段注入，调用结束即释放；插件日志经过脱敏；不允许插件读环境变量中的其他密钥 |
| 恶意 / 有缺陷的插件 | 只安装签名插件；第三方插件（Phase 9）在独立进程 / 容器中运行，有 CPU / 内存 / 网络出口限制 |
| 插件升级破坏现有项目 | 项目固定插件版本；升级需通过兼容性回归（接入流程文档第 6 节） |

## 4. 版本与兼容性

| 对象 | 版本规则 | 兼容承诺 |
|---|---|---|
| 平台核心 | SemVer | 不承诺对插件内部的兼容，只承诺 SDK |
| `aiqe-sdk` | SemVer | 同一 MAJOR 内向后兼容；新 MAJOR 发布后旧 MAJOR 继续支持至少 6 个月 |
| Runner Contract | `MAJOR.MINOR` | 平台支持当前与上一个 MAJOR |
| 插件 | SemVer | 由插件作者负责；平台用合规测试把关 |
| Agent 模板 | `name@version` | 已产出的 AI 结果永久记录所用版本 |

兼容性矩阵由平台自动维护：`(平台版本, SDK 版本, 插件版本, Contract 版本) → 合规测试结果`。任何一方升级都会触发相关项目的升级回归。

## 5. 扩展场景与"是否改核心"

| 场景 | 新增什么 | 改平台核心？ |
|---|---|---|
| 新客户，技术栈已支持（Jira + GitHub + MySQL + pytest/Playwright） | 配置 + Worker + Runner Pack | 否 |
| 新客户使用 GitLab | GitLab Connector 插件（`scm` 类） | 否 |
| 新客户使用 Azure DevOps 管需求 | Azure DevOps Connector（`requirement` 类） | 否 |
| 新客户日志在 Grafana Loki | Loki Connector（`logs` 类） | 否 |
| 新客户用 Java + TestNG | TestNG Result Adapter + 客户 Runner Pack | 否 |
| 新客户要求中文 PDF + 自有 Logo | Report Template 插件 | 否 |
| 出现一类全新的外部系统（例如设备云 / 测试数据工厂） | 在 SDK 中新增一个**能力接口**（SDK MINOR 版本） + 插件 | SDK 增加接口；平台核心中使用这类能力的工作流步骤需要新增 —— **这是唯一可能触及核心的情况**，应如实评估 |

## 6. 能力接口（SDK 中定义，Agent 与工作流只依赖这些）

```python
class RequirementSource(Protocol):           # Jira、Azure DevOps …
    def get_requirement(self, key: str) -> Requirement: ...
    def search(self, query: str, limit: int) -> list[RequirementRef]: ...
    def draft_issue(self, draft: IssueDraft) -> DraftRef: ...          # 写操作仅在审批后由引擎调用
    def create_issue(self, draft_ref: DraftRef, approval: Approval) -> IssueRef: ...

class SourceControl(Protocol):               # GitHub、GitLab、Azure Repos …
    def get_change(self, ref: str) -> ChangeSet: ...
    def get_file(self, repo: str, path: str, ref: str) -> bytes: ...

class SqlDatabase(Protocol):                 # PostgreSQL、MySQL、SQL Query Platform …
    def query(self, sql: str, params: dict, limit: int) -> Rows: ...   # 网关先做只读校验

class LogSearch(Protocol):                   # Kibana、Loki、Grafana …
    def search(self, query: LogQuery) -> list[LogLine]: ...

class CiPipeline(Protocol):                  # GitHub Actions、GitLab CI、Jenkins …
    def get_runs(self, ref: str) -> list[PipelineRun]: ...
```

Agent D（失败诊断）只调用 `LogSearch.search`，不知道背后是 Kibana 还是 Loki —— 这就是"共享 Agent 模板"可以跨客户复用的前提。

## 7. Agent 模板的复用与客户化

共享模板 + 客户化配置，**不复制模板**：

| 层 | 内容 | 谁维护 |
|---|---|---|
| 模板（共享） | 系统 Prompt、输出 JSON Schema、硬性校验（原文引用、证据引用） | 平台 |
| 租户上下文（配置） | 行业词汇表、业务规则、报告语言、风险偏好 | 租户管理员 |
| 项目上下文（配置） | 产品列表、模块、AC 写法约定、已知 by-design 行为 | 项目 QE |

例如 Customer A（Collection）的项目上下文可包含产品名（Product-A、Product-B 等）和"PROD 只读、不新建测试账号"的规则；Customer B（Banking）可配置"所有手机号、账户号在送往 LLM 前必须脱敏"。模板本身不变。
