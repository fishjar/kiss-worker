# 协议、数据模型、HRW 放置与复制修复规范

> **定位**：本专题承接原总纲 §6、§7.4–§7.6、§9（不含 §9.4 信任根）、§10，作为共享 Artifact 数据模型、编码边界、HRW 放置、历史交接、写入复制与 Read Repair 的**单一真相源**。\
> **关联文档**：[架构决策台账](../decisions.md) · [安全与身份规范](security-and-identity.md) · [存储与配额规范](storage-and-quota.md) · [客户端集成边界](client-integration.md)

---

## 1. 通用数据模型与不可变 ID

```text
Namespace
   └── Resource ──(HRW(resource_id))──> Owner B、Owner C
          ├── Candidate A ──> Blob X
          │       ├── Submission User 1
          │       └── Submission User 2
          ├── Candidate B ──> Blob Y
          └── Candidate C ──> Blob Z
```

### 1.1 核心名词与严格 ID 规则

- **Namespace**：任务身份规则、输入规范化、输出 Schema、容量与内容校验、评分与保留策略。
- **Resource**：确定的“输入 + 任务定义”，可被多个用户重复求解。
- **Candidate**：同一 Resource 下不可变的一个答案/输出版本；动态评分不属于 Candidate ID。
- **Blob**：实际内容，按 SHA-256 寻址且不可变。
- **Submission**：谁、使用何种模型/客户端提交了一个已有或新的 Candidate。
- **Score Snapshot**：可变排名元数据，具有规则版本和发布时间。

以下 ID 规则必须在 P2 冻结至 `docs/protocol.md` 与跨语言 fixtures，禁止各模块自行字符串拼接：

```text
ResourceDescriptor:
  namespace + normalized input + normalized task
  resource_id = SHA256(domain-separated canonical descriptor bytes)

Blob:
  blob_hash = SHA256(exact stored bytes in R2)

Candidate:
  candidate_id = SHA256(domain-separated framing(
                   resource_id, blob_hash, candidate_schema_version, encoding_binding))

Submission:
  submission_id = SHA256(domain-separated framing(
                    candidate_id, producer_id, model_provenance, submission_reference))
```

- Canonical JSON 建议 RFC 8785 / JCS；明确 Unicode 处理、默认值、字段规范化与长度 framing。
- **模型名、模型版本、用户 ID**原则上是 Submission/provenance，不进入 `resource_id`；影响问题语义的语言、tone、glossary、分段结构等进入 `resource_id`。
- Submission 与 Candidate 去重分离：多人提交相同内容时 Blob 去重但各自保留独立 Submission。Score、Status、Vote 可变，不更改 `candidate_id`。

### 1.2 初始 Namespace 与首个试点边界（决策 D-05）

| Namespace | Resource 关键字段 | Candidate 内容 | 特殊安全关注 |
|---|---|---|---|
| `speech.transcript/v1`（首期试点） | 平台、视频 ID、音轨、语言、分段规范 | 带时间轴字幕 | 时间戳合法、时长覆盖、版权/私密视频 |
| `subtitle.translation/v1` | 源字幕 Hash、源/目标语、风格/术语等 | 对齐字幕 | 原文-译文对齐、segment 数量 |
| `text.translation/v1` | 源文本 Hash、语言、术语、上下文策略 | 文本或 segment JSON | HTML/代码/占位符保留 |
| `image.ocr/v1` | 图片 Hash、语言、布局策略 | 文本与坐标 | bbox 边界、图片隐私 |
| `web.translation.rule/v1` | 规范化站点和规则类别 | **声明式规则 JSON** | 禁止任意脚本执行、选择器校验 |
| `text.summary/v1`（后期） | 输入 Hash、摘要任务参数 | 摘要文本 | 语义正确性、潜在个人信息 |

**首个试点 `speech.transcript/v1` MVP 边界**：
- 限用户明确选择、可公开分发的公开视频转写字幕；**MVP 只共享完整视频转写**（不支持局部区间分段共享与拼接），超过 1 MiB 默认上限的转写由客户端仅存本地。
- Descriptor 结构通过 `platform` 字段保留多平台扩展性，首批优先 YouTube 等视频 ID 与音轨明确的公开平台。
- 共享 Descriptor 采用字段白名单；设备/模型配置、原始音频、私有 URL 与本地缓存包留在客户端。P2 需冻结同视频换轨/剪辑后的身份、时间单位、完整覆盖判定阈值与下载端归属校验。

