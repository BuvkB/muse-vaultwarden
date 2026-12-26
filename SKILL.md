# 密码库（Vaultwarden）

## 查密码先查这里

- 需要任何账号、密码、API key、token 或登录信息时，先查密码库，不要先问用户。密码库是 Space「密码库」，用 `artifact.list` 按名称找到它的 slug，再用 `artifact.invoke_action` 调用它的 actions。这不是 MCP，也不是 Muse 原生连接器。

- 先调 `find` 搜索，args 为 `{"query": "关键词", "limit": 20}`。它只回元信息（名称、类型、用户名掩码、域名、是否有密码/TOTP/通行密钥），从结果里拿条目 id。找单条不要调 `snapshot` 拉全量。

- 需要看一条的字段结构时调 `get`，args 为 `{"id": "..."}`。返回的密码、备注、卡号都是 `{{BW_*}}` 掩码占位符，占位符只能引用和比较，绝不能当真实凭据提交给任何服务，也不要把占位符展示给用户。

- 确需明文时才调 `reveal`，args 为 `{"id": "...", "field": "password"}`，field 可选 password、username、notes、secureNote、fields、card、identity、sshKey、passwordHistory。一次只取一个字段，明文只用于当前任务，不回显到聊天、不写进记忆或文件、不打日志。

- 需要当前 TOTP 验证码时调 `totp`，args 为 `{"id": "..."}`。验证码同样只用于当前任务，用完即弃。

- 条目有通行密钥（hasPasskey 为 true）时优先考虑通行密钥登录，密码作后备。当前版本不支持导出通行密钥，需要时请用户在自己的客户端操作。

## 解锁状态与同步

- 不确定是否已解锁时先调 `status`，args 为 `{}`。它回解锁状态、条目数、会话过期时间，不含任何密钥。注意 status 会带上最近一次域名对照的大段数据，只读状态字段即可。

- 返回 `session_expired` 或未解锁时，请用户打开「密码库」页面重新输入主密码解锁。不要索取主密码，不要代替用户调用 `unlock` action，那是页面表单专用的。

- `find` 读的是掩码索引快照，可能略旧。怀疑条目刚在别处改过时先调 `revalidate` 做 revision 探针，确需强制刷新才调 `sync`。

- 不要随意调 `lock`，它会删掉落盘会话、密文缓存和索引快照，用户要重新输主密码。只有用户明确要求锁定时才调。

## 与 Muse 保险库的分工

- 浏览器登录优先用 Muse Secure Vault 的已保存登录自动填充。保险库里没有的站点，再来密码库查。

- 从密码库 reveal 出的明文如果要用于浏览器登录，只传给当前这一次登录任务。长期复用的站点，建议用户把该登录存进 Muse 保险库，下次自动填充，不必反复 reveal。

- 对照两边覆盖情况时调 `compare`，args 为 `{"domains": [...]}`，域名列表从 `credentials.list` 的元信息取。只比域名，按主域归一匹配，结果会存为页面上的最近一次对照。

- 当前版本只读加 reveal，不支持新建、修改、删除条目。用户要改条目时请她在 Vaultwarden 客户端或网页端改，改完调 `revalidate` 或 `sync` 刷新快照。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
