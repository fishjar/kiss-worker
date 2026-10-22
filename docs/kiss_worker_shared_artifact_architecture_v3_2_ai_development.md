# KISS Worker × Shared Artifact Network — 总体架构与 AI 开发实施指南

> **版本**：v3.2（Key 生命周期 / 官方信任根 / dev→master / TS / Namespace 演进 / 私有节点统计 / Key-only 准入 / 中心减负）  
> **整理日期**：2026-10-11  
> **代码仓库**：[`fishjar/kiss-worker`](https://github.com/fishjar/kiss-worker)  
> **仓库形式**：单一公开 GitHub Monorepo  
> **部署决策**：普通用户一个 `kiss-worker`，同时承载既有个人同步和可选的 Shared Artifact Node；官方另行部署 Control Plane  
> **文档用途**：供 AI 编码代理、维护者、测试人员分阶段实施；保留 v3.1 全部约束，并新增 v3.2 的 8 项必须实现/必须预留设计；设计建议不等于仓库现已实现  
> **更新说明（v3.2）**：在 v3.1 免费预算和贡献者 10 台客户端限制上，正式确定 Contributor Key 可轮换且 ID 不变、严格隔离旧 `AUTH_VALUE`、官方控制面公钥锚定、`dev` 开发/`master` 发布、新模块 TypeScript、Namespace 双版本演进、持凭据访问共享网络、所有者直连本地节点统计，以及中心化资源预算与扩容路线。
> **上游设计基础**：用户提供的 `shared_artifact_network_architecture_v2(1).md`。本文保留其 Namespace / Resource / Candidate / Blob / Submission、HRW、双副本、D1/R2/KV、签名发布等总体思路，并结合当前 `kiss-worker` 源码修订实施方案。

---

## 0. 给 AI 开发代理的首要指令（必读）

此文档是架构意图和开发验收标准，不是允许无条件修改生产资源的授权。

1. **先审查真实仓库，再修改。** 开发以 `dev` 为基线，发布以 `master` 为基线；首次创建/同步 `dev` 前先比对当前 `master`、`wrangler.toml`、`src/index.js`、`main.go`、测试、README、工作流；若源码已发生变化，以事实为准并在 PR 中解释偏差。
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
14. **身份完全分区**：Legacy `AUTH_VALUE` 不得作为 Contributor/Node/Device/Network Access Token；Contributor Key 轮换不得更改贡献者不可变 ID，且不能清空 10 客户端席位。
15. **官方网络强信任**：生产客户端/Node 内置官方信任根与 `network_id`；仅 HTTPS 或域名一致不足以证明 Control Plane 身份；签名目录、签名身份凭证都必须验真。
16. **初期 Shared API 默认闭锁**：所有 Artifact 的读、列举、HEAD、写以及 Blob 下载均要求有效网络授权；Legacy `/sync` `/rules` 保持自身鉴权，不误用新凭据。
17. **统计不经过中心聚合**：节点所有者在 KISS Translator 里直连自己的 Node 查询用量估算与预算余额；认证使用带设备绑定的所有者授权，不把长期私钥送给 Node。
18. **Namespace 可增量演进**：新增版本和废弃旧版本通过版本化策略和向后兼容窗口完成；禁止悄然改 canonicalization 并复用相同 namespace ID。
19. **中心服务轻量优先**：读写 Blob/资源、普通排名、本地额度和本地用量统计不走 Control Plane；心跳与凭证续签需降频、抖动、缓存和限流。
20. **新模块 TypeScript 优先**，旧 JS 在 Golden Tests 锁定前不得为迁移 TS 改变对外行为；Go/Docker 原协议不受影响。

### 决策级别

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

## 2. 已核查的 `kiss-worker` 当前基线（2026-10-10）

> 本节来自对 `fishjar/kiss-worker` 当前公开 `master` 源码及 README 的检查；开发开始前必须重新核对 HEAD SHA。

| 项目 | 当前事实 | v3 对策 |
|---|---|---|
| 仓库 | `fishjar/kiss-worker`，公开，现有默认分支 `master` | **保留 `master` 供发布和安装；创建 `dev` 为开发基线，严禁把开发预览绑定到老用户生产部署** |
| Cloudflare 主入口 | `src/index.js` | 逐步转为兼容路由入口，避免一次性移动导致旧部署中断 |
| Wrangler | 根目录 `wrangler.toml`，`name = "kiss-worker"` | 保护现有 Worker 名称及绑定标识 |
| 原有存储 | `KV` + `SYNC_OBJECT`（`SyncObject`，SQLite-backed DO） | 完整保留；只新增独立共享存储资源 |
| 个人接口 | `POST /sync`、`GET /rules?psk=...` | 原样兼容，建立 Golden Tests |
| 认证 | `AUTH_VALUE` Worker Secret，按原固定 salt 做 SHA-256 派生 | 不改客户端密码算法及盐值 |
| 冲突策略 | 按 `updateAt` 比较，远端 `>=` 时保留远端 | 原样兼容，不替换为通用 Artifact 版本控制 |
| 旧数据 | DO 首次访问从 KV 懒迁移 | 不删除 KV、不做未经验证的大迁移 |
| Docker | Go/Gin 实现，文件存储及原始同步协议兼容 | 保留旧同步；第二阶段做新共享协议适配 |
| 自动部署 | README 已有 Deploy Button、Git 导入、Actions、CLI | 迁移需兼容这些入口，并避免相互覆盖 |

### 2.1 现有协议必须冻结的细节

- `/sync` 请求/成功响应：`{ key: string, value: string, updateAt: number }`；`value` 是**不透明字符串**，可包含加密 envelope。
- 认证摘要盐：`KISS-Translator-SYNC` 和 `KISS-Translator-SHARE`；拼接顺序不得变。
- `/rules` 保留 `?psk=` 形式以兼容老分享链接（同时承认 query token 的隐私风险，严禁记录完整查询串）。
- 旧 KV 分享 key `kiss-rules-share.json` 不得改名。
- `updateAt=0`、旧秒时间戳转毫秒、相同时间戳远端胜出、空字符串 `value`、并发乱序写都必须保持。
- `SyncObject` 继续按**原业务 key**稳定定位；不能把所有数据迁入一个新的全局 DO。
- 已有 `test/worker.test.js` 需要保留并扩充，不得为了方便重构删除。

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
- 首次自动 provision `KV`、SQLite-backed `SYNC_OBJECT`、共享 `D1/R2`；实际可用性通过 E2E 测试确认。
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
| `GET /v1/resources/:id` | 公开读 | 默认匿名 | 共享 D1/R2 |
| `GET /v1/resources/:id/candidates` | 公开读 | 默认匿名 | 共享 D1 |
| `GET /v1/resources/:id/candidates/:cid` | 指定结果 | 默认匿名 | 共享 D1/R2 |
| `POST /v1/resources/:id/candidates` | 贡献者 | Signed Capability | 共享 D1/R2 |
| `POST /v1/internal/replicate` | 节点 | Node signature + epoch | 共享 D1/R2 |
| `POST /v1/internal/repair` | 节点 | Node signature + epoch | 共享 D1/R2 |
| `POST /v1/node/admin/*` | 节点拥有者 | 单独管理鉴权 | Node 设置 |

### 5.1 Router 约束

- 路由顺序明确，`legacy` 路由不能落入通用 `artifact` 中间件。
- `AUTH_VALUE` 不得作为公共贡献者的 Capability 或 Node-to-Node 身份。
- 缺失 `AUTH_VALUE` 时，Legacy 路由继续 **fail closed**；新的公共路由不应误用它做所有请求的全局鉴权。
- `personal` 下所有共享写入、Node 注册、Repair 都关闭；对相应 API 返回清晰的禁用/未就绪错误。
- Shared 节点的任意错误不应改写或清空 Legacy DO/KV 记录。
- `/rules?psk=` 保留旧兼容，但不记录完整 URL；新 API 不把 Token 放入 query。
- 避免给所有路由统一加缓存；私人接口必须 `Cache-Control: no-store`。

### 5.2 安全的跨域策略

旧客户端依赖跨站访问，必须保留其既有 CORS 兼容；新增 `/v1/internal/*` 不因旧 CORS 开放而免鉴权。公共浏览器接口按允许的方法、Header、Origins 设计 CORS；`Access-Control-Allow-Origin: *` 不意味着任何写入都有权限。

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

### 6.4 Namespace 的新增、升级和淘汰（v3.2 必须预留）

**区分三个版本号**：`namespace_id`（例 `speech.transcript/v1`，语义/规范化的版本）、`candidate_schema_version`（Blob JSON 结构）以及全网 `protocol_version`（HTTP/签名协议），不得使用软件 `version` 代替。

- 兼容性新增字段：如果不影响身份和结果验证，可在同一个 Namespace 下以新的 `candidate_schema_version` 扩展，并保证旧 Reader 能忽略兼容字段；否则创建新 Namespace 版本。
- 改动 Resource canonicalization、关键任务参数含义、默认值、输入单位、Hash 语义时，**必须新建 `.../v2`**；旧 `.../v1` 与新 `.../v2` 长期并存，不允许重算覆盖旧 Resource ID。
- 新增 Namespace 必须提交：签名的 Namespace Manifest（不包含远程 JS）、Runtime Validator、Resource canonicalizer、评分特征提取器、预算上限、测试向量、迁移说明、最小支持协议。
- Namespace Registry 的 Signed Manifest 只描述**数据与能力**，不能下发并执行任意脚本；可执行 Validator 随 Signed Node Release 发布，由 `namespace_id` 明确选择，杜绝任意配置驱动代码执行。
- 升级顺序：`Draft → Canary Node → Reader Ready → Writer Allowed → Default → Deprecated → Read-Only → Retired`。旧版本先禁新写，待引用/保留期限满足后再逐步淘汰。
- Directory 可声明 Node 支持的 `namespaces` / `schema_versions`；HRW 应先对**兼容且有容量**的候选 Node 集合计算，成员资格与选取算法版本必须固定、可签名，避免不同客户端产生不同 Owner。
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
- `ARTIFACT_DB + ARTIFACT_BLOBS`：公开共享数据；只在 opt-in 后启用写入和复制。
- `DEPLOY_HOOK_URL`：只留用户自己的 Worker Secret，**绝不上传中心**。
- `directory/rules`：通过官方 Control Plane 签名的读取 API/KV 分发获取，节点本地缓存。
- 用户禁用共享：停止接收新副本/写入并通知控制面退出；**不删除私人同步数据**；公开 R2 数据是否清理由用户设置和后续明示清理流程控制。

### 7.3 大对象与 Worker 限制

遵循 v2 设计：D1 只保存索引和元数据，R2 保存内容；默认应用级 Blob 限额比 Cloudflare 平台上限严格得多（字幕初始建议不超过 32 MiB，网站规则建议不超过 1 MiB）。超过 Worker 可安全处理范围时使用 Streams 或后期分块，不能对大请求无条件 `arrayBuffer()`。

**配额防护是用户财产保护措施**：每个共享节点必须提供最大存储量、单对象最大值、可接受 Namespace、限流/暂停策略；达到阈值后返回可恢复错误、退出新写入，不得绕过本地限制。

---

## 8. 数据库 Schema 草案（需要通过 migration 细化）

### 8.1 Node D1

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
  blob_hash TEXT NOT NULL,
  output_schema_version INTEGER NOT NULL,
  state TEXT NOT NULL CHECK (state IN
    ('PENDING','ACTIVE','LOW_QUALITY','REJECTED','TOMBSTONED')),
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
CREATE INDEX idx_candidates_resource ON candidates(resource_id, state);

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
  next_retry_at INTEGER,
  attempts INTEGER NOT NULL DEFAULT 0,
  last_error TEXT,
  PRIMARY KEY(resource_id, target_node_id, target_epoch)
);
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

