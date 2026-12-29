# AI QE Platform — Architecture Review

> 状态：PRE-DEVELOPMENT ASSESSMENT（只评估，未开发）· 日期：2026-12-29 · 评估人：Claude Code（待人工复核，状态 PENDING INDEPENDENT REVIEW）

## 0. 现状盘点（第一步：真实检查结果）

以下数据均来自 2026-12-29 对本机仓库的实际命令输出（`wc -l`、`ls`、`grep`、`which`），不是估计。

### 0.1 现有代码库：`crm_regression`（仓库 `example-org/qa-automation`，分支 `collection-QA-automation`）

| 项目 | 实际情况 |
|---|---|
| 语言 / 框架 | Python 3.11.9 · pytest 8 · Playwright · pytest-bdd · requests · PyYAML · Pillow |
| 代码量 | 约 22,000 行 Python（不含 venv）；`tools/` 另有 272 个一次性报告 / 截图脚本 |
| 覆盖 | 41 个 Jira Story（`core/scope.py: STORIES`），约 479 个 test 函数 + Gherkin Scenario，26 个 `.feature` |
| 分层 | `locators/` → `pages/`（POM）→ `api/`（API wrapper）→ `db/`（SQL Query Platform、Kibana）→ `core/`（公共能力）→ `tests/`（api / ui / e2e / bdd） |
| 追溯 | `data/acceptance_criteria.yaml`（838 行）把 Story → AC → TC 编号映射；`--story / --ac / --scope / --layer / --plan` 选择执行 |
| 证据 | `core/evidence.py`：每个 case 的 Steps / Expected / Actual、截图、API 调用、DB 查询；输出 `reports/<run_id>/results.json` + `screenshots/` |
| 只读保护 | `core/readonly.py`：四层独立阻断（用例选择、HTTP 非 GET、浏览器非 GET/HEAD/OPTIONS、SQL 单语句只读白名单） |
| 脱敏 | `core/redact.py`（197 行）：报告中的客户个人信息替换 |
| 失败分类 | `core/failure_analysis.py`：规则分类（Product defect / Environment / Test data / Test case / External dependency），并输出判定依据 |
| 质量历史 | `quality/store.py`：SQLite `runs` / `results` 两表（当前 69 次 run），失败签名、Release verdict、`dashboard.html` |
| 报告 / 通知 | `core/pdf_report.py`（团队 PDF）、`core/mailer.py`（SMTP / Teams Workflows webhook） |
| 触发 | `scripts/deploy_watch.py`：从 Kibana 识别新部署（pod hash）后自动跑只读回归；`scripts/schedule_macos.sh`（launchd） |
| 登录 | `core/auth.py` + `scripts/login.py`：UAT 经 Keycloak 登录，保存 storage state；Kibana 通过保存的 SSO 登录（无 service API key） |
| 自测 | `selftest/`：12 个文件，覆盖 readonly、redact、scope、bdd、mailer、quality 等框架自身逻辑 |

### 0.2 开发环境（本机）

| 依赖 | 状态 |
|---|---|
| Python 3.11.9 / Node v22 | ✅ 可用 |
| Docker 29.10 | ⚠️ 已安装，**daemon 未启动** |
| PostgreSQL 客户端 `psql` | ✅ 有客户端；未见本地 server |
| Redis | ❌ 未安装 |
| Appium 3.8.0 | ⚠️ 已安装；`xcuitest` driver 与 Appium 3 不兼容（警告）；Android driver 未验证 |
| adb 1.0.41 / Android SDK | ⚠️ 有 SDK 与 emulator 目录，`emulator` 不在 PATH；**未确认可用 AVD 或真机** |
| Allure CLI | ✅ 已安装（crm_regression 未使用 allure-pytest） |
| Ruff / MyPy | ❌ 未安装 |
| Claude / OpenAI API Key | ❌ 环境变量中均未设置（平台运行时 Agent 需要独立的 API Key，Claude Code 订阅不能直接当作平台后端 API） |
| 硬件 | 10 核 / 32 GB 内存，足够本地跑 Docker Compose + 1 个 emulator |

### 0.3 外部连接条件（collection 项目）

