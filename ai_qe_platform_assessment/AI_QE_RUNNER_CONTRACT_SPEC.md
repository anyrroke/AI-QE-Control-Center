# AI QE Platform — Runner Contract Specification v1.0

> 状态：DESIGN（架构设计，未实现）· 2026-12-29 · PENDING INDEPENDENT REVIEW
> 关联：`AI_QE_PLUGIN_ARCHITECTURE.md`、`AI_QE_CUSTOMER_WORKER_ARCHITECTURE.md`

## 1. 目的

Runner Contract 是平台与任何自动化框架之间**唯一**的约定。平台核心代码只认识 Contract，不认识 pytest、Playwright、Appium、TestNG 或 Cypress。新增一个 Runner Pack = 提供一个遵守 Contract 的包 + Manifest，**不修改平台核心代码**。

Contract 由三份文档组成：

| 文档 | 方向 | 作者 | 说明 |
|---|---|---|---|
| `runner-manifest.json` | Runner Pack → 平台（注册时） | Runner Pack 开发者 | 名称、版本、框架、语言、支持的 Contract 版本、入口、能力、所需凭证名、镜像摘要 |
| `job.json` | 平台 → Worker → Runner（执行时） | 平台签名，Worker 验签 | 本次执行的身份、范围、环境、选择条件、只读标志、超时 |
| `result.json` | Runner → Worker → 平台（执行后） | Runner 生成，Worker 校验、补签 | 每个用例的结果、错误、证据引用、产物位置 |

## 2. 设计规则

1. **语言无关**：Contract 只是文件 + 退出码 + 环境变量，任何语言都能实现。Runner 从 `$AIQE_JOB_FILE` 读取 job，把结果写到 `$AIQE_RESULT_FILE`，证据写到 `$AIQE_ARTIFACT_DIR`。
2. **租户身份不可由 Runner 声明**：`tenant_id`、`project_id`、`execution_id` 由平台写入 `job.json` 并签名；Worker 在接收 `result.json` 时**用 job 中的值覆盖并比对**，不一致即判定为 `CONTRACT_VIOLATION`，结果不入库。
3. **Runner 看不到其他租户**：每次执行在独立容器 / 进程沙箱中运行，只挂载本次 job 目录与本租户被允许的凭证（按 Manifest 声明的名称注入）；无平台 API 令牌；网络出口按项目策略的允许列表限制。
4. **版本化**：`contract_version` 使用 `MAJOR.MINOR`。MINOR 只增加可选字段（向后兼容）；MAJOR 可以删除 / 改名字段。平台同时支持当前 MAJOR 与上一个 MAJOR。
5. **结果不可美化**：重试必须作为独立 `attempts[]` 记录，`final_status` 不能掩盖第一次失败；平台计算统计时同时给出"首次通过率"。
6. **未知字段**：平台忽略未知的可选字段（前向兼容），但保留在原始 `result.json` 中作为证据。

## 3. 执行状态定义

### 3.1 Execution（整次执行）

| 状态 | 含义 | 由谁设置 |
|---|---|---|
| `QUEUED` | 平台已创建，等待 Worker 领取 | 平台 |
| `CLAIMED` | Worker 已领取并验签通过 | Worker |
| `REJECTED` | Worker 拒绝（验签失败、本地策略不允许、Runner 不兼容） | Worker |
| `RUNNING` | Runner 进程已启动 | Worker |
| `COMPLETED` | Runner 正常结束（**无论是否有用例失败**） | Worker |
| `ERROR` | Runner 自身异常，未产出合法结果 | Worker |
| `TIMED_OUT` | 超过 `timeout_seconds` 被终止 | Worker |
| `CANCELLED` | 平台请求取消且 Worker 已终止 | Worker |
| `CONTRACT_VIOLATION` | `result.json` 不符合 Schema 或身份字段不一致 | Worker / 平台 |

### 3.2 Test Result（单个用例）

`PASSED`、`FAILED`、`ERROR`（用例自身在断言前出错）、`SKIPPED`、`BLOCKED`（前置条件不满足，例如无测试数据 / 环境不可用）、`NOT_RUN`。

### 3.3 退出码

| 退出码 | 含义 |
|---|---|
| 0 | 执行完成，`result.json` 已写出（可以包含失败用例） |
| 2 | 被测环境不可用（全部 BLOCKED） |
| 3 | 配置错误（缺凭证、选择条件无匹配） |
| 4 | 认证过期（例如 Keycloak / Kibana 会话） |
| 其他 | Runner 异常 → `ERROR` |

