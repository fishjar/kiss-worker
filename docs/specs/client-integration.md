# 客户端集成边界契约（`kiss-worker` ↔ `kiss-translator`）

> **定位**：本契约划清本仓库 `packages/client-sdk` 与浏览器扩展 `kiss-translator` 之间的职责边界、密钥存储域、读写验真闭环与错误重试语义，供 P2 协议冻结与后续跨仓联调使用。\
> **关联文档**：[架构决策台账](../decisions.md) · [协议与放置规范](protocol-and-placement.md) · [安全与身份规范](security-and-identity.md) · [存储与配额规范](storage-and-quota.md)

---

## 1. 职责边界总览

原则：**所有协议确定性计算、密码学验签、放置路由与重试状态机沉入 `packages/client-sdk`**；**所有浏览器扩展 UI、用户显式授权交互、密钥安全存取适配与本地媒体提取留在 `kiss-translator`**。

| 能力域 | `packages/client-sdk`（本仓库） | `kiss-translator`（扩展端） |
|---|---|---|
| 身份与密钥 | 提供 Key 生成接口、PoP / Submission 签名器、Capability 刷新调度器 | 负责本地安全存储（如 IndexedDB 非导出 `CryptoKey` 或受控本地存储），严格隔离 `AUTH_VALUE` 与 Contributor/Device Key；**禁止把身份私钥写入 Legacy `/sync`** |
| 节点发现与路由 | 解析并验签 Official Trust Manifest、Directory、Revocation 快照；执行跨 `fault_domain_id`（不同 `contributor_id`）的 HRW 至多两个目标的计算与上一版回查 | 缓存快照至扩展本地存储；在设置页展示网络状态与测试网络标识 |
| 文件共享 | 根据类型与调用方提供的键计算 ID，校验大小、提交、汇总回执和有限重试 | 提供稳定键，确认公开与分发许可、用户授权，准备文件 |
| 读取 | 校验资源引用与正文摘要，尝试其他目标及上一版目录，合并可见候选 | 自行选择和验证内容，不直接执行或注入共享内容 |
| 节点所有者面板 | 封装直连自有 Node 的 `/v1/node/me/*` 与 `/v1/node/admin/*` 调用（携带设备绑定 Owner Capability + PoP） | 渲染节点用量估算、预算水位（含 共享账户额度风险与自动淘汰水位）、活跃设备席位（`3/10`）、设备撤销、首次绑定、资格与升级状态 |

---

## 2. 凭据存储与隐私红线

1. **私人同步完全独立**：`legacy_sync_secret`（对应 `AUTH_VALUE`）沿用现有同步存储逻辑，绝不传入 `packages/client-sdk` 的共享网络鉴权层。
2. **统一入网 Key**：在扩展可信界面临时使用，仅本地签署挑战和管理意图。不得将原文发往控制面、志愿节点、网页或遥测，也不保存到设置、自动同步或设备备份。
3. **Device Key 独立生成**：每个浏览器 Profile / 移动安装生成独立 `Device Key Pair`；扩展导出备份数据时，默认不把 Device 私钥静默混入跨设备同步包，以免多端克隆同一 `device_id`。
4. **隐私数据不入网**：原始音频、私有视频 URL、用户 API Key、私人网页上下文、生词本与 `/sync` 密文绝不进入 `ResourceDescriptor` 或共享 Blob。

### 2.1 字幕复用与提交

调用项目统一 `namespace` 和 `resource_key`，负责字幕生成、文件切分与组合、兼容性及质量判断。无法确认公开与分发许可时仅存本地。SDK 按[协议](protocol-and-placement.md)原样传输单文件，超限时告知上限，不自动切分或重传。

分别呈现 `local_only`（仅确认本地）、`stored`（一份确认）、`replicated`（两份确认）。副本可能自动淘汰，不作为备份承诺。扩展重启后按[补偿规则](protocol-and-placement.md)恢复任务，取消共享时清除待提交记录。

---

## 3. 错误码到客户端动作的统一映射（P2 `docs/api.md` 冻结依据）

`packages/client-sdk` 对所有 Node / Control Plane 错误码提供统一分类动作，避免扩展层各自猜测重试逻辑：

| 错误类型 / 典型错误码 | HTTP 状态 | SDK 默认动作 | 扩展层提示建议 |
|---|---|---|---|
| `NODE_BUDGET_EXHAUSTED` / `NODE_CAPACITY_EXHAUSTED` | 429 / 507 | 按 Retry-After 退避，只重试未成功的目标 | 保留已有确认，说明预算或容量不足 |
| `SHARED_NODE_DISABLED` | 503 | 刷新目录，尝试其他有效目标，无目标时本地保留 | 共享节点暂停服务 |
| `CAPABILITY_EXPIRED` | 401 | 向 Control Plane 静默续签 Capability（带随机抖动），最多重试 1 次 | 续签失败时提示重新检查设备授权 |
| `DEVICE_LIMIT_REACHED` | 409 | 不自动重试，允许凭入网 Key 管理席位 | 已登记 10 台，请撤销一台后重试 |
| `DEVICE_REVOKED` / `CONTRIBUTOR_SUSPENDED` | 403 | 停止重试并清除本地失效凭证 | 明确提示设备已被撤销或账户受限，引导重新授权 |
| `ARTIFACT_TOO_LARGE` | 413 | 停止重试该文件，向调用方返回超限信息 | 提示单文件超限，由调用方决定如何处理 |
| 未命中或目标不可达 | 404 或请求异常 | 按协议有限回查，区分未命中和请求失败 | 可本地重新生成 |
| 验签失败 / Hash 不匹配 / `NETWORK_ID_MISMATCH` | 本地校验 / 403 | 丢弃并标记异常，有其他合法目标时再切换，否则停止使用本次结果 | 记录本地脱敏诊断事件，不展示未验真内容 |

---

## 4. 首次入网与设备管理

- **首次入网**：向导生成统一入网 Key 并提示单独备份。用一次性 `OWNER_SETUP_TOKEN` 完成节点绑定，成功后可清理该 Secret。获 NetworkGrant 后自动登记首台设备。展示离线宽限、只读保留与退出撤销规则。
- **新设备**：唯一必填项是入网 Key。粘贴后自动完成[设备登记](security-and-identity.md)，成功即清空输入并使用设备凭证。失败也清空，区分无效 Key、资格暂停与设备已满。日常启动不要求重复粘贴。
- **设备管理**：显示已用席位、设备标签或短 ID、当前设备和最近使用时间。支持逐台撤销。即使第 11 台也能凭 Key 释放旧席位后再登记。撤销本机时退出共享，其他设备继续使用。界面提示泄漏时须紧急换 Key。 撤销后只有用户主动重新粘贴当前 Key，才能生成新设备身份并重新挑战。
- **节点资料**：沿用所有者面板，节点名称与联系邮箱均可跳过、修改和清空。按[存储规范](storage-and-quota.md)直连自有节点，不随入网 Key 在设备之间复制。
- **退出**时提示确认状态、旧身份失效及远端缓存可能继续存在。重开或换账户执行全新入网流程，不关联旧数据。
