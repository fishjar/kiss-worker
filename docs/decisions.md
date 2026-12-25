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
| D-05 | 首个试点 | 仅共享用户明确授权、可公开分发的视频转写字幕文件（`speech.transcript/v1`）。按单个 Blob 的实际字节数限额，默认 1 MiB（`identity`），超限返回 413 | P2+ | [协议](specs/protocol-and-placement.md)、[存储](specs/storage-and-quota.md) |
| D-06 | 初期访问控制模式 | `SHARED_NETWORK_ACCESS_MODE = key_required`；初期全部 Shared 读/写/列表/Blob 下载均须有效 Device Capability + PoP，**不支持匿名读**；`AUTH_VALUE` 与新身份永不互通 | P2/P3/P6 | [安全与身份规范](specs/security-and-identity.md) |
| D-07 | 统一入网 Key | 每位贡献者仅备份一个 Key。首次使用自动登记，新设备直接粘贴，最多 10 个活跃设备身份，可逐台撤销。轮换保留贡献者 ID | P2/P6 | [设备登记](specs/security-and-identity.md) |
| D-08 | 志愿节点存储 | 一个独立 SQLite DO `SharedNodeObject` 承载正文、账本、节点私钥和后台状态，`transactionSync()` 原子提交。绑定完成永久禁用该代次令牌。D1 仅供官方控制面 | P3/P4 | [存储](specs/storage-and-quota.md) |
| D-09 | 尽力保留两份缓存 | Resource 级 HRW 选择至多两个不同贡献者的 ACTIVE 节点。零目标留本地，单目标正常读写，身份分散不保证基础设施独立 | P2/P4/P5 | [放置](specs/protocol-and-placement.md) |
| D-10 | 账户额度边界 | 默认 Free Safe Mode，账本只约束受控路径。账户额度竞争可能影响私人同步，用量直连查询 | P3+ | [配额](specs/storage-and-quota.md) |
| D-11 | 官方 Control Plane MVP 运维策略 | 官方 Control Plane 面向维护者自用，**MVP 不开发公网 Web 管理后台**；统一采用**本地离线签名 CLI + 受保护最小 Admin API + 只读健康/水位状态页**，降低攻击面并匹配 Offline Root 签名体系 | P4+ | [运维与升级规范](specs/ops-and-upgrade.md) |
| D-12 | 客户端补偿与升级触发 | 有两个目标则并行提交，按回执报告 `local_only`、`stored`、`replicated`。客户端优先有限重试，节点低频修复。一次配置 Hook，构建独立验签 | P2/P5/P9 | [协议](specs/protocol-and-placement.md) |
| D-13 | 普通节点登记 | 首期限标准生产 workers.dev。已验证账户子域与贡献者分别限一个有效节点，替换须先退出再验证 | P4 | [身份](specs/security-and-identity.md) |
| D-14 | NetworkGrant | 首期仅节点贡献者。独立引导，离线宽限，满载仍可读者保留资格，退出或封禁撤销。人工限时兑换留后期 | P2/P4/P6 | [准入](specs/security-and-identity.md) |
| D-15 | 自动淘汰 | 可再生成缓存允许失去最后一份。节点自动回收、防回填，不提供手动清理界面，不影响私人存储 | P3/P5 | [淘汰](specs/storage-and-quota.md) |
| D-16 | 正式开放前置条件 | 独立升级原型可在 P0 前后启动。外部试点须通过 P0–P6（含 P3.5）、升级原型与 P8/P9 核心发布验收 | 全阶段 | [运维](specs/ops-and-upgrade.md) |
| D-17 | 资源类型和标识 | `namespace` 保留类型与版本，调用方提供 `resource_key`，负责文件切分、内容判断及选择。节点按二者定位资源，同资源按摘要去重、保留不同文件，不评分 | P2+ | [协议](specs/protocol-and-placement.md) |
| D-18 | 可选节点资料 | 每节点可设置名称和联系邮箱，默认仅所有者可见，不参与资格和身份校验 | P2/P3 | [节点资料](specs/storage-and-quota.md) |
| D-19 | 登记生命周期 | 暂停或暂离保留身份。退出确认或退役终止原登记。重开、换账户均全新入网，不关联旧共享数据，私人同步独立 | P4/P6 | [身份](specs/security-and-identity.md) |
| D-20 | 最低贡献与容量 | 以配置和合成读写验证服务能力。限制元数据和实际数据库占用，按去重增量决定是否回收 | P3/P4 | [存储](specs/storage-and-quota.md) |
| D-21 | 有限发现 | 当前放置未找到可用文件时最多回查上一版。仅当前目标可按有效授权修复，允许未命中 | P2/P5 | [协议](specs/protocol-and-placement.md) |

