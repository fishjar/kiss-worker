# 客户端集成边界契约（`kiss-worker` ↔ `kiss-translator`）

> **定位**：本契约划清本仓库 `packages/client-sdk` 与浏览器扩展 `kiss-translator` 之间的职责边界、密钥存储域、读写验真闭环与错误重试语义，供 P2 协议冻结与后续跨仓联调使用。\
> **关联文档**：[架构决策台账](../decisions.md) · [协议与放置规范](protocol-and-placement.md) · [安全与身份规范](security-and-identity.md) · [存储与配额规范](storage-and-quota.md)

---

## 1. 职责边界总览

原则：**所有协议确定性计算、密码学验签、放置路由与重试状态机沉入 `packages/client-sdk`**；**所有浏览器扩展 UI、用户显式授权交互、密钥安全存取适配与本地媒体提取留在 `kiss-translator`**。

| 能力域 | `packages/client-sdk`（本仓库） | `kiss-translator`（扩展端） |
|---|---|---|
| 身份与密钥 | 提供 Key 生成接口、PoP / Submission 签名器、Capability 刷新调度器 | 负责本地安全存储（如 IndexedDB 非导出 `CryptoKey` 或受控本地存储），严格隔离 `AUTH_VALUE` 与 Contributor/Device Key；**禁止把身份私钥写入 Legacy `/sync`** |
| 节点发现与路由 | 解析并验签 Official Trust Manifest、Directory、Revocation 快照；执行跨 `fault_domain_id`（不同 `contributor_id`）的 HRW Top 2 计算与有界历史回查 | 缓存快照至扩展本地存储；在设置页展示网络状态与测试网络标识 |
| 字幕共享（`speech.transcript/v1`） | 构造白名单 `ResourceDescriptor`、执行 JCS 规范化、计算 `resource_id`/`blob_hash`/`candidate_id`、打包二进制上传请求，并**执行客户端双写（向 HRW Top 2 分别提交带各自 `target_node_id` PoP 的请求并汇总双副本回执）** | 提取公开视频元信息与完整转写字幕；判断是否公开可分发及是否超过 1 MiB（超限仅存本地）；弹出显式 opt-in 确认 |
| 读路径验真与回退 | 下载后强制复算 `SHA-256 === blob_hash` 与 `candidate_id` 归属；单节点 MISS/验真失败/异常时自动切换第二 Owner 或触发历史发现 | 默认渲染高分结果并提供 `#2/#3` 候选一键切换，展示模型来源与质量提示；严禁把共享内容作为可执行 HTML/JS 注入页面 |
| 节点所有者面板 | 封装直连自有 Node 的 `/v1/node/me/*` 与 `/v1/node/admin/*` 调用（携带设备绑定 Owner Capability + PoP） | 渲染节点用量估算、预算水位（含 DO 免费额度与可选 R2 计费提示）、活跃设备席位（`3/10`）、设备撤销、首次绑定向导与本地屏蔽入口 |

---

## 2. 凭据存储与隐私红线

1. **私人同步完全独立**：`legacy_sync_secret`（对应 `AUTH_VALUE`）沿用现有同步存储逻辑，绝不传入 `packages/client-sdk` 的共享网络鉴权层。
2. **Contributor Owner Private Key 不外泄**：仅在所有者的可信本地环境用于签署高敏管理意图（绑定设备、绑定节点、Key 轮换），绝不通过 HTTP 发送给任何 Node 或 Control Plane。
3. **Device Key 独立生成**：每个浏览器 Profile / 移动安装生成独立 `Device Key Pair`；扩展导出备份数据时，默认不把 Device 私钥静默混入跨设备同步包，以免多端克隆同一 `device_id`。
4. **隐私数据不入网**：原始音频、私有视频 URL、用户 API Key、私人网页上下文、生词本与 `/sync` 密文绝不进入 `ResourceDescriptor` 或共享 Blob。

---

## 3. 错误码到客户端动作的统一映射（P2 `docs/api.md` 冻结依据）

`packages/client-sdk` 对所有 Node / Control Plane 错误码提供统一分类动作，避免扩展层各自猜测重试逻辑：

| 错误类型 / 典型错误码 | HTTP 状态 | SDK 默认动作 | 扩展层提示建议 |
|---|---|---|---|
| `NODE_BUDGET_EXHAUSTED` / `NODE_CAPACITY_EXHAUSTED` | 429 / 507 | 按 `Retry-After` 缓存该节点退避，**改试同 Epoch 另一 Owner**；均不可写则转本地保存 | 提示“共享节点已达预算/容量，已保存在本地” |
| `INSUFFICIENT_REPLICAS` / `SHARED_NODE_DISABLED` | 503 | 写路径停止并转本地保存；读路径尝试另一 Owner | 提示当前网络/节点暂不可写 |
| `CAPABILITY_EXPIRED` | 401 | 向 Control Plane 静默续签 Capability（带随机抖动），最多重试 1 次 | 续签失败时提示重新检查设备授权 |
| `DEVICE_REVOKED` / `CONTRIBUTOR_SUSPENDED` | 403 | 停止重试并清除本地失效凭证 | 明确提示设备已被撤销或账户受限，引导重新授权 |
| `ARTIFACT_TOO_LARGE` | 413 | 不重试，立即降级为本地保存 | 提示超出当前 1 MiB 共享上限，仅本地保存 |
| `DISCOVERY_INCOMPLETE` | 待冻结 | 不视作“全网永久丢失”，按产品策略提示或允许本地重新生成 | 提示“部分历史节点暂不可达，未查到可用字幕” |
| 验签失败 / Hash 不匹配 / `NETWORK_ID_MISMATCH` | 本地校验 / 403 | 丢弃响应、标记节点异常并切换另一 Owner | 记录本地脱敏诊断事件，不展示未验真内容 |

---

## 4. 首次绑定与新设备授权交互契约

- **Node 首次绑定（Owner Setup）**：扩展向导引导用户配置一次性 `OWNER_SETUP_TOKEN` → 展示节点 URL 与公钥供用户确认 → 调用 Node `POST /v1/node/setup/bind` 与 Control Plane 完成两阶段绑定 → 成功后提示用户可手动在 Cloudflare Dashboard 删除该 Secret 并离线备份 Contributor Key / Recovery Key。
- **新设备授权（10 席上限）**：新设备生成独立 Device Key → 生成授权二维码/短码 → 持有 Contributor Key 的可信端确认签署一次性 Owner Authorization → 新设备用自身私钥回应 Control Plane 挑战并换取短期 Capability。
- **应急恢复被动告警**：当 Control Plane 在续签或状态查询响应中返回 `recovery_in_progress` 标记时，扩展须在 UI 弹出醒目安全告警，允许原主 Key 在延迟窗口（≥ 48–72 小时）内中止未授权恢复。
