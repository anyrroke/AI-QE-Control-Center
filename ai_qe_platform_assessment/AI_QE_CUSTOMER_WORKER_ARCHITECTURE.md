# AI QE Platform — Customer-side Worker Architecture

> 状态：DESIGN（架构设计，未实现）· 2026-12-29 · PENDING INDEPENDENT REVIEW

## 1. 目标

Worker 是部署在**客户自己网络**中的执行代理。它让平台可以在客户内部的 UAT、数据库、日志系统上执行测试，同时满足：

1. Worker 只持有本客户的凭证。
2. Worker 只执行经过平台签名、且符合客户本地策略的任务。
3. 结果安全地回传中央平台。
4. 支持身份认证、心跳、升级、撤销、审计。
5. **中央平台无法绕过权限直接访问客户内部系统**。

## 2. 总体结构

```
          客户网络（Customer B 内网）                          中央 Control Center
┌───────────────────────────────────────────┐            ┌───────────────────────────┐
│ AI QE Worker（容器 / VM）                   │  出站 HTTPS │ Worker API（mTLS）          │
│ ┌───────────────┐  ┌─────────────────────┐ │  mTLS       │  · 领取 job（长轮询）        │
│ │ Agent Daemon  │──│ Local Policy（客户控）│ │ ─────────► │  · 心跳                     │
│ │ 拉 job/验签/上报│  └─────────────────────┘ │            │  · 结果 / 审计上传            │
│ └──────┬────────┘  ┌─────────────────────┐ │            │  · 预签名证据上传 URL         │
│        │           │ Local Secret Store   │ │ ◄── 无入站  │ Job Signer（Ed25519, KMS）  │
│        ▼           │（客户 Vault/文件/K8s）│ │            │ Worker Registry / CRL      │
│ ┌───────────────┐  └─────────────────────┘ │            └───────────────────────────┘
│ │ Sandbox Runner│──► 客户 UAT / DB / 日志    │                     ▲
│ │（每 job 一个容器）│  （按出口白名单）          │   证据（预签名 URL） │
│ └───────────────┘                          │ ──────────────────► 对象存储（租户前缀 / 客户 bucket）
│ Local Audit Log（只追加，哈希链）            │
└───────────────────────────────────────────┘
```

## 3. 关键设计

### 3.1 只出站（Pull Model）

- Worker 主动连接平台（HTTPS 443，mTLS），**平台没有任何到客户网络的入站通道**；客户防火墙只需放行一个出站目的地址。
- 平台无法向 Worker 推送命令；Worker 只领取 job。Job 类型是**封闭集合**：`run_tests`、`connector_call`（白名单操作）、`self_check`、`collect_logs`（指定时间窗、只读）。不存在"执行任意命令"或远程 shell 类型。

### 3.2 身份与注册（Enrollment）

```
1 租户管理员在平台创建 Worker 登记 → 平台生成一次性 Enrollment Token（15 分钟有效，绑定 tenant_id）
2 客户运维在内网启动 Worker，输入 Token
3 Worker 本地生成密钥对（私钥不出 Worker），提交 CSR + Token
4 平台校验 Token → 签发短期客户端证书（例如 7 天，SAN 中包含 tenant_id 与 worker_id）
5 租户管理员在平台上确认 Worker 指纹 → Worker 状态 ACTIVE
6 证书到期前自动续期（用当前证书 + 心跳状态），续期失败则停止领取 job
```

- 每个 Worker 的证书只绑定**一个租户**；平台在每个请求中从证书推导 `tenant_id`，不接受请求体中的租户字段。
- 平台给 Worker 的 job、预签名 URL 都限定在该租户范围内。

### 3.3 任务授权（双重闸门）

| 闸门 | 谁控制 | 检查 |
|---|---|---|
| 平台闸门 | 平台 RBAC + 审批 | 发起人有权限；写操作 / 高风险执行有 `approval_id`；项目配置允许 |
| Job 签名 | 平台 Job Signer（私钥在 KMS） | Worker 用内置平台公钥验签；检查 `tenant_id` 与自身证书一致、`expires_at` 未过期、`execution_id` 未执行过（防重放） |
| **本地策略闸门** | **客户**（文件或客户侧配置，平台不能修改） | 允许的 Runner Pack 名称与镜像 digest、允许的环境、是否允许写、允许的 Connector 操作、执行时间窗、出口白名单 |

本地策略示例（`/etc/aiqe/local-policy.yaml`，客户维护）：

```yaml
tenant_id: "<customer-b tenant uuid>"
allowed_runners:
  - name: banking-mobile-runner
    digests: ["sha256:..."]
allowed_environments: [uat]
allow_writes: false
allowed_connector_operations:
  postgres: [query]
  loki: [search]
network_egress: ["uat-api.bank.internal:443", "uat-db.bank.internal:5432", "loki.bank.internal:3100"]
execution_windows: ["Mon-Fri 07:00-22:00 UTC+04:00"]
central_initiated_jobs: require_local_approval   # 可选：每个 job 需客户侧人员在本地 UI 确认
```

**平台配置与本地策略冲突时，以本地策略为准（更严格者胜）**。这保证"中央平台无法绕过权限直接访问客户内部系统"：即使平台被攻破并签发恶意 job，Worker 仍只会执行客户允许的 Runner、访问客户允许的主机、执行只读操作。

### 3.4 凭证

