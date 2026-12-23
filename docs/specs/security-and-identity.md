# 路由鉴权、信任根、身份治理与恶意数据防护规范

> **定位**：本专题承接原总纲 §5、§9.4、§11、§13.4–§13.9、§13.11、§13.13、§13.16–§13.17，作为 HTTP 路由与 CORS、官方信任根、Key-only PoP、Contributor/Device 身份生命周期、密钥恢复与内容治理的**单一真相源**。\
> **关联文档**：[架构决策台账](../decisions.md) · [协议与放置规范](protocol-and-placement.md) · [存储与配额规范](storage-and-quota.md) · [运维与升级规范](ops-and-upgrade.md)

---

## 1. 路由表、鉴权边界与 CORS

### 1.1 Node 与 Control Plane 关键路由矩阵

| 路由 | 所属服务 | 受众 | 鉴权与例外说明 | 存储 |
|---|---|---|---|---|
| `POST /sync` | Node | 旧 KISS 客户端 | 原 `AUTH_VALUE` 派生 Bearer | `SyncObject` + 旧 KV 回退 |
| `GET /rules?psk=` | Node | 旧规则分享 | 原 Share PSK（严禁记录完整 query） | `SyncObject` + 旧 KV 回退 |
| `GET /v1/health`, `/v1/info` | Node | 节点发现 | 最小只读公开（脱敏，不含私有统计或可枚举信息） | Node 状态 |
| `POST /v1/node/setup/bind` | Node | 节点首次绑定 | **Key-only 显式例外**：一次性 `OWNER_SETUP_TOKEN` + 防重放挑战 + 失败限流（两阶段绑定，见 §3.2） | `SharedNodeObject` SQLite |
| `GET /v1/resources/:id` | Node | 已授权设备 | Official Capability + Device PoP（只读不写 nonce 表） | `SharedNodeObject` SQLite |
| `GET /v1/resources/:id/candidates` | Node | 已授权设备 | Official Capability + Device PoP（只读不写 nonce 表） | `SharedNodeObject` SQLite |
| `GET /v1/resources/:id/candidates/:cid` | Node | 已授权设备 | Official Capability + Device PoP（只读不写 nonce 表） | `SharedNodeObject` SQLite |
| `GET/HEAD /v1/resources/:id/candidates/:cid/blob`（推荐方向，P2 冻结） | Node | 已授权设备 | Official Capability + Device PoP + Resource/Candidate 引用与 Tombstone 校验（**禁止仅凭裸 `:hash` 绕过 Namespace scope 与下架校验**） | `SharedNodeObject` SQLite |
| `POST /v1/resources/:id/candidates` | Node | 贡献者 | Official Capability + Device PoP（持久化 nonce）+ Submission 内容签名 | `SharedNodeObject` SQLite |
| `POST /v1/internal/repair` | Node | Peer 节点 | 官方 Node Admission Cert + 请求签名 + epoch + 数据授权证据（专注低频 Read Repair 与历史交接） | `SharedNodeObject` SQLite |
| `GET /v1/node/me/{stats,budget,status}` | Node | 节点拥有者 | 绑定本节点的 Owner 授权 + Device PoP + `node:stats:read` | Node 本地账本 |
| `POST /v1/node/admin/*`（含 `local-block`） | Node | 节点拥有者 | 绑定本节点的 Owner 授权 + Device PoP（持久化 nonce）+ 管理 scope + 在线/新鲜撤销检查 | Node 设置 |
| `GET /v1/revocations/*`, `GET /v1/governance/tombstones/*` | Control Plane | Node / Client | 不可变签名静态快照（走 CDN/ETag 缓存） | Control KV/D1 |

### 1.2 Router 与安全跨域（CORS）约束

