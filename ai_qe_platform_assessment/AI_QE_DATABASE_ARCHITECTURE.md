# AI QE Platform — Database Architecture

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29

## 1. 对 27 个建议实体的评估

总体：实体覆盖完整，方向正确。需要的调整集中在四点：**租户层级简化、版本化方式统一、执行与证据的引用关系、审计防篡改**。

| 建议实体 | 结论 | 调整 |
|---|---|---|
| users, tenants, tenant_members | 保留 | `tenant_members(tenant_id, user_id, role_id)`；一个 QE Engineer 可属多个租户 |
| workspaces | **合并入 tenants（MVP）** | 首版一租户一 workspace，两层几乎重复；字段预留 `workspace_id`，后续拆分 |
| projects | 保留 | collection 租户下可有 `collection-crm`、`cas` 等项目 |
| roles, permissions | 保留，但首版**静态**权限 | 角色：`tenant_admin`、`qe_engineer`、`reviewer`、`viewer`；权限写在代码里的 enum，`role_permissions` 表 Phase 8 再开放编辑 |
| connectors, connector_credentials | 保留 | 凭证单独表 + 信封加密，见第 3 节 |
| requirements, requirement_versions | 保留 | `requirements` 存外部键（`PROJ-645`）与当前版本指针；版本存原文快照 + 内容哈希 |
| test_scenarios, test_cases, test_case_requirements | 保留 | 新增 **`acceptance_criteria`** 表：现有 crm_regression 的追溯粒度是 Story → AC → TC，缺 AC 层会丢失最有价值的追溯 |
| automation_scripts | 改为 **`automation_script_versions`** | 不存代码正文，存 `repo + path + commit_sha + test nodeid`；代码以 Git 为准 |
| test_suites | 保留 | 本质是"选择条件"（story / AC / layer / scope），与 crm_regression 的 `selection` 一致 |
| test_executions, test_execution_results | 保留 | `test_executions` 必须记录 `runner_pack_version`（commit sha）、`target_build`（例如 deploy_watch 识别的 pod hash）、环境、只读标志 |
| execution_evidence | 保留 | 只存元数据与 Object Storage key、sha256、大小、类型、脱敏标记 |
| defects | 保留 | 区分 `draft`（AI 生成）与 `filed`（人工批准后建到 Jira，含外部键） |
| agent_workflows, agent_tasks | 保留 | 状态机，见 Agent Workflow 文档 |
| 新增 **`llm_calls`** | 新增 | 模型、prompt 版本、输入哈希、输出 JSON、token、耗时；AI 结果可复现、可计费 |
| worker_nodes, scheduled_jobs | 保留 | 新增 **`jobs`**（队列表，`SKIP LOCKED`） |
| quality_reports | 保留 | 报告 = 冻结快照（生成时的统计 JSON + PDF key），不再随数据变化 |
| audit_logs | 保留，**仅追加** | 见第 4 节 |
| approval_records | 保留 | 绑定被审批对象（类型 + id + 内容哈希），审批后内容变动即失效 |

## 2. 核心表（MVP 字段草案）

所有业务表都有：`id uuid pk`、`tenant_id uuid not null`、`created_at`、`created_by`；可变实体另有 `updated_at` 与 `version int`。