| 系统 | 现状 | 对平台的影响 |
|---|---|---|
| Jira（客户 Jira Cloud 站点，PROJ 项目） | 可通过用户本人 Chrome 会话调用 REST；Jira MCP 连接器 曾 403 | 平台需要 **API Token 或 OAuth App**，需公司批准 |
| GitHub（example-org） | PAT 可用，但无 `workflow` scope | 读取 repo / PR 足够；触发 Actions 需额外授权 |
| UAT DB | SQL Query Platform（`uat-readonly-db` 只读实例），通过 SSO cookie 调用 | 不是直连 MySQL 账号；"DB 账号本身限制写权限" 由只读实例满足，但需确认平台可用的服务账号 |
| Kibana UAT | 保存的 SSO 登录；**无 service API key** | Connector 无法无人值守长期运行，是 Phase 2 的阻塞项 |
| UAT CRM | Keycloak 登录，账号 uat-account-1 / uat-account-2；规定**不得新建测试账号** | 多账号并发、权限用例依赖临时角色（已有 API 方案） |
| PROD | 只读，登录与数据由用户处理 | 平台首版不应接 PROD |

### 0.4 关键事实对 Blueprint 的影响

1. **collection CRM 是 Web 应用**，crm_regression 是 Playwright + API + DB，**没有任何 Appium / Android 代码**。Blueprint 把 "Android Appium" 排在执行引擎首位，与用作试点的 collection 不匹配。
2. 平台 Layer 5（执行）和 Layer 7（证据 / 报告）的大部分"能力原型"已经在 crm_regression 中跑了几个月，并产出过数十份真实 Jira 报告。
3. Layer 1 / 2 / 4 / 6（前端、多租户后端、AI Agent、分布式 Worker）在现有代码中**基本为零**，必须新建。
4. `tools/` 下 272 个一次性报告脚本说明：**最大的重复劳动在"每张票写一份报告脚本"**，这恰好是平台 Evidence & Reporting Center 应消除的部分。

## 1. 回答用户问题：能否基于 crm_regression 减少重复开发？

**能，但收益集中在执行与证据层，整体约节省 15–20% 的工作量，而不是一半。**

| Blueprint 层 | 可复用的现有资产 | 复用程度（估计） | 说明 |
|---|---|---:|---|
| L1 Frontend | `quality/dashboard.html`（静态） | ~5% | 仅可参考指标口径 |
| L2 Backend / API | 无 | 0% | 新建 FastAPI + PostgreSQL |
| L3 Connector Gateway | `db/sqlquery_client.py`、`db/kibana_client.py`、`core/api_client.py`、`core/auth.py`（Keycloak） | ~25% | 客户端逻辑可搬，凭证管理 / 多租户 / 审计需新建 |
| L4 AI Agents | `acceptance_criteria.yaml` 结构、`core/bdd.py`、`failure_analysis.py` 规则 | ~10% | 规则分类器可作 Agent D 的确定性前置层 |
| L5 Execution Engine | pytest + Playwright + POM + API 层 + `evidence.py` + `scope.py` + `readonly.py` + rerun | **~60%（Web/API）/ 0%（Android）** | 最大的复用点 |
| L6 Worker / Scheduler | `deploy_watch.py`、launchd 调度 | ~10% | 触发逻辑可复用，队列 / Worker 需新建 |
| L7 Evidence & Reporting | `results.json` 格式、`pdf_report.py`、`quality/store.py`、`mailer.py`、`redact.py` | **~45%** | 数据模型需迁移到 PostgreSQL + Object Storage |
| L8 Security | `readonly.py`、`redact.py`、PROD 只读规则 | ~15% | 多租户隔离、凭证加密、RBAC 需新建 |

**正确的复用方式**：不要把 crm_regression 的代码"吸收"进平台，而是把它定义为 **collection 租户的 Runner Pack**。平台只认一份 **Runner Contract**：

- 输入：`execution_id`、tenant / project、环境、选择条件（story / AC / layer / scope）、只读标志
- 输出：`results.json`（现有字段：`nodeid, story, acs, layer, account, outcome, reruns, steps, expected, message, shots, db, api_summary, t_start, t_end ...`）+ 证据目录