- **路由隔离**：Legacy 路由绝不落入通用 Artifact 中间件；`AUTH_VALUE` 永不用于 Shared 鉴权，缺失 `AUTH_VALUE` 时仅 Legacy 路由 fail-closed，不影响 `shared` 档案。
- **既有源码核对**：现行 `src/index.js` 在 OPTIONS 前检查 `AUTH_VALUE`，且 `handleOptions()` 回显 `Access-Control-Request-Headers`。新 Shared 路由必须拆分处理：
  - `/v1/*` 的合法浏览器 OPTIONS 按路径、方法、Origin 和 Header 白名单快速响应，**不查 D1/R2、不验签名、不索取 Capability**；
  - 显式允许 `Authorization`、`Content-Type`、`X-SAN-Time`、`X-SAN-Nonce`、`X-SAN-Signature`、`X-SAN-Body-SHA256` 及最终冻结的幂等键/Range Header，不得用 wildcard 替代显式 `Authorization`；
  - 成功与错误响应（含 401/429/507）均须返回 CORS Header 并按需 expose `ETag`、`Retry-After`、`Content-Range` 与请求 ID；
  - `/v1/internal/*` 不提供浏览器跨域入口，绝不向通用 OPTIONS 开放；Header 预检须用真实浏览器验收。

---

## 2. 官方控制面强信任与分层密钥锚点

网络身份必须依赖密码学锚点，而非可编辑 URL 或仅靠 HTTPS：

```text
Official Trust Manifest (内置于生产发行物)
  network_id: kiss-artifact-prod-v1
  control_origin: https://<官方固定域名>     # 发布前填入真实域名
  offline_root_keys: [root_kid -> Ed25519 Offline Root Public Key]
  signing_key_roles: directory | auth | rules | release | governance
  trust_manifest_version: 1
```

> [!IMPORTANT]
> **Offline Root + Online Intermediate Key 分层**：客户端与节点内置的是**离线 Root 公钥（Offline Root）**。在线 Control Plane Worker 仅持有由 Offline Root 签发的短期**在线签发密钥（Online Intermediate Signing Key）**证书链（按 `directory` / `auth` / `rules` / `release` / `governance` 分角色）。一旦线上 Worker 密钥泄露，可用 Offline Root 立即撤销并签发新 Intermediate Key，而无需强制全网客户端发版升级。

1. 生产运行时禁止通过远端普通 Rules、网页参数或用户设置替换 `control_origin` 或 Trust Root；开发调试环境必须显式使用 `network_id=kiss-artifact-dev-v1` 与独立 dev keyring/D1/KV，绝不与生产互通。
2. 注册、心跳、Directory、Namespace Registry、Rules、Release、Revocation 与 Capability 均须绑定 `network_id`、`issuer`、`kid`、`issued_at`、`expires_at` 并验证至 Offline Root 的完整签名链。
3. 官方向通过双向挑战的节点签发 **Node Admission Certificate**；无官方证书的自建节点被 Client 与 Peer 拒绝。
4. **中心失联边界**：离线 GET 仅在缓存目录、Capability 与所需撤销快照均有效期间降级服务；确认失联或任一必需证明失效时写入 fail-closed（刷新失败信号、最大探测间隔与恢复条件在 P2 冻结）。

---

## 3. 贡献者、节点与设备身份隔离

### 3.1 四大隔离信任域

| 凭据 | 归属与存放 | 私有 `/sync` | Contributor 管理 | Shared 读写 | Node 统计 |
|---|---|---|---|---|---|
| `AUTH_VALUE` | Worker Secret | ✅ 保持旧规则 | ❌ | ❌ | ❌ |
| Contributor Private Key | 所有者本地生成备份（`contributor_id = "contrib_" + random_128bit`，永久稳定） | ❌ | ✅ 签敏感管理动作 | ❌ 不送往节点 | 可授权设备 |
| Device Private Key + Official Capability | 每客户端实例独立生成（`device_id = hash(device_pub)`） | ❌ | 仅已授权管理 scopes | ✅ | 有 `node:stats:read` 才可 |
| Node Private Key + Admission Cert | 首次启用共享时由 Worker 生成存本地 `SharedNodeObject` SQLite（决策 D-08，不导出） | ❌ | 仅归属证明 | 仅 Peer-to-Peer | 仅签本节点数据 |
| `DEPLOY_HOOK_URL` | Worker Secret | ❌ | ❌ | ❌ | ❌ |

