# AI QE Platform — Final Feasibility Assessment

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29 · PENDING INDEPENDENT REVIEW
> 本文件汇总其余九份文档。所有百分比基于：1 名工程师 + Claude Code、6 h/天全职、复用 crm_regression、collection 为试点租户。

## Executive Summary

| 指标 | 评估 | 依据 |
|---|---:|---|
| 总体技术可实现性 | **85%** | 所有组件为成熟技术；扣分来自外部授权（LLM 合规、Kibana key）、Android 环境、独立安全审查 |
| 30 天核心 MVP（MVP-30）完成概率 | **40%** | MVP-30 需约 30 个工作日（6 h/天），30 日历日最多 26 个工作日；且需 Day 0 依赖全部就位（各依赖按时概率 0.6–0.8） |
| 30 天全部 8 Phase 完成概率 | **≤ 5%** | 复用后仍需约 57 个工作日（不含 Appium），是可用时间的 2.2 倍；Phase 8 还需独立审查 |
| 45 天增强 MVP（MVP-45）完成概率 | **55%** | 约 38 个工作日可用（6 天/周），MVP-30 + MVP-45 合计约 42 个工作日；Appium 取决于被测 App 与设备 |
| 生产就绪预计周期 | **约 4–6 个月**（单人全职） | 57 个工作日开发 + 独立安全审查、渗透测试、备份恢复演练、SSO / KMS、客户侧部署 |
| 若维持现状（每天约 3 h） | 所有周期约 × 2 | 当前每天仍有 collection 票务测试 |

**基于 crm_regression 能否减少重复开发？** 能。预计节省约 **17 个工作日（≈ 23%）**，集中在执行引擎（P4）、失败分析（P5）、证据与报告（P6）。平台底座（多租户、RBAC、Connector Vault、Worker、安全）无法复用，必须新建。复用方式是把 crm_regression 作为 collection 的 **Runner Pack**，通过 Runner Contract（`results.json` + 证据目录）接入，而不是把它的代码搬进平台。

**做成后能否按现有 collection 使用测试？** 能，而且是最合适的试点：真实 UAT、真实 Jira、41 个 Story 的人工 AC 与 479 个用例 / Scenario 可作为 AI 输出的"标准答案"，已发布的报告（例如 PROJ-675）可作为报告统计的回归基线。具体验收场景见 MVP Scope 文档。

### 最大五项风险

1. **R-03 范围过大**：30 天做 8 个 Phase 必然牺牲测试与安全质量。
2. **R-02 投入时间**：非脱产时周期翻倍。
3. **R-01 LLM 数据合规 / API Key**：AI 层的唯一硬阻塞。
4. **R-04 多租户隔离漏洞**：一旦发生即跨客户泄露，必须从 Day 3 开始自动化测试。
5. **R-05 / R-07 内网系统认证**：Kibana 与 SQL Query 只有会过期的 SSO 会话，无服务账号。

### 最推荐的架构

**Modular Monolith Control Plane（FastAPI + PostgreSQL RLS + MinIO + DB 状态机工作流 + PG 任务队列）+ 出站拉取的 Tenant Runner + 可插拔 Runner Pack（collection = crm_regression）**。不在首版引入 LangGraph、Celery / Redis、微服务。

### 最终推荐的开发路线

契约冻结（D1–2）→ 多租户底座 + 隔离测试（D3–6）→ 3 个 Connector（D7–10）→ 执行薄切接入 crm_regression（D11–13）→ 历史导入与报告（D14–15）→ Agent A / B（D16–19）→ Agent D 与 Bug 审批（D20–22）→ 安全子集（D23–24）→ 回归与文档（D25–26）→ MVP-45（Agent C、Appium、Kibana、调度）→ Production-60+。

## 6.3 概率计算

