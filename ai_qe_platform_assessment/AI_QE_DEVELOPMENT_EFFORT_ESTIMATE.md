# AI QE Platform — Development Effort Estimate

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29 · 所有数字为估算，依据见各表"依据"列

## 1. 基本假设

| 假设 | 取值 | 说明 |
|---|---|---|
| 有效开发时长 | **6 h / 天**（全职投入） | 8 h 工时扣除会议、沟通、等待外部授权 |
| 实际可投入（现状） | **3 h / 天** | 用户目前每天仍承担 collection 的票务测试（见近期记录：几乎每天都有 UAT 测试与 Jira 报告）。若不脱产，所有周期 × 2 |
| 30 个日历日 | ≈ **22 个工作日**（5 天/周）或 26（6 天/周） | 下文按 22 计，并给出 26 的敏感度 |
| Claude Code 加速 | 编码 ×2.5–3；设计 / 联调 / 测试 / 等待外部系统 ×1.0–1.3 | 编码只占交付总工时约 35–40%，因此整体加速约 ×1.5–1.7，**不能把代码生成速度等同于交付速度** |
| 质量门槛 | 每个 Phase 执行 Part 9.2 的 12 项（含 E2E、故障注入、安全检查、报告） | 这部分约占每个 Phase 30–40% 的时间 |

## 2. 逐 Phase 工作量（1 名工程师 + Claude Code，6 h/天）

"无复用"= 从零按 Blueprint 实现；"复用 crm_regression"= 按 Architecture Review 第 1 节的复用方式。

| Phase | 无复用（工作日） | 复用后（工作日） | 节省 | 依据 |
|---|---:|---:|---:|---|
| P1 Core Platform（FastAPI、React、PG、Auth、Tenant、RBAC、Audit、Compose） | 7 | 7 | 0 | 无可复用代码；RBAC + 审计 + 隔离测试占一半 |
| P2 Connectors（Jira、GitHub、PG/MySQL、Kibana、Vault、Health、审计） | 9 | 7 | 2 | SQL Query / Kibana / Keycloak 客户端可搬；Kibana 无 service key 需另行方案 |
| P3 Requirement & Test Design Agents | 8 | 7 | 1 | AC yaml 结构与 BDD 模板可作输出 schema 与 few-shot 样本 |
| P4 Automation & Execution（Web/API） | 10 | 5 | 5 | pytest + Playwright + POM + evidence + readonly + rerun 已存在；需 Runner agent、Contract、Allure 插件、脚本生成 |
| P4+ Android Appium（若坚持 MVP 内） | +5 | +5 | 0 | 无 Appium 代码；需 AVD / 真机 + 一个可测的 Android UAT App |
| P5 Failure Analysis & Defect | 6 | 4 | 2 | `failure_analysis.py` 规则 + `kibana_logs.py` + 失败签名去重可复用 |
| P6 Evidence & Reporting | 6 | 3.5 | 2.5 | `results.json`、`pdf_report.py`、`quality/store.py` 指标与 verdict、`redact.py` |
| P7 Scheduler & Worker | 6 | 5 | 1 | `deploy_watch.py` 触发逻辑；队列 / Worker / 配额 / 取消需新建 |
| P8 Security & Readiness | 10 | 9 | 1 | `readonly.py`、`redact.py` 及其 selftest；多租户越权、凭证、注入测试需新建 |
| **小计（不含 Appium）** | **62** | **47.5** | **14.5（≈23%）** | |
| 集成与返工缓冲 20% | 12.4 | 9.5 | | 单人跨 7 条 track，切换成本 |
| **合计（不含 Appium）** | **≈ 74** | **≈ 57** | **≈ 17 天** | |
| 合计（含 Appium） | ≈ 80 | ≈ 63 | | |

> 结论：复用 crm_regression **节省约 17 个工作日（≈ 23%）**，主要在 P4 / P5 / P6。它不能缩短 P1、P7、P8 这些"平台底座"工作。

## 3. 四种团队模式（复用后，不含 Appium，范围 = 全部 Phase 1–8）

