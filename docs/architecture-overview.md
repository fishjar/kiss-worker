# KISS Worker × Shared Artifact Network — 架构设计概览（人工审阅版）

> **定位**：本文是面向维护者与贡献者的**架构全局概览与审阅版**，用于在 10 分钟内理清系统拓扑、核心模型、安全信任域、成本边界与分期路线。\
> **配套文档**：[开发启动页与任务卡](development-start.md) · [架构决策台账](decisions.md) · [旧同步兼容契约](legacy-sync-contract.md) · [架构总纲索引](kiss_worker_shared_artifact_architecture_v3_2_ai_development.md) · 专题规范（[存储与配额](specs/storage-and-quota.md) / [协议与放置](specs/protocol-and-placement.md) / [安全与身份](specs/security-and-identity.md) / [运维与升级](specs/ops-and-upgrade.md) / [客户端集成](specs/client-integration.md)）

---

## 1. 背景与核心目标

`kiss-worker` 目前是 KISS Translator 的私人数据同步服务（Cloudflare Worker + Go/Docker）。本架构旨在将其平滑演进为**“私人同步 + 可选志愿共享结果网络”**的二合一形态：

- **对老用户零打扰**：维持单 Worker 部署、原 URL、`KV`、`SyncObject`（SQLite-backed DO）与 `AUTH_VALUE` 完全兼容；默认档案为 `personal`，共享功能**默认关闭**。
- **低运营成本的共享网络**：由愿意贡献 Cloudflare 额度的用户主动 opt-in 开启共享节点，分散承载 AI 派生结果；官方只运营轻量的 **Control Plane**（节点目录、身份准入、规则签名、发布清单），不存储实际内容 Blob。
- **首个落地试点**：**公开视频的语音转写字幕（`speech.transcript/v1`）**，MVP 阶段仅共享完整视频转写（单对象默认上限 1 MiB），后续再扩展字幕翻译、文本翻译、OCR 与声明式网站翻译规则。

### 明确的非目标

- 不做通用网盘、私密文件托管或永久归档（所有共享内容均视为可再生的公开缓存）。
- 不做强一致共识网络、区块链或全量后台巡检修复。
- 不把私人 `/sync` 数据自动转为公共共享内容。
- 不宣称“绝对零账单”（MVP 默认 SQLite DO 免绑卡且超额硬拒绝，但若 P10 启用可选 R2 Adapter，R2 为独立用量计费产品，软件配额只能约束本 Worker 受控路径）。

---

## 2. 总体部署拓扑

普通用户**只需部署 1 个 `kiss-worker`**；官方独立运营 1 套 **Control Plane**。共享读写主流量、对象下载与节点统计**全部直连志愿节点，不经中心中转**。

```mermaid
flowchart TB
    Client["KISS Translator 客户端 / SDK"]

    subgraph CP["官方 Control Plane (独立部署)"]
        CP_API["目录 / 认证 / 准入 / 规则签发"]
        CP_Store["Control D1 + 签名快照 KV"]
        CP_API --> CP_Store
    end

    subgraph Node["用户志愿节点: 单个 kiss-worker"]
        Router["兼容路由入口"]
        subgraph Legacy["私人同步域 (默认开启)"]
            SyncAPI["POST /sync, GET /rules?psk="]
            LegacyStore["旧 KV (懒迁移) + SyncObject DO"]
            SyncAPI --> LegacyStore
        end
        subgraph Shared["共享节点域 (显式 opt-in)"]
            SharedAPI["/v1/resources/*, /v1/resources/:id/candidates/:cid/blob, /v1/internal/repair, /v1/node/me/*"]
            Quota["QuotaGuard (Free Safe Mode 同步事务账本)"]
            SharedStore["独立 SharedNodeObject (SQLite DO, 免绑卡; P10 可选 D1+R2)"]
            SharedAPI --> Quota --> SharedStore
        end
        Router --> SyncAPI
        Router --> SharedAPI
    end

    Client -- "低频: 获取签名目录 / 续签 Capability" --> CP_API
    Client -- "私人同步: 原 AUTH_VALUE 摘要" --> SyncAPI
    Client -- "共享读写与本机统计: Device Capability + PoP" --> SharedAPI
    Node -. "低频: 注册 / 心跳 / 拉取签名目录" .-> CP_API
```

### 运行档案与信任边界

| 运行档案 | 私人同步 | 共享节点 | 说明 |
| --- | :---: | :---: | --- |
| `personal`（默认） | 开 | 关 | 老用户与保守用户默认形态；不要求创建共享 D1/R2 或开通 R2 订阅 |
| `hybrid`（推荐 opt-in） | 开 | 开 | 普通志愿者单 Worker 形态，逻辑隔离两套路由、密钥与存储 |
| `shared`（高级） | 关 | 开 | 独立志愿者或高安全需求用户（与个人同步分拆为两个 Worker） |