**建议默认值**（实测后经维护者确认调整）：512 MiB 正文、1 MiB 单对象、日上传 32 MiB，清理水位 75/85/95%，保护 24 小时、冷期 30 天、抑制 7 天。离线宽限 24 小时。提交后 1 分钟、10 分钟、1 小时、6 小时和 24 小时重试。每日抖动检查一次升级。 连续失联退役暂定 30 天。最低贡献和记录上限见[存储规范](specs/storage-and-quota.md)，均待试点验证。

**待验证**：以下各阶段门禁需附[验收证据](test-matrix.md)，已选技术路线不代表平台已验证。

开发验收要求必要契约已冻结、依赖可独立验证、本地回归和适用 CI 通过，既有缺陷单列处置。未完成的真实平台验证仅阻断依赖它的工作及对应发布，不阻断独立开发。

---

## 二、按阶段分门禁的待冻结项

### P0 / P1 门禁（基础设施与兼容基线）

| 议题 | 待冻结 / 待验证内容 | 负责产出 |
|---|---|---|
| PR 级测试 CI | 新增仅测试的 PR workflow（`npm test`/`pnpm test`、`build`、`go test -race`、`go vet`），不含部署凭据 | P0 |
| Wrangler `compatibility_date` 升级 | 当前 [wrangler.toml](../wrangler.toml) 为 `2023-07-28`；评估升级到支持 WebCrypto Ed25519 与 `crypto.DigestStream` 的日期，并跑完 Legacy 回归 | P1 / P2 前 |
| 绑定缺省 | 按[双开关真值表](specs/storage-and-quota.md)保留旧绑定与 personal 默认值，独立声明共享类 | P1/P3 |
| 升级原型 | 隔离构建验证一次配置、可信序号、互斥、防降级和回执，失败保留阻断记录 | 独立于 P0/P1 |

### P2 门禁（Shared Core 协议冻结，进入 P3 前必须落盘到 `docs/protocol.md` 与 `docs/api.md`）

| 议题 | 默认方向 | 必须冻结的细节与 fixtures |
|---|---|---|
| 类型与文件 | D-05、D-17 | 同键跨类型隔离、同资源多文件、稳定分页、大小边界与按类型停用 |
| 不可变 ID、编码与二进制上传封装 | JCS（RFC 8785）+ 域分离 + 长度 framing；首版仅 `identity`；**禁用 JSON+Base64 上传** | `resource_id`/`candidate_id`/`submission_id` 精确算法；资源描述和来源元数据限制；二进制流封装格式及 `X-SAN-Body-SHA256` 与 `blob_hash` 关系 |
| Blob 路由绑定与写入前置校验 | 推荐 `GET/HEAD /v1/resources/:id/candidates/:cid/blob`；写入强制校验 `:id` 复算与本节点 HRW 归属 | 消除裸 `:hash` 绕过 Namespace scope 与 Tombstone 的漏洞；非 Owner 写入拒绝响应 |
| 请求 PoP、CORS 与统一错误码 | 绑定 `network_id`、用途、`target_node_id`、规范化 URI、方法、query、Range、正文摘要、时间窗与 nonce；**`GET`/`HEAD` 只读不写 `nonce_replay_window`，仅 `POST`/管理接口持久化防重放** | 跨节点防转用向量、`/v1/*` 浏览器预检白名单与 Expose Header、完整错误码 HTTP 状态与客户端重试动作表 |
| 目录续期与发现 | D-21，区分放置 Epoch 与签发序号 | 续期、前一放置引用、当前授权、未命中与不可达 |
| 授权与治理 | 分离请求 PoP 和提交签名 | 保存回执、当前授权修复、撤销快照与 Tombstone 防回退 |
| 中心失联停写界限 | 离线 GET 在有效证明窗口内降级；写入确认失联后 fail-closed | 刷新失败信号、最大探测间隔、最后成功刷新允许时长与恢复条件 |
| 凭证 TTL 与撤销边界 | 读 ≤24h、普通写 ≤2h、管理 ≤15m（候选值） | 组合 scope 取最严规则、撤销快照版本/防回退/最大陈旧时间与获取失败策略 |
| 资格与补偿 | D-09、D-12、D-14 | 引导、资格来源与时效、0/1/2 个目标、部分成功和幂等重试向量 |
| 入网与资料 | D-07、D-18 | 单 Key 格式、设备登记与撤销挑战、满席管理、资料字段限制和所有者权限 |