| 模式 | 有效人时/天 | Best | Realistic | Worst | 集成开销 | 测试开销 | 瓶颈 |
|---|---:|---:|---:|---:|---:|---:|---|
| A. 1 工程师 + Claude Code | 6 | 45 工作日 | **57**（≈ 11.5 周） | 75 | 15–20% | 30–35% | 工程师的审阅与联调带宽；外部授权等待 |
| B. 1 工程师 + 多个并行开发 Agent | 6（审阅为主） | 38 | **50** | 70 | 25–30% | 35–40% | 人工审阅成为唯一串行点；Agent 并行产出的接口不一致导致返工 |
| C. 2 工程师 + Claude Code | 12 | 28 | **35** | 48 | 20% | 30% | P1 底座与 Contract 冻结前无法并行；一人负责平台、一人负责 Runner / Agent 较顺 |
| D. 3 工程师 + Claude Code | 18 | 22 | **28** | 40 | 25% | 30% | 沟通与接口协调；Phase 8 安全审查仍需独立人员 |

说明：

- B 相比 A 只快约 12%：多 Agent 能并行写代码，但每份产出都需要同一个人审阅、联调、在真实 UAT 上验证；外部授权（Jira Token、Kibana key、LLM 合规）不会因为 Agent 多而变快。
- 若按现状 3 h/天投入，A 的 Realistic 约 **114 个工作日（≈ 5.5 个月）**。
- 30 日历日（22 工作日）只有 D 的 Best-case 勉强触及全部 Phase 1–8。

## 4. MVP-30 范围下的工作量（见 MVP Scope 文档）

MVP-30 = P1 精简 + P2（Jira / GitHub / SQL Query）+ P3 + P4（Web/API，复用 crm_regression）+ P5 基础 + P6 基础 + P8 中的隔离 / 凭证 / 只读 / 审计子集；不含 Celery、Appium、Kibana 自动化、CI/CD、Dashboard 高级页面。

| 模块 | 工作日 |
|---|---:|
| P1 精简（Auth、Tenant、Project、RBAC 3 角色、Audit、Compose） | 5 |
| P2 精简（3 个 Connector + Vault + 审计 + Health） | 4.5 |
| P3（需求分析 + 用例生成 + 人工审核 + 版本） | 5 |
| P4（Runner Contract + Runner agent + crm_regression 接入 + 证据上传） | 3.5 |
| P5 基础（规则 + LLM 解释 + Bug 草稿 + 审批） | 2.5 |
| P6 基础（覆盖率、执行汇总、PDF/HTML 导出） | 2.5 |
| P8 子集（越权测试、凭证、只读、注入、脱敏） | 3 |
| 缓冲 15% | 3.9 |
| **合计** | **≈ 30 工作日** |

即：MVP-30 本身在 6 h/天下约需 **30 个工作日 ≈ 6 周**；要在 22 个工作日完成，需要 6 天/周（26 天）且外部授权在 Day 1 前就位，或进一步砍掉 P3 的部分功能。这就是 MVP 完成概率不高于 50% 的原因（见 Final Assessment）。

## 4.1 MVP-45 增量

| 模块 | 工作日 |
|---|---:|
| Agent C（脚本草稿 + PR + 静态检查） | 3 |
| Kibana Connector + 日志关联 | 2 |
| 调度（cron + deploy 触发）+ Worker 健康 / 恢复 | 3 |
| 重复缺陷识别 + Allure 附件 | 1.5 |
| Customer-side Runner 镜像与文档 | 1.5 |
| 缓冲 | 1 |
| **合计（不含 Appium）** | **≈ 12**（MVP-30 + MVP-45 ≈ 42 工作日）；Appium 另加 5 |

## 5. 运行成本粗估（每月，单租户 collection）

