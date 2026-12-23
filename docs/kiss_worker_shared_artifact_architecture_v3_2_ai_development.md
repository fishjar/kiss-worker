# KISS Worker × Shared Artifact Network — 总体架构索引与 AI 开发实施指南

> **版本**：v3.2.6 架构优化定稿（保留文件名以兼容既有链接）\
> **整理日期**：2026-12-23\
> **代码仓库**：[`fishjar/kiss-worker`](https://github.com/fishjar/kiss-worker)  
> **部署决策**：普通用户一个 `kiss-worker`，同时承载既有个人同步和可选的 Shared Artifact Node；官方另行部署 Control Plane  
> **文档导航**：接手开发从[开发启动页](development-start.md)进入；旧协议契约见[旧同步兼容契约](legacy-sync-contract.md)；已拍板决策与门禁见[架构决策台账](decisions.md)；人工全局概览见[架构设计概览](architecture-overview.md)；历史核查归档于[评审归档](archive/review-log.md)。\
> **首个试点**：**公开视频的语音转写字幕**（`speech.transcript/v1`，MVP 只共享完整视频转写）。

> [!NOTE]
> 为降低 AI 编码代理的上下文冗余，本总纲原 §3–§14 的全部细则已按领域拆分为 5 份独立的专题活文档（见下文 **专题规范导航**）。AI 接手具体 P 阶段任务时，请直接按[开发启动页](development-start.md)的阅读路由加载对应专题文档。

---

## 专题规范导航（单一真相源）

| 专题文档 | 承载原章节 | 核心内容 |
|---|---|---|
| [存储隔离与配额规范](specs/storage-and-quota.md) | §3、§7.1–§7.3、§8、§13.0–§13.3、§13.10、§13.12 | 部署拓扑、双开关 3×2 真值表、Node 本地状态机、D1/R2 隔离与 Schema、Free Safe Mode、QuotaGuard 与本机统计字段 |
| [协议、放置与复制规范](specs/protocol-and-placement.md) | §6、§7.4–§7.6、§9（非信任根）、§10 | 通用数据模型、ID/编码/Free CPU 门槛（含 `waitUntil` 共享预算）、HRW、成员状态机、交接、写入复制、Read Repair 与客户端验真 |
| [安全、身份与治理规范](specs/security-and-identity.md) | §5、§9.4、§11、§13.4–§13.9、§13.11、§13.13、§13.16–§13.17 | 路由表与 CORS、Offline Root + Online Key 分层、Key-only PoP、两阶段绑定、10 设备上限、密钥轮换/恢复、撤销快照与恶意数据防护 |
| [运维、升级与多后端规范](specs/ops-and-upgrade.md) | §4、§12、§13.14–§13.15、§14 | Monorepo 与安装入口、DO 保护、分支发布、Deploy Hook 自升级、控制面容量与 MVP CLI 策略（D-11）、TS 迁移与 Go/Docker |
| [客户端集成边界契约](specs/client-integration.md) | 新增跨端契约 | `packages/client-sdk` 与 `kiss-translator` 扩展职责分工、本地密钥存储红线、错误码统一重试语义与绑定交互 |

---

## 0. 给 AI 开发代理的首要指令（必读）

本文记录全局红线、基线事实和分期验收标准；实现范围以当次任务为准。仓库工作约定见 [AGENTS.md](../AGENTS.md)。

1. **先审查真实仓库，再修改。** 后续开发以 `dev` 为基线，发布以 `master` 为基线；先检查已有分支和未提交改动，再比对当前 `master`、`wrangler.toml`、`src/index.js`、`main.go`、测试、README 与工作流。已有 `dev` 不得重建或重置；源码已变化时以事实为准并在 PR 中解释偏差。
2. **绝不破坏既有个人同步。** `POST /sync`、`GET /rules?psk=...` 的路径、认证算法、返回结构、同步冲突语义与 KV→DO 懒迁移须保持兼容。
3. **不得删除、改名或重建既有生产存储。** 禁止擅自更改 `Worker name = kiss-worker`、`KV` binding、`SYNC_OBJECT` binding、`SyncObject` 类名或其 SQLite-backed DO 生命周期配置；禁止删除旧 KV 和旧 DO。
4. **任何共享公开写入必须显式 opt-in，且 Free Safe Mode 为默认。** 不能把已有个人同步部署自动加入志愿网络，也不能自动发布用户设置、生词本、私人规则、API 配置或任何 `/sync` 不透明内容。
5. **一个用户 Worker ≠ Control Plane。** Control Plane 由项目运营方部署，用户仅部署可同时运行个人同步与共享节点的 Node Application。
6. **遵循阶段化开发。** 每阶段可独立运行、测试、回滚；不允许一次 PR 同时完成目录重构、协议更换、数据库迁移及自动升级。
7. **不得臆造 Cloudflare 能力。** 涉及新 API、免费额度、Builds、Secrets、DO 生命周期、D1 migration 时，对照官方文档、锁定 Wrangler 版本并做真实隔离测试。
8. **不在代码仓库或日志暴露密钥。** `AUTH_VALUE`、`OWNER_SETUP_TOKEN`、`DEPLOY_HOOK_URL`、签名私钥与 Token 只能通过受控密钥设施管理。
9. **每个阶段必须有可重复的测试和明确验收**，包括升级后的旧客户端回归验证。
10. **云端计费安全不得空口保证。** 默认限制共享存储、读写与升级频率；R2 是独立计费产品，不能宣称软件配额提供 Cloudflare 账户级硬零账单。
11. **贡献者与设备身份必须分离。** 贡献者长期公私钥、Node Identity 与最多 10 个 ACTIVE Device Identity 分属不同信任域；Legacy `AUTH_VALUE` 永不与新身份互通。
12. **官方网络强信任与初期闭锁。** 生产内置 Offline Root 公钥与 `network_id`；初期全部 Shared API 要求有效 Device Capability + PoP；统计直连自有 Node，不经中心聚合。
13. **Git 工作流与增量演进。** AI 只在 `dev` 或其 `feature/*` 上开发；`master` 仅通过审核 PR 合入发布；Namespace 变更规范化必须新建版本；新模块 TypeScript 优先，Go/Docker 原协议不受影响。

### 决策级别

- **已决定 / MUST**：见 [架构决策台账（D-01 至 D-12）](decisions.md)。
- **建议 / SHOULD**：具体路由框架、评分权重、轻量信誉参数。
- **待验证 / VERIFY**：各阶段门禁中列出的实测项（1 MiB 完整路径 Free CPU、DO GB-s 与行写放大、Error 1042 与 `global_fetch_strictly_public`、隔离账号一键部署与 DO 保留等）。
- **后期 / LATER**：P10 可选 D1+R2 大容量 Adapter、Docker 完整节点协议、Nostr/Blossom 适配、分块上传、复杂信誉、自动 GC、Control Plane Web Admin UI。

---

## 1. 项目目标与非目标

- **总体目标**：将 `kiss-worker` 从私人同步服务演进为“私人同步 + 可选志愿共享结果节点”二合一形态；统一开放协议支持字幕转写（首期试点）、字幕/文本翻译、OCR 与声明式网站双语规则；单一公开 Monorepo；官方轻量化运营 Control Plane。
- **非目标**：不做通用网盘/隐私托管/永久归档；不做强一致共识或全量巡检恢复；不以“模型名可信”作正确性证明；不把私人同步数据默认公开；首版不要求 Go/Docker 与 Cloudflare 共享能力完全等价。

---

## 2. `kiss-worker` 基线与安全边界

> 基线核对：默认分支 `master` 和 `dev` 均曾对齐 `7f6efdec4d97e1d6ed816db5f7d58cd8a65de9c0`；当前 `wrangler.toml` 的 `compatibility_date` 为 `2023-07-28`（引入 WebCrypto Ed25519 与流式 Hash 前须在 P1/P2 显式评估升级并跑完 Legacy 回归）。

- **必须冻结的既有细节**：见[旧同步兼容契约](legacy-sync-contract.md)（`/sync` 请求/响应结构、固定盐 `KISS-Translator-SYNC`/`KISS-Translator-SHARE`、`/rules?psk=` 与 `kiss-rules-share.json`、`updateAt=0`/秒戳转毫秒/远端 `>=` 胜出、`SyncObject` 按原业务 key 路由、保留 `test/worker.test.js`）。
- **大 KV 迁入 DO 风险**：旧 KV 单值上限 25 MiB，SQLite-backed DO 键值合计上限 8 MB；P0 须覆盖较大记录迁移失败时 KV 原值保全与重试。
- **现有 CI 现状**：`.github/workflows/worker.yaml` 与 `docker.yml` 均无 `pull_request` 触发器；P0 须新增仅测试的 PR CI（不含发布凭据）。
- **安全边界真实含义**：单 Worker 内的 `legacy-sync` 与 `shared-node` 是**逻辑隔离**而非 Cloudflare 账户级硬隔离；对私人数据有极高隔离要求的用户应选择独立 `shared` Worker 部署。

---

## 15. 开发分期：每阶段必须可验收

> **鉴权依赖前置**：P2 冻结 Capability/PoP/授权代次契约；P3 共享 CRUD 从首日起即接 dev 根签发的测试凭证验签，不先做匿名端点再补鉴权。任何生产共享读写开放前，必须完成 P4 官方信任锚与 P6 Key-only 准入。

| 阶段 | 核心产出 | 核心验收与回滚要点 |
|---|---|---|
| **P0** 基线备份与旧协议冻结 | Golden Tests、仅测试 PR CI（不含发布凭据）、隔离云端升级记录 | Worker/Go 全绿，KV→DO 懒迁移与大值边界记录；回滚仅切代码 |
| **P1** Monorepo 重构与 pnpm 切换 | `apps/node`、`packages/*`、`pnpm-workspace.yaml`（移除根 `package-lock.json`）、评估升级 `compatibility_date` | 零对外行为变化；Wrangler dry-run 识别同名 `SyncObject` 与 `KV`；Golden Tests 全绿 |
| **P2** Shared Core 协议冻结 | `docs/protocol.md`、`docs/api.md`、`packages/{protocol,auth,placement,crypto,schemas,namespaces}` 与 `speech.transcript/v1` fixtures | 跨运行确定性 ID/HRW/PoP、二进制上传封装、Blob 绑定 Resource/Candidate、[decisions.md](decisions.md) P2 门禁全冻结 |
| **P3** 单节点共享 CRUD 与配额 | 独立 `SharedNodeObject`（SQLite DO，免绑卡零外部资源）、`NodeStorageAdapter`、Free Safe Mode、QuotaGuard 与本机统计 | 根目录 `wrangler.toml` 不绑 D1/R2 且 `personal` 零 Cron 开销；首日接 dev PoP 拒绝匿名；实测 1 MiB 完整路径 CPU、DO `transactionSync()` 与 GB-s 预算 |
| **P4** 官方 Control Plane 与目录 | Offline Root + Online Key 证书链、跨账号 2–3 官方种子节点、Node 双向挑战准入、Heartbeat、Directory/Revocation/Tombstone 静态快照、本地签名 CLI | 跨账号 3 节点签名目录可用；Error 1042 核验通过；错误签名/过期目录 fail-closed；无 SSRF；控制面容量模型验收 |
| **P5** 客户端双写与 Read Repair | 客户端双写（Top 2 不同 `contributor_id`）、Resource Set Digest、`repair_jobs` 原子租约去重、有界历史交接 | 杀 A 补新 Owner；`[A,B]→[B,C]→[C,D]` 历史回查与部分命中补全；满载 507 不本地 top(3)；本地屏蔽不回填循环 |
| **P6** 完整身份与恶意数据治理 | Contributor/Node 两阶段绑定、10 设备原子上限、Key 轮换与 B/C 恢复（延迟窗口 ≥ 48–72h）、撤销快照与内容治理 | 匿名全拒；跨节点 PoP 必败；GET 免写 nonce 表；第 11 席 409；恢复撤销含事前攻击者设备且推进 `auth_epoch`；Legacy 认证完全独立 |
| **P7** 评分、投票与淘汰 | 本地保守算分、候选切换、去重投票、Soft Tombstone | Score 不改 Candidate ID；同版本冲突隔离；本地淘汰不传播全网删除 |
| **P8** 一键部署与老用户桥接 | 自包含 `deploy/node-bootstrap`、原地启用 `SharedNodeObject` 向导、绑定校验脚本 | 新老用户纯 Free 免绑卡可部署/启用；老用户原地升级 `SyncObject` 数据不丢 |
| **P9** Signed Release 与自升级 | 签名发布 CI、静态签名 `release-channel-stable.json`、一次性 `DEPLOY_HOOK_URL` 触发与新 Runtime 回执确认 | Build 直接验签静态清单（无反向回调 Node）；递增 `release_sequence` 防回退；新 Runtime 回执后才报 `VERIFIED` |
| **P10** 更多 Namespace、D1/R2 与 Go 节点 | OCR/网站规则/字幕翻译、独立 `wrangler.shared.toml` 的 D1+R2 大容量 Adapter、Go Node 适配 | 跨语言 fixtures 一致；D1 `batch()` `CHECK` 约束回滚与 R2 孤儿核对通过；不抬高私人同步部署门槛 |

---

## 16. 必须执行的测试清单与 CI 入口

### 16.1 发布阻断测试矩阵

| 类别 | 最少用例 |
|---|---|
| Legacy `/sync` & `/rules` | 旧 token、空值、旧秒戳/毫秒戳/零戳、并发乱序、远端 `>=`、原 `?psk=` 与 KV 懒迁移 |
| DO 持久状态与升级 | 原类名/namespace/SQLite 声明、原地升级保留 Worker 名与 `AUTH_VALUE`/旧数据 |
| Profile 与双开关 | 3×2 真值表全覆盖；默认 `personal` 无共享注册/写入/修复 |
| Artifact ID & 编码 | JCS、字段顺序、域分离、1 MiB 边界、非 Base64 流式封装、解压炸弹/深 JSON 拒绝 |
| HRW & 历史发现 | TS/Go 跨语言向量、`[A,B]→[B,C]→[C,D]`、部分命中补全、不足双 Owner 503、超窗口 `DISCOVERY_INCOMPLETE` |
| 复制、Repair & 满载 | 507/READ_ONLY 滞回、并发 GET 租约去重、旧租约禁写回、本地屏蔽不回填、篡改署名/伪造 Tombstone 拒绝 |
| 身份、PoP & 恢复 | 匿名全拒、跨节点 PoP 必败、Blob 越权/Tombstone 拒绝、`OWNER_SETUP_TOKEN` 两阶段重试、10 席并发争抢、B/C 恢复推进 `auth_epoch` |
| 成本、CPU & CORS | 1 MiB 完整路径 10ms Free CPU、DO `transactionSync()` 原子性、GET 免写 nonce、`personal` 零 Cron 开销、真实浏览器 SAN Header 预检 |
| 升级与 Docker | `release-channel-stable.json` 验签、Deploy Hook 限流与高 `release_sequence` 回滚、Go 测试与路径安全 |

### 16.2 CI 入口

- **P0（切换 pnpm 前）**：`npm ci` → `npm test` → `npm run build`（Wrangler dry-run）→ `go test ./...` → `go vet ./...`
- **P1+（决策 D-03 切换 pnpm 后）**：`pnpm install --frozen-lockfile` → `pnpm -r test` → `pnpm -r typecheck` → `pnpm run build` → `go test -race ./...` → `go vet ./...`

### 16.3 最低限度 E2E 场景

1. **旧部署原地升级**：已有真实 `KV` 与 `SyncObject` 数据 → 部署新版本 → 同 URL 下 `/sync`、`/rules` 正常。
2. **新部署无共享参与**：一键新建 → 仅旧 KV/DO 与 `AUTH_VALUE` → Personal Sync 可用，无共享注册/读写。
3. **主动加入共享**：启用并两阶段绑定 → Control Plane 入网 → GET/POST/Repair 闭环可用。
4. **共享故障隔离**：断开控制面或禁用 `SharedNodeObject` → `/sync` 仍可用。
5. **自升级与回滚**：配置 `DEPLOY_HOOK_URL` → 触发 Hook → Build 直接验签静态 CDN `release-channel-stable.json` → 新 Runtime 回执验真；旧数据与 Secret 保留。
6. **连续扩容交接**：写于 A/B（不同 `contributor_id`）→ 多次变更至 C/D → 有界历史回查并授权迁移。
7. **账本与事务恢复**：并发争抢最后 1 MiB 容量与跨日/月切换 → `transactionSync()` 原子回滚且永久库存不漂移。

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
- P0: npm test / npm run build / go test / E2E
- P1+: pnpm -r test / pnpm -r typecheck / pnpm run build / go test -race / E2E

## 回滚方法
- 代码回滚 + 数据兼容性说明

## 未解决的问题
- ...
```

---

## 18–20. 决策入口、官方参考与启动原则

- **已拍板决策与分阶段冻结门禁**：统一维护在 [架构决策台账](decisions.md)（D-01 至 D-12 及 P0–P10 门禁）。
- **关键官方参考（实施时以当日文档为准）**：
  - [Deploy Buttons](https://developers.cloudflare.com/workers/platform/deploy-buttons/) · [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/advanced-setups/) · [Deploy Hooks](https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/)
  - [Wrangler Configuration](https://developers.cloudflare.com/workers/wrangler/configuration/) · [DO Migrations](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/) · [D1 Database API](https://developers.cloudflare.com/d1/worker-api/d1-database/)
  - [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/) · [D1 Limits](https://developers.cloudflare.com/d1/platform/limits/) · [R2 Limits](https://developers.cloudflare.com/r2/platform/limits/) · [KV Limits](https://developers.cloudflare.com/kv/platform/limits/)
  - [RFC 8785 (JCS)](https://www.rfc-editor.org/rfc/rfc8785) · [RFC 9449 (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
- **推荐启动任务**：合入文档分支后，基于 `dev` 按 [开发启动页](development-start.md) 的 **P0 任务卡** 启动首次 AI 开发迭代。