> **安全边界提示**：同一 Worker 内的 `legacy-sync` 与 `shared-node` 是**逻辑隔离**而非 Cloudflare 账户级硬隔离。对私人数据隔离有极高要求的用户，应部署独立 Worker（一个 `personal`、一个 `shared`）。

---

## 3. 核心数据模型与放置策略

### 3.1 内容寻址与多候选模型

同一个任务输入（`Resource`）允许不同用户、不同模型提交多个不可变结果（`Candidate`），客户端默认取当前高分结果并支持一键切换。

```mermaid
erDiagram
    NAMESPACE ||--o{ RESOURCE : "定义规范化与校验规则"
    RESOURCE ||--o{ CANDIDATE : "同一输入对应多个不可变答案"
    BLOB ||--o{ CANDIDATE : "SHA-256 不可变正文 (R2)"
    CANDIDATE ||--o{ SUBMISSION : "多用户提交与模型来源证明"
    CANDIDATE ||--o| SCORE_SNAPSHOT : "可变评分投影 (不影响 Candidate ID)"
```

- **不可变 ID（P2 冻结）**：全部采用 RFC 8785 (JCS) + 域分离 + 长度 framing 计算 SHA-256，禁止模块自行拼接字符串：
  - `resource_id`：由 `namespace` + 规范化公开输入 + 任务参数决定（**不包含**模型名和用户 ID）。
  - `blob_hash`：R2 中实际存储字节的 SHA-256。
  - `candidate_id`：绑定 `resource_id` + `blob_hash` + `candidate_schema_version` + 编码解释规则。
  - `submission_id`：与 Candidate 解耦，多人提交相同内容时 Blob 去重但各自保留贡献记录。
- **Namespace 演进**：修改规范化或核心语义必须新建 `.../v2`，新旧版本并存；Registry 只下发声明式签名 Manifest，禁止远程下发可执行脚本。

### 3.2 放置（HRW）与双副本语义

- **Resource 级 HRW**：从官方签名 Directory 中筛选该 Namespace 能力组下的 `ACTIVE` 节点，按 `HRW(resource_id)` 取 **Top 2** 作为当前 Owner。同一 Resource 的全部 Candidate、Submission、Blob 落在同一组 Owner。
- **双副本故障域定义（已拍板 D-09）**：**强制要求 2 个不同的 `fault_domain_id`（普通志愿者节点等于 `contributor_id`）**，防止单人垄断副本并规避同账号 Worker 互调的 Error 1042；不足 2 个不同故障域时拒绝新写（`503 INSUFFICIENT_REPLICAS`）。冷启动期由官方在 2–3 个独立 Cloudflare 账号下部署独立种子 `contributor_id` 节点兜底。
- **节点变更与交接**：节点状态为 `JOINING → ACTIVE ⇄ SUSPECT / READ_ONLY → DEAD`。成员变化递增 `membership_epoch`；若连续扩容导致新旧 Owner 不相交，客户端先查当前 Owner，未命中或需补全时在有界窗口内按历史签名目录回查旧 Owner 并触发目标节点拉取迁移。

### 3.3 客户端双写与增量 Read Repair（已拍板 D-12）

```mermaid
sequenceDiagram
    participant C as 客户端 (Device Key + Capability)
    participant B as 当前 Owner B (独立故障域 1)
    participant P as 当前 Owner C (独立故障域 2)

    par 客户端双写 (各带独立 target_node_id PoP)
        C->>B: POST /v1/resources/:id/candidates (PoP_B + 内容签名)
        B->>B: 外层验签/Hash/Schema -> SharedNodeObject.transactionSync()
        B-->>C: 201 Created (local_committed)
    and
        C->>P: POST /v1/resources/:id/candidates (PoP_C + 内容签名)
        P->>P: 外层验签/Hash/Schema -> SharedNodeObject.transactionSync()
        P-->>C: 201 Created (local_committed)
    end
    Note over C: B、C 均确认即 replicated；仅单边确认则后续由低频 Read Repair 补齐
```

- **彻底释放 Free 10ms CPU**：节点写路径不再在 `waitUntil()` 中强推 Peer 复制；外层 Worker 验签与 Hash 校验后，在 `SharedNodeObject` 内以 `transactionSync()` 单次原子落盘，无跨服务孤儿 Blob。
- **防惊群与防回填循环**：低频 Read Repair 通过 `repair_jobs` 表的原子租约 + `lease_version` CAS 跨 isolate 去重；用户主动清理本地缓存或节点满载（507 / `READ_ONLY`）时抑制无限回填。
- **冲突合并**：不以各节点时钟 `updated_at` 做 LWW；状态（含治理下架 Tombstone）由经官方授权签名的事件确定性投影，Peer 无法伪造贡献者署名或全网下架。

