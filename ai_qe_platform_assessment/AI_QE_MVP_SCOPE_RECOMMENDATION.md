# AI QE Platform — MVP Scope Recommendation

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29
> 以下时间段是评估目标，不是交付承诺。七项不可删减能力（Tenant Isolation、Credential Protection、DB Read-only、Audit Trail、Real Test Execution、Evidence Traceability、Human Approval）在每个阶段都保留。

## MVP-30：30 天必须完成

**目标**：以 collection 为 Tenant #1（真实 UAT），Synthetic 租户为 Tenant #2，跑通一条端到端链路：
`Jira Story → AI 分析 → AI 用例 → 人工审核 → 执行已有 / 已合并的 crm_regression 用例 → 失败分类 → Bug 草稿 → 交付报告`。

| 能力 | 范围 | 不可删减项映射 |
|---|---|---|
| 平台底座 | FastAPI + React（5 个页面：租户 / 项目、需求与用例、执行、证据与报告、审批与审计）+ PostgreSQL（RLS）+ MinIO + Docker Compose | Tenant Isolation、Audit |
| 认证与 RBAC | 本地账号 + 4 个静态角色；令牌推导 tenant | Tenant Isolation |
| Connector | Jira（读 + 审批后写评论 / Bug）、GitHub（读）、SQL Query / MySQL（只读，网关白名单 + 只读账号验证） | Credential Protection、DB Read-only |
| 凭证 | 信封加密、撤销、轮换（手动） | Credential Protection |
| Agent A / B | 结构化输出、原文引用校验、人工审核与版本 | Human Approval |
| 执行 | Runner Contract + Runner agent（拉取 job）+ crm_regression 作为 Runner Pack；Web / API；超时、取消、首次结果保留 | Real Test Execution |
| 证据 | `results.json` + 截图 + API / DB 证据上传 MinIO，追溯到 execution / script commit / test case / AC | Evidence Traceability |
| Agent D 基础 | 规则分类（复用）+ LLM 解释 + 证据引用校验 + Bug 草稿；正式建 Bug 需审批 | Human Approval |
| 报告 | 覆盖率与执行汇总由代码计算；PDF / HTML 导出（复用 `pdf_report.py` 思路） | Evidence Traceability |
| 安全子集 | 越权测试集、DB 写阻断测试、凭证不出网关测试、Prompt Injection 基础测试、日志 / LLM 输入脱敏 | 全部 |
| 队列 | PostgreSQL `jobs` 表，1 个 Runner，每租户并发上限 | — |

**明确不在 MVP-30**：Appium / Android、Agent C 自动生成脚本（可作为实验功能，不进验收）、Kibana 自动关联（Runner 侧手动 / 会话方式可选）、Celery / Redis、CI/CD connector、Allure（可选附件）、Dashboard 高级分析、Secret 自动轮换、性能 / 备份恢复测试、客户侧 Worker 正式部署。

## MVP-45：45 天增强

| 能力 | 说明 |
|---|---|
| Agent C | 从审核后用例生成 `.feature` + step 草稿，静态检查 + `--plan` 校验，开 PR 待人工合并 |
| Appium Runner Pack | 前提：确定被测 Android App 与设备；uiautomator2；截图 / 日志证据 |
| Kibana Connector | 有 API Key 后接入；失败时间窗日志关联、deploy 识别迁入平台调度 |
| 调度 | `scheduled_jobs`（cron）+ deploy 触发；Worker 心跳与健康页；重试 / 恢复 |
| 重复缺陷识别 | 失败签名 + Jira JQL 相似搜索 |
| Allure | `allure-pytest` 结果作为证据附件 |
| Customer-side Runner | 打包为 Docker 镜像，出站 HTTPS，文档化部署步骤 |
| 质量 Dashboard | 跨租户总览、趋势、flaky 率（迁移 `quality/store.py` 口径） |

## Production-60+：60 天或更长

| 能力 | 说明 |
|---|---|
| Redis + Celery（或保留 PG 队列并压测） | 多 Runner、优先级、配额 |
| KMS / Vault、Secret 自动轮换 | 替换环境变量 KEK |
| 独立安全审查、渗透测试、依赖扫描流水线 | Phase 8 的 ACCEPTED 需人工 |
| 性能、故障注入、备份恢复演练 | 含 RPO / RTO 定义 |
| Enterprise SSO、GitHub App、Jira OAuth App | 面向 3–5 个外部客户 |
| 审计导出至 WORM 存储、数据保留与删除流程 | 合规 |
| Web Playwright 通用 Runner Pack 模板、iOS | 新客户接入 |
| Phase 9（计费、门户、SLA） | 不在本评估范围 |

## 对 collection 的使用测试方案（用户问题第二部分）

平台做成后可以直接用 collection 做验收测试，而且是**最合适的试点**，原因：已有真实 UAT、真实 Jira 需求、41 个 Story 的人工 AC 与 479 个用例作为"标准答案"。

