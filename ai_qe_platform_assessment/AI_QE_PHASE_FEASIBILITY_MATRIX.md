# AI QE Platform — Phase Feasibility Matrix

> 状态：PRE-DEVELOPMENT ASSESSMENT · 2026-12-29
> 前提：1 名工程师 + Claude Code，6 h/天，复用 crm_regression，试点租户 = collection（UAT）。
> "30-Day Completion Probability" 指**该 Phase 在整个 30 日计划中按其验收标准完成**的概率（考虑它排在第几位、前面 Phase 是否延误），不是单独做它的概率。

## 6.1 Phase Feasibility Matrix

| Phase | Technical Feasibility | 30-Day Completion Probability | Estimated Workdays | Complexity | Major Risks |
|---|---:|---:|---:|---|---|
| Phase 1 Core Platform | 98% | 90% | 7 | Medium | RBAC 与审计做得过浅；Docker daemon 未启动等小问题 |
| Phase 2 Connectors | 85% | 60% | 7 | High | Jira API Token / OAuth 需公司批准；Kibana 无 service key；SQL Query Platform 用 SSO cookie，需服务账号 |
| Phase 3 Req & Test Design Agents | 90% | 55% | 7 | Medium-High | LLM API Key 与数据合规批准；输出质量需人工评审迭代 |
| Phase 4 Automation & Execution（Web/API） | 95% | 50% | 5 | Medium | 依赖 Runner Contract；UAT 可用性 / 部署中断；"从用例生成脚本"质量不稳定 |
| Phase 4 Android Appium 部分 | 75% | 15% | +5 | High | 本机 emulator 未就绪、Appium 3 driver 不兼容警告、collection 无 Android 被测对象 |
| Phase 5 Failure Analysis | 85% | 35% | 4 | Medium | Kibana 访问；重复缺陷识别准确率；"未经批准不建 Bug" 流程 |
| Phase 6 Evidence & Reporting | 95% | 35% | 3.5 | Low-Medium | 排在后面，受前序延误挤压 |
| Phase 7 Scheduler & Worker | 90% | 20% | 5 | Medium-High | 取消 / 超时 / 恢复 / 配额的测试耗时；客户侧部署需网络批准 |
| Phase 8 Security & Readiness | 70% | 10% | 9 | High | 需要独立安全审查（Claude 不能自证）；性能 / 故障注入 / 备份恢复测试量大 |

## 百分比依据

### Technical Feasibility（技术上能否做出来，不考虑时间）

- 98%（P1）：标准 Web 后端技术，无未知项。
- 95%（P4 Web/API、P6）：同类能力已在 crm_regression 生产使用（479 个用例 / Scenario、69 次历史 run、数十份 Jira 报告）。
- 90%（P3、P7）：技术成熟；P3 的不确定在 LLM 输出质量，P7 在 Worker 的故障语义。
- 85%（P2、P5）：技术可行，但取决于外部授权（Token、Kibana key）；P5 的"根因"准确性受证据完整度限制。
- 75%（Appium）：技术成熟，但当前没有被测 Android App、没有验证过的设备。
- 70%（P8）：防护措施本身可实现，但"通过独立安全审查"不由开发者控制；部分控制（Secret Rotation、备份恢复）需要基础设施方配合。

### 30-Day Completion Probability（计算方式）

按串行排期累计工作日（7 → 14 → 21 → 26 → 30 → 33.5 → 38.5 → 47.5）对比可用 22–26 个工作日，再考虑每个外部依赖的按时就位概率（Jira Token 0.8、LLM 合规 0.7、Kibana 方案 0.6、Android 环境 0.3）：

- P1 排在 Day 1–7：主要风险只有范围膨胀 → 90%。
- P2 结束于约第 14 工作日：0.9（P1 按期）× 0.8（Jira）× ~0.85（其余 Connector）≈ 60%。
- P3 结束于约第 21 工作日：依赖 LLM 合规 0.7 与 P2 → ≈ 55%（P3 部分可用 Synthetic Story 先开发，略高于简单相乘）。
- P4 结束于约第 26 工作日：刚好卡在 6 天/周的上限 → ≈ 50%。
- P5–P8 累计工作日超过 26，只能在前序明显提前时完成，概率逐级降到 35% / 35% / 20% / 10%。

> 若按并行模式 C（2 名工程师）重算，P5–P7 可提升到 55–70%，P8 仍 ≤ 30%（受独立审查限制）。