### 8.2 Control Plane D1

最小实体：`nodes`、`memberships`、`releases`、`users/devices`、`capabilities/revocations`、`votes`、`candidate_scores`、`abuse_events`、`rollouts`。

Control Plane 不保存实际 Artifact 正文。中心 `Directory` 是可签名快照，而不是每个请求查询节点 D1 的同步依赖。

### 8.3 R2 Key

```text
blobs/sha256/{first2}/{next2}/{full_64hex_hash}
```

写入顺序：**输入鉴权与校验 → Blob hash 复算 → R2 不可变写入 → D1 transaction 提交元数据**。R2 与 D1 无跨服务原子事务，允许出现可清理的孤儿 Blob，禁止提前提交引用不存在 Blob 的 `ACTIVE` 记录。

---

## 9. HRW、Membership 与 Node Directory

### 9.1 放置规则

```text
owners = HRW(resource_id, signed_directory.active_nodes).top(2)
```

同一个 Resource 的所有候选版本、Submission 和 Blob 按相同 Owner 集合放置，默认副本数 `2`。不能按 Candidate ID 再单独 HRW。

冻结 HRW 的域分离标记、framing、UTF-8、hash、字节序和 tie-break，提供 TypeScript/Go 相同测试向量；不要使用当前语言环境的字符串排序默认行为做跨实现协议。

