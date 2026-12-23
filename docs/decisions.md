# 架构决策台账（ADR / 冻结门禁）

本文件管理 `kiss-worker` 向共享结果网络演进过程中的**已拍板决策**与**按阶段分门禁的待冻结项**。\
AI 开发代理在启动某一阶段任务前，只需关注**“已拍板决策”**以及**当前阶段对应的门禁表格**；不得越权替维护者决定标注为“待拍板”的事项，也不得被后续阶段的待定项阻塞当前开发。

---

## 一、已拍板决策（生效中）

| 编号 | 议题 | 已拍板结论 | 生效阶段 | 详细依据 |
|---|---|---|---|---|
| D-01 | 部署形态与旧同步兼容 | 普通用户单 Worker 同时承载个人同步（默认 `personal`）与可选共享节点；绝不破坏 `/sync`、`/rules`、`KV`、`SYNC_OBJECT`、`AUTH_VALUE` | 全阶段 | [存储与配额规范](specs/storage-and-quota.md)、[旧同步兼容契约](legacy-sync-contract.md) |
| D-02 | Git 分支与发布模型 | `dev` 为日常开发集成分支，`master` 仅通过审核 PR 发布与打签发 Tag；正式生产部署仅绑定 `master` | P0+ | [运维与升级规范](specs/ops-and-upgrade.md) |
| D-03 | Monorepo 包管理器 | **P0 维持现有 `npm` + `package-lock.json`**；**P1 一次性切换到 `pnpm`（`pnpm-workspace.yaml`）**，同步更新 CI、根目录脚本与构建配置，避免双 lockfile 长期并存 | P1 | [运维与升级规范](specs/ops-and-upgrade.md) |
| D-04 | 编程语言策略 | 新共享模块（`apps/control-plane`、`apps/node/src/{artifact,identity,quota,replication,admin}`、`packages/*`）全面采用严格 TypeScript；旧 `legacy-sync` 待 Golden Tests 锁定后再渐进迁移；Go/Docker 保留 Go | P1+ | [运维与升级规范](specs/ops-and-upgrade.md) |
| D-05 | 首个试点 Namespace 与 MVP 边界 | 首个试点为**公开视频语音转写字幕（`speech.transcript/v1`）**；**MVP 只共享完整视频转写**（不支持局部区间分段拼接）；单 Blob 默认上限 1 MiB（`identity`），超限由客户端仅存本地 | P2+ | [协议与放置规范](specs/protocol-and-placement.md)、[存储与配额规范](specs/storage-and-quota.md) |
| D-06 | 初期访问控制模式 | `SHARED_NETWORK_ACCESS_MODE = key_required`；初期全部 Shared 读/写/列表/Blob 下载均须有效 Device Capability + PoP，**不支持匿名读**；`AUTH_VALUE` 与新身份永不互通 | P2/P3/P6 | [安全与身份规范](specs/security-and-identity.md) |
| D-07 | Contributor 身份与设备上限 | `contributor_id` 注册生成且永久稳定，支持 Key 轮换不改 ID；最多 10 个 `ACTIVE` Device Identity（非物理设备数保证）；丢失/泄漏恢复默认撤销全部现有设备并推进 `auth_epoch` | P6 | [安全与身份规范](specs/security-and-identity.md) |
| D-08 | MVP 存储引擎与 Node 私钥存储 | **MVP 志愿节点默认采用独立 SQLite-backed Durable Object（`SharedNodeObject`，与 `SyncObject` 物理隔离）**承载元数据、配额账本、≤ 1 MiB Blob 与自动生成的 Ed25519 Node 私钥（免 R2 绑卡与外部 D1 绑定，支持 `transactionSync()` 真同步事务）；代码抽象 `NodeStorageAdapter`，D1+R2 作为 P10 大容量/高并发可选 Adapter；`OWNER_SETUP_TOKEN` 走两阶段状态机并在 `BOUND` 后永久禁用 | P3/P4 | [存储与配额规范](specs/storage-and-quota.md)、[安全与身份规范](specs/security-and-identity.md) |
| D-09 | 双副本放置与故障域语义 | HRW 按 `resource_id` 在签名能力组的 `ACTIVE` 节点中选 Top 2，**强制要求 2 个不同的 `fault_domain_id`（普通节点等于 `contributor_id`）**，防止单人垄断并规避同账号 Error 1042；冷启动期由官方在不同 Cloudflare 账号下部署 2–3 个独立 `contributor_id` 种子节点；不足 2 个不同故障域返回 `503 INSUFFICIENT_REPLICAS` | P2/P4/P5 | [协议与放置规范](specs/protocol-and-placement.md) |
| D-10 | 成本与计费安全边界 | 默认 `Free Safe Mode`（512 MiB 存储 / 1 MiB 单对象 / 32 MiB 日上传等）；MVP 默认 SQLite-backed DO 免绑卡且超额硬拒绝（但与 `SyncObject` 共享账户级 DO 额度）；未来若启用可选 R2 Adapter，R2 为独立计费产品（须绑卡，不宣称软件配额等于账户级硬零账单）；节点用量由所有者直连本节点查询，不经中心聚合 | P3+ | [存储与配额规范](specs/storage-and-quota.md) |
| D-11 | 官方 Control Plane MVP 运维策略 | 官方 Control Plane 面向维护者自用，**MVP 不开发公网 Web 管理后台**；统一采用**本地离线签名 CLI + 受保护最小 Admin API + 只读健康/水位状态页**，降低攻击面并匹配 Offline Root 签名体系 | P4+ | [运维与升级规范](specs/ops-and-upgrade.md) |
| D-12 | 写入双副本与自动升级策略 | **写入采用客户端双写（Client-driven Dual Write）**：客户端直接向 HRW Top 2 提交签名 Payload，释放节点 `waitUntil` 10ms CPU，节点间 `/v1/internal/repair` 专注低频 Read Repair 与历史交接；**自动升级保留 Deploy Hook 一次性门槛**，但取消 Build 反查运行中 Node，改为 Build 直接校验静态 CDN 上的 Offline Root 签名稳定版清单（`release-channel-stable.json`） | P2/P5/P9 | [协议与放置规范](specs/protocol-and-placement.md)、[运维与升级规范](specs/ops-and-upgrade.md) |