这样 crm_regression **不需要修改**：由一个独立的包装层（`collection-runner-pack`）读取 job、调用 `run_regression.py`、把 `results.json` 转换为 Contract（v2 更新，详见 `AI_QE_RUNNER_CONTRACT_SPEC.md` 第 8 节）。平台对其他客户也只要求同一个 Contract。

## 2. 八层架构审查（Part 6.5 的 12 个问题）

| # | 问题 | 结论 |
|---|---|---|
| 1 | 八层是否合理 | **逻辑分层合理，部署分层过度**。八层应是代码模块边界，不应是八个服务。 |
| 2 | 是否过度设计 | 是。首月同时做 Celery、LangGraph、5 个 Connector、Appium、Allure、PDF、Dashboard 13 个页面，单人不可能达到可测试质量。 |
| 3 | 是否需要 LangGraph | **首版不需要**。流程是线性的 10 步业务流 + 人工审批节点，用数据库中的状态机即可；LangGraph 带来的是额外抽象与调试成本。 |
| 4 | 是否先用 Deterministic Workflow Engine | **是**。`agent_workflows` 表 + 显式状态 + 每步幂等 + 人工审批闸门；每步 LLM 调用是"一个函数"，不是自主 Agent。 |
| 5 | 第一天是否引入 Redis + Celery | **否**。首版用 PostgreSQL 作任务队列（`SELECT ... FOR UPDATE SKIP LOCKED`），Worker 主动拉取。任务量（每天几十次 run）远低于需要 Celery 的规模。保留 `JobQueue` 接口，45 天后再换。 |
| 6 | 是否需要独立 Object Storage | **需要**，但用 MinIO（S3 API）本地起步。截图 / PDF / 日志不应进 PostgreSQL；现有单次 run 的截图目录即可达数十 MB。 |
| 7 | PostgreSQL 是否够用 | **足够**，且应使用 Row-Level Security（RLS）做租户隔离第二道防线。 |
| 8 | Worker 如何隔离 | 每租户独立 Worker 进程 + 独立容器 + 独立凭证；Worker 只持有本租户的短期执行令牌；证据只上传到本租户前缀。 |
| 9 | Agent 与 Connector 如何通信 | Agent **不调用外部系统**。Workflow Engine 先通过 Connector Gateway 取数据（带审计），把脱敏后的数据作为上下文交给 LLM；LLM 输出只能是结构化 JSON，再由引擎决定下一步。 |
| 10 | 如何避免跨客户泄露 | 三道防线：API 层从认证令牌推导 tenant（不信前端）；Repository 层强制 `tenant_id` 过滤；PostgreSQL RLS。另加：Object Storage 按租户前缀 + 独立 bucket policy；LLM 每次调用只放单租户数据；日志脱敏。 |
| 11 | 是否需要 Control Plane + Customer-side Worker | **需要（设计上），但首月只做一种部署：Worker 与平台同机或同网**。Worker 协议从第一天就做成"出站拉取"（Worker → 平台 HTTPS），这样日后放进客户网络无需改协议。collection 本身就是这种情况：UAT、SQL Query、Kibana 都在公司 VPN 内。 |
| 12 | 是否有更简单的实现方式 | 有，见第 3 节。 |

## 3. 推荐架构（优化后）

**Modular Monolith Control Plane + Pull-based Tenant Runner + Runner Pack 复用**

```
┌──────────────────────── Control Plane（一个 FastAPI 进程 + React SPA）────────────────────────┐
│ auth / tenants / rbac / audit │ projects / requirements / test design │ executions / evidence │
│ workflow engine（DB 状态机）  │ connector gateway（凭证 vault + 审计） │ reports / approvals    │
│ llm gateway（Claude API，结构化输出，脱敏，token 计量）                                        │
└───────────────┬─────────────────────────────────────────────┬────────────────────────────────┘
          PostgreSQL（RLS） + job 表                    MinIO（证据 / 报告，按租户前缀）
                │  ▲ HTTPS 出站拉取 job / 上传 results.json + 证据
                ▼  │
┌──────── Tenant Runner（每租户一个，容器；可部署在客户网络）────────┐
│ runner agent：拉 job → 调用 Runner Pack → 上传结果 → 心跳         │
│ Runner Pack（collection = crm_regression：pytest + Playwright）   │
│ 只持有本租户的 UAT 账号 / SQL Query 只读凭证 / Kibana 会话         │
└──────────────────────────────────────────────────────────────────┘
```

