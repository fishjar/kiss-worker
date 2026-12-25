# 路由鉴权、信任根、身份治理与恶意数据防护规范

> **定位**：本专题承接原总纲 §5、§9.4、§11、§13.4–§13.9、§13.11、§13.13、§13.16–§13.17，作为 HTTP 路由与 CORS、官方信任根、Key-only PoP、Contributor/Device 身份生命周期、退出与重入与内容治理的**单一真相源**。\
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
| `POST /v1/internal/repair` | Node | Peer 节点 | 官方 Node Admission Cert + 请求签名 + epoch + 数据授权证据（专注低频 Read Repair ） | `SharedNodeObject` SQLite |
| `GET /v1/node/me/{stats,budget,status}` | Node | 节点拥有者 | 绑定本节点的 Owner 授权 + Device PoP + `node:stats:read` | Node 本地账本 |
| `GET /v1/node/me/profile` | Node | 节点拥有者 | 绑定本节点的 Owner 授权 + Device PoP + 资料读取权限 | Node 私有设置 |
| `POST /v1/node/admin/*`（运行设置与 profile 更新） | Node | 节点拥有者 | 绑定本节点的 Owner 授权 + Device PoP（持久化 nonce）+ 管理 scope + 在线/新鲜撤销检查 | Node 设置 |
| `GET /v1/revocations/*`, `GET /v1/governance/tombstones/*` | Control Plane | Node / Client | 不可变签名静态快照（走 CDN/ETag 缓存） | Control KV/D1 |

### 1.2 Router 与安全跨域（CORS）约束

- **路由隔离**：Legacy 路由绝不落入通用 Artifact 中间件；`AUTH_VALUE` 永不用于 Shared 鉴权，缺失 `AUTH_VALUE` 时仅 Legacy 路由 fail-closed，不影响 `shared` 档案。
- **既有源码核对**：现行 `src/index.js` 在 OPTIONS 前检查 `AUTH_VALUE`，且 `handleOptions()` 回显 `Access-Control-Request-Headers`。新 Shared 路由必须拆分处理：
  - `/v1/*` 的合法浏览器 OPTIONS 按路径、方法、Origin 和 Header 白名单快速响应，**不查 存储、不验签名、不索取 Capability**；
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
  online_signing_key_roles: directory | auth | rules | governance
  release_signer: offline_root
  trust_manifest_version: 1
```

> [!IMPORTANT]
> **Offline Root + Online Intermediate Key 分层**：客户端与节点内置的是**离线 Root 公钥（Offline Root）**。在线 Control Plane Worker 仅持有由 Offline Root 签发的短期**在线签发密钥（Online Intermediate Signing Key）**证书链（按 `directory` / `auth` / `rules` / `governance` 分角色）。一旦线上 Worker 密钥泄露，可用 Offline Root 立即撤销并签发新 Intermediate Key，而无需强制全网客户端发版升级。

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
| 统一入网 Key（Contributor 私钥的可粘贴表示） | 用户仅备份这一份，客户端临时导入 | ❌ | 签署设备登记和敏感管理意图 | ❌ 不发给节点 | 不直接访问 |
| Device Private Key + Official Capability | 每客户端实例独立生成（`device_id = hash(device_pub)`） | ❌ | 仅已授权管理 scopes | ✅ | 有 `node:stats:read` 才可 |
| Node Private Key + Admission Cert | 首次启用共享时由 Worker 生成存本地 `SharedNodeObject` SQLite（决策 D-08，不导出） | ❌ | 仅归属证明 | 仅 Peer-to-Peer | 仅签本节点数据 |
| `DEPLOY_HOOK_URL` | Worker Secret | ❌ | ❌ | ❌ | ❌ |

用户长期只需保存一个入网 Key。Device Key 和 Node Key 自动管理。部署时的绑定口令、Hook 及私人同步密码均独立，不用于新增设备。

### 3.2 首次节点绑定与 `OWNER_SETUP_TOKEN` 两阶段状态机

首次绑定由本地向导生成 Contributor 密钥对，向用户提供一份可复制备份的入网 Key。用户在节点配置独立的一次性 `OWNER_SETUP_TOKEN` Secret。连接和注册只发送公钥与证明。控制面以当前公钥定位稳定的 `contributor_id`，新设备无需再输入节点地址或用户编号。

为防止“节点先永久消费 Token，但后续向 Control Plane 登记失败导致节点永久卡死”，Node 本地 `SharedNodeObject` SQLite 必须实现**两阶段绑定状态机**：

```text
UNBOUND
  ↓ 校验 OWNER_SETUP_TOKEN + 防重放挑战 + Contributor 签名（限流）
  ↓ Node 本地生成/锁定 Node Key Pair，记录绑定意图
