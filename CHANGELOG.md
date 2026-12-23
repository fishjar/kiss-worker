# 更新日志 / Changelog

本文件记录 `kiss-worker` 的所有重要变更。格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，正式版本发布后将采用 [语义化版本（Semantic Versioning）](https://semver.org/lang/zh-CN/)。

> 架构演进路线与阶段验收标准见 [开发启动页](docs/development-start.md) 与 [架构决策台账](docs/decisions.md)。

## [Unreleased]

### Added
- 完成 Shared Artifact Network（共享结果网络）架构设计文档、决策台账（D-01 至 D-12）与分领域专题规范（`docs/specs/`）。
- 新增旧同步兼容契约（[docs/legacy-sync-contract.md](docs/legacy-sync-contract.md)）与开发启动任务卡（P0–P2）。
- 补充项目行为准则（[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)）与更新日志（本文件）。

### Baseline（当前已发布个人同步能力）
- **Cloudflare Worker 后端**：提供 `POST /sync` 与 `GET /rules?psk=...`，基于 SQLite-backed Durable Object（`SyncObject`）按业务 key 串行读写，并兼容旧 KV 懒迁移。
- **Go / Docker 后端**：提供同协议的独立部署实现，支持按 key 分片锁、SHA-256 新格式文件存储与旧文件名兼容读取。