### 9.2 节点状态

```text
JOINING → ACTIVE → SUSPECT → DEAD
                   ↘ ACTIVE（恢复）
ACTIVE/SUSPECT → DISABLED（人工/风控禁用）
```

只有 Directory 中的 `ACTIVE` 节点参与新放置；`SUSPECT` 是否立即影响新放置由**明确版本化的 Directory 生成规则**决定，客户端不可本地根据 timeout 修改全网 Owner 集合。

每次有效节点集合变化递增 `membership_epoch` 并发布**不可变签名快照**到中心 KV；`directory:current` 只是最终一致指针，客户端可短暂继续使用旧版本，但必须有过期、fallback 和更新机制。

### 9.3 安全 Directory

必须包含：`epoch`、`created_at`、`expires_at`、`protocol_version`、`replica_count`、`node_id`、`endpoint`、`public_key`、`key_id`、`signature`。

节点和客户端验证：签名、时间窗口、Epoch 递增、协议兼容、Endpoint 格式。旧缓存可以用于**降级读**，不能无限期用于新的有权限写入或修复。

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
4. 若 Control Plane 无法连通：可以在有效的最后签名目录和有效设备凭证内离线 GET；目录/准入凭证过期后，**不能因为 fallback 自动信任新中心或未知节点**；写入 fail-closed。
5. 官方 Root 更换只能通过旧 Root 签名的 Keyring/Trust Manifest 过渡（建议 current/next 双信任窗口，紧急根泄露另走人工发布补救）；不采用首次连接即信任（TOFU）。
6. 开发调试 Control Plane 允许自定义 URI/密钥，但必须在非生产构建开关显式开启，并在界面标注测试网络，且它的证书不得被生产接受。

测试：控制域名 DNS 被替换、恶意 302、同域名自签 payload、错误 `network_id`、伪造 Node Certificate、过期 Directory、跨环境 Token、Root 更换与恢复均不能绕过官方信任校验。

---

## 10. 写入、复制与 Read Repair

### 10.1 新 Candidate 写入

```text
Client
  → 当前 Owner B (Capability + ResourceDescriptor + Blob + Submission)
  → B 鉴权 / Namespace 校验 / Hash 重算 / 额度检查
  → B R2 + D1 本地提交
  → 返回 Candidate ID + 本地 durable status
  → ctx.waitUntil(replicate to Owner C)
```

B 不可用时 Client 可按同一签名 Directory 写另一个 Owner。返回成功需要区分 `local_committed` 与 `replicated`，不可把本地成功伪装成双副本完成。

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
- 目标节点自行校验当前 Epoch、Owner 身份、Node Signature、Source 身份、过期时间、重放风险、Blob SHA-256 与 Namespace Policy。
- C 暂时 timeout 时不擅自向 D 写：待 Control Plane 正式将 C 标记 DEAD 并发布新 Epoch，HRW 改为 `[B,D]` 后才修 D。
- `ctx.waitUntil()` 只是**尽力而为的短任务**，不是持久 Job 队列；长对象、大量候选的修复应切分/下次读继续，或以后接入 Queue/DO Alarm。
- 冷门数据可能永远不触发 Read Repair，这是预期的最终一致语义；不承诺自动立即恢复所有副本。

### 10.3 双副本均丢失

两个当前 Owner 都返回 MISS/不可取，客户端按 Namespace 重新生成并提交。需要区分 **网络超时** 与真正 `NOT_FOUND`：不能因两个节点网络故障就直接宣布数据永久丢失。

### 10.4 Repair Envelope（草案）

```json
{
  "protocol": "san-repair-v1",
  "resource_id": "...",
  "source_node_id": "node-b",
  "target_node_id": "node-c",
  "membership_epoch": 11,
  "candidate_ids": ["..."],
  "manifest_digest": "...",
  "issued_at": 0,
  "expires_at": 0,
  "request_id": "...",
  "signature": "..."
}
```

需要规范化签名载荷、Key ID、大小限制、网络超时、429/409/503 的响应与重试规则。**签名只证明传输来源，不代表 Candidate 质量正确**。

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
用户 Node 校验目标版本、自己本地冷却时间与授权配置
                   ↓
POST env.DEPLOY_HOOK_URL（**只在本地 Secret 中**）
                   ↓
Cloudflare Workers Builds 运行用户 clone 中的 Bootstrap
                   ↓
Bootstrap 拉取并验签官方 artifact，保留本地 wrangler/bindings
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

### 12.2 强制与可选升级应区分

- 默认建议用户明确打开 `AUTO_UPGRADE_ENABLED` 后，Node 才自触发 Hook；若产品决定默认自动升级，必须在安装向导中提前说明官方代码会访问同一 Worker 的 Legacy bindings。
- Control Plane 可发布 `min_supported_protocol` 并拒绝过旧节点加入共享网络，但不能因此使旧 `/sync` 停止工作。
- 失败按指数退避，D1 `upgrade_state` 保存本地触发记录、失败次数、最近目标版本。
- Rollback 是把 `desired_version` 指向旧**不可变** Release，再触发构建；要单独确认 D1/DO schema 向后兼容。

### 12.3 签名与密钥