设计要点：

- **一个后端进程、模块边界清晰**：`tenancy`、`connectors`、`workflow`、`execution`、`evidence`、`reporting`、`security` 七个 Python 包，模块之间只通过 service 接口调用，日后可拆。
- **Runner Pack 是插件**：collection 用现有 crm_regression；新客户可以是新的 pytest 仓库（Web / API / Appium 均可），只要遵守 Runner Contract。
- **AI 只做"生成"和"解释"，从不做"判定"**：Pass / Fail 只来自 pytest 断言；Agent D 输出的分类必须引用证据 ID，否则落入 `UNKNOWN`。
- **高风险动作统一经 `approval_records`**：创建正式 Jira Bug、推送代码、对 UAT 写数据、接入新 Connector。
- **执行环境首选 Web + API**（与 collection 一致），Appium 作为第二种 Runner Pack 在 MVP-45 加入。

## 4. 与原 Blueprint 的主要差异

| 原设计 | 调整 | 原因 |
|---|---|---|
| Android Appium 第一优先 | Web/API（Playwright + pytest）第一，Appium 第二 | 试点 collection 是 Web；Android 环境本机未就绪 |
| Redis + Celery 从 Phase 7 | PostgreSQL 队列，接口预留 | 规模不需要；少一套运维 |
| LangGraph | DB 状态机 | 可追溯、可恢复、易测试 |
| Allure 作为核心报告 | 平台自有报告为主，Allure 作为附件 | 现有 PDF / results.json 已满足 Jira 交付格式 |
| 5 个 Connector 全部 Phase 2 | Jira + GitHub + SQL Query（DB）先行，Kibana 次之，CI/CD 延后 | Kibana 无 service key；CI/CD 非 MVP 必需 |
| 平台生成并执行新脚本 | 首版只生成"脚本草稿 + PR 建议"，人工合并后才执行 | 满足"不得未经审批修改代码" |

## 5. 新项目接入设计（Project Onboarding）

### 5.1 目标与边界

目标：平台开发完成后，新增项目**尽量不修改平台核心代码**即可开始使用。

边界（如实说明）：

- 需求分析、测试设计（Agent A / B）对新项目**开箱即用**：只要需求系统 Connector 可连通。
- 真实执行**必须有项目专属的测试代码**（定位器 / POM、API 封装、被测系统登录、测试数据与账号、环境地址），即 Runner Pack。平台只能加速它（模板 + Agent C 草稿 + 人工审核），不能省略它，否则违反"Pass / Fail 必须来自真实断言"。
- 遇到平台尚不支持的外部系统或运行环境，需要新增**插件**，但不改核心代码。

### 5.2 三类接入

| 类型 | 判定条件 | 平台代码 | 接入工作量（估计） | 示例 |
|---|---|---|---|---|
| **A. 纯配置接入** | 外部系统类型、Runner Pack 均已存在 | 不改 | 0.5–1 天 | collection 租户下新增 CAS 项目，复用 crm_regression 或其同构仓库 |
| **B. 新 Runner Pack 接入** | 外部系统类型已支持，被测系统是新的 | 不改 | 首批可用用例 3–10 天，之后按 Story 增量 | 另一 Web / API 产品；外部客户的系统 |
| **C. 插件扩展接入** | 需要新的 Connector 类型 / Runner 适配器 / 运行环境 | 新增插件，核心不改 | 每个插件 1–3 天 + 测试 | GitLab、Grafana / Loki、SkyWalking、Azure DevOps、Java/TestNG 结果适配、iOS |

以公司现有环境举例，GitLab Connector 与 Grafana / SkyWalking 日志 Connector 是最可能最先出现的 C 类需求。

### 5.3 支撑"不改核心"的五个扩展点