| 项目 | 估算 | 依据 |
|---|---|---|
| LLM Token | 约 USD 50–200 | 每张 Story：需求分析 + 用例生成 + 失败解释约 60–150k token；每月 30–60 张 |
| 存储 | < 50 GB / 月 | 现有每次 run 截图数 MB–数十 MB，每天 2–5 次 run |
| 计算 | 本机或 1 台 4C/16G VM | Playwright 并发 2–3 个浏览器 |

## 7. v2 更新：可持续接入架构的成本重估（2026-12-29）

> 新增设计见 `AI_QE_RUNNER_CONTRACT_SPEC.md`、`AI_QE_PLUGIN_ARCHITECTURE.md`、`AI_QE_TENANT_CONFIGURATION_SPEC.md`、`AI_QE_CUSTOMER_WORKER_ARCHITECTURE.md`、`AI_QE_CUSTOMER_ONBOARDING_WORKFLOW.md`。假设不变：1 名工程师 + Claude Code，6 h/天全职。

### 7.1 新增架构会增加多少开发工作日？

| # | 新增能力 | 工作日 | 与原估算重叠 |
|---|---|---:|---:|
| 1 | Runner Contract（3 份 JSON Schema、校验器、版本协商、兼容性检查） | 2.5 | |
| 2 | Runner Manifest 注册、签名校验、版本固定 | 1.5 | |
| 3 | Collection Runner Pack 包装层（不改 crm_regression：入口、结果转换、Dockerfile、Golden job） | 2 | −1（原 P4 接入） |
| 4 | 每 job 独立沙箱容器 | 1.5 | |
| 5 | `aiqe-sdk`、插件加载、能力接口、Connector 合规测试套件 | 3 | |
| 6 | 5 个标准 Connector 按插件实现（统一认证、健康、权限校验、错误分类、限流） | 2 | −2（原 P2 直接实现） |
| 7 | 配置引擎（Schema、分层合并、Strictest Wins、版本、变更审批、基础 UI） | 4 | −1（原 v1 接入设计的策略配置） |
| 8 | Customer-side Worker（注册、mTLS 证书、签名 job、防重放、本地策略、签名上传、预签名 URL、心跳、撤销、审计同步） | 7 | −4（原 P4 Runner agent + P7 Worker 基础） |
| 9 | Worker 签名镜像发布与回滚 | 1 | |
| 10 | 接入流程工作流 + 向导 UI | 3 | −1 |
| 11 | 接入自检 C1–C8 | 3.5 | −1.5（原 P8 隔离测试、v1 自检） |
| 12 | 兼容性回归触发与兼容矩阵 | 2 | |
| | **小计** | **33** | **−11.5** |
| | **净增** | **21.5** | |
| | 集成缓冲 20% | 4.3 | |
| | **净增合计** | **≈ 26 个工作日** | |

全部 Phase 1–8（不含 Appium）：**约 57 → 约 83 个工作日**（5 天/周约 17 周，6 天/周约 14 周）。

### 7.2 哪些能力必须在 Phase 1–8 完成？

这些能力决定"以后是否需要改核心代码"，必须从第一版起就按这个结构做；后补的代价远高于现在：

1. Runner Contract v1.0 + 校验器 + 版本协商 + 身份字段覆盖比对
2. Collection Runner Pack 包装层（作为参考实现与第一份合规测试）
3. `aiqe-sdk` + Connector 插件接口 + 能力接口 + 合规测试套件；5 个标准 Connector 按插件实现
4. 配置引擎：分层合并、Strictest Wins、缺省最严格、配置版本哈希
5. Worker：出站拉取、证书身份（绑定单一租户）、签名 job、本地策略闸门、签名结果回传、心跳、撤销、审计同步
6. 接入流程状态机 + 自检 C1–C8
7. 升级触发的兼容性回归（至少：平台升级、Runner 升级、Connector 升级）

### 7.3 哪些可以放到 Phase 9（商业化）？

- 第三方插件市场、第三方插件审核与强隔离运行
- 客户自助接入门户（客户自己走完 11 步）
- Worker 集群自动升级、远程诊断、Fleet 管理
- 客户自有 bucket + BYOK / 租户级 KMS
- LLM Provider 插件（客户自有模型端点）
- Config as Code（GitOps 同步）、配置差异审阅 UI
- 多区域部署、Enterprise SSO、按插件 / Worker / Token 计量计费、SLA 监控

