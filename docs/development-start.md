# 从哪里开始开发

当前起点是已部署的私人同步服务。首个共享试点为**公开视频的语音转写字幕（`speech.transcript/v1`）**，MVP 仅共享完整视频转写。下表按接手任务时需要回答的问题导航。

| 需要知道什么 | 去哪里 |
| --- | --- |
| 快速了解全局架构、数据流与路线图（人工审阅） | [架构设计概览](architecture-overview.md) |
| 如何安装、部署个人同步 | [README](../README.md) |
| 如何修改代码与提交贡献 | [AGENTS.md](../AGENTS.md)、[CONTRIBUTING.md](../CONTRIBUTING.md) |
| 仓库目录结构与各模块落点 | [AGENTS.md（目录速查）](../AGENTS.md#仓库目录速查) · [运维与升级规范（演进细则）](specs/ops-and-upgrade.md#11-渐进式目录演进p1-实施) |
| 旧客户端实际发送什么、两套后端有何差异 | [旧同步兼容契约](legacy-sync-contract.md) |
| 哪些架构决策已拍板、当前阶段有哪些待冻结门禁 | [架构决策台账](decisions.md) |
| 完整架构索引、全局红线与分期验收 | [架构总纲索引](kiss_worker_shared_artifact_architecture_v3_2_ai_development.md) |
| 领域专题规范（AI 编码按需整篇加载） | [存储与配额](specs/storage-and-quota.md) · [协议与放置](specs/protocol-and-placement.md) · [安全与身份](specs/security-and-identity.md) · [运维与升级](specs/ops-and-upgrade.md) · [客户端集成边界](specs/client-integration.md) |
| 历史平台核查与外部审查复核记录 | [评审归档](archive/review-log.md) |

---

## AI 编码代理按阶段阅读路由

为减少上下文干扰，接手某个阶段任务时**只需读取对应行所列文档与章节**，无需通读全部历史记录：

| 阶段 | 必读文档（整篇加载，无需翻章节号） | 不需要加载 |
| --- | --- | --- |
| **P0 旧同步回归 + PR CI** | [AGENTS.md](../AGENTS.md)、本页 P0 任务卡、[旧同步兼容契约](legacy-sync-contract.md)、[Worker 测试](../test/worker.test.js)、[Go 测试](../main_test.go) | 无需加载 `docs/specs/*` 或总纲 |
| **P1 Monorepo 与 pnpm 切换** | [AGENTS.md](../AGENTS.md)、本页 P1 任务卡、[架构决策台账](decisions.md)（D-03/D-04 与 P0/P1 门禁）、[运维与升级规范](specs/ops-and-upgrade.md) | 无需加载协议/安全/存储专题、评审归档 |
| **P2 Shared Core 协议冻结** | 本页 P2 任务卡、[架构决策台账](decisions.md)（D-05/D-06/D-09 与 P2 门禁）、[协议与放置规范](specs/protocol-and-placement.md)、[安全与身份规范](specs/security-and-identity.md)、[客户端集成边界](specs/client-integration.md) | 无需加载运维升级专题、评审归档 |
| **P3 单节点共享 CRUD 与配额** | `docs/protocol.md`、`docs/api.md`（P2 产出）、[架构决策台账](decisions.md)（D-08/D-10 与 P3 门禁）、[存储与配额规范](specs/storage-and-quota.md) | 无需加载运维升级专题、评审归档 |
| **P4–P6 控制面、复制修复与身份** | `docs/protocol.md`、`docs/api.md`、[架构决策台账](decisions.md)（D-11 与 P4–P6 门禁）、[协议与放置规范](specs/protocol-and-placement.md)、[安全与身份规范](specs/security-and-identity.md)、[运维与升级规范](specs/ops-and-upgrade.md)（第 3 节） | 无需加载评审归档 |
| **P8–P9 一键部署与自升级** | [架构决策台账](decisions.md)（P8–P9 门禁）、[运维与升级规范](specs/ops-and-upgrade.md) | 无需加载评审归档 |

---

## 任务卡 · P0 旧同步回归与 PR CI

- **目标与依赖**：从最新 `dev` 记录基线，补齐 Worker 与 Go 的旧协议 Golden Tests，并新增仅测试的 PR CI 工作流（覆盖 `npm test`、`npm run build`、`go test -race ./...`、`go vet ./...`，不含任何部署凭据）。
- **允许修改的范围**：`test/worker.test.js`、`main_test.go`、新增 PR 级仅测试 `.github/workflows/ci.yml` 与对应文档记录；**禁止修改**对外 API、运行时代码逻辑、`wrangler.toml` 绑定、生产部署工作流与用户数据。
- **执行步骤**：
  1. 在干净的开发检出中执行 `npm ci`、`npm test`、`npm run build`、`go test ./...`、`go vet ./...`。记录 commit、Node/Go 版本与既有失败。当前 CI 的 Node 主版本为 22；本阶段保留根目录的 `package-lock.json`。
  2. 用公开 HTTP 入口覆盖等时间戳不同内容、已有远端时的零戳探测，以及当前客户端加密字符串往返。分别断言状态码和响应值；固定时钟或断言合理时间范围。用本地合成口令，摘要测试向量应独立于被测实现。
  3. 给旧 KV 放入带 metadata 的样本，经首次访问迁入 DO，再改变测试 KV 的值并读取，验证 DO 权威性。Go 对应验证新格式文件优先。覆盖两套后端的分享记录缺失、错误凭证与损坏 JSON；预期值见兼容契约。
  4. 单独记录大 KV 迁移边界。先用本地合成记录覆盖普通值和超出目标单记录限制的值，核对失败时源数据完整。若本地模拟器与平台限制不同，记录差异，把边界结论留给隔离云端演练。
  5. 新增仅测试的 PR CI 工作流（针对 `dev` 与 `master` 的 `pull_request` 事件），确认不引用任何 Cloudflare / Docker Hub 发布凭据。
- **通过条件与交付证据**：本地回归与 PR CI 均可重跑、每条用例有预期与实际结果；若发现实现缺陷，保留证据并单列修复。**P0 云端验收**另用隔离账户验证保留 Worker URL、KV/DO 身份、Secret 和升级后新写入，并说明回滚到同布局版本及更早 KV-only 版本各自所需步骤。两类证据分别记录。

---

## 任务卡 · P1 无行为变化的 Monorepo 重构与 pnpm 切换

- **目标与依赖**：依赖 P0 Golden Tests 全绿。完成目录拆分与包管理器一次性切换至 `pnpm`（决策 D-03），零对外行为变化。
- **允许修改的范围**：新增 `pnpm-workspace.yaml`、`apps/node/`、`packages/` 骨架与 TypeScript 工具链配置（`tsconfig`、`tsc --noEmit`）；提取旧同步逻辑至 `apps/node/src/legacy-sync/`，保留根 `src/index.js` 兼容入口与 `wrangler.toml` 原绑定；一次性切换为 `pnpm-lock.yaml` 并移除根 `package-lock.json`；同步更新 CI 与构建脚本；评估并验证升级 `wrangler.toml` 的 `compatibility_date`。**禁止**引入公开 Artifact API 或改动 Go 根目录结构与对外行为。
- **通过条件与交付证据**：
  1. 在 PR 中列出旧/新入口、根目录脚本、Go/Docker 构建上下文和兼容验证表。
  2. `pnpm install --frozen-lockfile`、`pnpm -r test`、`pnpm -r typecheck`、`pnpm run build`（Wrangler dry-run 识别同名 `SyncObject` 与 `KV`）与 `go test -race ./...`、`go vet ./...` 全部通过。
  3. 所有 P0 Legacy Golden Tests 无需改断言即全绿；若升级了 `compatibility_date`，单独记录兼容性回归结果。

---

## 任务卡 · P2 Shared Core 协议冻结与 `speech.transcript/v1` 规范

- **目标与依赖**：依赖 P1 合并。在实现首个共享 HTTP 接口前，冻结线协议、鉴权 PoP、HRW 放置与首个试点 Namespace，落盘至 `docs/protocol.md`、`docs/api.md` 及对应 `packages/` 与跨语言 fixtures。
- **允许修改的范围**：创建 `docs/protocol.md`、`docs/api.md`；实现 `packages/protocol`、`packages/auth`、`packages/placement`、`packages/crypto`、`packages/schemas`、`packages/namespaces`（含 `speech.transcript/v1`）及单元测试/fixtures；更新 [架构决策台账](decisions.md) 中 P2 门禁状态。**禁止**改动 `legacy-sync` 行为或绑定云端生产资源。
- **重点范围（决策 D-05 / D-06 / D-09 / D-12）**：
  - `speech.transcript/v1` MVP 仅支持**完整视频转写字幕**（不支持局部区间分段拼接），保留 `platform` 字段，首批使用合成公开视频 ID（优先 YouTube 形状）、两条不同音轨、剪辑后时长/媒体版本变化、两个模型生成不同 Candidate 的正反样例。
  - 明确 `resource_id`、`candidate_id`（统一使用 `candidate_schema_version`）、`submission_id` 的 JCS + 域分离算法与编码绑定。
  - 冻结 Capability + Device PoP（跨节点防转用；明确 `GET`/`HEAD` 只读不写 `nonce_replay_window`，仅写/管理接口持久化防重放）、客户端双写语义、`/v1/*` 浏览器 CORS 白名单、稳定目录续期、有界历史交接、历史 Submission 授权证据与事件合并、中心失联停写边界。
- **通过条件与交付证据**：两个独立测试运行对同一输入算出完全一致的 ID、HRW Owner（强制 2 个不同 `fault_domain_id`/`contributor_id`）与签名校验结果；错轨、跨节点转用 PoP、篡改字段、未授权状态与超限输入均有失败测试向量覆盖；[架构决策台账](decisions.md) 中 P2 门禁项全部标为已冻结。

---

## 后续阶段何时补文档

| 时点 | 最小产出 | 可以据此作出的决定 |
| --- | --- | --- |
| P3 首次启用 `SharedNodeObject` 前 | 隔离环境的 SQLite DO 迁移与恢复说明，以及输入大小、CPU、DO GB-s 和预算测量记录 | 单节点是否可接受该试点负载 |
| P4–P6 正式试点前 | 当前信任边界与准入、撤销、目录续期、冷启动种子节点、退出、下架和恢复的故障验收记录 | 具备哪些证据后可开放持凭据读写 |
| P8/P9 启用部署与升级前 | 用户安装、升级、失败恢复及回滚手册，附真实隔离构建结果 | 是否可以向用户承诺自动升级 |

后续任务卡沿用四项内容即可：目标与依赖、允许修改的范围、可观察的通过条件、交付证据。实际决策记录在 [架构决策台账](decisions.md) 与负责该行为的契约中，启动页只维护入口。