#### (1) Connector 插件注册

```python
# connectors/plugins/<kind>/__init__.py
class GitLabConnector(Connector):
    kind = "gitlab"
    category = "scm"                      # requirement | scm | database | logs | ci
    config_schema = GitLabConfig           # Pydantic：base_url、project 路径等
    credential_schema = GitLabCredential   # 加密存储，字段级说明
    def health(self) -> HealthResult: ...
    def operations(self) -> dict[str, Risk]: ...   # 白名单 + 风险级别
    def call(self, op, args, ctx) -> ConnectorResult: ...
```

- 通过 Python entry point（`ai_qe.connectors`）发现插件；平台按 `category` 提供统一能力接口（例如 `scm.get_pull_request`、`logs.search`），Agent / 工作流只依赖能力接口，不依赖具体厂商。
- 新插件必须通过同一套**Connector 合规测试套件**（健康检查、白名单、审计、跨租户拒绝、只读验证）才能启用。

#### (2) Runner Contract（带版本）

| 字段 | 说明 |
|---|---|
| `contract_version` | 例如 `1.0`；平台同时支持当前与上一主版本 |
| 输入 `job.json` | `execution_id`、tenant / project、环境、选择条件（story / AC / layer / tags）、`read_only`、超时 |
| 输出 `results.json` | 每个结果：`nodeid`、`story`、`acs[]`、`layer`、`account`、`outcome`、`attempt` / `first_attempt_outcome`、`steps`、`expected`、`message`、`duration`、证据引用 |
| 证据目录 | `screenshots/`、`api/`、`db/`、`logs/`，平台计算 sha256 并上传 |
| 退出码 | 0 = 执行完成（无论有无失败）、2 = 被测环境不可用、3 = 配置错误、4 = 认证过期 |

- 任何语言 / 框架只要遵守 Contract 即可接入；非 pytest 框架提供一个**结果适配器**（例如 JUnit XML → `results.json`），适配器属于 C 类插件。
- crm_regression 的 `results.json` 字段与 Contract 基本对应；经包装层转换后作为 v1.0 的参考实现（正式 Schema 见 `AI_QE_RUNNER_CONTRACT_SPEC.md`）。

#### (3) 租户 / 项目规则配置（Policy as Config）

把目前写在 collection 代码和工作习惯里的规则变成每个项目可配置的策略，由平台在调度和 Connector 层强制执行：

```yaml
# project policy 示例（collection）
environments:
  uat:  { allowed: true,  writes: opt_in }      # UAT 写用例需显式选择
  prod: { allowed: false }                       # 平台首版不接 PROD
accounts:
  create_new_test_accounts: false                # 不得新建测试账号
  max_parallel_sessions_per_account: 1
jira:
  post_as: requesting_user                       # 评论以本人身份提交
  create_bug_requires_approval: true
  report_language: en
data:
  send_to_llm: redacted_only
  real_customer_data_in_reports: masked
evidence:
  retention_days: 180
```

新项目接入时从模板复制并修改；**策略缺失时取最严格默认值**（只读、禁止写、全部审批）。

#### (4) Runner Pack 模板（Cookiecutter 式）

提供一个从 crm_regression 提炼、去掉 collection 专有内容的模板仓库：

```
runner-pack-template/
├── runner.yaml            # contract_version、入口命令、支持的 layer、所需凭证名
├── config/                # 环境地址、账号引用（只放引用，不放密码）
├── locators/ pages/ api/  # 空骨架 + 示例
├── core/                  # evidence / readonly / redact / scope（从 crm_regression 抽取为可安装包）
├── features/ tests/       # 示例 Gherkin + step
└── data/acceptance_criteria.yaml
```

- `core/` 中的 `evidence.py`、`readonly.py`、`redact.py`、`scope.py`、`bdd.py` 抽成独立 Python 包（例如 `aiqe-runner-kit`），crm_regression 与新 Runner Pack 共用，避免再复制一份。
- Agent C 在模板上生成首批用例草稿，人工审核合并。

#### (5) 接入自检（Onboarding Check）

项目状态从 `CONFIGURING` → `CHECKING` → `READY` 才允许执行。自检项目（全部自动、全部留证据）：