建议区分 `Release Signing Key`、`Directory Signing Key`、`Rules Signing Key`、`Capability Signing Key`、`Node Identity Key`。签名清单使用规范化格式、域分离、`key_id`、有效期，并内置公钥轮换策略。Root 私钥不能出现在 Node D1、公开仓库或用户 Worker。

### 12.4 Bootstrap 的关键 E2E 测试

- 志愿者 clone 不更新源码，修改官方 `desired_version` 后能升级 Node Runtime。
- 用户的 `AUTH_VALUE` 和 `DEPLOY_HOOK_URL` 保持存在，`SyncObject` 数据不变。
- D1 新 Schema migrate 正常，老 schema/失败迁移被阻止。
- Hook 被删除、失效、Build 失败、下载中断、签名错误时旧 Worker 仍可用。
- 官方 Release 兼容性不满足时拒绝部署，不自动破坏个人同步。
- 用户把 Worker 命名为非默认名称或旧 Worker 仍叫 `kiss-worker` 时，部署脚本都应正确保留现有身份。

---

## 13. 免费额度、成本与贡献者身份（v3.1 重点章）

### 13.0 事实与保证边界

**文档现状**：v3.0 原第 13 章只有“需要配额”的原则，并没有可直接实施的默认参数、账单风险分类或并发预算账本。v3.1 在此给出实施基线。

**必须明确区分三层**：

1. **Cloudflare Free 服务平台硬限制**：Workers Free、D1 Free、KV Free、SQLite-backed Durable Objects Free 达到对应维度免费限制后，平台通常拒绝继续进行超额操作。共享功能**和既有个人同步**共同消耗用户账户级额度，不会按 Worker 单独刷新。
2. **R2 订阅是独立的用量计费**：Standard 类有免费用量，但超过后可能正常产生账单。**Cloudflare Budget Alert 只是通知，不会自动关停**。即使 `WORKERS` 使用 Free 计划也不可推断 R2 超额不会收费。
3. **应用侧 Free Safe Mode**：强制限制本 `kiss-worker` 自己经过受控代码路径的共享访问。它无法限制同账户其他 R2 Bucket、其他 Worker、Dashboard、S3 凭据、旧版客户端，也不能视为 Cloudflare 帐户级硬费用封顶。

用户操作说明必须显示：**不愿接受任何潜在 R2 用量账单风险时，不启用 `SHARED_NODE_ENABLED`，保持 `personal` 档案。** R2 要启用订阅/账单，不能把“开始时免费用量”表述为“绝对永不收费”。

### 13.1 Cloudflare 当前 Free 参考（核对日期：2026-10-10）

| 资源 | Free 参考 | 备注 |
| --- | --- | --- |
| Workers | 100,000 请求/天、10ms CPU/请求 | 是账户级预算；超限受平台限制；共享与 `/sync` 竞争额度 |
| D1 | 500 万行读取/天、10 万行写入/天、单库 500 MB、账户总 5 GB | 超出 Free 限制读写可能失败 |
| Workers KV | 100,000 read/天、1,000 write/天、1GB | 超出同类型操作失败；全账户聚合 |
| SQLite-backed Durable Objects | 100,000 请求/天、13,000 GB-s/天，受 Free 存储/SQL 用量上限限制 | 原 `SyncObject` 正常消耗此额度 |
| R2 Standard | 10 GB-month 存储/月、100 万 Class A/月、1,000 万 Class B/月 | **可能按用量计费**；免费项仅适用于 Standard 存储类 |
| Workers Builds | 3,000 构建分钟/月 | 自动升级避免无意义循环 |

**不能把 GB-month 等同于某个瞬时磁盘容量的硬保证**。R2 的存储费用按账期内使用量计费。本应用对“当前占用 bytes”做保守限额，只覆盖自己管理的 Bucket 和受控路径。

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
SHARED_MAX_BLOB_BYTES = "2097152"      # 2 MiB/对象，超长内容先压缩；超限拒绝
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
- 默认最大对象 2 MiB 是起步保护值而非 Namespace 标准限制；更长 ASR/OCR 可先压缩或将应用设为可确认的 `custom`，后期开发 chunking/streaming。免费 Workers 的 CPU 时间也应纳入压测，不因 HTTP body 允许 100MB 就默认处理 100MB。
- 共享节点全网需要多样化能力，可公布节点在本地允许的 `max_blob_bytes`、`remaining_capacity_bucket`（粗略区间），使 HRW/Client 避免向不接受该对象的节点写入；**不能在没有明确 Membership 规则的情况下绕开当前 Owner 把副本私自写往第三节点**。大对象拒绝返回 `413 ARTIFACT_TOO_LARGE`，或 `507 NODE_CAPACITY_EXHAUSTED`。
- `custom` 应要求用户明确确认风险；对收费或更高预算不应仅由中心下发 Signed Rules 自动抬高本地限制。
- 建议由有效本地配置和远端 Rules 取**更严格的限制**；远端规则只能降低额度，不应擅自提高用户自定上限。

### 13.3 QuotaGuard：必须在调用 R2/D1 之前检查

新模块 `quota/` 维护以下预算账本（建议先使用单节点 D1 的 SQLite 原子条件更新；不能仅依赖 isolate 内存变量）：

```text
shared_budget_daily:
  date_utc, public_requests_reserved, uploaded_bytes_reserved,
  candidates_reserved, repairs_reserved, upgrade_triggers_reserved

shared_budget_monthly:
  billing_cycle_id, r2_class_a_reserved, r2_class_b_reserved,
  stored_bytes_committed, stored_bytes_reserved
```

规则：

