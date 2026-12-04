# Codex 使用手册（终端用户）

> 适用：Windows 上的 Codex 桌面版 / Codex CLI，通过自建网关使用模型
> 网关地址：由管理员单独提供（形如 `https://host:port/v1`，本文档不写真实地址）
> 最后更新：2026-12-04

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

### 2.2 设置环境变量

打开 **cmd** 执行（路径换成你的）：

```cmd
setx CODEX_CA_CERTIFICATE "C:\Users\<你的用户名>\.codex\cpr-ca.crt"
```

或者 PowerShell：

```powershell
[Environment]::SetEnvironmentVariable('CODEX_CA_CERTIFICATE','C:\Users\<你的用户名>\.codex\cpr-ca.crt','User')
```

> ⚠️ `setx` 只对**之后启动**的进程生效。设完必须完全退出 Codex 再开（见 2.4）。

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

### 2.4 完全退出并重启

Codex 是常驻进程，只关窗口不算退出：

```powershell
Stop-Process -Name ChatGPT -Force
```

（或者在托盘图标右键 → Quit；任务管理器里结束所有 `ChatGPT` 进程）

然后重新打开 Codex。

### 2.5 验证

发一句话，能正常出字就成功了。要确认证书是否真的生效，可以让管理员看日志里这行：

```
codex_ca_certificate_configured=true
```

---

## 3. 日常使用

- **默认模型**：`gpt-6-luna`（config.toml 里 `model` 的值）
- **可切换的模型**（以网关实际返回为准）：

  | 模型 | 说明 |
  | --- | --- |
  | `gpt-6-luna` | 默认，推荐 |
  | `gpt-5.6-luna` | |
  | `gpt-5.6-terra` | |
  | `gpt-reserve` | |
  | `codex-auto-review` | 自动审查用，一般不手选 |

- **切模型**：桌面版用模型菜单，或输入 `/model`；命令行可以临时指定
  `codex -m gpt-5.6-terra`；改 `config.toml` 的 `model` 则是改新会话默认值
- **新会话**：不同会话互不影响，旧会话仍按它创建时的模型跑
- **额度**：网关有每日/每周限额，超额会报错，找管理员加额度

---

## 4. 常见报错

| 报错 / 现象 | 原因 | 怎么解决 |
| --- | --- | --- |
| `invalid peer certificate` / `certificate verify failed` | Codex 没信任 CA | 检查 `CODEX_CA_CERTIFICATE` 是否设置、路径是否存在、**是否完全重启** |
| `unexpected status 401 Unauthorized` | Key 错/被停用/多了空格 | 找管理员核对 Client Key |
| `404` + `model_not_found` | 该 Key/账号没有这个模型 | 换 `gpt-6-luna` 或找管理员放开权限 |
| `503` + `no available account` | 网关没有可用账号（额度耗尽/被限流） | 找管理员看账号池 |
| `502 Bad Gateway: Unknown error` | 请求没到网关，被本机系统代理/中间层劫走 | 关掉系统代理，或把网关 IP 加入代理绕过/`NO_PROXY` |
| `idle timeout waiting for SSE` | 长时间无输出被判定空闲 | 重试；持续出现找管理员查链路 |
| 一直转圈/超时 | 网络到 VPS 不通，或出口节点挂了 | `curl -k https://<网关地址>/readyz` 应为 204；否则找管理员 |
| 提示已登录/要登录 ChatGPT | 配置没生效（读到旧配置） | 确认改的是 `%USERPROFILE%\.codex\config.toml`，并完全重启 |

### 快速自检（cmd / PowerShell）

```powershell
# 1) 网关是否活着（不校验证书）
curl.exe -k -o NUL -w "%{http_code}`n" https://<网关地址>/readyz
# 期望 204

# 2) 环境变量在不在
echo $env:CODEX_CA_CERTIFICATE

# 3) CA 文件在不在
Test-Path "$env:USERPROFILE\.codex\cpr-ca.crt"
```

---

## 5. 安全注意事项

- **Client Key 就是你的账号凭据**，不要贴到群里、issue、截图里；泄露了找管理员轮换
- 不要关闭网关地址的证书校验（不要用“忽略证书”的方式绕过，那等于把 Key 明文暴露给中间人）
- 如果你开了 Clash/V2Ray 之类的系统代理，把 `<网关地址>` 加入绕过列表，或在 Codex 进程里设
  `NO_PROXY=<网关地址>`，否则可能出现 `502 Unknown error`
- 换电脑/手机接入：同样需要 CA + Key；手机端可以用支持自定义 CA 的客户端，或者只在这台电脑用

---

## 6. 出问题找谁

1. 先按第 4 节自检，把**报错原文**和**发生时间**记下来
2. 发给管理员，管理员会按 `x-gateway-request-id` / 时间来查网关错误列表
3. 如果是“以前能用、现在突然不行”，先确认：配置有没有被其他工具（如 CC Switch）改回去
