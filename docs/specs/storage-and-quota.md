# 存储隔离、数据模型与成本配额规范

> **定位**：节点部署、SQLite DO 事务、配额、自动淘汰与用量统计的现行规范。\
> **关联文档**：[架构决策台账](../decisions.md) · [开发启动页](../development-start.md) · [协议与放置规范](protocol-and-placement.md) · [安全与身份规范](security-and-identity.md)

---

## 1. 部署形态、运行档案与本地状态机

```text
                    GitHub: fishjar/kiss-worker (PUBLIC)
                                │
                  ┌─────────────┴──────────────┐
                  │                            │
           Official Control Plane         Node App Release
             官方管理一套                   官方签名发布
                  │                            │
                 D1 + KV                 Volunteer Worker
                  │                            │
       Node Directory / Auth      ┌─────────────┴─────────────┐
       Type policies / Release    │                           │
                         Legacy Personal Sync          Shared Artifact Node
                         POST /sync, GET /rules         /v1/resources/*
                         KV + SyncObject (DO)           SharedNodeObject (SQLite DO)
                         private / backward compatible  authorized / opt-in
```

**普通用户的部署数量：1 个 Worker**。官方 Control Plane 不要求用户安装。用户共享功能关闭时仍应完整提供个人同步服务。即使 Shared API 已启用，只有持有正式 Network Access Credential 的客户端可进行 Shared 读写；该规则不影响旧同步鉴权。

### 1.1 运行档案与双开关真值表

`NODE_PROFILE`（默认 `"personal"`）与 `SHARED_NODE_ENABLED`（默认 `"false"`）构成双重保护，**默认值必须由源代码与部署配置双重保证**；空值、未配置或旧版本环境均不得默认为 `hybrid`。

只有当 `(NODE_PROFILE === "hybrid" || NODE_PROFILE === "shared") && SHARED_NODE_ENABLED === "true"` 时，共享节点能力才允许进入初始化与服务状态。全部 6 种配置组合的精确行为如下：

| `NODE_PROFILE` | `SHARED_NODE_ENABLED` | 私人同步（`/sync`, `/rules`） | 共享节点（`/v1/*`） | 说明与异常行为 |
|---|---|---|---|---|
| `personal`（默认） | `false`（默认） | 开 | 关 | 标准老用户/保守模式；共享 API 返回 `503 SHARED_NODE_DISABLED` |
| `personal` | `true` | 开 | **关（fail-closed）** | 冲突保护：以保守策略为准，拒绝越权开启共享，`/v1/health` 报告配置冲突警告 |
| `hybrid` | `false` | 开 | 关 | 保留个人同步，暂停/未启用共享节点 |
| `hybrid`（推荐 opt-in） | `true` | 开 | 开 | 普通志愿者单 Worker 形态，逻辑隔离两套路由、密钥与存储 |
| `shared` | `false` | 关 | **关（空载保护）** | 非法/停机态：私人路由关闭，共享也未启用；仅保留 `/v1/health` 返回未就绪提示 |
| `shared`（高级） | `true` | 关 | 开 | 独立志愿者或高隔离需求用户；不要求删除历史私人存储绑定，也不清空历史私人数据 |

### 1.2 Node 本地运行状态机（与 Control Plane 成员状态分离）