## 4. JSON Schema

以下 Schema 使用 JSON Schema draft 2020-12。正式文件建议放在平台 SDK 包 `aiqe-contract/schemas/v1/` 中，与平台核心代码分开发布。

### 4.1 Runner Manifest

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.aiqe.local/runner-manifest/1.0.json",
  "title": "AI QE Runner Manifest",
  "type": "object",
  "required": ["manifest_version", "runner_name", "runner_version", "framework", "language",
               "contract_versions", "entrypoint", "capabilities"],
  "additionalProperties": false,
  "properties": {
    "manifest_version": { "const": "1.0" },
    "runner_name": { "type": "string", "pattern": "^[a-z][a-z0-9-]{2,63}$" },
    "runner_version": { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+(-[0-9A-Za-z.-]+)?$" },
    "framework": {
      "type": "object",
      "required": ["name", "version"],
      "properties": {
        "name": { "type": "string", "examples": ["pytest+playwright", "pytest+appium", "testng", "cypress", "robot"] },
        "version": { "type": "string" }
      }
    },
    "language": { "type": "string", "examples": ["python", "java", "typescript", "csharp"] },
    "contract_versions": {
      "type": "array", "minItems": 1, "uniqueItems": true,
      "items": { "type": "string", "pattern": "^\\d+\\.\\d+$" }
    },
    "entrypoint": {
      "type": "object",
      "required": ["command"],
      "properties": {
        "image": { "type": "string", "description": "容器镜像，必须带 digest，例如 registry/x@sha256:..." },
        "command": { "type": "array", "items": { "type": "string" }, "minItems": 1 },
        "working_dir": { "type": "string" }
      }
    },
    "capabilities": {
      "type": "object",
      "required": ["layers"],
      "properties": {
        "layers": { "type": "array", "items": { "enum": ["api", "ui-web", "ui-android", "ui-ios", "db", "e2e"] } },
        "selection": { "type": "array", "items": { "enum": ["requirement", "test_case", "tag", "layer", "all"] } },
        "supports_read_only": { "type": "boolean" },
        "supports_cancel": { "type": "boolean" },
        "max_parallel": { "type": "integer", "minimum": 1 }
      }
    },
    "required_secrets": {
      "type": "array",
      "description": "只声明名称，值由 Worker 从客户侧 secret store 注入",
      "items": {
        "type": "object",
        "required": ["name", "purpose"],
        "properties": {
          "name": { "type": "string", "pattern": "^[A-Z][A-Z0-9_]{2,63}$" },
          "purpose": { "type": "string" },
          "optional": { "type": "boolean", "default": false }
        }
      }
    },
    "network_egress": {
      "type": "array", "description": "Runner 需要访问的主机（用于 Worker 侧出口白名单）",
      "items": { "type": "string" }
    },
    "signature": {
      "type": "object",
      "required": ["alg", "key_id", "value"],
      "properties": { "alg": { "enum": ["ed25519"] }, "key_id": { "type": "string" }, "value": { "type": "string" } }
    }
  }
}
```

### 4.2 Job（平台 → Runner）

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.aiqe.local/runner-job/1.0.json",
  "title": "AI QE Runner Job",
  "type": "object",
  "required": ["contract_version", "tenant_id", "project_id", "execution_id", "runner", "environment",
               "selection", "read_only", "timeout_seconds", "issued_at", "expires_at", "signature"],
  "additionalProperties": false,
  "properties": {
    "contract_version": { "type": "string", "pattern": "^\\d+\\.\\d+$" },
    "tenant_id": { "type": "string", "format": "uuid" },
    "project_id": { "type": "string", "format": "uuid" },
    "execution_id": { "type": "string", "format": "uuid" },
    "approval_id": { "type": ["string", "null"], "format": "uuid", "description": "写操作或高风险执行必须有" },
    "runner": {
      "type": "object",
      "required": ["name", "version"],
      "properties": {
        "name": { "type": "string" },
        "version": { "type": "string" },
        "image_digest": { "type": "string" }
      }
    },
    "script_source": {
      "type": "object",
      "required": ["repo", "commit_sha"],
      "properties": {
        "repo": { "type": "string" },
        "ref": { "type": "string" },
        "commit_sha": { "type": "string", "pattern": "^[0-9a-f]{7,64}$" }
      }
    },
    "environment": {
      "type": "object",
      "required": ["name"],
      "properties": {
        "name": { "type": "string", "examples": ["uat", "sit", "staging"] },
        "target_build": { "type": ["string", "null"] },
        "variables": { "type": "object", "additionalProperties": { "type": "string" },
                       "description": "非敏感变量，例如 base_url；不得包含凭证" }
      }
    },
    "selection": {
      "type": "object",
      "properties": {
        "requirements": { "type": "array", "items": { "$ref": "#/$defs/ref" } },
        "test_cases": { "type": "array", "items": { "$ref": "#/$defs/ref" } },
        "tags": { "type": "array", "items": { "type": "string" } },
        "layers": { "type": "array", "items": { "type": "string" } }
      },
      "minProperties": 1
    },
    "read_only": { "type": "boolean" },
    "timeout_seconds": { "type": "integer", "minimum": 60, "maximum": 86400 },
    "retry_policy": {
      "type": "object",
      "properties": { "max_attempts": { "type": "integer", "minimum": 1, "maximum": 3 } }
    },
    "artifact_upload": {
      "type": "object",
      "required": ["prefix"],
      "properties": {
        "prefix": { "type": "string", "pattern": "^tenant/[0-9a-f-]{36}/executions/[0-9a-f-]{36}/$" }
      }
    },
    "issued_at": { "type": "string", "format": "date-time" },
    "expires_at": { "type": "string", "format": "date-time" },
    "signature": { "$ref": "#/$defs/signature" }
  },
  "$defs": {
    "ref": {
      "type": "object",
      "description": "平台 ID 与外部键至少有一个",
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "external_key": { "type": "string", "examples": ["PROJ-645", "PROJ-645:AC-03", "TC-05"] }
      },
      "anyOf": [{ "required": ["id"] }, { "required": ["external_key"] }]
    },
    "signature": {
      "type": "object",
      "required": ["alg", "key_id", "value"],
      "properties": { "alg": { "enum": ["ed25519"] }, "key_id": { "type": "string" }, "value": { "type": "string" } }
    }
  }
}
```