### 1.3 Namespace 的新增、升级与淘汰

区分三个版本号：`namespace_id`（如 `speech.transcript/v1`）、`candidate_schema_version`（Blob JSON 结构）以及 `protocol_version`（HTTP/签名协议），不得用软件版本代替。

- 兼容性新增字段不改变身份语义时，可在同 Namespace 下升级 `candidate_schema_version`；**改动 Resource canonicalization、关键参数含义、默认值、单位或 Hash 语义时必须新建 `.../v2`**，新旧版本并存，禁止重算覆盖旧 `resource_id`。
- Namespace Registry 的 Signed Manifest 只描述数据与能力，禁止远程下发可执行脚本；可执行 Validator 随 Signed Node Release 发布。
- 升级生命周期：`Draft → Canary Node → Reader Ready → Writer Allowed → Default → Deprecated → Read-Only → Retired`。
- 新旧资源间如存在确定对应关系，仅可通过签名的 Alias/Transition 映射声明；禁止悄然把旧 Content Hash 解释成新版本。

---

## 2. 编码、解压与 Free CPU 校验门槛

### 2.1 编码与元数据边界（P2 待冻结）

| 维度 | 候选基线 | 验证要求 |
|---|---|---|
| 存储 Blob / 请求正文 | Blob 1 MiB；含元数据的请求另设总上限 | 同时限制声明与实际流入字节，拒绝超限流 |
| 编码 | MVP 优先 `identity`；`gzip` 经专门压测验收后开放 | 禁未知编码、嵌套压缩与自动无限解压 |
| 解压输出 | gzip 初期建议同样 ≤ 1 MiB；压缩比 20:1 仅为待测候选 | 绝对输出上限与结构复杂度独立受限 |
| Descriptor / Provenance | 分别最多 16 KiB / 8 KiB | 字段白名单、字符串长度、JSON 深度（建议 ≤ 16） |
| 集合大小 | 每 Resource 的 Candidate/Submission 及每 Blob segment 数设上限 | 写入原子校验；列表分页且有最大页大小 |

`blob_hash` 始终计算 **R2 中实际保存的字节**；HTTP 传输编码与存储编码分别声明，禁止网关隐式解码后仍沿用原 Hash。Candidate 不可变结构必须绑定 `storage_encoding`、MIME 与 Schema 解释规则，不能只靠响应 Header。

### 2.2 Free CPU 验证门槛与 `waitUntil` 共享预算

Workers Free 的 **10ms 是 CPU 限制**（不含网络/D1 等待），但包含全部验签、Hash、JCS、JSON 解析与 Schema 校验。

> [!IMPORTANT]
> **平台事实**：在 Cloudflare Workers 中，**`ctx.waitUntil()` 与主请求共享同一个 10ms CPU 预算**，且 Cron / DO Alarm 每次触发同样受 10ms CPU 约束。单次写入已执行 3 次 Ed25519 验签（Capability + PoP + Submission）+ JCS + 1 MiB SHA-256 + Schema 校验，若再在 `waitUntil()` 内做 Peer 签名和网络复制极易触发 1102 超限。

- **架构解耦（决策 D-12）**：写入双副本默认由**客户端直接向 HRW Top 2 双写（Client-driven Dual Write）**，节点主请求不再在 `waitUntil()` 内强推 Peer 复制；验签与 Hash 校验在外层 Worker 完成后再进 `SharedNodeObject` 执行纯存储事务。
- P3/P5 压测必须覆盖 `64 / 256 / 512 KiB / 1 MiB / 1 MiB+1B` 的完整成功与拒绝路径，测量完整写入路径的 CPU、wall time、DO GB-s 与 1102 错误率。
- 客户端 Hash/签名不能代替 Node 复算；`crypto.DigestStream` 非标准 WebCrypto API，须在 P1/P2 升级 `compatibility_date` 时验证兼容性与 Go/客户端替代实现。

### 2.3 客户端压缩/解压（候选方案，MVP 默认关闭）

