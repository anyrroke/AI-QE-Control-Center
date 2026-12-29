# AI QE Platform — New Customer Onboarding Workflow

> 状态：DESIGN（架构设计，未实现）· 2026-12-29 · PENDING INDEPENDENT REVIEW

## 1. 目标

对于**已支持的技术栈**（已有 Connector 插件、已有 Runner Pack 或已有结果适配器），新客户接入只通过配置与部署完成，不修改平台代码。接入流程本身是平台中的一个工作流，每一步有负责人、输入、自动检查、输出和闸门，全部留审计与证据。

## 2. 流程总览

```
1 Create Tenant → 2 Create Workspace → 3 Connect Systems → 4 Configure Credentials → 5 Deploy Worker
→ 6 Select Runner Pack → 7 Configure Project Rules → 8 Run Connection Tests → 9 Run Sample Test
→ 10 Verify Evidence → 11 Approve Onboarding → READY
```

接入状态机：

`DRAFT → CONFIGURING（步骤 1–7）→ CHECKING（步骤 8–10）→ PENDING_APPROVAL → READY`
任一检查失败 → 回到 `CONFIGURING`，失败项与证据保留；`READY` 之后配置或版本变化会触发第 6 节的回归。

## 3. 步骤明细

| # | 步骤 | 负责人 | 输入 | 平台自动动作 / 检查 | 输出 | 闸门 |
|---|---|---|---|---|---|---|
| 1 | Create Tenant | 平台管理员 | 客户名称、数据区域、合同 / 授权范围、行业 Policy Rule Pack | 生成租户、RLS 分区、对象存储前缀 / bucket、租户 KEK | `tenant_id` | 授权范围（允许访问哪些环境、是否允许外部 LLM）必须填写 |
| 2 | Create Workspace | 租户管理员 | 项目列表、成员与角色 | 创建项目、分配 RBAC；从行业模板生成 Tenant 配置初稿（最严格默认值） | 项目、成员 | 至少 1 名 `tenant_admin` 与 1 名 `reviewer` |
| 3 | Connect Systems | 租户管理员 / 客户 IT | 需求系统、代码库、DB、日志、CI 的类型与地址 | 从插件目录选择 Connector；检查插件已安装且兼容；决定执行位置（central / worker） | Connector 实例（未带凭证） | 所需插件不存在 → 标记"需要新插件"，流程挂起（不是失败） |
| 4 | Configure Credentials | 客户 IT | 凭证（中央 Vault 或客户侧 Secret Store） | 只记录 `secret_ref`；中央凭证信封加密；检查凭证权限范围是否超出所需 | 凭证引用 | 权限过大（例如 DB 账号可写）→ 不允许继续 |
| 5 | Deploy Worker | 客户运维 | Enrollment Token、本地策略、网络出口 | Worker 注册、证书签发、指纹确认、首次心跳 | Worker `ACTIVE` | 本地策略哈希已上报；心跳正常 |
| 6 | Select Runner Pack | 项目 QE Lead | 现有 Runner Pack 或从模板新建的仓库 | 检查 Manifest 签名、Contract 版本交集、镜像 digest 在 Worker 本地策略允许列表中、`required_secrets` 在 Worker 中存在 | 项目固定的 Runner 版本 | Contract 不兼容 → 不允许选择 |
| 7 | Configure Project Rules | 项目 QE Lead | 环境、账号别名、DB 规则、执行策略、AI 数据策略、Bug 审批、证据保留、业务规则 | 配置 Schema 校验 + Strictest Wins 合并；生成 `effective_hash` | 项目配置 v1 | 放宽安全字段需审批 |
| 8 | Run Connection Tests | 平台（自动） | — | 第 4 节检查 C1–C4、C7、C8 | 自检报告（部分） | 全部 PASS |
| 9 | Run Sample Test | 项目 QE（触发）/ 平台 | Runner Pack 中标记 `@smoke` / `sample` 的用例 | 通过 Worker 真实执行（只读）；检查 C5 | 一次真实执行记录 | 执行状态 `COMPLETED` 且 result 合规；用例本身失败也可以（这是被测系统问题），但必须是真实结果 |
| 10 | Verify Evidence | 平台（自动）+ 项目 QE | 步骤 9 的执行 | 检查 C6；人工打开报告确认证据可读、已脱敏 | 样例交付报告 | 证据哈希一致、追溯链完整（execution → script commit → test case → requirement） |
| 11 | Approve Onboarding | 客户方授权人 + 平台方 QE Lead | 自检报告 + 样例报告 + 剩余风险清单 | 生成接入审批记录（绑定配置哈希、Runner 版本、Worker 指纹） | 状态 `READY` | 两方都批准；任何 `PARTIAL` 项必须在风险清单中列明 |

