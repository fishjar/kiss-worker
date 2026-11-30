# 参与 KISS Worker

当前发布版本提供 Cloudflare Worker 和 Go/Docker 两种个人同步后端。共享网络处于设计阶段。部署问题可先查 [README](README.md)，开发任务入口见[开发启动页](docs/development-start.md)，代码约定见 [AGENTS.md](AGENTS.md)。

## 报告问题

普通问题可提交 [GitHub Issue](https://github.com/fishjar/kiss-worker/issues)。写明后端、版本或 commit、预期结果、实际结果及最小复现步骤。使用合成记录，分享链接中的 `psk`、同步口令、个人内容和部署凭据请删去。安全问题请走[私密报告渠道](SECURITY.md)。

## 本地开发

从 `dev` 创建工作分支。首次安装使用仓库里的 `package-lock.json` 和 Node.js 22 的当前维护补丁版本，CI 使用 `22.x`。以下命令在仓库根目录运行。

```sh
npm ci
npm test
npm run build
```

测试通过本地 Workers 运行时和测试绑定执行；build 使用 Wrangler dry-run。需要交互调试时可参照 [.dev.vars.example](.dev.vars.example) 设置本地测试口令，然后运行 `npm start`。

Go 版本要求见 [go.mod](go.mod)。使用临时测试目录执行以下检查。改动锁或并发写入时，也在支持的环境运行 `go test -race ./...`，与 [Docker 工作流](.github/workflows/docker.yml) 对齐。

```sh
go test ./...
go vet ./...
```

## 提交 Pull Request

1. 选择 **`dev`** 作为 PR 的 base。GitHub 当前默认分支 `master` 用于发布。按同一问题组织 diff；涉及接口或数据时同时更新相关回归用例或契约。
2. 说明使用场景、改动范围、兼容影响，以及如何验证。涉及存储时指出旧数据的读取路径、失败后状态和回滚版本。文档 PR 写明核对的源码与平台依据。
3. 列出实际运行的命令、结果和仍待验证的环境。当前工作流没有 PR 触发器，PR 页面可能没有检查结果。默认分支的推送可能触发 Worker 部署或 Docker 镜像发布。

项目源代码采用 [MIT 许可证](LICENSE)。提交样例和 fixtures 时请使用你有权提供的材料；公开转写试点的数据分发条件须在对应 Namespace 中明确。