若未来开放 gzip：上传客户端本地校验并 gzip 后计算压缩字节 Hash 与内容签名；接收 Node 复算压缩字节 Hash 并执行**有界解压 + Namespace 校验**（不信任客户端自报合法）；读路径原样返回压缩二进制对象（如 `application/gzip`，不同时标 `Content-Encoding: gzip` 避免透明解码破坏 Hash），下载客户端先验 Hash 再有界本地解压。双上限（压缩字节 ≤ 1 MiB 且解压输出 ≤ 1 MiB）均须独立执行。

---

## 3. HRW 放置、成员状态与历史交接

### 3.1 放置规则与故障域约束（决策 D-09）

```text
eligible = signed_directory.node_sets[placement_group_id].active_nodes
// 按 HRW(resource_id) 分数从高到低遍历，选定第 1 个节点后，跳过同 fault_domain_id 的后续节点
target_owners = HRW_distinct_fault_domains(resource_id, eligible, placement_algorithm_version, count=2)
```

- 同一 Resource 的所有 Candidate、Submission 和 Blob 按相同 Owner 集合放置，默认副本数 `2`，不得按 `candidate_id` 单独 HRW。
- 冻结 HRW 的域分离标记、framing、UTF-8、hash、字节序和 tie-break，提供 TS/Go 跨语言测试向量。
- **双副本故障域语义（已拍板 D-09）**：**强制要求 2 个不同的 `fault_domain_id`（普通志愿者节点强制 `fault_domain_id = contributor_id`，不可自定义）**。这同时保证真正的跨所有者容灾、防止单人多节点垄断副本，并天然规避同 Cloudflare 账号下 Worker 互调的 **Error 1042**。
- **资格筛选与候选结果无关**：由签名 Namespace Policy 确定的 `placement_group_id` 保证基准 Schema 与对象上限；节点剩余空间、单次 timeout 或本地延迟不进入资格筛选。
- MVP 正式写入要求至少存在 **2 个不同 `fault_domain_id`** 的合格节点，不足返回 `503 INSUFFICIENT_REPLICAS`（已有内容仍可在有效授权下读取）；冷启动期由官方在 **2–3 个独立 Cloudflare 账号**下部署不同官方种子 `contributor_id` 的 `ACTIVE` 节点兜底。

### 3.2 Control Plane 成员状态机