```text
tenants(id, slug, name, status, data_region, created_at)
users(id, email, display_name, password_hash | sso_subject, status)
tenant_members(tenant_id, user_id, role, unique(tenant_id,user_id))
projects(id, tenant_id, key, name, default_env)

connectors(id, tenant_id, project_id, kind[jira|github|sql_query|mysql|postgres|kibana],
           base_url, scope_json, read_only bool, status, last_health_at, last_health_ok)
connector_credentials(id, tenant_id, connector_id, ciphertext, wrapped_dek, key_id,
           expires_at, rotated_at, revoked_at)              -- 无明文

requirements(id, tenant_id, project_id, source, external_key, current_version_id)
requirement_versions(id, tenant_id, requirement_id, content_md, content_sha256, fetched_at, fetched_via_connector_id)
acceptance_criteria(id, tenant_id, requirement_version_id, code 'AC-01', text, origin[source|ai_suggested], review_state)

test_scenarios(id, tenant_id, requirement_version_id, title, kind, origin, review_state, version)
test_cases(id, tenant_id, scenario_id, code 'TC-05', title, steps, expected, priority, layer[api|ui|db|mobile],
           data_class[synthetic|real_uat], origin[ai|human], review_state, version)
test_case_links(test_case_id, acceptance_criterion_id)        -- 多对多

automation_script_versions(id, tenant_id, test_case_id, repo, path, nodeid, commit_sha, status)
test_suites(id, tenant_id, project_id, name, selection_json)
test_executions(id, tenant_id, project_id, suite_id, env, read_only, runner_pack_repo, runner_pack_sha,
           target_build, status, requested_by, approval_id, started_at, finished_at, cancel_requested)
test_execution_results(id, tenant_id, execution_id, nodeid, script_version_id, test_case_id, account,
           outcome[passed|failed|error|skipped|blocked], attempt, first_attempt_outcome, duration_s,
           message, failure_signature, raw_json)
execution_evidence(id, tenant_id, execution_id, result_id, kind[screenshot|api|db|log|video|allure|pdf],
           object_key, sha256, bytes, redacted bool)

defects(id, tenant_id, execution_id, result_id, state[draft|approved|filed|rejected], title, body_md,
           classification, evidence_ids[], duplicate_of_external_key, external_key)
agent_workflows(id, tenant_id, kind, subject_type, subject_id, state, step, error, created_at, updated_at)
agent_tasks(id, tenant_id, workflow_id, step, state, input_ref, output_json, llm_call_id, attempt)
llm_calls(id, tenant_id, model, prompt_template, prompt_version, input_sha256, output_json, tokens_in, tokens_out, ms)
jobs(id, tenant_id, kind, payload_json, priority, state, locked_by, locked_at, deadline_at, attempts)
worker_nodes(id, tenant_id, name, version, last_heartbeat_at, capabilities_json, status)
scheduled_jobs(id, tenant_id, cron, job_kind, payload_json, enabled)
quality_reports(id, tenant_id, project_id, scope_json, stats_json, verdict, pdf_object_key, generated_at)
approval_records(id, tenant_id, action, subject_type, subject_id, subject_sha256, requested_by, decided_by,
           decision, reason, decided_at)
audit_logs(id bigserial, tenant_id, actor_type[user|worker|system], actor_id, action, target, connector_id,
           request_summary, result, ip, at, prev_hash, hash)
```

关键约束：

- `test_execution_results.attempt` + `first_attempt_outcome`：**重试成功不会覆盖首次失败**（现有 crm_regression 用 `reruns` 字段记录，迁移时保留）。
- `approval_records.subject_sha256`：审批的是具体内容，内容变了必须重新审批。
- 追溯链：`quality_report → execution → result → script_version(commit) → test_case → AC → requirement_version`，每一跳都是外键。

## 3. 凭证存储

- 信封加密：每条凭证一个随机 DEK（AES-256-GCM），DEK 由主密钥（KEK）包裹；KEK 首版放在环境变量 / Docker secret，Production 换 KMS / Vault。
- 解密只发生在 Connector Gateway 进程内，且只在调用瞬间；Agent / LLM / 前端永远拿不到明文。
- `revoked_at` 非空立即失效；轮换 = 新增一行 + 旧行 `revoked_at`。
- collection 现状：凭证在 `.env`、`settings.yaml` 与保存的浏览器 storage state 文件中（本机）。迁移时这些应留在 **Tenant Runner** 侧，不进中央库。

## 4. 租户隔离与审计防篡改

- PostgreSQL **RLS**：每个业务表 `USING (tenant_id = current_setting('app.tenant_id')::uuid)`；应用以非 owner 角色连接，每个请求事务开始时 `SET LOCAL app.tenant_id`。
- 应用层 Repository 也强制 `tenant_id`（双保险）；越权测试覆盖每个 API。
- `audit_logs`：应用角色只有 `INSERT` 权限（`REVOKE UPDATE, DELETE`）；`hash = sha256(prev_hash || row)` 形成哈希链，定期导出到 Object Storage 的 WORM / 版本化 bucket。

## 5. PostgreSQL vs Object Storage

| 放 PostgreSQL | 放 Object Storage（MinIO / S3） |
|---|---|
| 所有结构化实体、状态、统计、审计、LLM 输出 JSON | 截图、视频、Appium / 浏览器日志、HAR、API 原始响应（大于 64 KB）、Allure 结果目录、PDF / HTML 报告、`results.json` 原件 |
| 证据的元数据（key、sha256、大小） | 按 `tenant/<tenant_id>/executions/<execution_id>/...` 分前缀；每租户可独立 bucket |

估算：collection 单租户每天 2–5 次 run，每次截图 10–60 MB → 每月 < 50 GB；PostgreSQL 行数每月十万级，单实例足够。

## 6. 现有数据迁移

`quality/history.db`（SQLite：`runs` 69 行、`results`）与 `reports/*/results.json` 可写一次性导入脚本进入 `test_executions` / `test_execution_results`，作为平台首日的历史数据，并可用来验证报告统计与现有 PDF 是否一致（回归基线）。
