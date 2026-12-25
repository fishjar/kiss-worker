# 仓库演进、部署升级、控制面运维与多后端规范

> **定位**：本专题承接原总纲 §4、§12、§13.14–§13.15、§14，作为 Monorepo 演进、两类安装入口、Signed Release 与 Deploy Hook 自升级、控制面轻量化/运维策略（含决策 D-11）、TypeScript 迁移与 Go/Docker 策略的**单一真相源**。\
> **关联文档**：[架构决策台账](../decisions.md) · [开发启动页](../development-start.md) · [存储与配额规范](storage-and-quota.md) · [安全与身份规范](security-and-identity.md)

---

## 1. Monorepo 组织与两类安装入口

### 1.1 渐进式目录演进（P1 实施）

```text
kiss-worker/
├── src/index.js                 # 原入口兼容桥（过渡期必须保留）
├── wrangler.toml                # 原地升级入口，保留 name/bindings 与 [exports.SyncObject]
├── package.json                 # P0 用 npm；P1 一次性切换 pnpm（移除根 package-lock.json）
├── pnpm-workspace.yaml          # P1 引入
├── apps/
│   ├── node/                    # entry.ts, legacy-sync/, artifact/, identity/, quota/, replication/, admin/, migrations/
│   └── control-plane/           # 官方控制面（src/, migrations/, wrangler.toml, cli/）
├── packages/
│   ├── protocol/                # 线协议、错误码、JCS 规范化
│   ├── auth/                    # Capability / PoP / Offline Root 证书链验签
│   ├── placement/               # HRW、membership 测试向量
│   ├── crypto/                  # Hash / Ed25519 标准对象
│   ├── schemas/                 # 公共 Runtime 校验
│   ├── namespaces/              # Namespace Policy 注册表
│   └── client-sdk/              # 跨端共享客户端 SDK
├── deploy/node-bootstrap/       # 新用户一键部署自包含子目录（独立 package.json 与 lockfile）
├── main.go / main_test.go       # P0–P9 保留根目录 Go 兼容入口
└── docs/                        # development-start.md, decisions.md, legacy-sync-contract.md, specs/
```

### 1.2 两类安装入口与 DO 保护红线

- **A. 已有用户：原地升级路径（最高优先级）**
  - 保持现有 Worker 名称、URL、`KV`、`SYNC_OBJECT`、`AUTH_VALUE` 不变。在[根目录配置](../../wrangler.toml)独立声明共享类和绑定。personal 不启动共享任务。
  - 停在旧构建脚本的用户 Fork 必须先完成一次手工/向导式 Bootstrap 迁移，再启用自动拉取；禁止用 Deploy Button 新建同名不同资源的 Worker 冒充原地升级。
- **B. 新用户：Deploy Button → 自包含 `deploy/node-bootstrap`**
  - 不得依赖 `../../packages` 或 `workspace:*`；默认安装仅需 `KV`、`SYNC_OBJECT`、`SHARED_NODE_OBJECT`（按需 opt-in 启用）与 `AUTH_VALUE`。共享绑定在明确启用后使用。
- **禁止误迁移既有 DO**：保留 `[exports.SyncObject]` 导出名与 `storage = "sqlite"` 声明；新增的 `[exports.SharedNodeObject]` 必须使用独立类名与独立绑定名，与 `SyncObject` 物理隔离；不得将 `exports` 与旧 `migrations` 混用，也不得新建 `SyncObjectV2` 冒充无损升级。

---

## 2. 分支模型、Signed Release 与自升级

### 2.1 分支与官方发布流水线（决策 D-02）

```text
feature/* → PR → dev → CI / staging / test fixtures
                       ↓ release PR + approval
                   master → tag vX.Y.Z → CI build/test/sign → immutable release
                                                 ↓
                                    Official Production Node Builds
```

- `dev` 是唯一日常开发集成分支，AI 不得直接 push `master`；`master` 仅经审核 Release PR 合入并配置分支保护。
- 正式生产部署仅绑定 `master`；`dev` 只能部署至独立 staging 环境。Git Tag、签名 Manifest 与产物须与 `master` 对应 commit 严格一致。

### 2.2 一次配置的签名自动升级（D-12、D-16）

独立于工程重构和协议冻结，可在 P0 前后尽早在隔离环境验证最小原型。P8/P9 的新安装、原地升级和失败恢复验收通过后，才可开放外部志愿者试点。