- 凭证保存在客户侧 Local Secret Store（客户 Vault、K8s Secret、或加密文件），**从不上传平台**。
- Runner 沙箱只注入 Runner Manifest 中声明、且本地策略允许的凭证名称。
- 一个 Worker 只服务一个租户，因此物理上不可能持有其他客户的凭证。
- 平台侧只知道"凭证名称存在 / 不存在 / 最近一次校验结果"（由自检上报）。

### 3.5 执行沙箱

- 每个 job 启动一个新的容器（只读根文件系统、非 root、CPU / 内存 / 时长限制、`--network` 只允许出口白名单）。
- 只挂载 job 目录（`job.json`、`artifacts/`、`result.json`）；执行结束后销毁容器与临时目录（证据上传完成后）。
- Mobile 场景：Worker 主机连接客户的设备 / 模拟器 / 设备云，Appium Server 作为 sidecar；设备访问同样受本地策略控制。

### 3.6 结果回传

```
Runner 写 result.json + artifacts/
→ Worker 校验 Schema、覆盖并比对 tenant_id / project_id / execution_id
→ 本地脱敏（按项目 AI / 证据策略）
→ 计算每个文件 sha256，生成 manifest，用 Worker 私钥签名
→ 向平台申请预签名 URL（只对 tenant/<tid>/executions/<eid>/ 前缀有效，15 分钟）
→ 上传证据 → 上传 result.json + 签名 manifest
→ 平台验签、核对哈希、重算 summary、入库
```

可选（敏感客户）：证据存放在**客户自己的 bucket**，平台只保存元数据与哈希；报告中证据链接指向客户存储，由客户的访问控制决定谁能查看。

### 3.7 心跳与健康

- 每 30 秒心跳：版本、证书到期时间、本地策略哈希、可用 Runner 镜像、磁盘 / 内存、正在执行的 job、最近一次自检结果。
- 3 次心跳缺失 → `UNHEALTHY`，平台不再分配 job；正在执行的 job 超时后标 `TIMED_OUT`（不是 PASSED）。
- 本地策略哈希变化会被记录（平台可见"客户修改了策略"，但看不到也改不了具体内容以外的部分 —— 是否上报策略全文由客户决定）。

### 3.8 升级

| 方式 | 说明 |
|---|---|
| 版本发布 | Worker 镜像由平台签名发布（cosign / Ed25519），附变更说明与兼容的 Contract / SDK 版本 |
| 客户控制 | 默认**不自动升级**；平台提示新版本，客户运维执行升级（或在本地策略中开启自动升级的时间窗） |
| 分阶段 | 先升级一个 Worker 运行自检 + 升级回归，通过后再升级其余 |
| 回滚 | 保留上一个版本镜像，一条命令回滚 |
| 兼容 | 平台同时支持当前与上一个 Worker MAJOR 版本 |

### 3.9 撤销

| 触发 | 动作 |
|---|---|
| 租户管理员在平台撤销 | 证书加入 CRL；平台拒绝其所有请求；未完成 job 标 `CANCELLED` |
| 客户本地停用 | 停止 Worker 或删除本地策略中的允许项；平台显示 `OFFLINE` |
| 疑似泄露 | 撤销证书 + 撤销该 Worker 签过的、尚未入库的结果；客户轮换本地凭证 |
| 客户合同终止 | 撤销全部 Worker；按保留策略删除证据（见配置规范） |

### 3.10 审计

- Worker 本地审计日志：每个 job 的领取、验签、本地策略判定、凭证名称使用、出口访问、结果上传；只追加 + 哈希链。
- 定期批量上传到平台 `audit_logs`（带 Worker 签名），客户也可以接入自己的 SIEM。
- 平台侧审计：谁创建了 job、谁审批、签发了哪个 job、Worker 何时领取。
- 两侧可对账：每个 `execution_id` 在平台和 Worker 都有记录，缺任一侧即告警。

## 4. 威胁与控制对照

| 威胁 | 控制 |
|---|---|
| 平台被攻破，攻击者想访问客户内网 | 无入站通道；job 类型封闭；本地策略限制 Runner / 主机 / 操作；写操作默认禁止 |
| 攻击者伪造 job | Job 签名私钥在 KMS；Worker 验签；防重放 |
| Worker 被攻破 | 只能影响该客户；证书短期 + 可撤销；平台对 Worker 上传内容做 Schema 校验与哈希核对 |
| Runner Pack 恶意 / 有缺陷 | 镜像 digest 白名单；沙箱；出口白名单 |
| 跨客户证据串写 | 预签名 URL 锁定租户 / 执行前缀；平台按证书租户核对 |
| 证据含 PII 外泄 | Worker 侧脱敏；可选证据留在客户 bucket |

## 5. 对 Collection（Customer A）的落地

- Worker A 部署在用户本机或公司内网 VM（需公司 VPN 才能访问 UAT、SQL Query、Kibana）。
- Runner：`collection-runner`（crm_regression 包装，见 Runner Contract 规范第 8 节）。
- 本地 secret：UAT 账号、Keycloak storage state、SQL Query 会话、Kibana 会话（会过期 → 自检会报"认证过期"，退出码 4）。
- 本地策略：只允许 `uat`；写用例需平台审批且本地策略允许。
- MVP-30 中 Worker A 与平台可以在同一台机器上，但**仍走同一套出站协议与证书**，避免日后部署到客户网络时返工。