### 4.3 Result（Runner → 平台）

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.aiqe.local/runner-result/1.0.json",
  "title": "AI QE Runner Result",
  "type": "object",
  "required": ["contract_version", "tenant_id", "project_id", "execution_id", "runner", "framework",
               "script_version", "environment", "execution_status", "started_at", "finished_at", "results"],
  "additionalProperties": true,
  "properties": {
    "contract_version": { "type": "string", "pattern": "^\\d+\\.\\d+$" },
    "tenant_id": { "type": "string", "format": "uuid" },
    "project_id": { "type": "string", "format": "uuid" },
    "execution_id": { "type": "string", "format": "uuid" },
    "runner": {
      "type": "object",
      "required": ["name", "version"],
      "properties": { "name": { "type": "string" }, "version": { "type": "string" } }
    },
    "framework": {
      "type": "object",
      "required": ["name", "version"],
      "properties": { "name": { "type": "string" }, "version": { "type": "string" } }
    },
    "script_version": {
      "type": "object",
      "required": ["repo", "commit_sha"],
      "properties": {
        "repo": { "type": "string" },
        "commit_sha": { "type": "string", "pattern": "^[0-9a-f]{7,64}$" },
        "dirty": { "type": "boolean", "description": "工作区有未提交改动时为 true，平台标记为不可作为正式证据" }
      }
    },
    "environment": {
      "type": "object",
      "required": ["name"],
      "properties": {
        "name": { "type": "string" },
        "base_url": { "type": "string" },
        "target_build": { "type": ["string", "null"] }
      }
    },
    "execution_status": {
      "enum": ["COMPLETED", "ERROR", "TIMED_OUT", "CANCELLED"]
    },
    "started_at": { "type": "string", "format": "date-time" },
    "finished_at": { "type": "string", "format": "date-time" },
    "error": { "$ref": "#/$defs/error" },
    "summary": {
      "type": "object",
      "description": "可选；平台会根据 results 重新计算，不信任此值",
      "properties": {
        "passed": { "type": "integer" }, "failed": { "type": "integer" }, "error": { "type": "integer" },
        "skipped": { "type": "integer" }, "blocked": { "type": "integer" }
      }
    },
    "results": {
      "type": "array",
      "items": { "$ref": "#/$defs/test_result" }
    },
    "artifacts": {
      "type": "array",
      "description": "执行级产物（Allure 目录、HTML 报告、原始框架报告）",
      "items": { "$ref": "#/$defs/artifact" }
    }
  },
  "$defs": {
    "ref": {
      "type": "object",
      "properties": {
        "id": { "type": ["string", "null"], "format": "uuid" },
        "external_key": { "type": "string" }
      },
      "anyOf": [{ "required": ["id"] }, { "required": ["external_key"] }]
    },
    "error": {
      "type": "object",
      "required": ["category", "message"],
      "properties": {
        "category": { "enum": ["ASSERTION", "ENVIRONMENT", "AUTHENTICATION", "TEST_DATA", "AUTOMATION",
                               "EXTERNAL_DEPENDENCY", "TIMEOUT", "CONFIGURATION", "UNKNOWN"] },
        "message": { "type": "string", "maxLength": 8000 },
        "type": { "type": "string", "description": "异常类型，例如 AssertionError" },
        "stack_ref": { "type": "string", "description": "堆栈存为产物时的 artifact id" },
        "category_basis": { "type": "string", "description": "分类依据（规则或 Runner 自身判断）" }
      }
    },
    "evidence": {
      "type": "object",
      "required": ["evidence_id", "kind", "artifact_path", "sha256"],
      "properties": {
        "evidence_id": { "type": "string" },
        "kind": { "enum": ["screenshot", "video", "api_call", "db_query", "log", "har", "device_log", "other"] },
        "label": { "type": "string" },
        "artifact_path": { "type": "string", "description": "相对 $AIQE_ARTIFACT_DIR 的路径" },
        "sha256": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
        "redacted": { "type": "boolean" },
        "captured_at": { "type": "string", "format": "date-time" }
      }
    },
    "artifact": {
      "type": "object",
      "required": ["artifact_id", "kind", "path"],
      "properties": {
        "artifact_id": { "type": "string" },
        "kind": { "enum": ["allure_results", "html_report", "junit_xml", "framework_raw", "stacktrace", "other"] },
        "path": { "type": "string" },
        "location": { "type": "string", "description": "上传后由 Worker 回填的对象存储 key" },
        "sha256": { "type": "string" }
      }
    },
    "attempt": {
      "type": "object",
      "required": ["attempt", "status", "started_at", "finished_at"],
      "properties": {
        "attempt": { "type": "integer", "minimum": 1 },
        "status": { "enum": ["PASSED", "FAILED", "ERROR", "SKIPPED", "BLOCKED"] },
        "started_at": { "type": "string", "format": "date-time" },
        "finished_at": { "type": "string", "format": "date-time" },
        "error": { "$ref": "#/$defs/error" },
        "evidence": { "type": "array", "items": { "$ref": "#/$defs/evidence" } }
      }
    },
    "test_result": {
      "type": "object",
      "required": ["test_key", "requirement", "test_case", "final_status", "first_attempt_status", "attempts"],
      "properties": {
        "test_key": { "type": "string", "description": "框架内唯一标识，例如 pytest nodeid" },
        "title": { "type": "string" },
        "requirement": { "$ref": "#/$defs/ref", "description": "Requirement ID：平台 ID 或 Jira 键" },
        "acceptance_criteria": { "type": "array", "items": { "$ref": "#/$defs/ref" } },
        "test_case": { "$ref": "#/$defs/ref", "description": "Test Case ID：平台 ID 或 TC 编号" },
        "layer": { "type": "string" },
        "account": { "type": "string", "description": "执行账号的别名，不得是密码或令牌" },
        "steps": { "type": "array", "items": { "type": "string" } },
        "expected": { "type": "string" },
        "observations": { "type": "array", "items": { "type": "object" } },
        "final_status": { "enum": ["PASSED", "FAILED", "ERROR", "SKIPPED", "BLOCKED", "NOT_RUN"] },
        "first_attempt_status": { "enum": ["PASSED", "FAILED", "ERROR", "SKIPPED", "BLOCKED", "NOT_RUN"] },
        "attempts": { "type": "array", "minItems": 0, "items": { "$ref": "#/$defs/attempt" } },
        "data_class": { "enum": ["synthetic", "real_uat"] }
      }
    }
  }
}
```

## 5. 字段对照（用户要求的 15 项）

| 要求字段 | Contract 位置 |
|---|---|
| Contract Version | `contract_version`（job / result） |
| Tenant ID | `tenant_id`（平台签名写入，Worker 比对） |
| Project ID | `project_id` |
| Execution ID | `execution_id` |
| Requirement ID | `results[].requirement`（`id` 或 `external_key`） |
| Test Case ID | `results[].test_case` |
| Runner Name | `runner.name` |
| Framework Name | `framework.name` / `framework.version` |
| Script Version | `script_version.repo` + `commit_sha` + `dirty` |
| Environment | `environment.name` / `base_url` / `target_build` |
| Execution Status | `execution_status`（整次）+ `results[].final_status` / `first_attempt_status`（单个） |
| Start / End Time | `started_at` / `finished_at`（整次与每个 attempt） |
| Error Details | `error`（整次）与 `attempts[].error`（分类、消息、类型、堆栈引用、分类依据） |
| Evidence References | `attempts[].evidence[]`（id、类型、路径、sha256、脱敏标记） |
| Artifact Locations | `artifacts[].path`（本地）→ `artifacts[].location`（上传后的对象存储 key） |

## 6. ID 解析

Runner 不一定知道平台内部的 UUID（crm_regression 只知道 `PROJ-645`、`AC-03`、`TC-05`）。规则：

1. Runner 可以只填 `external_key`。
2. 平台入库时按项目的追溯表把外部键解析成 `requirement_id` / `test_case_id`；解析失败的结果仍然入库，标记 `trace_status = UNRESOLVED`，并在报告中单独列出（不能静默丢弃）。
3. 平台生成的用例（Agent B）在 job 的 `selection.test_cases` 中携带 `id`，支持回填 `id` 的 Runner 可以直接返回。

## 7. 版本与兼容性检查

### 7.1 版本协商

```
平台支持：{ "1.0", "1.1", "2.0" }（当前 MAJOR 2 + 上一个 MAJOR 1）
Runner Manifest：contract_versions = ["1.0", "1.1"]
→ 选取双方共同支持的最高版本 "1.1"，写入 job.contract_version
→ 无共同版本：项目不能选这个 Runner，接入自检失败（RUNNER_INCOMPATIBLE）
```

### 7.2 兼容性检查（注册时 + 每次执行前）

| 检查 | 时机 | 失败结果 |
|---|---|---|
| Manifest 符合 Schema，签名有效 | 注册 / 升级 | 拒绝注册 |
| `contract_versions` 与平台有交集 | 注册 / 平台升级 | 标记不兼容，项目告警 |
| 镜像 digest 与 Manifest 一致 | 每次执行 | Worker `REJECTED` |
| `required_secrets` 在 Worker 侧全部存在 | 接入自检 / 每次执行 | `BLOCKED`（配置错误，退出码 3） |
| Runner 的 Contract 合规测试（Golden job → 合法 result） | 注册 / 升级 | 不允许发布到项目 |
| 弃用提醒：平台计划移除某 MAJOR | 提前 90 天 | Dashboard 告警 |

### 7.3 Runner Pack 独立升级

- Runner Pack 版本与平台版本无关；项目配置里**固定** Runner 版本（例如 `collection-runner@1.4.2`），升级 = 修改项目配置并通过"升级回归"（见接入流程文档第 6 节）。
- 支持并存：同一 Worker 可同时持有多个版本的镜像，按 job 中的版本选择。
- 回滚 = 把项目配置改回旧版本。

## 8. 第一个 Runner Pack：Collection Runner Pack

**不修改 crm_regression 代码**：用一个薄包装层（`collection-runner-pack`，单独的仓库或目录）实现 Contract：

```
collection-runner-pack/
├── runner-manifest.json
├── Dockerfile               # FROM python:3.11 + playwright；COPY 指定 commit 的 crm_regression
└── aiqe_entry.py            # 1 读 job.json → 2 转换为 run_regression.py 参数 → 3 运行 → 4 读取 reports/<run>/results.json → 5 转换为 result.json
```

参数映射：

| job.json | run_regression.py |
|---|---|
| `selection.requirements[].external_key = PROJ-645` | `--story PROJ-645` |
| `selection.requirements[].external_key = PROJ-645:AC-03` | `--ac PROJ-645:AC-03` |
| `selection.layers = ["api"]` | `--layer api` |
| `read_only = true` | `-m "not write"`（另有 crm_regression 自身四层只读保护） |
| `environment.name = uat` | `--env uat` |
| 邮件 | 始终 `--no-mail`（结果由平台交付） |

结果映射（crm_regression `results.json` → Contract）：

| crm_regression 字段 | Contract 字段 |
|---|---|
| `nodeid` | `test_key` |
| `story` | `requirement.external_key` |
| `acs[]` | `acceptance_criteria[].external_key` |
| 标题开头的 `TC-xx` | `test_case.external_key` |
| `outcome`、`reruns` | `final_status`、`first_attempt_status`、`attempts[]`（`reruns > 0` 时首次状态记为 FAILED） |
| `steps`、`expected`、`observations` | 同名字段 |
| `message` + `core/failure_analysis.classify()` | `error.message` + `error.category` + `category_basis` |
| `shots`、`db`、`api_summary` | `evidence[]`（截图、db_query、api_call） |
| `t_start` / `t_end` | `attempts[].started_at` / `finished_at` |
| `account` | `account`（别名） |
| 顶层 `env`、`base_url`、`deployment.revision` | `environment.name`、`base_url`、`target_build` |

已知限制：

- crm_regression 的 `reruns` 只记录次数，不保留每次重试的证据；包装层只能还原"首次失败 + 最终结果"，`attempts[]` 中第一次的证据可能缺失（标为 `evidence: []`，不伪造）。
- `TC-xx` 不在标题中的用例只能提供 `requirement`，`test_case` 用 `nodeid` 作为 `external_key`，平台标 `UNRESOLVED`。

示例（节选，数据为说明用的 Synthetic 示例）：

```json
{
  "contract_version": "1.0",
  "tenant_id": "6f1c2a9e-1b2c-4d3e-9f00-000000000001",
  "project_id": "6f1c2a9e-1b2c-4d3e-9f00-0000000000a1",
  "execution_id": "0b7d6c4e-5a4b-4c3d-8e2f-000000000123",
  "runner": { "name": "collection-runner", "version": "1.0.0" },
  "framework": { "name": "pytest+playwright+pytest-bdd", "version": "pytest 8.3 / playwright 1.48" },
  "script_version": { "repo": "example-org/qa-automation", "commit_sha": "abc1234", "dirty": false },
  "environment": { "name": "uat", "target_build": "collection-<replicaset-hash>" },
  "execution_status": "COMPLETED",
  "started_at": "2026-12-29T09:00:00Z",
  "finished_at": "2026-12-29T09:12:41Z",
  "results": [
    {
      "test_key": "tests/bdd/test_proj645_xxx.py::test_scenario_example[uat-account-1]",
      "title": "TC-05 Example scenario title",
      "requirement": { "external_key": "PROJ-645" },
      "acceptance_criteria": [{ "external_key": "PROJ-645:AC-03" }],
      "test_case": { "external_key": "TC-05" },
      "layer": "ui",
      "account": "uat-account-1",
      "final_status": "PASSED",
      "first_attempt_status": "FAILED",
      "attempts": [
        { "attempt": 1, "status": "FAILED", "started_at": "2026-12-29T09:01:00Z", "finished_at": "2026-12-29T09:01:30Z",
          "error": { "category": "ENVIRONMENT", "message": "502 Bad Gateway", "category_basis": "rule: 5xx before check" },
          "evidence": [] },
        { "attempt": 2, "status": "PASSED", "started_at": "2026-12-29T09:01:35Z", "finished_at": "2026-12-29T09:02:02Z",
          "evidence": [{ "evidence_id": "ev-1", "kind": "screenshot", "artifact_path": "screenshots/tc05-1.png",
                         "sha256": "0000000000000000000000000000000000000000000000000000000000000000", "redacted": true }] }
      ],
      "data_class": "real_uat"
    }
  ]
}
```

## 9. 安全要求汇总

| 要求 | 机制 |
|---|---|
| Runner 不能访问其他租户数据 | 每租户独立 Worker + 每执行独立沙箱；只挂载本 job 目录；无平台令牌；上传前缀被签名锁定在本租户 / 本执行 |
| Runner 不能伪造身份 | 身份字段以签名 job 为准，Worker 覆盖比对 |
| 结果可追溯 | `script_version.commit_sha` + `runner.version` + 镜像 digest + 每个证据 sha256 |
| 不伪造 | 平台重新计算 summary；缺证据就是缺证据（`evidence: []`），不补 |
