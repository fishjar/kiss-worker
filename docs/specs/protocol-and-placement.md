# 协议、数据模型、HRW 放置与复制修复规范

> 本文定义共享文件身份、传输、放置与有限修复。具体字节格式由 P2 冻结。
> **关联文档**：[架构决策台账](../decisions.md) · [安全与身份规范](security-and-identity.md) · [存储与配额规范](storage-and-quota.md) · [客户端集成边界](client-integration.md)

---

## 1. 通用数据模型与不可变 ID

### 1.1 资源描述（D-17）

调用项目提供两个字段。`namespace` 同时标识资源类型和版本，无需额外类型字段。`resource_key` 是调用项目约定的稳定、不透明标识。跨客户端需自行统一生成规则，避免包含秘密或私人上下文。摘要不能隐藏可枚举的输入。

```json
{"namespace":"speech.transcript/v1","resource_key":"example-stable-key"}
```

- `resource_id` 对上述两字段的规范化描述做域分离摘要。同类型同键定位同一资源，跨类型或版本隔离。节点不猜测键的含义，不自行改写大小写或空白。
- `blob_hash` 是原始文件字节的 SHA-256。`candidate_id` 对资源 ID 与正文摘要做域分离摘要。同资源同内容只有一条 Candidate，允许多个不同文件。来源、文件名和 MIME 不参与身份；跨资源可复用物理正文，授权按引用分别检查。
- Submission 记录提交者、资源和候选绑定、有限来源元数据、设备签名与准入证据。`submission_id` 由包含业务操作 ID 的稳定签名载荷派生，排除请求 nonce、目标与短期凭证。相同业务重试保持 ID。P2 固定 JCS、UTF-8、长度前缀、摘要域、字段限制与独立向量。
- 列表按节点接纳时间降序、同时间按 Candidate ID 字节升序，用二者作游标。SDK 合并可见结果时按 ID 去重。顺序不代表质量，向已授权调用方提供有限的公开来源信息以供选择，不暴露私有资料或凭证。节点不评分或收集投票。

### 1.2 类型与策略（D-05）

仅启用 `speech.transcript/v1`。调用方负责确认公开视频、分发许可、用户授权、文件生成、切分与组合、内容安全和适用性。后续可登记 `subtitle.translation/v1`、`text.translation/v1`、`image.ocr/v1`、`web.translation.rule/v1`、`text.summary/v1`。

控制面签发类型策略，声明启用状态、放置组、读写 scope 和单文件上限。节点声明支持的类型，按类型统计请求、命中和用量。未知或未支持类型拒绝访问。停写覆盖提交与修复，停止分发同时拦截列表、下载和修复。类型版本独立于传输协议版本。

## 2. 单文件传输与计算预算

### 2.1 输入边界

首版只接受 `identity`，正文为不透明字节。按[存储规范](storage-and-quota.md)限制封装、资源描述、来源元数据与实际文件大小。默认 1 MiB，超出返回 413。校验通用协议、权限、签名和摘要，不解析正文或要求业务字段。下载原样返回，禁止自动变换文件字节。

### 2.2 Free CPU 验证门槛与 `waitUntil` 共享预算