| # | 检查 | 通过标准 |
|---|---|---|
| 1 | 每个 Connector 健康检查 | 全部 OK |
| 2 | DB 只读验证 | 写语句被网关拒绝，且绕过网关时被数据库账号拒绝 |
| 3 | 跨租户访问 | 其他租户用户访问本项目全部 403 |
| 4 | Runner 连通 | Runner 心跳正常，版本兼容 `contract_version` |
| 5 | 冒烟执行 | Runner Pack 的 `@smoke` 用例在目标环境真实执行并回传合法 `results.json` |
| 6 | 策略完整 | 项目策略字段齐全或已落到最严格默认值 |
| 7 | 凭证范围 | Token 权限不超过所需范围（例如 Jira 只读 + 评论） |

### 5.4 接入流程

```
1. 建租户 / 项目（选模板：Web+API / API-only / Mobile）
2. 配 Connector + 凭证（需求、代码、DB、日志）  ──► 自检 1–3、7
3. 填项目策略（从模板复制）                    ──► 自检 6
4. 部署 Tenant Runner（平台同网或客户网络，出站 HTTPS）
5. 关联 Runner Pack 仓库（已有 / 从模板新建）  ──► 自检 4–5
6. READY：从 Jira Story 开始 AI 分析 → 用例审核 → 执行 → 报告
```

### 5.5 对开发计划的影响

| 扩展点 | 进入哪个阶段 | 增加工作量 |
|---|---|---|
| Connector 插件注册 + 合规测试套件 | MVP-30（P2 中直接按插件方式实现，几乎不增加） | +0.5 天 |
| Runner Contract v1.0 带版本 | MVP-30（Day 1–2 契约冻结） | 0 |
| 项目策略配置（最小集：环境、写开关、审批、LLM 脱敏） | MVP-30 | +1 天 |
| 接入自检（1–5 项） | MVP-30 末尾或 MVP-45 | +1 天 |
| `aiqe-runner-kit` 抽包 + Runner Pack 模板 | MVP-45 | +2 天 |
| 跨厂商能力接口（scm / logs 抽象）与 GitLab 等插件 | MVP-45 / Production-60+ | 每插件 1–3 天 |

MVP-30 合计约增加 2.5 个工作日，会让原本已经很紧的 30 天计划更紧。建议把"接入自检"和"策略配置的完整版"放到 MVP-45，MVP-30 只保留插件化的 Connector 与带版本的 Contract（这两项几乎不增加工作量，但决定以后是否需要改核心代码）。

### 5.6 验证方式（平台做成后）

用**第二个真实项目**验证"不改核心"是否成立，而不是只用 Synthetic 租户：

1. 记录接入过程中对平台核心代码的改动行数，目标 = 0（插件和配置除外）。
2. 记录 A / B / C 类接入的实际耗时，与 5.2 节估算对比。
3. 若需要改核心，记入风险登记并回补扩展点。

## 6. 剩余风险（架构层面）

- Runner Contract 需在 Day 2 冻结，否则执行、证据、报告三条线会反复返工。
- RLS + 应用层双重过滤需专门的越权测试集（见风险登记 R-04）。
- 把公司 UAT 数据（含客户个人信息）送往外部 LLM 需公司数据合规批准（R-01），这是 AI 层最可能的阻塞项。

## 7. v2 更新：目标架构与可持续接入（2026-12-29）

本节是第 3、5 节的正式化版本。第 5 节描述的是方向，本节给出最终形态，并指向各专项文档。

### 7.1 目标架构（最终形态）