1. 每次**共享** API 进入时先走成本低的公开路由过滤，后进行配额评估（包括鉴权、限制资源/客户端）。
2. **访问 R2 前**以单条 D1 条件更新/SQLite 原子事务预约预期操作数和对象大小；预留失败则 fail-closed 返回 `429 QUOTA_EXCEEDED` 或 `507`，**不继续触发 R2**。
3. PUT 按最大声明长度与服务端实际读入长度校验，实际 `Content-Length` 不可信；若是流式数据，应限制读取总字节数并验证 hash。
4. 无法证明远端操作没有开始时，保守地**不返还**预算，避免计费操作漏算；确认失败且未发生 R2 操作时可安全释放预约。
5. GET/RANGE/HEAD/MIRROR/REPAIR 都可能产生 R2 Class B/A 操作，**凡调用 R2 都从对应账本扣除，不只统计外部 HTTP 请求**。
6. 初始共享上传、Peer Repair、后台 `waitUntil()` 和定时任务共用同一预算，不得绕过守卫。
7. R2 空间预留采用 `stored_bytes_committed + stored_bytes_reserved + incoming_bytes <= SHARED_MAX_STORED_BYTES`；同 Hash 写入幂等去重，GC 只在确认对象真实删除后释放已提交用量。
8. UTC 天/计费周期与 Cloudflare 真实账期不一定一致；实现中应选择更保守的滚动窗口或由用户确认的 R2 账期；**软件账本只计算本项目受控请求，不代表 Cloudflare 官方账单统计**。
9. 监控指标/存储状态可能延迟；软件侧容量、Operation Budget、延迟任务上界要分开管。预算账本本身也会消费 D1 rows read/write，需计入压测。
10. 达到预算时：停止新写入、复制和修复；公开读在 R2 Class B/公共请求配额范围内继续；一旦读预算也满则拒绝共享读；**不要主动关闭 `/sync`、`/rules`**，但要承认账户级 Cloudflare 限制仍可能影响私人同步。
11. Cloudflare dashboard/S3/其他 Workers 绕过本系统代码时无法被本地 ledger 阻止，免费模式不保证账户无任何额外账单。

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
- Control Plane 对 Node 归属验证要避免“控制某个任意 URL 即声明拥有任意节点”；必须验证当前 Directory 认可的 Node Key，设置短时 challenge、request ID/nonce、证据到期和撤销状态。
- 重新部署/丢失节点时：Contributor Identity 不变，可绑定新 Node；所有者丢失其**唯一**私钥时，需要可信恢复/轮换流程，不能通过“知道 Node URL”自动接管贡献积分。

### 13.5 每个 Contributor 身份最多绑定 10 个客户端

**定义**：一个 `contributor_id` 在 Control Plane 全网最多持有 10 个 `ACTIVE` Device 绑定；同一身份控制多个 Node 时不翻倍。每个浏览器 profile、移动设备或重装实例都视为一个独立 Device。一个设备可以单独被 `REVOKED`，撤销后释放名额（撤销前旧 Token 仍可能在 TTL 内有效，需短期 Token 和在线撤销策略）。

推荐 D1 Schema：

```sql
CREATE TABLE contributors (
  contributor_id TEXT PRIMARY KEY,
  current_key_version INTEGER NOT NULL DEFAULT 1,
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

绑定时必须做**服务端事务级原子校验**，不能客户端先 `GET count` 然后再 `POST bind`：

```text
BEGIN atomic D1 operation
  verify owner signature of bind intent + short challenge
  verify new device proof-of-possession
  verify contributor is ACTIVE
  if device already ACTIVE: idempotent success
  else if ACTIVE count >= 10: reject DEVICE_LIMIT_REACHED
  else INSERT / reactivate device
COMMIT
```

可采用单条 `INSERT ... SELECT ... WHERE (SELECT COUNT(*) ...) < 10` + 约束/事务，在 D1 实际 SQL 语义下验证 2 个并发请求争抢第 10 个名额时只有一个成功；**不要以代码伪事务/先查后写代替真实原子语义**。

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

设备撤销后应使新 Token 立即拒签，并在能力模型内定义最长旧 Token 残存期（建议 15 分钟或更短）。高风险动作一律在线核对撤销，不仅依赖未过期离线 Token。设置设备绑定操作频率限制（例如每天最多变更 5 次），防止通过频繁撤销/绑定绕开“10 台同时使用”限制。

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
4. 支持长字幕压缩后再校验 2 MiB 限制；超限拒绝且不影响旧同步。CPU/内存需要在 Workers Free 实测。
5. R2 操作失败不会错误释放已经可能产生的计费预约；孤儿 Blob 有清理计划。
6. 10 个 Device 正常注册，第 11 个必须返回 409；并发两请求争抢最后席位仍只能绑定一个。
7. 撤销第 3 个 Device 后可以新增一个；被撤销设备不能领取新 Token，旧 Token 到期前的窗口有明确边界。
8. Node Key 无法伪造 Contributor Owner 签名，其他人的 Node 也不能冒名绑定贡献者。
9. Contributor 私钥不出现在 Control Plane/Node/其他设备存储、日志、响应中；Identity 丢失/恢复/轮换流程经测试。
10. 贡献权益只能提高**该 Contributor 在项目中的服务权限**，不能提高志愿节点本地 Cloudflare 用量预算。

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
  → GET /v1/contributors/me/rotate/challenge
  → 构造 ROTATE {network_id, contributor_id, old_key_version, new_public_key,
               nonce, not_before, expires_at}
  → 旧私钥签 ROTATE + 新私钥签 possession proof
  → POST /v1/contributors/me/keys/rotate
  → Control Plane 校验双签名、时间窗、nonce、身份状态、版本 CAS
  → D1 原子更新 current_key_version + 归档旧公钥 + rotation audit
  → 返回官方签名 Rotation Receipt；Owner 本地备份新 Key
```

轮换后：同一个 `contributor_id` 的全部 Node 归属和 **最多 10 个 ACTIVE Device** 原样保留；签发新的设备凭证时使用新的版本，已有短期 Token 最多在其有效期内继续有效（例外：安全事件下主动撤销，配合撤销列表）。旧公钥保留供历史 Signature 验证，但不得再签新的管理动作。**不自动更换 `AUTH_VALUE`**。

**情形 B：旧私钥丢失（恢复）**：首次创建身份同时生成另一把离线 `Recovery Key`（建议独立公钥，保留 `recovery_public_key`，绝不存恢复私钥）。流程 `POST /v1/contributors/recover/start` → 冻结敏感操作 → 恢复 Key 签名挑战 + 新主 Key PoP → 延迟生效/向现存设备发送异常提醒 → 管理端审计 → 签发 Recovery Receipt。**若既无旧主私钥也无恢复材料，严禁仅靠 `/sync` 密码、Node URL、Cloudflare 部署名、邮箱文本来自动认领旧 Contributor；必须重新开户或经明确独立高保证人工流程。**