[Workers Free](https://developers.cloudflare.com/workers/platform/limits/) 的 HTTP 与 Cron 每次 CPU 预算为 10 ms，`waitUntil()` 不增加主请求 CPU 预算。[DO 调用含 Alarm](https://developers.cloudflare.com/durable-objects/platform/limits/) 默认 30 秒。分别测量，不能用墙钟时间代替 CPU。

- 客户端向可用目标直接提交，节点不在 `waitUntil()` 强制复制。优先在外层完成校验，若超限可把部分计算移入 DO，在事务外完成并比较排队延迟。
- P3/P5 压测必须覆盖 `64 / 256 / 512 KiB / 1 MiB / 1 MiB+1B` 的完整成功与拒绝路径，测量完整写入路径的 CPU、wall time、DO GB-s 与 1102 错误率。
- 客户端 Hash/签名不能代替 Node 复算；`crypto.DigestStream` 非标准 WebCrypto API，须在 P1/P2 升级 `compatibility_date` 时验证兼容性与 Go/客户端替代实现。

## 3. HRW 放置、成员状态与上一版目录

### 3.1 放置规则与故障域约束（决策 D-09）

```text
eligible = signed_directory.node_sets[placement_group_id].active_nodes
target_owners = HRW_distinct_fault_domains(resource_id, eligible, placement_algorithm_version, max_count=2)
```

- 同一 Resource 的所有 Candidate、Submission 和 Blob 共用目标集合，禁止按 Candidate 单独选址。
- 冻结 HRW 的域分离标记、framing、UTF-8、hash、字节序和 tie-break，提供 TS/Go 跨语言测试向量。
- 按 HRW 权重降序遍历，跳过重复的 `fault_domain_id`，最多选两个。普通节点由控制面设置 `fault_domain_id = contributor_id`。这只分散贡献者身份，不能证明实际运营者或云账户独立。
- 以签名类型策略的 `placement_group_id` 筛选支持该类型与大小的节点。剩余空间和瞬时延迟不改变客户端的排序。
- 0 个目标保留本地，1 个目标正常读写，2 个目标并行提交。官方可在独立账户部署 2–3 个种子节点，单节点即可启动。目录的 `replica_count` 表示目标上限。

### 3.2 Control Plane 成员状态机

与 Node 本地运行状态（见 [存储与配额规范](storage-and-quota.md#12-node-本地运行状态机与-control-plane-成员状态分离)）严格区分，Control Plane 发布的全局成员状态如下：

```text
JOINING ──(双向控制权挑战 + 签发 Admission Cert + 健康检查)──> ACTIVE
ACTIVE ⇄ SUSPECT ──(持续失联/滞回阈值)──> DEAD
ACTIVE ⇄ READ_ONLY (中心签名确认持续满载/暂停新放置)
ACTIVE ⇄ PAUSED (节点所有者主动暂停维护；不参与新放置)
ACTIVE / SUSPECT / PAUSED / READ_ONLY ──> DISABLED (人工/风控禁用或主动退出)
DEAD ──(退役前重新上线)──> JOINING 复验
DEAD ──(持续失联达到退役期限)──> DISABLED
任一登记经确认退出或封禁后均终止，重开遵守身份规范。
```

- 只有 Directory 中的 `ACTIVE` 节点参与新放置；`SUSPECT`、`READ_ONLY`、`PAUSED`、`DEAD`、`DISABLED` 均不参与新放置。
- 每次有效节点集合变化递增 `membership_epoch` 并发布不可变签名快照；状态抖动须由中心滞回/最短驻留策略抑制（P4 冻结）。
- **无成员变化时的目录续期（P2 冻结）**：分离放置 Epoch 与签发序号，同一放置集合可取得绑定其摘要的新签名有效期；续期不触发搬迁，不挤占上一版目录位置。

### 3.3 安全 Directory 校验

Directory 快照必须包含：`network_id`、`epoch`、签发序号、`created_at`、`expires_at`、`protocol_version`、`placement_algorithm_version`、`replica_count`、版本化能力组和节点集合、各节点 `node_id`/`fault_domain_id`/`endpoint`/`public_key`/证书引用，以及 `key_id`、`signature`。

- 节点和客户端验证签名、时间窗、Epoch 单调性、协议兼容与 Endpoint 格式；本地保存最高已接受 Epoch，拒绝无授权回退。
- 有效 last-known-good 缓存可用于降级读；**已过期目录不得作为当前授权依据**，HTTP 304 或代理缓存不能延长签名有效期。

### 3.4 只回查上一版放置

先查当前目标，未找到可用候选时（含指定候选缺失、无目标或目标不可达）最多再查上一版不同放置集合的两个目标，跳过重复节点。续期不算换版。历史签名快照仅用于定位，须由当前有效目录确认节点身份、地址和可读状态，并通过现行授权、撤销和下架检查。已退出、禁用、失联、暂停或无法核实的节点跳过。

旧目标只读，不按旧目录接收写入，不自动迁入历史数据。若放置从 A/B 变为 B/C 再到 C/D，只回查 B/C。返回已验证的可见候选，不保证全网列表完整。区分明确未命中与请求失败。无可用结果时调用方可重新生成，不能据此推断永久丢失。

### 3.5 满载暂停与副本降级

- 按[存储规范 §4.6](storage-and-quota.md)清理后仍超限返回 507，操作预算不足返回 429。读预算允许时继续提供已有内容。中心确认持续满载后发布 READ_ONLY 和新 Epoch。
- 客户端命中满载节点时按 `Retry-After` 退避，只改试同一 Epoch 的其他 Owner，**严禁客户端自行本地 top(3) 溢出**。
- 只有一个节点确认仍算成功。副本状态表示收到的保存回执，不承诺持续存在或限时恢复。

---

## 4. 写入、读取验真、复制与 Read Repair

### 4.1 客户端提交与补偿（D-09、D-12）

1. 客户端按 §3.1 选取目标。同一业务提交使用相同 Descriptor、Blob、Submission 和稳定幂等键。向各目标独立签署绑定 `target_node_id` 的 PoP，有两个目标时并行发送。
2. 每个节点验证 Capability、PoP 与 Submission，复算 Descriptor 的 ID 并比对路径，核实当前目录下自身归属。校验大小、编码、类型策略、协议元数据和摘要。按[存储事务契约](storage-and-quota.md)原子落盘，首次创建返回 201 与签名接收回执。
3. SDK 只合并同一提交、同一放置集合中不同目标的有效回执。0 份为 `local_only`（仅能确认本地可用，超时不证明远端未写），1 份为 `stored`，2 份为 `replicated`。单目标成功即完成。

**客户端优先补偿**。扩展持久化本地内容引用、业务键、已确认目标、首次尝试与下次重试时间，不缓存已签请求。无目标或有暂时失败时，默认在首次尝试后 1 分钟、10 分钟、1 小时、6 小时、24 小时重试。遵守 Retry-After，恢复时合并错过的轮次，超过 24 小时清理任务，不删除已有副本。重试前复验用户意愿、内容可共享性、授权和最新目录，只补未确认的现目标，重新生成 nonce 与 PoP。目录变化不得拼接不同目标集合的回执。用户取消、内容丢失、撤销或永久拒绝即停止相应重试。


- **HTTP 请求体封装方向（P2 冻结）**：上传 1 MiB Blob + JSON 元数据时，**禁止使用 JSON + Base64**（避免 33% 体积膨胀与 Free 10ms CPU 超限）。P2 须在 `multipart/form-data` 或“固定头部/前置元数据 framing + 纯二进制 Blob 流”中选定唯一格式，并明确定义 `X-SAN-Body-SHA256`（请求体摘要）与 `blob_hash`（纯 Blob 字节摘要）的校验关系。
- 上传重试携带稳定的业务幂等标识（不拿每次重签的网络 nonce 当业务幂等键）；同标识异内容必须拒绝；重复提交不重复消耗库存，不增加独立贡献计数。
- 自动重试复用原操作 ID。抑制期内仅用户主动重新提交时，客户端才签署绑定新操作 ID 与候选的明确提交意图。节点拒绝旧操作重放，按[抑制规则](storage-and-quota.md)检查。节点只能验证签名声明，仍须对滥用限流。

### 4.2 读路径的客户端验真闭环（防恶意志愿节点）

志愿节点属于半可信实体，客户端在读路径必须承担最终验真责任：
1. 校验资源和候选关联，下载后复算 `blob_hash` 和 `candidate_id`。丢弃不匹配的响应。客户端不信任节点声称的内容质量。
2. 未命中、请求异常或验真失败则尝试其他合法目标，再按 §3.4 有限回查。验真后交调用项目处理。

### 4.3 低频 Read Repair

仅当同一当前放置组的两个目标中一方缺失已读取的候选，才可在预算内补齐。只使用签名目录 Endpoint，按[运维规范](ops-and-upgrade.md)验证可达性。禁止任意回调地址、第三目标和每写必复制。按候选与目标合并并发尝试，设置冷却，失败跳过。

双方验证当前 Epoch、节点证书、网络、用途、源与目标、请求及内容摘要、时限、nonce 和签名。接收方复核原提交内容签名、仍有效的提交授权、类型策略、治理状态、抑制记录及库存。证据过期或不足则跳过修复，不据此删除已合法存储的文件。接收回执仅用于确认提交结果，不能代替当前授权。

签名治理事件按序号生效，同序异摘要隔离，只有更高版本显式恢复才能解除下架。满载与自动淘汰仅影响本机。