### P3 门禁（单节点存储、配额与性能实测）

| 议题 | 默认方向 | 实测验证项 |
|---|---|---|
| Free CPU / 内存与 DO 配额预算 | 1 MiB 默认上限（`identity`），超限 413；比较 Worker 和 DO 计算分工 | 实测 64/256/512 KiB、1 MiB、1 MiB+1B 的完整验签 + Hash + 元数据校验 + DO `transactionSync()` 的 CPU、wall time、DO GB-s 与 1102 错误率 |
| 实际数据库容量 | D-20 | 测量页、索引、回收复用，确定停止写入阈值与保留空间，验证满载重复确认 |
| 事务与后台调度 | 单 DO 原子提交、单 Alarm 调度 | 同 Hash 并发、跨日、最后一份淘汰、回填抑制、失败恢复和用量展示 |
| P3.5 真实客户端 | 两个独立环境完成上传与复用 | 同类型同键命中、不同键隔离、调用方选择文件，记录误命中与未命中 |

### P4 / P5 / P6 门禁（控制面、复制修复与身份治理）

| 议题 | 默认方向 | 冻结 / 验证项 |
|---|---|---|
| 信任链与互调 | 离线 Root、在线短期证书、独立账户种子 | 轮换、CLI、不同路由类型与 1042 实测 |
| Node 首次两阶段绑定与 Endpoint 安全 | `OWNER_SETUP_TOKEN` 走 `UNBOUND → BINDING_PENDING → BOUND`；`JOINING` 双向挑战 → `ACTIVE` | 部分失败重试与 `BOUND` 后永久禁用验证、生产子域与贡献者双唯一、最低贡献探测、独立控制权复验、SSRF/私网拦截、心跳与成员状态滞回阈值 |
| 容量与修复 | 清理不足才返回 507，持续满载切 READ_ONLY | 单节点可读写、有限补偿、签名验真、并发去重 与淘汰抑制 |
| 退出重入、快照分发与容量模型 | 单设备撤销，普通轮换保留设备，泄漏时推进 `auth_epoch` 撤销全部设备 | 新登记不继承旧权限和文件、NetworkGrant 宽限与退出、派生 Owner grant 失效验证、撤销快照与 Tombstone 静态 CDN 分发及最大生效延迟、控制面 70% 容量红线 |

### P8/P9 正式开放门禁及试点后的 P7、P10

| 议题 | 默认方向 | 冻结 / 验证项 |
|---|---|---|
| 可选缓存优化（P7） | 根据试点数据决定是否启动 | 比较命中率、淘汰量和成本，验证不改变资源身份和授权 |
| 一键部署与老用户桥接（P8） | `deploy/node-bootstrap` 自包含，`personal` 仅需旧 KV/DO；MVP 共享节点使用 `SharedNodeObject` 免绑卡零外部资源配置 | 独立账号默认安装与 opt-in 原地启用 `SharedNodeObject` 的 E2E、保留 Worker name/bindings/`SyncObject` 校验脚本 |
| Signed Release 与 Hook 自升级（P9） | 显式 opt-in，一次性配置 `DEPLOY_HOOK_URL`；Build 阶段直接校验静态 CDN 上的 Offline Root 签名 `release-channel-stable.json`（取消反查运行中 Node）；递增 `release_sequence` | 签名清单校验、限流防重、并发构建互斥、新 Runtime 回执确认、`personal` 手工恢复 |
| 第二批 Namespace 与 Go/Docker（P10） | OCR、规则、字幕翻译及隔离 SQLite | 跨语言一致性、独立入网审核、签名镜像与停机回滚 |