1. **建立信任**。用户从核验过的官方版本安装自包含 Bootstrap，固定初始 Offline Root 公钥、依赖锁和部署命令，保护用户仓库的构建分支。Bootstrap 更新也须由已信任版本验证签名和摘要。若分支或构建权限已失守，停止自动升级并从已知可信版本手工重建。
2. **一次配置**。连接 Workers Builds，显式选择自动升级并设置一次运行时 Secret `DEPLOY_HOOK_URL`。不得记录或上传 Hook、用户 Cloudflare API Token。构建环境与运行时 Secret 隔离。personal 不依赖共享 Alarm，可手工升级。
3. **发布与触发**。Offline Root 签署静态 `release-channel-stable.json`，绑定网络、发布序号、目标版本、产物摘要和有效期。共享节点由统一 Alarm 每日检查一次并加随机抖动，验证签名和更高序号后持久记录意图，受冷却、单任务互斥及每日一次触发限制。POST 只触发指定分支。重复返回的 `build_uuid` 关联同一任务。
4. **安全部署**。构建从静态源独立验签，不反查运行中的节点。下载精确版本产物，执行前核对 SHA-256。用户的名称、域名、Secrets、KV 和 DO 绑定及本地开关不得被产物覆盖。首次安装必须确认无既有部署。升级须在同一部署互斥区内从可信持久记录核实最高已部署 `release_sequence`，部署前重查，拒绝回退和过期任务。同序同摘要幂等，同序异摘要拒绝。无法验证历史、锁或版本归属时停止自动部署，禁止以临时构建缓存代替持久记录。
5. **确认与恢复**。记录待触发、已触发、构建中、构建成功、已部署、运行确认及失败或未知状态。使用可验证的构建结果区分构建成功与部署成功，只有新 Runtime 的签名回执匹配节点、版本、序号和产物摘要才标记 VERIFIED。超时先核对部署状态，失败退避，状态不明禁止盲目重发。必要时停用 Hook，手工恢复同布局已知良好版本。正式回滚发布更高序号的新签名清单，Schema 按 Expand → Deploy → Contract 演进。
6. **统一生产入口**。Hook、Git 自动构建、Actions、CLI 均受相同发布检查约束，禁止普通 push 或 dispatch 绕过门禁。保留生产配置原状直到单独实施发布任务。

[Deploy Hooks](https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/) 只提供有限窗口去重，不能充当部署锁。[Builds Configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/) 支持自定义部署命令。独立原型必须验证实际构建权限、持久序号来源、并发互斥、回执和首次配置步骤，记录可复现方案。未证实前不得承诺平台自动提供这些能力。

### 2.3 Cloudflare Error 1042 与后台调度运维边界