BINDING_PENDING (bound_contributor_id, node_key_id, setup_expires_at)
  ↓ 提交双向签名至 Control Plane 并完成 Endpoint 控制权挑战及最低服务验证
  ↓ 收到 Control Plane 签名的 Registration Receipt + Node Admission Certificate
BOUND (永久禁用 OWNER_SETUP_TOKEN 校验，UI 提示用户可手动从 Cloudflare Dashboard 删除该 Secret)
```

- 同一申请以登记代次、贡献者和节点公钥幂等重试。超时先与控制面对账，已提交则补取回执。只有确认未提交且旧申请已作废后才可凭有效绑定证明重启。已绑定代次的令牌永不复用。

**标准节点地址与唯一登记（D-13）**。初期仅接纳 [标准生产地址](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/) `https://<worker>.<account-subdomain>.workers.dev`。控制面严格解析 HTTPS 根地址，规范化主机为小写，检查固定标签数、DNS 标签和精确后缀。禁止用户信息、非默认端口、额外路径、查询、片段、重定向及已识别的预览地址。限制挑战目的地址，拒绝私网与任意回调。通过双向挑战后才能使用该 Endpoint 提取账户子域。

控制面在 D1 为有效登记分别约束账户子域和贡献者唯一，注册、重绑和并发争抢均原子检查。相同申请可幂等重试，冲突不得覆盖。离线、暂停或满载不释放席位。替换时先确认旧登记退出，撤销旧证书与资格，再验证新地址。子域改名必须重验。无需用户提交 Cloudflare API Token。

账户子域可更名，地址形状与挑战也无法单独证明永久账户 ID 或排除所有预览别名。P4 实测生产地址和预览别名识别，无法确认的地址不自动接纳。多账户仍可能属于同一人。自定义域名和 Go 节点待独立审核或验证方案落地后接入。


### 3.3 粘贴入网 Key 自动登记（D-07）

每个贡献者最多 **10 个 ACTIVE 设备身份**，包括首次登记的设备。一个浏览器 Profile 或安装实例算一个身份，重装丢失本地密钥可能占新席位。控制面管理贡献者公钥版本、`auth_epoch`、设备登记、节点归属和 `network_grants`。入网 Key 证明贡献者身份，能否使用网络仍由 NetworkGrant 决定。

1. 首台设备在节点验证通过后自动登记。新设备粘贴同一入网 Key 即可，无需扫码或旧设备在线批准。客户端先复用本机独立 Device Key，首次创建时先持久化再提交，重试不生成新身份。
2. 向官方控制面申请一次性挑战。客户端临时导入入网 Key，签署绑定网络、登记用途、当前贡献者、公钥版本、目标设备公钥和有效期的挑战，并提供设备自身持有证明。控制面核验两份证明。输入使用完即清空，失败也不缓存入网 Key；不发送私钥，不写日志、导出包或私人同步。
3. 控制面原子核对并消费一次性挑战、有效资格、贡献者状态及授权代次。已登记的同一 ACTIVE 设备幂等成功，不占新席位。新身份仅在少于 10 席时登记。并发争抢最后一席最多一个成功，第 11 个返回 `409 DEVICE_LIMIT_REACHED`，不得自动挤掉其他设备。响应丢失可用同一设备重新挑战。
4. 日常续签仅需有效设备证明和资格。按贡献者及设备 ID 单独撤销，立即释放席位、拒绝该设备续签并发布撤销记录，其他设备不变。已签凭证按 §4.2 失效。已撤销身份不能靠重放或自动登记复活，客户端收到撤销后停止重试，禁止静默换设备身份。 用户主动重新粘贴当前 Key 时生成全新设备身份并重新挑战，旧身份保持撤销。