**情形 C：疑似泄漏（应急）**：将旧 Key 标为 `REVOKED`，撤销关联 Owner 会话，冻结敏感授权动作，发布高优先级签名撤销记录。数据面普通短期读凭证可失效稍慢，但 `device:bind`、`node:link`、`key:rotate` 等管理操作必须在线确认或核验足够新的撤销快照。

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

Key Rotation 验收：并发两次只能有一次版本递增；旧签名只能作历史验真；贡献统计和 10 台席位不变；两端失去连接时重试幂等；恢复 Key 不能用于 `/sync`；恢复失败时旧 Contributor 不可被接管。

### 13.12 节点所有者可直接查询本节点用量（v3.2，MUST）

**不建议中心持有所有节点详细使用记录。** 使用 KISS Translator → 节点管理页面直连其拥有的 Worker，依据设备的 Owner 授权查询本地状态：

```text
KISS Translator (Device Key + short-lived Capability)
  → GET https://<your-worker>/v1/node/me/stats
  → Node 本地验证 Proof-of-Possession + scope=node:stats:read
  → Node D1 存储的预算/统计快照（不调用 Control Plane）
  → optional Node Signature 保护响应完整性
```

**不要把 Contributor 长期私钥作为 HTTP `Authorization: Bearer <private-key>`**。允许通过经 Owner Key 签发的独立有限期 Node Owner Capability 或经官方授权的 Device Capability 访问，`aud` 要绑定指定 `node_id`，并检查 `contributor_nodes` 当前关联的最近已签名归属证明。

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