---

## 4. 身份分区与安全模型

系统强制划分 **4 个完全隔离的信任域**，任何凭据均不可跨界复用：

| 凭据类型 | 归属与存放 | 合法用途 | 严禁行为 |
| --- | --- | --- | --- |
| **`AUTH_VALUE`** | 用户 Worker Secret | 仅旧协议 `/sync`、`/rules?psk=` | 严禁作为共享网络凭据或管理口令 |
| **Contributor Key** | 所有者本地生成与备份（`contributor_id` 永久稳定，支持轮换） | 管理节点归属、授权/撤销最多 **10 个 `ACTIVE` Device** | 严禁上传中心、发给节点或分发给普通设备 |
| **Device Key + Official Capability** | 每个客户端实例独立生成 | 共享 API 读写、列表、Blob 下载、所有者直连节点查统计 | 严禁脱离 PoP 裸传；跨节点转用必须失败 |
| **Node Key + Admission Cert** | 首次启用共享时由 Worker 自动生成存本地 `SharedNodeObject` SQLite（已拍板 D-08） | 节点注册、心跳、Peer 间修复双向认证 | 严禁导出；不能伪造 Contributor 或官方治理签名 |

### 关键安全约束

1. **初期全闭锁（Key-only）**：MVP 阶段 `SHARED_NETWORK_ACCESS_MODE = key_required`，所有 Shared 读/写/Blob 下载均须携带短期 `Signed Capability` + 设备 `PoP`（绑定 `network_id`、`target_node_id`、目标 URI、方法、Range、正文摘要、时间窗与原子 nonce），**不支持匿名读**；R2 Bucket 保持私有，关闭 `r2.dev` 公开访问。
2. **官方信任根锚定**：生产客户端与节点内置官方 `network_id` 与 Root 公钥；仅域名或 HTTPS 不足以证明 Control Plane 身份。
3. **一次性节点绑定**：首次绑定所有者使用独立一次性 `OWNER_SETUP_TOKEN` Secret；因 Worker 无法通过代码删除自身 Secret，绑定完成后在本地 D1 持久化“已绑定”状态永久禁用校验，并提示用户手动清理 Secret。
4. **密钥轮换与应急恢复**：正常轮换保留 `contributor_id`、历史贡献与已绑定设备；私钥丢失或疑似泄漏恢复时，**默认原子推进 `auth_epoch` 并撤销全部现有设备与派生授权**，要求新主密钥重新授权。

---

## 5. 成本保护与控制面轻量化

### 5.1 志愿节点：免绑卡 SQLite DO 与 Free Safe Mode

MVP 志愿节点默认采用独立 SQLite-backed Durable Object（`SharedNodeObject`，Free 5 GB 存储 / 单行 8 MB / 500 万读与 10 万写行/天 / 13,000 GB-s/天，**免绑卡、超额硬拒绝、零账单风险**），并与 `SyncObject` 共享账户级 DO 额度；未来 P10 可按需扩展至独立 D1 + R2 Adapter（R2 须绑卡且超额按量计费）。

- **默认保守限额（Free Safe Mode）**：共享存储上限 **512 MiB**、单对象 **1 MiB**（MVP 优先 `identity`，`gzip` 须过 Free CPU 压测后另开）、日上传 **32 MiB**、日共享请求 **1,500**、日修复 **100**。
- **QuotaGuard 同步原子事务**：写路径在 `SharedNodeObject` 单次 `transactionSync()` 中原子完成 nonce 消费、预算/库存扣减与 Blob/元数据落盘；只读 `GET`/`HEAD` 免写 `nonce_replay_window`，大幅降低行写放大。
- **本机统计直连**：节点所有者在客户端使用带 `node:stats:read` scope 的凭证直连自己的 Worker（`GET /v1/node/me/stats`），不经中心聚合。

### 5.2 官方控制面：轻量化边界

- 常规读/写/Repair/本机统计的中心参与频率为 **0**。
- 中心只承担低频心跳（带随机抖动）、按需/到期前抖动续签短期凭证，以及通过不可变静态快照（含 Directory / Namespace / Rules / Revocation / Tombstone）与 CDN 分发的状态发布。
- **MVP 运维策略（已拍板 D-11）**：官方 Control Plane 面向维护者自用，MVP 不开发公网 Web 管理后台，统一采用**本地离线签名 CLI + 受保护最小 Admin API + 只读健康/水位状态页**。
- 持久层封装为独立 `ControlRepository`，协议与签名不绑定 Cloudflare，当免费额度接近 70% 红线时可平滑切换付费或迁往独立托管。