UI 必须分开命名各凭据，任何“重置 Key”按钮均须明确类型，禁止一键连带重置。

### 3.2 首次节点绑定与 `OWNER_SETUP_TOKEN` 两阶段状态机

首次绑定由本地向导生成 Contributor Key Pair，并由用户在节点配置独立的一次性 `OWNER_SETUP_TOKEN` Secret（与 `AUTH_VALUE` 彻底分离）。

为防止“节点先永久消费 Token，但后续向 Control Plane 登记失败导致节点永久卡死”，Node 本地 `SharedNodeObject` SQLite 必须实现**两阶段绑定状态机**：

```text
UNBOUND
  ↓ 校验 OWNER_SETUP_TOKEN + 防重放挑战 + Contributor 签名（限流）
  ↓ Node 本地生成/锁定 Node Key Pair，记录绑定意图
BINDING_PENDING (bound_contributor_id, node_key_id, setup_expires_at)
  ↓ 提交双向签名至 Control Plane 并完成 Endpoint 控制权挑战
  ↓ 收到 Control Plane 签名的 Registration Receipt + Node Admission Certificate
BOUND (永久禁用 OWNER_SETUP_TOKEN 校验，UI 提示用户可手动从 Cloudflare Dashboard 删除该 Secret)
```

- 处于 `BINDING_PENDING` 时，同一 `contributor_id` 可幂等重试向 Control Plane 注册；若超时或需放弃，仅允许在带原 `OWNER_SETUP_TOKEN` 验证或显式重置流程下回退至 `UNBOUND`；一旦进入 `BOUND` 则永久拒绝 `OWNER_SETUP_TOKEN`。
- 禁止公开无验证的 owner-claim 接口；Endpoint 探测须严格校验 HTTPS、禁用任意重定向、拦截私网/环回/链路本地地址，防止 SSRF。

### 3.3 最多 10 个 `ACTIVE` Device Identity（决策 D-07）

- 一个 `contributor_id` 全网最多持有 **10 个 `ACTIVE` Device**（不因拥有多个 Node 翻倍）；这是**登记身份数限制**，而非物理设备数保证（界面显示“活跃设备授权 3/10”）。
- Control Plane D1 核心表：`contributors`（含 `current_key_version`、`auth_epoch`、`recovery_public_key`、`state`）、`contributor_keys`、`contributor_key_rotations`、`contributor_nodes`、`contributor_devices`、`contributor_credits`、`contributor_entitlements`。
- **服务端原子席位校验**：绑定与重新激活 `REVOKED` 设备必须走同一规则，在单条条件 SQL（如 `INSERT ... SELECT ... WHERE (SELECT COUNT(*) ...) < 10`）或带约束 `batch()` 中原子确认 Contributor 为 `ACTIVE`、`key_version`/`auth_epoch` 未变、挑战未消费且席位 `< 10`；并发争抢第 10 席位时至多一个成功。
- 设绑定变更频率限制（候选值每天最多 5 次）；贡献权益可提升用户在项目中的服务权限，**绝不允许覆盖志愿节点本地的 `SHARED_MAX_STORED_BYTES` 等硬预算**。

### 3.4 Contributor Key 轮换与应急恢复（情形 A / B / C）