| # | 目标 | 概率 | 计算逻辑 | 置信度 |
|---|---|---:|---|---|
| 1 | 30 天完成全部 8 Phase | ≤ 5% | 需求 57 工作日 vs 可用 22–26；即便 Best-case 45 天仍超出；Phase 8 独立审查不受开发者控制 | 高 |
| 2 | 30 天完成核心 E2E MVP | 40% | 需求约 30 工作日 vs 可用 26 → 需约 15% 的效率超预期（单独约 0.55）× Day 0 依赖就位（Jira 0.8 × LLM 合规 0.7 ≈ 0.56，部分可用 Synthetic 绕过，折算约 0.75） ≈ 0.4 | 中 |
| 3 | 30 天完成基础多租户平台（P1 + P2 + 隔离测试） | 75% | 约 14 工作日，余量充足；主要风险为 Jira 授权 | 中高 |
| 4 | 30 天达到真实客户试运行条件 | collection 内部试点 30%；外部客户 ≤ 5% | 内部试点 = MVP-30 完成且 E2E-1 ~ E2E-4 通过；外部客户还需客户侧部署、合同、安全审查 | 中 |
| 5 | 30 天达到成熟企业生产就绪 | < 2% | 需要 KMS、SSO、渗透测试、备份恢复演练、运维值守 | 高 |

## 6.4 Feature-Level Feasibility

| 功能 | 评级 | 说明 |
|---|---|---|
| Multi-Tenant Isolation | Achievable with Limitations | RLS + 应用层可做到；"已证明安全" 需独立审查 |
| Jira Integration | Fully Achievable | 依赖 Token / OAuth 批准 |
| GitHub Integration | Fully Achievable | 读取即可；写走审批 |
| Database Read-only Access | Fully Achievable | 复用 `readonly.py` + 只读实例 |
| Kibana Integration | High Risk | 无 service API key |
| AI Requirement Analysis | Achievable with Limitations | 需原文引用校验；质量需人工审核 |
| AI Test Case Generation | Achievable with Limitations | 有 479 个用例作对照；需人工审核 |
| Appium Automation | Not Recommended for MVP | 无被测 App / 设备；移至 MVP-45 |
| API Automation | Fully Achievable | 现有 `api/` 层 |
| Web Automation | Fully Achievable | 现有 Playwright + POM（collection 的主力） |
| AI Failure Analysis | Achievable with Limitations | 规则层可靠；LLM 层需证据引用；日志受 Kibana 限制 |
| Allure Integration | Fully Achievable（可选） | 加 `allure-pytest` 即可，非必需 |
| Distributed Workers | Partial Implementation Only | MVP 单 Runner + PG 队列 |
| Scheduler | Partial Implementation Only | deploy_watch 已有；平台化放 MVP-45 |
| Evidence Management | Fully Achievable | 现有格式 + MinIO |
| PDF Reports | Fully Achievable | 现有 `pdf_report.py` |
| Security Audit | Partial Implementation Only | 自测可做，独立审查需人工 |
| Client-side Worker Deployment | Partial Implementation Only | 协议首版即支持，正式部署在 MVP-45 / Production |

## Q1–Q8

**Q1：按照当前架构，一个月内完成 Phase 1–8 是否现实？**
不现实。复用后仍需约 57 个工作日（1 人全职 6 h/天），概率 ≤ 5%。

**Q2：最合理的 30 天交付范围？**
MVP-30：多租户底座 + Jira / GitHub / 只读 DB Connector + Agent A / B（人工审核）+ 以 crm_regression 为 Runner Pack 的真实 Web / API 执行 + 证据追溯 + 规则 + LLM 失败分析与 Bug 草稿（审批）+ 代码计算的交付报告 + 隔离 / 只读 / 凭证 / 注入安全子集。即便如此，30 天完成概率约 40%。

**Q3：技术可行但时间不足的功能？**
Celery 分布式调度与配额、Agent C 自动生成脚本、Appium、Kibana 关联、Allure、高级 Dashboard、Secret 自动轮换、性能 / 故障注入 / 备份恢复测试、客户侧 Worker 正式部署。

**Q4：存在外部依赖、可能阻塞的功能？**
AI 全部能力（LLM API Key + 数据合规）、Jira（Token / OAuth）、Kibana（API Key）、SQL Query（服务账号）、Android（被测 App + 设备）、Phase 8 验收（独立审查）、外部客户试运行（客户网络与合同）。

**Q5：推荐架构？**
Modular Monolith Control Plane + 出站拉取的 Tenant Runner + 可插拔 Runner Pack；PostgreSQL（RLS）+ MinIO；DB 状态机工作流；PG 队列（接口预留，日后换 Celery）。商业化扩展点：Runner Pack 插件化、租户级 bucket、GitHub App / Jira OAuth App、SSO、计量表（`llm_calls`、`jobs`）。

**Q6：一个工程师借助 Claude Code 最现实的周期？**
- MVP-30：约 30 个工作日（≈ 6 周，5 天/周）
- 全部 Phase 1–8（不含 Appium）：约 57 个工作日（≈ 11–12 周）；含 Appium 约 63
- 生产就绪：约 4–6 个月
- 若每天仅 3 h：以上全部 × 2

