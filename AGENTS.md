# KISS Worker 开发约定

当前发布的功能是 KISS Translator 的私人同步服务。接到共享网络任务时，先读[开发启动页](docs/development-start.md)上对应阶段的任务卡与阅读路由，核对[架构决策台账](docs/decisions.md)，再按需阅读总纲。普通同步问题直接从[旧协议契约](docs/legacy-sync-contract.md)和调用方入手。

## 修改前

- 核对当前分支、工作区差异与任务目标。开发基于 `dev`，`master` 是发布分支。保留已有分支和未提交改动。
- 写明影响结果的假设、最小改动与可验证的完成条件。涉及协议语义、用户数据归属或计费的选择未定时，先列出选项交维护者决定。
- 一个任务解决一个问题。优先沿用现有实现；目录迁移、依赖升级、格式整理各有独立理由时再做。

## 仓库目录速查

- **当前基线（P0）**：Worker 入口 [src/index.js](src/index.js)、测试 [test/worker.test.js](test/worker.test.js)、配置 [wrangler.toml](wrangler.toml)；Go 后端 [main.go](main.go) / [main_test.go](main_test.go)；文档入口 [docs/development-start.md](docs/development-start.md)、决策台账 [docs/decisions.md](docs/decisions.md)、专题规范 `docs/specs/`。
- **P1+ 目标 Monorepo 布局**（演进细则见 [ops-and-upgrade.md](docs/specs/ops-and-upgrade.md)）：
  - `src/index.js` & `wrangler.toml`：根目录兼容入口与原地升级绑定（保留 `KV` / `SYNC_OBJECT`）
  - `apps/node/`：节点应用（`legacy-sync/`、`artifact/`、`identity/`、`quota/`、`replication/`、`admin/`、`migrations/`）
  - `apps/control-plane/`：官方控制面（`src/`、`migrations/`、`cli/`）
  - `packages/`：共享核心包（`protocol/`、`auth/`、`placement/`、`crypto/`、`schemas/`、`namespaces/`、`client-sdk/`）
  - `deploy/node-bootstrap/`：新用户一键部署自包含目录；Go 后端在 P0–P9 保持根目录兼容

## 代码边界

- Worker 入口、同名 `SyncObject` 导出及 Wrangler 绑定见 [wrangler.toml](wrangler.toml)。维护旧协议时保留每个业务 key 的读取、比较和写入顺序，连同返回值一起验证。Go 路径保留分片锁、原子替换和旧文件读取顺序。
- 对外部 JSON 在运行时验证类型、单位和大小。私人 `value` 保持不透明。日志、测试样本和 PR 使用合成数据；不记录请求认证头、完整分享链接或私人同步内容。
- 匹配所改文件的语言和风格。现有 Worker 用 ES modules，异步存储分支需覆盖失败与重试；Go 文件用 `gofmt`。新共享模块采用 TypeScript 的阶段和工具链见[运维与升级规范](docs/specs/ops-and-upgrade.md)。
- 保持变更小而直接，清理由本次修改造成的未使用代码。测试通过公开 HTTP 入口覆盖用户可见行为；涉及数据竞争或存储迁移时增加相应回归场景。

## 验证与交付

- Worker 运行 `npm test`、`npm run build`（Wrangler dry-run）；Go 运行 `go test ./...`、`go vet ./...`，并发改动在支持 race detector 的环境再跑 `go test -race ./...`。
- PR 写清解决的问题、兼容影响、实际跑过的检查、未验证的环境和回滚方式。文档改动核对文件链接、命令和当前源码。发布、修改 Secret 或云端存储依据具体部署任务授权执行。[贡献指南](CONTRIBUTING.md)
