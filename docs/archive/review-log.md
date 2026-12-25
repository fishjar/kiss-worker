# 架构评审与版本核查归档

> **仅供追溯，非现行规范。** 历史存储方案、配额、放置和升级结论可能失效。开发以[决策台账](../decisions.md)和[开发启动页](../development-start.md)为准。

本文件归档 [架构总纲](../kiss_worker_shared_artifact_architecture_v3_2_ai_development.md) 演进过程中的平台核查记录、外部审查逐项复核表与开发启动前核查记录，供追溯使用。**当前有效的设计规范以总纲正文、[架构决策台账](../decisions.md) 与 [旧同步兼容契约](../legacy-sync-contract.md) 为准。**

---

## 1. v3.2 原始平台核查记录（2026-10-11）

以下为原稿核查入口；后续实际重核范围见后文，未重核的能力不能仅凭本节视作已验证。

- Cloudflare Workers Free 当前 100,000 请求/天与 10ms CPU/请求；中心必须测量，而非假设零成本：<https://developers.cloudflare.com/workers/platform/limits/>
- Cloudflare Workers 原生 TypeScript / Wrangler 绑定类型生成：<https://developers.cloudflare.com/workers/languages/typescript/>
- Cloudflare Workers WebCrypto 支持 Ed25519，但要验证实际 compatibility date：<https://developers.cloudflare.com/workers/runtime-apis/web-crypto/>
- Cloudflare Workers Builds 支持自定义 production branch：<https://developers.cloudflare.com/workers/ci-cd/builds/build-branches/>
- GitHub Branch Protection / Rulesets：<https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets>
- Cloudflare D1 每数据库是顺序执行查询的热点，不能简单通过单库承载无限节点：<https://developers.cloudflare.com/d1/platform/limits/>
- R2、D1、Workers 的计费/额度规则属于会变化的平台参数，均应周期核对；Free Safe Mode 只是节点自身受控代码路径的保护，不能承诺全账户绝对零费用。

---

## 2. 文档验证记录（2026-10-22，v3.2.1）

本次范围为静态源码对照、官方资料核对、故障场景推演和 Markdown 一致性检查；未运行应用测试、部署演练、云端迁移或性能测试。验收清单仍是计划，不能写进未来 PR 作为已通过证据。