- 同 Zone 的 Route、workers.dev 和 Custom Domain 行为不同。按目标分别验证默认 fetch、`global_fetch_strictly_public` 及适用时的 Service Binding。Custom Domain 支持同 Zone 调用。1042 也可能表示 workers.dev 路由关闭或尚未传播，不能推断账户归属。官方种子节点优先分账户部署以隔离额度。[错误说明](https://developers.cloudflare.com/workers/observability/errors/) · [Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) · [Fetch](https://developers.cloudflare.com/workers/runtime-apis/fetch/)
- 遵循[单一 Alarm 调度与重试规则](storage-and-quota.md)，区分普通 Worker 和 DO 的 CPU、调用与时长预算。

---

## 3. 控制面轻量化、容量模型与 MVP 运维策略

### 3.1 中心轻量化原则与容量公式

常规 Resource GET / Candidate 切换 / Blob GET / Candidate 提交 / Peer 复制修复 / 本机用量统计，**中心参与频率均为 0**。

**控制面每日请求容量模型（Workers Free 上限 100,000 请求/天）**：

$$R_{\text{day}} \approx N \cdot \frac{24}{h} + D \cdot \frac{24}{T_r} + D \cdot f_w \cdot \frac{24}{T_w} + R_{\text{snapshots}} + R_{\text{admin}}$$

其中：`N` 为节点数、`D` 为活跃设备数、`h` 为心跳间隔小时、`Tr/Tw` 为读/写凭证有效小时、`fw` 为持续写设备比例。
- 假设心跳 2 小时、读凭证 24 小时、写凭证 2 小时、持续写设备占 10%，每千节点加一万设备约 34,000 请求/天，双倍规模约 68,000。万节点仅心跳即 120,000。另计准入与低频合成探测、注册、重试、管理、静态源回源与控制面 D1 读写行。此为估算，写凭证按需续签。
- CDN 发布签名短缓存 `latest.json`，列出网络、单调序号、有效期以及 Directory、Namespace、Rules、Revocation、Tombstone 各自的版本、不可变 URL 和摘要。先发布版本文件再切换索引。节点验证签名和防回退记录，只取变化文件，校验后原子替换。ETag/304 不续签，缺版本或过期按授权时效降级，禁止逐请求访问中心。
- **容量红线与解耦**：连续 7 日预测超 Workers Free 70% 或 D1 热点逼近阈值时，立即降频、扩缓存、升级付费或迁移托管。中心持久层封装为 `ControlRepository`，协议与签名不绑定 Cloudflare，支持平滑迁往 Docker + SQLite/PostgreSQL 等自托管环境。

### 3.2 Control Plane MVP 运维与治理策略（已拍板决策 D-11）

> [!IMPORTANT]
> **决策 D-11**：官方 Control Plane 面向项目维护者自用，**MVP 阶段不开发公网 Web 管理后台**，统一采用 **本地离线签名 CLI + 受保护的最小 Admin API + 只读健康/水位状态页**，以最小化攻击面并天然匹配 Offline Root / Intermediate 签名体系。待网络规模与治理工单增长后（P7+），再按需建设 Web Admin UI。

**Control Plane 最小治理接口与 CLI 动作清单（P4/P6 冻结）**：

| 治理域 | CLI / 最小 Admin API 动作 | 生效载体 |
|---|---|---|
| 节点成员治理 | 审核/封禁恶意节点、强制切 `READ_ONLY` 或 `DISABLED`、触发重签 Directory | 新 Epoch 签名 Directory 快照 |
| 身份与密钥治理 | 封禁滥用 Contributor、紧急吊销 Device/Online Key、处理异常恢复审计 | 新版本签名 Revocation Snapshot |
| 内容合规治理 | 对违规/版权争议 Resource 或 Candidate 签发全网 Tombstone 或显式恢复事件 | 签名 Tombstone 增量快照 |
| 协议与发布治理 | 签发新 Namespace Manifest、类型访问策略、灰度/回滚 Release 部署指令 | 不可变签名 Manifest / Release |
| 可观测只读页 | 展示在线/异常节点数、当前 Epoch、Control Plane Workers/D1/KV 配额水位 | 只读 `/v1/control/status`（脱敏） |

---

## 4. TypeScript 迁移策略（决策 D-04）

- **新共享模块全面严格 TypeScript**：`apps/control-plane`、`packages/*`、`apps/node/src/{artifact,identity,quota,replication,admin}` 开启 `strict`、`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes`（逐步），执行 `tsc --noEmit`、Vitest 与 `wrangler types`。
- **Legacy JS 渐进迁移**：`SyncObject` 与 `/sync`、`/rules` 须先由 P0 Golden Tests 锁定行为，P1 提取至 `apps/node/src/legacy-sync/`，验证零回归后再按需逐文件迁 TS。
- **编译期类型不替代运行时校验**：所有跨网络 JSON 与 Signed Manifest 均须运行时 Schema/Validator 校验；新包严禁把 Node.js-only 依赖引入 Worker bundle。

---

## 5. Go / Docker 后端演进与升级规范

### 5.1 分阶段演进路线

- **阶段一（P0–P9：兼容与发布基线）**：
  - 保留根目录 `main.go`、`Dockerfile`、`docker-compose.yml` 及 `APP_KEY`、`APP_DATAPATH` 兼容，不因 Cloudflare 重构破坏 Docker 构建与双架构（`linux/amd64`、`linux/arm64`）镜像发布。
  - 补齐语义化版本镜像 Tag（从仅推 `:latest` 扩展为 `:vX.Y.Z`、`:stable`、`:latest`），并支持 `SIGTERM` 优雅停机（等待在途同步请求与文件落盘完成）。
- **阶段二（P10：Go 版 Shared Node，待 P2 协议与 fixtures 冻结后实施）**：
  - **P10.1 协议内核对齐**：实现 JCS、域分离 ID、Ed25519 证书链/PoP、跨故障域 HRW 与 Namespace 校验，100% 通过 P2 冻结的跨语言 fixtures（不要求与 TS 逐行同构，要求线协议、Hash、签名、HRW 与错误码完全兼容）。
  - **P10.2 隔离存储与配额**：共享元数据（SQLite WAL）、内容寻址文件 BlobStore 与磁盘/流量 QuotaGuard 强制落盘于独立子目录 `${APP_DATAPATH}/shared/`，与平铺在 `${APP_DATAPATH}` 下的旧私人 `.json` 文件物理隔离；默认同样 `NODE_PROFILE=personal` / `SHARED_NODE_ENABLED=false`，防止老用户拉新镜像后静默开启共享。
  - **P10.3 共享 API 与入网**：先落实独立审核或身份验证，再接入节点绑定、心跳、目录和 Repair。遵守相同的 Namespace、大小限制和单副本成功语义。
  - **P10.4 镜像签名与升级闭环**：将多架构 Docker 镜像的不可变 `@sha256:...` Digest 纳入官方签名的 `release-channel-stable.json`。

### 5.2 Docker 节点升级与回滚边界

- **严禁容器内自替换**：Docker 节点不走 Cloudflare Deploy Hook；**禁止**在容器进程内下载二进制自替换，也**禁止**要求用户将宿主机 `docker.sock` 挂载给 `kiss-worker` 容器。
- **标准升级方式**：
  - 手工升级：`docker compose pull && docker compose up -d`（停机前触发 `SIGTERM` 优雅关闭与 SQLite WAL checkpoint）。
  - 可选自动升级：由宿主机运维工具（如 Watchtower / Diun）按受控稳定 Tag（如 `:stable` / `:v2`）自动拉取镜像重建；Control Plane 可对低于最低安全版本的节点下发目录只读/暂停策略以提示升级。
- **数据迁移与回滚**：`${APP_DATAPATH}/shared/` 的 SQLite 迁移遵循 `Expand → Deploy → Contract`，回滚至同协议旧镜像标签时私人同步数据与目录结构不受影响。