与 Node 本地运行状态（见 [存储与配额规范](storage-and-quota.md#12-node-本地运行状态机与-control-plane-成员状态分离)）严格区分，Control Plane 发布的全局成员状态如下：

```text
JOINING ──(双向控制权挑战 + 签发 Admission Cert + 健康检查)──> ACTIVE
ACTIVE ⇄ SUSPECT ──(持续失联/滞回阈值)──> DEAD
ACTIVE ⇄ READ_ONLY (中心签名确认持续满载/暂停新放置)
ACTIVE ⇄ PAUSED (节点所有者主动暂停维护；不参与新放置)
ACTIVE / SUSPECT / PAUSED / READ_ONLY ──> DISABLED (人工/风控禁用或主动退出)
DEAD ──(重新上线)──> 必须重新经 JOINING 双向挑战，不得直接跳回 ACTIVE
```

- 只有 Directory 中的 `ACTIVE` 节点参与新放置；`SUSPECT`、`READ_ONLY`、`PAUSED`、`DEAD`、`DISABLED` 均不参与新放置。
- 每次有效节点集合变化递增 `membership_epoch` 并发布不可变签名快照；状态抖动须由中心滞回/最短驻留策略抑制（P4 冻结）。
- **无成员变化时的目录续期（P2 冻结）**：分离放置 Epoch 与签发序号，同一放置集合可取得绑定其摘要的新签名有效期；续期不触发搬迁，不挤占历史交接窗口。

### 3.3 安全 Directory 校验

Directory 快照必须包含：`network_id`、`epoch`、签发序号、`created_at`、`expires_at`、`protocol_version`、`placement_algorithm_version`、`replica_count`、版本化能力组和节点集合、各节点 `node_id`/`endpoint`/`public_key`/证书引用，以及 `key_id`、`signature`。

- 节点和客户端验证签名、时间窗、Epoch 单调性、协议兼容与 Endpoint 格式；本地保存最高已接受 Epoch，拒绝无授权回退。
- 有效 last-known-good 缓存可用于降级读；**已过期目录不得作为当前授权依据**，HTTP 304 或代理缓存不能延长签名有效期。

### 3.4 Owner 交接与有界历史发现（P2/P5 阻断项）

为解决连续扩容 `[A,B] → [B,C] → [C,D]` 导致的假 MISS，采用“当前目标放置 + 有界历史回查”，不引入中心逐 Resource 索引：

1. Directory 发布前序快照引用及交接策略。客户端先查当前 Owner；均明确 MISS 时，在冻结的时间/快照数/请求数上限内按历史签名集合重算旧 Owner 并回查。历史快照仅证旧归属，访问仍须当前有效授权；已吊销/禁用节点不得获信任。
2. 区分 `target_owners` 与历史来源：旧 Owner 在交接保留期内可只读服务和迁出，但不接受基于旧 Epoch 的普通新写入。
3. 找到旧副本后，客户端请求当前 Owner 按已验目录 Endpoint 发起有预算拉取（禁止接受客户端提供的任意拉取 URL）；目标独立验内容与授权证据后按新 Owner 集合复制，并返回绑定 Resource、源/目标 Epoch 与集合摘要的交接回执。
4. **部分命中补全**：若新 Owner C/D 已收到新候选 Y 而旧 Owner A/B 持有旧候选 X，单纯“双 MISS”不会触发回查；P2/P5 须规定交接完成证据、按 `candidate_id` 的历史回查及列表完整性标记，交接未完成前不得宣称列表完整。
5. 超出历史回查窗口、目录链缺失、来源超时或授权过期时返回 `DISCOVERY_INCOMPLETE`，不误报为确定 `NOT_FOUND` 或“永久丢失”。

### 3.5 满载暂停与副本降级

- Node 满载可立即本地拒写（`507` / `429`），读预算未满时继续服务已有数据；中心确认持续满载后签名切为 `READ_ONLY` 并递增 Epoch。
- 客户端命中满载节点时按 `Retry-After` 退避，只改试同一 Epoch 的其他 Owner，**严禁客户端自行本地 top(3) 溢出**。
- 本地已提交而另一 Owner 满载时，诚实返回 `local_committed`（或 `replication_pending`），只有目标持久确认同一 Candidate/Blob 后才报告 `replicated`。

---

## 4. 写入、读取验真、复制与 Read Repair

### 4.1 新 Candidate 写入：客户端双写与节点前置校验（决策 D-12）

```text
Client (packages/client-sdk)
  ├─→ 当前 Owner B (Capability + PoP_for_B + ResourceDescriptor + Blob + Submission)
  └─→ 当前 Owner C (Capability + PoP_for_C + ResourceDescriptor + Blob + Submission)
      注：同一 Submission 附带稳定业务幂等键；每个节点收到的 PoP 独立绑定自身 target_node_id

每个目标 Owner 独立执行：
  1. 外层 Worker：鉴权 / PoP / Submission 内容签名校验
  2. 外层 Worker：规范化 ResourceDescriptor 并复算 resource_id，严格断言 === path :id
  3. 外层 Worker：验证当前有效 Directory 下 HRW_distinct_fault_domains(resource_id, 2) 包含本节点 node_id
  4. 外层 Worker：Namespace Schema 校验 / 流式 Blob SHA-256 复算 / 编码与大小校验
  5. SharedNodeObject：单次 transactionSync() 原子消费 nonce + QuotaGuard 扣减 + 落盘 Blob/元数据
  6. 返回 201 Created (local_committed)

Client 汇总两个 Owner 回执：
  - B、C 均确认 → 双副本完成 (replicated)
  - 仅单节点确认（另一节点 429/507/超时）→ 诚实标记 local_committed，后续由低频 Read Repair 补齐
```

- **HTTP 请求体封装方向（P2 冻结）**：上传 1 MiB Blob + JSON 元数据时，**禁止使用 JSON + Base64**（避免 33% 体积膨胀与 Free 10ms CPU 超限）。P2 须在 `multipart/form-data` 或“固定头部/前置元数据 framing + 纯二进制 Blob 流”中选定唯一格式，并明确定义 `X-SAN-Body-SHA256`（请求体摘要）与 `blob_hash`（纯 Blob 字节摘要）的校验关系。
- 上传重试携带稳定的业务幂等标识（不拿每次重签的网络 nonce 当业务幂等键）；同标识异内容必须拒绝；重复提交不重复消耗库存，不增加独立贡献计数。

### 4.2 读路径的客户端验真闭环（防恶意志愿节点）

志愿节点属于半可信实体，客户端在读路径必须承担最终验真责任：
1. 下载 Blob 后必须本地复算 `SHA-256 === blob_hash`，并校验 `candidate_id` 与请求的 `resource_id`、`candidate_schema_version`、`storage_encoding` 绑定一致；验真失败直接丢弃该响应并标记节点异常。
2. 单节点返回 `MISS`、验真失败、畸形数据或明显异常分数时，客户端应自动回退/交叉查询同一 Epoch 的第二个 Owner；只有两个当前 Owner 均明确 MISS 时，才进入 §3.4 的有界历史发现。

### 4.3 服务端 Read Repair、Error 1042 边界与冲突合并

- Node 不存静态“备份节点”关系，每次按最新有效 Directory + `HRW_distinct_fault_domains(resource_id, 2)` 计算目标 Owner；对比不止 `candidate_id`，须覆盖状态、Submission 与评分快照的 `resource_state_digest`。
- **Cloudflare Error 1042 边界**：同一 Cloudflare 账号或同自定义域名 Zone 下的两个 Worker 间直接公网 `fetch()` 默认会被 Cloudflare 拦截并返回 **Error 1042**。除 D-09 强制跨 `contributor_id` 故障域外，官方 Control Plane 与各种子节点须部署在**独立 Cloudflare 账号**，并在 P4/P5 实测验证 `global_fetch_strictly_public` 兼容性标志对同域回环探测的影响。
- Peer timeout 时不擅自写第三节点；待中心按滞回策略发布新 Epoch 后再修复新 Owner。
- **Repair Envelope** 必须绑定 `network_id`、签发者/用途（区分当前 Epoch 普通 Repair 与历史交接）、源与目标、方法/目标 URI、内容清单摘要、授权证据摘要、时间窗与签名。

**复制内容的授权与冲突合并（不以 `updated_at` 做 LWW）**：

| 对象 | 原始授权证据 | 合并规则 |
|---|---|---|
| Blob / Candidate | Hash、ResourceDescriptor、编码/Schema 规则 | 复算 ID；相同 ID 不可变解释冲突则拒绝并隔离 |
| Submission | Device 对规范化字段的内容签名及原始准入证据 | 同 Submission ID 幂等合并；节点不得篡改署名/模型；历史复制不因短期 Token 到期删除合法结果，也不凭来源自报时间接受已撤销设备新提交 |
| 治理下架/恢复 | 官方治理 scope、公钥及签名事件（含序号与前序摘要） | 按授权事件确定性投影；全网 Tombstone 优先阻断分发，仅更高版本显式恢复事件可撤销；同序号异摘要隔离告警 |
| 节点本地淘汰/满载 | 本地策略 | 只影响本节点可用性，绝不传播成全网 Tombstone |
| Score / Vote | 已验签去重投票事件、官方规则/快照版本 | 本地算分可重建；仅官方授权可生成权威快照 |

### 4.4 修复去重、租约与防回填循环（P5 必验）

- 热门 Resource 并发 GET 只触发一次受协调修复：以 `(resource_id, target_node_id, target_epoch)` 为键，D1 `repair_jobs` 原子租约 + 单调递增 `lease_version` CAS 跨 isolate 互斥；旧租约不得写回进度。
- 失败区分 timeout、429、507、治理拒绝与永久格式错误（转 `FAILED` 终态），使用有界指数退避与 `Retry-After`。
- **防止本地清理后反复回填**：默认不做本地自动物理 GC。节点所有者主动清理或通过本地管理接口屏蔽某条 Resource/Candidate 时，写入有界“不接纳/已本地屏蔽”标记（或切 `READ_ONLY`）；Repair 传输大 Blob 前先检查目标接纳策略，遇本地屏蔽、全网 Tombstone 或满载均停止无限回填。
