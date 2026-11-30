# KISS Worker × Shared Artifact Network — 总体架构与 AI 开发实施指南

> **版本**：v3.2.3 开发启动审查稿（保留文件名）\
> **整理日期**：2026-11-30（v3.2 原稿：2026-10-11；v3.2.2：2026-10-23）\
> **代码仓库**：[`fishjar/kiss-worker`](https://github.com/fishjar/kiss-worker)  
> **仓库形式**：单一公开 GitHub Monorepo  
> **部署决策**：普通用户一个 `kiss-worker`，同时承载既有个人同步和可选的 Shared Artifact Node；官方另行部署 Control Plane  
> **文档用途**：供维护者审查和后续分阶段实施。执行依据为本仓库当前总纲、任务引用的契约和获准决策；旧稿仅供追溯。有依赖条件仅见于未入库旧稿时，先将必要条款补入相应契约。当前任务限文档。\
> **更新说明（v3.2）**：在 v3.1 免费预算和贡献者 10 台客户端限制上，正式确定 Contributor Key 可轮换且 ID 不变、严格隔离旧 `AUTH_VALUE`、官方控制面公钥锚定、`dev` 开发/`master` 发布、新模块 TypeScript、Namespace 双版本演进、持凭据访问共享网络、所有者直连本地节点统计，以及中心化资源预算与扩容路线。
> **上游设计基础**：用户提供的 `shared_artifact_network_architecture_v2(1).md`。本文保留其 Namespace / Resource / Candidate / Blob / Submission、HRW、双副本、D1/R2/KV、签名发布等总体思路，并结合当前 `kiss-worker` 源码修订实施方案。
> **修订记录**：v3.2.1 统一匿名读、放置、凭证期限，补齐交接/授权/预算恢复/升级约束；v3.2.2 对外部审查的 15 项意见逐条复核，结论见 §19.4，采纳有效风险并纠正过时平台判断与不安全替代方案。§18 中待冻结的参数与方案仍需协议评审，不能将本稿当作已验证的线协议。

v3.2.3 确认首个试点为**公开视频的语音转写字幕**，补齐旧数据大小边界、目录续期和平台费用控制。接手任务从[开发启动页](development-start.md)进入，旧协议的实际输入输出见[兼容契约](legacy-sync-contract.md)。§19.1–§19.4 保留历史核查日期。

---

## 0. 给 AI 开发代理的首要指令（必读）

本文记录架构意图和阶段验收标准。实现范围以当次任务为准。仓库工作约定见 [AGENTS.md](../AGENTS.md)。

1. **先审查真实仓库，再修改。** 后续开发以 `dev` 为基线，发布以 `master` 为基线；先检查已有分支和未提交改动，再比对当前 `master`、`wrangler.toml`、`src/index.js`、`main.go`、测试、README、工作流。已有 `dev` 不得重建或重置；源码已发生变化时，以事实为准并在 PR 中解释偏差。
2. **绝不破坏既有个人同步。** `POST /sync`、`GET /rules?psk=...` 的路径、认证算法、返回结构、同步冲突语义、KV→DO 懒迁移须保持兼容。
3. **不得删除、改名或重建既有生产存储。** 禁止擅自更改 `Worker name = kiss-worker`、`KV` binding、`SYNC_OBJECT` binding、`SyncObject` 类名或其 SQLite-backed DO 生命周期配置；禁止删除旧 KV 和旧 DO。
4. **任何共享公开写入必须显式 opt-in，且 Free Safe Mode 为默认。** 不能把已有个人同步部署自动加入志愿网络；不能自动发布用户设置、生词本、私人规则、API 配置或任何 `/sync` 中的不透明内容。
5. **一个用户 Worker ≠ Control Plane。** Control Plane 由项目运营方部署，用户仅部署可同时运行个人同步与共享节点的 Node Application。
6. **遵循阶段化开发。** 每阶段可独立运行、测试、回滚；不允许一次 PR 同时完成项目重命名、协议更换、数据库迁移及自动升级等所有事情。
7. **不得臆造 Cloudflare 能力。** 涉及新 API、免费额度、Builds、Secrets、DO 生命周期、D1 migration 时，对照官方文档、锁定 Wrangler 版本并进行真实隔离测试。
8. **不在代码仓库或日志暴露密钥。** `AUTH_VALUE`、`DEPLOY_HOOK_URL`、签名私钥、Tokens 只能通过相应 Secret/受控密钥设施管理。
9. **每个阶段必须有可重复的测试和明确验收**，包括升级后的旧客户端回归验证。
10. **云端计费安全不得空口保证。** 所有用户实例默认限制共享存储、读写与升级频率；R2 是独立计费产品，不能宣称软件配额提供 Cloudflare 帐户级硬性零账单。
11. **贡献者与设备身份必须分离。** 贡献者长期公私钥与节点 Node Identity、最多十台 Device Identity 分属不同信任域；不允许十台设备共用长期私钥。
12. **遇到设计空白先给出提案及最小可测实现。** 不把“建议”“可选项”擅自升级成已经确认的最终协议。
13. **Git 工作流**：AI 只在 `dev` 或从它切出的 `feature/*` 上开发；`master` 仅通过审核 PR 合并发布，签名 Release 只能引用 `master` 的 release tag。
14. **身份完全分区**：Legacy `AUTH_VALUE` 不得作为 Contributor/Node/Device/Network Access Token；正常 Contributor Key 轮换不得改变贡献者 ID 或设备绑定。疑似泄漏/Recovery 按 §13.11 撤销设备并重新授权，不是重置身份或突破十个 ACTIVE Identity 上限。
15. **官方网络强信任**：生产客户端/Node 内置官方信任根与 `network_id`；仅 HTTPS 或域名一致不足以证明 Control Plane 身份；签名目录、签名身份凭证都必须验真。
16. **初期 Shared API 默认闭锁**：所有 Artifact 的读、列举、HEAD、写以及 Blob 下载均要求有效网络授权；Legacy `/sync` `/rules` 保持自身鉴权，不误用新凭据。
17. **统计不经过中心聚合**：节点所有者在 KISS Translator 里直连自己的 Node 查询用量估算与预算余额；认证使用带设备绑定的所有者授权，不把长期私钥送给 Node。
18. **Namespace 可增量演进**：新增版本和废弃旧版本通过版本化策略和向后兼容窗口完成；禁止悄然改 canonicalization 并复用相同 namespace ID。
19. **中心服务轻量优先**：读写 Blob/资源、普通排名、本地额度和本地用量统计不走 Control Plane；心跳与凭证续签需降频、抖动、缓存和限流。
20. **新模块 TypeScript 优先**，旧 JS 在 Golden Tests 锁定前不得为迁移 TS 改变对外行为；Go/Docker 原协议不受影响。

### 决策级别

本稿中的 **MUST** 是设计必须满足的安全/兼容条件；标为“候选方案 / SHOULD”的机制及数值仍待评审。P0 可在获得任务授权后独立启动。§18 的每项选择只阻塞依赖它的阶段或能力，例如 Hook 的并发控制留到 P9；某阶段进入实现前，由维护者确认对应的协议或验收条件。

- **已决定 / MUST**：部署数量、旧协议兼容、存储隔离、默认关闭共享、Free Safe Mode 默认开启、一个 Resource 多 Candidate、Resource 级 HRW、不可变 Blob、Hook 本地 Secret、Contributor 身份独立于 Node/Device、每个 Contributor 最多 10 个 ACTIVE Device；Contributor ID 在 Key 轮换后稳定；生产官方信任根固定；`dev` 开发/`master` 发布；初期所有 Shared Artifact API 持 Key 才可用；Node 所有者可授权查询本机用量；Namespace ID/Schema 版本化。
- **建议 / SHOULD**：具体目录命名、路由框架、签名算法、MVP 分期、轻量评分和节点信誉。
- **待验证 / VERIFY**：现有用户资源绑定补充流程、正式部署的 DO/Secrets 保留、安装模板与自动 Release 下载联动、Cloudflare 免费额度下实际资源消耗、严格预算记账的并发正确性与额外写放大。
- **后期 / LATER**：Docker 完整节点协议、Nostr/Blossom 存储适配、分块上传、复杂信誉系统、自动 GC、大规模后台再平衡。

---

## 1. 项目目标与范围

### 1.1 总体目标

将已有 `kiss-worker` 从 **KISS Translator 私人同步服务**演进为：

- **私人数据同步服务**：保持对现有 KISS Translator 客户端完全兼容；
- **通用共享结果网络的志愿节点**：由用户主动启用，贡献一定限额的 Cloudflare 存储与请求资源；
- **统一开放协议**：支持音视频字幕、OCR、文本翻译、字幕翻译、网站双语规则和其他可再生成的 AI 派生结果；
- **单仓库开源**：所有项目源码、协议、客户端 SDK、官方 Control Plane 和部署模板在同一 GitHub 仓库；
- **低运营成本**：官方主要承担控制面；共享 Blob 分散到志愿节点，不声称无限免费或绝对零成本。

### 1.2 非目标

- 不做通用网盘、隐私文件托管或永久归档。
- 不做强一致 BFT 网络、区块链或全量数据恢复扫描。
- 不以“模型名可信”作为内容正确性证明。
- 不让私人同步数据默认成为公共共享结果。
- 不在首版实现多个后端的完全等价能力；Go/Docker 暂保留旧同步兼容，分布式节点能力后续单独移植。

---

## 2. `kiss-worker` 基线与验证范围

> 2026-11-30 通过远端引用确认，默认分支 `master` 和 `dev` 同指 `7f6efdec4d97e1d6ed816db5f7d58cd8a65de9c0`。本地文档分支 `feat/pre-docs` 的 HEAD 是 `976155e`，本次以其工作区中的 v3.2.2 为修订起点。运行时代码与上述开发基线一致。当前可部署功能为个人同步；Shared Node、Control Plane、Bootstrap 均属规划。云端资源与既有用户部署须在隔离环境另验。

| 项目 | 当前事实 | v3 对策 |
|---|---|---|
| 仓库 | `fishjar/kiss-worker`；本次文档工作分支为 `feat/pre-docs`，上轮检查已有 `dev` | **保留 `master` 供发布和安装；检查并复用已有 `dev`，严禁把开发预览绑定到老用户生产部署** |
| Cloudflare 主入口 | `src/index.js` | 逐步转为兼容路由入口，避免一次性移动导致旧部署中断 |
| Wrangler | 根目录 `wrangler.toml`，`name = "kiss-worker"` | 保护现有 Worker 名称及绑定标识 |
| 原有存储 | `KV` + `SYNC_OBJECT`（`SyncObject`，SQLite-backed DO） | 完整保留；只新增独立共享存储资源 |
| 个人接口 | `POST /sync`、`GET /rules?psk=...` | 原样兼容，建立 Golden Tests |
| 认证 | `AUTH_VALUE` Worker Secret，按原固定 salt 做 SHA-256 派生 | 不改客户端密码算法及盐值 |
| 冲突策略 | 按 `updateAt` 比较，远端 `>=` 时保留远端 | 原样兼容，不替换为通用 Artifact 版本控制 |
| 旧数据 | DO 首次访问从 KV 懒迁移 | 不删除 KV、不做未经验证的大迁移 |
| Docker | Go/Gin 实现，文件存储及原始同步协议兼容 | 保留旧同步；第二阶段做新共享协议适配 |
| 自动部署 | README 已有 Deploy Button、Git 导入、Actions、CLI | 迁移需兼容这些入口，并避免相互覆盖 |

现有 `.github/workflows/worker.yaml` 在 `master` push 及手工/外部 dispatch 时运行，凭据存在即执行 `wrangler deploy`；它尚不是 §12 设想的签名 Release 链。后续须验证 dispatch 的分支限制和唯一生产部署入口，不能把目标架构当成既有保障。

两个现有工作流都没有 `pull_request` 触发器。`docker.yml` 在 `master` push 时测试并发布双架构镜像。若要将自动检查作为合入 `dev` 的条件，需单独交付并验证仅测试的 PR 流程，发布凭据留在发布任务。启动期可按 §16.1 在本地取得证据。

### 2.1 现有协议必须冻结的细节

- `/sync` 请求/成功响应：`{ key: string, value: string, updateAt: number }`；`value` 是**不透明字符串**，可包含加密 envelope。
- 认证摘要盐：`KISS-Translator-SYNC` 和 `KISS-Translator-SHARE`；拼接顺序不得变。
- `/rules` 保留 `?psk=` 形式以兼容老分享链接（同时承认 query token 的隐私风险，严禁记录完整查询串）。
- 旧 KV 分享 key `kiss-rules-share.json` 不得改名。
- `updateAt=0`、旧秒时间戳转毫秒、相同时间戳远端胜出、空字符串 `value`、并发乱序写都必须保持。
- `SyncObject` 继续按**原业务 key**稳定定位；不能把所有数据迁入一个新的全局 DO。
- 已有 `test/worker.test.js` 需要保留并扩充，不得为了方便重构删除。

当前 Worker 将完整业务记录写入 SQLite-backed DO 的单个 `record` 键。旧 KV 单值最大 25 MiB，而官方列出的 SQLite-backed DO 键值合计上限为 8 MB，序列化记录还有开销。历史记录可能可以从 KV 读取，却无法落入 DO。P0 用合成数据覆盖较大记录的首次迁移、失败后 KV 原值与重试；遇到不兼容时单列修复或导出方案。切回仅支持 KV 的版本前，还需处理 DO 中已更新而未回写 KV 的数据。详见[兼容契约](legacy-sync-contract.md)、[KV 限制](https://developers.cloudflare.com/kv/platform/limits/)和 [DO 限制](https://developers.cloudflare.com/durable-objects/platform/limits/)。

### 2.2 安全边界的真实含义

**一个 Worker 内的 `legacy-sync` 与 `shared-node` 是逻辑隔离，不是 Cloudflare 账户级或 Worker Secret 级的强隔离。** 同一 Worker 代码理论上可访问其全部 bindings。即使共享功能默认关闭，未来自动部署的官方新代码依然可能访问 `AUTH_VALUE` 和个人 DO。必须在用户文档中明确这一信任模型；对私人数据隔离有严格要求的用户，可选择**独立 Worker** 部署作为高级选项，而不是承诺绝对隔离。

---

## 3. 最终部署形态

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
                         KV + SyncObject                D1 + R2
                         private / backward compatible  public / opt-in
```

**普通用户的部署数量：1 个 Worker**。官方 Control Plane 不要求用户安装。用户共享功能关闭时仍应完整提供个人同步服务。即使 Shared API 已启用，只有持有正式 Network Access Credential 的客户端可进行 Shared 读写；该规则不影响旧同步鉴权。

### 3.1 三种运行档案（配置与实际能力分离）

| 档案 | 私人同步 | 共享节点 | 适用人群 |
|---|---|---|---|
| `personal`（默认） | 开 | 关 | 原有/保守用户 |
| `hybrid`（推荐 opt-in） | 开 | 开 | 愿意共享 Cloudflare 资源的 KISS 用户 |
| `shared`（高级） | 关 | 开 | 独立志愿者或第三方项目 |

**默认值必须由源代码和部署配置双重保证为 `personal`。** 空值、未配置、旧版本的环境均不得默认为 `hybrid`。

`shared` 档案是高级部署选项；不要求老用户升级时删除私人存储绑定。逻辑上关闭私人路由，不代表历史私人数据可被清空。

### 3.2 启用 Shared Node 的状态机

```text
DISABLED (默认)
  ↓ 用户明确同意 + 配置配额
PROVISIONING (验证 D1/R2/节点密钥/健康)
  ↓ 完成节点注册
JOINING
  ↓ Control Plane 验证
ACTIVE
  ↓ 临时失联
SUSPECT → ACTIVE 或 DEAD

ACTIVE ⇄ READ_ONLY（持续满载/暂停新放置，中心签名确认）
任意阶段可进入 PAUSED / DISABLED；禁用共享不应影响 /sync。
```

**不能仅以某个控制台变量变化就自动声明 ACTIVE**：必须验证实际数据绑定、存储可用性、协议版本、写入策略及容量上限。

---

## 4. 仓库组织与迁移策略

推荐逐步演进为以下 Monorepo，而非立即删除旧根目录：

```text
kiss-worker/
├── src/
│   └── index.js                 # 原入口兼容桥（过渡期必须保留）
├── wrangler.toml                # 原地升级入口，保留 name/bindings
├── package.json                # 维护现有 npm deploy/build 接口
├── apps/
│   ├── node/
│   │   ├── src/
│   │   │   ├── entry.ts
│   │   │   ├── legacy-sync/     # 从现有 src/index.js 提取，旧协议不变
│   │   │   ├── artifact/
│   │   │   ├── identity/
│   │   │   ├── replication/
│   │   │   └── admin/
│   │   ├── migrations/          # 新共享 D1 的 SQL migrations
│   │   └── tests/
│   └── control-plane/
│       ├── src/
│       ├── migrations/
│       ├── wrangler.toml
│       └── tests/
├── packages/
│   ├── protocol/                # 线协议、错误码、规范化
│   ├── placement/               # HRW、membership 测试向量
│   ├── crypto/                  # Hash/Signature 标准对象
│   ├── schemas/                 # 公共校验
│   ├── namespaces/              # Namespace Policy 注册表
│   └── client-sdk/
├── deploy/
│   └── node-bootstrap/          # 新用户 one-click 的可独立发布子目录
│       ├── package.json        # 独立依赖、固定 lockfile
│       ├── wrangler.toml        # 用户可保留的 bindings 配置
│       └── scripts/            # 官方签名发布物的下载/校验
├── legacy/
│   └── docker-go/              # Go 后端迁移入此处（晚于 Cloudflare 稳定版）
├── docs/
├── tests/
├── .github/workflows/
├── pnpm-workspace.yaml
└── README.md
```

### 4.1 两类安装入口必须明确区分

**A. 已有用户：原地升级路径（最高优先级）**

- 保持现有 Worker 名称、URL、`KV` namespace、`SYNC_OBJECT` DO、`AUTH_VALUE`。
- 先升级部署代码，再新增 `ARTIFACT_DB`、`ARTIFACT_BLOBS` 绑定。
- 如果某个现有用户 Fork 仍停在旧构建脚本，仅触发 Deploy Hook 只会重建旧代码；**必须先完成一次手工/向导式 Bootstrap 迁移**，以后才可自动拉取官方发布物。
- 不能使用 Deploy Button 在已有账户创建一个“同名不同资源的新 Worker”来代替原地升级。

**B. 新用户：Deploy Button → 自包含 node-bootstrap 子目录**

- Deploy Button 指向公开仓库中的独立子目录，只复制该子目录的可部署内容。
- 子目录不得依赖 `../../packages` 或 `workspace:*`。
- 默认 `personal` 安装仅要求既有 `KV`、SQLite-backed `SYNC_OBJECT` 与 `AUTH_VALUE`，不得把开通 R2 订阅或创建共享 D1/R2 作为私人同步前提；共享 bindings 缺失时兼容入口仍可加载并工作。
- 用户显式启用共享后，再通过独立向导 provision/绑定共享 D1/R2；保留原 Worker 身份。Deploy Button、后续增补绑定及 DO 生命周期的实际可用性均待隔离 E2E 验证，不假定平台会自动完成全部步骤。
- **平台事实与产品选择分开**：Cloudflare 官方说明 Wrangler 自 4.45.0 起支持 KV/D1/R2 自动资源创建，无资源 ID 的 draft binding 可在部署时 provision；Deploy Button 也会按配置创建所需资源。当前仓库锁定 4.118.0，不能宣称“D1 必须预填 database_id，因此按钮绝不支持 D1/R2”。默认不创建共享资源是避免未 opt-in 就开通共享依赖的产品决定。实际账户权限、R2 订阅、配置占位值、绑定保留和非交互构建仍须实测；自动创建资源不等于自动完成 D1 schema migration。依据：[自动资源创建公告](https://developers.cloudflare.com/changelog/post/2025-10-24-automatic-resource-provisioning/)、[Deploy Button](https://developers.cloudflare.com/workers/platform/deploy-buttons/)。
- 新用户填 `AUTH_VALUE` Secret，默认 profile=`personal`。
- Node Runtime 实际业务代码通过签名 Release 发布，确保新用户 clone 不随官方同步也能升级。

**该双入口只是在同一仓库内保留兼容路径，不是双仓库，也不要求用户部署两个 Worker。**

### 4.2 禁止误迁移既有 DO

- 当前 Wrangler 的 `[exports.SyncObject]` 配置属既有持久状态。**保留 `SyncObject` 导出名及 SQLite 存储声明**。
- 官方支持的 `exports` 与旧 `migrations` 不能混用，已经改为 `exports` 的部署不可随意回退到旧迁移声明。
- 若调整目录导致导出路径变更，必须确认 Wrangler 在新 bundle 中仍解析同名类，且绑定目标的 DO namespace 不变。
- 不能通过“新建一个 `SyncObjectV2` 并把旧绑定指过去”冒充无损升级。

---

## 5. 路由、认证与私人数据隔离

| 路由 | 受众 | 鉴权 | 存储 |
|---|---|---|---|
| `POST /sync` | 旧 KISS 客户端 | 原 `AUTH_VALUE` 派生 Bearer | `SyncObject` + 旧 KV 回退 |
| `GET /rules?psk=` | 旧规则分享 | 原 Share PSK | `SyncObject` + 旧 KV 回退 |
| `GET /v1/health`, `/v1/info` | 节点发现 | 最小只读公开（脱敏） | Node 状态 |
| `GET /v1/resources/:id` | 已授权设备 | Official Capability + Device PoP | 共享 D1/R2 |
| `GET /v1/resources/:id/candidates` | 已授权设备 | Official Capability + Device PoP | 共享 D1 |
| `GET /v1/resources/:id/candidates/:cid` | 指定结果 | Official Capability + Device PoP | 共享 D1/R2 |
| `GET/HEAD /v1/blobs/:hash`（待冻结） | 已授权设备 | Official Capability + Device PoP + Resource 引用范围 | 共享 D1/R2 |
| `POST /v1/resources/:id/candidates` | 贡献者 | Official Capability + Device PoP + Submission 内容签名 | 共享 D1/R2 |
| `POST /v1/internal/replicate` | 节点 | 官方 Node Certificate + 请求签名 + epoch + 数据授权证据 | 共享 D1/R2 |
| `POST /v1/internal/repair` | 节点 | 官方 Node Certificate + 请求签名 + epoch + 数据授权证据 | 共享 D1/R2 |
| `POST /v1/node/admin/*` | 节点拥有者 | 绑定本节点的 Owner 授权 + Device PoP + 管理 scope/撤销检查 | Node 设置 |

### 5.1 Router 约束

- 路由顺序明确，`legacy` 路由不能落入通用 `artifact` 中间件。
- `AUTH_VALUE` 不得作为公共贡献者的 Capability 或 Node-to-Node 身份。
- 缺失 `AUTH_VALUE` 时，Legacy 路由继续 **fail closed**；新的公共路由不应误用它做所有请求的全局鉴权。
- `personal` 下所有共享数据读写、Node 注册、Repair 都关闭；对相应 API 返回清晰的禁用/未就绪错误。最小健康响应不访问共享存储。
- Shared 节点的任意错误不应改写或清空 Legacy DO/KV 记录。
- `/rules?psk=` 保留旧兼容，但不记录完整 URL；新 API 不把 Token 放入 query。
- 私人接口的目标缓存策略为 `Cache-Control: no-store`。当前两套实现未显式设置该响应头；P0 记录现状，行为变更单独评审和验证。

### 5.2 安全的跨域策略

旧客户端依赖跨站访问，必须保留其既有 CORS 兼容；新增 `/v1/internal/*` 不因旧 CORS 开放而免鉴权。公共浏览器接口按允许的方法、Header、Origins 设计 CORS；`Access-Control-Allow-Origin: *` 不意味着任何写入都有权限。

**源码核对**：现有 `handleOptions()` 已从 `Access-Control-Request-Headers` 回显 `Access-Control-Allow-Headers`，不能仅检查 `corsHeaders` 常量就判定旧客户端一定被拦截。当前入口在 OPTIONS 前检查 `AUTH_VALUE`；新 Shared 路由必须拆分处理，不能把旧全局 Secret 检查照搬到不使用 Legacy 的共享部署。

新 Shared 浏览器 API 的预检规范须在 P2 固定，Legacy 预检行为保持兼容：

- `/v1/` 的合法 OPTIONS 按路径、方法、Origin 和 Header 白名单快速响应，不查 D1/R2、不验 Device 签名，也不索取 Capability；浏览器预检本身不会携带实际请求的这些授权值。预检仅放行浏览器发送请求，实际请求仍必须鉴权；请求量仍消耗 Worker 账户额度。
- 显式允许 `Authorization`、`Content-Type`、`X-SAN-Time`、`X-SAN-Nonce`、`X-SAN-Signature`、`X-SAN-Body-SHA256`，以及最终协议采用的幂等键、条件读取/Range Header。不得用 wildcard 替代显式的 `Authorization` 放行；不把 Legacy 的任意 Header 回显当作新协议白名单。
- 实际成功/错误响应都返回适用的 CORS Header；按需 expose `ETag`、`Retry-After`、`Content-Range` 及最终签名/请求 ID Header，使浏览器可读取重试和验真信息。反射 Origin 或按请求预检条件生成响应时设置相应 `Vary`，防止共享缓存串用权限。
- `/v1/internal/*` 不提供浏览器跨域入口，不能被通用 OPTIONS 分支误开放。Cookie/credentialed CORS 初期不作为网络认证方案；允许的 Origin 不代表可信贡献者，CORS 也不能阻止非浏览器攻击。

Header 名称、允许方法和错误响应须用真实浏览器预检验收；单元测试收到 2xx 不等于浏览器可用。参考：[Access-Control-Allow-Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Headers)。

---

## 6. v2 原有通用数据模型（继续采用）

```text
Namespace
   └── Resource ──(HRW(resource_id))──> Owner B、Owner C
          ├── Candidate A ──> Blob X
          │       ├── Submission User 1
          │       └── Submission User 2
          ├── Candidate B ──> Blob Y
          └── Candidate C ──> Blob Z
```

### 6.1 核心名词

- **Namespace**：某类任务的身份规则、输入规范化、输出 Schema、容量与内容校验、评分与保留策略。
- **Resource**：一个确定的“输入 + 任务定义”，可被多个用户重复求解。
- **Candidate**：同一 Resource 下不可变的一个答案/输出版本。动态评分不属于 Candidate ID。
- **Blob**：实际内容，按 SHA-256 寻址且不可变。
- **Submission**：谁、使用何种模型/客户端提交了一个已有或新的 Candidate。
- **Score Snapshot**：可变排名元数据，具有规则版本和发布时间。

### 6.2 ID 设计需要更严格

旧 v2 的 `SHA256(resource_id || blob_hash || output_schema_version)` 仅为思路草案；v3 应在 `docs/protocol.md` 明确以下规则，禁止各模块自行字符串拼接：

```text
ResourceDescriptor:
  namespace + normalized input + normalized task
  resource_id = SHA256(domain-separated canonical descriptor bytes)

Blob:
  blob_hash = SHA256(exact stored bytes)

Candidate:
  candidate_id = SHA256(domain-separated framing(resource_id, blob_hash, output_schema_version))

Submission:
  submission_id = SHA256(domain-separated framing(candidate_id, producer_id,
                   model_provenance, nonce_or_unique_submission_reference))
```

- Canonical JSON 建议 RFC 8785/JCS；明确 Unicode 处理、默认值、字段规范化和长度 framing。
- **模型名、模型版本、用户 ID**原则上是 Submission/provenance，不进入 Resource ID；但若模型选择本身会改变任务语义，例如“必须使用特定模型作结果”，应由 Namespace 明确定义例外，不得含混。
- **影响问题语义**的语言、tone、glossary、分段结构等进入 Resource；不能把不同源文本或不同网页上下文错误命中同一缓存。
- Submission 与 Candidate 去重分离：多用户同内容可拥有不同 Submission，便于信誉计算，不能因相同内容丢失贡献记录。
- 移除 Score 与 Candidate Identity 的耦合：Score、Status、Vote 可变，不更改 Candidate ID。

### 6.3 初始 Namespace

| Namespace | Resource 关键字段 | Candidate 内容 | 特殊安全关注 |
|---|---|---|---|
| `speech.transcript/v1` | 平台、视频 ID、音轨、语言、分段规范 | 带时间轴字幕 | 时间戳合法、时长覆盖、版权/私密视频 |
| `subtitle.translation/v1` | 源字幕 Hash、源/目标语、风格/术语等 | 对齐字幕 | 原文-译文对齐、segment 数量 |
| `text.translation/v1` | 源文本 Hash、语言、术语、上下文策略 | 文本或 segment JSON | HTML/代码/占位符保留 |
| `image.ocr/v1` | 图片 Hash、语言、布局策略 | 文本与坐标 | bbox 边界、图片隐私 |
| `web.translation.rule/v1` | 规范化站点和规则类别 | **声明式规则 JSON** | 禁止任意脚本执行、选择器校验 |
| `text.summary/v1`（后期） | 输入 Hash、摘要任务参数 | 摘要文本 | 语义正确性、潜在个人信息 |

公开网络必须只收允许公开分发的数据。用户私有网页、私人图片、API Key、认证 Cookie、私聊内容等不得静默上传。

**首个试点已定为 `speech.transcript/v1`**，限用户明确选择、可公开分发的公开视频转写字幕。试点协议样例应来自客户端真实数据形状：现有 ASR 本地缓存区分视频、音轨、媒体版本、时长、语言、处理阶段及已覆盖区间。P2 需规定同视频换轨/剪辑后的身份、时间单位、完整与部分结果、可公开字段，以及读取后如何验证归属和完整性。设备或模型配置参与本地缓存签名，直接复用会把同一任务拆成不同 Resource。共享 Descriptor 采用字段白名单；原始音频、私有 URL、服务配置与本地缓存包留在客户端。其他 Namespace 按需另行评审。参照客户端[媒体身份和覆盖记录](https://github.com/fishjar/kiss-translator/blob/a0d553345357a70714d058bf9912732021130124/src/subtitle/asr/cacheStore.js)和[分阶段签名](https://github.com/fishjar/kiss-translator/blob/a0d553345357a70714d058bf9912732021130124/src/subtitle/asr/signatures.js)。

### 6.4 Namespace 的新增、升级和淘汰（v3.2 必须预留）

**区分三个版本号**：`namespace_id`（例 `speech.transcript/v1`，语义/规范化的版本）、`candidate_schema_version`（Blob JSON 结构）以及全网 `protocol_version`（HTTP/签名协议），不得使用软件 `version` 代替。

- 兼容性新增字段：如果不影响身份和结果验证，可在同一个 Namespace 下以新的 `candidate_schema_version` 扩展，并保证旧 Reader 能忽略兼容字段；否则创建新 Namespace 版本。
- 改动 Resource canonicalization、关键任务参数含义、默认值、输入单位、Hash 语义时，**必须新建 `.../v2`**；旧 `.../v1` 与新 `.../v2` 长期并存，不允许重算覆盖旧 Resource ID。
- 新增 Namespace 必须提交：签名的 Namespace Manifest（不包含远程 JS）、Runtime Validator、Resource canonicalizer、评分特征提取器、预算上限、测试向量、迁移说明、最小支持协议。
- Namespace Registry 的 Signed Manifest 只描述**数据与能力**，不能下发并执行任意脚本；可执行 Validator 随 Signed Node Release 发布，由 `namespace_id` 明确选择，杜绝任意配置驱动代码执行。
- 升级顺序：`Draft → Canary Node → Reader Ready → Writer Allowed → Default → Deprecated → Read-Only → Retired`。旧版本先禁新写，待引用/保留期限满足后再逐步淘汰。
- Directory 声明 Node 的 Namespace 能力组；先按 §9.1 的固定、签名资格规则筛选，再按 Resource ID 做 HRW。Candidate 大小、所选输出 Schema 和实时剩余容量不能使同一 Resource 的 Owner 分叉；能力组必须覆盖该组允许写入的 Schema 和对象上限。
- 新旧资源间若存在安全、确定的对应关系，可发布**签名的 Alias/Transition 映射**；禁止悄然把旧 Content Hash 解释成新版本。

验收：同一 `speech.transcript/v1` 旧 Candidate 仍可读取；新 `speech.transcript/v2` 可以并行上线；旧 Node 拒绝未知 Namespace 写入但不影响 Legacy `/sync`；签名 Registry 遭篡改时拒绝新写入。

---

## 7. Cloudflare 存储隔离（重点）

### 7.1 用户 Worker 绑定建议

```text
KISS Worker (one script)
├── AUTH_VALUE           Worker Secret：旧客户端私人同步密钥
├── KV                   旧 KV namespace；不能删除
├── SYNC_OBJECT          旧 Durable Object binding；不能更名
├── ARTIFACT_DB          NEW D1：共享 Artifact 元数据
├── ARTIFACT_BLOBS       NEW R2：不可变 Blob
├── DEPLOY_HOOK_URL      可选 Worker Secret：节点自身自动部署
└── SHARED_NODE_ENABLED  默认 false 的功能标志（不能越权开通）
```

新的 Node **不必绑定 Control Plane 的中心 KV**；中心 KV/D1 只存在于官方 Control Plane。

### 7.2 数据归属与删除策略

- `KV + SYNC_OBJECT`：私人同步数据，完全沿用旧生命周期；**禁止任何 Shared 代码扫描或写入**。
- `ARTIFACT_DB + ARTIFACT_BLOBS`：允许共享分发的数据；只在 opt-in 后启用。R2 bucket 必须私有，关闭公开 `r2.dev` 和直接公开的 bucket 自定义域名；GET/HEAD/Range/缓存命中均先经 Node 授权，禁止通过长期预签名 URL 绕过 Key-only 准入。内容 Hash 不是访问凭证。
- `DEPLOY_HOOK_URL`：只留用户自己的 Worker Secret，**绝不上传中心**。
- `directory/rules`：通过官方 Control Plane 签名的读取 API/KV 分发获取，节点本地缓存。
- 用户禁用共享：停止共享数据读写、复制/Repair 并通知控制面退出；**不删除私人同步数据**；公开 R2 数据是否清理由用户设置和后续明示清理流程控制。主动退出的交接可在禁用前另行同意执行，不能在禁用后继续耗费预算。

### 7.3 大对象与 Worker 限制

遵循 v2 设计：D1 只保存索引和元数据，R2 保存内容。实际对象上限取 Namespace Policy、放置能力组和节点本地配置的最小值；Free Safe Mode 默认降为 **1 MiB（1,048,576 字节）**，网站规则同样不超过 1 MiB，也可按 Schema 进一步收紧。不得将原稿的字幕 32 MiB 建议解释成免费节点默认接受值。超过 Worker 可安全处理范围时使用 Streams 或后期分块，不能对大请求无条件 `arrayBuffer()`。

**配额防护是用户财产保护措施**：每个共享节点必须提供最大存储量、单对象最大值、可接受 Namespace、限流/暂停策略；达到阈值后返回可恢复错误、退出新写入，不得绕过本地限制。

### 7.4 编码、解压与元数据边界（P2 待冻结）

必须分别限制传输字节、解压后字节和结构复杂度；只检查压缩后 1 MiB 不足以防止解压炸弹。以下为候选起步值，不是已批准协议或平台保证，须经 Free CPU/内存压测后在 Namespace Manifest 冻结：

| 维度 | 候选基线 | 验证要求 |
|---|---|---|
| 存储 Blob / 请求正文 | Blob 1 MiB；包含元数据的请求另设总上限 | 同时限制声明和实际流入字节，拒绝超限流 |
| 编码 | MVP 优先 `identity`；`gzip` 仅在专门验收后开放 | 禁未知编码、嵌套压缩和自动无限解压 |
| 解压输出 | gzip 初期建议同样不超过 1 MiB；压缩比 20:1 仅为待测候选阈值 | 绝对输出上限与结构复杂度独立受限；高可压缩的合法文本不能未经样本验证就判为恶意 |
| Descriptor / Provenance | 分别最多 16 KiB / 8 KiB | 字段白名单、字符串长度、JSON 深度（建议 ≤16） |
| 集合大小 | 每 Resource 的 Candidate、Submission 及每 Blob 的 segment 数分别设上限 | 写入原子校验；列表必须分页且有最大页大小，Repair 每批有界 |

`blob_hash` 始终计算 **R2 中实际保存的字节**；HTTP 传输编码与存储编码分别声明，禁止网关隐式解码后仍沿用原 Hash。Candidate 的不可变结构必须绑定存储编码、MIME 及 Schema 的解释规则，不能只靠可被节点随意改写的响应 Header；P2 需决定将解释信息封装进被 Hash 的内容，或在 ID framing 中明确绑定，不可依实现各选一种。若支持 gzip，不同压缩字节产生不同 Blob/Candidate，语义相同不承诺自动去重；需要统一去重时，必须先冻结确定性编码规则。

D1 的单字符串、BLOB 或整行当前上限是 2,000,000 字节；2 MiB 并不等于这个上限。Descriptor 和 Provenance 应远低于该限制，Artifact 正文不得塞入 D1。依据：[D1 Limits](https://developers.cloudflare.com/d1/platform/limits/)。

### 7.5 Free CPU 与服务端校验的验证门槛

Workers Free 的 10ms 是 CPU 限制，不是整次网络请求的 wall time；数据库/网络等待不直接计入 CPU。风险判断应覆盖 Header/内容验签、Hash、必要的 JSON/JCS 与 Namespace 校验、压缩和批处理，而不是把全部 D1 等待算成 CPU。不能在没有测量的情况下断言“2 MiB 一定崩溃”，也不能把 256 KiB 擅自定成平台规定的分块阈值。[Workers Limits](https://developers.cloudflare.com/workers/platform/limits/)

客户端 Hash、签名或分块清单不能代替 Node 对实际收到字节的复算；否则恶意提交可绕过内容寻址。流式 Hash 主要降低内存驻留，不自动降低总计算量，也不保证满足 10ms。Workers 提供 `crypto.DigestStream`，但它不是标准 WebCrypto API；compatibility date、客户端/Go 替代实现及完整校验路径仍须验证。一次正文同时流入 R2 和 Hash 时，Hash 确认前只能视为未提交对象，继续遵守预约、孤儿恢复和禁止 ACTIVE 引用未验内容的约束。[Workers Web Crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)

P3 应覆盖 64/256/512 KiB、1 MiB 的完整成功路径，以及 1 MiB+1 字节、2 MiB 的超限拒绝路径；再按实际解压大小、segment/字段数量、重复与新凭证、恶意输入和并发场景记录 CPU、wall time、内存、验签/校验成本及 1102 错误率。将默认 Blob 上限从 2 MiB 降到 1 MiB 是保守收紧，不代表验签等固定成本减半，也不保证满足 Free CPU。完整路径测量通过前，1 MiB 仍不是免费套餐的可用承诺；超预算则进一步降低接纳上限或拒绝该能力，不跳过验签/Hash。gzip 仍须独立验收，不能因存储上限调低就自动开放；分块上传仍是后期独立协议。

### 7.6 客户端压缩/解压、节点保存压缩字节（候选方案）

字幕、OCR、翻译结果等 UTF-8 文本/JSON 可以由上传客户端压缩为 gzip，Node 保存并复制原始压缩字节，下载客户端本地解压后展示。压缩率依内容而异，不预设固定收益；仅在压缩后确有收益且能力协商支持时使用 gzip，否则用 identity。浏览器可使用 `CompressionStream` / `DecompressionStream`，SDK 须覆盖实际目标浏览器与缺失能力的回退。[Compression Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Compression_Streams_API)

```text
上传客户端：文本/JSON → 本地校验 → gzip → 计算压缩 Blob Hash / 内容签名
接收 Node：鉴权/预算 → 复算压缩字节 Hash → 有界解压及 Namespace 校验 → 提交压缩 Blob
读取 Node：鉴权/读预算 → 原样返回压缩 Blob（常规读取不解压、不重压缩）
下载客户端：先验证压缩字节 Hash / 编码元数据 → 有界本地解压 → 校验并展示
```

这可以节省 R2 容量、上传/下载和副本传输字节，将重复读取的解压工作移到客户端；**不能因此省略接收 Node 的内容校验**。客户端不可信，仅验压缩包 Hash/签名只能证明字节未变化，不能证明其中是合法字幕/JSON或满足 Schema。Node 首次接纳时仍需有界解压并验证；已有本地验证记录可在相同 Blob、解释规则和 Validator 版本下复用，Peer 接收不能仅凭来源自报已验证就跳过信任边界。若另选“Node 完全不检查正文”的不透明存储模型，属于独立的信任/治理决策，不是本方案默认行为。

**两个独立大小限制**：1 MiB 的存储上限针对实际压缩字节，解压后的 UTF-8 字节另设上限；初期建议也不超过 1 MiB，不能把更大原文压小后绕过 CPU/Schema 接纳限制。旧稿的 8 MiB 解压候选值不作为默认接纳能力，更大输出须单独压测/评审。客户端同样执行输出/结构上限，防止恶意 Node 返回压缩炸弹；容量按实际存储字节计账，校验成本按解压内容评估，不能混用。

协议固定 `storage_encoding`、原始 MIME/Schema 与可验证的大小描述，并绑定到 §7.4 的不可变解释。显式 SDK 解压路径应将压缩包作为二进制对象返回，例如 `application/gzip`，不再把存储 gzip 同时标成 HTTP `Content-Encoding: gzip`；否则透明解码可能使客户端 Hash 的对象与 R2 字节不同。若改用 HTTP 自动解码，须另行定义传输表示/Hash 的关系，禁止两套方式混用。[Content-Encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Encoding)

本方案只为 gzip 能力的验证和协议冻结提供具体路径，不自动开启 gzip，也不改变 §13.13 的鉴权或 §10.5 的复制授权。验收还需覆盖 gzip/identity 协商、同一原文不同压缩字节、截断/损坏压缩包、编码元数据被改写及读路径不重复解压。

---

## 8. 数据库 Schema 草案（需要通过 migration 细化）

### 8.1 Node D1

下面是实体/查询设计示例，**不是可直接执行的完整 Migration**；不得将此代码块整体拷贝部署后就认为 §13 的安全表已经就绪。正式 Migration 须按后文实体契约补齐，并以空库/升级库验收。

```sql
CREATE TABLE resources (
  resource_id TEXT PRIMARY KEY,
  namespace TEXT NOT NULL,
  descriptor_json TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE TABLE candidates (
  candidate_id TEXT PRIMARY KEY,
  resource_id TEXT NOT NULL REFERENCES resources(resource_id),
  blob_hash TEXT NOT NULL REFERENCES blobs(blob_hash),
  output_schema_version INTEGER NOT NULL,
  state TEXT NOT NULL CHECK (state IN
    ('PENDING','ACTIVE','LOW_QUALITY','REJECTED','TOMBSTONED')),
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
CREATE INDEX idx_candidates_resource ON candidates(resource_id, state);
CREATE INDEX idx_candidates_blob ON candidates(blob_hash);

CREATE TABLE blobs (
  blob_hash TEXT PRIMARY KEY,
  byte_length INTEGER NOT NULL,
  mime TEXT NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE TABLE submissions (
  submission_id TEXT PRIMARY KEY,
  candidate_id TEXT NOT NULL REFERENCES candidates(candidate_id),
  contributor_id TEXT,
  device_id TEXT,
  model_provider TEXT,
  model_name TEXT,
  model_revision TEXT,
  parameters_hash TEXT,
  provenance_json TEXT,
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
    ('PENDING','RUNNING','PAUSED','SUCCEEDED')),
  next_retry_at INTEGER,
  lease_owner TEXT,
  lease_until INTEGER NOT NULL DEFAULT 0,
  lease_version INTEGER NOT NULL DEFAULT 0,
  attempts INTEGER NOT NULL DEFAULT 0,
  last_error TEXT,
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

此 Schema 是参考初稿。真实 migration 应补充外键约束、索引、幂等性、逻辑删除语义、孤儿对象修复方式，并经 D1 实测。

还需存储/关联 §7.4 的编码解释、§10.5 的 Submission 签名与治理事件、§9.5 的交接进度，以及 §13.3 的独立容量账本和操作预约。`candidates.state` 是可重建的本地投影，不能代替经授权的状态事件；`updated_at` 不作为跨节点冲突裁决依据。Schema 草案中的 `output_schema_version` 与 §6.4 的 `candidate_schema_version` 在 P2 必须选定唯一线协议字段名，并固定映射，不能出现两份可独立修改的版本值。

**查询与完整性契约**：

| 实体/查询 | 正式 Migration 必须覆盖 | 验证点 |
|---|---|---|
| 到期 Repair | 按 `state/next_retry_at` 的有界 due 查询、租约 CAS 与到期回收路径 | 匹配索引与 `EXPLAIN QUERY PLAN`；RUNNING 租约回收也要有界/必要时独立索引，不能定时全表扫描 |
| Blob 引用 | `candidates.blob_hash` 的索引、外键/事务一致性及所有引用的核对 | `ref_count` 可作缓存但不是唯一真相；物理删除前复查引用/预约和并发新引用 |
| 孤儿 Blob | 预约中的预期 Hash/R2 key、PUT 状态与有限核对游标 | R2 成功/D1 失败时可能没有 blobs 行；仅给 blobs 加 status/ref_count 不能发现全部孤儿 |
| 配额 | §13.3 的日/月预算、永久库存、操作预约和可选的读预算块 | 非负约束、周期键/幂等键唯一性、崩溃和跨周期恢复；大对象引用不重复计库存 |
| 防重放 | `nonce_replay_window` 或等价表，唯一范围至少含网络/签名主体/用途/nonce | 原子消费、到期索引、有界清理；同 nonce 不混同跨节点业务操作 ID |
| 身份/治理/升级 | 原始签名/接纳证据、事件版本、授权代次、部署指令状态 | 按 §10.5/§12/§13.11 保证持久性与防回退，不能只保存本地投影 |

表名可调整，关键约束不能省略。正式 Migration 与使用它的代码须一起评审：空库无缺表、旧库增量兼容、外键和约束生效、核心查询走合适索引；新增索引自身的行写入成本计入预算。[D1 索引指南](https://developers.cloudflare.com/d1/best-practices/use-indexes/)

### 8.2 Control Plane D1

最小实体：`nodes`、`memberships`、`releases`、`users/devices`、`capabilities/revocations`、`votes`、`candidate_scores`、`abuse_events`、`rollouts`。

Control Plane 不保存实际 Artifact 正文。中心 `Directory` 是可签名快照，而不是每个请求查询节点 D1 的同步依赖。

### 8.3 R2 Key

```text
blobs/sha256/{first2}/{next2}/{full_64hex_hash}
```

写入顺序：**输入鉴权与校验 → Blob hash 复算 → R2 不可变写入 → D1 transaction 提交元数据**。R2 与 D1 无跨服务原子事务，允许出现可清理的孤儿 Blob，禁止提前提交引用不存在 Blob 的 `ACTIVE` 记录。

此处 D1 transaction 指实际支持的条件 SQL、约束和 `D1Database.batch()` 等原子机制，不是跨多个 `await` 的交互式事务；密码学验证和远端 I/O 在事务外执行，最终变更仍须在 SQL 内做版本/状态 CAS。`batch()` 遇到 SQL 错误会回滚，但条件更新影响零行不等于 SQL 错误：依赖写入须在 SQL 内受同一成功条件约束，或由约束令整批失败；执行后检查零行不能撤销已经提交的无条件审计/更新。禁止“更新未生效却追加成功记录”。依据：[D1 Database API](https://developers.cloudflare.com/d1/worker-api/d1-database/)。

---

## 9. HRW、Membership 与 Node Directory

### 9.1 放置规则

```text
eligible = signed_directory.node_sets[placement_group_id].active_nodes
target_owners = HRW(resource_id, eligible, placement_algorithm_version).top(2)
```

同一个 Resource 的所有候选版本、Submission 和 Blob 按相同 Owner 集合放置，默认副本数 `2`。不能按 Candidate ID 再单独 HRW。

冻结 HRW 的域分离标记、framing、UTF-8、hash、字节序和 tie-break，提供 TypeScript/Go 相同测试向量；不要使用当前语言环境的字符串排序默认行为做跨实现协议。

**资格筛选必须与 Resource 的候选结果无关。** `placement_group_id` 由签名 Namespace Policy 确定；组内节点承诺支持该组写入的全部 Schema 和基准对象上限。更大对象或不兼容 Schema 不能临时换一组 Owner：必须先评审为新的 Namespace/任务语义，或拒绝该写入。当前剩余空间、一次 timeout、本地延迟排名均不进入资格筛选；满额节点返回错误，客户端只尝试其他当前 Owner。

MVP 正式写入要求至少两个合格节点；不足两个时返回 `503 INSUFFICIENT_REPLICAS`，允许已存在内容在有效授权下读取。本地隔离的单节点 P3 可使用独立测试档案，不得将其成功响应当成正式双副本验收。节点本地提交后暂未复制的状态仍按 §10.1 返回 `local_committed`，不是双副本承诺。

同一 Contributor 可拥有多台 Node，两个不同的 `node_id` 可能随一次账户停用而同时离线。P2 需确认“双副本”只承诺两次节点确认，还是要求两个不同的已登记所有者；若要求后者，Directory、资格筛选、HRW 向量和不足副本的判定都要体现该规则。不同 Contributor ID 也不足以证明物理或云账户独立。

### 9.2 节点状态

```text
JOINING → ACTIVE → SUSPECT → DEAD
                   ↘ ACTIVE（恢复）
ACTIVE/SUSPECT → DISABLED（人工/风控禁用）
ACTIVE ⇄ READ_ONLY（中心签名确认暂停/恢复新放置；见 §9.6）
```

只有 Directory 中的 `ACTIVE` 节点参与新放置；`SUSPECT`、`READ_ONLY`、`DEAD`、`PAUSED`、`DISABLED` 均不参与新放置。中心发布状态变化时，若有效集合变化则更新 Epoch 并执行 §9.5 的交接；客户端不可本地根据 timeout 修改全网 Owner 集合。状态抖动须由中心的滞回/最短驻留策略抑制，阈值在 P4 冻结。

每次有效节点集合变化递增 `membership_epoch` 并发布**不可变签名快照**到中心 KV；`directory:current` 只是最终一致指针，客户端可短暂继续使用旧版本，但必须有过期、fallback 和更新机制。

**P2 还需定义无成员变化时的续期。** 目前「按 Epoch 固定不可变 URL」与「到期拒绝」组合起来，会让长期稳定的网络在到期后无可用目录。候选方案是分开记录放置 Epoch 和签发序号：同一放置集合可取得绑定其摘要的新签名有效期，客户端检查单调性。续期本身不触发搬迁，不挤占 §9.5 的历史放置窗口。验收覆盖成员连续不变跨两个有效期、重放旧签发件，以及同一放置 Epoch 出现不一致集合。

### 9.3 安全 Directory

必须包含：`network_id`、`epoch`、`created_at`、`expires_at`、`protocol_version`、`placement_algorithm_version`、`replica_count`、版本化能力组和节点集合、各节点的 `node_id`、`endpoint`、`public_key`、证书引用，以及签发者 `key_id`、`signature`。快照的序列化结构和大小限制在 P2 冻结。

节点和客户端验证：签名、时间窗口、Epoch 单调性、协议兼容、Endpoint 格式。有效的 last-known-good 缓存可用于降级读；**已过期目录不得作为当前授权依据**。写入、Repair、历史 Owner 回查都需要有效的当前目录及凭证；历史快照仅是 §9.5 的来源证据。HTTP 304、代理缓存或较旧的 `directory:current` 不会延长签名有效期；本地保存最高已接受 Epoch，拒绝无授权回退。时钟容差及最大快照有效期在 P2 冻结。

### 9.4 只能加入官方 Control Plane（v3.2）

网络身份必须有密码学锚点，而不是仅信任可编辑的 URL：

```text
Official Trust Manifest (内置于生产发行物)
  network_id: kiss-artifact-prod-v1
  control_origin: https://<官方固定域名>     # 发布前填入真实域名
  directory_root_keys: [kid -> Ed25519 public key]
  auth_root_keys: [kid -> Ed25519 public key]
  rules_root_keys: [kid -> Ed25519 public key]
  release_root_keys: [kid -> Ed25519 public key]
  trust_manifest_version: 1
```

**注意**：占位域名不得直接提交成正式可用值；域名/TLS 防网络劫持，**内置 Root Public Key + `network_id` + 签名/发行者/受众校验**才保证不会加入冒充官方的控制面。

1. 生产运行时禁止通过远端普通 Rules、网页参数、客户端设置任意替换 `control_origin` 或 Trust Root；可配置的开发服务器必须显式 `network_id=kiss-artifact-dev-v1`，使用独立 dev keyring、独立 D1/KV，绝不能与生产共享凭证或节点。
2. 注册、心跳响应、Directory、Namespace Registry、Rules、Release/Capability 都必须包含 `network_id`、`issuer`、`kid`、`issued_at`、`expires_at`（视消息类型），并对规范化有效载荷验签。
3. 对节点的官方身份认证，Control Plane 向注册成功节点签发**Node Admission Certificate**，绑定 `node_id`、公钥、官方 `network_id`、有效期；Node 与 Client 拒绝没有官方 Node 证书的同名自建节点。内部 Repair 双方验证官方证书 + 最新 Directory。
4. 中心不可达时，离线 GET 需要仍有效的目录、凭证和所需撤销状态。已确认失联时沿用写入 fail-closed，任一必需证明失效也要停写。§13.14 的正常写路径不会逐请求探测中心，实际发现失联有时间窗口。P2 须定义刷新失败信号、最大探测间隔、最后成功刷新的允许时长和恢复条件；上线前用同一组 Node/客户端用例验证停写时点。
5. 官方 Root 更换只能通过旧 Root 签名的 Keyring/Trust Manifest 过渡（建议 current/next 双信任窗口，紧急根泄露另走人工发布补救）；不采用首次连接即信任（TOFU）。
6. 开发调试 Control Plane 允许自定义 URI/密钥，但必须在非生产构建开关显式开启，并在界面标注测试网络，且它的证书不得被生产接受。

测试：控制域名 DNS 被替换、恶意 302、同域名自签 payload、错误 `network_id`、伪造 Node Certificate、过期 Directory、跨环境 Token、Root 更换与恢复均不能绕过官方信任校验。

### 9.5 Owner 交接与历史副本发现（新增候选方案，P2/P5 阻断项）

**问题边界**：HRW 最小重映射不等于副本始终可发现。连续加入 C、D 后，某资源可从 `[A,B]` 变为 `[C,D]`，A/B 数据仍在；只查询最新 Owner 会得到假 MISS。冷数据不主动 Repair 可以接受，但不能因此声称旧副本已经丢失。

候选方案采用“当前目标放置 + 有界历史回查”，不引入中心逐 Resource 索引：

1. Directory 发布可验证的前序快照引用及交接策略。客户端先访问当前 Owner；均明确 MISS 后，在已冻结的时间/快照数量/请求数上限内，按历史签名集合重算旧 Owner 并回查。历史快照即使过期也只能证明旧归属，访问仍使用有效当前授权；当前吊销或已禁用的节点不得因历史身份重新获信任。
2. 区分 `target_owners` 与“仍持有旧副本的来源”。旧 Owner 可在交接保留期内只读服务和迁出；不接受基于旧 Epoch 的普通新写入。来源节点须有当前有效的官方身份凭证且未被吊销；其历史归属证据、目标的当前归属、网络 ID 和交接期限一起验证，不能简单要求来源也是当前 Owner。
3. 找到旧副本后，客户端请求当前 Owner 发起有预算的拉取；目标自行验内容及授权证据，再按最新 Owner 集合复制。Endpoint 只取已验证目录，禁止接受客户端提供的任意拉取 URL。交接回执绑定 Resource、源/目标 Epoch、已确认的集合摘要和 Blob 完整性；回执只证明该次交接覆盖范围。
4. 旧 Owner 的本地淘汰须有明确保留期，并尽量等待当前副本确认；强制到期删除应明示有损缓存语义。用户立即禁用共享时停止网络服务，不为交接继续消耗其预算；这类退出可能失去唯一可达来源。
5. 超过历史回查上限、目录链缺失、来源超时或授权过期，应返回 `DISCOVERY_INCOMPLETE` 等不同于确定 MISS 的状态。客户端可经产品策略重新生成，但不得报告“全网数据永久丢失”。超出保留窗口的冷数据可丧失可发现性，这是明确的缓存保留边界。

历史窗口、快照数量上限、交接保留期、去重与分页、吊销分发以及错误码的最终 HTTP 映射列入 §18；冻结前不得上线动态扩容。必须验证 `[A,B] → [B,C] → [C,D]`、来源退出、迁移中继续提交和预算耗尽，不能仅验证单节点故障。

**部分命中也可能缺数据。** 若 A/B 持有候选 X，交接尚未完成时 C/D 已收到同一 Resource 的新候选 Y，当前 Owner 都能返回 Y，前述“双 MISS”分支不会触发，单纯比较 C/D 也无法发现 X。P2/P5 需规定交接完成证据、按 Candidate ID 的历史回查和列表完整性的表达；交接未完成时不得把当前列表宣称为完整。验收覆盖新写与交接重叠、指定读取 X，以及历史治理事件的可见性。

### 9.6 满载暂停与副本降级（新增候选方案）

容量满载是合法拒绝，不应靠提高本地配额解决。Node 可立即关闭本地写接纳并返回 507/预算错误；读预算未满时仍提供已有数据。中心确认持续暂停后，通过签名 Directory 将该节点/能力组切为 `READ_ONLY`，从新放置集合移除并递增 Epoch；旧数据继续按 §9.5 被发现/迁出。恢复须满足低于恢复水位、最短驻留/冷却和健康条件，再签名切回 ACTIVE；不要因瞬时剩余字节每次变化就发布新目录。

客户端在旧目录尚有效时可能仍命中满载节点：按该节点/错误类型缓存有限期退避提示并尊重 `Retry-After`，只能改试同一 Epoch 的其他 Owner。**不直接采用本地 top(3) 溢出**；中心更新集合后，原 HRW 排名第三的节点可能成为新的 top(2)，这是可验证的新放置，不是客户端自行扩大副本集合。所有合格节点均不可写时返回明确不可写状态，不宣称“总能维持双副本”。

本地已提交而另一个 Owner 满载时，保留 `local_committed/replication_pending`，以当前 Epoch 的证据报告副本不足并记录有界重试；只有目标持久确认同一 Candidate/Blob 后才报告相应 `replicated`。历史回执不代表未来永远有两份；若用户要求双确认，应等到双方确认或在期限内返回未完成状态，不把背景 Repair 当作耐久性 SLA。持续满载通知、退避/水位参数及已有资源的交接影响在 P4/P5 冻结，详细节点用量仍不上传中心。

---

## 10. 写入、复制与 Read Repair

### 10.1 新 Candidate 写入

```text
Client
  → 当前 Owner B (Capability + ResourceDescriptor + Blob + Submission)
  → B 鉴权 / Submission 内容签名校验 / Namespace 校验 / Hash 重算 / 额度预约
  → B R2 + D1 本地提交
  → 返回 Candidate ID + 本地 durable status
  → ctx.waitUntil(replicate to Owner C)
```

B 不可用时 Client 可按同一签名 Directory 写另一个 Owner。返回成功需要区分 `local_committed` 与 `replicated`，不可把本地成功伪装成双副本完成。

上传重试携带稳定的操作幂等标识；网络 nonce 每次重签，不能拿 nonce 充当业务幂等键。相同标识但不同内容须拒绝；重复提交不能重复消耗 Candidate/容量库存，也不能增加独立贡献计数。已发生的真实 R2 请求仍计操作预算。

上传的首次复制与后续 Read Repair 复用 §10.6 的任务协调，避免同一目标同时出现两个独立上传任务；复制满载按 §9.6 呈现降级，不把接受一次提交等同于双副本完成。

### 10.2 服务端 Read Repair

B **不存静态的“备份节点 = C”关系**；每次通过最新经过验证的 Directory + `HRW(resource_id)` 算出当前 Owner。

```text
Epoch 10: owners=[A,B]
A DEAD → 更新 Directory/Epoch 11 → owners=[B,C]
Client GET B → B 成功返回 → ctx.waitUntil 检查 C
B 与 C 比较 Candidate ID / state / submission digest / Blob availability
仅传 C 缺失的元数据与 Blob
```

- 对照集合不止 Candidate ID：状态、Submission、评分快照也可能不同，须定义 `resource_state_digest` 的完整覆盖范围；或为元数据分别使用版本/ETag，以免 ID 一致时遗漏更新。
- 目标节点自行校验当前 Epoch、目标 Owner 身份、Node Signature、Source 身份、过期时间、重放风险、Blob SHA-256 与 Namespace Policy；历史来源按 §9.5 验交接权限，数据和状态授权另按 §10.5 校验。
- C 暂时 timeout 时不擅自向 D 写：待 Control Plane 按策略签名更新有效集合（如 SUSPECT/DEAD/READ_ONLY），新 Epoch 的 HRW 改为 `[B,D]` 后才修 D；不能把只有 DEAD 才允许换 Owner 当成另一套规则。
- `ctx.waitUntil()` 只是**尽力而为的短任务**，不是持久 Job 队列；长对象、大量候选的修复应切分/下次读继续，或以后接入 Queue/DO Alarm。
- 冷门数据可能永远不触发 Read Repair，这是预期的最终一致语义；不承诺自动立即恢复所有副本。

### 10.3 双副本均丢失

两个当前 Owner 都返回 MISS 时，先按 §9.5 执行有界历史发现；找到旧副本则回读/迁移。仅在查询范围内明确 MISS 后，客户端可按 Namespace 策略重新生成并提交。超时、预算不足、凭证过期和发现窗口耗尽分别呈现，不视为 `NOT_FOUND`；即使全范围 MISS，也只表示该发现窗口没有可用结果，不是全网永久丢失证明。

### 10.4 Repair Envelope（草案）

```json
{
  "protocol": "san-repair-v1",
  "resource_id": "...",
  "source_node_id": "node-b",
  "target_node_id": "node-c",
  "membership_epoch": 11,
  "source_epoch": 10,
  "operation_id": "...",
  "candidate_ids": ["..."],
  "manifest_digest": "...",
  "issued_at": 0,
  "expires_at": 0,
  "request_id": "...",
  "signature": "..."
}
```

需要规范化签名载荷、Key ID、大小限制、网络超时、429/409/503 的响应与重试规则。**签名只证明传输来源，不代表 Candidate 质量正确**。

Envelope 还须绑定 `network_id`、签发者/用途、源与目标、方法/目标 URI、内容清单摘要和授权证据摘要；上例仅展示业务字段，不是完整可部署报文。当前 Epoch 的普通 Repair 与携带历史证据的交接必须有不同用途标记。目标对整个有界批次验签/验证后再生效；未知 Schema、无来源证明的状态和被篡改的 Submission 不得通过 Peer 通道绕过普通写入限制。

### 10.5 复制内容的授权与冲突合并（新增，P2 必须定义）

Node Certificate 证明传输节点受官方准入，不授予其冒充贡献者或全网下架的权限。必须区分不可变内容、授权事件和本地投影：

| 对象 | 原始授权证据 | 合并规则 |
|---|---|---|
| Blob / Candidate | Hash、ResourceDescriptor、编码/Schema 规则 | 复算 ID；相同 ID 的不可变解释冲突则拒绝并隔离 |
| Submission | Device 对 `network_id, resource_id, candidate_id, contributor_id, device_id, provenance_digest, submission_reference` 等规范化字段的内容签名及原始准入证据 | 同 Submission ID 幂等合并；节点不得修改署名/模型；不按设备数或重复上传累加独立贡献 |
| 治理下架/恢复 | 官方明确授予的治理 scope、公钥及签名事件 | 事件绑定 Resource/Candidate、原因码、唯一 ID、发布序号与前序摘要；旧副本不得覆盖更高有效版本 |
| 节点本地淘汰/容量拒绝 | 本地策略 | 只影响本节点可用性，不传播成全网 Tombstone |
| Score / Vote | 已验签去重的投票事件、官方规则/快照版本 | 本地计算结果可重建；只有合法授权方可生成权威快照，同版本异摘要隔离告警 |

HTTP PoP 与 Submission 内容签名分开：前者绑定本次目标节点、nonce 和 Token；后者用于后续复制和历史验真。Peer 不得拿针对 B 的 PoP 当作可调用 C 的请求证明。P2 必须定义准入证据的有效性时点：新提交检查当前 Capability/撤销；历史复制保留原内容签名及可验证接纳证据，不能因为原短期 Token 到期就删掉合法历史结果，也不能仅凭来源节点自报时间接受已撤销设备的新提交。无法证明时进入隔离待审核，不授予贡献权益；具体接纳证据格式仍待冻结。

Candidate 状态按验真的事件投影，不用各节点 `updated_at` 做 LWW。无授权的高版本一律无效；同一授权发布序号出现两个摘要视为冲突，不任意选一个。全网 Tombstone 优先阻断分发，只有更高版本的显式恢复事件才能撤销；初期不做物理自动 GC。后续 GC 必须验证 Tombstone、保留期、Blob 的所有活跃引用及并发引用创建，防止删除共享 Blob 或旧副本复活违规结果。

### 10.6 修复去重、租约和淘汰回填（新增，P5 必须覆盖）

热门 Resource 的并发 GET 只触发一次**受协调的修复尝试**，不能每个请求各自完整镜像。候选协调键为 `(resource_id, target_node_id, target_epoch)`：isolate 内短期缓存仅作快速提示，D1 `repair_jobs` 的原子租约/CAS 才跨 isolate 争抢；任务领取不成功就跳过，拿到租约再在预算内检查差异与传输。`lease_version` 单调递增，旧执行者不得在租约失效后确认新进度；目标接收仍使用操作幂等和 Hash 去重。租约不能撤销已经发出的 R2 请求，不承诺底层调用绝对 exactly-once，未知执行/失败成本仍保守计账。

成功后按已确认的 Resource 摘要/版本缓存短期无需修复状态；新增 Candidate/状态事件或 Epoch 变化须使提示失效。失败区分 timeout、429、507、治理拒绝和永久格式错误，使用有界指数退避/抖动与 `Retry-After`；满载目标不在每次 GET 重试。5–10 分钟不能直接当成所有任务的硬锁：租约长度、续期、失败重试和成功缓存是不同参数，须按 §7.5 的实际批次耗时冻结。重试任务量、保留期、批次并发和去重提示本身的 D1 成本也设上限。

`waitUntil()` 是执行机会，持久任务记录是恢复依据；进程退出后由下次合法访问或明确启用的有界调度重领到期任务。未提供调度时不承诺后台自动最终完成。大规模托管队列和全网再平衡仍是后期，不影响 MVP 先实现最小去重与恢复状态。

**防止淘汰后反复回填**：默认不做本地自动物理淘汰；§11.3 的 Top K/状态淘汰是逻辑选择，不授权删除仍在保留期的 Blob。用户可以禁用共享或显式清理本地副本，不必等待全网治理许可；这类操作仅改变本地接纳/保留策略，并保留有界的“不接纳/已本地清理”标记或进入 READ_ONLY。Repair 先检查目标接纳策略，再传大 Blob；被本地策略拒绝、全网 Tombstone 或预算不足的内容不得无限回填重试。全网 Tombstone 与本地淘汰分开，不能为释放私人账户空间伪造全网下架。后续自动 GC 须先定义引用安全及副本保留协议，再开放。

---

## 11. 恶意数据防护与公开读写权限

分层校验：

1. **身份（v3.2 覆盖此前匿名读）**：初期所有 Shared Artifact 读/列举/Blob 下载/写都只允许拥有合法 Network Access Credential 的已绑定 Device；Node-to-Node 仅使用官方签发的 Node Certificate + Node Identity；不改变 Legacy `/sync` 和 `/rules` 的认证。
2. **范围**：Capability 限 Namespace、对象大小、作用域、过期时间；不要把全网授权凭据复用到 `/sync`。
3. **格式**：Namespace Schema、编码、时间戳、OCR bbox、翻译 segment ID 等严格校验。
4. **语义与来源**：检查源 Hash/视频标识等可验证部分；模型名属于自报 Provenance，不算真实性凭据。
5. **不可变**：Candidate、Blob 不允许原地覆盖；重复结果可去重而保留 Submission。
6. **滥用控制**：Account/Device/IP/Namespace/Node 多维额度；云端资源写入不能单靠客户端声明的 size。
7. **质量**：候选状态、独立提交、信誉、投票、反刷机制、人工管理。
8. **删除**：Tombstone 先停止分发，再在明确保留期限后 GC；违规内容需要具备快速下架路径。
9. **前端防护**：OCR/翻译/字幕/网站规则一律视为不可信数据；严禁将贡献者的 JS、事件处理器或 HTML 直接作为执行代码注入网页。
10. **节点安全**：Shared API 输入不可影响 Legacy 身份凭据、DO key、KV key 和私人设置。

### 11.1 网站双语翻译规则特别约束

规则采用**声明式 JSON Schema**，仅允许受限选择器、动作枚举、启停条件和可审计设置；不支持任意脚本、Function/eval、可执行 URL 或未经验证的正则表达式。发布时需显式显示域名适用范围和潜在 DOM 权限。

### 11.2 账号、节点贡献者与客户端身份（v3.1 修订）

- Initial Protected Reader：**MVP 不允许匿名读取 Shared Artifact Network**；读请求也必须携带设备绑定的有效 Network Access Credential。未来公开读需单独做产品决策和协议版本升级。
- Device Contributor：浏览器/手机客户端各自生成 Device Key Pair，按 Capability 受限提交。
- Registered User：可绑定多个设备，参与投票、信誉和公开结果发布。
- **Node Contributor（节点所有者）**：拥有独立长期 `Contributor Identity`，验证其实际控制/贡献的一个或多个 Node；以后可获得明确授予的权益。
- Trusted Contributor：基于有效运行时长、可靠性、质量、滥用记录等评分获发特权，而非简单持有某个字符串即享受特权。

**严格约束**：一个 Contributor ID 在整个网络中最多绑定 **10 个 ACTIVE Device**（不是每个 Node 十个）；设备有各自的私钥。身份 Key 不是 `AUTH_VALUE`、`DEPLOY_HOOK_URL` 或 Cloudflare API Token。历史私人同步口令绝不被当成全网贡献者认证。详情见 §13.3—§13.9。

**设备密钥不能阻止 Sybil**（攻击者可无限生成）；投票权重和信誉需要账号年龄、验证、限流和异常检测。Control Plane 在 `Signed Capability` 签发时处理账号状态，Node 不要每次写入都实时调用中心。

### 11.3 评分与候选切换

- 一个 Resource 下多个 Candidate 共同参与排名。
- 用户默认读取当前可用最高分；可“一键切换 #2/#3”，允许查看模型、来源、版本和质量提示。
- Score 不进入 Candidate ID；Rank 需有 `score_version`、`rules_version` 和稳定 tie-break。
- 初期 Score 建议由 Node 按**官方 Signed Rules + 本地质量特征/合法投票快照**确定性计算，并缓存结果；Control Plane 保留规则签名、账号信誉和有限聚合权威，**不承诺对每个 Resource 的每次更新同步计算及推送分数**。后期可按分片增量发布 Signed Score Deltas；副本间比较 `score_version/rules_version`。
- 淘汰推荐 `Top K + Newest N + 受保护候选`，先逻辑 Tombstone 再执行 GC；禁止仅因刷低分立刻永久删除。

---

## 12. 自动升级与软件供应链

### 12.1 自动升级的最终边界

```text
官方 Monorepo CI → build/test/sign Node Runtime
                   ↓
             immutable public Release
                   ↓
官方 Control Plane 发布 desired_version（签名）
                   ↓
用户 Node 校验部署指令、自己本地冷却时间与授权配置，并持久化待部署目标
                   ↓
POST env.DEPLOY_HOOK_URL（**只在本地 Secret 中**）
                   ↓
Cloudflare Workers Builds 运行用户 clone 中的 Bootstrap
                   ↓
Bootstrap 取得同一待部署指令，固定版本/摘要后拉取验签，保留本地 wrangler/bindings
                   ↓
部署新的 Node Runtime + Legacy Sync 兼容代码
```

- **Deploy Hook 不上传 Control Plane。** 它是可触发构建的凭据，泄露后可被滥用。
- Hook 必须在 Node 已连接 Git 构建后由用户配置。`main` 与 `master` 不得混淆；Hook 绑定用户 clone 的实际生产分支。
- `Build-time Secret` 与 `Worker Runtime Secret` 是两个不同的配置域，不能把运行时 `AUTH_VALUE` / `DEPLOY_HOOK_URL` 只写到 Build 环境。
- 不允许 Release artifact 覆盖用户自己的 Wrangler bindings、Worker name、资源 ID、Secret 和本地 feature switches。
- 节点自动升级依赖可信**构建路径**：运行时 Worker 不自行下载并执行远程 JavaScript。
- 增量 Migration 遵循 `Expand → Deploy → Contract`，不可把 DB schema 回退当作普通代码回滚。

### 12.1.1 分支与官方构建发布流水线（v3.2）

```text
feature/* → PR → dev → CI / staging / test fixtures
                       ↓ release PR + approval
                   master → tag vX.Y.Z → CI build/test/sign → immutable release
                                                 ↓
                                    Official Production Node Builds
```

- GitHub `dev` 是唯一日常开发集成分支。AI 编码代理必须以 `dev` 为目标，且不直接 push `master`；CI 必须分别测试 Legacy Golden、TS typecheck、Node/Control、Go、Security fixtures。
- `master` 只接受经复核的 `dev → master` Release PR；设置 Branch Protection/Rulesets：必需状态检查、禁止 force-push、限制直接更新、Tag 管理及签名发行。`master` 上代码未打 Release Tag 不等同发布完成。
- 正式 Cloudflare Workers Builds 的 production branch 指定 `master`；`dev` 只能部署至独立 staging Worker/资源，正式 Worker 不能绑定 dev 的自动预览部署。Cloudflare 支持为 Worker 指定 production branch。
- 保留 `master` 作为 GitHub 默认分支和旧 Deploy Button 来源，除非将来有完整迁移计划。志愿者 clone 的 Hook 始终绑定其自己的正式构建分支；Bootstrap 从**已签名 release manifest 的版本号**取 Runtime，不能从官方 `dev` 浮动拉代码。
- Git Tag、签名 Manifest 和发布产物必须与 `master` 上对应 commit 一致；失败的 release 不更新 stable channel。

### 12.1.2 部署目标传递与确认（新增候选方案，P9 阻断项）

**平台事实**：Deploy Hook 的 POST 触发选定分支的构建，不会自动将 Runtime 的 `desired_version`、D1 或运行时 Secret 传给 Build；返回 `build_uuid` 只代表触发成功，不能当成新版本已运行。依据：[Workers Deploy Hooks](https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/)。

必须先冻结以下部署协议，再实现自动升级：

1. 官方签名部署指令绑定 `network_id`、目标节点/已签名灰度集合、递增 `deployment_sequence`、确切 `target_version`、Release Manifest 与产物摘要、适用 Bootstrap/协议/Schema 范围、签发与到期时间。Release 版本可以降低，部署指令序号不能回退；回滚需更高序号的显式新授权。
2. Runtime 验签并应用用户本地开关、预算和冷却时间后，持久化已接受序号、待部署指令摘要及目标，再触发 Hook。不能只记录“上次触发版本”；同一目标失败重试保持业务幂等，触发响应不明时先核对，避免重复构建耗费预算。
3. **候选传递方式**：Bootstrap 在本地保留节点 URL、`node_id` 和受信 Node 公钥，通过独立最小构建元数据接口读取 Node 已接受的签名指令及新鲜度证明；只暴露可公开的版本/摘要/序号，不暴露用量、私有设置、Token 或 Hook。Build 验官方指令、Node 证明、目标匹配及防重放，再固定该指令下载产物。此接口是最小部署元数据的显式例外，不能扩展为匿名 Artifact 入口。
4. Build 不默认拥有 Node D1 或 Runtime Secret 的读取权，也不使用 Legacy 密码。构建中目标变化时终止/重新排队，不悄然换成最新 stable；部署前须再次确认指令仍有效且被本地允许。固定目标、并发构建互斥和最终部署的竞争窗口需要真实 E2E 验证；不能只靠一次构建开始时的读取保证安全。接口路径、新鲜度/互斥方案与 Bootstrap 持久化位置仍列为待冻结项。
5. 状态至少区分 `PENDING → TRIGGERED → BUILDING → DEPLOYED → VERIFIED` 与 `FAILED/UNKNOWN`。`VERIFIED` 必须由新 Runtime 的版本/产物标识及签名回执确认；可低频随心跳上报，不收集节点用量。无人能确认构建状态时保留 UNKNOWN，不无限重触发。
6. Runtime 不可达、部署元数据验签失败或指令已过期时自动路径停止；保留用户手工指定并校验不可变 Release 的恢复入口，不为自动升级新增 Cloudflare 全权 Token。Bootstrap 自身的信任根/最低版本升级也需单独迁移说明，不能假设永远停在旧 clone 仍支持所有未来协议。

`personal` 不应因升级机制被迫 provision 共享 D1/R2。已有共享 D1 可保存升级状态；没有它时，自动升级的独立可选持久设施仍须另行论证，不能借用或改写旧 SyncObject 业务记录。没有满足防重放/幂等要求的持久设施时，仅提供手工升级；安装成功不等于自动升级已启用。

生产的 Git 自动构建、Actions、Hook 和 CLI 须有唯一受控的部署策略：要么统一经过同一 Bootstrap/版本校验与并发控制，要么明确停用冲突入口。不得让 `master` 普通 push 或 dispatch 的直接 `wrangler deploy` 覆盖已选定的灰度版本。

### 12.2 强制与可选升级应区分

- 默认建议用户明确打开 `AUTO_UPGRADE_ENABLED` 后，Node 才自触发 Hook；若产品决定默认自动升级，必须在安装向导中提前说明官方代码会访问同一 Worker 的 Legacy bindings。
- Control Plane 可发布 `min_supported_protocol` 并拒绝过旧节点加入共享网络，但不能因此使旧 `/sync` 停止工作。
- 失败按指数退避；在已具备的共享 D1 `upgrade_state` 或另行验收的可选持久设施中保存指令序号、目标摘要、触发/运行确认状态、失败次数，缺少安全状态存储时不启用自动路径。
- Rollback 是签发更高部署序号、明确指向旧**不可变** Release 的新指令，再按 §12.1.2 触发和确认；要单独确认 D1/DO schema 向后兼容。重放旧指令不等于授权回滚。

### 12.3 签名与密钥

建议区分 `Release Signing Key`、`Directory Signing Key`、`Rules Signing Key`、`Capability Signing Key`、`Node Identity Key`。签名清单使用规范化格式、域分离、`key_id`、有效期，并内置公钥轮换策略。Root 私钥不能出现在 Node D1、公开仓库或用户 Worker。

### 12.4 Bootstrap 的关键 E2E 测试

- 志愿者 clone 不更新源码，修改官方 `desired_version` 后能升级 Node Runtime。
- 用户的 `AUTH_VALUE` 和 `DEPLOY_HOOK_URL` 保持存在，`SyncObject` 数据不变。
- D1 新 Schema migrate 正常，老 schema/失败迁移被阻止。
- Hook 被删除、失效、Build 失败、下载中断、签名错误时旧 Worker 仍可用。
- 官方 Release 兼容性不满足时拒绝部署，不自动破坏个人同步。
- 用户把 Worker 命名为非默认名称或旧 Worker 仍叫 `kiss-worker` 时，部署脚本都应正确保留现有身份。
- 两次构建重叠、构建中修改目标、Hook 响应丢失、旧部署指令重放、Node 元数据不可达时，不误报成功、不漂移到最新 stable、不绕过本地暂停；回滚以新序号完成。

---

## 13. 免费额度、成本与贡献者身份（v3.1 重点章）

### 13.0 事实与保证边界

**文档现状**：v3.0 原第 13 章只有“需要配额”的原则，并没有可直接实施的默认参数、账单风险分类或并发预算账本。v3.1 在此给出实施基线。

**必须明确区分三层**：

1. **Cloudflare Free 服务平台硬限制**：Workers Free、D1 Free、KV Free、SQLite-backed Durable Objects Free 达到对应维度免费限制后，平台通常拒绝继续进行超额操作。共享功能**和既有个人同步**共同消耗用户账户级额度，不会按 Worker 单独刷新。
2. **R2 订阅是独立的用量计费**：Standard 类有免费用量，但超过后可能正常产生账单。**Cloudflare Budget Alert 只是通知，不会自动关停**。即使 `WORKERS` 使用 Free 计划也不可推断 R2 超额不会收费。
3. **应用侧 Free Safe Mode**：强制限制本 `kiss-worker` 自己经过受控代码路径的共享访问。它无法限制同账户其他 R2 Bucket、其他 Worker、Dashboard、S3 凭据、旧版客户端，也不能视为 Cloudflare 帐户级硬费用封顶。

用户操作说明必须显示：**不愿接受任何潜在 R2 用量账单风险时，不启用 `SHARED_NODE_ENABLED`，保持 `personal` 档案。** R2 要启用订阅/账单，不能把“开始时免费用量”表述为“绝对永不收费”。

### 13.1 Cloudflare Free 参考（2026-11-30 复核）

| 资源 | Free 参考 | 备注 |
| --- | --- | --- |
| Workers | 100,000 请求/天、10ms CPU/请求 | 是账户级预算；超限受平台限制；共享与 `/sync` 竞争额度 |
| D1 | 500 万行读取/天、10 万行写入/天、单库 500 MB、账户总 5 GB | 超出 Free 限制读写可能失败 |
| Workers KV | 100,000 read/天、1,000 write/天、1GB | 超出同类型操作失败；全账户聚合 |
| SQLite-backed Durable Objects | 100,000 请求/天、13,000 GB-s/天，受 Free 存储/SQL 用量上限限制 | 原 `SyncObject` 正常消耗此额度 |
| R2 Standard | 10 GB-month 存储/月、100 万 Class A/月、1,000 万 Class B/月 | **可能按用量计费**；免费项仅适用于 Standard 存储类 |
| Workers Builds | 3,000 构建分钟/月 | 自动升级避免无意义循环 |

**不能把 GB-month 等同于某个瞬时磁盘容量的硬保证**。R2 的存储费用按账期内使用量计费。本应用对“当前占用 bytes”做保守限额，只覆盖自己管理的 Bucket 和受控路径。

2026-11-13 起，Cloudflare 还提供独立的 Workers 和 Durable Objects 产品支出限制。生效后可拒绝同账户相应产品的新调用，因此也可能中断 `/sync`；计量和执行有延迟，部分费用不在覆盖范围内。Workers 限额不覆盖 R2 存储和操作。部署说明应同时解释平台限额、账单提醒与本节点预算各自的作用。[Workers 支出限制](https://developers.cloudflare.com/workers/platform/spend-management/) · [Cloudflare 账单说明](https://developers.cloudflare.com/billing/understand/faq/) · [R2 计费](https://developers.cloudflare.com/r2/pricing/)

Free 每次 Worker 调用上限 50 个子请求，每次调用的 D1 查询上限也列为 50。P3/P5 压测除 CPU 与每日行数外，须记录单次上传、复制、分页 Repair 的查询与外部调用次数；恢复任务按页保留游标。2026-11-04 起 D1 单次查询结果上限 50 MB；批大小应按免费节点实际预算收紧。[Workers 限制](https://developers.cloudflare.com/workers/platform/limits/) · [D1 限制](https://developers.cloudflare.com/d1/platform/limits/)

参考（均需在实施时再次核验官方最新页面）：

- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/d1/platform/pricing/
- https://developers.cloudflare.com/kv/platform/pricing/
- https://developers.cloudflare.com/durable-objects/platform/pricing/
- https://developers.cloudflare.com/r2/pricing/
- https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/
- https://developers.cloudflare.com/billing/manage/budget-alerts/

### 13.2 Node 配置：Free Safe Mode 默认值

这些数值是**建议的软件默认限额，不是 Cloudflare 官方套餐额定上限**。初期极保守，后期用实际负载测试调整。

```toml
# 注意：实际 Wrangler vars 要么在 wrangler.toml 要么通过安装向导生成；
# 此处为配置示意，Secret 不写入仓库。
[vars]
SHARED_NODE_ENABLED = "false"         # 老用户默认关闭
SHARED_BUDGET_MODE = "free_safe"       # free_safe | custom
SHARED_R2_STORAGE_CLASS = "Standard"   # 不启用 Infrequent Access
SHARED_MAX_STORED_BYTES = "536870912"  # 512 MiB，所有 Blob+未完成保留额
SHARED_MAX_BLOB_BYTES = "1048576"      # 1 MiB/对象；压缩须先按 §7.4 验收，超限拒绝
SHARED_MAX_UPLOAD_BYTES_DAY = "33554432" # 32 MiB/天
SHARED_MAX_NEW_CANDIDATES_DAY = "50"
SHARED_MAX_PUBLIC_REQUESTS_DAY = "1500"
SHARED_MAX_R2_CLASS_A_MONTH = "5000"
SHARED_MAX_R2_CLASS_B_MONTH = "50000"
SHARED_MAX_REPAIR_OPS_DAY = "100"
SHARED_MAX_UPGRADE_TRIGGERS_DAY = "1"
SHARED_FAIL_CLOSED_ON_BUDGET_ERROR = "true"
```

**说明**：

- 默认 `personal` 不创建新共享 Blob；R2 资源未准备好也不得影响 `/sync`。
- 免费额度给**原有个人同步、用户其他 Worker/R2 Bucket 和平台误差**留下足够余量；不要用满 Cloudflare 公布的最大值。
- 默认最大对象 1 MiB 是起步保护值而非所有 Namespace 的通用标准；后续实现仅对新建/缺省配置应用新默认，不静默改写用户已保存的自定义值。更长 ASR/OCR 仅在编码通过 §7.4 验收后才可压缩。`custom` 只改变本地预算，仍受 Namespace/能力组上限约束，不能临时改 Owner；提升全网对象能力须经签名策略、兼容发布和必要的版本升级。后期可开发 chunking/streaming；不因 HTTP body 允许 100MB 就默认处理 100MB。
- 可公布节点本地 `max_blob_bytes`、`remaining_capacity_bucket`（粗略区间）用于提示和限流；它们不改变 §9.1 的 Owner 计算。已签名能力组保证基准兼容性，本地容量耗尽仅拒绝写入；不得绕开当前 Owner 把副本私自写往第三节点。大对象拒绝返回 `413 ARTIFACT_TOO_LARGE`，容量不足返回 `507 NODE_CAPACITY_EXHAUSTED`。
- `custom` 应要求用户明确确认风险；对收费或更高预算不应仅由中心下发 Signed Rules 自动抬高本地限制。
- 建议由有效本地配置和远端 Rules 取**更严格的限制**；远端规则只能降低额度，不应擅自提高用户自定上限。

### 13.3 QuotaGuard：R2 操作前原子预约，D1 自身成本单独约束

新模块 `quota/` 维护以下预算账本（建议先使用单节点 D1 的 SQLite 原子条件更新；不能仅依赖 isolate 内存变量）：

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

规则：

1. 每次**共享** API 进入时先走无存储的路由/大小过滤、基础限流与验签，再进行原子配额预约。预算拒绝也有 Worker 成本；不能靠每次拒绝继续写 D1 日志实现限流。
2. **访问 R2 前**必须已有持久账本扣除的操作预算。写入/库存以单条条件 SQL 或受支持的原子批次预约；读操作可逐次预约，或从 §13.3.1 的预扣预算块消费。没有有效预算则 fail-closed 返回 `NODE_BUDGET_EXHAUSTED` 等统一错误，**不继续触发 R2**。
3. PUT 按最大声明长度与服务端实际读入长度校验，实际 `Content-Length` 不可信；若是流式数据，应限制读取总字节数并验证 hash。
4. 无法证明远端操作没有开始时，保守地**不返还**预算，避免计费操作漏算；确认失败且未发生 R2 操作时可安全释放预约。
5. GET/RANGE/HEAD/MIRROR/REPAIR 都可能产生 R2 Class B/A 操作，**凡调用 R2 都从对应账本扣除，不只统计外部 HTTP 请求**。
6. 初始共享上传、Peer Repair、后台 `waitUntil()` 和定时任务共用同一预算，不得绕过守卫。
7. R2 空间预留采用 `stored_bytes_committed + stored_bytes_reserved + incoming_bytes <= SHARED_MAX_STORED_BYTES`；同 Hash 写入幂等去重，GC 只在确认对象真实删除后释放已提交用量。
8. UTC 天/计费周期与 Cloudflare 真实账期不一定一致；实现中应选择更保守的滚动窗口或由用户确认的 R2 账期；**软件账本只计算本项目受控请求，不代表 Cloudflare 官方账单统计**。
9. 监控指标/存储状态可能延迟；软件侧容量、Operation Budget、延迟任务上界要分开管。预算账本本身也会消费 D1 rows read/write，需计入压测。
10. 达到预算时：停止新写入、复制和修复；公开读在 R2 Class B/公共请求配额范围内继续；一旦读预算也满则拒绝共享读；**不要主动关闭 `/sync`、`/rules`**，但要承认账户级 Cloudflare 限制仍可能影响私人同步。
11. Cloudflare dashboard/S3/其他 Workers 绕过本系统代码时无法被本地 ledger 阻止，免费模式不保证账户无任何额外账单。

**库存和预约恢复必须单独设计**：容量库存跨月保留，周期切换只重置相应操作额度；跨日/月的未完成操作保留原预算归属，重试若再次调用 R2，则为新的实际操作另计额度。`operation_id` 在规定的主体/用途范围内唯一并绑定 `request_digest`，同 ID 异内容拒绝，不能把二者作为允许重复 ID 的联合唯一键。候选状态机为 `RESERVED → PUT_UNKNOWN / BLOB_PRESENT → COMMITTED`，仅在证明远端未执行时转 `CANCELLED`；不能仅因租约超时释放可能已存在的 Blob 容量。

PUT 超时、PUT 成功但 D1 提交前崩溃、D1 提交成功但响应丢失分别验证。恢复任务先在自己的预算内核对 R2 和元数据，再用 CAS 完成一次结算；Hash 已存在时共享引用只计一次库存。长期无法核对则保守占用并显示“待核对容量”，让用户手工修复，不静默清零或无限放大账本。GC 与新引用竞争时必须按 Blob 串行/CAS 协调；删除实际完成后才能释放库存，具体机制在 P3 冻结。

**D1 的成本无法靠 D1 记账实现零开销防护**。QuotaGuard 自身 SQL、nonce、索引更新、统计与失败请求都计成本；必须单独预算每条路径的查询/行读写上界，使用索引、分页和有限恢复批次。单条条件 SQL 或受支持的 `batch()` 实现原子性，不能把本节写成“任何 D1 调用之前先调用 D1”的循环保证。软件拒绝共享操作并不能阻止外部流量消耗账户的 Worker 请求额度。

响应例子：

```json
{
  "error": {
    "code": "NODE_BUDGET_EXHAUSTED",
    "message": "This volunteer node has reached its shared usage budget.",
    "retry_after_seconds": 3600
  }
}
```

客户端遇到该错误时：优先同一资源的**其他当前 Owner**；所有当前 Owner 超额则停止共享写入并转本地保存，不得自行向未知 Node 写入。

### 13.3.1 读路径写放大与严格预算的取舍（新增候选方案）

§13.12 的“避免额外统计写入”只针对独立访问日志/指标，不免除 §13.3 的预算扣除。D1 Free 限制为每日 100,000 **rows written**，不是十万条 SQL/事务；索引更新和多行语句也有成本。默认共享请求 1,500/天、Class B 50,000/月，不能仅凭 Class B 平台免费项 1,000 万/月就断言“少量读请求必定耗尽 D1”。应按 `读请求数×每次实际行写入 + 上传/nonce/Repair/恢复/索引写入` 评估读延迟和写额度，不混用节点默认预算、账户套餐上限及操作/行数。[D1 Pricing](https://developers.cloudflare.com/d1/platform/pricing/)

候选方案分两步，不为降低写放大取消计费安全：

1. **MVP 基线**可保留简单的逐操作原子预约，复用其计数器出统计；真实行写入/并发延迟不达预算时才改进，不一律禁止读路径写 D1。
2. **可验证优化**是在持久账本一次原子预扣一小块读请求/R2 Class B 许可，绑定预算周期、唯一 grant 和单一消费者，在该消费者内逐次消费。块大小、并存消费者和未使用许可总量有上限；每次真实 R2 调用仍消耗许可，含 HEAD/Range/Repair 的实际调用次数。账本中的预扣量不低于已发放许可总量；块到期不能跨周期复用。

内存只保存**已经被持久预扣的剩余许可**，不能保存全节点权威用量；isolate 重启、租约到期或发放结果不明时，未使用余额保守视为消耗，不自动归还/重新发放同一 grant。新消费者须取得独立新块；同一 grant 不得被两个 isolate 恢复消费。多机房、重复发放、周期切换和进程退出的并发证明不完整时，不启用该优化。可按需另选持久协调器，但须计入新增资源/操作费用，不能借用 Legacy DO。

仅以内存窗口、估算水位或“事后批量上报”放行 R2，无法在多 isolate/重启下保证节点自己的严格上限，不作为 Free Safe Mode 替代。估算可以用于展示，不能将软件自身的可控超支包装成已有的“账户级不可保证”免责声明。若有缓存命中且没有实际调用 R2，不扣 Class B；仍按定义处理共享请求额度及授权，不把缓存变为旁路。保守块预扣会使可用额度提前耗尽，统计须区分预扣、已知消费和未知消耗。

### 13.4 贡献者身份与 Node Identity 分离

启用共享节点后可以提供一个**长期贡献者身份**，但建议在所有者的可信浏览器/本地向导生成，而不是让节点通过 HTTP 公开一把能复制给十个客户端的私钥。

```text
Contributor Identity（属于人/贡献账户）：
   Ed25519 long-term keypair
   contributor_id = "contrib_" + random_128bit_stable_id  # 一经注册永久稳定，不再绑定公钥 Hash
   owner private key 仅由所有者本地保存和导出备份；公钥通过 key_version 可更换，贡献积分/Node/Device 关联 ID 不变

Node Identity（属于一台志愿节点）：
   独立 Ed25519 keypair
   node_id，node signing private key 仅用于 node-to-node/registration
   contributor_id 可拥有多个 node_id

Device Identity（属于一个客户端实例）：
   每个安装生成独立 keypair；device_id = hash(device_public_key)
   绑定到 contributor_id 的活跃设备数最多 10
```

**不能将 `AUTH_VALUE`、Node 私钥、Contributor 私钥、Deploy Hook URL 作为不同客户端的共享登录密码**。Contributor 公钥可以公开，但私钥不应上传 Control Plane、Node 或分发给普通客户端。

首次绑定建议流程（实现 `Owner Setup Wizard`；交互时应展示节点 URL/公钥）：

```text
用户在本地 KISS Translator 扩展/可信本地向导启用共享
    ↓ 生成 Contributor Key Pair + 本地备份提示
选择自己的 kiss-worker 节点
    ↓ 安装阶段配置专用一次性 OWNER_SETUP_TOKEN（Node Secret）
Node 验证 OWNER_SETUP_TOKEN + 防重放挑战、仅首次绑定
    ↓ Node 用 Node Key 签署 node_id ↔ contributor_id 证明
Contributor Key 对同一关联签名
    ↓ Control Plane 双向验证并登记 contributor_nodes
    ↓ 下发签名贡献者登记回执
    ↓ 设备 1 作为第一个 ACTIVE Device
```

- `OWNER_SETUP_TOKEN` 和历史 `AUTH_VALUE` 分离，并限定一次使用、短有效期、仅 HTTPS、失败限流，Node 初始化完成后销毁/禁用其校验状态。若用户没有自动安装器，需通过 Cloudflare Dashboard 手动配置一次该 Secret，不可公开无验证的 owner-claim 接口。
- Node 只上报 Node/Contributor 公钥、所有者签名和控制证明，不得上报原始 Cloudflare Token、Deploy Hook URL 或私人数据。
- Control Plane 对 Node 归属验证要避免“控制某个任意 URL 即声明拥有任意节点”；已登记 Node 必须验证当前官方证书及 Directory 认可的 Node Key，设置短时 challenge、request ID/nonce、证据到期和撤销状态。
- 初次登记不能循环依赖“节点已经在 ACTIVE Directory”。新 Node 先以 JOINING 提交公钥和双向绑定意图，中心通过绑定 `network_id/node_id/endpoint/public_key/contributor_id` 的短时挑战验证控制权，再签 Admission Certificate，最后经健康与能力检查发布 ACTIVE；已登记节点则验证当前证书和归属。JOINING 不授予共享访问权益，不能靠无限注册随机公钥取得凭证。
- 注册探测、Repair 拉取和客户端连接只允许经过策略验证的 HTTPS endpoint；禁止任意重定向、用户信息段及私网/环回/链路本地等目标，域名解析和跳转阶段均重新检查，防止 SSRF。托管域名范围与合法第三方节点接入规则在 P4 冻结。
- 重新部署/丢失节点时：Contributor Identity 不变，可绑定新 Node；所有者丢失其**唯一**私钥时，需要可信恢复/轮换流程，不能通过“知道 Node URL”自动接管贡献积分。

### 13.5 每个 Contributor 身份最多绑定 10 个 ACTIVE Device Identity

**定义**：一个 `contributor_id` 在 Control Plane 全网最多持有 10 个 `ACTIVE` Device 绑定；同一身份控制多个 Node 时不翻倍。每个浏览器 profile、移动设备或重装实例都视为一个独立 Device。一个设备可以单独被 `REVOKED`，撤销后释放名额（撤销前旧 Token 仍可能在 TTL 内有效，需短期 Token 和在线撤销策略）。

这是**登记身份数限制**，不是物理设备数或同时在线连接数保证。可导出的 Device 私钥被克隆后，多个实例可表现为同一个 Device；MVP 未采用硬件证明或在线租约，因此不作物理设备限制保证。撤销后立即补位时，旧凭证仍可能在 §13.13 的残存窗口内工作，因此也不承诺“任意时刻严格只有十个实例可访问”。界面使用“活跃设备授权 3/10”，明确撤销生效边界。

推荐 D1 Schema：

```sql
CREATE TABLE contributors (
  contributor_id TEXT PRIMARY KEY,
  current_key_version INTEGER NOT NULL DEFAULT 1,
  auth_epoch INTEGER NOT NULL DEFAULT 1 CHECK (auth_epoch >= 1),
  recovery_public_key TEXT, -- 可选离线恢复公钥；绝不保存恢复私钥
  state TEXT NOT NULL CHECK (state IN ('ACTIVE','SUSPENDED','REVOKED')),
  created_at INTEGER NOT NULL
);
CREATE TABLE contributor_keys (
  contributor_id TEXT NOT NULL,
  key_version INTEGER NOT NULL,
  owner_public_key TEXT NOT NULL UNIQUE,
  state TEXT NOT NULL CHECK (state IN ('ACTIVE','RETIRED','REVOKED')),
  activated_at INTEGER NOT NULL,
  retired_at INTEGER,
  PRIMARY KEY (contributor_id, key_version),
  FOREIGN KEY (contributor_id) REFERENCES contributors(contributor_id)
);
CREATE TABLE contributor_key_rotations (
  rotation_id TEXT PRIMARY KEY,
  contributor_id TEXT NOT NULL,
  old_version INTEGER NOT NULL,
  new_version INTEGER NOT NULL,
  reason TEXT NOT NULL,
  nonce TEXT NOT NULL UNIQUE,
  requested_at INTEGER NOT NULL,
  applied_at INTEGER,
  audit_digest TEXT NOT NULL
);
CREATE TABLE contributor_nodes (
  contributor_id TEXT NOT NULL,
  node_id TEXT NOT NULL UNIQUE,
  verified_at INTEGER NOT NULL,
  binding_signature TEXT NOT NULL,
  PRIMARY KEY (contributor_id, node_id)
);
CREATE TABLE contributor_devices (
  contributor_id TEXT NOT NULL,
  device_id TEXT NOT NULL,
  device_public_key TEXT NOT NULL,
  state TEXT NOT NULL CHECK (state IN ('ACTIVE','REVOKED')),
  bound_at INTEGER NOT NULL,
  revoked_at INTEGER,
  PRIMARY KEY (contributor_id, device_id)
);
CREATE INDEX idx_active_devices
  ON contributor_devices(contributor_id, state);
```

绑定时必须做**服务端事务级原子校验**，不能客户端先 `GET count` 然后再 `POST bind`。下例是执行顺序说明，不是可以在 D1 手写 BEGIN/COMMIT 的代码：

```text
SQL 外：验证 Owner 绑定意图签名、短时挑战和新 Device PoP
SQL 原子条件：Contributor 为 ACTIVE，Key 版本/auth_epoch 未变化，挑战未消费
  已 ACTIVE 且同一授权意图：幂等确认
  新增或重新激活：仅 ACTIVE count < 10 时生效，并原子消费挑战
使用单条条件 SQL/有约束的 batch 提交设备、挑战与审计；检查受影响行数
条件不满足：返回确定错误，不提交任何依赖的成功记录
```

可采用单条 `INSERT ... SELECT ... WHERE (SELECT COUNT(*) ...) < 10` + 约束/事务，在 D1 实际 SQL 语义下验证 2 个并发请求争抢第 10 个名额时只有一个成功；**不要以代码伪事务/先查后写代替真实原子语义**。

签名/挑战可在 SQL 外验证，但绑定提交仍需原子确认 Contributor 状态、Key 版本、挑战未消费和席位数，并消费挑战；版本变化时拒绝重试。重新激活 REVOKED Device 也占席位，必须与新绑定走同一规则，不能用无条件 UPSERT 绕过上限。§8.3 的“零行更新不自动回滚”同样适用。

设备注册不传 Contributor 私钥。推荐让 Owner 扫码确认/签署新设备公钥，得到一次性 Owner Authorization；设备用自己的私钥回应短时 challenge。Control Plane 随后签发针对 `device_id`、特定 `contributor_id`、Namespace/Scopes 和期限的 Capability Token。Token 不应默认允许修改 Node 配置、执行 Deploy Hook 或影响私人同步。

建议接口（后续 `docs/api.md` 冻结；Key 轮换与本机统计追加见 §13.11～§13.13）：

```http
POST   /v1/contributors/register
POST   /v1/contributors/nodes/link
POST   /v1/contributors/devices/challenge
POST   /v1/contributors/devices/bind
GET    /v1/contributors/me/devices
DELETE /v1/contributors/me/devices/{device_id}
GET    /v1/contributors/me/entitlements
```

设备撤销后应使新 Token 立即拒签；已签发凭证按 §13.13 的统一 TTL 和撤销快照策略失效，不另承诺所有旧 Token 都能在 15 分钟内撤销。高风险管理动作一律在线核对撤销，或使用有严格新鲜度上限的签名快照，过旧即拒绝。设置绑定变更频率限制（候选值每天最多 5 次），抑制频繁替换授权；它不能消除旧凭证残存窗口。

### 13.6 贡献记录与后期特权（先记录、后上线权益）

权限模型：**Node Owner 的贡献资质独立于当前是否正在使用某台客户端**。

```text
Contributor ID
    ├── node A / node B （归属证明）
    ├── Device 1…10（客户端授权）
    ├── verified uptime / successful repair / stored bytes（可信贡献记录）
    └── signed entitlements（后期可选权益）
```

最低限度在 Control Plane 追加：

```sql
CREATE TABLE contributor_credits (
  id TEXT PRIMARY KEY,
  contributor_id TEXT NOT NULL,
  node_id TEXT NOT NULL,
  period_start INTEGER NOT NULL,
  period_end INTEGER NOT NULL,
  verified_uptime_seconds INTEGER NOT NULL DEFAULT 0,
  verified_requests INTEGER NOT NULL DEFAULT 0,
  verified_repairs INTEGER NOT NULL DEFAULT 0,
  source_version INTEGER NOT NULL,
  attested_at INTEGER NOT NULL
);
CREATE TABLE contributor_entitlements (
  contributor_id TEXT NOT NULL,
  entitlement TEXT NOT NULL,
  valid_from INTEGER NOT NULL,
  valid_until INTEGER,
  issued_by TEXT NOT NULL,
  PRIMARY KEY (contributor_id, entitlement)
);
```

后期的特权可以是：更高 Shared Artifact 上传额度、优先质量审核、可信 Contributor 徽章、提前体验新 Namespace、特定公开功能的更高额度等。**不得因为贡献者权益，就擅自提高他自己的 Cloudflare 节点预算，更不能允许账号权益覆盖 `SHARED_MAX_STORED_BYTES` 等用户本地硬限额。**

`node_id` 自报在线时间/修复次数不能直接作为可兑换权益的可信积分；应由 Control Plane 对随机健康探测、交叉节点回执、有效服务统计和异常检测做校验。CPU/R2 本地费用属于节点所有者，贡献收益是项目内权益而非法律意义的付款承诺。

### 13.7 费用/设备错误码与用户界面

Node：`NODE_BUDGET_EXHAUSTED`（429）、`NODE_CAPACITY_EXHAUSTED`（507）、`ARTIFACT_TOO_LARGE`（413）、`SHARED_NODE_DISABLED`（503）。

Control Plane：`DEVICE_LIMIT_REACHED`（409）、`DEVICE_REVOKED`（403）、`OWNER_PROOF_INVALID`（403）、`CONTRIBUTOR_SUSPENDED`（403）、`NODE_OWNERSHIP_NOT_VERIFIED`（409）。

设置界面最少显示：共享开关、当前安全模式、用户设置的 Shared 存储上限、已计账 Shared 存储、候选贡献量、设备已用席位（如 3/10）、设备撤销入口、Identity 备份状态、Cloudflare R2 独立计费风险和 Dashboard 使用量链接。

### 13.8 对 Legacy 数据与零成本的承诺边界

- `/sync`、`/rules`、`AUTH_VALUE`、`SYNC_OBJECT` 和旧 KV 懒迁移不得接入 Contributor Auth，也不迁移私有数据到公开 R2。
- Shared Budget 满后只暂停 Shared API、复制、修复，不主动改变 Legacy 登录与同步协议；但 Cloudflare 的**账户级** Workers/DO/D1 限制、误操作或 R2 其他资源消费仍可能影响整个账户。
- 在云平台没有提供账户级硬预算封顶的维度，不得在 UI 宣称“保证零费用”。
- 部署向导必须要求用户阅读 R2 订阅行为，Cloudflare Free 与付费账户均可使用 `free_safe` 预算档案。

### 13.9 安全与容量验收测试（必须）

1. 未启用共享时绝无共享 R2 PUT，Legacy `/sync` 照常工作。
2. 连续/并发 PUT 争抢最后 1 MB 容量，至多一个成功，无负容量、无超预留。
3. Class A/B / repaired reads 账本耗尽时，相应共享操作拒绝；`ctx.waitUntil` 不绕过 Guard。
4. 默认 identity 编码严格执行 1 MiB Blob 限制：恰好 1 MiB 且其余验证通过可接纳，1 MiB+1 字节及以上返回 413；实际流入字节也受限，不能只相信 Content-Length。若启用 gzip，额外验传输/解压大小、压缩比和结构复杂度，超限尽早拒绝。压缩能力未经 Free CPU/内存实测不得开放；失败不影响旧同步。
5. R2 操作失败不会错误释放已经可能产生的计费预约；孤儿 Blob 有清理计划。
6. 10 个 Device 正常注册，第 11 个必须返回 409；并发两请求争抢最后席位仍只能绑定一个。
7. 撤销第 3 个 Device 后可以新增一个；被撤销设备不能领取新 Token，旧 Token 到期前的窗口有明确边界。
8. Node Key 无法伪造 Contributor Owner 签名，其他人的 Node 也不能冒名绑定贡献者。
9. Contributor 私钥不出现在 Control Plane/Node/其他设备存储、日志、响应中；Identity 丢失/恢复/轮换流程经测试。
10. 贡献权益只能提高**该 Contributor 在项目中的服务权限**，不能提高志愿节点本地 Cloudflare 用量预算。
11. UTC 日/月切换不清零永久容量；跨周期预约、PUT 结果未知及各崩溃点重试不产生负库存、重复结算或错误释放。
12. 条件 SQL 零行更新、并发重新激活 Device、Key 轮换与绑定竞争不能留下越权审计记录或超出十个 ACTIVE Identity。

### 13.10 最低限度可观测性

```text
Legacy:
  sync_requests, sync_success, sync_conflict, sync_legacy_kv_migration,
  rules_requests, rules_errors
Shared:
  resource_hit, resource_miss, candidate_submit, candidate_rejected,
  blob_write_bytes, r2_class_a_reserved, r2_class_b_reserved,
  stored_bytes_committed, stored_bytes_reserved, budget_denials,
  replicate_success, repair_success, repair_failed
Contributor:
  contributor_registered, node_owner_linked, device_bind_success,
  device_bind_limit_rejected, device_revoked, entitlements_issued
Control:
  active_nodes, suspect_nodes, memberships_published,
  nodes_by_version, rollout_success, rollout_failure
```

日志绝不记录私人同步正文、`OWNER_SETUP_TOKEN`、完整 URL query、Auth/Header、Deploy Hook、任意签名私钥。

---

### 13.11 Contributor Key 轮换、恢复和旧同步密钥隔离（v3.2，MUST）

**重要修订**：v3.1 的 `contributor_id = hash(owner_public_key)` **废弃**。`contributor_id` 是注册生成的不可变随机标识，`contributor_keys` 保存版本化公钥，历史贡献记录外键只依赖 `contributor_id`，不能因轮换而改变或重算。

**情形 A：旧私钥仍在（正常轮换）**：

```text
Owner 本地生成新 Ed25519 Key Pair
  → POST /v1/contributors/me/rotate/challenge
  → 构造 ROTATE {network_id, contributor_id, old_key_version, new_public_key,
               nonce, not_before, expires_at}
  → 旧私钥签 ROTATE + 新私钥签 possession proof
  → POST /v1/contributors/me/keys/rotate
  → Control Plane 校验双签名、时间窗、nonce、身份状态、版本 CAS
  → D1 原子更新 current_key_version + 归档旧公钥 + rotation audit
  → 返回官方签名 Rotation Receipt；Owner 本地备份新 Key
```

**仅情形 A 的正常轮换**保留同一个 `contributor_id` 的 Node 归属和最多 10 个 ACTIVE Device；已有短期 Token 最多在有效期内继续有效。若轮换原因涉及丢失/泄漏，应进入 B/C 的授权重置，不能用“正常轮换”保留可疑授权。旧公钥保留供历史验真，不得签新管理动作；签发新设备凭证绑定正确的新 Key 版本及授权代次。**不自动更换 `AUTH_VALUE`**。

**情形 B：旧私钥丢失（恢复）**：首次创建身份同时生成另一把离线 `Recovery Key`（建议独立公钥，保留 `recovery_public_key`，绝不存恢复私钥）。流程 `POST /v1/contributors/recover/start` → 冻结敏感操作 → 恢复 Key 签名挑战 + 新主 Key PoP → 延迟生效/向现存设备发送异常提醒 → 管理端审计 → 签发 Recovery Receipt。**若既无旧主私钥也无恢复材料，严禁仅靠 `/sync` 密码、Node URL、Cloudflare 部署名、邮箱文本来自动认领旧 Contributor；必须重新开户或经明确独立高保证人工流程。**

**情形 C：疑似泄漏（应急）**：将旧 Key 标为 `REVOKED`，撤销关联 Owner 会话，冻结敏感授权动作，发布高优先级签名撤销记录。数据面普通短期读凭证可失效稍慢，但 `device:bind`、`node:link`、`key:rotate` 等管理操作必须在线确认或核验足够新的撤销快照。

**B/C 的安全默认：撤销全部现有设备并重新授权。** 主 Key 丢失无法证明未被窃取，攻击者也可能已用它绑定独立 Device Key；仅换 Owner Key 或撤销 Owner 会话不足以清理这些授权。恢复执行应原子推进 Contributor 的 `auth_epoch`（或等价授权代次）、撤销所有现有 Device/Owner 会话及设备管理 grant，并归档审计；新主 Key 再逐个验证 Device PoP、重新绑定。十个 ACTIVE Identity 上限仍生效，不创建新 Contributor ID，不清除贡献历史。保留全部设备只适用于无泄漏迹象的正常轮换，不能作为恢复流程默认值。

Capability 和 Node Owner grant 须绑定授权代次；Node 用足够新的官方签名状态/撤销记录识别失效，防止旧设备或旧 Owner Key 的派生授权在恢复后继续续签。离线读写仍有 §13.13 的既有 Token 残存窗口，不宣称重置后旧请求立即全网失效；高风险管理状态过旧即拒绝。现存 Node 关联保留作历史，但敏感 Owner 权限及可疑新增关联进入复核，重新验证节点控制权后才重新授权，不能由泄漏主 Key 预先绑定的恶意 Node 自动获得新管理权限。

恢复开始的冻结必须先验证 Recovery 签名/授权挑战，并限流、可审计；匿名调用 `/recover/start` 不得冻结受害者身份。恢复完成的 Key、授权代次、撤销与审计提交须具备 CAS/幂等语义；并发绑定与续签不能跨越重置产生有效旧代次凭证。是否更换 Node 私钥取决于它是否也泄漏，属于独立流程，不因 Contributor 恢复自动删除节点数据。

**Legacy `AUTH_VALUE` 完全独立**：

| 凭据 | 私有 Sync | Contributor Owner | Shared 读写 | Node 状态统计 |
|---|---|---|---|---|
| `AUTH_VALUE` | ✅ 保持旧规则 | ❌ | ❌ | ❌ |
| Contributor Private Key | ❌ | ✅ 签敏感管理动作 | ❌ 不直接送到节点 | 可为设备授权 |
| Device Private Key + Official Capability | ❌ | 仅已授权管理 scopes | ✅ | 有 `node:stats:read` 才可 |
| Node Private Key | ❌ | 仅归属证明 | 仅 Peer-to-Peer | 仅签自己节点数据 |
| `DEPLOY_HOOK_URL` | ❌ | ❌ | ❌ | ❌ |

UI 必须分开命名：“个人同步密钥（旧 AUTH_VALUE）”、“节点贡献者身份（长期，需备份）”、“设备授权”、“网络访问凭证”；任何“重置 Key”按钮都要显示正在更换的是哪一类，禁止一个按钮连带重置所有凭据。

API 草案：

```http
GET  /v1/contributors/me/keys
POST /v1/contributors/me/rotate/challenge
POST /v1/contributors/me/keys/rotate
POST /v1/contributors/recover/start
POST /v1/contributors/recover/complete
POST /v1/contributors/me/keys/revoke
```

Key 生命周期验收：正常轮换只允许一次版本 CAS 成功并保留合法设备；B/C 恢复撤销包括攻击者在事前绑定的 Device，重新绑定后不超十席；旧授权代次/派生 grant 禁续签，残存 Token 窗口有界；匿名恢复不冻结身份；贡献历史和 ID 不变；断线重试幂等，Recovery Key 不能用于 `/sync`，恢复失败时身份不可被接管。

### 13.12 节点所有者可直接查询本节点用量（v3.2，MUST）

**不建议中心持有所有节点详细使用记录。** 使用 KISS Translator → 节点管理页面直连其拥有的 Worker，依据设备的 Owner 授权查询本地状态：

```text
KISS Translator (Device Key + short-lived Capability)
  → GET https://<your-worker>/v1/node/me/stats
  → Node 本地验证 Proof-of-Possession + scope=node:stats:read
  → Node D1 存储的预算/统计快照（不调用 Control Plane）
  → optional Node Signature 保护响应完整性
```

**不要把 Contributor 长期私钥作为 HTTP `Authorization: Bearer <private-key>`**。允许通过经 Owner Key 签发的独立有限期 Node Owner Capability 或经官方授权的 Device Capability 访问，`aud` 绑定指定 `node_id`；校验当前 Owner Key 版本、`auth_epoch` 与足够新的签名归属/撤销证明。正常历史归属证明不能让恢复前的旧 Owner grant 继续获得管理权。

推荐响应（字段/单位以后在 `docs/api.md` 固定）：

```json
{
  "node_id": "node_123",
  "network_id": "kiss-artifact-prod-v1",
  "snapshot_at": 1791720000,
  "status": "ACTIVE",
  "software_version": "1.0.0",
  "quota_mode": "free_safe",
  "shared_enabled": true,
  "stored_bytes_estimated": 10485760,
  "storage_limit_bytes": 536870912,
  "request_count_today_estimated": 120,
  "r2_class_a_month_reserved": 50,
  "r2_class_b_month_reserved": 900,
  "d1_rows_written_today_estimated": 500,
  "repair_attempts_today": 12,
  "repair_succeeded_today": 10,
  "resource_count": 42,
  "candidate_count": 108,
  "owner_contributor_id": "contrib_example",
  "billing_is_exact": false,
  "data_source": "node_local_quota_ledger"
}
```

**不得误导**：本地估算只能显示该 `kiss-worker` 的受控代码路径，并不等于 Cloudflare 账户正式计费用量或准确账单；官方 Dashboard 才显示账户级真实消费。本机 `QuotaGuard` 必须满足 §13.3/§13.3.1 的原子预约或持久预扣约束；高频统计复用这些计数器、批量/低频聚合，避免每个 GET 再额外写一条独立统计日志。“不额外写统计”不等于“读操作不记预算”。

分级展示：当前模式、Node 在线状态、存储使用、共享 GET/PUT/Repair 次数、当日/当月使用率、最大 Blob、近期待修复数、版本和升级状态；默认不得展示私人 `/sync` 数据、原始记录或 Secret。

接口草案：

```http
GET /v1/node/me/stats
GET /v1/node/me/budget
GET /v1/node/me/status
GET /v1/contributors/me/nodes   # 可从官方节点名录低频获取，不返回每个节点的高频用量
```

若一个 Contributor 有多个 Node：KISS Translator 使用官方 Directory 缓存发现关联 Node，**逐个直连**读取，不允许中心变成所有 Node Usage 的反向代理。

### 13.13 初期仅持有 Key 的客户端可使用网络（v3.2，MUST）

**这是对旧文档“Anonymous Reader”规则的明确覆盖**：Phase-1 网络必须 `SHARED_NETWORK_ACCESS_MODE=key_required`，全部 Shared `GET/HEAD/LIST/Candidate/BLOB/PUT/Score` 数据路径都先认证，**默认不支持匿名读**。Legacy `/sync`/`/rules` 保持原口令鉴权，不需要网络 Key。`/v1/health` 可只返回最小状态，不含任何私有统计或可枚举 Candidate 的信息。

**有 Key，不等于任意生成一把 Key 就能进网**。Network Access 的准入来源只能是：（a）拥有经过官方登记与证明的 Contributor，并把客户端绑定至 10 个 Device 席位之一；（b）经官方签发的短期邀请凭据（后期独立席位政策）。MVP 可先只支持 (a)；正式开通普通非节点用户另设策略，不得默认“随机公钥即获准入”。

**客户端真正持有**：独立 Device Private Key + 官方短期 Signed Capability Token，Client Owner Key 只用于初始授权/管理动作。为防止恶意志愿 Node 偷用别人的 Bearer Token，强制设备 PoP：

```text
Authorization: SAN-Capability <compact_token>
X-SAN-Time: <unix_seconds>
X-SAN-Nonce: <unique_request_nonce>
X-SAN-Body-SHA256: <sha256_of_exact_request_body_or_empty_body>
X-SAN-Signature: <DeviceKey.signature_of(purpose, network_id, target_node_id, canonical_target_uri, method, query_hash, body_sha256, timestamp, nonce, token_hash)>
```

签名 input 使用明确的 length framing/JCS，禁止直接拼接易歧义文本。Node 校验官方 Auth Root 签名、`network_id`、`aud`、`scope`、`exp`、绑定的 Device 公钥、PoP、timestamp 时间窗及写入 nonce。Capability 的设备标识与 PoP 公钥必须匹配；不同用途的管理/上传/Peer 签名不能互换。

**跨节点防转用**：即使 Capability 的 `aud` 为整个 Artifact 网络，每次 PoP 也必须绑定本次 `target_node_id` 及从已验 Directory 取得的目标 URI（包括 scheme、host、port、path）；B 收到的签名转发 C 必须失败。客户端改试 C 时生成新 PoP。明确默认端口、转义路径、重复 query 参数/排序、空正文 Hash 和 Header 编码的规则及测试向量，不允许各端自行规范化。认证请求不自动跟随跨 origin 重定向。可参考 [RFC 9449 §4.2–4.3](https://www.rfc-editor.org/rfc/rfc9449) 的目标 URI/方法绑定思想；本协议另有正文和 query 绑定，不能宣称因此已完整实现标准 DPoP。

对于 GET/HEAD/Range 也校验 PoP；Range 等会改变操作成本的 Header 应纳入冻结的签名输入，避免节点篡改请求范围。写入 nonce 去重必须持久且原子，并与业务幂等记录协调；客户端重试使用新 nonce 和同一业务操作 ID。轻度只读重复可接受的时间窗/缓存范围在 P2 明示，不承诺 GET 绝对单次执行。大正文先验 Header 声明的 Hash 签名及大小，再在有界流中复算实际正文 Hash，不能无预算读取无限内容；上例携带字段及大小写/编码需进入 fixtures。不得在 URL query 上传 Token、长期私钥或旧同步密码。

**统一有效期候选基线（P2/P6 待冻结）**：读 Capability ≤24 小时，普通写 Capability ≤2 小时，管理 Capability ≤15 分钟且管理操作仍核对在线状态或足够新的签名撤销快照。Token 类型或组合 scope 取最严格期限，过期前随机抖动续签并缓存。Node 离线验签减小中心调用；普通数据路径不逐请求访问中心。

设备撤销立即拒签新 Capability；旧读/写凭证在无法取得新撤销信息时，最坏可残存到各自 TTL（另计有限时钟容差）。重大事件发布签名 revocation delta；其版本、防回退、最大允许陈旧时间和获取失败策略必须冻结并实测。不得把“短期管理凭证 15 分钟”宣传成全网所有读写凭证 15 分钟撤销。凭证、当前目录或必需的撤销快照过期后，对应操作拒绝；**不采用匿名 fallback**。

Node 必须区分官方 Client Capability 和 Peer Node Certificate，两者不可互相替代。建议错误码：`NETWORK_KEY_REQUIRED`(401)、`NETWORK_KEY_INVALID`(401)、`NETWORK_ACCESS_DENIED`(403)、`DEVICE_PROOF_INVALID`(401)、`DEVICE_REVOKED`(403)、`CAPABILITY_EXPIRED`(401)、`NETWORK_ID_MISMATCH`(403)。

### 13.14 控制面轻量化与扩容路线（v3.2，MUST/SHOULD）

**设计目标**：Artifact 正文、Candidate 列表/默认读取、Blob 存储、单节点额度/统计、Resource 级 HRW 与增量 Repair 全部在节点/客户端完成，不触发 Control Plane。中心只维护身份/能力签发、Node Admission、节点目录与灰度发布、规则签名、有限的信誉/治理聚合。

| 操作 | MVP 请求路径 | 中心参与频率 |
|---|---|---|
| Resource GET/Candidate switch/Blob GET | Client → Owner Node | **0** |
| Candidate Submit/普通复制/修复 | Client → Owner → Owner Peer | **0**（凭证已签发） |
| Node stats/budget | Client → Owner Node | **0** |
| Directory | 签名快照 / KV / HTTP 缓存、客户端本地缓存 | 按版本或过期刷新，不逐请求中心 D1 |
| Capability 获取/续签 | Client → Control Plane | 首次/过期前，按 scope 和 TTL 抖动 |
| Node 注册/状态变化 | Node → Control Plane | 首次、低频 heartbeat、异常时探测 |
| Namespace / Rules / Release | Control Plane → 签名静态快照 | 发布时写入，读侧缓存 |
| 投票/评分 | Node 收集可验证事件 → 有界聚合 | **不每票触发中心 D1 写入**；MVP 可只用本地保守得分 |

**按免费额度做容量预算，而非口头承诺**。官方 Workers Free 目前为 **100,000 请求/天**；10,000 Node 若每 15 分钟向中心 heartbeat 一次，将有 `10,000 × 96 = 960,000` 请求/天（尚不含认证），远超 Free。每 6 小时仅 40,000 次/天，但健康收敛明显变慢；因此不能简单“把心跳调到 6h”然后宣称系统还能快速故障发现。（以上为规划容量估算，并非已实现的性能承诺。）

认证负载须单独计算，不能只按 Node 心跳估算。令 `N` 为节点数、`D` 为实际活跃 Device 数、`h` 为心跳间隔小时、`Tr/Tw` 为读/写凭证有效小时、`fw` 为需要持续写授权的设备比例，则每日请求近似为 `N×24/h + D×24/Tr + D×fw×24/Tw + 目录刷新/注册/撤销/治理等请求`；按需续签会降低实际量，合并签发则应按组合 scope 的更短 TTL 重算，不能重复使用较乐观假设。缓存命中并不自动代表没有 Worker 调用。

例如 10,000 Contributor 各有 10 个活跃 Device 时 `D=100,000`，按最长 24h 读凭证仍约 100,000 次续签/天；若全部持续写入、写凭证为 2h，还会有约 1,200,000 次写续签/天，不能在 Workers Free 内承载。读写分签时才按两项相加；MVP 应根据实测给出准入容量，而非宣称万节点/十万设备免费可用。D1 每路径行读写、KV 每日写额度、Directory 变更频率及带宽/快照大小也需单列预算。

**具体建议**：

1. MVP 采用较低频、自适应 + 随机抖动 Node 心跳（例如 30–120 分钟），并将 `ACTIVE/SUSPECT/DEAD` 的过渡阈值与心跳周期关联；不按每次 API 请求上报健康。
2. 用客户端本地 timeout/fallback 完成大部分可用性处理；Node 自报状态只能作为线索，状态转移需要中心采样探测或多源观察，避免恶意节点反复改变 Membership。
3. Directory/Namespace/Rules 使用**按 Epoch/Version 固定 URL 的不可变签名快照**，客户端设置 ETag / Cache-Control / last-known-good；KV 指针最终一致，必须明确旧值、miss cache 与紧急吊销边界。签名快照静态服务可迁移至 GitHub/jsDelivr 或其他 CDN，但不能假定动态写入可以使用静态 CDN。
4. Node 不在中心登记每条 Candidate/Blob；投票事件先由 Node 验签、去重并批处理摘要或 signed deltas，中心只做低频治理聚合；扩容时可用按 Namespace/Resource Hash 的独立 Ranking Indexer 或 Durable Object 分片替代单个 D1 热点。
5. 令牌续签在客户端缓存，未过期不调用中心；多设备各自独立随机抖动，中心验证限流、批量状态查询，避免同时续期尖峰。
6. 官方中心 D1 表的写入频率必须设置 SLA/预算；监控 CPU、请求量、D1 rows read/write、KV 操作、签发成功/失败。**变更免费额度配额是产品运营决策**，升级到付费账户或迁移平台需经人工授权。
7. 将中心数据持久层封装为 `ControlRepository`，Auth Issuer、Directory Publisher、Release Service、Namespace Registry、Vote Aggregator 解耦；对外 API、签名 Canonical Payload、Resource ID/HRW 不依赖 Cloudflare。未来可迁移到 Docker + SQLite/PostgreSQL、Deno Deploy + DB、或分拆控制面服务；公钥与旧 `network_id` 迁移须用可信签名公告，不能偷换中心。
8. 明确容量红线：如连续 7 日预测超出免费 Worker 请求预算 70%、控制面 D1 热点逼近单库可接受延迟或健康/鉴权队列积压，暂停新功能、降频、扩大缓存、拆分服务/更换托管；不要等到撞免费限制才处理。

**验收容量测试**：用模拟 100 / 1,000 / 10,000 节点及不同活跃设备/写入比例计算心跳、续签和撤销负载；并发 100/1,000 客户端直接 GET 时中心请求数不随之增加；中心宕机时仅在 Token、当前目录及所需撤销信息均有效期间继续服务，任一必需证明过期则拒绝。大规模 Directory 需评估快照体积、验签和 HRW(N) CPU；不同 Resource 的标准 HRW 通常仍需扫描候选集合，缓存已验证集合并不能消除该成本。分片或缩小放置组会改变协议，必须版本化并提供新 fixtures，不能未经验证宣称复杂度已消除。

### 13.15 是否迁移 TypeScript（v3.2，定稿建议）

**建议：新模块全面使用 TypeScript、Legacy JS 渐进迁移**，而不是为改语言先重写整个稳定的同步服务。

- `apps/control-plane`、`packages/protocol`、`packages/auth`、`packages/crypto`、`packages/placement`、`packages/client-sdk`、`namespaces/*`、新 `apps/node/shared/*` 使用严格 TypeScript。
- `SyncObject` 与现有 `/sync`、`/rules` 处理器保留已有行为；只有 Golden Tests 和兼容迁移充分通过后才逐文件改为 `.ts`，不改旧盐/响应/DO Class Name/Binding。
- 保留 Go/Docker 老后端 Go 语言，不为统一 TS 而删除。Shared Node 的 Go 实现未来基于跨语言 protocol fixtures。
- 严格开启 `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`（前期依包逐步），跑 `tsc --noEmit`、ESLint、Vitest、Wrangler typegen；Worker 使用 `wrangler types` 生成实际 bindings 的 `Env` 类型。<https://developers.cloudflare.com/workers/languages/typescript/>
- **TS 是编译期类型安全，不能代替网络请求 Runtime Validation**。跨 Worker 数据、用户 JSON、Signed Manifest 必须 JSON Schema / Zod / 手写 Validator 在运行时校验；优化 bundle 体积和 Worker Free CPU（10ms/请求）；新包不得把 Node.js-only 依赖直接引入 Worker。
- TS-only 重构 PR 要求 wire-format snapshot tests 不变，迁移进展可以逐模块推进，不阻挡 P0。

### 13.16 新增/升级 Namespace 的 API 与迁移计划（v3.2）

接口草案：

```http
GET  /v1/namespaces/catalog                # 可缓存的签名 Registry
GET  /v1/namespaces/{namespace_id}/schema  # 不提供可执行代码
GET  /v1/namespaces/{namespace_id}/compat
POST /v1/admin/namespaces/propose         # 后台受限
POST /v1/admin/namespaces/publish         # 后台受限
```

新 Namespace 发布前必须：规范化 golden vectors → Candidate validator → 压力/配额评估 → 旧 Node 非法写失败/读取降级 → 签名发布 → canary → 受控开启新写入；兼容/迁移映射默认不自动重写 R2/旧 Candidate 内容。Namespace 删除需经过 Deprecation、Read-only 和明示 GC 策略。

### 13.17 v3.2 新增端点与数据表最小清单

**Control Plane D1**：`contributor_keys`、`contributor_key_rotations`、`contributor_recovery_keys`（可选，公钥为主）、`device_capability_issuance`（可仅记录撤销/审核记录，非每次签发日志）、`node_admission_certificates`、`revocations`、`namespace_versions`、`network_trust_manifests`。当前仓库尚无已发布的共享 D1 migration。首次交付验证空库建表；从实际发布的首版起，使用版本化增量 migration 验证升级。`IF NOT EXISTS` 会保留旧表结构，新增列或约束需要显式迁移。

**Node D1**：`node_usage_snapshot`（粗统计）、周期预算/永久库存/操作预约及可选读预算块（见 §13.3）、带版本/授权代次和期限的 `node_owner_grants_cache`、`nonce_replay_window`（写操作使用）、Submission 接纳证据/签名状态事件、交接与带租约的 Repair 进度、本地不接纳策略，以及完整部署指令状态。表名可调整，不能因为示例 SQL 未列出就省略安全状态；`namespace_capabilities` 可选。Control Plane 的 Contributor 授权代次及恢复审计也须按 §13.11 持久化。

**客户端设置**：`legacy_sync_secret`（仅对接旧 `AUTH_VALUE`，保持老存储语义）、`contributor_id`、`contributor_owner_key_ref`（仅可信端/安全仓）、`device_id`、`device_key_ref`、`network_access_capability`（短期）、`owner_nodes[]`、`network_trust_version`；不得把身份私钥以普通字符串同步到 Legacy `/sync` 内容。

---

## 14. Go / Docker 后端策略

现有 `main.go`、`Dockerfile`、`docker-compose.yml` 不应被删除。它是 Cloudflare 外的既有用户能力，也是未来多平台节点的自然起点。

- **阶段一**：Go 文件留在根目录，保留 `APP_KEY`、`APP_DATAPATH`、Compose 卷和现有构建入口。以后若有明确迁移任务，再一并验证 Dockerfile、根目录构建上下文、Go 模块位置和双架构镜像工作流。
- **阶段二（后续）**：以 `docs/protocol.md` 为依据实现 Go 版本 Artifact SDK/Node，存储适配 SQLite + 文件系统；共享相同的规范化测试向量。
- 不强求 TS 与 Go 逐行同构；要求线协议、签名、Hash、HRW、错误码兼容。
- 未来可添加 R2/S3、Blossom、IPFS 或其他 Blob adapter，但首版不得因此推翻 D1/R2 实现。

---

## 15. 开发分期：每阶段必须可验收

**当前阶段仅做文档验证。** 以下 P0–P10 是未来计划。P0 只依赖旧同步基线；P1 保持兼容，P2 按首个试点逐项冻结协议。§18 的选择由其依赖阶段评审并记录。首个可独立交付的任务及本地、云端验收分界见[启动任务卡](development-start.md)。

**鉴权依赖前置**：P2 定义并验证 Capability/PoP/授权代次与中间件接口；P3 的 Shared 路由从首个 CRUD 起就经过该校验链，用独立 dev 根签发的测试凭证验收，不先做匿名端点再补鉴权。P4/P6 再接正式 Issuer、Node 准入、Contributor/Device 生命周期。测试凭证或 fixture 注入只能存在于显式 dev 网络/隔离配置，生产缺凭证/信任根即闭锁；P5 同样不允许绕过认证测试。阶段编号不代表鉴权必须等 P6 才开始。

### P0 — 基线备份、旧协议冻结（阻断项）

**产出**：基线说明、Golden Tests、升级操作与回滚说明。  
**任务**：冻结 `src/index.js` / Go 的行为、密码盐、API 形状、DO class、KV 懒迁移、时间戳逻辑；创建隔离测试环境。  
**验收**：现有 Vitest 全绿 + Go Tests 全绿；人为生成旧 KV 记录后升级仍可取回；并发乱序不回退；隔离云端升级验证作为独立 E2E 证据，不将 Golden Tests 等同于“100% 端到端覆盖所有风险”。\
**回滚**：恢复代码版本，数据布局不变。  
**禁止**：本阶段加入公开 Artifact API、变更资源 ID 或清理 DO/KV。

### P1 — 无行为变化的 Monorepo 重构

**产出**：`apps/node`、`packages/*` 目录和兼容 `src/index.js`。  
**任务**：提取旧同步 handler 与 DO 类；保留根 `wrangler.toml`、现有 npm scripts 或兼容别名；在 CI 运行 `npm test`, `npm run build`, `go test ./...`。  
**验收**：所有 Legacy Golden Tests 无变化；生产影子环境可用，旧正式地址不用修改。  
**回滚**：切回旧代码，不涉及 DB 数据迁移。

### P2 — Shared Core 协议冻结

**产出**：`docs/protocol.md`、`packages/protocol`、`packages/placement` 和规范化 fixtures。  
**任务**：资源/候选/Submission ID、编码解释、固定能力组 HRW、历史交接与授权证据、PoP 目标绑定、元数据事件合并、版本协商及错误码；将 §18 对应项冻结到协议。\
**验收**：跨运行确定性、输入字段顺序变化 ID 不变、实质不同输入 ID 不同；跨节点 PoP 转用、无授权状态及未知编码拒绝；Header/CORS 和鉴权链已有可复用契约/fixtures，未冻结项不能留给实现者猜测。\
**回滚**：只影响尚未公开的共享 API。

### P3 — 单 Worker、单节点共享功能（默认关闭）

**产出**：隔离环境的 Node D1 migrations、私有 R2、Namespace 基础校验、Candidate 提交/读取及状态投影。\
**任务**：引入可缺省的 `ARTIFACT_DB/ARTIFACT_BLOBS`；共享关闭时所有共享数据 API 拒绝；引入 Free Safe Mode、独立库存和可恢复预约，启用后支持多 Candidate。单节点仅限测试网络。\
**验收**：无共享 bindings 仍可运行 personal；CRUD 首日起验证 dev Capability/PoP，匿名拒绝；两个 Candidate 可读且不可覆盖；真实浏览器预检、Free CPU/内存、DDL 完整性/索引与读预算写放大分别验证；跨月/崩溃恢复幂等；共享故障不污染私人数据，不承诺账户额度耗尽时仍可同步。\
**回滚**：保留新共享 D1/R2 但停止使用，不删除数据。

### P4 — 官方 Control Plane 与安全 Directory

**产出**：Node Register、Heartbeat、Membership Epoch、Signed Directory、KV 分发。  
**任务**：官方 Worker 独立部署，用户 Worker 可选注册；节点 ACTIVE/SUSPECT/READ_ONLY/DEAD/PAUSED 生命周期与状态滞回。\
**验收**：3 节点签名目录可用；签名错误/目录过期 fail closed；Control Plane 故障时仅在缓存目录、凭证及所需撤销信息均有效的窗口内降级读；验证首次 JOINING 不循环依赖 ACTIVE、Endpoint 探测不产生 SSRF。

### P5 — 双 Owner、服务端复制及增量 Read Repair

**产出**：`Client → B → C` 复制、Resource Set Digest、带租约的最小去重/重试状态和缺失修复。\
**验收**：杀 A 后能补新 Owner；连续变更到 `[C,D]` 可有界发现旧源；timeout/满载不本地溢出；中心签名 READ_ONLY 后按新 Epoch 交接；并发 GET、跨 isolate/重启/租约过期不产生无界修复，507 退避、本地清理不回填循环；篡改署名、伪造 Tombstone、旧状态复活及非法来源拒绝。

### P6 — 写入身份、恶意数据治理

**产出**：Contributor Identity、Node 归属证明、设备绑定（最多 10 个 ACTIVE Device Identity）、Device Credential、Capability/PoP、Namespace quota、治理授权及 Abuse 基础。\
**验收**：匿名 Artifact GET/HEAD/LIST/BLOB/写入全部拒绝；跨节点转用 PoP 失败；第 11 个 ACTIVE Identity 拒绝、并发重激活不超额；撤销残存窗口符合统一策略；Node 归属不可伪造、Contributor 私钥不分发、恶意规则不可执行；Legacy auth 独立。不以十个登记身份宣称十台物理设备限制。

### P7 — 评分、投票及淘汰

**产出**：Candidate Score Snapshot、默认 Top、版本切换、账户投票、Soft Tombstone。  
**验收**：Score 更新不改变 Candidate ID；区分本地可重建得分与授权权威快照，B/C 同版本冲突不能任意覆盖；本地淘汰不传播为全网删除，合法 Tombstone 不被旧副本复活；`/sync` 不回归。

### P8 — 新用户一键部署和旧用户迁移向导

**产出**：自包含 `deploy/node-bootstrap`、README 安装指南、旧部署升级路径、存储绑定检查脚本。  
**验收**：personal 安装不要求共享 D1/R2 或 R2 订阅；启用共享原地增补绑定；已有用户原地升级旧数据不丢；不能因 Deploy Button 误建新 Worker 造成丢数据错觉。

P8 可用固定的隔离测试发布物演练安装。正式 Bootstrap 若按 §4.1 从仓外下载 Runtime，必须先交付 P9 中的签名发布与验签部分。Hook、灰度和自动升级可以后置。

### P9 — Signed Release 与自升级

**产出**：签名发布 CI、Release Manifest、Hook 自触发与灰度/回滚。  
**验收**：兼容窗口内旧 clone 能取得确切签名目标；Build 不假定能访问 Runtime Secret/D1；目标在构建中变化、重复触发和指令重放不误部署；回滚使用更高指令序号；Secret/DO 数据保留；新 Runtime 回执确认后才报成功。

### P10 — 第二批 Namespace、Docker 分布式节点与优化（后期）

**产出**：OCR、网站翻译规则、Subtitle Translation、Go Node 适配；必要时加入分块、托管修复队列和大规模再平衡。最小持久去重/恢复状态已在 P5，不延迟至此。\
**验收**：跨语言协议 fixtures 一致；不同 Namespace 各自通过专用校验；不增加私人同步部署门槛。

> **建议首个正式网络试用里程碑**：完成 P0–P5 以及 P6 的最低身份准入、PoP、限额、内容/治理授权；开放任何共享读取之前也须满足这些条件。原稿按编号不代表可先匿名上线；P3/P5 在此之前仅限隔离环境。P7–P9 按需求推进，宣传“一键部署＋自动升级”前必须通过 P8/P9 的完整验证。

---

## 16. 必须执行的测试清单

| 类别 | 最少用例 | 阻断发布？ |
|---|---|---|
| Legacy `/sync` | 旧 token、空值、旧秒戳、毫秒戳、零戳、并发乱序、远端 `>=` | 是 |
| Legacy `/rules` | 原 `?psk=`、原分享 key、KV 懒迁移、无意泄露 query | 是 |
| DO 持久状态 | 原类名/namespace/SQLite-backed 声明、更新后仍可读取 | 是 |
| 安装 & 升级 | 现有 Worker 名称和两个旧 bindings、`AUTH_VALUE` 不变 | 是 |
| Profile | 默认 `personal`；未 opt-in 无注册、无共享写、无共享修复 | 是 |
| Artifact ID | JCS、字段顺序、Language normalization、域分离、重复内容去重 | 是 |
| Candidate | 同 Resource 多版本、最佳切换、不可覆盖、重复 Submission 计数 | 是 |
| Storage | R2 先写、D1 后写、孤儿 Blob、限额、模拟部分失败 | 是 |
| HRW | 跨 TS/Go fixtures、节点增删时最小重新映射 | 是 |
| Repair | 正确新 Owner、缺 Candidate/Blob、Epoch 过期、签名错误、超时退避 | 是 |
| Public 安全 | Scope 不符、过期 Capability、重复提交、恶意 HTML/规则、超大 Body | 是 |
| Ranking | 相同分数稳定排序、Score 版本、假票/重复票、Soft Tombstone | 是 |
| Upgrade | 旧用户手工桥接、clone 不同步、签名校验、Hook 失效、灰度与回滚 | 是 |
| Docker | 既有文件可读、`APP_KEY` 正常、Go 测试、文件路径安全 | 是（若改动 Go） |

下列新增用例与上表同属对应功能的发布门槛，均是未来验收要求，**不是本次已运行结果**：

| 类别 | 必须覆盖的故障/攻击 | 对应约束 |
|---|---|---|
| 放置与发现 | `[A,B]→[B,C]→[C,D]`、不足双 Owner、旧源退出、超历史窗口 | §9.1/§9.5；不把超时/发现不完整当永久丢失 |
| 请求签名 | B 的请求转 C、方法/端口/路径/query/Range/正文改变、Token 与 Device 不匹配 | §13.13；拒绝跨目标转用及未签字段篡改 |
| Peer 授权 | 伪造署名、已过期历史 Token 的合法副本、伪造高版本、Tombstone 复活 | §10.5；历史证据与新提交区别验证 |
| 库存恢复 | 月切换、同 Hash 并发、PUT 超时、各提交崩溃点、GC 与新引用竞争 | §13.3；永久库存不重置，不错放预约 |
| 成本/输入 | 解压炸弹、深 JSON、元数据/集合超限、失败流量反复记账、nonce 写放大 | §7.4/§13.3；每条路径有界 |
| 凭证撤销 | 读/写/管理各 TTL、陈旧撤销快照、撤销后补位、克隆设备身份 | §13.5/§13.13；不超登记席位，不夸大撤销与物理设备保证 |
| 升级 | 灰度目标漂移、并行构建、Hook 响应未知、旧指令重放、版本回滚 | §12.1.2；目标精确、序号递增、运行回执确认 |
| 默认安装 | 无共享 bindings/R2 订阅，缓存 Blob 的未授权读取 | §4.1/§7.2；personal 可用，Blob 无旁路 |
| 读预算块 | 多 isolate 争抢末块、同 grant 恢复/重复发放、重启、跨周期、缓存命中 | §13.3.1；持久预扣不超额，未知余额不返还，统计不重复写日志 |
| 浏览器 CORS | 全套 SAN Header 预检、Authorization 显式放行、实际 401/429/507 可读、internal 不开放 | §5.2；真实浏览器证据，不影响 Legacy 兼容 |
| 满载与修复 | 507/READ_ONLY 目录滞回、并发 GET、领取租约失败、旧租约写回、清理后回填 | §9.6/§10.6；不自行 top(3)，不无限重试，不误报双副本 |
| 应急恢复 | 事前攻击者设备、派生 Owner grant、重置时并发绑定/续签、匿名恢复冻结攻击 | §13.11；授权代次原子变化，正常轮换与 B/C 重置分别验收 |
| Schema 契约 | 空库/旧库全套 Migration、Repair due/租约回收查询、引用与孤儿核对 | §8.1；实体齐全、约束正确、查询计划与写入成本实测 |

### 16.1 建议的 CI 入口

```bash
npm ci                 # 现有项目过渡期
npm test
npm run build          # Wrangler dry-run，不能推送生产

go test ./...
go vet ./...
```

进入 pnpm Monorepo 后可补充 `pnpm -r test`、`pnpm -r typecheck`、`pnpm -r build`，但**不得在未迁移 CI/Deploy Button 前移除已有 npm 命令**。

### 16.2 最低限度 E2E 场景

1. **旧部署升级**：用户已有真实 `KV` 与 `SyncObject` 数据 → 新版本部署 → 同一个 Worker URL → `/sync`、`/rules` 正常。
2. **新部署且无共享参与**：一键新建 → 仅旧 KV/DO 与 `AUTH_VALUE`，无共享 D1/R2 → Personal Sync 可用，共享不注册、不读写数据。
3. **主动加入共享**：启用 → Node D1/R2 正常 → Control Plane 入网 → GET/POST/Repair 工作。
4. **共享功能故障**：人为断开 R2/D1/控制面 → `/sync` 仍可正常使用。
5. **自升级**：配置 Hook Secret → 节点接受确切签名部署指令 → Build 取得同一目标 → 新 Runtime 回执验真；旧数据/Secret/bindings 保留。
6. **连续扩容**：旧副本写于 A/B → 多次目录变化至 C/D → 当前 MISS → 有界历史回查 → 授权迁移；超出窗口时显示发现不完整。
7. **账本恢复**：带未完成 PUT 跨月、进程重启和同 Hash 重试 → 正确核对并单次结算；无法核对时显示保守预留，不清零放行。

---

## 17. AI 任务交付规范

每个编码任务/PR 必须附以下固定小结：

```markdown
## 本次改动目标
- 功能与对应 P 阶段：

## 读取的当前源文件
- ...

## 改动的文件
- ...

## 兼容性说明
- /sync /rules 是否变化：否 / 附差异
- KV / SyncObject / AUTH_VALUE 是否变化：否 / 附迁移计划
- Shared Node 默认启用：否

## 安全影响
- 输入鉴权、签名、限额、敏感日志、公开数据边界

## 数据迁移影响
- 影响 D1/R2/DO/KV？是否可回滚？

## 测试与结果
- npm test / npm run build / go test / E2E

## 回滚方法
- 代码回滚 + 数据兼容性说明

## 未解决的问题
- ...
```

AI 编码代理应优先提交**小型可审查 PR**，以测试验证行为，而不是“代码变多 = 开发完成”。若需要改动生产密钥、迁移数据、改变 Worker 名称或新增收费风险，必须停在提案/演练阶段，等待维护者确认后执行。

---

## 18. 需要先验证或拍板的问题

下表区分安全条件和未冻结的实现选择。候选方案可用于文档推演；涉及线协议、权限、数据保留或费用的选项须经后续协议评审记录后才可实现。标为待实测的能力不能因文档补齐就视为通过。

| 议题 | 默认建议 | 需要验证 |
|---|---|---|
| 新安装入口 | `deploy/node-bootstrap` 完全自包含，personal 只依赖旧 KV/DO | 独立账户默认安装及 opt-in 后原地增补 D1/R2 的 E2E |
| 旧用户自动升级桥接 | 先一次性手工升级 Bootstrap，再启用 Hook | 保留 Worker name、旧 bindings、老 DO 的升级脚本 |
| 共享节点开关 | 默认 OFF，双重校验 | 空值/旧 Secret/失败安装情形 |
| 个人/公共隔离 | 同 Worker 逻辑隔离，高安全用户可拆 Worker | 安全声明与审查机制 |
| 首个 Namespace（场景已定） | 公开视频语音转写字幕 | P2 确认公开字段、媒体/音轨版本、完整性、时间单位与实例向量 |
| 稳定目录续期 | 放置变化与签名有效期分开 | P2/P4 验长期不变、签发件重放、同 Epoch 分歧与不触发搬迁 |
| 中心失联后的写入 | 有效证明为必要条件 | P2 定义最后成功刷新后的停写界限，和 §9.4、§13.13、§13.14 一起验收 |
| 自升级 | 用户显式 opt-in，确切目标与递增指令序号 | §12.1.2 的目标传递、并发控制、运行回执、personal 可选状态设施与手工恢复 |
| Node 私钥 | 节点身份签名，持久保存且不导出 | 存在本地 D1 时的保护与密钥轮换；不可视为全网 Root |
| 大 Blob / 编码 | 初始严格限额；MVP 优先 identity，gzip 按 §7.6 候选路径验收 | 压缩字节/解压输出分别限额、接收时校验、客户端本地解压、HTTP 表示/Hash 绑定及 Free CPU/内存 |
| 评分存储 | MVP 本地保守得分；官方规则和有限治理权威 | 投票授权、事件去重、同版本分叉和跨节点重建，不预设中心逐资源算分 |
| 退出网络 | 停止新写入并更新 Directory | 已存公开数据的迁移/保留/删除和用户告知 |
| Docker v2 | Cloudflare 协议冻结后再移植 | SQLite/FS Adapter、跨语言测试 |
| 固定资格与 HRW | 签名能力组，实时容量不改 Owner | 能力组与 Namespace 的唯一映射、Schema 覆盖和不足双 Owner 行为；P2 |
| Owner 交接 | 有界历史回查和旧源迁出（候选） | 历史窗口/数量/请求上限、源授权、保留期、当前吊销与回执；P2/P5 |
| 副本故障域与部分命中 | 两个 Node 的回执只证明各自接纳 | P2/P5 决定同贡献者多节点的放置语义，验证新 Owner 已有 Y 时仍可发现旧 X 或明确告知不完整 |
| 请求 PoP | 绑定网络、用途、目标节点/URI、方法和内容 | URL/query/Range/正文编码、nonce 原子性与业务幂等；P2/P6 |
| 历史数据授权 | 内容签名独立于请求 PoP，状态按授权事件合并 | 接纳证据的可信时点、历史凭证到期、治理权限与 Tombstone 防复活；P2 |
| 配额恢复 | 永久库存独立于周期预算，未知结果保守预留 | 状态迁移、同 Hash 并发、跨周期和崩溃点、零行 SQL、GC 竞争；P3 |
| 读预算写放大 | 先量化逐操作预约；可选持久预扣小块 | 块大小/周期/消费者绑定、重启和重复 grant、保守消耗与统计口径；P3 |
| 满载暂停 | 本地即时拒写，中心签名 READ_ONLY 后重算 Owner | 滞回/驻留/通知频率、降级回执、历史交接和恢复条件；P4/P5 |
| 修复任务 | 最小持久租约、版本 CAS、退避与接纳策略 | 多 isolate、旧租约回执、任务清理、due 索引、本地清理抑制回填；P5 |
| 灾难恢复 | B/C 默认撤销全部设备，正常轮换保留 | 授权代次、派生 grant、可疑 Node 复核和离线失效边界；P6 |
| 撤销与设备席位 | 十个 ACTIVE Identity，不承诺物理设备上限 | 读/写/管理 TTL、时钟容差、撤销快照新鲜度与失败策略；P2/P6 |
| 官方信任运行参数 | 固定信任根和网络 ID | 实际域名/生产公钥、目录有效期、Keyring 轮换、Node 证书续期与失效策略；P4 前 |
| Node 首次准入与 Endpoint | JOINING 验证后签证，不循环要求已 ACTIVE | 所有权挑战、官方权益授予条件、域名范围/SSRF/重定向策略；P4/P6 |
| 控制面容量 | 按活跃设备和操作类型建模，不宣称万节点免费 | 续签/心跳/D1/KV/目录大小预算、MVP 准入上限、迁移红线；P4/P6 |

§7.4、§9.5、§10.5、§12.1.2、§13.3/§13.13 中新增的数值和报文字段均须进入最终 protocol fixtures 或部署规范，并有对应失败用例。本文的对象示意、SQL 和 Header 示例不能替代完整规范。

---

## 19. 官方文档与版本更新检查

> 以下为**开发期核对入口**，非永久不变的平台保证；以实际实施日的文档为准。

- 项目仓库：<https://github.com/fishjar/kiss-worker>
- Cloudflare Deploy to Cloudflare：<https://developers.cloudflare.com/workers/platform/deploy-buttons/>
- Workers Builds / Monorepo：<https://developers.cloudflare.com/workers/ci-cd/builds/advanced-setups/>
- Workers Builds Config（Build vs Deploy 命令）：<https://developers.cloudflare.com/workers/ci-cd/builds/configuration/>
- Workers Build Watch Paths：<https://developers.cloudflare.com/workers/ci-cd/builds/build-watch-paths/>
- Workers Deploy Hooks：<https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/>
- Wrangler DO `exports`：<https://developers.cloudflare.com/workers/wrangler/configuration/>
- Durable Objects Class Lifecycle：<https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/>
- D1 Migrations：<https://developers.cloudflare.com/d1/wrangler-commands/>
- R2 Limits：<https://developers.cloudflare.com/r2/platform/limits/>
- D1 Limits：<https://developers.cloudflare.com/d1/platform/limits/>
- Workers Limits：<https://developers.cloudflare.com/workers/platform/limits/>
- Workers KV Limits：<https://developers.cloudflare.com/kv/platform/limits/>
- Workers Builds Limits：<https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/>
- RFC 8785（JSON Canonicalization Scheme）：<https://www.rfc-editor.org/rfc/rfc8785>
- RFC 9449（DPoP 目标 URI/方法及公钥绑定参考）：<https://www.rfc-editor.org/rfc/rfc9449>
- D1 Worker API / batch 原子性：<https://developers.cloudflare.com/d1/worker-api/d1-database/>

---

## 19.1 v3.2 原始平台核查记录（2026-10-11）

本节保留原稿核查入口；本次实际重核项目和证据范围见 §19.3，未重核的能力不能仅凭本节视作已验证。

- Cloudflare Workers Free 当前 100,000 请求/天与 10ms CPU/请求；中心必须测量，而非假设零成本：<https://developers.cloudflare.com/workers/platform/limits/>
- Cloudflare Workers 原生 TypeScript / Wrangler 绑定类型生成：<https://developers.cloudflare.com/workers/languages/typescript/>
- Cloudflare Workers WebCrypto 支持 Ed25519，但要验证实际 compatibility date：<https://developers.cloudflare.com/workers/runtime-apis/web-crypto/>
- Cloudflare Workers Builds 支持自定义 production branch：<https://developers.cloudflare.com/workers/ci-cd/builds/build-branches/>
- GitHub Branch Protection / Rulesets：<https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets>
- Cloudflare D1 每数据库是顺序执行查询的热点，不能简单通过单库承载无限节点：<https://developers.cloudflare.com/d1/platform/limits/>
- R2、D1、Workers 的计费/额度规则属于会变化的平台参数，均应周期核对；Free Safe Mode 只是节点自身受控代码路径的保护，不能承诺全账户绝对零费用。

## 19.2 v3.2 AI 开发任务新增验收矩阵

| 项目 | P 阶段建议 | 必须验收的行为 |
|---|---|---|
| `dev` / `master` 发布链 | P0 | 所有 PR 默认合入 `dev`；CI 不可从 `dev` 发布正式签名 release；正式构建绑定 `master` |
| Legacy 凭据隔离 | P0/P1 | `/sync` 只认既有 `AUTH_VALUE` 摘要，不能用 Network Key 访问；共享 API 反向亦不能 |
| TypeScript 新架构 | P1/P2 | `tsc --noEmit` + Wrangler 类型检查通过；JS Golden Tests 与 Go Tests 不变 |
| Namespace 升级 | P2/P3 | `v1` 可继续读，`v2` 可新增；canonicalization 修改必须新 `namespace_id` |
| 官方控制面强信任 | P4 | DNS/URL 被替换、恶意签名、跨 Network ID 不会导致 Node 入网 |
| Contributor Key 轮换和恢复 | P6 | 同 ID/贡献历史保留；正常轮换保留合法设备，B/C 恢复撤销设备并重新授权；上限仍为十个 ACTIVE Identity；旧 Key 禁管理 |
| Network Key-only 准入 | P6（上线共享前阻断） | 所有 Shared GET/HEAD/LIST/BLOB/PUT 无有效 Device Capability 都 401/403；PoP 防 token 被恶意节点重用 |
| Node Owner 用量面板 | P3/P6 | KISS Translator 直连所有者 Node 查估算用量/额度；非所有者不能读；无需中心聚合 |
| 控制面容量预算 | P4/P6 | Node 心跳及活跃 Device 读/写续签的独立成本模型；GET 峰值时中心请求不随 QPS 线性增加；超预算迁移计划 |

> **阶段顺序安全修正**：旧 P3 单 Node 的共享 CRUD 可以先在本地/隔离测试网络开发，但上线到志愿者正式网络并开放任何共享读写前，必须完成 P4 官方信任锚和 P6 Key-only 准入。即 P3/P5 的功能性测试不等于可提前公开生产开关。

## 19.3 本次文档验证记录（2026-10-22）

本次范围为静态源码对照、官方资料核对、故障场景推演和 Markdown 一致性检查；未运行应用测试、部署演练、云端迁移或性能测试。上述验收清单仍是计划，不能写进未来 PR 作为已通过证据。

| 已核对内容 | 依据与结论 | 未覆盖部分 |
|---|---|---|
| 本地 Legacy 基线 | §2 的 commit；`src/index.js`、`main.go`、`wrangler.toml`、`package.json`、工作流；旧路由/盐/DO 与文档主约束一致 | 远端 HEAD、生产绑定、测试运行及旧数据 E2E |
| Free 参考值 | [Workers](https://developers.cloudflare.com/workers/platform/limits/)、[D1](https://developers.cloudflare.com/d1/platform/pricing/)、[KV](https://developers.cloudflare.com/kv/platform/pricing/)、[DO](https://developers.cloudflare.com/durable-objects/platform/pricing/)、[R2](https://developers.cloudflare.com/r2/pricing/)、[Builds](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)；§13.1 表中数值与本次页面一致 | 用户账户实际计划、剩余额度和账单，无零费用保证 |
| D1 能力边界 | [D1 API](https://developers.cloudflare.com/d1/worker-api/d1-database/) 的 batch 原子语义；[Limits](https://developers.cloudflare.com/d1/platform/limits/) 的单行上限 | SQL 具体实现、并发正确性、索引写放大 |
| Hook 与升级 | [Deploy Hooks](https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/) 触发分支构建、返回构建 ID，不能证明运行版本 | Bootstrap 目标传递、绑定/Secret 保留和运行确认 E2E |
| PoP 安全思路 | [RFC 9449 §4.2–4.3](https://www.rfc-editor.org/rfc/rfc9449) 绑定方法/目标 URI/Token 公钥；本文补充目标节点和内容绑定 | 自定义 SAN 签名协议的实现和标准符合性 |
| 分布式故障推演 | 新旧 Owner 不相交、恶意 Peer、跨月预约、部署目标竞争均需显式规则 | 未进行故障注入或模拟网络实测；§18 仍有冻结项 |

本地文档检查已覆盖：84 个编号章节及 `§` 引用、Markdown 表格列数、代码围栏配对、3 个 JSON 示例可解析、旧冲突措辞扫描，以及 `git diff --check`。这只能验证文档结构和选定规则的一致性，不能证明协议实现正确；最终工作区差异仅应包含本 Markdown 文件。

## 19.4 外部审查逐项复核与采纳记录（2026-10-23）

对象为用户提供的 `已粘贴的文本.txt`，按其五组意见编号。其引述包含 v3.2 的匿名读和 1453 行附近的旧文本，不能直接作为当前 v3.2.1 的缺陷证据；本轮同时对照当前文档、本地 HEAD `976155e` 的相关源码和官方资料。外部审查是待验证材料，不授权执行其建议中的 CLI 或代码变更。

| 编号 / 原意见 | 核对结论 | 本稿处理 |
|---|---|---|
| R01 / 一-1 鉴权冲突 | 对 v3.2 原稿成立；v3.2.1 的路由表、P6 已统一，当前没有默认匿名端点 | 保留 Key-only 约束；不重复报告已修项目，P3 的鉴权前置见 R14 |
| R02 / 一-2 GET 预约与统计冲突 | 写放大风险合理，但原统计条款是“不额外写指标”；“少量必耗尽”未计默认 1500 请求/天，100000 是行写入而非 SQL 次数 | §13.3.1 明确预算/统计区别，保留严格基线，提出可验证的持久预算块；不采纳纯内存估算或事后同步替代硬预算 |
| R03 / 二-1 按钮不能 provision D1/R2 | 绝对判断不成立：官方自动资源创建自 Wrangler 4.45.0 支持 KV/D1/R2，Deploy Button 也说明按配置创建资源；仓库为 4.118.0 | §4.1 保留 personal 不依赖共享资源，但依据是 opt-in/费用边界；自动创建、R2 订阅及 schema 初始化仍分别验收 |
| R04 / 二-2 2MB/10ms 与 256KiB 分块 | CPU 风险成立，确定超时与 256KiB 阈值无实测依据；D1/网络等待不直接计 CPU，客户端 Hash 也不能取代服务端复算 | §7.5 要求完整路径测量、区分 CPU/内存/wall time，流式 Hash 只作实现候选，未通过则降低接纳能力 |
| R05 / 二-3 D1 交互事务 | 平台边界判断正确；v3.2.1 已补条件 SQL/batch，但原 BEGIN/签名伪代码仍易误导 | 重写 §13.5 伪代码，签名在 SQL 外，状态/挑战/席位在原子 SQL 内复核，强调零行不会自动回滚依赖写入 |
| R06 / 二-4 CORS 漏 Header | 对现有代码的判断不成立：`handleOptions()` 已回显请求头；新 Shared API 缺少明确白名单/Expose/错误响应验收的建议合理 | §5.2 增补完整 Shared 预检契约，Legacy 不改；OPTIONS 轻量处理且 internal 不提供浏览器入口 |
| R07 / 三-1 满载与 top(3) | 持续满载导致新写失败/单副本风险成立；客户端临时 top(3) 会造成发现与 Owner 分歧 | §9.6 区分本地拒写与中心签名 READ_ONLY，后者更新 Epoch/交接；副本不足如实报告，绝不承诺始终双副本 |
| R08 / 三-2 修复惊群 | 成立；单 isolate 的 inflight cache 不能跨实例去重，固定 5–10 分钟也不能代替租约/重试定义 | §10.6 与 repair_jobs 增加持久租约、版本 CAS、有界退避及成功摘要提示；不承诺 R2 exactly-once |
| R09 / 三-3 淘汰回填循环 | 风险成立，v3.2.1 已默认不做自动物理 GC；“必须全网 Tombstone 才允许任何本地删除”过度限制节点所有者 | §10.6 默认不自动淘汰，显式本地清理尊重用户并抑制回填；局部保留策略与全网下架分开 |
| R10 / 三-4 恢复保留恶意设备 | 安全风险成立，但“原样保留”原文位于正常轮换 A，不能直接说 B/C 已明定保留；B/C 确有授权重置空白 | §13.11 正常轮换保留，丢失/泄漏恢复默认撤销全部 Device/派生 grant，推进 auth_epoch，复核 Node 管理权；离线残存窗口仍明示 |
| R11 / 四-1 Repair due 索引 | 对示例查询成立，复合主键不能替代按重试时间筛选的索引 | §8.1 增 state/next_retry_at 索引和租约字段，due 与过期租约回收分别检查查询计划 |
| R12 / 四-2 Blob 引用 | 已有 Candidate 的 blob_hash 关联，不能说完全无引用；缺少索引/完整性与孤儿发现契约成立 | 增 blob_hash 索引、引用/预约核对契约；ref_count 不是必选或唯一真相，R2-only 孤儿需预约/核对游标 |
| R13 / 四-3 缺配额/nonce DDL | 示例并非正式 Migration，不能据此断言已实现会报缺表；完整建表契约仍需显式化 | §8.1 标明非完整迁移并列配额/nonce/授权等必要实体；P3 必须验证空库/升级库及索引/约束 |
| R14 / 五-1 P3/P6 顺序 | 方向合理；隔离 P3 可以早于正式身份生命周期，不应先实现可访问的匿名业务再补认证 | §15 明确 P2 鉴权协议/接口 → P3 dev 真实验签 → P4/P6 正式准入/生命周期，保留分期但前置校验链 |
| R15 / 五-2 P0 与全部 E2E | 先冻结 Legacy 正确；“100% 端到端保护”不可作为无缺陷保证，Golden/集成/E2E 证据不可混同 | 保留 P0，要求旧 KV/DO 升级及并发的明确用例与隔离云端证据，不宣称覆盖所有风险 |

**补充检查**：本轮还修正了 operation_id 不能因联合唯一键而接纳异内容重试、SUSPECT/READ_ONLY 与“必须 DEAD 才换 Owner”的冲突、私钥恢复前派生的 Node Owner grant，以及“创建资源”与“初始化 Schema”的区别。新增参数和候选机制均进入 §18，未直接改成已批准线协议。

**证据与边界**：自动创建资源依据 [Cloudflare 公告](https://developers.cloudflare.com/changelog/post/2025-10-24-automatic-resource-provisioning/) 与 [Deploy Button](https://developers.cloudflare.com/workers/platform/deploy-buttons/)；事务/费用/索引依据 [D1 API](https://developers.cloudflare.com/d1/worker-api/d1-database/)、[Pricing](https://developers.cloudflare.com/d1/platform/pricing/)、[索引指南](https://developers.cloudflare.com/d1/best-practices/use-indexes/)；CPU/流式 Hash 依据 [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/) 与 [Web Crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)。源码核对仅说明已有预检逻辑，不代替真实浏览器验证。

本轮只修改本 Markdown；内存 SQLite 已检查 3 个 SQL 示例可创建、Blob 外键声明存在，查询计划确认 Repair due 和 Blob 引用查询使用对应索引。这是文档示例检查，不是 D1 远端/并发/迁移验收。89 个编号章节及引用、表格列数、代码围栏、3 个 JSON 示例、15 条意见完整性、旧冲突措辞核对及 `git diff --check` 均已通过。未开发应用代码、运行应用测试、操作云端或验证 Free CPU。外部审查的结论不能简化为“再修四点即可安全上线”；§18 的协议冻结与各阶段实测门槛仍有效。

## 19.5 开发启动复核（2026-11-30）

- 基线：核对远端默认分支及 `dev/master` SHA、两套服务入口、Wrangler/Go/Docker 配置、两个 Actions 工作流和现有回归测试。客户端对照 `kiss-translator/dev@a0d5533` 的同步调用和 ASR 媒体身份。实际部署状态未访问。
- 本地证据：Node 24.13.0，Vitest 7/7 通过；锁定的 Wrangler 4.118.0 本地 dry-run 成功，识别出 `SYNC_OBJECT` 和 `KV`；Go 1.26.3 的 `go test -count=1 ./...` 和 `go vet ./...` 通过。此次没有运行真实浏览器、race detector、跨版本云端升级或共享协议性能测试。
- 交付与待定：已确认首个试点场景，补齐接手文档；大 KV 迁移、目录续期、部分命中交接、同所有者副本和中心失联停写分别进入对应阶段验收。§19.3–§19.4 的检查结果仅描述其当次文档版本。

## 20. 最终架构原则与推荐启动任务

**最终原则**：

> 新开发只走 `dev`，`master` 只发布；Contributor Identity 是可轮换 Key 的稳定 ID；官方签名信任根固定；初期共享 API 全部基于 Device Key + 短期 Network Capability + PoP 准入；Namespace 版本化并允许渐进升级；Node 本地提供所有者用量统计，读写主流量与详细指标不经过中心。**旧 `AUTH_VALUE` 与新身份永不互通。**

> 官方运营独立 Control Plane，普通用户部署一个兼容个人同步的 `kiss-worker`。只有用户主动启用共享后，节点才使用独立 D1/R2。每个 Resource 可以有多个 Candidate，每个 Candidate 引用一个 Blob，多份 Submission 可为同一 Candidate 提供来源证明。HRW 按 Resource 选择节点，增量 Read Repair 按签名 Directory 恢复副本。签名发布和本地 Deploy Hook 升级须保留用户部署配置与私人数据。

**后续另行授权时建议的第一项开发任务（本次不执行）**：

> 在 `fishjar/kiss-worker` 核对当前分支、未提交改动和 `master/dev` 差异；复用已有 `dev`，仅在确实缺失时按批准的基线创建，不重置用户分支。另行授权后从 `dev` 开展 **P0：旧协议冻结与兼容回归测试**。不得修改对外 API、Wrangler 的 Worker/DO/KV 身份、存储数据与 Cloudflare 生产资源。针对历史 KV→DO 懒迁移、并发/timestamp、`/rules?psk=`、Secret 缺失建立 Golden Tests，并产出风险清单。P1 及共享协议实现须各有任务授权，并满足 §18 的冻结依赖。