### 3.4 入网 Key 管理与恢复边界

- 管理设备列表、单独撤销和轮换使用针对具体操作的新鲜贡献者证明。满 10 席时允许通过入网 Key 管理已有席位，无需先占新席。管理证明不能代替数据访问凭证。
- **单设备撤销的边界**：仍持有有效入网 Key 的人可以用全新设备身份再次登记。仅撤销某个设备不能收回已复制的入网 Key。正常换 Key 由旧 Key 授权并证明新 Key 持有权，更新公钥版本，保持贡献者 ID 和其余有效设备；旧 Key 不再允许登记。
- 疑似泄漏时须更换入网 Key，推进 `auth_epoch` 并撤销全部设备和派生会话。用户只备份新 Key，逐台重新粘贴登记。原节点绑定与私人同步不随之重置。
- 不设第二把恢复密钥。唯一 Key 丢失且仍控制部署时，只允许通过独立的新部署控制权挑战申请终止原登记（P4 冻结验证方式）。确认终止后重新入网。未能验证时拒绝重置。名称、邮箱、公开 URL 和旧口令均不能证明控制权。

### 3.5 网络准入资格（D-14）

`NetworkGrant` 是控制面授权记录，字段为 `grant_id`、`contributor_id`、`source`（node 或 manual）、`source_id`、`scopes`、`issued_at`、`expires_at`、`status`（有效、暂停、撤销、过期）。客户端用设备身份换取短期 Capability 并逐请求签署 PoP。不得把授权记录、初始绑定口令或兑换码当作数据面通行密钥。

- 初期只开放 node。首次注册、挑战和绑定使用独立引导流程，不要求已有网络资格，也不允许借此读取共享数据。节点通过注册与可用性验证后按节点 ID 签发资格，再绑定设备。续签须检查 grant、设备、授权代次和 scopes，凭证不得超出资格的有效期或范围。
- 从最后一次可用性证明起默认宽限 24 小时，之后暂停续签。退役前复验可恢复原身份与设备。主动暂停立即停止续签，保留登记和设备，恢复先复验。满载仍可读的 READ_ONLY 节点保留资格。上述状态均占用唯一登记。保留独立控制通道用于复验和退出，不能借其访问共享文件。
- 后期仅预留 manual。人工审核后签发一次性 Key，限时原子兑换并绑定贡献者，来源引用授权记录。兑换期限与资格有效期独立，首期不开放人工兑换接口。

### 3.6 最低服务与退出（D-19、D-20）

- JOINING 使用控制面签发的短时一次性探测授权，仅限目标节点的隔离测试位置和指定合成文件，写入、读回校验并清理，失败残留限时回收。满足[最低配置](storage-and-quota.md)并通过探测后激活。心跳配合低频抽查，满载核实读取，正常预算耗尽不作虚报。无真实流量不扣资格，持续拒绝服务、虚报或配置低于门槛时暂停并要求复验。
- 主动退出先本地停服、取消待提交和修复任务。控制面不可达则记录待确认，凭绑定登记代次且由贡献者签名的退出意图幂等重试。确认前不得在原登记上重开。控制面确认退出或退役时原子终止登记、吊销节点证书和 Grant、撤销设备与派生权限、释放两项唯一占位，发布撤销快照。离线传播受 §4.2 限制。退出不删除其他节点已接收的缓存。
- 建议连续失联 30 天自动退役，已确认且仍保持管理心跳的维护暂停不计失联。封禁立即停权，独立保留撤销、封禁和冷却记录，不允许借退出或重置解除限制。
- 云账户永久丢失时，新账户按新节点注册，旧登记按失联规则退役。原部署退出后重开也须新建登记代次，使用全新绑定令牌、入网 Key、贡献者 ID、节点 ID 与密钥、证书、Grant 和设备。禁止跨账户迁移、接管或继承历史权限与数据。原部署的隔离和清理见[存储规范](storage-and-quota.md)。


---

## 4. Key-only 准入、请求 PoP 与撤销快照

### 4.1 初期闭锁与防跨节点转用 PoP（决策 D-06）

