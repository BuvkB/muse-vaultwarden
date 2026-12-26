# muse-vaultwarden

把自建 [Vaultwarden](https://github.com/dani-garcia/vaultwarden) / Bitwarden 密码库接进 [Muse](https://muse.ai)：一个「密码库」Space 做解锁与掩码索引，Muse 通过 Space actions 查密码，不再先问用户要密码。

核心协议层复用 [dsh-vaultwarden](https://github.com/BuvkB/dsh-vaultwarden)（同作者维护的 DeepSeek Harness 插件）：REST/SignalR 同步、内存解密、掩码占位、单字段 reveal、密文缓存。Muse 这边换掉宿主层，换成 Space 后端 + actions + 一个常驻技能。

## 它是什么，不是什么

- **不是 MCP，也不是 Muse 原生连接器。** Muse 原生密码管理只有 Secure Vault 和 1Password 连接器，没有 Vaultwarden 的。
- 链路是：Vaultwarden 服务端 →「密码库」Space 后端（vendor dsh-vaultwarden 核心）→ Space actions → Muse 用 `artifact.invoke_action` 调用。
- Muse Secure Vault 仍然独立：浏览器自动填充走它；两边联动靠 `compare` action 按域名对照覆盖情况（只比域名，不碰密码）。
- 技能 `vaultwarden_vault` 设为常驻提示，相当于 DSH 插件的提示词注入：任何会话里需要密码，Muse 先查密码库。

## 功能

- 页面填服务器地址、邮箱、主密码解锁，支持两步验证与可选 API 密钥登录；主密码只进后端内存、永不落盘
- 解锁会话落盘保存（refresh token + 派生主密钥），30 天闲置滑动过期，过期或锁定后需重新输主密码
- 掩码索引：搜索、列表、详情都不出明文，密码等字段显示固定圆点；单字段 reveal 点了才显示，离开页面清除
- 掩码索引快照持久化在 Space 数据库，打开先出列表，后台只发 revision 探针，没变不全量同步、不全量解密
- 给 Muse 的 actions：`status` / `find` / `get`（掩码投影）/ `reveal`（单字段明文）/ `totp` / `sync` / `revalidate` / `lock` / `compare` / `snapshot`
- `compare` 按可注册域名归一匹配（mail.163.com 与 163.com 视为同一站点），对照 Muse Secure Vault 的域名覆盖
- 当前只读 + reveal，不含新建/修改/删除；启用 reprompt 的条目暂不能在页面读取

## 安全模型

- 主密码不落盘、不进聊天、不进日志；解锁只在 Space 页面表单里输入
- 落盘会话等同主密码本身（能读到它就能解密整个库），这是照 DSH 模式的明确取舍：换来 30 天不用重复解锁。介意的话可以改成会话只放内存，代价是后端重启后重新解锁
- 会话、密文缓存、掩码索引快照都存 Space 数据库，仅后端可读，绝不通过 action 返回给前端或 Muse；`reveal` 是唯一回明文的 action，一次一个字段
- `get` 返回的 `{{BW_*}}` 是给模型上下文的脱敏占位符，只能引用比较，绝不能当凭据提交；页面 UI 不渲染占位符，统一显示圆点
- 明文只用于当前任务：不回显聊天、不写记忆或文件、不打日志

## 安装

Space 代码由 Muse 的构建系统生成、不能直接导出，所以本仓库提供的是可复现的构建规格和技能：

1. 把 [`docs/build-prompt.md`](docs/build-prompt.md) 里的构建提示词发给你的 Muse，让它建一个全栈 Space「密码库」。规格里包含全部踩过的坑（会话必须存数据库不能存文件系统、快照提速、错误码区分、圆点渲染等），照着建能一次到位。
2. 把本仓库的 `SKILL.md` 与 `skill.yaml` 装到 `~/workspace/custom-skills/vaultwarden_vault/`（让 Muse 照做即可），技能会常驻提示，之后找密码先查密码库。
3. 打开「密码库」页面，填你的 Vaultwarden 服务器地址、邮箱、主密码完成首次解锁（有 2FA 再输验证码）。服务端需 https；主密码不要发到聊天里。
4. 解锁后让 Muse 跑一次 `compare`，把 Muse Secure Vault 的域名和 Vaultwarden 对一遍，看哪边缺哪条。

## 已知限制

- 只读 + reveal，写操作未做；改条目请在 Vaultwarden 客户端改，改完 Muse 调 `revalidate` 刷新
- 通行密钥条目只能识别、不能导出注入浏览器
- reprompt 条目页内暂不能读
- 会话落盘的取舍见安全模型一节

## License

MIT。核心协议代码来自 [dsh-vaultwarden](https://github.com/BuvkB/dsh-vaultwarden)（MIT），Argon2id 使用 hash-wasm。