**Q7：服务 3–5 家企业客户还缺什么？**
1. 客户侧 Runner 的打包、升级、签名与远程诊断；2. 每租户独立 bucket / 加密密钥（BYOK 选项）；3. GitHub App、Jira OAuth App 代替个人 Token；4. Enterprise SSO 与客户方用户的只读门户；5. 每租户配额、成本计量与 LLM 用量隔离；6. 数据保留 / 删除 / 导出流程（合同终止时）；7. 多客户并行时的工程师工作台（跨租户待办、SLA 提醒）；8. 新客户的 Runner Pack 模板与接入手册（collection 依赖大量专有知识，如临时角色、不得新建账号、PROD 只读规则——这些需要变成租户级"规则配置"而不是写在代码里）；9. 运维值守、告警与事故流程；10. 独立安全审查与合规材料。

新项目能否不改平台直接接入：同类项目只需配置；新系统需新写 Runner Pack（平台不改）；新类型外部系统 / 运行环境需新增插件（核心不改）。扩展点与接入自检见 `AI_QE_PLATFORM_ARCHITECTURE_REVIEW.md` 第 5 节。

**Q8：推荐开发顺序与每个 Phase 完成标准**
见 `AI_QE_30_DAY_DEVELOPMENT_PLAN.md` 第 2 节（每个交付块的完成标准）与 `AI_QE_MVP_SCOPE_RECOMMENDATION.md`（MVP-45、Production-60+）。所有 Phase 的状态最高只能由 Claude 标到 TESTED / PENDING INDEPENDENT REVIEW，ACCEPTED 由人工复核者给出。

## 文档清单

1. `AI_QE_PLATFORM_ARCHITECTURE_REVIEW.md`：现状盘点、复用分析、架构审查、推荐架构、新项目接入设计（第 5 节）
2. `AI_QE_PHASE_FEASIBILITY_MATRIX.md`：Phase 可行性矩阵与百分比依据
3. `AI_QE_30_DAY_DEVELOPMENT_PLAN.md`：MVP-30 日程与完成标准
4. `AI_QE_TECHNICAL_RISK_REGISTER.md`：20 项风险、依赖关系、Day 0 Checklist
5. `AI_QE_DATABASE_ARCHITECTURE.md`：实体评估、表结构、凭证、隔离、存储划分
6. `AI_QE_CONNECTOR_ARCHITECTURE.md`：Gateway 设计与各 Connector 评估
7. `AI_QE_AGENT_WORKFLOW_DESIGN.md`：状态机、五个 Agent 规格、评测
8. `AI_QE_MVP_SCOPE_RECOMMENDATION.md`：MVP-30 / 45 / Production-60+ 与 collection 验收方案
9. `AI_QE_DEVELOPMENT_EFFORT_ESTIMATE.md`：逐 Phase 工作量、四种团队模式
10. `AI_QE_FINAL_FEASIBILITY_ASSESSMENT.md`：本文件

### v2 新增文档（2026-12-29：可持续接入架构）

11. `AI_QE_RUNNER_CONTRACT_SPEC.md`：Runner Contract v1.0 与 JSON Schema、Collection Runner Pack
12. `AI_QE_PLUGIN_ARCHITECTURE.md`：目标架构总览、插件类型、SDK、隔离、版本
13. `AI_QE_TENANT_CONFIGURATION_SPEC.md`：分层配置、Strictest Wins、Tenant / Project 归属
14. `AI_QE_CUSTOMER_WORKER_ARCHITECTURE.md`：客户侧 Worker 身份、签名 job、本地策略、回传、升级、撤销、审计
15. `AI_QE_CUSTOMER_ONBOARDING_WORKFLOW.md`：11 步接入流程、自检 C1–C8、兼容回归

> v2 对本文结论的影响：全部 Phase 1–8 由约 57 增至约 83 个工作日；30 天内完成原 MVP-30 + 可插拔底座的概率约 10%，改为两段式（M1 约 33–36 天、M2 约 47 天）。上文 Executive Summary 的数字为 v1，以 `AI_QE_DEVELOPMENT_EFFORT_ESTIMATE.md` 第 7 节为准。

评估到此结束：未进入 Phase 1，未创建业务系统，未修改任何外部系统。