---

## 二、按阶段分门禁的待冻结项

### P0 / P1 门禁（基础设施与兼容基线）

| 议题 | 待冻结 / 待验证内容 | 负责产出 |
|---|---|---|
| PR 级测试 CI | 新增仅测试的 PR workflow（`npm test`/`pnpm test`、`build`、`go test -race`、`go vet`），不含部署凭据 | P0 或 P1 早期 |
| Wrangler `compatibility_date` 升级 | 当前 [wrangler.toml](../wrangler.toml) 为 `2023-07-28`；评估升级到支持 WebCrypto Ed25519 与 `crypto.DigestStream` 的日期，并跑完 Legacy 回归 | P1 / P2 前 |
| `NODE_PROFILE` 与绑定缺省 | 按 [存储与配额规范](specs/storage-and-quota.md) 3×2 真值表落地双开关；根目录 `wrangler.toml` 仅声明原有 `KV`/`SYNC_OBJECT` 及可选 `SharedNodeObject`（不强制绑定 D1/R2，不默认配置高频 Cron），确保老用户零开销原地升级 | P1 / P3 |

### P2 门禁（Shared Core 协议冻结，进入 P3 前必须落盘到 `docs/protocol.md` 与 `docs/api.md`）

| 议题 | 默认方向 | 必须冻结的细节与 fixtures |
|---|---|---|
| `speech.transcript/v1` 规范 | 仅公开视频完整转写；结构保留 `platform` 字段，首批优先 YouTube 样例 | 公开字段白名单、平台/视频 ID/音轨/媒体版本规范化、时间单位、完整覆盖判定阈值、下载端归属与完整性校验步骤 |
| 不可变 ID、编码与二进制上传封装 | JCS（RFC 8785）+ 域分离 + 长度 framing；MVP 优先 `identity`；**禁用 JSON+Base64 上传** | `resource_id`/`candidate_id`/`submission_id` 精确算法；`storage_encoding`/MIME/`candidate_schema_version` 绑定；二进制流封装格式及 `X-SAN-Body-SHA256` 与 `blob_hash` 关系 |
| Blob 路由绑定与写入前置校验 | 推荐 `GET/HEAD /v1/resources/:id/candidates/:cid/blob`；写入强制校验 `:id` 复算与本节点 HRW 归属 | 消除裸 `:hash` 绕过 Namespace scope 与 Tombstone 的漏洞；非 Owner 写入拒绝响应 |
| 请求 PoP、CORS 与统一错误码 | 绑定 `network_id`、用途、`target_node_id`、规范化 URI、方法、query、Range、正文摘要、时间窗与 nonce；**`GET`/`HEAD` 只读不写 `nonce_replay_window`，仅 `POST`/管理接口持久化防重放** | 跨节点防转用向量、`/v1/*` 浏览器预检白名单与 Expose Header、完整错误码 HTTP 状态与客户端重试动作表 |
| 稳定目录续期与历史交接 | 分离放置 Epoch 与签发序号；有界历史回查（不引入中心资源索引） | 目录快照结构、有效期与时钟容差、单调性校验、历史窗口/快照数/请求数上限、部分命中列表完整性表达与回执格式 |
| 历史数据授权、撤销快照与事件合并 | HTTP PoP 与 Submission 内容签名分离；状态按授权事件投影，不用 `updated_at` LWW | Submission 接纳证据格式、撤销快照结构（含 `min_auth_epoch`）与 Tombstone 分发格式、防复活规则 |
| 中心失联停写界限 | 离线 GET 在有效证明窗口内降级；写入确认失联后 fail-closed | 刷新失败信号、最大探测间隔、最后成功刷新允许时长与恢复条件 |
| 凭证 TTL 与撤销边界 | 读 ≤24h、普通写 ≤2h、管理 ≤15m（候选值） | 组合 scope 取最严规则、撤销快照版本/防回退/最大陈旧时间与获取失败策略 |

### P3 门禁（单节点存储、配额与性能实测）