- **情形 A（正常轮换，旧私钥仍在）**：旧私钥签 `ROTATE` + 新私钥签 possession proof → Control Plane 原子递增 `current_key_version` 并归档旧公钥。**仅情形 A 保留既有 Node 归属与最多 10 个 ACTIVE Device**；不触碰 `AUTH_VALUE`。
- **情形 B（旧私钥丢失，用离线 Recovery Key 恢复）** 与 **情形 C（疑似泄漏应急）**：
  - 必须先验证 Recovery 签名/授权挑战再冻结敏感操作（防匿名冻结攻击）。
  - **安全默认**：原子推进 `auth_epoch` 并**撤销全部现有 Device、Owner 会话与派生管理 grant**；新主 Key 逐个验证 Device PoP 重新绑定（仍受 10 席上限约束，贡献历史与 `contributor_id` 不变）。
  - **被动告警与延迟生效窗口约束**：因无主动推送服务（无邮箱/短信/Push），“向现存设备发送异常提醒”为客户端下次与 Control Plane 通信时的**被动告警**；因此恢复延迟生效窗口必须**显著大于读 Capability 最大 TTL（建议 ≥ 48–72 小时）**，确保合法在线设备有机会感知并拦截恶意恢复。
  - 若既无旧主私钥也无 Recovery Key，**严禁**凭 `/sync` 密码、Node URL 或邮箱文本自动认领旧身份。

---

## 4. Key-only 准入、请求 PoP 与撤销快照

### 4.1 初期闭锁与防跨节点转用 PoP（决策 D-06）

MVP 必须 `SHARED_NETWORK_ACCESS_MODE = key_required`，全部 Shared 读/写/列举/Blob 下载均须携带短期 `Signed Capability` + 设备 `PoP`，**不支持匿名读**。

```text
Authorization: SAN-Capability <compact_token>
X-SAN-Time: <unix_seconds>
X-SAN-Nonce: <unique_request_nonce>
X-SAN-Body-SHA256: <sha256_of_exact_request_body_or_empty_body>
X-SAN-Signature: <DeviceKey.signature_of(
  purpose, network_id, target_node_id, canonical_target_uri,
  method, query_hash, range_header, body_sha256, timestamp, nonce, token_hash)>
```

- 签名输入采用 JCS / 长度 framing，拒绝易歧义字符串拼接；PoP 必须绑定 `target_node_id` 与从已验 Directory 取得的 `canonical_target_uri`（含 scheme、host、port、path）及 `Range` 等影响成本的 Header，确保发往 B 的请求转发给 C 时必败。
- **读写防重放分层（防 SQLite 写放大）**：`GET` / `HEAD` 等幂等只读请求仅校验 PoP 签名与短时间窗（如 ±60s），**不写入 `nonce_replay_window`**；仅 `POST` 写入与 `/v1/node/admin/*`、`/v1/node/setup/bind` 等有副作用的请求持久化消费 nonce。
- 认证请求不自动跟随跨 origin 重定向；不得在 URL query 上传 Token、私钥或旧密码。

### 4.2 统一 TTL、撤销快照与 Tombstone 传播

- **候选 TTL 基线（P2/P6 冻结）**：读 Capability ≤ 24h、普通写 ≤ 2h、管理 ≤ 15m；组合 scope 取最严期限。
- **撤销快照（Revocation Snapshot）**：Control Plane 发布版本化、防回退的签名快照/增量（至少包含已撤销 `device_id` 集合与 `contributor_id → min_auth_epoch` 映射），通过静态快照 + CDN/ETag 分发。管理操作（`device:bind`、`node:link`、`key:rotate`、`/v1/node/admin/*`）必须在线核对或检验足够新的撤销快照，过旧即拒绝；不把“管理凭证 15 分钟”夸大为全网所有读写凭证 15 分钟生效。
- **全网 Tombstone 传播**：治理下架事件采用签名静态快照/增量通道向节点分发，P4/P6 须冻结最大生效延迟与刷新策略（不能仅依赖 2 小时一次的普通心跳）；同时节点所有者可通过 `POST /v1/node/admin/local-block` 即时屏蔽本地单条违规/版权争议内容。

