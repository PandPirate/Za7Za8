# Codex 使用手册（终端用户）

> 适用：Windows 上的 Codex 桌面版 / Codex CLI，通过自建网关使用模型
> 网关地址：由管理员单独提供（形如 `https://host:port/v1`，本文档不写真实地址）
> 最后更新：2026-12-21

---

## 1. 你会拿到三样东西

| 东西 | 示例 | 用途 |
| --- | --- | --- |
| 网关地址 | `https://host:port/v1` | 填到 `config.toml` 的 `base_url` |
| 一个 Client Key | `sk_...`（一长串） | 填到 `experimental_bearer_token` |
| CA 证书文件 | `cpr-ca.crt` | 让 Codex 信任网关的自签 HTTPS 证书 |

> 文中 `<网关地址>` 是占位符，实际地址由管理员给你。网关用的是**自建 CA 签发的证书**（没有域名），所以必须让 Codex 额外信任这张 CA，否则会报证书错误。

---

## 2. 一次性配置（Windows）

### 2.1 放好 CA 证书

把管理员给你的 `cpr-ca.crt` 复制到：

```
C:\Users\<你的用户名>\.codex\cpr-ca.crt
```

### 2.2 设置环境变量 `CODEX_CA_CERTIFICATE`

打开 **cmd** 执行（路径换成你的）：

```cmd
setx CODEX_CA_CERTIFICATE "C:\Users\<你的用户名>\.codex\cpr-ca.crt"
```

或者 PowerShell：

```powershell
[Environment]::SetEnvironmentVariable('CODEX_CA_CERTIFICATE','C:\Users\<你的用户名>\.codex\cpr-ca.crt','User')
```

验证（**必须新开一个窗口**，`setx` 只对之后启动的进程生效）：

```powershell
$env:CODEX_CA_CERTIFICATE          # PowerShell 写法
# 或 cmd 里：echo %CODEX_CA_CERTIFICATE%
```

> ⚠️ `%VAR%` 是 cmd 语法，PowerShell 里要用 `$env:VAR`；而且旧窗口看不到 `setx` 的结果。

### 2.3 改 `config.toml`

文件位置：`C:\Users\<你的用户名>\.codex\config.toml`（已有内容先备份）。

把下面这段合并进去 —— **已有同名表就改，不要重复添加**：

```toml
model_provider = "OpenAI"
model = "gpt-6-luna"
review_model = "gpt-6-luna"
model_reasoning_effort = "max"
service_tier = "default"
experimental_realtime_ws_base_url = "https://<网关地址>/v1"

[model_providers.OpenAI]
name = "OpenAI"
base_url = "https://<网关地址>/v1"
model_catalog_url = "https://<网关地址>/v1/models"
wire_api = "responses"
supports_websockets = false
requires_openai_auth = false
experimental_bearer_token = "sk_换成你的ClientKey"

[model_providers.OpenAI.capabilities]
remote_compaction = "v2"

[model_providers.OpenAI.http_headers]
# 服务端托管认证（生图等需要），要单独一行，别和注释写在一起
X-OpenAI-Actor-Authorization = "proxy-managed"

[features]
api_key_model_discovery = true
async_compaction = true
image_generation = true
goals = true
```

要点：

- `model_provider` 和 `[model_providers.OpenAI]` 的名字必须**完全一致**（大小写也算）
- `base_url` 结尾到 `/v1`，**不要**再带 `/responses`
- `requires_openai_auth = false`：不需要登录 ChatGPT 账号
- `supports_websockets = false`：走 HTTP/SSE 更稳，网关和反代都不用管 WS

#### ⚠️ 最容易踩的坑：顶层设置必须写在第一个 `[表]` 之前

TOML 的规则：**一旦出现 `[表名]`，它下面所有的 `key = value` 都属于这张表**，直到下一个 `[表名]`。
下面这几行**必须写在文件最前面、任何 `[xxx]` 之前**：

```
model_provider / model / review_model / model_reasoning_effort / service_tier / experimental_realtime_ws_base_url
```

❌ 错误示范（把网关那段贴在了插件表后面）：

```toml
[plugins."template-creator@openai-primary-runtime"]
enabled = true
model_provider = "OpenAI"     # ← 这属于 plugins 表，不是顶层配置！
```

✅ 正确：文件开头是

```toml
notify = [ ... ]
model_provider = "OpenAI"
model = "gpt-6-luna"
review_model = "gpt-6-luna"
model_reasoning_effort = "max"
service_tier = "default"
experimental_realtime_ws_base_url = "https://<网关地址>/v1"

[model_providers.OpenAI]
...
```

