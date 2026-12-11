# 把 WorkBuddy 接进 DeepSeek Harness（DSH）

> 用本地反向代理把腾讯 WorkBuddy 账号包装成 OpenAI 兼容接口，再作为自定义 provider 接进 DSH。
> 全程不需要 WorkBuddy 官方 API（它也没有），DSH 侧不需要打补丁、不需要改代码。
>
> 环境：Windows 11 + DSH Desktop（`~/.dsh/profiles/desktop`），网关 workbuddy-free v1.0.0。
> 其它平台只是二进制和路径不同，配置逻辑一致。

**TL;DR**

1. 跑起 workbuddy-free，`listen = 127.0.0.1:7863`，记下它生成的 `api_key`；
2. 打开 `http://127.0.0.1:7863/panel/` 登录 WorkBuddy 账号，`/status` 出现 `healthy: 1` 即成功；
3. 把 `api_key` 写进 `~/.dsh/.credentials.yaml` 的 `refs.WORKBUDDY_GATEWAY_API_KEY`；
4. 在 DSH 设置 → 模型里加一个「自定义模型 API」provider（`http://127.0.0.1:7863/v1` + 上面的密钥 + 模型列表）；
5. 选一个 WorkBuddy 模型发消息。

---

## 原理

```
DSH (llm-pi-ai)  ──OpenAI /chat/completions──▶  本地网关 wb2api :7863  ──▶  WorkBuddy 上游
      ▲                                              │
      └── 密钥引用 WORKBUDDY_GATEWAY_API_KEY ◀───────┘  网关自己的 api_key（不是 WorkBuddy 的密码）
```

三个要点：

