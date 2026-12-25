# 旧同步兼容契约

2026-11-30 对照 `kiss-worker` 的 `dev/master` 基线 `7f6efde`。以下区分了共同的客户端协议和两个后端已经存在的差异，供 P0 编写 golden tests 及后续审查使用。[Worker 入口](../src/index.js) · [Go 实现](../main.go) · [部署配置](../wrangler.toml)

## 请求与数据

- `POST /sync` 使用 `Authorization: Bearer <hex>`。摘要为 UTF-8 编码的「同步密码 + 字面量 `KISS-Translator-SYNC`」的 SHA-256 小写十六进制。请求和成功 JSON 的业务字段为 `key`、`value`、`updateAt`。
- `key` 为非空字符串，最多 512 个 UTF-8 字节。`value` 为字符串，空串合法。时间戳取非负安全整数，最大 `9007199254740991`，客户端通常使用毫秒。服务端不解析私人设置或解密密文。
- 同 key 已有远端记录且远端时间戳大于等于传入值时，返回远端整条记录。远端不存在且传入零时，保存传入值并返回服务端当前毫秒戳。因此「初次用零戳探测」在空库上会创建记录。历史秒戳换算发生在特定存储读取路径，见下表。
- `GET /rules?psk=<hex>` 使用同一密码和另一固定盐 `KISS-Translator-SHARE`，读取 `kiss-rules-share.json`。客户端显式分享时通过 `/sync` 写规则数组 JSON，再生成分享链接。个人同步的加密串与显式分享规则是两条调用路径。[客户端 HTTP 调用](https://github.com/fishjar/kiss-translator/blob/a0d553345357a70714d058bf9912732021130124/src/apis/index.js) · [首次读取和分享流程](https://github.com/fishjar/kiss-translator/blob/a0d553345357a70714d058bf9912732021130124/src/libs/sync.js)

## 当前后端差异

固定向量可用于核对两种摘要的拼接与编码。仅用于测试的 UTF-8 口令 `test-secret` 对应如下输出。

| 用途 | SHA-256 十六进制 |
| --- | --- |
| Sync | `bb7d83b46e7241226c7a62175157d21e4b2e6728095d4f62cdb8dfcd4e88bc10` |
| Share | `d76ce5295ee6abad10287934b56a0e3807c96514a31c4b027f934a81ab346b1d` |

两套后端均使用上述摘要，HTTP 行为分别核对。

| 场景 | Cloudflare Worker | Go / Docker |
| --- | --- | --- |
| 缺服务端口令 | 缺 `AUTH_VALUE` 返回 503；检查先于 OPTIONS | 缺 `APP_KEY` 时启动失败 |
| `/sync` 认证失败 | 403 文本 | 400 JSON |
| 已认证的非法 JSON 语法 / 字段校验失败 | 500 `Unknown Error` / 400 `Fields Error.` | 两者均 400 JSON |
| `/rules` 缺 PSK 或 PSK 错误 | 403 文本 | 400 JSON |
| PSK 正确，缺分享记录 | 500 `Empty data` | 404 JSON |
| PSK 正确，已有分享记录 | 解析 `value` 并以两空格缩进输出 JSON；无效 JSON 返回 500 | 以 JSON 内容类型直接返回 `value` 原始字节；有效磁盘记录内的规则文本不再解析 |
| 小正时间戳 | 仅旧 KV 的 `metadata.updateAt` 在迁入时对 `0 < t < 100000000000` 乘 1000；DO 记录原样读 | 读取磁盘记录时按同阈值换算，包含新格式文件 |

上述差异按后端分别建立基线。需要统一行为时，先评估现有消费者，再以独立变更处理。Worker 合法浏览器预检会回显请求的 Header，普通 OPTIONS 另走 Allow 响应；现有错误响应和成功响应所带 Header 也有差异。

## 存储、迁移与回滚

- Worker 使用原业务 key 调用 `SYNC_OBJECT.idFromName(key)`。对象内权威记录位于 `record`。缺记录时读同名旧 KV，连同空串值和时间戳迁入；写入只更新 DO。保留部署名、同一 KV namespace、`SYNC_OBJECT`、具名导出 `SyncObject` 和 SQLite 声明。当前 `compatibility_date` 为 `2023-07-28`。
- 旧 KV 单值上限 25 MiB，SQLite-backed DO 当前官方上限为 key 和 value 合计 8 MB；业务记录封装与序列化也占空间。迁移能力取决于目标运行时，不能凭共享 Blob 的 1 MiB 默认值推导。隔离验收要观察首次写入结果与失败后的原 KV 记录。[KV 限制](https://developers.cloudflare.com/kv/platform/limits/) · [DO 限制](https://developers.cloudflare.com/durable-objects/platform/limits/)
- Go 优先读 `APP_DATAPATH` 下以业务 key 的 SHA-256 命名的 `.json` 文件；文件不存在时再读允许的旧文件名。按 key 分片加锁，新数据写临时文件并原子替换，旧文件保留。回退到只认旧文件名的实现也需要处理新写入。

**已知缺陷（P0 单独跟踪）**。Windows 空数据目录首次通过 `POST /sync` 写入时，255 个 ASCII 字符返回 200，256 和 512 个返回 500，513 个返回 400。对照组 `中` 重复 170 次再加 `ab` 和 `x/` 后接 510 个 `a` 同为 512 字节，均返回 200。

[Go 读取路径](../main.go)在摘要文件缺失时尝试旧文件名，超长文件名的读取错误未按文件不存在处理。协议仍允许 512 个 UTF-8 字节。保留复现证据，独立修复并补其他系统回归，不把 500 写成预期成功条件。
- 云端演练至少分两类：已有 KV 的旧部署首次升级；已有 DO 记录的部署再次升级。前者比对源/目标记录，后者核对新写入后再升级仍能读回。回滚优先选择识别同一权威存储的版本；退回 KV-only 前须先导出并核对 DO 独有更新。[现有升级说明](../README.md)

## 后续独立增强备忘（暂不并入 P0–P10 大版本计划）

- **个人同步最近 10 次历史快照（无感升级，待 P0 Golden Tests 锁定后择机独立实施）**：
  - **目标**：保持 `POST /sync`、`GET /rules?psk=` 现有协议、返回值与冲突语义完全不变，服务端在真正发生内容变更写入（`value !== current.value`）时额外保留最近 10 次历史快照（支持 `SYNC_HISTORY_LIMIT` 配置，默认 `10`，`0` 为关闭），防误覆盖/误删除。
  - **Cloudflare Worker 约束**：保留原 `record` 键不变；历史快照在 `SyncObject`（SQLite-backed DO）内**逐条独立存储**（严禁将 10 份合并进单个 key 触发 8 MB 单值上限），并与 `record` 更新在同一事务内完成写入与裁剪。
  - **Go / Docker 约束**：在现有按 key 分片锁内归档至 `${APP_DATAPATH}/history/{sha256(key)}/`，保留最近 10 份，不影响旧/新文件名读取与回滚。
  - **取回方式**：初期支持通过 `cf durable-objects export` 或容器历史目录救急恢复；后续可按需新增复用 `POST /sync` `Authorization: Bearer` 鉴权的只读历史列表与版本读取接口（不放 URL query），对旧客户端零影响。