后果：文件仍能正常解析、Codex 也不报错，但顶层没有 `model_provider` → 它会**悄悄退回内置的官方 OpenAI provider** → 请求发到 `https://api.openai.com/v1/responses` → 报 401（`Incorrect API key provided` 或 `Missing bearer or basic authentication in header`）。这时请求**根本没经过网关**。

### 2.4 ⚠️ 删掉 `auth.json`：不要用「API Key 登录」

这个网关用的是 `experimental_bearer_token`（`requires_openai_auth = false`），**不需要 Codex 的账号登录**。

但如果你以前在客户端里点过「使用 API Key 登录」（或运行过 `codex login --with-api-key`），Codex 会在

```
C:\Users\<你的用户名>\.codex\auth.json
```

里保存一把 API Key，并且会把它带到**内置官方 OpenAI provider** 的请求里。典型症状：

- `401 Unauthorized: Incorrect API key provided: sk_xxx…`，url 是 `https://api.openai.com/v1/responses`
  → 网关的 Client Key 被当成 OpenAI API Key 发去官方了
- 把 `auth.json` 删掉后变成 `401 Unauthorized: Missing bearer or basic authentication in header`，url 仍是 `api.openai.com`
  → 还是在内置 provider 上，只是没 key 可带了

**处理**（PowerShell）：

```powershell
Test-Path "$env:USERPROFILE\.codex\auth.json"
Rename-Item "$env:USERPROFILE\.codex\auth.json" "auth.json.bak"   # 或者直接删掉
Stop-Process -Name ChatGPT -Force                                # 完全退出后重开
```

- `auth.json.lock` / `auth.lock` 是空锁文件，不用管
- 删掉之后**不要**再登录 ChatGPT / OpenAI 账号（桌面版提示登录也跳过）
- 之后只靠 2.3 的 `experimental_bearer_token` 认证

### 2.5 完全退出并重启

Codex 是常驻进程，只关窗口不算退出：

```powershell
Stop-Process -Name ChatGPT -Force
```

（或者在托盘图标右键 → Quit；任务管理器里结束所有 `ChatGPT` 进程）

然后重新打开 Codex。

### 2.6 验证

**① CLI 快速验证**（新开的 PowerShell 窗口，`$env:CODEX_CA_CERTIFICATE` 有值）：

```powershell
# 版本号按你 config.toml 第一行 notify 里的 OpenAI.Codex_<版本> 来
$codex = 'C:\Program Files\WindowsApps\OpenAI.Codex_26.1215.8310.0_x64__2p2nqsd0c76g0\app\resources\codex.exe'
& $codex exec --skip-git-repo-check "回复 OK"
```

- 正常回复 → 配置生效
- 报 `api.openai.com` → 看 2.3 的顶层键 / 2.4 的 auth.json / 下一节的“旧会话”
- 报 `invalid peer certificate` → 看 2.2 的 CA

**② `codex doctor`**（最直观，看“当前生效”的 provider 和地址）：

```powershell
& $codex doctor
```

正常时能看到：

```
config.load
    model: gpt-6-luna
    model provider: OpenAI
    config.toml: C:\Users\<你>\.codex\config.toml
    config.toml parse: ok
network.provider_reachability
    OpenAI API inference URL: https://<网关地址>/v1/<...> reachable
```

如果 `OpenAI API inference URL` 是 `https://api.openai.com/...` → 顶层 provider 没生效（2.3）。

**③ 看 CA 是否真的加载**（CLI 日志）：

```powershell
$env:RUST_LOG='codex_http_client=info'
& $codex exec --skip-git-repo-check "回复 OK"
```

出现下面这行就是加载成功：

```
loaded certificates from custom CA bundle source_env="CODEX_CA_CERTIFICATE"
  ca_path=...\cpr-ca.crt certificate_count=1
```

出现 `codex_ca_certificate_configured=false` → 环境变量没被这个进程看到（重开窗口 / 重启 Codex）。

---

## 3. 日常使用

- **默认模型**：`gpt-6-luna`（config.toml 里 `model` 的值）
- **可切换的模型**（以网关 `/v1/models` 实际返回为准，当前 13 个）：

  | 模型 | 说明 |
  | --- | --- |
  | `gpt-6-luna` | 默认，推荐 |
  | `gpt-6.3-astra` / `gpt-6.2-astra` / `gpt-6-astra` | |
  | `gpt-6.2-sol` / `gpt-6.1-sol` / `gpt-6-sol` | |
  | `gpt-6.1-terra` / `gpt-5.6-terra` | |
  | `gpt-5.6-luna` / `gpt-5.6-sol` / `gpt-reserve` | |
  | `codex-auto-review` | 自动审查用，一般不手选 |

