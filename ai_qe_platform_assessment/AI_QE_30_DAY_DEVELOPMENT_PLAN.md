# AI QE Platform — 30-Day Development Plan（MVP-30）

> **v2 注意（2026-12-29）**：加入可持续接入架构后，本计划被两段式取代（M1 可插拔底座约 33–36 天、M2 AI QE MVP 约 47 天），见 `AI_QE_MVP_SCOPE_RECOMMENDATION.md` v2 节与 `AI_QE_DEVELOPMENT_EFFORT_ESTIMATE.md` 第 7 节。下文保留为 v1 计划，供对比。

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29
> 假设：1 名工程师 + Claude Code，**全职 6 h/天、6 天/周 = 26 个工作日**；Day 0 Checklist（见风险登记）已完成。若每天只有 3 h，本计划对应约 52 个工作日。
> 本计划是 MVP-30，不是全部 Phase 1–8（后者见 Effort Estimate：约 57 个工作日）。

## 1. Phase 重排

原 Blueprint 顺序为 P1 → P8 串行，安全与 Worker 放在最后。调整为：

1. **契约先行**（Day 1–2）：Runner Contract、DB schema、状态定义、Tenant Context、证据格式、错误模型、事件 schema。
2. **竖切而非横切**：Day 12 前先跑通"最薄的端到端"（Jira 拉取 → 手动用例 → 执行 crm_regression → 证据 → 简单报告），再加厚 AI。
3. **安全贯穿**：隔离 / 只读 / 审计的测试在 P1–P2 就写，Phase 8 只做汇总审查。
4. **Worker 提前、Celery 延后**：P4 就引入 PG 队列 + Runner agent（执行必需），P7 的调度 / 配额放到 MVP-45。

## 2. 日程

| 周 | 工作日 | 交付 | 完成标准（全部需实际执行记录） |
|---|---|---|---|
| W1 | D1–2 | 契约与骨架：仓库结构、Compose（PG、MinIO、API、Web）、schema v1、Runner Contract v1、状态枚举 | `docker compose up` 起全部服务；契约文档评审通过；schema 迁移可重复执行 |
| W1 | D3–6 | P1：Auth、Tenant、Project、RBAC 4 角色、Audit（仅追加 + 哈希链）、RLS | 越权测试集（每个 API：跨租户 403）通过；审计 UPDATE / DELETE 被数据库拒绝 |
| W2 | D7–10 | P2：Connector Gateway、Vault、Jira（读）、GitHub（读）、SQL Query / MySQL（只读）、Health、审计 | 真实读取 PROJ Story 与 repo；DB 写语句被网关与账号双重拒绝；撤销凭证后调用失败 |
| W2 | D11–13 | P4 薄切：Runner agent（拉 job、心跳、取消、超时）、crm_regression 接入（经独立包装层，不改 crm_regression 代码）、证据上传、结果入库 | 平台触发 `--story PROJ-645 -m "not write"`，结果与命令行直接运行一致；首次失败在重试后仍可见；取消在 30 秒内生效 |
| W3 | D14–15 | 历史导入 + P6 薄切：导入 `quality/history.db` / `results.json`；覆盖率、执行汇总、PDF / HTML 导出 | 生成的 PROJ-675 报告统计与已发布报告一致 |
| W3 | D16–19 | P3：LLM Gateway、Agent A / B、原文引用校验、人工审核与版本 UI | 3 个已有 Story 回放：AC 召回率记录在报告中；编造规则 = 0（代码校验）；修改后版本链完整 |
| W4 | D20–22 | P5：规则分类复用 + LLM 解释 + 证据引用校验 + Bug 草稿 + 审批 → Jira | 历史失败回放分类一致率记录；无证据 → UNKNOWN；未批准时 Jira 无新 Bug |
| W4 | D23–24 | 安全子集：Prompt Injection 测试（Jira 描述中嵌入指令）、脱敏测试（LLM 输入与日志）、Tenant B 全链路隔离、依赖扫描（pip-audit / npm audit） | 测试记录与结果入开发报告 |
| W5 | D25–26 | 全量回归、部署文档、开发报告、剩余风险 | 状态最高到 TESTED / PENDING INDEPENDENT REVIEW；不得自行标 ACCEPTED |

## 3. 每个阶段的固定动作（Part 9.2）

每个交付块结束时：架构复核 → 单元测试 → 集成测试 → E2E（collection UAT）→ 故障注入（断网、凭证过期、UAT 5xx、Runner 被杀）→ 安全检查 → 回归 → 证据归档 → 中文开发报告 → 剩余风险。

## 4. 必须在 Day 2 前冻结的定义

| 定义 | 内容 |
|---|---|
| Execution Status | `QUEUED → CLAIMED → RUNNING → (PASSED_ALL | HAS_FAILURES | ERROR | TIMED_OUT | CANCELLED)` |
| Result Outcome | `passed | failed | error | skipped | blocked`，另含 `attempt`、`first_attempt_outcome` |
| Tenant Context | 由访问令牌 / Runner 令牌推导；`SET LOCAL app.tenant_id`；后台 job 携带并校验 |
| Evidence Format | `tenant/<tid>/executions/<eid>/results.json`、`screenshots/<nodeid>/<n>.png`、`api/<n>.json`、`db/<n>.json`，均带 sha256 |
| Error Model | `{code, message, retriable, evidence_ref}`；外部系统错误与产品断言失败分开 |
| Event Schema | `execution.*`、`workflow.*`、`approval.*`、`connector.call` 事件写审计 |

## 5. 缓冲与砍项顺序

本计划无内置缓冲（26 天刚好排满）。若落后，按以下顺序砍：

1. D23–24 中的依赖扫描以外项 → 移入 MVP-45
2. Agent B 的 UI 编辑 → 改为 JSON / Markdown 编辑
3. PDF 导出 → 只保留 HTML
4. Agent A 的 PRD / API 文档输入 → 只用 Jira 文本

**不得砍**：隔离、凭证、只读、审计、真实执行、证据追溯、人工审批。