---

## 5. 恶意数据防护、评分与关键接口/表清单

### 5.1 分层防护与声明式网站规则

- **前端防护**：OCR/翻译/字幕/网站规则一律视为不可信数据，严禁将贡献者提交的 JS、事件处理器或 HTML 直接注入网页执行。
- **网站双语翻译规则（`web.translation.rule/v1`）**：仅允许声明式 JSON Schema（受限选择器、动作枚举、启停条件），禁止脚本、`eval`/Function、可执行 URL 与未验证正则。
- **评分与淘汰（P7）**：MVP 由 Node 基于官方 Signed Rules 与本地特征确定性算分；淘汰采用 `Top K + Newest N + 受保护候选`，先逻辑 Tombstone 再在保留期后 GC，禁止仅因刷低分立即物理删除。

### 5.2 核心错误码分组（完整 HTTP 映射与重试语义在 P2 `docs/api.md` 冻结）

- **认证/准入**：`NETWORK_KEY_REQUIRED`(401)、`NETWORK_KEY_INVALID`(401)、`DEVICE_PROOF_INVALID`(401)、`CAPABILITY_EXPIRED`(401)、`NETWORK_ACCESS_DENIED`(403)、`DEVICE_REVOKED`(403)、`OWNER_PROOF_INVALID`(403)、`CONTRIBUTOR_SUSPENDED`(403)、`NETWORK_ID_MISMATCH`(403)
- **配额/状态**：`ARTIFACT_TOO_LARGE`(413)、`NODE_BUDGET_EXHAUSTED`(429)、`NODE_CAPACITY_EXHAUSTED`(507)、`SHARED_NODE_DISABLED`(503)、`INSUFFICIENT_REPLICAS`(503)、`DISCOVERY_INCOMPLETE`（待冻结状态码）、`DEVICE_LIMIT_REACHED`(409)、`NODE_OWNERSHIP_NOT_VERIFIED`(409)

### 5.3 Control Plane 身份与治理 API 草案

```http
# 身份与设备生命周期
POST   /v1/contributors/register
POST   /v1/contributors/nodes/link
POST   /v1/contributors/devices/challenge
POST   /v1/contributors/devices/bind
GET    /v1/contributors/me/devices
DELETE /v1/contributors/me/devices/{device_id}
GET    /v1/contributors/me/entitlements
GET    /v1/contributors/me/keys
POST   /v1/contributors/me/rotate/challenge
POST   /v1/contributors/me/keys/rotate
POST   /v1/contributors/recover/start
POST   /v1/contributors/recover/complete
POST   /v1/contributors/me/keys/revoke

# Namespace Registry（只读快照 + 受限治理）
GET    /v1/namespaces/catalog
GET    /v1/namespaces/{namespace_id}/schema
GET    /v1/namespaces/{namespace_id}/compat
POST   /v1/admin/namespaces/propose
POST   /v1/admin/namespaces/publish
```

### 5.4 安全与容量必验清单（P3 / P6）

1. 未启用共享时绝无共享 R2 PUT，Legacy `/sync` 照常工作；`AUTH_VALUE` 与 Network Key 永不互通。
2. 并发 PUT 争抢最后 1 MiB 容量至多一个成功；跨日/月切换不清零永久容量；PUT 未知状态不错误释放预约。
3. 10 个 Device 正常绑定，第 11 个返回 409；并发争抢第 10 席或重新激活不超额。
4. 跨节点转用 PoP 必败；匿名 GET/HEAD/LIST/BLOB/PUT 全部 401/403；`OWNER_SETUP_TOKEN` 两阶段失败可重试、`BOUND` 后永久失效。
5. 正常轮换保留设备；B/C 恢复原子推进 `auth_epoch` 并撤销含事前攻击者绑定的全部设备；匿名恢复不冻结身份；旧派生 grant 禁续签。