必须严格区分 **Node 本地运行状态**（本节点自主控制）与 **Control Plane 成员状态**（见 [协议与放置规范](protocol-and-placement.md#32-control-plane-成员状态机)）：

```text
DISABLED (默认：未 opt-in 或配置未启用)
  ↓ 用户明确同意 + 配置配额 + 双开关就绪
PROVISIONING (验证 SharedNodeObject / Node Key / 迁移版本)
  ↓ 发起首次绑定与注册（进入 Control Plane 的 JOINING 流程）
READY (本地具备服务条件，可接受当前目录授权的读写/修复)
  ⇄ PAUSED (主动维护，停止数据服务，保留管理心跳)
  ⇄ WRITE_PAUSED (预算或容量限制新写，按读取预算服务)
任意阶段可由用户切回 DISABLED；禁用共享绝不影响 /sync 与 /rules。
```

**不能仅以某个控制台变量变化就自动声明就绪或 `ACTIVE`**：必须验证实际存储绑定可用性、协议版本、写入策略及容量上限。

---

## 2. Cloudflare 存储隔离与对象边界

### 2.1 用户 Worker 绑定（D-08）

```text
KISS Worker (one script)
├── AUTH_VALUE           Worker Secret：旧客户端私人同步密钥
├── KV                   旧 KV namespace；不能删除
├── SYNC_OBJECT          旧 Durable Object binding（SyncObject）；不能更名
├── SHARED_NODE_OBJECT   NEW Durable Object binding（SharedNodeObject，SQLite-backed）
│                        承载元数据、配额、Blob、节点密钥、调度与升级状态
├── OWNER_SETUP_TOKEN    可选一次性 Worker Secret：每次全新登记使用新值，绑定后永久拒绝旧值
├── DEPLOY_HOOK_URL      可选 Worker Secret：节点自身自动部署
├── NODE_PROFILE         默认 "personal"（personal | hybrid | shared）
└── SHARED_NODE_ENABLED  默认 "false"（与 NODE_PROFILE 双重确认）
```

同一志愿节点的所有共享请求都路由至同一个稳定的 `SharedNodeObject` 实例，保证配额、去重和清理在同一个 SQLite 事务域内。沿用 [Wrangler 声明式类管理](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/)，新增独立类与绑定，保留 [现有配置](../../wrangler.toml) 中的 `SyncObject`。

新的 Node **不必绑定 Control Plane 的中心 KV**；中心 KV/D1 只存在于官方 Control Plane。

### 2.2 数据归属与删除策略

- `KV + SYNC_OBJECT`：私人同步数据，完全沿用旧生命周期；**禁止任何 Shared 代码扫描或写入**。
- `SHARED_NODE_OBJECT` 只在 opt-in 后启用。GET、HEAD、Range 和缓存命中都先校验访问资格、引用关系与下架状态。内容摘要不授予访问权。
- `DEPLOY_HOOK_URL`：只留用户自己的 Worker Secret，**绝不上传中心**。
- `directory/rules`：通过官方 Control Plane 签名的静态快照获取，节点本地缓存。
- 暂停保留数据。退出立即隔离旧登记，待确认时只保留退出重试和必要维护。关闭共享即停止调度，未完成的对账与清理推迟到下一次显式启用。重新登记必须先确认旧登记已终止。
- 同一 DO 以登记代次隔离共享数据。新代次不继承文件、资料、身份、设备、任务或使用历史。旧代次禁止读取、引用和跨代去重，按游标自动分批删除，在实际删除前仍计入总占用。保留部署级安全水位、未结算预算与必要撤销标记。绝不触碰私人同步。

### 2.3 大对象与 Worker 限制

单文件上限取 Namespace Policy、放置能力组和节点本地配置的最小值，默认 **1 MiB（1,048,576 字节）**。请求元数据另计。流式统计文件实际字节，即使缺少或误报 Content-Length 也必须执行限额。恰好达到上限允许提交，超出立即停止读取并返回 `413 ARTIFACT_TOO_LARGE`，不写入文件或增加库存。

- [SQLite DO 限制](https://developers.cloudflare.com/durable-objects/platform/limits/)为单行或 BLOB 8 MB。P3 对比外层 Worker 完整校验与部分计算移入 DO 两种路径，按实测确定计算位置和可用上限。所有校验必须在提交前完成。

**配额防护是用户财产保护措施**：每个共享节点必须提供最大存储量、单对象最大值、可接受 Namespace、限流/暂停策略；达到阈值后返回可恢复错误、退出新写入，不得绕过本地限制。

---

## 3. 数据库 Schema 契约（需通过正式 Migration 细化）

### 3.1 最小实体与约束

P3 随实现交付可执行迁移。以下唯一性和引用均限定在同一登记代次内。

| 实体 | 约束 |
|---|---|
| Resource | `resource_id` 唯一，保存类型与不透明键，资源描述建议最多 16 KiB |
| Blob | `blob_hash` 唯一，保存实际字节与长度，物理库存只计一次 |
| Candidate | 关联资源与 Blob，二者组合唯一，每资源建议最多 20 个。记录接纳时间与最近访问日 |
| Submission | 稳定 ID 唯一，候选引用、签名和准入证据，每候选建议最多 10 条，单条来源元数据最多 8 KiB |
| 维护记录 | 幂等记录建议保留 48 小时，淘汰抑制 7 天。按到期索引分批清理，限制总量，不能提前丢弃仍有效的保护记录 |

达到候选上限拒绝新增文件，不覆盖已有文件。提交记录满时，已存在且获准分发的相同文件仍可确认存在，明确未记录新来源，不签发虚假新增回执。不得通过重复上传无限追加元数据。元数据上限按实际编码字节计，P2 冻结线协议边界。

### 3.2 查询与完整性契约

| 实体/查询 | 正式 Migration 必须覆盖 | 验证点 |
|---|---|---|
| 列表 | 按资源、接纳时间降序和候选 ID 升序建立索引 | 游标分页，同时间顺序稳定 |
| Blob 引用 | 索引 `candidates.blob_hash` 并在事务内复查实际引用 | 仅最后一个引用消失时删除正文、扣减已用字节 |
| 淘汰 | 索引最近访问日、创建时间和候选 ID，按游标取有限批次 | 中断后可重入，避免全表扫描和重复扣减 |
| 配额 | UTC 日预算、跨日库存、业务幂等键唯一 | 并发写入不超限，同 Hash 正文只计一次 |
| 防重放 | `nonce_replay_window` 或等价表，唯一范围至少含网络/签名主体/用途/nonce | 原子消费、到期索引、有界清理；同 nonce 不混同跨节点业务操作 ID |
| 身份/治理/升级 | 原始签名/接纳证据、事件版本、授权代次、部署指令状态 | 保证持久性与防回退，不能只保存本地投影 |

表名可调整，关键约束不能省略。正式 Migration 与使用它的代码须一起评审：空库无缺表、旧库增量兼容（`IF NOT EXISTS` 不会升级已有表结构，新增列/约束须显式版本化迁移）、外键和约束生效、核心查询走合适索引；新增索引自身的行写入成本计入预算。

### 3.3 本地原子提交

1. 先验权并限制封装与实际字节，再复算 ID、验签和核对摘要。检查幂等键、候选和实际 Blob 存在性，拒绝冲突、禁止写入及预算不足的请求。
2. 按新增唯一正文和实际新增记录估算增量。已有文件的幂等确认不触发容量清理。只有确有增量且预计空间不足时才串行执行有限批次回收，每批复查缺口，避免并发重复清理。已提交的清理独立于上传事务。
3. 在同一 [transactionSync()](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/) 内复查代次、状态、授权、抑制、去重、限额和容量，原子消费写 nonce、记账并写入正文和引用。回调只做同步存储操作，失败整体回滚，成功后才确认。仍无空间返回 507。

---

## 4. 免费额度、成本边界与 QuotaGuard

### 4.1 事实与保证边界

私人同步与共享缓存分别存储，同一账户下仍竞争 Workers 请求、DO 请求、时长及 SQLite 额度。即使未通过鉴权，Worker 调用也可能占用额度。Free Safe Mode 仅限制本应用受控路径，无法预留账户额度或保证付费账户零账单。启用 hybrid 前提示可能影响私人同步。需要隔离时保留 personal 或使用独立账户部署共享节点。

### 4.2 Cloudflare Free 参考（2026-12 复核，实施时再次核验）

| 资源 | Free 参考 | 备注 |
| --- | --- | --- |
| Workers | 100,000 请求/天、10 ms CPU/请求、50 子请求/调用、每账户 5 个 Cron Triggers | 与 `/sync` 竞争额度。HTTP 的 `waitUntil` 共享请求预算，Free Cron 每次 10 ms |
| SQLite-backed DO | 100,000 请求/天、13,000 GB-s/天、5 GB 总存储、500 万读/10 万写行/天、单行 8 MB | **MVP 共享节点默认存储**；与 `SyncObject` 共享账户额度；免绑卡、超额硬拒绝 |
| Workers KV | 100,000 read/天、1,000 write/天、1 GB | 超出同类型操作失败；全账户聚合 |
| [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/) | 3,000 构建分钟/月 | 自动升级避免无意义循环 |

参考 [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/)、[DO Pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) 与 [KV Limits](https://developers.cloudflare.com/kv/platform/limits/)。

### 4.3 Node 配置：Free Safe Mode 默认值

以下为软件默认限额（不是 Cloudflare 套餐额定上限），初期极保守，后期据压测调整：

```toml
[vars]
NODE_PROFILE = "personal"              # personal | hybrid | shared；默认 personal
SHARED_NODE_ENABLED = "false"          # 老用户默认关闭（与 NODE_PROFILE 双重保护）
SHARED_BUDGET_MODE = "free_safe"       # free_safe | custom
SHARED_MAX_STORED_BYTES = "536870912"  # 512 MiB，去重后 Blob 正文总字节
SHARED_MAX_BLOB_BYTES = "1048576"      # 1 MiB/对象；超限拒绝
SHARED_MAX_UPLOAD_BYTES_DAY = "33554432" # 32 MiB/天
SHARED_MAX_NEW_CANDIDATES_DAY = "50"
SHARED_MAX_PUBLIC_REQUESTS_DAY = "1500"
SHARED_MAX_REPAIR_OPS_DAY = "100"
SHARED_MAX_UPGRADE_TRIGGERS_DAY = "1"
SHARED_FAIL_CLOSED_ON_BUDGET_ERROR = "true"
```

- 免费额度需给个人同步、其他 Worker 与平台误差留足余量；`custom` 仅改变本地预算且仍受 Namespace/能力组上限约束，不能临时改 Owner，也不应仅由中心下发 Signed Rules 自动抬高本地限制（有效本地配置与远端 Rules 取**更严者**）。
- 可公布节点本地 `max_blob_bytes`、`remaining_capacity_bucket`（粗略区间）用于提示，但不改变 HRW Owner 计算。大对象拒绝返回 `413 ARTIFACT_TOO_LARGE`，容量不足返回 `507 NODE_CAPACITY_EXHAUSTED`，操作预算耗尽返回 `429 NODE_BUDGET_EXHAUSTED`。

试点最低贡献建议为支持至少一个启用类型、正文预算 128 MiB、单文件能力 1 MiB、每日 500 次请求、10 个新增候选和 10 MiB 上传。这些是可配置预算下限，不要求实际用满。P3 实测后 P4 按正式文件上限同步校准，达不到时不入网，私人同步照常。

### 4.4 QuotaGuard 与库存

- 每次共享读写、修复均先校验预算。按 UTC 日期持久记录请求、上传字节、新增 Candidate、Repair 和升级触发次数。超额返回 429，无法可靠读取账本时拒绝共享操作。
- `stored_bytes_committed + 新增唯一正文长度 <= SHARED_MAX_STORED_BYTES`。库存跨日、跨月保留。另设实际数据库容量保护，包含旧代次、索引、元数据和维护记录。P3 测量 SQLite 页占用、删除后的可复用空间与增长成本，冻结硬阈值和清理预留空间。不得假设删除立即缩库。即使正文未满，物理余量不足也要限制新增，无法安全写入则返回 507。
- 业务幂等键绑定不可变提交摘要。相同提交重试仍计请求，不能重复扣库存或计贡献。被淘汰后不得仅凭旧幂等记录确认内容仍在，重新接纳时复查实际库存。
- 预算拒绝本身也有 Worker 请求成本，不能靠每次拒绝继续写存储日志实现限流。达到写预算时停止新写/修复；读预算满则拒绝共享读；**不主动关闭 `/sync`、`/rules`**。

### 4.5 读路径写放大与后台任务调度约束

1. **只读请求免持久化 Nonce**：`GET` / `HEAD` 请求仅验证短时间窗 + PoP 签名，**不写入 `nonce_replay_window`**（见 [安全与身份规范](security-and-identity.md#41-初期闭锁与防跨节点转用-pop决策-d-06)），直接砍掉读路径的防重放写放大与清理开销；仅 `POST` 与管理接口写 `nonce_replay_window`。
2. 成功读取正文才更新热度，每个 Candidate 每 UTC 日最多更新一次访问日。把预算计数、热度、索引、删除和清理任务计入写行压测。
3. 一个 DO 同时只有一个 Alarm。将心跳、快照、过期 nonce、到期记录、退出对账、淘汰和升级检查的到期时间持久化，按最早一项设闹钟。每次按游标限量处理并重排。至少一次执行要求各任务幂等。未捕获异常最多自动重试 6 次，失败时持久化退避时间并主动重排，下次合法请求也检查并恢复漏排任务。
4. 共享开启后，写暂停或满载时继续必要的心跳、清理和治理刷新。禁用时取消 Alarm，唤醒时重查开关。personal 不配置共享 Cron。DO 调用含 Alarm 默认 CPU 30 秒，仍须控制 GB-s 和写行消耗。[Alarm API](https://developers.cloudflare.com/durable-objects/api/alarms/) · [DO Limits](https://developers.cloudflare.com/durable-objects/platform/limits/)

### 4.6 自动淘汰（P3）

按去重后的正文占用率调度。以下为首轮默认值，P3 实测调整。仅清理共享缓存，无所有者手工删除或批量清理接口。

| 水位 | 512 MiB 示例 | 动作 |
|---|---|---|
| ≤75% | ≤384 MiB | 停止本轮回收 |
| >75% 且 <85% | 384–435.2 MiB 之间 | 保持此前状态，避免反复启动 |
| ≥85% | ≥435.2 MiB | 启动后台分批回收，目标 75% |
| ≥95% | ≥486.4 MiB | 加快批次，逐步放宽冷数据年龄 |
| 预计写入超限 | >512 MiB | 已验权且满足其他预算后先独立执行有限批次回收，再在写事务重查容量，仍不足返回 507 |

按下列顺序选择可清理项，同档按最近访问日（无访问取创建日）、创建时间、Candidate ID 升序。普通缓存创建后保护 24 小时，常规清理优先选择超过 30 天未访问的数据。压力下仍保留新数据保护，找不到合格项时退避，禁止无进展空转。

1. 满足治理保留期且允许物理删除的下架数据，保留禁止分发的治理证据。
2. 已无有效引用的 Blob。
3. 同 Resource 下长期不用的冗余 Candidate。
4. 已知其他节点持有副本的冷数据。
5. 长期未访问的普通缓存。
6. 压力下允许淘汰可能只剩单副本的冷数据，内容可能需要重新生成。

每批在事务内复查热度、保护期及引用，清除关联投影、无用引用和无引用正文，同步更新库存并写入本地抑制记录。按登记代次、Resource 与 Candidate 定位，保留被淘汰操作的标识和淘汰时间，默认 7 天内拒绝后台回填，传输前检查，过期分批清除。仅已授权用户在淘汰后发起带新签名意图的主动提交，经预算、容量及治理检查并成功写入才提前解除。列表、下载、历史回查、修复和旧提交重试均不能解除。不得将本地淘汰传播为全网 Tombstone。

---

## 5. 本机用量统计、可观测性与用户侧管理字段

### 5.1 节点所有者直连本机查询

不建议中心聚合所有节点详细用量。KISS Translator 扩展使用设备绑定的 Owner 授权直连其 Worker 查询本地账本（不经 Control Plane）：

```http
GET /v1/node/me/stats
GET /v1/node/me/budget
GET /v1/node/me/status
GET /v1/contributors/me/nodes   # 从 Control Plane 低频获取节点名录，不含高频用量
```

- 由官方签发短期 Owner Capability（`aud` 绑定指定 `node_id`、`scope=node:stats:read`），校验设备 PoP、授权代次及足够新的归属与撤销证明。入网 Key 永不发送给节点。
- 响应必须显式标明 `"billing_is_exact": false` 与 `"data_source": "node_local_quota_ledger"`，避免误导用户将其等同于 Cloudflare 账单。高频统计复用 `QuotaGuard` 计数器，不为每次 GET 额外写统计日志。

### 5.2 用户侧节点管理界面最小字段清单（供 P3/P6 对齐 KISS Translator）

| 界面区块 | 展示/操作字段 | 数据来源 |
|---|---|---|
| 运行状态 | 档案（`personal`/`hybrid`/`shared`）、共享开关、本地状态、目录成员状态、软件版本与升级状态 | Node `GET /v1/node/me/status` |
| 容量与预算 | 按类型统计请求、命中、逻辑引用字节（跨类型不可加总为物理库存）、数据库占用及余量、正文上限、已用字节、余量估算、清理水位与回收量、当日请求/上传/Repair、账户额度风险 | Node GET stats、budget |
| 身份与设备 | 贡献者 ID、设备列表、当前设备、已用席位、单独撤销、入网 Key 轮换 | 控制面 `/v1/contributors/me/*` |
| 节点资料 | 可选节点名称 `display_name`、联系邮箱 `contact_email` | 自有节点 `node_settings` |
| 共享开关 | 暂停或退出共享，展示准入状态与离线宽限期 | Node 状态与控制面授权记录 |

默认不得在该面板展示私人 `/sync` 数据、原始记录或任何 Secret。

**可选节点资料（D-18）**。默认仅节点所有者可见。沿用直连管理通道，拟用 `GET /v1/node/me/profile` 读取、`POST /v1/node/admin/profile` 更新，校验绑定该节点的所有者权限，写入还须按管理请求防重放和检查撤销。普通数据资格与统计权限均不授予资料访问权。

仅接受白名单字段，校验字符串类型、长度、邮箱格式及控制字符。省略保持原值，空串清除；无效更新整体拒绝。具体长度与错误码由 P2 固定。每个节点独立保存，升级保留，变更所有者前清空。不上传控制面，不进入公开目录、健康页、心跳、日志或共享内容。名称和邮箱仅作备注，不参与去重、授权、找回或自动发信。

### 5.3 最低限度可观测指标与日志脱敏

- **Legacy**：`sync_requests`, `sync_success`, `sync_conflict`, `sync_legacy_kv_migration`, `rules_requests`, `rules_errors`
- **Shared**：`resource_hit`, `resource_miss`, `candidate_submit`, `candidate_rejected`, `blob_write_bytes`, `stored_bytes_committed`, `budget_denials`, `evicted_bytes`, `repair_suppressed`, `repair_success`, `repair_failed`
- **Contributor & Control**：`contributor_registered`, `node_owner_linked`, `device_bind_success`, `device_bind_limit_rejected`, `device_revoked`, `entitlements_issued`, `active_nodes`, `suspect_nodes`, `memberships_published`, `nodes_by_version`, `rollout_success`, `rollout_failure`

日志严禁记录入网 Key、节点资料、私人同步正文、`OWNER_SETUP_TOKEN`、完整 URL query、Auth/Header、Deploy Hook 或任意签名私钥。