```
                         中央 AI QE Control Center（所有客户共用）
   ┌──────────────────────┬──────────────────────┬──────────────────────┬──────────────────────┐
   │ 共享 Agent 模板        │ 可扩展 Connector      │ 平台核心               │ 证据中心 / 报告         │
   │ 需求分析 · 测试设计 ·   │ GitHub · Jira ·       │ 租户 · RBAC · 审计 ·   │ 追溯链 · 交付报告 ·      │
   │ 失败诊断 · 质量评估     │ GitLab · DB · 日志 …   │ 配置引擎 · 接入流程     │ 兼容矩阵               │
   └──────────────────────┴──────────────────────┴──────────────────────┴──────────────────────┘
              │ 签名 job（Worker 出站领取）            ▲ 签名结果 + 证据（预签名 URL，租户前缀）
   ┌──────────▼───────────┐ ┌──────────────────────┐ ┌──────────────────────┐
   │ Customer A           │ │ Customer B           │ │ Customer C           │
   │ Collection · Web/API │ │ Banking · Mobile/API │ │ Fintech · Web/API    │
   │ Runner Pack A        │ │ Runner Pack B        │ │ Runner Pack C        │
   │ Worker A · 凭证 A     │ │ Worker B · 凭证 B     │ │ Worker C · 凭证 C     │
   │ 证据 A · 配置 A       │ │ 证据 B · 配置 B       │ │ 证据 C · 配置 C       │
   └──────────────────────┘ └──────────────────────┘ └──────────────────────┘
          独立客户隔离：权限、凭证、Worker、证据互不可见
```

| 共享（一套代码，所有客户复用） | 每个客户 / 项目独立 |
|---|---|
| 平台核心、Agent 模板、Connector 插件目录、结果适配器、报告模板、接入流程与自检 | Runner Pack（唯一需要按项目开发的部分）、Worker、凭证、证据、配置（含业务规则） |

### 7.2 五个扩展机制与专项文档

| 机制 | 解决的问题 | 文档 |
|---|---|---|
| Runner Contract + Runner Pack 插件 | 任何语言 / 框架接入执行，不改核心；Runner 无法冒充其他租户 | `AI_QE_RUNNER_CONTRACT_SPEC.md` |
| 插件体系（SDK、能力接口、合规测试、签名、版本） | Connector / 适配器 / 报告模板按插件增加 | `AI_QE_PLUGIN_ARCHITECTURE.md`、`AI_QE_CONNECTOR_ARCHITECTURE.md` 第 7 节 |
| Tenant & Project 配置引擎 | 客户差异全部配置化，安全字段 Strictest Wins | `AI_QE_TENANT_CONFIGURATION_SPEC.md` |
| Customer-side Worker | 在客户网络执行；中央无法绕过本地策略访问客户内网 | `AI_QE_CUSTOMER_WORKER_ARCHITECTURE.md` |
| 接入流程 + 自检 C1–C8 + 兼容回归 | 新客户标准化接入；任何升级可验证 | `AI_QE_CUSTOMER_ONBOARDING_WORKFLOW.md` |

### 7.3 对第 3 节推荐架构的修订

| 第 3 节原设计 | v2 修订 |
|---|---|
| Connector Gateway 是平台内模块 | 保留，但 Connector 改为插件，Gateway 只依赖 SDK 中的能力接口；内网系统的 Connector 在 Worker 侧运行 |
| Tenant Runner 拉取 job | 升级为带证书身份、签名 job、本地策略闸门的 Customer-side Worker |
| crm_regression 加参数接入 | 改为独立包装层，**crm_regression 零修改** |
| 项目规则（v1 第 5.3 节示例） | 正式化为分层配置引擎（Tenant / Project / Environment）与 JSON Schema 注解 |

### 7.4 "不修改核心代码"的边界（如实说明）

- 同技术栈新客户、已有类别的新 Connector、能输出 JUnit / Allure 的新框架、新报告版式：**不改核心**。
- 全新能力类别（SDK 中没有对应接口的外部系统类型）：需要 SDK MINOR 版本新增接口，以及使用它的工作流步骤 —— 这是唯一会触及核心的情况。
- 每个新被测系统都需要自己的 Runner Pack（测试代码），这是测试开发工作，不能由平台消除。

### 7.5 成本影响

新增架构净增约 26 个工作日，全部 Phase 1–8 约 83 个工作日；MVP 改为两段式（M1 可插拔底座约 33–36 天、M2 AI QE MVP 约 47 天）。详见 `AI_QE_DEVELOPMENT_EFFORT_ESTIMATE.md` 第 7 节与 `AI_QE_MVP_SCOPE_RECOMMENDATION.md` v2 节。
