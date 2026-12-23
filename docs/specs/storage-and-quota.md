# 存储隔离、数据模型与成本配额规范

> **定位**：本专题承接原总纲 §3、§7.1–§7.3、§8、§13.0–§13.3、§13.10、§13.12，作为单节点部署档案、Cloudflare 存储隔离（MVP 默认 SQLite-backed DO `SharedNodeObject` + P10 可选 D1/R2 Adapter）、Schema、Free Safe Mode、后台调度与本机用量统计的**单一真相源**。\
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
       Rules / Score / Release    │                           │
                         Legacy Personal Sync          Shared Artifact Node
                         POST /sync, GET /rules         /v1/resources/*
                         KV + SyncObject (DO)           SharedNodeObject (SQLite DO)
                         private / backward compatible  public / opt-in (P10 可选 D1+R2)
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

必须严格区分 **Node 本地运行状态**（本节点自主控制）与 **Control Plane 成员状态**（见 [协议与放置规范](protocol-and-placement.md#22-control-plane-成员状态机)）：

```text
DISABLED (默认：未 opt-in 或配置未启用)
  ↓ 用户明确同意 + 配置配额 + 双开关就绪
PROVISIONING (本地验证 SharedNodeObject / Node Key / 迁移版本；可选 Adapter 下验证 D1/R2)
  ↓ 发起首次绑定与注册（进入 Control Plane 的 JOINING 流程）
READY (本地具备服务条件，可接受当前目录授权的读写/修复)
  ⇄ PAUSED (本地手动暂停或预算/容量耗尽触发的本地写拒纳；不修改私人同步)
任意阶段可由用户切回 DISABLED；禁用共享绝不影响 /sync 与 /rules。
```

**不能仅以某个控制台变量变化就自动声明就绪或 `ACTIVE`**：必须验证实际存储绑定可用性、协议版本、写入策略及容量上限。

---

## 2. Cloudflare 存储隔离与对象边界

### 2.1 用户 Worker 绑定建议（决策 D-08：MVP 零外部绑定与 P10 可选扩展）

```text
KISS Worker (one script)
├── AUTH_VALUE           Worker Secret：旧客户端私人同步密钥
├── KV                   旧 KV namespace；不能删除
├── SYNC_OBJECT          旧 Durable Object binding（SyncObject）；不能更名
├── SHARED_NODE_OBJECT   NEW Durable Object binding（SharedNodeObject，SQLite-backed）
│                        MVP 默认承载元数据、配额账本、≤1 MiB Blob 与 Node 私钥（免绑卡、免外部资源）
├── OWNER_SETUP_TOKEN    可选一次性 Worker Secret：首次绑定所有者后由本地状态永久禁用校验
├── DEPLOY_HOOK_URL      可选 Worker Secret：节点自身自动部署
├── NODE_PROFILE         默认 "personal"（personal | hybrid | shared）
├── SHARED_NODE_ENABLED  默认 "false"（与 NODE_PROFILE 双重确认）
├── [可选 P10] ARTIFACT_DB    独立 D1（仅大容量/高并发自定义节点，通过独立 wrangler.shared.toml 启用）
└── [可选 P10] ARTIFACT_BLOBS 独立私有 R2（需账号绑卡激活，仅通过独立 wrangler.shared.toml 启用）
```

**为什么 MVP 默认采用独立 SQLite-backed DO（`SharedNodeObject`）而非 D1 + R2**：
1. **零绑卡、零新增外部资源**：现有 [wrangler.toml](../../wrangler.toml) 已启用声明式 SQLite DO（`[exports.SyncObject]`）。新增独立命名空间的 `[exports.SharedNodeObject]` 与 `SyncObject` 物理隔离，用户无需绑卡开通 R2、无需在控制台创建 D1、无需运行外部 `wrangler d1 migrations apply`（表结构在首次唤醒的 `blockConcurrencyWhile` 中幂等迁移）。
2. **更宽裕的 Free 容量与单行上限**：SQLite-backed DO Free 单实例可用满账户 **5 GB** 存储、单行/BLOB 上限 **8 MB**（远高于 D1 Free 单库 500 MB、单行 2 MB）。
3. **真正的本地同步原子事务**：`ctx.storage.transactionSync()` 一次完成 nonce 消费、预算扣减、Blob 落盘与元数据写入，彻底消除 D1 + R2 跨服务不一致、孤儿 Blob 与 `PUT_UNKNOWN` 恢复状态机。
4. **代码抽象扩展性**：存储层封装 `NodeStorageAdapter` 接口，未来 P10 针对 >8 MB 大对象或高并发付费节点提供 `D1R2StorageAdapter`（根目录 `wrangler.toml` 永不硬编码 D1/R2 绑定，避免污染 `personal` 老用户原地升级）。

新的 Node **不必绑定 Control Plane 的中心 KV**；中心 KV/D1 只存在于官方 Control Plane。

### 2.2 数据归属与删除策略

- `KV + SYNC_OBJECT`：私人同步数据，完全沿用旧生命周期；**禁止任何 Shared 代码扫描或写入**。
- `SHARED_NODE_OBJECT`（以及 P10 可选的 `ARTIFACT_DB + ARTIFACT_BLOBS`）：允许共享分发的数据；只在 opt-in 后启用。若未来启用 R2 Adapter，R2 bucket 必须私有，关闭公开 `r2.dev` 和直接公开的 bucket 自定义域名；GET/HEAD/Range/缓存命中均先经 Node 授权，禁止通过长期预签名 URL 绕过 Key-only 准入。内容 Hash 不是访问凭证。
- `DEPLOY_HOOK_URL`：只留用户自己的 Worker Secret，**绝不上传中心**。
- `directory/rules`：通过官方 Control Plane 签名的静态快照获取，节点本地缓存。
- 用户禁用共享：停止共享数据读写与修复并通知控制面退出；**不删除私人同步数据**；公开共享数据是否清理由用户设置和后续明示清理流程控制。主动退出的交接可在禁用前另行同意执行，不能在禁用后继续耗费预算。

### 2.3 大对象与 Worker 限制

实际对象上限取 Namespace Policy、放置能力组和节点本地配置的最小值；Free Safe Mode 默认降为 **1 MiB（1,048,576 字节）**，网站规则同样不超过 1 MiB，也可按 Schema 进一步收紧。不得将早期草案的字幕 32 MiB 建议解释成免费节点默认接受值。超过 Worker 可安全处理范围时使用 Streams 或后期分块，不能对大请求无条件 `arrayBuffer()`。

- **MVP（SQLite-backed DO）**：单行/BLOB 官方上限 **8 MB**（1 MiB 字幕绰绰有余）；验签（Ed25519）、JCS 与 SHA-256 校验必须在**外层 Worker** 完成，通过后再进入 `SharedNodeObject` 执行纯存储事务，避免 DO 单线程排队等待 CPU 计算。
- **P10 可选（D1 + R2）**：D1 单字符串/BLOB/整行官方上限 2,000,000 字节，启用 D1+R2 时 D1 仅存索引与元数据、R2 存 Blob 正文。依据：[DO Limits](https://developers.cloudflare.com/durable-objects/platform/limits/) · [D1 Limits](https://developers.cloudflare.com/d1/platform/limits/)。

**配额防护是用户财产保护措施**：每个共享节点必须提供最大存储量、单对象最大值、可接受 Namespace、限流/暂停策略；达到阈值后返回可恢复错误、退出新写入，不得绕过本地限制。

---

## 3. 数据库 Schema 契约（需通过正式 Migration 细化）

### 3.1 Node SQLite 核心实体示例（`SharedNodeObject` 默认，兼容 P10 D1）

下面是核心实体与约束的参考基线，**不是可直接执行的完整 Migration**；正式版本化迁移须结合 §3.2 契约补齐安全/预算/身份表，并在空库与升级库双重验收。MVP 在 `SharedNodeObject` 中直接以 `blobs.content BLOB` 原子存储 ≤ 1 MiB 正文；P10 启用 R2 Adapter 时 `content` 置空并由 `r2_key` 寻址。

```sql
CREATE TABLE resources (
  resource_id TEXT PRIMARY KEY,
  namespace TEXT NOT NULL,
  descriptor_json TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE TABLE blobs (
  blob_hash TEXT PRIMARY KEY,
  content BLOB,                          -- MVP SQLite DO 模式直接原子存储正文；P10 R2 模式为 NULL
  byte_length INTEGER NOT NULL,
  storage_encoding TEXT NOT NULL DEFAULT 'identity',
  uncompressed_byte_length INTEGER,
  mime TEXT NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE TABLE candidates (
  candidate_id TEXT PRIMARY KEY,
  resource_id TEXT NOT NULL REFERENCES resources(resource_id),
  blob_hash TEXT NOT NULL REFERENCES blobs(blob_hash),
  candidate_schema_version INTEGER NOT NULL,
  state TEXT NOT NULL CHECK (state IN
    ('PENDING','ACTIVE','LOW_QUALITY','REJECTED','TOMBSTONED')),
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
CREATE INDEX idx_candidates_resource ON candidates(resource_id, state);
CREATE INDEX idx_candidates_blob ON candidates(blob_hash);

CREATE TABLE submissions (
  submission_id TEXT PRIMARY KEY,
  candidate_id TEXT NOT NULL REFERENCES candidates(candidate_id),
  contributor_id TEXT NOT NULL,
  device_id TEXT NOT NULL,
  model_provider TEXT,
  model_name TEXT,
  model_revision TEXT,
  parameters_hash TEXT,
  provenance_json TEXT,
  submission_signature TEXT NOT NULL,
  admission_evidence_json TEXT NOT NULL,
  created_at INTEGER NOT NULL
);
CREATE INDEX idx_submissions_candidate ON submissions(candidate_id);

CREATE TABLE score_cache (
  candidate_id TEXT PRIMARY KEY,
  score REAL NOT NULL,
  score_version INTEGER NOT NULL,
  rules_version INTEGER NOT NULL,
  signed_snapshot TEXT,
  updated_at INTEGER NOT NULL
);

CREATE TABLE node_settings (key TEXT PRIMARY KEY, value TEXT NOT NULL);

CREATE TABLE repair_jobs (
  resource_id TEXT NOT NULL,
  target_node_id TEXT NOT NULL,
  target_epoch INTEGER NOT NULL,
  state TEXT NOT NULL DEFAULT 'PENDING' CHECK (state IN
    ('PENDING','RUNNING','PAUSED','SUCCEEDED','FAILED')),
  next_retry_at INTEGER,
  lease_owner TEXT,
  lease_until INTEGER NOT NULL DEFAULT 0,
  lease_version INTEGER NOT NULL DEFAULT 0,
  attempts INTEGER NOT NULL DEFAULT 0,
  last_error TEXT,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  PRIMARY KEY(resource_id, target_node_id, target_epoch)
);
CREATE INDEX idx_repair_due ON repair_jobs(state, next_retry_at);

CREATE TABLE upgrade_state (
  id INTEGER PRIMARY KEY CHECK(id = 1),
  desired_version TEXT,
  last_triggered_version TEXT,
  last_triggered_at INTEGER,
  attempts INTEGER NOT NULL DEFAULT 0,
  last_error TEXT
);
```

正式 Migration 还须补齐：治理事件表、交接进度表、本地不接纳/屏蔽标记表、独立容量与操作预约表（§4.3）、防重放表 `nonce_replay_window`，以及节点身份密钥与两阶段绑定状态表（如 `node_keys`、`owner_setup_state`、`node_owner_grants_cache`、`node_usage_snapshot`）。`candidates.state` 是可重建的本地投影，不能代替经授权的状态事件；`updated_at` 不作为跨节点冲突裁决依据。统一采用 `candidate_schema_version` 作为线协议与本地存储的唯一字段名。

### 3.2 查询与完整性契约

| 实体/查询 | 正式 Migration 必须覆盖 | 验证点 |
|---|---|---|
| 到期 Repair | 按 `state/next_retry_at` 的有界 due 查询、租约 CAS 与到期回收路径 | 匹配索引与 `EXPLAIN QUERY PLAN`；RUNNING 租约回收也要有界/必要时独立索引，不能定时全表扫描 |
| Blob 引用 | `candidates.blob_hash` 的索引、外键/事务一致性及所有引用的核对 | `ref_count` 可作缓存但不是唯一真相；物理删除前复查引用/预约和并发新引用 |
| 孤儿 Blob | 预约中的预期 Hash/R2 key、PUT 状态与有限核对游标 | R2 成功/D1 失败时可能没有 blobs 行；仅给 blobs 加 status/ref_count 不能发现全部孤儿 |
| 配额 | §4.3 的日/月预算、永久库存、操作预约和可选的读预算块 | 非负约束、周期键/幂等键唯一性、崩溃和跨周期恢复；大对象引用不重复计库存 |
| 防重放 | `nonce_replay_window` 或等价表，唯一范围至少含网络/签名主体/用途/nonce | 原子消费、到期索引、有界清理；同 nonce 不混同跨节点业务操作 ID |
| 身份/治理/升级 | 原始签名/接纳证据、事件版本、授权代次、部署指令状态 | 保证持久性与防回退，不能只保存本地投影 |

表名可调整，关键约束不能省略。正式 Migration 与使用它的代码须一起评审：空库无缺表、旧库增量兼容（`IF NOT EXISTS` 不会升级已有表结构，新增列/约束须显式版本化迁移）、外键和约束生效、核心查询走合适索引；新增索引自身的行写入成本计入预算。[D1 索引指南](https://developers.cloudflare.com/d1/best-practices/use-indexes/)

### 3.3 原子提交语义（MVP DO 同步事务 vs. P10 D1+R2）

- **MVP 默认（`SharedNodeObject` SQLite DO）**：
  - 写入顺序：**外层 Worker 无状态过滤 + 验签 + Namespace 校验 + Blob SHA-256 复算 → 进入 `SharedNodeObject` 单次 `ctx.storage.transactionSync()` 原子执行（消费 `nonce_replay_window` + QuotaGuard 预算/库存检查与扣减 + `INSERT blobs/resources/candidates/submissions`）**。
  - 任一条件不满足（nonce 重复、预算耗尽、容量超限、外键/约束冲突）直接 `throw` 回滚整个同步事务，**不存在跨服务孤儿 Blob 或 `PUT_UNKNOWN` 中间态**。
- **P10 可选扩展（D1 + R2 Adapter）**：
  - R2 Key 格式：`blobs/sha256/{first2}/{next2}/{full_64hex_hash}`。
  - 写入顺序：**鉴权校验 → Hash 复算 → D1 `batch()` 预约 → R2 PUT → D1 `batch()` 结算提交**（允许出现可核对清理的孤儿 Blob，禁止引用不存在 Blob 的 `ACTIVE` 记录）。
  - **D1 `batch()` 强回滚约束**：D1 不支持交互式 `BEGIN/COMMIT`，且**条件 `UPDATE ... WHERE` 影响 0 行不会触发 SQL 错误或回滚整批**（会导致同批内的 `INSERT nonce` 被误提交）。因此在 D1 Adapter 中，配额/库存扣减**必须依赖表级 `CHECK` 约束**（如 `CHECK (stored_bytes_committed + stored_bytes_reserved <= max_stored_bytes)`）在超限时抛出 `SQLITE_CONSTRAINT_CHECK` 强行回滚整批 `batch()`。依据：[D1 Database API](https://developers.cloudflare.com/d1/worker-api/d1-database/)。

---

## 4. 免费额度、成本边界与 QuotaGuard

### 4.1 事实与保证边界

必须明确区分三层：
1. **Cloudflare Free 服务平台硬限制（MVP 默认路径）**：Workers Free、SQLite-backed Durable Objects Free、D1 Free、KV Free 达到对应维度免费限制后，平台**硬拒绝**继续进行超额操作，**不会产生意外账单且无需绑定信用卡**。注意：共享节点（`SharedNodeObject`）**与既有个人同步（`SyncObject`）共同消耗账户级 Workers 与 DO 额度**（100,000 DO 请求/天、13,000 GB-s/天、5 GB 存储、500 万读/10 万写行/天），因此必须通过 Free Safe Mode 为 `/sync` 留足余量。
2. **可选 R2 订阅是独立的用量计费（P10 扩展路径）**：启用 R2 **强制要求 Cloudflare 账号绑定信用卡或 PayPal**；Standard 类有免费用量，但超过后可能正常产生账单，且 **Cloudflare Budget Alert 只是通知，不会自动关停**。
3. **应用侧 Free Safe Mode**：强制限制本 `kiss-worker` 自己经过受控代码路径的共享访问。它无法限制同账户其他 Worker/Bucket，若未来启用 R2 Adapter 也不能视为 Cloudflare 账户级硬费用封顶。

用户操作说明必须明确区分：**MVP 默认 SQLite DO 模式免绑卡、无 R2 账单风险，但与个人同步共享 Free 额度；若希望个人同步完全不受共享额度影响，保持 `personal` 档案或部署独立账号 `shared` Worker。**

### 4.2 Cloudflare Free 参考（2026-12 复核，实施时再次核验）

| 资源 | Free 参考 | 备注 |
| --- | --- | --- |
| Workers | 100,000 请求/天、10ms CPU/请求、50 子请求/调用、3 Cron Triggers | 账户级预算；共享与 `/sync` 竞争额度；`waitUntil` 与 Cron 同样受 10ms CPU 约束 |
| SQLite-backed DO | 100,000 请求/天、13,000 GB-s/天、5 GB 总存储、500 万读/10 万写行/天、单行 8 MB | **MVP 共享节点默认存储**；与 `SyncObject` 共享账户额度；免绑卡、超额硬拒绝 |
| D1 | 500 万行读取/天、10 万行写入/天、单库 500 MB、账户总 5 GB、单行 2 MB | 官方 Control Plane 与 P10 可选扩展使用；超额硬拒绝 |
| Workers KV | 100,000 read/天、1,000 write/天、1 GB | 超出同类型操作失败；全账户聚合 |
| R2 Standard（P10 可选） | 10 GB-month 存储/月、100 万 Class A/月、1,000 万 Class B/月 | **须绑卡激活且超额按量计费**；MVP 默认不依赖 |
| Workers Builds | 3,000 构建分钟/月 | 自动升级避免无意义循环 |

- **不能把 GB-month 等同于瞬时磁盘容量的硬保证**；R2 按账期内使用量计费。
- 2026-11-13 起，Cloudflare 提供独立的 Workers 和 Durable Objects 产品支出限制；生效后可拒绝同账户相应产品的新调用（因此也可能中断 `/sync`），且不覆盖 R2 存储和操作。[Workers 支出限制](https://developers.cloudflare.com/workers/platform/spend-management/) · [R2 计费](https://developers.cloudflare.com/r2/pricing/)

### 4.3 Node 配置：Free Safe Mode 默认值

以下为软件默认限额（不是 Cloudflare 套餐额定上限），初期极保守，后期据压测调整：

```toml
[vars]
NODE_PROFILE = "personal"              # personal | hybrid | shared；默认 personal
SHARED_NODE_ENABLED = "false"          # 老用户默认关闭（与 NODE_PROFILE 双重保护）
SHARED_BUDGET_MODE = "free_safe"       # free_safe | custom
SHARED_R2_STORAGE_CLASS = "Standard"   # 不启用 Infrequent Access
SHARED_MAX_STORED_BYTES = "536870912"  # 512 MiB，所有 Blob + 未完成保留额
SHARED_MAX_BLOB_BYTES = "1048576"      # 1 MiB/对象；压缩须先验收，超限拒绝
SHARED_MAX_UPLOAD_BYTES_DAY = "33554432" # 32 MiB/天
SHARED_MAX_NEW_CANDIDATES_DAY = "50"
SHARED_MAX_PUBLIC_REQUESTS_DAY = "1500"
SHARED_MAX_R2_CLASS_A_MONTH = "5000"
SHARED_MAX_R2_CLASS_B_MONTH = "50000"
SHARED_MAX_REPAIR_OPS_DAY = "100"
SHARED_MAX_UPGRADE_TRIGGERS_DAY = "1"
SHARED_FAIL_CLOSED_ON_BUDGET_ERROR = "true"
```

- 免费额度需给个人同步、其他 Worker/R2 Bucket 与平台误差留足余量；`custom` 仅改变本地预算且仍受 Namespace/能力组上限约束，不能临时改 Owner，也不应仅由中心下发 Signed Rules 自动抬高本地限制（有效本地配置与远端 Rules 取**更严者**）。
- 可公布节点本地 `max_blob_bytes`、`remaining_capacity_bucket`（粗略区间）用于提示，但不改变 HRW Owner 计算。大对象拒绝返回 `413 ARTIFACT_TOO_LARGE`，容量不足返回 `507 NODE_CAPACITY_EXHAUSTED`，操作预算耗尽返回 `429 NODE_BUDGET_EXHAUSTED`。

### 4.4 QuotaGuard：原子预约、执行顺序与崩溃恢复

`quota/` 维护以下账本（使用单节点 D1 的 SQLite 原子条件更新，不能仅依赖 isolate 内存）：

```text
shared_budget_daily:
  date_utc, public_requests_reserved, uploaded_bytes_reserved,
  candidates_reserved, repairs_reserved, upgrade_triggers_reserved

shared_budget_monthly:
  billing_cycle_id, r2_class_a_reserved, r2_class_b_reserved

shared_storage_inventory:                 # 永久库存，不随日/月重置
  stored_bytes_committed, stored_bytes_reserved

shared_operation_reservations:
  operation_id, request_digest, blob_hash, reserved_bytes,
  budget_period, state, created_at, reconciled_at
```

**写路径中间件精确执行顺序（防写放大与竞态）**：
1. **外层 Worker 无状态前置过滤**（路由、运行档案、`Content-Length`/流大小、基础格式）；
2. **外层 Worker 密码学验签与校验**（Capability + PoP + Submission 内容签名、Namespace Schema、流式 Blob SHA-256 复算——不进 DO，不占 DO 串行队列）；
3. **MVP（`SharedNodeObject`）单次 `transactionSync()` 原子提交**：在同一 SQLite 同步事务内依次校验并消费 `nonce_replay_window` → 扣减 `QuotaGuard` 日预算与永久库存 → 写入 `blobs`/`resources`/`candidates`/`submissions`，任一失败直接抛错回滚；
4. **P10 可选（D1 + R2）**：通过带 `CHECK` 约束的单次 D1 `batch()` 原子消费 nonce + 预约预算/库存 → R2 PUT → D1 `batch()` 结算。

**核心约束**：
- **所有读写与修复路径**（GET/HEAD/POST/REPAIR）在访问存储前必须受 `QuotaGuard` 预算保护，无有效预算则 fail-closed 返回 `429 NODE_BUDGET_EXHAUSTED`（带 `retry_after_seconds`）。
- 永久库存 `stored_bytes_committed + stored_bytes_reserved + incoming_bytes <= SHARED_MAX_STORED_BYTES` 跨月保留；周期切换只重置操作额度。
- 在 P10 可选 R2 模式下：无法证明远端 R2 操作未开始时保守不返还预算；`operation_id` 绑定 `request_digest`，`RESERVED → PUT_UNKNOWN / BLOB_PRESENT → COMMITTED` 交由有界核对任务用 CAS 单次结算。
- 预算拒绝本身也有 Worker 请求成本，不能靠每次拒绝继续写存储日志实现限流。达到写预算时停止新写/修复；读预算满则拒绝共享读；**不主动关闭 `/sync`、`/rules`**。

### 4.5 读路径写放大与后台任务调度约束

1. **只读请求免持久化 Nonce**：`GET` / `HEAD` 请求仅验证短时间窗 + PoP 签名，**不写入 `nonce_replay_window`**（见 [安全与身份规范](security-and-identity.md#41-初期闭锁与防跨节点转用-pop决策-d-06)），直接砍掉读路径的防重放写放大与清理开销；仅 `POST` 与管理接口写 `nonce_replay_window`。
2. **读预算写放大取舍**：SQLite DO / D1 Free 限制为每日 100,000 **rows written**（含索引更新与 `DELETE`）。MVP 基线保留 `QuotaGuard` 计数并复用其出统计；若读流量增长触发行写瓶颈，可引入经验证的“持久预扣小块（绑定周期、唯一 grant 与单一消费者，异常重启保守视作已消耗）”。
3. **后台任务调度机制与 `personal` 零开销保证**：
   - 心跳（Heartbeat）、撤销/Tombstone 快照刷新、`repair_jobs` 过期租约回收与过期 `nonce_replay_window` 清理**不得**在根目录默认 [wrangler.toml](../../wrangler.toml) 中配置高频 Cron（避免空耗 `personal` 老用户的 Workers 免费请求额度）。
   - 优先采用 **DO Alarm（`SharedNodeObject` 内部按需调度，仅在 `SHARED_NODE_ENABLED === "true"` 且状态为 `READY` 时设置，切回 `DISABLED` 时清除 Alarm）** 或受控低频触发；每次唤醒严格游标化小批量处理（如每次最多清理 50 条过期 nonce 或 5 条过期租约），严格控制在 Free **10ms CPU** 预算内。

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

- 禁止将 Contributor 长期私钥作为 `Authorization: Bearer` 发送给 Node；使用经 Owner Key 或官方签发的有限期 Capability（`aud` 绑定指定 `node_id`、`scope=node:stats:read`），并校验当前 Owner Key 版本、`auth_epoch` 与足够新的签名归属/撤销证明。
- 响应必须显式标明 `"billing_is_exact": false` 与 `"data_source": "node_local_quota_ledger"`，避免误导用户将其等同于 Cloudflare 账单。高频统计复用 `QuotaGuard` 计数器，不为每次 GET 额外写统计日志。

### 5.2 用户侧节点管理界面最小字段清单（供 P3/P6 对齐 KISS Translator）

| 界面区块 | 展示/操作字段 | 数据来源 |
|---|---|---|
| 运行状态 | 档案（`personal`/`hybrid`/`shared`）、共享开关、本地状态、目录成员状态、软件版本与升级状态 | Node `GET /v1/node/me/status` |
| 容量与预算 | 存储上限与已计账/预留/待核对字节、当日请求/上传/Repair 用量、当月 Class A/B 预留、剩余可用估算、R2 计费风险提示与 Dashboard 链接 | Node `GET /v1/node/me/stats`, `/budget` |
| 身份与设备 | `contributor_id`、Key 备份状态、活跃设备席位（如 `3/10`）、单设备撤销入口、独立区分的凭据重置入口 | Control Plane `/v1/contributors/me/*` |
| 应急治理 | 一键暂停/关闭共享、本地屏蔽单条 Resource/Candidate（防回填） | Node `POST /v1/node/admin/*` |

默认不得在该面板展示私人 `/sync` 数据、原始记录或任何 Secret。

### 5.3 最低限度可观测指标与日志脱敏

- **Legacy**：`sync_requests`, `sync_success`, `sync_conflict`, `sync_legacy_kv_migration`, `rules_requests`, `rules_errors`
- **Shared**：`resource_hit`, `resource_miss`, `candidate_submit`, `candidate_rejected`, `blob_write_bytes`, `r2_class_a_reserved`, `r2_class_b_reserved`, `stored_bytes_committed`, `stored_bytes_reserved`, `budget_denials`, `replicate_success`, `repair_success`, `repair_failed`
- **Contributor & Control**：`contributor_registered`, `node_owner_linked`, `device_bind_success`, `device_bind_limit_rejected`, `device_revoked`, `entitlements_issued`, `active_nodes`, `suspect_nodes`, `memberships_published`, `nodes_by_version`, `rollout_success`, `rollout_failure`

日志严禁记录私人同步正文、`OWNER_SETUP_TOKEN`、完整 URL query、Auth/Header、Deploy Hook 或任意签名私钥。