| 议题 | 默认方向 | 实测验证项 |
|---|---|---|
| Free CPU / 内存与 DO 配额预算 | 1 MiB 默认上限（`identity`），超限 413；外层 Worker 完验签与 Hash 后进 `SharedNodeObject` 事务；写路径由客户端双写，不再强占 `waitUntil` 10ms CPU | 实测 64/256/512 KiB、1 MiB、1 MiB+1B 的完整验签 + Hash + Schema 校验 + DO `transactionSync()` 的 CPU、wall time、DO GB-s 与 1102 错误率 |
| gzip 压缩能力（可选） | MVP 不默认开启；客户端压缩、节点存压缩字节、接收时有界解压校验 | 压缩字节 ≤1 MiB 与解压输出 ≤1 MiB 双上限、压缩比阈值、HTTP 表示与 Hash 绑定、Free CPU 压测通过后才开放 |
| QuotaGuard、同步事务与后台调度 | `SharedNodeObject` 通过 `transactionSync()` 原子执行 nonce 消费 + QuotaGuard 预约 + Blob/元数据提交（若未来使用 D1 Adapter 则须通过 `CHECK` 约束强回滚 `batch()`）；后台任务按游标小批量执行且 `personal` 零 Cron 开销 | 跨月/崩溃恢复、同 Hash 并发去重、SQLite 行写入量实测、Cron 10ms CPU 预算验证 |
| 用户侧节点管理字段对齐 | 直连自有 Node `/v1/node/me/*` 与 `/v1/node/admin/local-block` | 对齐 [存储与配额规范](specs/storage-and-quota.md) 与 [客户端集成边界](specs/client-integration.md) 字段表 |

### P4 / P5 / P6 门禁（控制面、复制修复与身份治理）

| 议题 | 默认方向 | 冻结 / 验证项 |
|---|---|---|
| Offline Root 分层、种子节点与 Error 1042 | 内置 Offline Root 公钥 + `network_id`；在线控制面仅持短期 Intermediate Key；初期在 **2–3 个独立 Cloudflare 账号**下部署不同 `contributor_id` 的官方种子节点 | 正式控制面域名、Offline Root / Online Key 证书链轮换窗口、同账号/同域 Worker 互调 **Error 1042** 与 `global_fetch_strictly_public` 核查、本地签名 CLI 规范 |
| Node 首次两阶段绑定与 Endpoint 安全 | `OWNER_SETUP_TOKEN` 走 `UNBOUND → BINDING_PENDING → BOUND`；`JOINING` 双向挑战 → `ACTIVE` | 部分失败重试与 `BOUND` 后永久禁用验证、托管域名范围、SSRF/私网拦截、心跳与成员状态滞回阈值 |
| 满载暂停、修复协调与客户端验真 | 本地即时 507，中心签名切 `READ_ONLY`；`repair_jobs` 持久租约 + CAS；客户端读路径本地复算 Hash | 满载水位与恢复冷却、租约时长/退避参数、本地屏蔽抑制回填、单节点异常自动切第二 Owner |
| 身份恢复、快照分发与容量模型 | 正常轮换保留设备；B/C 恢复推进 `auth_epoch` 撤销全部设备，延迟生效窗口 ≥ 48–72h（被动告警） | 派生 Owner grant 失效验证、撤销快照与 Tombstone 静态 CDN 分发及最大生效延迟、控制面 70% 容量红线 |

### P7 / P8 / P9 / P10 门禁（评分、一键部署、自升级与多后端）

| 议题 | 默认方向 | 冻结 / 验证项 |
|---|---|---|
| 评分与投票治理（P7） | MVP 节点本地保守算分；官方签发规则与有限权威快照 | 投票授权去重、同版本摘要分叉处理、Soft Tombstone 保留期与退出网络数据告知 |
| 一键部署与老用户桥接（P8） | `deploy/node-bootstrap` 自包含，`personal` 仅需旧 KV/DO；MVP 共享节点使用 `SharedNodeObject` 免绑卡零外部资源配置 | 独立账号默认安装与 opt-in 原地启用 `SharedNodeObject` 的 E2E、保留 Worker name/bindings/`SyncObject` 校验脚本 |
| Signed Release 与 Hook 自升级（P9） | 显式 opt-in，一次性配置 `DEPLOY_HOOK_URL`；Build 阶段直接校验静态 CDN 上的 Offline Root 签名 `release-channel-stable.json`（取消反查运行中 Node）；递增 `release_sequence` | 签名清单校验、限流防重、并发构建互斥、新 Runtime 回执确认、`personal` 手工恢复 |
| 第二批 Namespace、R2/D1 Adapter 与 Docker v2（P10） | 协议冻结后推进 OCR/规则/字幕翻译、大容量/付费节点的独立 `wrangler.shared.toml`（D1+R2 Adapter）与 Go/Docker Shared Node（P10.1–P10.4） | 跨语言 fixtures 一致性、R2 绑卡/孤儿核对验收、`${APP_DATAPATH}/shared/` 隔离存储、Docker 语义化 Tag/Digest 签名清单与优雅停机升级回滚验收 |
