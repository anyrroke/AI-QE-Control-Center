# AI QE Platform — Agent Workflow Design

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29

## 1. 原则

- **确定性工作流 + LLM 函数**，不是自主多 Agent。每个 "Agent" = 一个有固定输入 schema、固定输出 schema（Structured Outputs / JSON Schema）的 LLM 调用步骤。
- **AI 不判定结果**：Pass / Fail 只来自 pytest 断言；统计只来自数据库聚合；AI 只生成草稿和解释。
- **证据约束**：Agent D / E 的每条结论必须引用 `evidence_id` / `result_id`；引用不存在或为空 → 结论强制为 `UNKNOWN` / `INCONCLUSIVE`（由代码校验，不靠 prompt）。
- **Prompt Injection 防护**：Jira 文本、日志、页面内容作为 `<untrusted>` 数据块传入；LLM 无工具调用能力（MVP 不开放 tool use），因此注入最多只能污染草稿，不能触发动作；所有动作由引擎根据审批执行。
- **最小数据**：送往 LLM 前经脱敏（复用 `core/redact.py` 规则：手机号、身份证号、邮箱、姓名、卡号）；每次调用只含单一租户数据。

## 2. 工作流状态机

```
REQUIREMENT_FETCHED
  → ANALYZING (Agent A) → ANALYSIS_READY → [人工审核] → ANALYSIS_APPROVED
  → DESIGNING (Agent B) → CASES_READY → [人工审核/修改] → CASES_APPROVED
  → AUTOMATING (Agent C) → SCRIPT_DRAFT_READY → [人工审核 + 合并 PR] → SCRIPTS_MERGED
  → EXECUTION_QUEUED → EXECUTING (Runner) → EXECUTED
  → ANALYZING_FAILURES (Agent D，仅当有失败) → DEFECT_DRAFTS_READY → [人工批准每个 Bug] → DEFECTS_FILED
  → REPORTING (Agent E 只写叙述，统计由代码算) → REPORT_READY → [授权人员签署] → DELIVERED
任意步骤：FAILED(step, error) → 可重试该步；CANCELLED
```

- 每步写 `agent_tasks`（输入引用、输出 JSON、`llm_call_id`、attempt）；步骤幂等，可从失败步恢复。
- 人工审核节点生成 `approval_records`；修改后的内容作为新版本保存，AI 原始版本保留。

## 3. 各 Agent 规格

### Agent A — Requirement Analysis

| 项 | 内容 |
|---|---|
| 输入 | `requirement_version.content_md`（Jira 描述 + AC 段落 + 链接的子任务标题），可选 PRD / API 文档片段 |
| 输出 schema | `summary`、`business_rules[] {text, source_quote}`、`acceptance_criteria[] {code, text, source: explicit|inferred}`、`ambiguities[] {question, why}`、`missing_info[]`、`risks[] {area, level, reason}` |
| 硬性校验 | `business_rules.source_quote` 必须是原文子串（代码校验），否则降级为 `ambiguities` —— 防止编造规则 |
| 复用 | crm_regression `acceptance_criteria.yaml` 的 41 个 Story 可作为评测集：对比 AI 抽取的 AC 与人工整理的 AC |

### Agent B — Test Design

| 项 | 内容 |
|---|---|
| 输入 | 已批准的 AC 列表 + 业务规则 |
| 输出 schema | `scenarios[] {title, ac_codes[], kind: positive|negative|boundary|regression}`、`test_cases[] {code, title, steps[], expected, layer: api|ui|db|mobile, priority, data_needs[], data_class: synthetic|real_uat}` |
| 硬性校验 | 每个用例 `ac_codes` 非空且存在；无用例的 AC 列入"未覆盖" |
| 复用 | crm_regression 的用例 docstring 格式（Title / Steps / Expected）与 Gherkin `.feature` 风格作为 few-shot |

### Agent C — Automation Engineering

| 项 | 内容 |
|---|---|
| 输入 | 已批准用例 + Runner Pack 的仓库上下文（POM 类列表、API wrapper 签名、fixtures、相近用例） |
| 输出 | 一个分支上的 diff（新 `.feature` + step 定义或 pytest 文件），**不直接执行、不直接合并** |
| 自动检查 | `ruff`、`pytest --collect-only`、`python run_regression.py --plan --story X`（验证 AC 映射）、禁止硬编码凭证 / 真实客户数据的扫描 |
| 人工 | 审核 PR → 合并后才允许执行；首版也可由工程师用 Claude Code 本地完成这一步，平台只记录 commit |
| 说明 | 这是"技术可行但质量最不稳定"的环节；MVP 中定位为加速器，不作为必经路径 |

### Agent D — Failure Analysis

| 项 | 内容 |
|---|---|
| 输入 | 失败结果（message、steps、API 调用摘要、DB 检查）、截图 key、该时间窗的 Kibana 日志（Runner 侧获取）、同签名历史失败、部署信息 |
| 第一层（确定性） | `core/failure_analysis.py` 规则：Environment / Test data / Test case / External dependency / Product defect，并输出依据 |
| 第二层（LLM） | 仅在规则判为 Product defect 或无匹配时，生成解释、可能根因、重复缺陷候选（按失败签名 + Jira JQL 搜索结果） |
| 输出分类 | Product Bug / Automation Bug / Environment / Test Data / Infrastructure / **Unknown**；每项带 `evidence_ids[]` 与 `confidence` |
| 输出动作 | Jira Bug **草稿**（英文，含步骤、期望、实际、证据截图）；建正式 Bug 需审批 |

### Agent E — Quality Assessment

| 项 | 内容 |
|---|---|
| 代码计算 | 需求覆盖、用例覆盖、自动化覆盖、Pass / Fail / Blocked / Skipped、缺陷汇总、首次失败率、flaky 率（复用 `quality/store.py` 的口径） |
| LLM 只写 | Executive Summary 叙述、风险说明；数字以占位符注入，生成后代码比对数字未被改写 |
| 结论 | `release_recommendation` 仅为建议；最终决定由授权人员在审批节点签署 |

## 4. LLM Gateway

- 统一出口：模型选择（默认 Claude Sonnet 级模型做抽取 / 生成，Opus 级用于复杂失败解释）、超时、重试、token 计量写 `llm_calls`、每租户月度配额。
- Prompt 模板版本化（`prompt_template` + `prompt_version`），任一 AI 结果可追到当时的模板与输入哈希。
- 需要：平台自己的 Anthropic API Key（当前环境未配置），以及公司对"UAT 数据经脱敏后发送至 Anthropic API"的书面批准。

## 5. 评测（防止"看起来很好"）

| Agent | 评测集 | 指标 |
|---|---|---|
| A | 41 个已有 Story 的人工 AC | AC 召回率、编造率（`source_quote` 校验失败比例） |
| B | 已有 479 个用例 / Scenario | 每 AC 是否至少 1 个用例；人工抽样可用率 |
| D | `quality/history.db` 中已分类的历史失败 + 已知 Jira Bug | 分类准确率、Unknown 比例、重复识别命中率 |

评测结果写入开发报告，不达标的 Agent 在 MVP 中保持 "辅助草稿" 地位。
