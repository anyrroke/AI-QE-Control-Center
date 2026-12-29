# AI QE Platform — Technical Risk Register

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29 · 概率 / 影响为评估值

## 1. 风险清单

| ID | 风险 | 级别 | 概率 | 影响 | 缓解 | 负责人 |
|---|---|---|---|---|---|---|
| R-01 | 公司未批准把 UAT 数据（含客户个人信息）发送给外部 LLM API；或无平台专用 API Key | **Critical** | 40% | AI 层全部阻塞 | Day 0 提交数据合规申请；脱敏网关；先用 Synthetic Story 开发 | 用户 + 公司安全 / 合规 |
| R-02 | 工程师非脱产（当前每天有 collection 票务测试），有效时长 ≈ 3 h/天 | **Critical** | 70% | 周期 × 2 | 明确脱产比例；或把 MVP 目标改为 60 天 | 用户 / 主管 |
| R-03 | 范围过大：30 天同时做 8 个 Phase | **Critical** | 90% | 全部 Phase 质量不足、无法验收 | 采用 MVP-30（见 MVP 文档） | 用户 |
| R-04 | 多租户隔离漏洞（某个 API / 查询漏了 tenant 过滤、证据前缀错配） | **Critical** | 30% | 跨客户数据泄露 | 令牌推导 tenant + Repository 强制过滤 + PostgreSQL RLS + 自动越权测试集 + MinIO 前缀策略 | 开发 |
| R-05 | Kibana 无 service API key，只能用会过期的 SSO 会话 | High | 80% | 日志关联 / deploy 触发 / 失败分析降级 | 申请 API Key；MVP 在 Runner 侧使用会话并显式标注；过期则失败分析标 INCONCLUSIVE | 用户 + 运维 |
| R-06 | Jira API Token / OAuth App 未获批；Jira MCP 连接器 403 | High | 35% | 需求读取与 Bug 草稿无法自动化 | Day 0 申请；临时：手动导入 Story 文本 | 用户 + Jira 管理员 |
| R-07 | SQL Query Platform 仅 SSO cookie，无服务账号 | High | 60% | DB connector 无法无人值守 | 放在 Runner 侧、会话续期；申请服务账号 | 用户 + DBA |
| R-08 | Android：无被测 App、emulator 未就绪、Appium 3 driver 兼容警告 | High | 85%（若坚持 MVP 内） | Phase 4 Appium 部分无法验收 | Appium 移至 MVP-45；先确定被测 Android App 与设备 | 用户 |
| R-09 | AI 生成的自动化脚本质量不稳定（定位器、数据、断言） | High | 60% | 返工，"自动化"变成"人工修脚本" | Agent C 只生成草稿 + PR；静态检查 + `--plan`；人工合并 | 开发 |
| R-10 | UAT 不稳定 / 中途重新部署（已多次发生） | High | 70% | 执行结果噪声、E2E 验收延误 | 失败分类区分 Environment；deploy_watch 识别构建；验收允许重跑但保留首次结果 | 开发 |
| R-11 | 只能使用现有 2 个 UAT 账号（不得新建账号） | Medium | 100% | 并发执行与权限用例受限 | 每租户并发上限 1–2；临时角色 API 方案 | 用户 |
| R-12 | Runner Contract 未冻结即开发，导致执行 / 证据 / 报告返工 | Medium | 50% | 3–5 天返工 | Day 2 冻结 Contract + 契约测试 | 开发 |
| R-13 | 第二个租户无真实客户可用，隔离测试只能用 Synthetic 租户 | Medium | 90% | "多客户"仅被模拟验证 | 明确标注 Synthetic；用公开 demo 应用作 Tenant B | 用户 |
| R-14 | LLM Token 成本 / 速率限制 | Medium | 30% | 成本超预期或排队 | 每租户配额、缓存相同输入、选择较小模型 | 开发 |
| R-15 | 独立安全审查无人执行（Claude 不能自证） | Medium | 70% | Phase 8 只能 PENDING INDEPENDENT REVIEW | 提前预约公司安全团队 / 外部审查 | 用户 |
| R-16 | 证据存储增长与保留策略不明（含 PII 截图） | Medium | 40% | 存储成本、合规 | 保留期（例如 180 天，与现有 `KEEP_DAYS` 一致）、脱敏标记、按租户删除 | 开发 |
| R-17 | Customer-side Worker 网络部署需客户批准（出站 HTTPS 到平台） | Medium | 50%（外部客户） | 外部客户试运行延迟 | 协议做成出站拉取；collection 试点在本机 / 公司网 | 用户 |
| R-18 | 第三方 API 变化（Jira v3、GitHub、Kibana 版本） | Low | 15% | Connector 小修 | 契约测试 + Health Check | 开发 |
| R-19 | Docker daemon 未启动、Redis / Ruff / MyPy 未安装 | Low | — | 半天环境准备 | Day 0 安装 | 用户 |
| R-20 | GitHub PAT 无 workflow scope | Low | 100% | 无法触发 Actions | CI/CD connector 不在 MVP | 用户 |

## 2. 依赖关系

```
R-01 LLM 合规 ──► Phase 3 / 5 / 6（AI 部分）
R-06 Jira 授权 ──► Phase 2 Jira ──► Phase 3（真实 Story）──► Phase 5 Bug 草稿
R-07 DB 账号 ┐
R-05 Kibana ─┴─► Runner 侧证据 ──► Phase 5 日志关联
Runner Contract(R-12) ──► Phase 4 ──► Phase 6 ──► Phase 7
Phase 1 tenancy/RLS ──► 所有其他 Phase（R-04）
R-15 独立审查 ──► Phase 8 能否 ACCEPTED
```

## 3. Day 1 之前必须就位（Day 0 Checklist）

| # | 项目 | 阻塞的 Phase |
|---|---|---|
| 1 | 平台专用 Anthropic API Key + 公司对 LLM 数据处理的书面批准 | P3 / P5 / P6 |
| 2 | Jira API Token（或 OAuth App）——读 PROJ 项目，写权限待审批 | P2 / P3 / P5 |
| 3 | GitHub fine-grained PAT（只读 `collection-QA-automation` 及被测 repo） | P2 / P4 |
| 4 | SQL Query Platform 服务账号或确认 Runner 侧会话方案 | P2 / P5 |
| 5 | Kibana API Key 申请（或接受会话方案并标注限制） | P5 |
| 6 | 确认工程师每天可投入的开发时长 | 全部 |
| 7 | 启动 Docker；安装 Redis（可选）、Ruff、MyPy；准备 MinIO | P1 |
| 8 | 确定 Tenant B（Synthetic）用哪个 demo 应用 | P1 / P8 |
| 9 | 若坚持 Android：被测 App + AVD / 真机 + Appium uiautomator2 driver 验证 | P4 Appium |
| 10 | 预约独立安全审查人员 | P8 |