---

## 6. 仓库演进与分期路线图

### 6.1 仓库与工程决策

- **分支与发布**：`dev` 为唯一日常开发集成分支，`master` 仅经审核 PR 合并并打签名 Tag 发布；P0 补齐仅测试的 PR CI（不含发布凭据）。
- **渐进式 Monorepo**：P0 维持现状（`npm`）；P1 一次性切换至 `pnpm`（`pnpm-workspace.yaml`）并移除根 `package-lock.json` 避免双锁漂移；新共享模块全面采用严格 TypeScript，旧 `legacy-sync` 锁定 Golden Tests 后再渐进迁移，Go/Docker 暂留根目录保持兼容。
- **安装与自升级分离**：老用户原地升级保留原 Worker/绑定/`SyncObject`（新增 `SharedNodeObject` 零外部绑定）；新用户通过自包含 `deploy/node-bootstrap` 一键部署（免 R2 绑卡）；自动升级保留一次性 `DEPLOY_HOOK_URL` Secret 门槛，Build 阶段直接校验静态 CDN 上的 Offline Root 签名 `release-channel-stable.json` 并经新 Runtime 回执确认，不反查运行中 Node。

### 6.2 开发里程碑（P0 → P10）

```mermaid
flowchart LR
    P0["P0: 旧协议冻结 / Golden Tests + PR CI"] --> P1["P1: Monorepo / pnpm + TS 工具链"]
    P1 --> P2["P2: Shared Core 协议冻结 / speech.transcript/v1"]
    P2 --> P3["P3: 单节点共享 CRUD / D1+R2 + QuotaGuard"]
    P3 --> P4["P4: 官方 Control Plane / 信任根 + 种子节点"]
    P4 --> P5["P5: 双副本复制 / Read Repair + 历史交接"]
    P5 --> P6["P6: 完整身份治理 / 10 设备上限 + 恢复"]
    P6 --> M1(["首个正式试点开放: 持凭据公开字幕共享"])
    M1 --> P7["P7: 评分与投票"]
    M1 --> P8["P8-P9: 一键部署与自升级"]
    M1 --> P10["P10: 更多 Namespace 与 Go 节点"]
```

| 阶段 | 核心交付 | 进入下一阶段的硬门槛 |
| --- | --- | --- |
| **P0** | Legacy Golden Tests + 仅测试 PR CI + 隔离云端升级记录 | 旧 `/sync`、`/rules`、KV→DO 懒迁移回归全绿 |
| **P1** | `apps/node` & `packages/*`、切换 `pnpm`、评估 `compatibility_date` | 零对外行为变化，Wrangler dry-run 识别同名 `SyncObject` |
| **P2** | `docs/protocol.md`、`docs/api.md`、`speech.transcript/v1` 与 fixtures | 跨运行确定性 ID/HRW/PoP 校验通过，P2 门禁全部冻结 |
| **P3** | 单节点隔离 CRUD（首日即接 dev Capability/PoP）、`SharedNodeObject` SQLite DO 同步事务与 QuotaGuard | 1 MiB 完整路径 Free CPU/DO GB-s/事务回滚实测达标 |
| **P4–P6** | 官方 Control Plane、跨账号种子节点、客户端双写/Read Repair、Contributor/Device 完整生命周期 | 匿名全拒、跨节点 PoP 拦截、Error 1042 核验、连续扩容交接、灾难恢复全部通过 |
| **P7–P10** | 评分淘汰、自包含 `node-bootstrap`、Deploy Hook + 签名清单自升级、第二批 Namespace、可选 D1+R2 与 Go 适配 | 各模块独立 E2E 验收，不破坏既有个人同步 |

---

## 7. 审阅检查点（维护者关注清单）

在正式启动编码（从 P0 开始）前，建议按以下清单做最终确认：

1. **已拍板决策确认**：核对 [架构决策台账](decisions.md) 中的 D-01 至 D-12（尤其是 `pnpm` 切换、首个试点仅完整转写、MVP 采用独立 SQLite DO `SharedNodeObject` 免 R2 绑卡、双副本强制不同 `contributor_id`、客户端双写与简化版 Deploy Hook 自升级）。
2. **近期无需提前拍板的事项**：官方生产域名、生产 Root 公钥、R2 gzip 压测、Deploy Hook 并发构建等均已按阶段挂入对应门禁，不会阻塞 P0–P2 启动。
3. **启动顺序**：合入本轮文档分支后，即可基于 `dev` 按 [开发启动页](development-start.md) 的 **P0 任务卡** 启动首次 AI 开发迭代。
