# 架构决策台账（ADR / 冻结门禁）

本文件管理 `kiss-worker` 向共享结果网络演进过程中的**已拍板决策**与**按阶段分门禁的待冻结项**。\
AI 开发代理在启动某一阶段任务前，只需关注**“已拍板决策”**以及**当前阶段对应的门禁表格**；不得越权替维护者决定标注为“待拍板”的事项，也不得被后续阶段的待定项阻塞当前开发。

---

## 一、已拍板决策（生效中）

| 编号 | 议题 | 已拍板结论 | 生效阶段 | 详细依据 |
|---|---|---|---|---|
| D-01 | 部署形态与旧同步兼容 | 普通用户单 Worker 同时承载个人同步（默认 `personal`）与可选共享节点；绝不破坏 `/sync`、`/rules`、`KV`、`SYNC_OBJECT`、`AUTH_VALUE` | 全阶段 | 总纲 §0、§2、§3 |
| D-02 | Git 分支与发布模型 | `dev` 为日常开发集成分支，`master` 仅通过审核 PR 发布与打签发 Tag；正式生产部署仅绑定 `master` | P0+ | 总纲 §12.1.1 |
| D-03 | Monorepo 包管理器 | **P0 维持现有 `npm` + `package-lock.json`**；**P1 一次性切换到 `pnpm`（`pnpm-workspace.yaml`）**，同步更新 CI、根目录脚本与构建配置，避免双 lockfile 长期并存 | P1 | 总纲 §4、§16.1 |
| D-04 | 编程语言策略 | 新共享模块（`apps/control-plane`、`apps/node/src/{artifact,identity,quota,replication,admin}`、`packages/*`）全面采用严格 TypeScript；旧 `legacy-sync` 待 Golden Tests 锁定后再渐进迁移；Go/Docker 保留 Go | P1+ | 总纲 §13.15 |
| D-05 | 首个试点 Namespace 与 MVP 边界 | 首个试点为**公开视频语音转写字幕（`speech.transcript/v1`）**；**MVP 只共享完整视频转写**（不支持局部区间分段拼接）；单 Blob 默认上限 1 MiB（`identity`），超限由客户端仅存本地 | P2+ | 总纲 §6.3、§7.3 |
| D-06 | 初期访问控制模式 | `SHARED_NETWORK_ACCESS_MODE = key_required`；初期全部 Shared 读/写/列表/Blob 下载均须有效 Device Capability + PoP，**不支持匿名读**；`AUTH_VALUE` 与新身份永不互通 | P2/P3/P6 | 总纲 §13.13 |
| D-07 | Contributor 身份与设备上限 | `contributor_id` 注册生成且永久稳定，支持 Key 轮换不改 ID；最多 10 个 `ACTIVE` Device Identity（非物理设备数保证）；丢失/泄漏恢复默认撤销全部现有设备并推进 `auth_epoch` | P6 | 总纲 §13.4、§13.5、§13.11 |
| D-08 | Node 私钥存储方式 | 首次启用共享节点时由 Worker 自动生成 Ed25519 密钥对并存入节点 D1（接受“持有 D1 读写权限即等同于控制该节点身份”的信任模型，支持密钥轮换）；`OWNER_SETUP_TOKEN` 由 D1 持久化状态单次消费并永久禁用校验 | P3/P4 | 总纲 §13.4 |
| D-09 | 双副本放置与故障域语义 | HRW 按 `resource_id` 在签名能力组的 `ACTIVE` 节点中选 Top 2；**MVP 双副本仅要求 2 个不同的 `node_id`**（不强制不同 `contributor_id`），文档明确说明不保证跨物理/跨云账号容灾；不足 2 节点返回 `503 INSUFFICIENT_REPLICAS` | P2/P4/P5 | 总纲 §9.1 |
| D-10 | 成本与计费安全边界 | 默认 `Free Safe Mode`（512 MiB 存储 / 1 MiB 单对象 / 32 MiB 日上传等）；R2 为独立计费产品，不宣称软件配额等于 Cloudflare 账户级硬零账单；节点用量由所有者直连本节点查询，不经中心聚合 | P3+ | 总纲 §13.0–§13.3、§13.12 |

---

## 二、按阶段分门禁的待冻结项

### P0 / P1 门禁（基础设施与兼容基线）

| 议题 | 待冻结 / 待验证内容 | 负责产出 |
|---|---|---|
| PR 级测试 CI | 新增仅测试的 PR workflow（`npm test`/`pnpm test`、`build`、`go test -race`、`go vet`），不含部署凭据 | P0 或 P1 早期 |
| Wrangler `compatibility_date` 升级 | 当前 [wrangler.toml](../wrangler.toml) 为 `2023-07-28`；评估升级到支持 WebCrypto Ed25519 与 `crypto.DigestStream` 的日期，并跑完 Legacy 回归 | P1 / P2 前 |
| `NODE_PROFILE` 与绑定缺省 | 统一 `NODE_PROFILE`（`personal` / `hybrid` / `shared`，默认 `personal`）与 `SHARED_NODE_ENABLED` 的映射关系；确认缺失共享 D1/R2 绑定时 Worker 可正常启动服务 `/sync` | P1 / P3 |

### P2 门禁（Shared Core 协议冻结，进入 P3 前必须落盘到 `docs/protocol.md` 与 `docs/api.md`）