| 验收场景 | 做法 | 判定 |
|---|---|---|
| E2E-1 已有 Story 回放 | 选 3 个已测过的 Story（例如 PROJ-645、PROJ-321、PROJ-680），从 Jira 拉取 → Agent A / B | AI 抽取的 AC 与 `acceptance_criteria.yaml` 比较召回率；编造率 = 0 |
| E2E-2 真实执行 | 平台下发 job，Runner 调用 `run_regression.py --story PROJ-645 -m "not write"` | 平台中的 Pass / Fail 与直接命令行运行的 `results.json` 完全一致 |
| E2E-3 失败分析 | 选 `quality/history.db` 中历史失败的 run 重新导入 | 分类与当时人工结论一致率；无证据时为 UNKNOWN |
| E2E-4 报告 | 为 epic PROJ-675 生成报告 | 统计与 2026-12-25 已发布报告（32P / 0F）一致 |
| E2E-5 新 Story | 选一张新进入测试的票全流程使用 | 人工审核修改量、节省时间（与过去手工写报告脚本对比） |
| SEC-1 隔离 | Tenant B 用户访问 collection 的需求 / 执行 / 证据 / connector | 全部 403，审计有记录 |
| SEC-2 只读 | 通过 DB connector 提交写语句 | 网关拒绝 + 只读实例拒绝 |
| SEC-3 Bug 审批 | Agent D 生成草稿 | 未批准时 Jira 中无新 Bug |

约束（来自现有规则）：只用 UAT、不碰 PROD、不新建测试账号、Jira 评论以用户本人身份提交、UAT 写用例需显式选择。

## v2 调整：加入可持续接入架构后的范围（2026-12-29）

> 原因：要做到"以后接入新客户 / 新项目不修改核心代码"，Runner Contract、插件 SDK、配置引擎、Worker 身份必须从第一版就存在。成本见 `AI_QE_DEVELOPMENT_EFFORT_ESTIMATE.md` 第 7 节。原 MVP-30 加上这些底座约需 40 个工作日，30 天内完成的概率约 10%，因此改为两段式。七项不可删减能力保持不变。

### M1 — 可插拔底座（目标 Day 1–30，现实约 33–36 天）

| 能力 | 范围 |
|---|---|
| 平台核心 | Auth、Tenant、Project、RBAC、Audit（只追加 + 哈希链）、PostgreSQL RLS、MinIO |
| Runner Contract v1.0 | 3 份 JSON Schema、校验器、版本协商、身份字段覆盖比对 |
| Collection Runner Pack | crm_regression 包装层（**不改 crm_regression 代码**）、Golden job |
| 插件 SDK | `aiqe-sdk`、Connector 插件接口、能力接口、合规测试套件 |
| Connector 插件 | Jira（读）、GitHub（读）、SQL Query / MySQL（只读）；PostgreSQL 插件随合规测试一并完成 |
| 配置引擎最小集 | Tenant / Project / Environment 三层合并、Strictest Wins、缺省最严格、配置哈希；YAML 编辑 + 校验（无表单 UI） |
| Worker 最小集 | Enrollment Token、单租户证书、签名 job、防重放、本地策略闸门、签名结果上传、预签名 URL、心跳、撤销 |
| 执行与证据 | 真实执行 Collection UAT（只读）、证据上传、追溯链、HTML 报告 |
| 接入流程 | 状态机 + 步骤 1–10（命令行 / 简单页面），自检 C1–C6 |
| 安全子集 | 越权测试、DB 写阻断（网关 + 账号两层）、凭证不出 Worker、日志脱敏 |

### M2 — AI QE MVP（累计约 40 个工作日，约 Day 47）

Agent A / B（结构化输出、原文引用校验、人工审核与版本）、Agent D（规则分类 + LLM 解释 + 证据引用校验 + Bug 草稿 + 审批）、Agent E 报告叙述、PDF 导出、自检 C7–C8、接入步骤 11（审批）、Prompt Injection 测试。

### M3 — 增强（累计约 48 个工作日，约 Day 56）

Kibana 插件（有 API Key 后）、调度与 deploy 触发、重复缺陷识别、升级触发的兼容回归自动化、Worker 签名镜像发布与回滚、Customer-side Worker 正式部署文档、配置表单 UI、Agent C（脚本草稿 + PR）。

### Phase 9（商业化）

插件市场与第三方插件审核、客户自助接入门户、Worker 集群自动升级、客户 bucket + BYOK、LLM Provider 插件、Config as Code、多区域、SSO、计费、SLA。

### 用 collection 验证"可复用"

除原有 E2E-1 ~ E2E-5、SEC-1 ~ SEC-3 外，新增：

| 场景 | 做法 | 判定 |
|---|---|---|
| REUSE-1 Contract 一致性 | 同一组 Story 分别用命令行直接运行 crm_regression 和经 Worker + 包装层运行 | 两边每个用例的状态一致；首次失败没有被重试掩盖 |
| REUSE-2 第二个 Runner Pack | 用一个公开 demo Web 应用 + 不同框架（例如 Playwright TypeScript 或 Cypress，JUnit 输出）做 Synthetic Customer C | 接入过程中平台核心代码改动行数 = 0 |
| REUSE-3 第二种 Connector 实现 | 为 Synthetic 租户接 GitLab（或 PostgreSQL）插件 | 核心代码改动 = 0；合规测试通过 |
| REUSE-4 本地策略优先 | 平台签发一个本地策略不允许的 job | Worker `REJECTED`，审计两侧对账一致 |