| 已核对内容 | 依据与结论 | 未覆盖部分 |
|---|---|---|
| 本地 Legacy 基线 | `src/index.js`、`main.go`、`wrangler.toml`、`package.json`、工作流；旧路由/盐/DO 与文档主约束一致 | 远端 HEAD、生产绑定、测试运行及旧数据 E2E |
| Free 参考值 | [Workers](https://developers.cloudflare.com/workers/platform/limits/)、[D1](https://developers.cloudflare.com/d1/platform/pricing/)、[KV](https://developers.cloudflare.com/kv/platform/pricing/)、[DO](https://developers.cloudflare.com/durable-objects/platform/pricing/)、[R2](https://developers.cloudflare.com/r2/pricing/)、[Builds](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)；总纲 §13.1 表中数值与当次页面一致 | 用户账户实际计划、剩余额度和账单，无零费用保证 |
| D1 能力边界 | [D1 API](https://developers.cloudflare.com/d1/worker-api/d1-database/) 的 batch 原子语义；[Limits](https://developers.cloudflare.com/d1/platform/limits/) 的单行上限 | SQL 具体实现、并发正确性、索引写放大 |
| Hook 与升级 | [Deploy Hooks](https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/) 触发分支构建、返回构建 ID，不能证明运行版本 | Bootstrap 目标传递、绑定/Secret 保留和运行确认 E2E |
| PoP 安全思路 | [RFC 9449 §4.2–4.3](https://www.rfc-editor.org/rfc/rfc9449) 绑定方法/目标 URI/Token 公钥；本文补充目标节点和内容绑定 | 自定义 SAN 签名协议的实现和标准符合性 |
| 分布式故障推演 | 新旧 Owner 不相交、恶意 Peer、跨月预约、部署目标竞争均需显式规则 | 未进行故障注入或模拟网络实测；仍有待冻结项 |

---

## 3. 外部审查逐项复核与采纳记录（2026-10-23，v3.2.2）

对象为外部审查意见，按五组编号核对。以下保留核对结论与采纳方式：

| 编号 / 原意见 | 核对结论 | 采纳处理 |
|---|---|---|
| R01 / 一-1 鉴权冲突 | 对 v3.2 原稿成立；v3.2.1 路由表、P6 已统一，无默认匿名端点 | 保留 Key-only 约束；P3 的鉴权前置见 R14 |
| R02 / 一-2 GET 预约与统计冲突 | 写放大风险合理，但原统计条款是“不额外写指标”；100,000 是行写入而非 SQL 次数 | §13.3.1 明确预算/统计区别，保留严格基线，提出可验证的持久预算块；不采纳纯内存估算替代硬预算 |
| R03 / 二-1 按钮不能 provision D1/R2 | 绝对判断不成立：官方自动资源创建自 Wrangler 4.45.0 支持 KV/D1/R2；仓库为 4.118.0 | §4.1 保留 personal 不依赖共享资源，依据是 opt-in/费用边界；自动创建、R2 订阅及 schema 初始化分别验收 |
| R04 / 二-2 2MB/10ms 与 256KiB 分块 | CPU 风险成立，确定超时与 256KiB 阈值无实测依据；D1/网络等待不直接计 CPU | §7.5 要求完整路径测量、区分 CPU/内存/wall time，流式 Hash 作实现候选，未通过则降低接纳能力 |
| R05 / 二-3 D1 交互事务 | 平台边界判断正确；原 BEGIN/签名伪代码易误导 | 重写 §13.5 伪代码，签名在 SQL 外，状态/挑战/席位在原子 SQL 内复核，强调零行不自动回滚依赖写入 |
| R06 / 二-4 CORS 漏 Header | 对现有代码判断不成立：`handleOptions()` 已回显请求头；新 Shared API 需明确白名单/Expose | §5.2 增补完整 Shared 预检契约，Legacy 不改；OPTIONS 轻量处理且 internal 不提供浏览器入口 |
| R07 / 三-1 满载与 top(3) | 持续满载导致新写失败/单副本风险成立；客户端临时 top(3) 会造成发现与 Owner 分歧 | §9.6 区分本地拒写与中心签名 READ_ONLY，后者更新 Epoch/交接；副本不足如实报告 |
| R08 / 三-2 修复惊群 | 成立；单 isolate 的 inflight cache 不能跨实例去重 | §10.6 与 `repair_jobs` 增加持久租约、版本 CAS、有界退避及成功摘要提示 |
| R09 / 三-3 淘汰回填循环 | 风险成立；默认不做自动物理 GC，同时尊重用户显式本地清理 | §10.6 默认不自动淘汰，显式本地清理抑制回填；局部保留策略与全网下架分开 |
| R10 / 三-4 恢复保留恶意设备 | 风险成立；B/C 恢复存在授权重置空白 | §13.11 正常轮换保留，丢失/泄漏恢复默认撤销全部 Device/派生 grant，推进 `auth_epoch`，复核 Node 管理权 |
| R11 / 四-1 Repair due 索引 | 对示例查询成立，复合主键不能替代按重试时间筛选的索引 | §8.1 增 `state/next_retry_at` 索引和租约字段，due 与过期租约回收分别检查查询计划 |
| R12 / 四-2 Blob 引用 | 缺少索引/完整性与孤儿发现契约成立 | 增 `blob_hash` 索引、引用/预约核对契约；R2-only 孤儿需预约/核对游标 |
| R13 / 四-3 缺配额/nonce DDL | 示例并非正式 Migration；完整建表契约需显式化 | §8.1 标明非完整迁移并列配额/nonce/授权等必要实体；P3 必须验证空库/升级库及索引/约束 |
| R14 / 五-1 P3/P6 顺序 | 方向合理；不应先实现匿名业务再补认证 | §15 明确 P2 鉴权协议/接口 → P3 dev 真实验签 → P4/P6 正式准入/生命周期 |
| R15 / 五-2 P0 与全部 E2E | 先冻结 Legacy 正确；Golden/集成/E2E 证据不可混同 | 保留 P0，要求旧 KV/DO 升级及并发的明确用例与隔离云端证据 |

**补充证据**：自动创建资源依据 [Cloudflare 公告](https://developers.cloudflare.com/changelog/post/2025-10-24-automatic-resource-provisioning/) 与 [Deploy Button](https://developers.cloudflare.com/workers/platform/deploy-buttons/)；事务/费用/索引依据 [D1 API](https://developers.cloudflare.com/d1/worker-api/d1-database/)、[Pricing](https://developers.cloudflare.com/d1/platform/pricing/)、[索引指南](https://developers.cloudflare.com/d1/best-practices/use-indexes/)；CPU/流式 Hash 依据 [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/) 与 [Web Crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)。

---

## 4. 开发启动复核（2026-11-30，v3.2.3）

- **基线**：核对远端默认分支及 `dev`/`master` SHA（`7f6efdec4d97e1d6ed816db5f7d58cd8a65de9c0`）、两套服务入口、Wrangler/Go/Docker 配置、两个 Actions 工作流和现有回归测试。客户端对照 `kiss-translator/dev@a0d5533` 的同步调用和 ASR 媒体身份。实际生产部署未访问。
- **本地证据**：Node 24.13.0，Vitest 7/7 通过；Wrangler 4.118.0 本地 dry-run 成功，识别出 `SYNC_OBJECT` 和 `KV`；Go 1.26.3 的 `go test -count=1 ./...` 和 `go vet ./...` 通过。未运行真实浏览器、race detector、跨版本云端升级或共享协议性能测试。
- **架构与文档整理（v3.2.4）**：将本评审记录从总纲剥离归档，拆分 [架构决策台账](../decisions.md)，拍板 pnpm 迁移、首个试点完整转写边界、Node 私钥存 D1、双副本按不同 `node_id` 计算等决策，统一文档内部命名并完善 [开发启动页](../development-start.md)。
