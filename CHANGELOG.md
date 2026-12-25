# 更新日志 / Changelog

本文件记录 `kiss-worker` 的所有重要变更。格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，正式版本发布后将采用 [语义化版本（Semantic Versioning）](https://semver.org/lang/zh-CN/)。

> 架构演进路线与阶段验收标准见 [开发启动页](docs/development-start.md) 与 [架构决策台账](docs/decisions.md)。

## [Unreleased]

### Added
- 修订共享缓存网络架构、决策台账（D-01 至 D-21）与专题规范，明确类型与调用方资源键、多文件去重、退出重入隔离、单副本成功、单 Key 入网、设备管理、可选节点资料、自动淘汰及升级验收条件。
- 新增[旧同步兼容契约](docs/legacy-sync-contract.md)、P0–P3.5 任务卡、[实施进度](docs/implementation-status.md)与[验证矩阵](docs/test-matrix.md)。
- 补充项目行为准则（[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)）与更新日志（本文件）。

### Baseline（当前已发布个人同步能力）
- **Cloudflare Worker 后端**：提供 `POST /sync` 与 `GET /rules?psk=...`，基于 SQLite-backed Durable Object（`SyncObject`）按业务 key 串行读写，并兼容旧 KV 懒迁移。
- **Go / Docker 后端**：提供同协议的独立部署实现，支持按 key 分片锁、SHA-256 新格式文件存储与旧文件名兼容读取。