### 7.4 30 天 MVP 是否需要调整？

**需要。** 原 MVP-30 约 30 个工作日；加入必须的可插拔底座（7.2 中 MVP 必需的子集约 +10.5 天）后约 **40 个工作日**，30 日历日（最多 26 个工作日）内完成概率降到约 10%。

推荐两段式（详见 `AI_QE_MVP_SCOPE_RECOMMENDATION.md` 第 v2 节）：

| 里程碑 | 内容 | 工作日 | 日历时间（6 天/周） | 按期概率 |
|---|---|---:|---|---:|
| **M1 可插拔底座**（Day 1–30） | 平台核心 + 租户 / RBAC / 审计 + Contract + SDK / 3 个 Connector 插件 + 配置引擎最小集 + Worker 身份与签名 job + Collection Runner Pack 真实执行 + 证据 + HTML 报告 + 自检 C1–C6 + 安全子集 | 约 28–31 | 约 33–36 天 | 30 天内约 30%；36 天内约 60% |
| **M2 AI QE MVP**（到约 Day 47） | Agent A / B（人工审核）+ Agent D（规则 + LLM + Bug 草稿审批）+ 报告完善 + 自检 C7–C8 | 累计约 40 | 约 47 天 | 约 50% |
| **M3 增强**（到约 Day 56） | Kibana 插件、调度、重复缺陷识别、兼容回归自动化、客户侧 Worker 正式部署文档 | 累计约 48 | 约 56 天 | 约 50% |

先做底座再叠 AI 的理由：AI 功能可以后加而不返工，但多租户、Contract、插件、Worker 身份如果先写死再改，就会碰到"必须修改核心代码才能接新客户"的问题。

### 7.5 采用该架构后，新增一个同技术栈客户需要多少工作量？

| 部分 | 工作量 |
|---|---|
| 平台核心代码 | **0** |
| 接入流程（11 步） | 平台方约 1–1.5 人日 + 客户方约 1–1.5 人日；日历 1–3 周（主要等客户 IT 发放只读账号、放行出站地址） |
| 客户被测系统的 Runner Pack（若是新系统） | 从模板起步，首批可用用例约 3–10 个工作日，之后按 Story 增量；这是测试开发工作，不是平台开发 |
| 若客户系统已有符合 Contract 的自动化 | 0.5–1 天写适配 |

### 7.6 新增一个不同的自动化框架需要多少工作量？

| 情况 | 工作量 | 是否改核心 |
|---|---|---|
| 新框架能产出 JUnit XML / Allure（多数框架都能） | 结果适配器 1–2 天 + Runner 镜像 / Manifest 模板 0.5–1 天 + 合规测试 0.5 天 = **2–3.5 天** | 否 |
| 框架输出非标准格式 | **3–4 天** | 否 |
| 新的运行环境（例如 Android 设备农场、iOS） | **5–8 天**（设备接入、Appium sidecar、设备日志证据） | 否（Worker 侧） |

### 7.7 新增一种外部 Connector 需要多少工作量？

| 情况 | 工作量 | 是否改核心 |
|---|---|---|
| 已有能力类别、只读（例如 GitLab 属 `scm`、Loki 属 `logs`、Azure DevOps Boards 属 `requirement`） | 实现约 1 天 + 错误 / 限流映射 0.5 天 + 合规与隔离测试 0.5–1 天 + 文档 0.5 天 = **1.5–3 天** | 否 |
| 同上，含写操作（需审批的建单、建分支） | **+1 天** | 否 |
| 全新能力类别（SDK 中还没有对应接口，例如设备云、测试数据工厂） | SDK 新增接口（MINOR 版本）+ 插件 + 使用它的工作流步骤 = **3–6 天** | SDK 与工作流步骤有改动，**这是唯一会触及核心的情况** |