| 议题 | 默认方向 | 必须冻结的细节与 fixtures |
|---|---|---|
| `speech.transcript/v1` 规范 | 仅公开视频完整转写；结构保留 `platform` 字段，首批优先 YouTube 样例 | 公开字段白名单、平台/视频 ID/音轨/媒体版本规范化、时间单位、完整覆盖判定阈值、下载端归属与完整性校验步骤 |
| 不可变 ID 与编码绑定 | JCS（RFC 8785）+ 域分离 + 长度 framing；MVP 优先 `identity` | `resource_id`/`candidate_id`/`submission_id` 精确算法；`storage_encoding`、MIME、`candidate_schema_version` 绑定进不可变结构的方式 |
| 请求 PoP 与 CORS 契约 | 绑定 `network_id`、用途、`target_node_id`、规范化 URI、方法、query、Range、正文摘要、时间窗与 nonce | 跨节点防转用向量、默认端口/转义路径/query 排序规则、`/v1/*` 浏览器预检白名单与 Expose Header |
| 稳定目录续期与历史交接 | 分离放置 Epoch 与签发序号；有界历史回查（不引入中心资源索引） | 目录快照结构、有效期与时钟容差、单调性校验、历史窗口/快照数/请求数上限、部分命中（新 Owner 有 Y 但旧 Owner 有 X）的列表完整性表达与回执格式 |
| 历史数据授权与事件合并 | HTTP PoP 与 Submission 内容签名分离；状态按授权事件投影，不用 `updated_at` LWW | Submission 接纳证据格式与历史有效期判定、治理下架/恢复事件结构、Tombstone 防复活规则 |
| 中心失联停写界限 | 离线 GET 在有效证明窗口内降级；写入确认失联后 fail-closed | 刷新失败信号、最大探测间隔、最后成功刷新允许时长与恢复条件 |
| 凭证 TTL 与撤销边界 | 读 ≤24h、普通写 ≤2h、管理 ≤15m（候选值） | 组合 scope 取最严规则、撤销快照版本/防回退/最大陈旧时间与获取失败策略 |

### P3 门禁（单节点存储、配额与性能实测）

| 议题 | 默认方向 | 实测验证项 |
|---|---|---|
| Free CPU / 内存与 1 MiB 接纳上限 | 1 MiB 默认上限（`identity`），超限 413 | 实测 64/256/512 KiB、1 MiB、1 MiB+1B 的完整验签 + Hash + Schema 校验路径 CPU、wall time、子请求数与 1102 错误率 |
| gzip 压缩能力（可选） | MVP 不默认开启；客户端压缩、节点存压缩字节、接收时有界解压校验 | 压缩字节 ≤1 MiB 与解压输出 ≤1 MiB 双上限、压缩比阈值、HTTP 表示与 Hash 绑定、Free CPU 压测通过后才开放 |
| QuotaGuard 恢复与读预算写放大 | 永久库存独立于周期预算；MVP 先用逐操作原子预约，必要时启用持久预扣小块 | 跨月/崩溃点/PUT 未知状态恢复、同 Hash 并发、零行 SQL 行为、GC 与新引用竞争、D1 行写入量实测 |

### P4 / P5 / P6 门禁（控制面、复制修复与身份治理）

| 议题 | 默认方向 | 冻结 / 验证项 |
|---|---|---|
| 官方信任根与冷启动种子节点 | 内置官方 `network_id` 与 Root 公钥；初期由官方提供至少 2–3 个种子 `ACTIVE` 节点满足双副本门槛 | 正式控制面域名、生产公钥、Keyring 轮换窗口、种子节点预算策略、MVP 准入容量红线 |
| Node 首次准入与 Endpoint 安全 | `JOINING` 双向控制权挑战 → 签发 Node Admission Certificate → `ACTIVE` | 托管域名范围、SSRF/重定向/私网拦截策略、心跳周期与 `ACTIVE/SUSPECT/READ_ONLY/DEAD` 滞回阈值 |
| 满载暂停与修复协调 | 本地即时拒写（507），中心签名切 `READ_ONLY`；`repair_jobs` 持久租约 + 版本 CAS | 满载水位与恢复冷却、租约时长/续期/退避参数、本地清理抑制回填、跨 isolate 与重启验收 |
| 身份恢复与控制面容量模型 | 正常轮换保留设备；B/C 恢复撤销全部设备并推进 `auth_epoch` | 派生 Owner grant 失效验证、按活跃设备与读写比例建模的续签/心跳预算、超免费额度迁移红线 |

### P7 / P8 / P9 / P10 门禁（评分、一键部署、自升级与多后端）

| 议题 | 默认方向 | 冻结 / 验证项 |
|---|---|---|
| 评分与投票治理（P7） | MVP 节点本地保守算分；官方签发规则与有限权威快照 | 投票授权去重、同版本摘要分叉处理、Soft Tombstone 保留期与退出网络数据告知 |
| 一键部署与老用户桥接（P8） | `deploy/node-bootstrap` 自包含，`personal` 仅需旧 KV/DO；老用户先手工桥接 | 独立账号默认安装与 opt-in 后原地增补 D1/R2 的 E2E、保留 Worker name/bindings/DO 校验脚本 |
| Signed Release 与 Hook 自升级（P9） | 用户显式 opt-in；确切签名部署指令 + 递增 `deployment_sequence` | 构建目标传递接口、并发构建互斥、运行回执确认、`personal` 可选持久化方案与手工恢复 |
| 第二批 Namespace 与 Docker v2（P10） | 协议冻结后推进 OCR/规则/字幕翻译与 Go Node 适配 | 跨语言 fixtures 一致性、SQLite/FS Adapter、分块上传（如需） |