**不得误导**：本地估算只能显示该 `kiss-worker` 的受控代码路径，并不等于 Cloudflare 账户正式计费用量或准确账单；官方 Dashboard 才显示账户级真实消费。本机的 `QuotaGuard` 必须原子记账；高频统计优先使用预算账本现有计数器、批量/低频聚合，避免“每个 GET 都额外写一条 D1”。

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
X-SAN-Signature: <DeviceKey.signature_of(method, canonical_path, query_hash, body_sha256, timestamp, nonce, token_hash, network_id)>
```

签名 input 使用明确的 length framing/JCS，禁止直接拼接易歧义文本。Node 校验官方 Auth Root 签名、`network_id`、`aud`、`scope`、`exp`、设备绑定公钥、PoP、timestamp 时间窗及写入请求 nonce 防重放。对于无状态 GET：也应包含 PoP 防 Bearer Token 被中转节点窃取后复用；高风险写操作的 nonce 去重须持久/原子保证。轻度只读重复可用短窗缓存/窗口校验，需明确重放可接受界限。不得在 URL query 上传 token、长期私钥或旧同步密码。

建议：**读 Capability TTL 默认不超过 24 小时**，写 Capability TTL 初始建议不超过 2 小时，客户端过期前带随机抖动续签并缓存；Node 离线验签减小中心调用。设备撤销立即拒签新的 Capability，旧的可在 TTL 内有效；重大安全事件签名 revocation delta + 高风险动作在线确认，权衡中心额度与撤销速度。读 Key 过期后中心不可用则拒绝受保护读取，**不采用可绕过认证的匿名 fallback**。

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

**具体建议**：

1. MVP 采用较低频、自适应 + 随机抖动 Node 心跳（例如 30–120 分钟），并将 `ACTIVE/SUSPECT/DEAD` 的过渡阈值与心跳周期关联；不按每次 API 请求上报健康。
2. 用客户端本地 timeout/fallback 完成大部分可用性处理；Node 自报状态只能作为线索，状态转移需要中心采样探测或多源观察，避免恶意节点反复改变 Membership。
3. Directory/Namespace/Rules 使用**按 Epoch/Version 固定 URL 的不可变签名快照**，客户端设置 ETag / Cache-Control / last-known-good；KV 指针最终一致，必须明确旧值、miss cache 与紧急吊销边界。签名快照静态服务可迁移至 GitHub/jsDelivr 或其他 CDN，但不能假定动态写入可以使用静态 CDN。
4. Node 不在中心登记每条 Candidate/Blob；投票事件先由 Node 验签、去重并批处理摘要或 signed deltas，中心只做低频治理聚合；扩容时可用按 Namespace/Resource Hash 的独立 Ranking Indexer 或 Durable Object 分片替代单个 D1 热点。
5. 令牌续签在客户端缓存，未过期不调用中心；多设备各自独立随机抖动，中心验证限流、批量状态查询，避免同时续期尖峰。
6. 官方中心 D1 表的写入频率必须设置 SLA/预算；监控 CPU、请求量、D1 rows read/write、KV 操作、签发成功/失败。**变更免费额度配额是产品运营决策**，升级到付费账户或迁移平台需经人工授权。
7. 将中心数据持久层封装为 `ControlRepository`，Auth Issuer、Directory Publisher、Release Service、Namespace Registry、Vote Aggregator 解耦；对外 API、签名 Canonical Payload、Resource ID/HRW 不依赖 Cloudflare。未来可迁移到 Docker + SQLite/PostgreSQL、Deno Deploy + DB、或分拆控制面服务；公钥与旧 `network_id` 迁移须用可信签名公告，不能偷换中心。
8. 明确容量红线：如连续 7 日预测超出免费 Worker 请求预算 70%、控制面 D1 热点逼近单库可接受延迟或健康/鉴权队列积压，暂停新功能、降频、扩大缓存、拆分服务/更换托管；不要等到撞免费限制才处理。

**验收容量测试**：用模拟 100 / 1,000 / 10,000 节点计算心跳与登录负载；并发 100/1,000 客户端直接 GET 时中心请求数不随之增加；中心宕机现有 Token 在有效期内访问可继续，过期必须拒绝；大规模 Node Directory 快照需要基准评估体积、签名校验和 HRW(N) CPU，必要时采用版本化 Node Set Shards，不允许客户端每个 Resource 请求重算所有 N 节点造成昂贵扫描。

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

**Control Plane D1**：`contributor_keys`、`contributor_key_rotations`、`contributor_recovery_keys`（可选，公钥为主）、`device_capability_issuance`（可仅记录撤销/审核记录，非每次签发日志）、`node_admission_certificates`、`revocations`、`namespace_versions`、`network_trust_manifests`。所有表迁移需 `CREATE TABLE IF NOT EXISTS`/新 migration，不能直接覆盖 v3.1 用户数据。

**Node D1**：`node_usage_snapshot`（粗统计）、`quota_ledger`（沿用 v3.1）、`node_owner_grants_cache`（经签名验证并具有有效期）、`nonce_replay_window`（高风险写操作使用）、`namespace_capabilities`（可选）。

**客户端设置**：`legacy_sync_secret`（仅对接旧 `AUTH_VALUE`，保持老存储语义）、`contributor_id`、`contributor_owner_key_ref`（仅可信端/安全仓）、`device_id`、`device_key_ref`、`network_access_capability`（短期）、`owner_nodes[]`、`network_trust_version`；不得把身份私钥以普通字符串同步到 Legacy `/sync` 内容。

---

## 14. Go / Docker 后端策略

现有 `main.go`、`Dockerfile`、`docker-compose.yml` 不应被删除。它是 Cloudflare 外的既有用户能力，也是未来多平台节点的自然起点。

- **阶段一**：仅迁移文件位置、保留原 `APP_KEY`、`APP_DATAPATH`、`/sync`、`/rules`、秒/毫秒兼容、原有文件数据可读，继续运行 `go test ./...`。
- **阶段二（后续）**：以 `docs/protocol.md` 为依据实现 Go 版本 Artifact SDK/Node，存储适配 SQLite + 文件系统；共享相同的规范化测试向量。
- 不强求 TS 与 Go 逐行同构；要求线协议、签名、Hash、HRW、错误码兼容。
- 未来可添加 R2/S3、Blossom、IPFS 或其他 Blob adapter，但首版不得因此推翻 D1/R2 实现。

---

## 15. 开发分期：每阶段必须可验收

### P0 — 基线备份、旧协议冻结（阻断项）

**产出**：基线说明、Golden Tests、升级操作与回滚说明。  
**任务**：冻结 `src/index.js` / Go 的行为、密码盐、API 形状、DO class、KV 懒迁移、时间戳逻辑；创建隔离测试环境。  
**验收**：现有 Vitest 全绿 + Go Tests 全绿；人为生成旧 KV 记录后升级仍可取回；并发乱序不回退。  
**回滚**：恢复代码版本，数据布局不变。  
**禁止**：本阶段加入公开 Artifact API、变更资源 ID 或清理 DO/KV。

### P1 — 无行为变化的 Monorepo 重构

**产出**：`apps/node`、`packages/*` 目录和兼容 `src/index.js`。  
**任务**：提取旧同步 handler 与 DO 类；保留根 `wrangler.toml`、现有 npm scripts 或兼容别名；在 CI 运行 `npm test`, `npm run build`, `go test ./...`。  
**验收**：所有 Legacy Golden Tests 无变化；生产影子环境可用，旧正式地址不用修改。  
**回滚**：切回旧代码，不涉及 DB 数据迁移。

### P2 — Shared Core 协议冻结

**产出**：`docs/protocol.md`、`packages/protocol`、`packages/placement` 和规范化 fixtures。  
**任务**：资源 ID、候选 ID、Blob Hash、Submission ID、HRW、版本协商、错误码与签名信封。  
**验收**：跨运行确定性、输入字段顺序变化 ID 不变、实质不同输入 ID 不同、恶意输入被拒绝。  
**回滚**：只影响尚未公开的共享 API。

### P3 — 单 Worker、单节点共享功能（默认关闭）

**产出**：Node D1 migrations、R2、Namespace 基础校验、Candidate CRUD。  
**任务**：引入 `ARTIFACT_DB/ARTIFACT_BLOBS`；`SHARED_NODE_ENABLED=false` 时所有共享写入拒绝；引入 Free Safe Mode 及预算账本，启用后可提交多 Candidate、默认最佳与指定版本。  
**验收**：关闭共享时 `/sync` 不受影响；两个 Candidate 均可读取且不可覆盖；超出任一 Shared Budget 时拒绝新共享操作并保证 `/sync` 路由正常；R2/D1 失败不污染私人数据。  
**回滚**：保留新共享 D1/R2 但停止使用，不删除数据。

### P4 — 官方 Control Plane 与安全 Directory

**产出**：Node Register、Heartbeat、Membership Epoch、Signed Directory、KV 分发。  
**任务**：官方 Worker 独立部署，用户 Worker 可选注册；节点 ACTIVE/SUSPECT/DEAD/PAUSED 生命周期。  
**验收**：3 节点签名目录可用；目录过期/签名错误 fail closed；Control Plane 故障时旧目录下 GET 降级可读。

### P5 — 双 Owner、服务端复制及增量 Read Repair

**产出**：`Client → B → C` 复制与 Resource Set Digest / 缺失 Candidate 修复。  
**验收**：杀 A 得新 `[B,C]`，读 B 能补 C；C 仅 timeout 时不擅自写 D；C 正式 DEAD 新 Epoch 后补 D；错签名、错 Hash、错 Epoch 被拒绝。

### P6 — 写入身份、恶意数据治理

**产出**：Contributor Identity、Node 归属证明、设备绑定（上限 10 台）、Device Credential、Capability、Namespace quota、Candidate 状态及 Abuse 基础。  
**验收**：匿名只读、低权限写受限制、10 台可绑定/第 11 台拒绝、撤销后可重新绑定、Node 归属伪造失败、贡献者私钥不分发给设备、伪造模型信息不产生“自动可信”、HTML/脚本无法通过公开规则执行；Legacy auth 独立。

### P7 — 评分、投票及淘汰

**产出**：Candidate Score Snapshot、默认 Top、版本切换、账户投票、Soft Tombstone。  
**验收**：Score 更新不改变 Candidate ID，B/C Score 缓存可最终同步，旧客户端 `/sync` 不回归。

### P8 — 新用户一键部署和旧用户迁移向导

**产出**：自包含 `deploy/node-bootstrap`、README 安装指南、旧部署升级路径、存储绑定检查脚本。  
**验收**：新用户 1 个 Worker；已有用户原地升级旧数据不丢；不能因 Deploy Button 误建新 Worker 造成丢数据错觉。

### P9 — Signed Release 与自升级

**产出**：签名发布 CI、Release Manifest、Hook 自触发与灰度/回滚。  
**验收**：clone 停在旧 commit 也能获取新 Runtime；Secret 和 DO 数据保留；签名错误绝不部署；失败自动退避。

### P10 — 第二批 Namespace、Docker 分布式节点与优化（后期）

**产出**：OCR、网站翻译规则、Subtitle Translation、Go Node 适配；必要时加入分块和持久修复队列。  
**验收**：跨语言协议 fixtures 一致；不同 Namespace 各自通过专用校验；不增加私人同步部署门槛。

> **建议首个真正可公开试用的里程碑**：完成 P0–P5，并在公开写入前补齐 P6 的最低 Capability、限额与内容校验。P7–P9 按真实用户需求推进，但正式宣传“一键部署＋自动升级”前必须通过 P8/P9 的完整验证。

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
2. **新部署且无共享参与**：一键新建 → 仅 `AUTH_VALUE` → Personal Sync 可用，共享不注册、不写数据。
3. **主动加入共享**：启用 → Node D1/R2 正常 → Control Plane 入网 → GET/POST/Repair 工作。
4. **共享功能故障**：人为断开 R2/D1/控制面 → `/sync` 仍可正常使用。
5. **自升级**：配置 Hook Secret → 官方 Release 更新 → 节点自己触发，旧数据/Secret/bindings 保留。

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

以下尚不是原始 v2 的硬性决策，实施时按建议默认值推进并记录：

| 议题 | 默认建议 | 需要验证 |
|---|---|---|
| 新安装入口 | `deploy/node-bootstrap` 完全自包含 | Deploy Button + KV/DO/D1/R2 在独立账户的 provisioning 实测 |
| 旧用户自动升级桥接 | 先一次性手工升级 Bootstrap，再启用 Hook | 保留 Worker name、旧 bindings、老 DO 的升级脚本 |
| 共享节点开关 | 默认 OFF，双重校验 | 空值/旧 Secret/失败安装情形 |
| 个人/公共隔离 | 同 Worker 逻辑隔离，高安全用户可拆 Worker | 安全声明与审查机制 |
| 自升级 | 用户显式 opt-in | 代码签名、Build 来源、密钥保留 |
| Node 私钥 | 节点身份签名，持久保存且不导出 | 存在本地 D1 时的保护与密钥轮换；不可视为全网 Root |
| 大 Blob | 初始严格限额，后期再做分块 | 长视频实际测量、Worker 流式处理 |
| 评分存储 | 中心投票/信誉、节点缓存签名分数 | 分数快照按 Resource 同步、最终一致语义 |
| 退出网络 | 停止新写入并更新 Directory | 已存公开数据的迁移/保留/删除和用户告知 |
| Docker v2 | Cloudflare 协议冻结后再移植 | SQLite/FS Adapter、跨语言测试 |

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

---

## 19.1 v3.2 平台与安全核查（2026-10-11）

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
| Contributor Key 轮换和恢复 | P6 | 同 ID、10 设备席位与贡献历史保留；旧 Key 禁管理；恢复不能用 Legacy 密码冒充 |
| Network Key-only 准入 | P6（上线共享前阻断） | 所有 Shared GET/HEAD/LIST/BLOB/PUT 无有效 Device Capability 都 401/403；PoP 防 token 被恶意节点重用 |
| Node Owner 用量面板 | P3/P6 | KISS Translator 直连所有者 Node 查估算用量/额度；非所有者不能读；无需中心聚合 |
| 控制面容量预算 | P4/P6 | 1万 Node/不同心跳频率的成本模型；GET 峰值时中心请求不随 QPS 线性增加；超预算迁移计划 |

> **阶段顺序安全修正**：旧 P3 单 Node 的共享 CRUD 可以先在本地/隔离测试网络开发，但上线到志愿者正式网络并开放任何共享读写前，必须完成 P4 官方信任锚和 P6 Key-only 准入。即 P3/P5 的功能性测试不等于可提前公开生产开关。

## 20. 最终架构原则与推荐启动任务

**最终原则**：

> 新开发只走 `dev`，`master` 只发布；Contributor Identity 是可轮换 Key 的稳定 ID；官方签名信任根固定；初期共享 API 全部基于 Device Key + 短期 Network Capability + PoP 准入；Namespace 版本化并允许渐进升级；Node 本地提供所有者用量统计，读写主流量与详细指标不经过中心。**旧 `AUTH_VALUE` 与新身份永不互通。**

> 同一个公开 Monorepo，官方运营独立 Control Plane，普通用户仅部署一个兼容个人同步的 `kiss-worker`；旧 `KV + SyncObject + AUTH_VALUE + /sync + /rules` 永远是兼容保护面。用户主动启用 Shared Artifact Node 后，新公共业务仅使用独立 D1/R2；`Namespace → Resource → Candidate → Blob → Submission` 是通用数据模型；HRW 对 Resource 进行双副本放置；服务端按最新签名 Directory 进行尽力而为的增量 Read Repair；恶意写入通过 Capability、配额、Schema、内容 Hash 和评分机制抑制；官方 Signed Release 经节点本地 Deploy Hook 升级，但不能擅自改变用户部署配置或私有数据。

**建议交给 AI 的第一项开发任务**：

> 在 `fishjar/kiss-worker` 创建/同步 `dev`（以当前 `master` 为起点）并从 `dev` 开展 **P0：旧协议冻结与兼容回归测试**。不得修改对外 API、Wrangler 的 Worker/DO/KV 身份、存储数据与 Cloudflare 生产资源。完善 Vitest 与 Go Tests，针对历史 KV→DO 懒迁移、`/sync` 并发和 timestamp、`/rules?psk=`、Secret 缺失等建立可重复 Golden Tests；产出仓库现状审查与逐步重构风险清单。完成后，再执行 P1 Monorepo 重构。