- **切模型**：桌面版用模型菜单，或输入 `/model`；命令行可以临时指定
  `codex -m gpt-6.2-astra`；改 `config.toml` 的 `model` 则是改新会话默认值
- **额度**：网关有每日/每周限额，超额会报错，找管理员加额度

### ⚠️ 改完配置后要“新建会话”

Codex 的每个会话（thread）在本地数据库里**记着创建时的 `model_provider`**。
改配置 / 删 `auth.json` 之后，**旧会话可能仍然按旧的 provider（例如官方 openai）发请求** → 依旧 401 `api.openai.com`。

**处理：在桌面版里新建一个对话（New chat）再问**，不要接着旧对话测。
旧对话如果还报错，新建一个就好；之后再从新会话里继续用。

---

## 4. 常见报错

| 报错 / 现象 | 原因 | 怎么解决 |
| --- | --- | --- |
| `401 Incorrect API key provided: sk_...`，url `api.openai.com` | `auth.json` 里有 API Key 登录；且请求走的是内置官方 provider（顶层 `model_provider` 没生效） | 删 `auth.json`（2.4）+ 检查顶层键（2.3） |
| `401 Missing bearer or basic authentication in header`，url `api.openai.com` | 删了 auth.json，但还在走内置官方 provider | 检查 `model_provider` 是否在顶层（2.3）；新建会话 |
| `401 invalid_api_key`（JSON: Missing or invalid API key.），url 是网关 | Client Key 错/被停用/没带上（`<KEY>` 占位符没替换） | 找管理员核对 Client Key |
| `invalid peer certificate` / `certificate verify failed` | Codex 没信任 CA | 检查 `CODEX_CA_CERTIFICATE`（2.2）+ 重开进程 |
| `Reconnecting... waiting for network` | 常见是 CA 没生效导致 TLS 失败 | 看 2.6 ③ 的日志 |
| `404` + `model_not_found` | 该 Key/账号没有这个模型 | 换 `gpt-6-luna` 或找管理员 |
| `503` + `no available account` | 网关没有可用账号（额度耗尽/被限流） | 找管理员看账号池 |
| `502 Bad Gateway: Unknown error` | 请求没到网关，被本机系统代理/中间层劫走 | 关系统代理，或把网关 IP 加入代理绕过/`NO_PROXY` |
| `idle timeout waiting for SSE` | 长时间无输出被判定空闲 | 重试；持续出现找管理员查链路 |
| 一直转圈/超时 | 网络到 VPS 不通，或出口节点挂了 | `curl -k https://<网关地址>/readyz` 应为 204 |
| 旧对话报错、新建对话正常 | 旧会话记着旧 provider | 用新会话 |

### 快速自检（PowerShell）

```powershell
# 1) 网关是否活着（-k 跳过证书校验做快速测试）→ 期望 204
curl.exe -k -s -o NUL -w "%{http_code}`n" https://<网关地址>/readyz

# 2) 环境变量 / CA 文件
$env:CODEX_CA_CERTIFICATE
Test-Path "$env:USERPROFILE\.codex\cpr-ca.crt"

# 3) 有没有 auth.json 残留
Test-Path "$env:USERPROFILE\.codex\auth.json"

# 4) 当前生效的 provider / 地址
& $codex doctor

# 5) 用 Key 打一次模型目录 → 200 说明 Key 有效
curl.exe -k -s https://<网关地址>/v1/models -H "Authorization: Bearer <ClientKey>"
```

---

## 5. 安全注意事项

- **Client Key 就是你的账号凭据**，不要贴到群里、issue、截图里；泄露了找管理员轮换
- 不要关闭网关地址的证书校验（不要用“忽略证书”的方式绕过，那等于把 Key 明文暴露给中间人）
- 如果你开了 Clash/V2Ray 之类的系统代理，把 `<网关地址>` 加入绕过列表，或在 Codex 进程里设
  `NO_PROXY=<网关地址>`，否则可能出现 `502 Unknown error`
- 换电脑/手机接入：同样需要 CA + Key

---

## 6. 出问题找谁

1. 先按第 4 节自检，把**报错原文**和**发生时间**记下来
2. 发给管理员，管理员会按 `x-gateway-request-id` / 时间来查网关错误列表
3. 如果是“以前能用、现在突然不行”，先确认：配置有没有被其他工具（如 CC Switch）改回去