MVP 必须 `SHARED_NETWORK_ACCESS_MODE = key_required`，全部客户端 Shared 读/写/列举/Blob 下载均须携带短期 `Signed Capability` + 设备 `PoP`，**不支持匿名读**。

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
- **撤销快照（Revocation Snapshot）**：Control Plane 发布版本化、防回退的签名快照/增量（至少包含撤销的 grant_id、已撤销 `device_id` 集合与 `contributor_id → min_auth_epoch` 映射），通过静态快照 + CDN/ETag 分发。管理操作（`device:bind`、`node:link`、`key:rotate`、`/v1/node/admin/*`）必须在线核对或检验足够新的撤销快照，过旧即拒绝；不把“管理凭证 15 分钟”夸大为全网所有读写凭证 15 分钟生效。
- **全网 Tombstone 传播**：治理下架事件采用签名静态快照/增量通道向节点分发，P4/P6 须冻结最大生效延迟与刷新策略（不能仅依赖 2 小时一次的普通心跳）。本地容量淘汰不改变全网治理状态。

---

## 5. 不可信输入与关键接口

### 5.1 内容安全分工

- **前端防护**：OCR/翻译/字幕/网站规则一律视为不可信数据，严禁将贡献者提交的 JS、事件处理器或 HTML 直接注入网页执行。
- 调用项目验证文件格式与内容安全，包括未来网站规则的声明式约束。节点校验协议封装、权限、摘要、大小和治理状态，不执行文件。

### 5.2 核心错误码分组（完整 HTTP 映射与重试语义在 P2 `docs/api.md` 冻结）

- **认证/准入**：`NETWORK_KEY_REQUIRED`(401)、`NETWORK_KEY_INVALID`(401)、`DEVICE_PROOF_INVALID`(401)、`CAPABILITY_EXPIRED`(401)、`NETWORK_ACCESS_DENIED`(403)、`DEVICE_REVOKED`(403)、`OWNER_PROOF_INVALID`(403)、`CONTRIBUTOR_SUSPENDED`(403)、`NETWORK_ID_MISMATCH`(403)
- **配额/状态**：`ARTIFACT_TOO_LARGE`(413)、`NODE_BUDGET_EXHAUSTED`(429)、`NODE_CAPACITY_EXHAUSTED`(507)、`SHARED_NODE_DISABLED`(503)、`DEVICE_LIMIT_REACHED`(409)、`NODE_OWNERSHIP_NOT_VERIFIED`(409)

### 5.3 Control Plane 身份与治理 API 草案

```http
# 身份与设备生命周期
POST   /v1/contributors/register
POST   /v1/contributors/nodes/exit
POST   /v1/contributors/nodes/link
POST   /v1/contributors/devices/challenge
POST   /v1/contributors/devices/bind
GET    /v1/contributors/me/devices
DELETE /v1/contributors/me/devices/{device_id}
GET    /v1/contributors/me/entitlements
GET    /v1/contributors/me/keys
POST   /v1/contributors/me/rotate/challenge
POST   /v1/contributors/me/keys/rotate
POST   /v1/contributors/me/keys/revoke

# Namespace Registry（只读快照 + 受限治理）
GET    /v1/namespaces/catalog
GET    /v1/namespaces/{namespace_id}/policy  # 类型标识按单一路径段编码
POST   /v1/admin/namespaces/propose
POST   /v1/admin/namespaces/publish
```

### 5.4 安全与容量必验清单（P3 / P6）

1. personal 不访问共享存储，Legacy `/sync` 照常工作。`AUTH_VALUE` 与 NetworkGrant 及设备凭证永不互通。
2. 无可淘汰项时，不同正文并发 POST 争抢最后 1 MiB 容量至多一个成功。跨日/月不清零库存，写入失败整体回滚。
3. 同设备重复登记不占席，10 席已满时仍可管理和撤销。并发争抢第 10 席不超额，第 11 个返回 409。
4. 跨节点转用 PoP 必败；匿名 GET/HEAD/LIST/BLOB/POST 全部 401/403；`OWNER_SETUP_TOKEN` 两阶段失败可重试、`BOUND` 后永久失效。
5. 单独撤销不影响其他设备；普通轮换保留其余设备，紧急换 Key 后全部旧会话禁续签。丢失 Key 后验证部署控制权只能终止旧登记。
