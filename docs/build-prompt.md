# 构建规格：密码库 Space

把下面整段发给 Muse，让它建一个全栈 Space（web_fullstack），名字叫「密码库」。这份规格是实测踩坑后的定版，照着建能避开已知的坑。

---

做一个连接自建 Vaultwarden 服务端的密码库 Space，名字叫「密码库」，owner-only，访客看不到任何条目。技术规格如下，务必按此实现，不要自行改路线：

## 核心复用，不要重写协议

- 复用 npm 包 `dsh-vaultwarden@0.18.3`（MIT，Node >= 22）`lib/` 下的模块，vendor 进 Space 后端或作为依赖引入：`vault.js`（VaultClient：prelogin/KDF 派生/登录/2FA/refresh/sync/find/get/revealEntry/totpEntry）、`session-store.js`（会话记录与 30 天闲置滑动过期语义）、`cache-store.js`（密文缓存 + HMAC）、`mask.js`（`{{BW_*}}` 掩码占位）、`mutations.js`、`notifications.js`。DSH 专属的 `index.js`/`client.js` 不要。
- Argon2id 需要可选依赖 `hash-wasm`，一并带上；PBKDF2 用 Node 内置。两种 KDF 都要能解锁。

## 存储：全部进 Space 数据库，不要用文件系统

- 这是最重要的坑：Space 后端 action 运行时的文件系统跨调用不持久。会话写文件会导致「解锁成功、下一次调用读不到、报会话已失效」。
- 会话记录、密文缓存、本地密钥、掩码索引快照、配置、compare 结果，全部存 Space 自己的数据库表。action 每次调用读入状态、写回变更。
- 会话记录绝不返回给前端，也绝不通过任何 action 返回给 agent。主密码本身永不落盘。

## 解锁流程

- 未解锁时页面显示表单：服务器地址、登录邮箱、主密码（password 输入框，只写、永不回显）、可选 API key client_id/client_secret。
- 服务端要求 2FA 时进入验证码步骤，按 VaultClient 的 pendingTwoFactor/loginWithTwoFactor 流程。
- 错误必须分开：主密码错误 `bad_master_password`、验证码错误 `bad_two_factor_code`、2FA 挑战 `two_factor_required`、保存的会话失效 `session_expired`、网络错误单独一类。不要把登录失败一律映射成「会话已失效」。
- 解锁成功但会话没存住时必须明确报错，不许假成功。
- 服务器地址只接受 https；http 仅 localhost/内网 IP 时给出明确警告。
- 会话 30 天闲置滑动过期；锁定清除会话、密文缓存和索引快照。

## 页面

- 明亮温暖的浅色基调：暖白底、白色卡片、系统无衬线字体、单一深青绿强调色。不要深藏青底、不要金色装饰、不要衬线标题、不要玻璃拟态。
- 解锁后是掩码索引：搜索 + 列表，只显示元信息（名称、类型、用户名掩码、域名、文件夹、是否有密码/TOTP/通行密钥）。列表每批约 50 行滚动续载，搜索本地即时过滤，返回列表保留搜索与滚动位置。
- 详情页字段掩码显示：凡是 `{{BW_*}}` 占位符一律渲染为固定 8 个圆点 `••••••••`（不要用真实长度），占位符绝不能原样出现在页面上。用户名掩码如 `b***` 可以保留。点「显示」单字段 reveal 明文，离开详情即清除。复制操作不能把占位符复制出去。
- 显示「已同步 HH:MM」和后台校验指示，不要整页 loading 遮罩（仅首次无快照时骨架屏）。
- 对照区块显示最近一次 compare 结果，无数据时空状态说明，不要编造数据。

## 性能：掩码索引快照 + stale-while-revalidate

- 数据库存一份掩码索引快照：每条仅元信息（id、名称、类型、用户名掩码、域名、文件夹、hasPassword/hasTotp/hasPasskey、更新时间），外加计数、syncedAt、账号 revision。绝不存明文、TOTP 种子、卡号；占位符也不必存。
- 页面打开先用快照立即渲染，后台只发 revision 探针；没变就不全量 `/api/sync`、不全量解密；变了才同步并静默刷新。手动同步才强制全量。
- `status`/`find`/`compare` 走快照快路径，不触发全量同步解密。`get`/`reveal`/`totp` 才解密单条，调用前做 revision 探针。
- access token 只在过期时 refresh，不要每次调用都刷新或重新登录。

## 给 agent 的 actions（名字固定）

- `status`：解锁状态、服务器、邮箱、条目数、会话过期时间，不含任何密钥；errorCode 区分 session_expired 与 network_error。
- `find`：args `{"query": "...", "limit": 50, "offset": 0}`，只回元信息，读快照搜索。
- `get`：按 id 或 name 取掩码投影，敏感字段一律 `{{BW_*}}` 占位。
- `reveal`：args `{"id": "...", "field": "password"}`，单字段明文，唯一回明文的 action。field 可选 password/username/notes/secureNote/fields/card/identity/sshKey/passwordHistory。
- `totp`：当前 TOTP 码与剩余秒数。
- `sync`：强制全量同步。`revalidate`：revision 探针校验，变了才同步。
- `lock`：清除会话、密文缓存与索引快照。
- `compare`：args `{"domains": [...]}`，与 Muse Secure Vault 只比域名，按可注册域名归一匹配（mail.163.com 与 163.com、dash.cloudflare.com 与 cloudflare.com 视为同一站点，IP 不变，处理 com.cn/co.uk 这类后缀），结果存为页面最近一次对照。
- `snapshot`：页面首屏数据（状态 + 快照条目 + 最近对照），纯读数据库。
- `unlock`：页面表单专用。写操作（create/update/delete/restore）本版不做，只读 + reveal。

## 安全红线

- 明文不进日志、不进前端持久存储、不进页面初始数据；掩码默认开且页面不可关闭。
- 错误信息不回显主密码或令牌。
- reprompt 条目本版页内不可读，明确提示，不要绕过。

## 验证要求

- 用本地 mock Vaultwarden 验证全链路，且必须在与生产相同的 action 调用方式下验证跨调用持久化：unlock → 新调用 status 仍 unlocked/sessionStored → find 出掩码条目。
- 分别验证：错密码、2FA 挑战与错码、会话失效、refresh 轮换、lock 清除、快照内无明文与占位符、重复打开不触发全量 sync。