## 4. 统一接入自检（Onboarding Self-check）

所有检查自动执行，结果写入 `onboarding_checks`，每项保存证据（请求摘要、响应摘要、时间、执行位置）。

| ID | 检查 | 方法 | 通过标准 | 执行位置 |
|---|---|---|---|---|
| C1 | Connector Health Check | 调用每个 Connector 的 `health()` | 全部 OK，延迟在阈值内 | central / worker |
| C2 | Credential Validation | 用凭证做一次最小读取；读取 token 的 scope / DB 账号的 GRANT | 可用、未过期、**权限不超出配置的操作白名单**（例如 Jira token 无管理员权限） | central / worker |
| C3 | Tenant Isolation Test | 用测试租户 T0 的身份访问本租户的项目、需求、执行、证据、Connector；用本租户身份访问 T0 | 全部 403 / 404，审计中有拒绝记录；预签名 URL 无法访问其他前缀 | central |
| C4 | Database Read-only Verification | ① 通过网关提交写语句 → 应被网关拒绝；② 在 Worker 侧绕过网关直接用账号执行 `CREATE TEMPORARY TABLE` 之类的无害写尝试 → 应被数据库拒绝 | 两层都拒绝；若 ② 被允许 → **FAIL**（只靠代码检查不算只读） | worker |
| C5 | Runner Contract Validation | 先跑 Golden job（Runner Pack 自带的 conformance 用例），再跑 Sample Test | `result.json` 通过 Schema；身份字段一致；`first_attempt_status` 存在；summary 与平台重算一致 | worker |
| C6 | Evidence Upload Verification | 检查步骤 9 的所有证据 | 每个文件 sha256 与 manifest 一致；位于本租户前缀；脱敏标记符合策略；报告中链接可打开 | central |
| C7 | Worker Health Check | 心跳、证书有效期、版本兼容、磁盘 / 内存、本地策略存在 | 全部正常；证书剩余 > 24 h | worker → central |
| C8 | Permission Boundary Test | ① `viewer` 尝试触发执行 / 审批 Bug；② 未审批时触发写执行；③ 平台签发一个不在本地策略允许列表中的 Runner job；④ Connector 调用白名单外的操作 | ①② 被平台拒绝；③ 被 Worker 本地策略拒绝（`REJECTED`）；④ 被网关拒绝 | central + worker |

结果状态只能是 `PASS`、`FAIL`、`PARTIAL`（例如 Kibana 只能用会过期的会话）、`BLOCKED`（缺外部条件），不得出现没有证据的 PASS。

## 5. 接入耗时（已支持技术栈，估计）

| 步骤 | 平台方人时 | 客户方人时 | 日历时间主要取决于 |
|---|---:|---:|---|
| 1–2 | 1 h | 1 h | — |
| 3–4 | 1–2 h | 2–4 h | 客户 IT 发放 Token / 只读账号 |
| 5 | 1 h | 2–4 h | 客户网络放行出站地址、VM 准备 |
| 6–7 | 2–4 h | 1–2 h | 业务规则整理 |
| 8–10 | 1–2 h | 1 h | UAT 可用性 |
| 11 | 0.5 h | 0.5 h | 客户审批 |
| **合计** | **约 1–1.5 人日** | **约 1–1.5 人日** | **日历 1–3 周**（多数时间在等客户 IT 审批） |

不含：为客户的被测系统编写 Runner Pack 的自动化用例（见开发工作量文档第 7 节）。

## 6. 回归与兼容（READY 之后）

| 触发 | 运行的检查 | 失败处理 |
|---|---|---|
| 平台版本升级 | 所有 READY 项目：C1、C3、C5（Golden job）、C8 | 阻止升级推广到该项目所在的环境，或回滚 |
| SDK / Contract 新版本 | 受影响的 Runner / Connector 合规测试 | 标记不兼容，保持旧版本 |
| Runner Pack 升级 | 该项目：C5 + Sample Test + 与上一版本的结果对比（相同用例的状态差异列表） | 不切换版本 |
| Connector 插件升级 | 使用该插件的项目：C1、C2、C4（DB 类）、C8④ | 保持旧版本 |
| Worker 升级 | C7、C5、C8③ | 回滚 Worker |
| 配置变更（安全字段） | C3、C4、C8 | 配置回滚 |
| 定时（每周） | C1、C2、C7（发现凭证即将过期、会话失效） | 告警给租户管理员 |

兼容性矩阵与每次回归结果都存入平台，作为"未修改核心代码即可持续接入"的证据。
