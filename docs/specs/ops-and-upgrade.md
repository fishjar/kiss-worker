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
├── legacy/docker-go/            # Go 后端（晚于 Cloudflare 稳定版再评估迁移，P0–P1 留根目录）
└── docs/                        # development-start.md, decisions.md, legacy-sync-contract.md, specs/
```

### 1.2 两类安装入口与 DO 保护红线

- **A. 已有用户：原地升级路径（最高优先级）**
  - 保持现有 Worker 名称、URL、`KV`、`SYNC_OBJECT`、`AUTH_VALUE` 不变；根目录 [wrangler.toml](../../wrangler.toml) 仅声明旧 `KV`/`SYNC_OBJECT` 与可选的声明式 `[exports.SharedNodeObject]`（**不硬编码 D1/R2 绑定、不默认配置高频 Cron**）。老用户升级代码即可无缝保留 `personal` 零开销，未来 opt-in 启用共享时**无需绑卡、无需在控制台新建 D1/R2**。
  - 若 P10 面向大容量/付费节点引入可选 D1 + R2 Adapter，须通过独立配置文件（如 `wrangler.shared.toml` 或独立环境）注入绑定，绝不污染根目录默认配置。
  - 停在旧构建脚本的用户 Fork 必须先完成一次手工/向导式 Bootstrap 迁移，再启用自动拉取；禁止用 Deploy Button 新建同名不同资源的 Worker 冒充原地升级。
- **B. 新用户：Deploy Button → 自包含 `deploy/node-bootstrap`**
  - 不得依赖 `../../packages` 或 `workspace:*`；默认安装仅需 `KV`、`SYNC_OBJECT`、`SHARED_NODE_OBJECT`（按需 opt-in 启用）与 `AUTH_VALUE`，**免 R2 绑卡、免外部数据库初始化**。
  - **平台事实与产品选择分离**：Cloudflare R2 强制要求账号绑定支付方式才能启用；MVP 采用 `SharedNodeObject`（SQLite-backed DO）使新老用户均可在纯 Free 免绑卡账户下直接开启共享节点。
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

### 2.2 Deploy Hook 自升级边界与签名稳定版清单（决策 D-12，P9 阻断项）

为避免志愿节点部署后长期无人维护导致协议碎片化，**保留 Deploy Hook 自动升级机制（首次部署一次性设高门槛配置 `DEPLOY_HOOK_URL`，换取长期免维护）**，同时砍掉容易出错的“Build 反查运行中 Node `/v1/node/deploy-target`”反向回调：

- **`DEPLOY_HOOK_URL` 只存用户本地 Worker Secret，绝不上传中心**；`Build-time Secret` 与 `Worker Runtime Secret` 分属不同域；Release 产物不得覆盖用户的 `wrangler.toml` bindings、Worker name、资源 ID 或本地开关；运行时 Worker 绝不自行下载执行远程 JS。
- **平台事实**：Deploy Hook POST 仅触发绑定分支构建，不自动传递 Runtime 的 D1/DO 或 Runtime Secret；返回 `build_uuid` 不代表新版本已运行。

**简化后的部署协议必须满足**：
1. **官方静态签名稳定版清单**：官方在静态 CDN 发布由 Offline Root 签名的 `release-channel-stable.json`，绑定 `network_id`、单调递增 `release_sequence`、确切 `target_version`（Git Tag）、产物 SHA-256 与有效期。回滚必须签发**更高 `release_sequence`** 的新清单，重放旧清单无效。
2. **Runtime 触发**：Node 在低频检查到更高 `release_sequence` 且本地 `AUTO_UPGRADE_ENABLED=true`、满足冷却与每日触发上限（默认 1 次/天）时，持久化触发记录并 POST 本地 `DEPLOY_HOOK_URL`。
3. **Bootstrap 构建自验签（无反向回调）**：无论是首次一键安装还是后续 Hook 自动升级，Bootstrap 构建脚本均直接从官方静态 CDN 拉取 `release-channel-stable.json`，用内置 Offline Root 公钥验签并核对产物 SHA-256 后拉取构建部署，**不反查运行中的 Node**，彻底消除反向回调循环依赖与目标漂移风险。
4. **状态与回执**：状态区分 `PENDING → TRIGGERED → BUILDING → DEPLOYED → VERIFIED` 与 `FAILED/UNKNOWN`；仅当新 Runtime 启动并返回带产物标识与 `release_sequence` 的签名心跳/回执才标记 `VERIFIED`。
5. **`personal` 模式降级**：未启用 `SharedNodeObject` 的 `personal` 模式仍支持手工同步 Fork 升级或按需配置 Hook。
6. **受控发布与迁移**：生产的 Git 自动构建、Actions、Hook 与 CLI 须统一受控，禁止 `master` 普通 push 或外部 dispatch 直接 `wrangler deploy` 覆盖已签发版本；增量 Schema Migration 遵循 `Expand → Deploy → Contract`。

### 2.3 Cloudflare Error 1042 与后台调度运维边界

- **Error 1042（同账号/同域 Worker 互调拦截）**：Cloudflare 默认阻止同一账号或同一 Zone 下的 Worker 通过公网 `fetch()` 互调（含 `*.workers.dev`）。官方 Control Plane 与冷启动期 2–3 个种子节点必须部署在**独立的 Cloudflare 账号**下；P4/P5 联调须核验 `global_fetch_strictly_public` 兼容性标志。
- **后台任务与 `personal` 零开销**：节点心跳、快照刷新与过期记录清理优先由 `SharedNodeObject` 的 **DO Alarm** 按需触发（仅共享启用时激活），不在根目录默认 `wrangler.toml` 声明高频 Cron，避免白白消耗 `personal` 老用户的 Workers 免费请求额度。

---

## 3. 控制面轻量化、容量模型与 MVP 运维策略

### 3.1 中心轻量化原则与容量公式

常规 Resource GET / Candidate 切换 / Blob GET / Candidate 提交 / Peer 复制修复 / 本机用量统计，**中心参与频率均为 0**。

**控制面每日请求容量模型（Workers Free 上限 100,000 请求/天）**：

$$R_{\text{day}} \approx N \cdot \frac{24}{h} + D \cdot \frac{24}{T_r} + D \cdot f_w \cdot \frac{24}{T_w} + R_{\text{snapshots}} + R_{\text{admin}}$$

其中：`N` 为节点数、`D` 为活跃设备数、`h` 为心跳间隔小时、`Tr/Tw` 为读/写凭证有效小时、`fw` 为持续写设备比例。
- **关键修正（撤销快照与 Tombstone 成本项 $R_{\text{snapshots}}$）**：Directory、Namespace Registry、Rules、**撤销快照（Revocation Snapshot）与全网 Tombstone 增量**必须采用**按版本号固定 URL 的不可变静态快照 + CDN / ETag 缓存**（可托管于静态 CDN / R2 公开只读镜像 / jsDelivr 等，依靠离线签名验真），**严禁**让万级节点每 15 分钟穿透至 Control Plane Worker / D1 轮询。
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
| 协议与发布治理 | 签发新 Namespace Manifest、评分 Rules、灰度/回滚 Release 部署指令 | 不可变签名 Manifest / Release |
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
  - **P10.3 共享 API 与入网**：实现 `/v1/*` 路由、两阶段绑定、心跳/快照拉取、客户端双写接纳与 `/v1/internal/repair`；天然规避 Cloudflare Free 10ms CPU 与 1 MiB 限制（可配置更高本地配额）。
  - **P10.4 镜像签名与升级闭环**：将多架构 Docker 镜像的不可变 `@sha256:...` Digest 纳入官方签名的 `release-channel-stable.json`。

### 5.2 Docker 节点升级与回滚边界

- **严禁容器内自替换**：Docker 节点不走 Cloudflare Deploy Hook；**禁止**在容器进程内下载二进制自替换，也**禁止**要求用户将宿主机 `docker.sock` 挂载给 `kiss-worker` 容器。
- **标准升级方式**：
  - 手工升级：`docker compose pull && docker compose up -d`（停机前触发 `SIGTERM` 优雅关闭与 SQLite WAL checkpoint）。
  - 可选自动升级：由宿主机运维工具（如 Watchtower / Diun）按受控稳定 Tag（如 `:stable` / `:v2`）自动拉取镜像重建；Control Plane 可对低于最低安全版本的节点下发目录只读/暂停策略以提示升级。
- **数据迁移与回滚**：`${APP_DATAPATH}/shared/` 的 SQLite 迁移遵循 `Expand → Deploy → Contract`，回滚至同协议旧镜像标签时私人同步数据与目录结构不受影响。