1. WorkBuddy 只有客户端登录，没有模型 API；[workbuddy-free](https://github.com/Patrick-mufeng/workbuddy-free) 用 OAuth 设备授权拿到账号凭证，在网关侧完成 token 刷新、账号池调度，对客户端只暴露 `/v1/chat/completions`。
2. 网关的 `api_key` 是它自己签发的一把本地密钥，WorkBuddy 账号的凭据在 `auths/` 里，两者不要混。
3. DSH 侧走 pi-ai 的**手工声明路由**（`api: openai-completions`），模型必须显式列出来——手工路由不会继承任何内置目录。

---

## 步骤 1：部署网关

### 1.1 下载

从 [Releases](https://github.com/Patrick-mufeng/workbuddy-free/releases) 取 `workbuddy-free_<ver>_windows_amd64.zip`。

> 国内直连 `objects.githubusercontent.com` 经常超时，可以用 `https://ghfast.top/<原始 GitHub URL>` 之类的镜像前缀下载。

解压到一个固定目录，例如 `C:\Users\<你>\Documents\workbuddy-gateway`。

### 1.2 配置 `config.json`

以 `config.example.json` 为模板，至少改三处：

| 字段 | 建议值 | 说明 |
|---|---|---|
| `listen` | `127.0.0.1:7863` | **只绑回环**，不要 `:7863`（那会监听所有网卡） |
| `api_key` | `sk-wb-` + 随机串 | 网关给 DSH 用的本地密钥，别用示例里的 `test_key` |
| `auth_dir` / `state_file` | `./auths` / `./data/state.json` | 相对网关工作目录 |

其余可保持默认；`prompt.mode` 默认 `passthrough` 即可。

> **坑：Windows PowerShell 写文件会带 BOM。**
> `Set-Content -Encoding UTF8` 在 Windows PowerShell 5.1 下产生 UTF-8 **BOM**，Go 的 `encoding/json` 会直接报
> `load config: parse config: invalid character '\ufeff' looking for beginning of value` 并退出。
> 用无 BOM 写法：
>
> ```powershell
> $json = $cfg | ConvertTo-Json -Depth 10
> [System.IO.File]::WriteAllText("$dir\config.json", $json, (New-Object System.Text.UTF8Encoding($false)))
> ```

### 1.3 后台启动 + 开机自启

```bat
@echo off
setlocal
set "GATEWAY_DIR=C:\path\to\workbuddy-gateway"
powershell -NoProfile -ExecutionPolicy Bypass -Command "$c = New-Object Net.Sockets.TcpClient; try { $c.Connect('127.0.0.1', 7863); $c.Close(); exit 0 } catch { Start-Process -FilePath '%GATEWAY_DIR%\wb2api.exe' -ArgumentList '-config','config.json' -WorkingDirectory '%GATEWAY_DIR%' -WindowStyle Hidden }"
endlocal
```

把 `start-gateway.bat` 的快捷方式丢进 `shell:startup` 即可开机自启；脚本里先探测端口，避免重复启动抢占端口。

### 1.4 验证网关活着

```powershell
Invoke-WebRequest http://127.0.0.1:7863/healthz
# 503 = 服务在跑但账号池为空（正常，还没登录）

$k = (Get-Content .\config.json -Raw | ConvertFrom-Json).api_key
Invoke-WebRequest http://127.0.0.1:7863/v1/models -Headers @{ Authorization = "Bearer $k" }
```

`/v1/models` 能返回 `cn:*` / `global:*` 模型列表就说明网关层 OK。

### 1.5 登录 WorkBuddy 账号

浏览器打开 `http://127.0.0.1:7863/panel/`，粘贴 `config.json` 里的 `api_key`，点「添加账号」，按提示完成设备授权（国内账号选 CN）。

```powershell
$k = (Get-Content .\config.json -Raw | ConvertFrom-Json).api_key
Invoke-WebRequest http://127.0.0.1:7863/status -Headers @{ Authorization = "Bearer $k" } |
  Select-Object -ExpandProperty Content
```

`/status` 里能看到 `"healthy": 1`、`credits`（积分）就表示账号已入池。
`/panel/api/models` 可以看当前在架模型及其积分倍率、上下文、最大输出——**这是唯一权威的模型能力来源**，静态表会过时。

---

## 步骤 2：把网关密钥存进 DSH 凭据

DSH 不会把密钥写进配置文件，而是存进 `~/.dsh/.credentials.yaml` 的 `refs:` 段，配置里只引用名字：

```yaml
version: 1
refs:
  WORKBUDDY_GATEWAY_API_KEY: sk-wb-你的网关密钥
records:
  # ……原有内容保持不变……
```

要点：

- 文件被 DSH 监听，**改完自动生效**，不用重启；
- 也可以在 **设置 → 模型 → WorkBuddy → API Key** 里粘贴，效果相同（界面写入的就是这个文件）；
- 这行密钥是网关的 `api_key`，**不是** WorkBuddy 的登录密码。

---

## 步骤 3：在 DSH 里声明 provider

### 3.1 界面方式（推荐给大多数人）

**设置 → 模型 → 添加模型提供方 → 自定义模型 API**：

| 配置项 | 值 |
|---|---|
| Provider ID | `workbuddy` |
| 显示名称 | WorkBuddy |
| 基础 URL | `http://127.0.0.1:7863/v1` |
| API 协议 | OpenAI Chat Completions |
| API 密钥 | 上一步那把网关密钥 |
| 模型 | 见下表 |

### 3.2 配置文件方式（可版本管理）

编辑 `~/.dsh/profiles/desktop/cordis.patch.yml`（DSH Desktop 用 `desktop`；命令行 `dsh web` 用 `web`）：

```yaml
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      workbuddy:
        displayName: WorkBuddy
        apiKeyEnv: WORKBUDDY_GATEWAY_API_KEY
        api: openai-completions
        baseURL: http://127.0.0.1:7863/v1
        defaultInput: [text, image]
        models:
          - id: cn:deepseek-v4-pro
            name: DeepSeek V4 Pro (WorkBuddy)
            contextWindow: 1000000
            maxTokens: 32768
            input: [text, image]
          - id: cn:deepseek-v4.1-flash
            name: DeepSeek V4.1 Flash (WorkBuddy)
            contextWindow: 1000000
            maxTokens: 32768
            input: [text, image]
          - id: cn:glm-5.3
            name: GLM 5.3 (WorkBuddy)
            contextWindow: 1000000
            maxTokens: 32768
            input: [text, image]
          - id: cn:kimi-k3-1
            name: Kimi K3.1 (WorkBuddy)
            contextWindow: 1000000
            maxTokens: 32768
            input: [text, image]
          - id: cn:minimax-m3.1-flash
            name: MiniMax M3.1 Flash (WorkBuddy)
            contextWindow: 1000000
            maxTokens: 32768
            input: [text, image]
          - id: cn:hy4std
            name: Hunyuan 4 (WorkBuddy)
            contextWindow: 960000
            maxTokens: 32768
            input: [text, image]
```

说明：

- `id` 是网关的模型名，`name` 是 DSH 模型选择器里显示的文字；
- **`cn:` 前缀不是装饰**：网关用它区分国内/国际账号池，去掉或写错会路由不到；
- 手工声明的路由**必须写 `models`**（不写就一个模型都不会出现在选择器里）。`contextWindow` / `maxTokens` 可以省略，默认 262,144 / 32,768，但强烈建议按实际能力显式写出来——默认窗口对 1M 上下文的模型是浪费，对 128k 的模型又可能误判溢出；
- **要支持粘贴图片，必须写 `input: [text, image]`**（或 provider 级 `defaultInput`）。pi-ai 对手工声明的模型缺省只认文本，不声明就会在附件阶段被拒，界面上表现为"上传图片按钮不可用/发送不了图"；
- 改完 `cordis.patch.yml` 后 DSH 会热重载（`dsh-hmr` 监听该文件），不需要重启应用。

---

## 步骤 4：验证链路

先在 DSH 之外确认网关真的能出话：

```powershell
$k = (Get-Content C:\path\to\workbuddy-gateway\config.json -Raw | ConvertFrom-Json).api_key
$body = @{
  model    = 'cn:deepseek-v4.1-flash'
  messages = @(@{ role = 'user'; content = 'ping' })
  max_tokens = 8
  stream   = $false
} | ConvertTo-Json -Depth 5

Invoke-WebRequest http://127.0.0.1:7863/v1/chat/completions -Method POST `
  -Headers @{ Authorization = "Bearer $k"; 'Content-Type' = 'application/json' } `
  -Body $body -UseBasicParsing
```

返回 `choices[0]` 就说明 WorkBuddy 账号、网关、OpenAI 兼容层全通。
然后回到 DSH，在模型选择器里选「WorkBuddy → …」发一条消息即可。

---

## 模型与上下文窗口

| 项 | 取值 | 依据 |
|---|---|---|
| 上下文窗口 | `cn:*` 多数 `1,000,000`；混元 4 系列 `960,000` | 网关 `/v1/models` 的 `context_length` |
| 输出上限 | **建议 32768** | 上游标称可达 393,216，但 DSH 会把它当"预留输出"占用窗口预算 |
| 模型名来源 | `/v1/models` 为准 | 网关静态表会随上游更新，`/panel/api/models` 给实时能力 |

**为什么 `maxTokens` 不按上游最大值填**：pi-ai 发请求前会做一次本地预算检查

```
prompt tokens + maxTokens > contextWindow  →  直接报 context overflow，请求根本不发出
```

把 `maxTokens` 填成 393,216、`contextWindow` 填成 131,072，会话稍长就会自己把自己顶爆。

---

## 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 网关启动即退出，日志 `invalid character '\ufeff'` | `config.json` 带 UTF-8 BOM | 无 BOM 重写 |
| `/healthz` 503 | 服务正常但账号池为空 | 去面板登录 WorkBuddy |
| DSH 报 `MISSING_CREDENTIAL` | `apiKeyEnv` 引用的名字在 `.credentials.yaml` 里不存在 | 补 `refs:` 条目或界面重填 |
| DSH 报 `API 密钥无效` / 401 | Key 与端点不配套（例如把别家按量付费 Key 填到 Token Plan 端点） | 确认 `baseURL` 与这把 Key 属于同一家、同一计费体系 |
| `pi-ai detected context overflow` | `contextWindow` 声明得比实际会话小，或 `maxTokens` 预留过大 | 按上文表格改大窗口、调小 `maxTokens` |
| 模型能列表但调用 404 / `Model not exist` | 模型 id 写错，或该模型已下架 | 以 `/v1/models` + `/panel/api/models` 为准 |
| 切换模型后报 401，但 DeepSeek 模型正常 | 只有新增 provider 的密钥没生效 | 检查 `refs:` 名字拼写；改完无需重启 |
| 面板打不开 | 网关没启动 / 端口被占 | 查 `Get-NetTCPConnection -LocalPort 7863` |
| 模型选择器里看不到 WorkBuddy | 配置未热加载，或 YAML 写错导致整段被拒 | 刷新页面；检查 `cordis.patch.yml` 缩进 |
| 发不了图片 / 上传按钮灰掉 | 模型条目没声明 `input: [text, image]`，pi-ai 缺省只认文本 | 补 `input`（或 provider 级 `defaultInput`）；以 `/panel/api/models` 的 `supports_images` 判断该模型是否真支持 |

---

## 合规与风险（务必读）

- 这是**非官方**网关，用你的 WorkBuddy 账号作为上游，违反服务条款可能导致**限流、封号、订阅中止**，风险自负。
- 仅限本人授权的账号、本机或私有环境自用；**不要**把 7863 端口或 DSH Web GUI 暴露到公网，网关和 DSH 的模型路由都没有对外鉴权。
- 网关 `auths/` 目录里是账号凭据，`config.json` 里是网关密钥，都不要提交到 Git。
- 上游模型、积分倍率、上下文长度随时会变，`/panel/api/models` 才是实时口径。

---

## 附录：顺手做一个用量面板（可选）

如果想像我们一样在 DSH 侧边栏看到「DeepSeek 余额 / WorkBuddy 积分 / 按天按月按模型用量」，可以写一个只读的小插件：

- Host 半：`GET /summary`，聚合
  - 本机 `~/.dsh/sessions/**/session.v*.jsonl.zstd` 里每条 `assistant/message` 的 `data.usage`（多帧 zstd，按 `0x28B52FFD` 切帧解压，按 `turn+step` 去重）；
  - WorkBuddy：网关 `/status` 汇总账号池 `credits`；
  - DeepSeek：平台 `get_user_summary`（用 DSH 已存 grant）。
- 浏览器半：`sidebar.footer.action` 注册一个入口，点开右侧栏 Browser 标签指向 `http://127.0.0.1:7864/`（Host 半另起一个只绑回环的小 HTTP 服务，避免依赖 GUI 端口）。

踩过的坑：桌面版渲染进程的 origin 是 `dsh-app://app`，`window.location` 拿不到 http 地址，所以**不要**用当前页面 origin 拼面板地址，也不要写死 GUI 端口（GUI 每次重启端口会变）——让 Host 自己起固定端口最稳。
