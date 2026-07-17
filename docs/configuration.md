# Configuration

# 配置

Config file: `~/.nanobot/config.json`

配置文件：`~/.nanobot/config.json`

This is the full reference. If this is your first install, start with [`quick-start.md`](./quick-start.md). If you are trying to choose a model or fix provider/model matching, use [`providers.md`](./providers.md) first and come back here for exact fields and advanced options.

这是完整参考。如果您是首次安装，请从 [`quick-start.md`](./quick-start.md) 开始。如果您想选择模型或修复提供者/模型匹配问题，请先使用 [`providers.md`](./providers.md)，然后再回到此处查看具体字段和高级选项。

For normal local use, prefer the WebUI before editing JSON: **Settings → Models** manages model choices and provider credentials, **Settings → Channels** guides chat-platform setup, other Settings pages cover built-in capabilities, and **Apps** manages CLI App and MCP integrations. Edit `config.json` directly when you need an advanced field, automate deployment, or intentionally manage configuration as code.

对于正常的本地使用，建议在编辑 JSON 之前先使用 WebUI：**Settings → Models** 管理模型选择和提供者凭据，**Settings → Channels** 指导聊天平台设置，其他设置页面涵盖内置功能，而 **Apps** 管理 CLI App 和 MCP 集成。只有当您需要高级字段、自动化部署或有意将配置作为代码管理时，才直接编辑 `config.json`。

The JSON examples below are usually partial snippets to merge into your existing config, not full replacement files. For the mental model behind config, workspace, gateway, channels, sessions, tools, and memory, see [`concepts.md`](./concepts.md).

下方的 JSON 示例通常是可合并到您现有配置中的部分片段，而非完整替换文件。有关配置、工作区、网关、频道、会话、工具和记忆背后的思维模型，请参阅 [`concepts.md`](./concepts.md)。

The generated `config.json` uses camelCase keys such as `apiKey` and `intervalS`. snake_case keys are also accepted for compatibility, but the docs prefer camelCase because that is what nanobot writes back to disk.

生成的 `config.json` 使用 camelCase 键，例如 `apiKey` 和 `intervalS`。虽然也接受 snake_case 键以保持兼容性，但文档更倾向于 camelCase，因为那是 nanobot 写回磁盘的内容。

For setup and runtime failures, follow the diagnosis order in [`troubleshooting.md`](./troubleshooting.md) before changing multiple config areas at once.

如果遇到设置和运行时故障，请在同时更改多个配置区域之前，遵循 [`troubleshooting.md`](./troubleshooting.md) 中的诊断顺序。

> [!NOTE]
> If your config file is older than the current schema, run `nanobot onboard --refresh`. nanobot adds missing default fields while preserving your existing values.

> [!NOTE]
> 如果您的配置文件早于当前模式，请运行 `nanobot onboard --refresh`。nanobot 会在保留现有值的同时添加缺失的默认字段。

## Configuration Guides

## 配置指南

This page is the complete configuration reference. For task-oriented setup, use
the focused guides first and come back here for exact fields and defaults.

此页面是完整的配置参考。如需面向任务的设置，请先使用相应的专注指南，然后回到此处查看具体字段和默认值。

| Task | Guide |
|---|---|
| Add MCP tools | [`guides/configure-mcp-tools.md`](./guides/configure-mcp-tools.md) |
| Enable web search and web fetch | [`guides/configure-web-search.md`](./guides/configure-web-search.md) |
| Configure model fallback | [`guides/configure-model-fallback.md`](./guides/configure-model-fallback.md) |
| Add an OpenAI-compatible provider | [`guides/configure-openai-compatible-provider.md`](./guides/configure-openai-compatible-provider.md) |
| Add Langfuse observability | [`guides/configure-langfuse-observability.md`](./guides/configure-langfuse-observability.md) |
| Secure a local AI agent | [`guides/secure-local-ai-agent.md`](./guides/secure-local-ai-agent.md) |
| Deploy the gateway | [`guides/deploy-nanobot-gateway.md`](./guides/deploy-nanobot-gateway.md) |

| 任务 | 指南 |
|---|---|
| 添加 MCP 工具 | [`guides/configure-mcp-tools.md`](./guides/configure-mcp-tools.md) |
| 启用网络搜索和网络抓取 | [`guides/configure-web-search.md`](./guides/configure-web-search.md) |
| 配置模型回退 | [`guides/configure-model-fallback.md`](./guides/configure-model-fallback.md) |
| 添加 OpenAI 兼容提供者 | [`guides/configure-openai-compatible-provider.md`](./guides/configure-openai-compatible-provider.md) |
| 添加 Langfuse 可观测性 | [`guides/configure-langfuse-observability.md`](./guides/configure-langfuse-observability.md) |
| 保护本地 AI 代理 | [`guides/secure-local-ai-agent.md`](./guides/secure-local-ai-agent.md) |
| 部署网关 | [`guides/deploy-nanobot-gateway.md`](./guides/deploy-nanobot-gateway.md) |

## Quick Jump

## 快速跳转

| Need | Section |
|---|---|
| Keep secrets out of `config.json` | [Environment Variables for Secrets](#environment-variables-for-secrets) |
| Tune process-level behavior with env vars | [Runtime Environment Variables](#runtime-environment-variables) |
| Trace model calls | [Langfuse Observability](#langfuse-observability) |
| Configure credentials and endpoints | [Providers](#providers) |
| Name and switch model choices | [Model Presets](#model-presets) |
| Add fallback chains | [Model Fallbacks](#model-fallbacks) |
| Configure voice transcription | [Transcription Settings](#transcription-settings) |
| Tune channel defaults | [Channel Settings](#channel-settings) |
| Configure web search and fetch | [Web Tools](#web-tools) |
| Enable image generation | [Image Generation](#image-generation) |
| Add MCP servers | [MCP](#mcp-model-context-protocol) |
| Review shell, workspace, and SSRF controls | [Security](#security) |
| Control access and pairing | [Pairing](#pairing) |
| Tune gateway jobs, sessions, and tools | [Gateway Heartbeat](#gateway-heartbeat), [Auto Compact](#auto-compact), [Unified Session](#unified-session), [Tool Hint Max Length](#tool-hint-max-length) |

| 需求 | 章节 |
|---|---|
| 将密钥排除在 `config.json` 之外 | [环境变量用于密钥](#环境变量用于密钥) |
| 使用环境变量调整进程级行为 | [运行时环境变量](#运行时环境变量) |
| 追踪模型调用 | [Langfuse 可观测性](#langfuse-可观测性) |
| 配置凭据和端点 | [提供者](#提供者) |
| 命名和切换模型选择 | [模型预设](#模型预设) |
| 添加回退链 | [模型回退](#模型回退) |
| 配置语音转录 | [转录设置](#转录设置) |
| 调整频道默认值 | [频道设置](#频道设置) |
| 配置网络搜索和抓取 | [网络工具](#网络工具) |
| 启用图像生成 | [图像生成](#图像生成) |
| 添加 MCP 服务器 | [MCP](#mcp-模型上下文协议) |
| 审查 shell、工作区和 SSRF 控制 | [安全性](#安全性) |
| 控制访问和配对 | [配对](#配对) |
| 调整网关任务、会话和工具 | [网关节拍](#网关节拍)、[自动压缩](#自动压缩)、[统一会话](#统一会话)、[工具提示最大长度](#工具提示最大长度) |

## Where a Setting Lives

## 设置位于何处

If the WebUI does not expose the option you need, start from the task below. Most advanced changes touch one config section and one verification command.

如果 WebUI 没有提供您需要的选项，请从下方的任务开始。大多数高级更改涉及一个配置区域和一个验证命令。

| Task | First keys to check | Verify with | Deep dive |
|---|---|---|---|
| Make the first model reply work | `providers.<name>.apiKey`, optional `providers.<name>.apiBase`, `modelPresets.<preset>`, `agents.defaults.modelPreset` | `nanobot status`, then `nanobot agent -m "Hello!"` | [Providers](#providers), [Model Presets](#model-presets) |
| Add fallback models | `modelPresets.<fallback>`, `agents.defaults.fallbackModels` | `nanobot status`, then a normal agent run | [Model Fallbacks](#model-fallbacks) |
| Keep secrets out of the config file | `${ENV_VAR}` placeholders inside any string value | Start nanobot from the same environment that sets the variable | [Environment Variables for Secrets](#environment-variables-for-secrets) |
| Open the bundled WebUI | `channels.websocket.enabled`, optional `channels.websocket.port`, `channels.websocket.tokenIssueSecret` | `nanobot webui` | [Channel Settings](#channel-settings), [WebSocket docs](./websocket.md) |
| Connect one chat app | `channels.<channel>.enabled`, channel credentials, optional pairing or `channels.<channel>.allowFrom` | `nanobot channels status`, then `nanobot gateway --verbose` | [Channel Settings](#channel-settings), [Chat Apps](./chat-apps.md) |
| Enable voice transcription | `transcription.enabled`, `transcription.provider`, matching `providers.<name>.apiKey` | Send or upload a short voice message through a configured surface | [Transcription Settings](#transcription-settings) |
| Enable web search or fetch | `tools.web.search.*`, `tools.web.fetch.*`, optional `tools.ssrfWhitelist` | Ask a question that requires current web information, then inspect logs if needed | [Web Tools](#web-tools), [Security](#security) |
| Enable image generation | `tools.imageGeneration.enabled`, `tools.imageGeneration.provider`, `tools.imageGeneration.model`, matching provider credentials | Enable Image Generation in the WebUI and send one image request | [Image Generation](#image-generation) |
| Add external tools through MCP | `tools.mcpServers.<name>` | Start `nanobot gateway --verbose` and check startup/tool logs | [MCP](#mcp-model-context-protocol) |
| Tighten tool and network safety | `tools.restrictToWorkspace`, `tools.exec.sandbox`, `tools.ssrfWhitelist`, `channels.*.allowFrom` | Run the same workflow through the channel or CLI you plan to expose | [Security](#security), [Pairing](#pairing) |
| Tune request timeouts or process concurrency | `NANOBOT_LLM_TIMEOUT_S`, `NANOBOT_STREAM_IDLE_TIMEOUT_S`, `NANOBOT_MAX_CONCURRENT_REQUESTS` | Start nanobot from the same environment and inspect startup/runtime logs | [Runtime Environment Variables](#runtime-environment-variables) |
| Run multiple isolated bots | separate `--config` and `--workspace` paths, plus distinct `gateway.port` or channel ports when processes run together | Use the same explicit paths with `nanobot status`, `agent`, `webui`, `gateway`, and `serve` | [Multiple Instances](./multiple-instances.md), [CLI Reference](./cli-reference.md) |
| Observe model calls | `LANGFUSE_SECRET_KEY`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_BASE_URL` environment variables | Run one model call, then check the matching Langfuse project | [Langfuse Observability](#langfuse-observability) |

| 任务 | 首先检查的键 | 使用以下命令验证 | 深入阅读 |
|---|---|---|---|
| 让首个模型回复生效 | `providers.<name>.apiKey`，可选 `providers.<name>.apiBase`、`modelPresets.<preset>`、`agents.defaults.modelPreset` | `nanobot status`，然后 `nanobot agent -m "Hello!"` | [提供者](#提供者)、[模型预设](#模型预设) |
| 添加回退模型 | `modelPresets.<fallback>`、`agents.defaults.fallbackModels` | `nanobot status`，然后运行普通代理 | [模型回退](#模型回退) |
| 将密钥排除在配置文件之外 | 任何字符串值中的 `${ENV_VAR}` 占位符 | 从设置变量的相同环境启动 nanobot | [环境变量用于密钥](#环境变量用于密钥) |
| 打开捆绑的 WebUI | `channels.websocket.enabled`，可选 `channels.websocket.port`、`channels.websocket.tokenIssueSecret` | `nanobot webui` | [频道设置](#频道设置)、[WebSocket 文档](./websocket.md) |
| 连接一个聊天应用 | `channels.<channel>.enabled`、频道凭据，可选配对或 `channels.<channel>.allowFrom` | `nanobot channels status`，然后 `nanobot gateway --verbose` | [频道设置](#频道设置)、[聊天应用](./chat-apps.md) |
| 启用语音转录 | `transcription.enabled`、`transcription.provider`，匹配 `providers.<name>.apiKey` | 通过已配置的界面发送或上传一条短语音消息 | [转录设置](#转录设置) |
| 启用网络搜索或抓取 | `tools.web.search.*`、`tools.web.fetch.*`，可选 `tools.ssrfWhitelist` | 询问需要当前网络信息的问题，必要时检查日志 | [网络工具](#网络工具)、[安全性](#安全性) |
| 启用图像生成 | `tools.imageGeneration.enabled`、`tools.imageGeneration.provider`、`tools.imageGeneration.model`，匹配提供者凭据 | 在 WebUI 中启用图像生成并发送一张图像请求 | [图像生成](#图像生成) |
| 通过 MCP 添加外部工具 | `tools.mcpServers.<name>` | 启动 `nanobot gateway --verbose` 并检查启动/工具日志 | [MCP](#mcp-模型上下文协议) |
| 收紧工具和网络安全性 | `tools.restrictToWorkspace`、`tools.exec.sandbox`、`tools.ssrfWhitelist`、`channels.*.allowFrom` | 通过您计划暴露的频道或 CLI 运行相同工作流 | [安全性](#安全性)、[配对](#配对) |
| 调整请求超时或进程并发 | `NANOBOT_LLM_TIMEOUT_S`、`NANOBOT_STREAM_IDLE_TIMEOUT_S`、`NANOBOT_MAX_CONCURRENT_REQUESTS` | 从相同环境启动 nanobot 并检查启动/运行时日志 | [运行时环境变量](#运行时环境变量) |
| 运行多个隔离的机器人 | 独立的 `--config` 和 `--workspace` 路径，以及进程共同运行时使用不同的 `gateway.port` 或频道端口 | 使用相同的显式路径配合 `nanobot status`、`agent`、`webui`、`gateway` 和 `serve` | [多个实例](./multiple-instances.md)、[CLI 参考](./cli-reference.md) |
| 观察模型调用 | `LANGFUSE_SECRET_KEY`、`LANGFUSE_PUBLIC_KEY`、`LANGFUSE_BASE_URL` 环境变量 | 运行一次模型调用，然后检查相应的 Langfuse 项目 | [Langfuse 可观测性](#langfuse-可观测性) |

## Environment Variables for Secrets

## 环境变量用于密钥

Instead of storing secrets directly in `config.json`, you can use `${VAR_NAME}` references that are resolved from environment variables at startup:

您不需要直接在 `config.json` 中存储密钥，可以使用从环境变量解析的 `${VAR_NAME}` 引用：

```json
{
  "channels": {
    "telegram": { "token": "${TELEGRAM_TOKEN}" },
    "email": {
      "imapPassword": "${IMAP_PASSWORD}",
      "smtpPassword": "${SMTP_PASSWORD}"
    }
  },
  "providers": {
    "groq": { "apiKey": "${GROQ_API_KEY}" }
  }
}
```

Any string value in `config.json` can use `${VAR_NAME}`. Resolution runs once at startup, in memory only — resolved values are never written back to disk, so editing config through `nanobot onboard` or the WebUI preserves the placeholder.

`config.json` 中的任何字符串值都可以使用 `${VAR_NAME}`。解析在启动时运行一次，仅在内存中进行——解析后的值永远不会写回磁盘，因此通过 `nanobot onboard` 或 WebUI 编辑配置会保留占位符。

If a referenced variable is unset, nanobot fails fast at startup with `ValueError: Environment variable 'NAME' referenced in config is not set`.

如果引用的变量未设置，nanobot 会在启动时因 `ValueError: Environment variable 'NAME' referenced in config is not set` 而快速失败。

### More examples

### 更多示例

**MCP servers** — both stdio `env` and HTTP `headers`:

**MCP 服务器** — 同时适用于 stdio `env` 和 HTTP `headers`：

```json
{
  "tools": {
    "mcpServers": {
      "github": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}" }
      },
      "remote": {
        "url": "https://example.com/mcp/",
        "headers": { "Authorization": "Bearer ${REMOTE_MCP_TOKEN}" }
      }
    }
  }
}
```

**Web search providers:**

**网络搜索提供者：**

```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "brave",
        "apiKey": "${BRAVE_API_KEY}"
      }
    }
  }
}
```

### Loading variables at startup

### 在启动时加载变量

Pick whatever fits your deployment — nanobot only reads `os.environ` at startup, so any mechanism that populates the process environment works.

选择适合您部署的方式 —— nanobot 仅在启动时读取 `os.environ`，因此任何填充进程环境变量的机制均可工作。

**systemd** — use `EnvironmentFile=` in the service unit to load variables from a file that only the deploying user can read:

**systemd** — 使用 `EnvironmentFile=` 在服务单元中从仅部署用户可读的文件加载变量：

```ini
# /etc/systemd/system/nanobot.service (excerpt)
[Service]
EnvironmentFile=/home/youruser/nanobot_secrets.env
User=nanobot
ExecStart=...
```

```bash
# /home/youruser/nanobot_secrets.env (mode 600, owned by youruser)
TELEGRAM_TOKEN=your-token-here
IMAP_PASSWORD=your-password-here
```

**Docker** — pass an env file to the locally built image (one `KEY=VALUE` per line), or use `-e KEY=value`:

**Docker** — 向本地构建的镜像传递环境变量文件（每行一个 `KEY=VALUE`），或使用 `-e KEY=value`：

```bash
docker run --rm --env-file=./nanobot.env \
  -v ~/.nanobot:/home/nanobot/.nanobot \
  nanobot agent -m "Hello"
```

**direnv** — drop a `.envrc` in your working directory and run `direnv allow`:

**direnv** — 在工作目录中放置一个 `.envrc` 并运行 `direnv allow`：

```bash
# .envrc (auto-loaded by direnv)
export TELEGRAM_TOKEN=your-token-here
export ANTHROPIC_API_KEY=...
```

**Secret managers (1Password, Bitwarden, pass)** — wrap the process so secrets only exist as env vars for the lifetime of the run, never on disk:

**密钥管理器 (1Password, Bitwarden, pass)** — 包装进程，使密钥仅在运行期间作为环境变量存在，绝不出现在磁盘上：

```bash
# 1Password — references in .env.tpl look like `op://Vault/Item/field`
op run --env-file=.env.tpl -- nanobot agent

# pass (passwordstore.org)
ANTHROPIC_API_KEY="$(pass show api/anthropic)" nanobot agent

# Bitwarden
ANTHROPIC_API_KEY="$(bw get password api/anthropic)" nanobot agent
```

## Runtime Environment Variables

## 运行时环境变量

These variables are process-level switches. Set them in the same terminal, service unit, container, or supervisor that starts nanobot.

这些变量是进程级开关。在与启动 nanobot 相同的终端、服务单元、容器或 supervisior 中设置它们。

### Runtime controls

### 运行时控制

| Variable | Default | Description |
|----------|---------|-------------|
| `NANOBOT_MAX_CONCURRENT_REQUESTS` | `3` | Maximum concurrently running inbound agent requests. Must be an integer; set `0` or a negative value for unlimited. |
| `NANOBOT_LLM_TIMEOUT_S` | `300` | Wall-clock timeout, in seconds. Ordinary requests use this value; streaming requests use the greater of 300 seconds or twice this value. Set `0` to disable. Sustained-goal turns bypass this wall-clock cap. |
| `NANOBOT_STREAM_IDLE_TIMEOUT_S` | `90` | Streaming idle timeout, in seconds, used by streaming providers. Invalid or non-positive values are ignored; values above `3600` are clamped. |
| `NANOBOT_OPENAI_COMPAT_TIMEOUT_S` | `120` | HTTP request timeout, in seconds, for OpenAI-compatible providers. Invalid or non-positive values are ignored. |
| `NANOBOT_WORKSPACE_SANDBOX_ENFORCED` | unset | Marks that an external workspace sandbox is already enforced. Truthy values (`1`, `true`, `yes`, `on`, `enabled`) use `NANOBOT_WORKSPACE_SANDBOX_PROVIDER` as the label; any other non-false value is treated as the provider name. |
| `NANOBOT_WORKSPACE_SANDBOX_PROVIDER` | `unknown` | Display label for the external workspace sandbox when `NANOBOT_WORKSPACE_SANDBOX_ENFORCED` is truthy, for example `macos_app_sandbox` or `bwrap`. |
| `NANOBOT_SANDBOX_ENFORCED` | unset | Legacy compatibility alias for `NANOBOT_WORKSPACE_SANDBOX_ENFORCED`. |
| `NANOBOT_TMUX_SOCKET_DIR` | `${TMPDIR:-/tmp}/nanobot-tmux-sockets` | Socket directory used by the bundled `tmux` skill scripts. |

| 变量 | 默认值 | 描述 |
|----------|---------|-------------|
| `NANOBOT_MAX_CONCURRENT_REQUESTS` | `3` | 最大并发运行的内向代理请求数。必须为整数；设置为 `0` 或负值表示无限制。 |
| `NANOBOT_LLM_TIMEOUT_S` | `300` | 墙钟超时，以秒为单位。普通请求使用此值；流式请求使用 300 秒或该值两倍中的较大值。设置为 `0` 可禁用。持续目标回合绕过此墙钟上限。 |
| `NANOBOT_STREAM_IDLE_TIMEOUT_S` | `90` | 流式空闲超时，以秒为单位，由流式提供商使用。无效或非正值被忽略；值超过 `3600` 会被限制。 |
| `NANOBOT_OPENAI_COMPAT_TIMEOUT_S` | `120` | OpenAI 兼容提供商的 HTTP 请求超时，以秒为单位。无效或非正值被忽略。 |
| `NANOBOT_WORKSPACE_SANDBOX_ENFORCED` | 未设置 | 表示已强制执行外部工作区沙箱。真值 (`1`, `true`, `yes`, `on`, `enabled`) 使用 `NANOBOT_WORKSPACE_SANDBOX_PROVIDER` 作为标签；任何其他非假值将被视为提供程序名称。 |
| `NANOBOT_WORKSPACE_SANDBOX_PROVIDER` | `unknown` | 当 `NANOBOT_WORKSPACE_SANDBOX_ENFORCED` 为真值时外部工作区沙箱的显示标签，例如 `macos_app_sandbox` 或 `bwrap`。 |
| `NANOBOT_SANDBOX_ENFORCED` | 未设置 | `NANOBOT_WORKSPACE_SANDBOX_ENFORCED` 的遗留兼容别名。 |
| `NANOBOT_TMUX_SOCKET_DIR` | `${TMPDIR:-/tmp}/nanobot-tmux-sockets` | 捆绑的 `tmux` 技能脚本使用的套接字目录。 |

### Installer, build, and WebUI development

### 安装程序、构建和 WebUI 开发

| Variable | Default | Description |
|----------|---------|-------------|
| `NANOBOT_BIN_DIR` | `$HOME/.local/bin` | Installer launcher directory on macOS/Linux. |
| `NANOBOT_VENV` | `$HOME/.nanobot/venv` | Managed virtual environment path used by the installer fallback. |
| `NANOBOT_SKIP_WIZARD` | unset | Set to `1` to skip `nanobot onboard --wizard` after one-command install. |
| `NANOBOT_SKIP_WEBUI_BUILD` | unset | Set to `1` to skip bundling the WebUI during package builds. |
| `NANOBOT_FORCE_WEBUI_BUILD` | unset | Set to `1` to rebuild the bundled WebUI even when `nanobot/web/dist/index.html` already exists. |
| `NANOBOT_API_URL` | `http://127.0.0.1:8765` | Gateway target for the Vite WebUI dev server proxy. |

| 变量 | 默认值 | 描述 |
|----------|---------|-------------|
| `NANOBOT_BIN_DIR` | `$HOME/.local/bin` | macOS/Linux 上的安装程序启动器目录。 |
| `NANOBOT_VENV` | `$HOME/.nanobot/venv` | 安装程序后备使用的托管虚拟环境路径。 |
| `NANOBOT_SKIP_WIZARD` | 未设置 | 设置为 `1` 以在单命令安装后跳过 `nanobot onboard --wizard`。 |
| `NANOBOT_SKIP_WEBUI_BUILD` | 未设置 | 设置为 `1` 以在打包构建期间跳过捆绑 WebUI。 |
| `NANOBOT_FORCE_WEBUI_BUILD` | 未设置 | 设置为 `1` 以重新构建捆绑的 WebUI，即使 `nanobot/web/dist/index.html` 已存在。 |
| `NANOBOT_API_URL` | `http://127.0.0.1:8765` | Vite WebUI 开发服务器代理的目标网关。 |

Internal variables such as `NANOBOT_RESTART_*` and `NANOBOT_PATH_*` are set by nanobot itself and are not a supported user configuration surface.

由 nanobot 本身设置的内部变量，如 `NANOBOT_RESTART_*` 和 `NANOBOT_PATH_*`，不是支持的用户配置表面。

## Langfuse Observability

## Langfuse 可观测性

nanobot can trace OpenAI-compatible provider calls through Langfuse's OpenAI SDK wrapper. This is configured with environment variables, not `config.json`.

nanobot 可以通过 Langfuse 的 OpenAI SDK 包装器追踪 OpenAI 兼容提供商的调用。这通过环境变量配置，而不是 `config.json`。

Install the optional package in the same Python environment that runs nanobot:

在运行 nanobot 的同一 Python 环境中安装可选包：

```bash
nanobot plugins enable langfuse
```

Set Langfuse credentials before starting `nanobot agent`, `nanobot gateway`, or `nanobot serve`:

在启动 `nanobot agent`、`nanobot gateway` 或 `nanobot serve` 之前设置 Langfuse 凭据：

```bash
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_PUBLIC_KEY="pk-lf-..."
export LANGFUSE_BASE_URL="https://cloud.langfuse.com"
```

For PowerShell:

对于 PowerShell：

```powershell
$env:LANGFUSE_SECRET_KEY = "sk-lf-..."
$env:LANGFUSE_PUBLIC_KEY = "pk-lf-..."
$env:LANGFUSE_BASE_URL = "https://cloud.langfuse.com"
```

When `LANGFUSE_SECRET_KEY` is set and the `langfuse` package is installed, nanobot uses `langfuse.openai.AsyncOpenAI` for OpenAI-compatible providers so model requests are sent to Langfuse in the background. If the secret key is set but `langfuse` is missing, nanobot logs a warning and falls back to the regular OpenAI client.

当设置 `LANGFUSE_SECRET_KEY` 且安装了 `langfuse` 包时，nanobot 使用 `langfuse.openai.AsyncOpenAI` 进行 OpenAI 兼容提供商，以便在后台将模型请求发送到 Langfuse。如果设置了密钥但缺少 `langfuse`，nanobot 会记录警告并回退到常规 OpenAI 客户端。

Use the Langfuse region or self-hosted URL that matches your project. The [Langfuse OpenAI SDK docs](https://langfuse.com/integrations/model-providers/openai-py) use `LANGFUSE_BASE_URL` for cloud regions and self-hosted instances.

使用与您的项目匹配的 Langfuse 区域或自托管 URL。[Langfuse OpenAI SDK 文档](https://langfuse.com/integrations/model-providers/openai-py) 在云区域和自托管实例中使用 `LANGFUSE_BASE_URL`。

Tracing covers the providers that go through nanobot's OpenAI-compatible client path. Native providers that do not use that client may not produce Langfuse OpenAI-wrapper traces.

追踪涵盖通过 nanobot 的 OpenAI 兼容客户端路径的提供商。不使用该客户端的原生提供商可能不会产生 Langfuse OpenAI 包装器追踪。

## Providers

## 提供商

> [!TIP]
> - **Voice transcription**: Voice messages and WebUI microphone input use the shared top-level `transcription` settings. The default `transcription.provider` value is `"groq"`; set it to `"openai"` for OpenAI Whisper, `"openrouter"` for OpenRouter speech-to-text models, `"xiaomi_mimo"` for Xiaomi MiMo ASR, or `"assemblyai"` for AssemblyAI. API keys still live in the matching `providers.<provider>` config.
> - **MiniMax Coding Plan**: Exclusive discount links for the nanobot community: [Overseas](https://platform.minimax.io/subscribe/coding-plan?code=9txpdXw04g&source=link) · [Mainland China](https://platform.minimaxi.com/subscribe/token-plan?code=GILTJpMTqZ&source=link)
> - **MiniMax (Mainland China)**: If your API key is from MiniMax's mainland China platform (minimaxi.com), set `"apiBase": "https://api.minimaxi.com/v1"` in your minimax provider config.
> - **MiniMax thinking mode**: `providers.minimaxAnthropic` is the config block for `reasoningEffort` / thinking mode. MiniMax exposes that capability through its Anthropic-compatible endpoint, so nanobot keeps it as a separate provider instead of guessing MiniMax-specific thinking parameters on the generic OpenAI-compatible `minimax` endpoint. It uses the same `MINIMAX_API_KEY`. Default Anthropic-compatible base URL: `https://api.minimax.io/anthropic`; for mainland China use `https://api.minimaxi.com/anthropic`.
> - **Kimi Coding Plan**: Use `providers.kimiCoding` with `provider: "kimi_coding"` for Kimi's dedicated Anthropic Messages API endpoint. The endpoint requires a Claude-compatible `User-Agent`; nanobot sends `claude-code/0.1.0` by default, and you can override it with `extraHeaders.User-Agent` if your account requires a different value.
> - **VolcEngine / BytePlus Coding Plan**: Subscription endpoints are configured through dedicated providers `volcengineCodingPlan` or `byteplusCodingPlan`, separate from the pay-per-use `volcengine` / `byteplus` providers.
> - **OpenCode Zen / Go**: `providers.opencode` (canonical Zen), the legacy-compatible `providers.opencodeZen`, and `providers.opencodeGo` use the same `OPENCODE_API_KEY`, but route to different OpenCode gateways. These providers use OpenCode's OpenAI-compatible `chat/completions` endpoints; choose model IDs from that endpoint family.
> - **Zhipu Coding Plan**: If you're on Zhipu's coding plan, set `"apiBase": "https://open.bigmodel.cn/api/coding/paas/v4"` in your zhipu provider config.
> - **Alibaba Cloud BaiLian**: If you're using Alibaba Cloud BaiLian's OpenAI-compatible endpoint, set `"apiBase": "https://dashscope.aliyuncs.com/compatible-mode/v1"` in your dashscope provider config.
> - **StepFun Step Plan**: If you're on StepFun's Step Plan subscription, set `"apiBase": "https://api.stepfun.ai/step_plan/v1"` in your stepfun provider config. Supported models include `step-3.5-flash`, `step-3.5-flash-2603`, and `step-router-v1`.
> - **Step Fun (Mainland China)**: If your API key is from Step Fun's mainland China platform (stepfun.com), set `"apiBase": "https://api.stepfun.com/v1"` in your stepfun provider config.
> - **Xiaomi MiMo thinking mode**: MiMo models (e.g. `mimo-v2.5-pro`) default to enabled thinking. Use `agents.defaults.reasoningEffort: "none"` to disable it, or `"low"` / `"medium"` / `"high"` to keep it on. Omitting the field preserves the provider's per-model default.
> - **Xiaomi MiMo Token Plan**: If you're on MiMo's token plan, set `"apiBase": "https://token-plan-sgp.xiaomimimo.com/v1"` in your xiaomi_mimo provider config.
> - **Custom OpenAI-compatible providers**: Besides the built-in `custom` provider, any extra key under `providers` can define its own OpenAI-compatible endpoint. For example, `providers.companyProxy.apiBase` plus `modelPresets.primary.provider: "companyProxy"` creates a separate custom provider. Set `apiBase`; set `apiKey` only when the endpoint requires it. This named-custom path uses the OpenAI-compatible request format only. For Anthropic-compatible proxies, use `providers.anthropic.apiBase` with `provider: "anthropic"`.
> - **Provider-scoped proxy**: `providers.<name>.proxy` routes only that provider through an HTTP proxy. It is supported for OpenAI-compatible providers and `openai_codex`. Native provider backends such as `anthropic`, `bedrock`, `azure_openai`, and `github_copilot` reject `proxy`.

> [!TIP]
> - **语音转录**：语音消息和 WebUI 麦克风输入使用共享的顶级 `transcription` 设置。默认的 `transcription.provider` 值为 `"groq"`；将其设置为 `"openai"` 以使用 OpenAI Whisper，`"openrouter"` 以使用 OpenRouter 语音转文本模型，`"xiaomi_mimo"` 以使用 Xiaomi MiMo ASR，或 `"assemblyai"` 以使用 AssemblyAI。API 密钥仍位于匹配的 `providers.<provider>` 配置中。
> - **MiniMax 编码计划**：nanobot 社区的独家折扣链接：[海外](https://platform.minimax.io/subscribe/coding-plan?code=9txpdXw04g&source=link) · [中国大陆](https://platform.minimaxi.com/subscribe/token-plan?code=GILTJpMTqZ&source=link)
> - **MiniMax (中国大陆)**：如果您的 API 密钥来自 MiniMax 的大陆平台 (minimaxi.com)，请在您的 minimax 提供商配置中设置 `"apiBase": "https://api.minimaxi.com/v1"`。
> - **MiniMax 思考模式**：`providers.minimaxAnthropic` 是 `reasoningEffort` / 思考模式的配置块。MiniMax 通过其 Anthropic 兼容端点公开该功能，因此 nanobot 将其保留为单独的提供商，而不是猜测通用 OpenAI 兼容的 `minimax` 端点上的 MiniNet 特定思考参数。它使用相同的 `MINIMAX_API_KEY`。默认 Anthropic 兼容的基本 URL：`https://api.minimax.io/anthropic`；中国大陆使用 `https://api.minimaxi.com/anthropic`。
> - **Kimi 编码计划**：使用 `providers.kimiCoding` 并设置 `provider: "kimi_coding"` 以访问 Kimi 专用的 Anthropic Messages API 端点。该端点需要 Claude 兼容的 `User-Agent`；nanobot 默认发送 `claude-code/0.1.0`，您可以使用 `extraHeaders.User-Agent` 覆盖它，如果您的账户需要不同的值。
> - **VolcEngine / BytePlus 编码计划**：订阅端点通过专用的提供程序 `volcengineCodingPlan` 或 `byteplusCodingPlan` 进行配置，与按使用付费的 `volcengine` / `byteplus` 提供程序分开。
> - **OpenCode Zen / Go**：`providers.opencode`（规范 Zen）、遗留兼容的 `providers.opencodeZen` 和 `providers.opencodeGo` 使用相同的 `OPENCODE_API_KEY`，但路由到不同的 OpenCode 网关。这些提供程序使用 OpenCode 的 OpenAI 兼容 `chat/completions` 端点；从此端点系列中选择模型 ID。
> - **Zhipu 编码计划**：如果您在 Zhipu 的编码计划上，请在您的 zhipu 提供商配置中设置 `"apiBase": "https://open.bigmodel.cn/api/coding/paas/v4"`。
> - **阿里云百炼**：如果您使用的是阿里云百炼的 OpenAI 兼容端点，请在您的 dashscope 提供商配置中设置 `"apiBase": "https://dashscope.aliyuncs.com/compatible-mode/v1"`。
> - **StepFun 阶跃计划**：如果您在 StepFun 的 Step Plan 订阅上，请在您的 stepfun 提供商配置中设置 `"apiBase": "https://api.stepfun.ai/step_plan/v1"`。支持包括 `step-3.5-flash`、`step-3.5-flash-2603` 和 `step-router-v1` 在内的模型。
> - **Step Fun (中国大陆)**：如果您的 API 密钥来自 Step Fun 的大陆平台 (stepfun.com)，请在您的 stepfun 提供商配置中设置 `"apiBase": "https://api.stepfun.com/v1"`。
> - **Xiaomi MiMo 思考模式**：MiMo 模型（如 `mimo-v2.5-pro`）默认启用思考。使用 `agents.defaults.reasoningEffort: "none"` 禁用它，或使用 `"low"` / `"medium"` / `"high"` 保持启用。省略该字段将保留提供商的每模型默认值。
> - **Xiaomi MiMo 代币计划**：如果您在 MiMo 的代币计划上，请在您的 xiaomi_mimo 提供商配置中设置 `"apiBase": "https://token-plan-sgp.xiaomimimo.com/v1"`。
> - **自定义 OpenAI 兼容提供商**：除了内置的 `custom` 提供商外，`providers` 下的任何额外键都可以定义其自己的 OpenAI 兼容端点。例如，`providers.companyProxy.apiBase` 加上 `modelPresets.primary.provider: "companyProxy"` 创建一个单独的自定义提供程序。设置 `apiBase`；仅在端点需要时设置 `apiKey`。此命名自定义路径仅使用 OpenAI 兼容的请求格式。对于 Anthropic 兼容代理，使用 `providers.anthropic.apiBase` 并设置 `provider: "anthropic"`。
> - **提供商范围的代理**：`providers.<name>.proxy` 仅通过 HTTP 代理路由该提供程序。它支持 OpenAI 兼容提供程序和 `openai_codex`。原生提供程序后端（如 `anthropic`、`bedrock`、`azure_openai` 和 `github_copilot`）拒绝 `proxy`。

| Provider | Purpose | Get API Key |
|----------|---------|-------------|
| `custom` | Any OpenAI-compatible endpoint | — |
| `openrouter` | LLM gateway for hosted model families + Voice transcription (STT models) | [openrouter.ai](https://openrouter.ai) |
| `opencode` | LLM gateway (OpenCode Zen coding-agent models) | [opencode.ai/docs/zen](https://opencode.ai/docs/zen/) |
| `opencode_zen` | LLM gateway (legacy alias for OpenCode Zen) | [opencode.ai/docs/zen](https://opencode.ai/docs/zen/) |
| `opencode_go` | LLM gateway (OpenCode Go low-cost coding models) | [opencode.ai/docs/go](https://opencode.ai/docs/go/) |
| `huggingface` | LLM (Hugging Face Inference Providers) | [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) |
| `skywork` | LLM (Skywork / APIFree API gateway) | [apifree.ai](https://www.apifree.ai) |
| `volcengine` | LLM (VolcEngine, pay-per-use) | [Coding Plan](https://www.volcengine.com/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [volcengine.com](https://www.volcengine.com) |
| `volcengine_coding_plan` | LLM (VolcEngine Coding Plan subscription endpoint) | [volcengine.com](https://www.volcengine.com/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) |
| `byteplus` | LLM (VolcEngine international, pay-per-use) | [Coding Plan](https://www.byteplus.com/en/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [byteplus.com](https://www.byteplus.com) |
| `byteplus_coding_plan` | LLM (BytePlus Coding Plan subscription endpoint) | [byteplus.com](https://www.byteplus.com/en/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) |
| `anthropic` | LLM (Claude direct) | [console.anthropic.com](https://console.anthropic.com) |
| `azure_openai` | LLM (Azure OpenAI) | [portal.azure.com](https://portal.azure.com) |
| `bedrock` | LLM (AWS Bedrock Converse, Claude/Nova/Llama/etc.) | [aws.amazon.com/bedrock](https://aws.amazon.com/bedrock/) |
| `openai` | LLM + Voice transcription (Whisper) | [platform.openai.com](https://platform.openai.com) |
| `assemblyai` | Voice transcription only | [assemblyai.com](https://www.assemblyai.com/) |
| `deepseek` | LLM (DeepSeek direct) | [platform.deepseek.com](https://platform.deepseek.com) |
| `groq` | LLM + Voice transcription (Whisper, default) | [console.groq.com](https://console.groq.com) |
| `minimax` | LLM (MiniMax direct) | [platform.minimaxi.com](https://platform.minimaxi.com) |
| `minimax_anthropic` | LLM (MiniMax Anthropic-compatible endpoint, thinking mode) | [platform.minimaxi.com](https://platform.minimaxi.com) |
| `gemini` | LLM (Gemini direct) | [aistudio.google.com](https://aistudio.google.com) |
| `aihubmix` | LLM (API gateway, access to all models) | [aihubmix.com](https://aihubmix.com) |
| `siliconflow` | LLM (SiliconFlow/硅基流动) | [siliconflow.cn](https://siliconflow.cn) |
| `novita` | LLM (Novita AI OpenAI-compatible gateway) | [novita.ai](https://novita.ai) |
| `dashscope` | LLM (Qwen) | [dashscope.console.aliyun.com](https://dashscope.console.aliyun.com) |
| `moonshot` | LLM (Moonshot/Kimi) | [platform.kimi.com](https://platform.kimi.com?aff=nanobot) |
| `kimi_coding` | LLM (Kimi Coding Plan, Anthropic Messages API) | [platform.kimi.com](https://platform.kimi.com?aff=nanobot) |
| `zhipu` | LLM (Zhipu GLM) | [open.bigmodel.cn](https://open.bigmodel.cn) |
| `xiaomi_mimo` | LLM (MiMo) | [platform.xiaomimimo.com](https://platform.xiaomimimo.com) |
| `longcat` | LLM (LongCat) | [longcat.chat](https://longcat.chat/platform/docs/zh/) |
| `ant_ling` | LLM (Ant Ling / 蚂蚁百灵) | [developer.ant-ling.com](https://developer.ant-ling.com/en/docs/api-reference/openai/) |
| `ollama` | LLM (local, Ollama) | — |
| `lm_studio` | LLM (local, LM Studio) | — |
| `atomic_chat` | LLM (local, [Atomic Chat](https://atomic.chat/)) | — |
| `mistral` | LLM | [docs.mistral.ai](https://docs.mistral.ai/) |
| `stepfun` | LLM (Step Fun/阶跃星辰) + Voice transcription (ASR) | [platform.stepfun.com](https://platform.stepfun.com) |
| `ovms` | LLM (local, OpenVINO Model Server) | [docs.openvino.ai](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html) |
| `vllm` | LLM (local, any OpenAI-compatible server) | — |
| `nvidia` | LLM (NVIDIA NIM) | [build.nvidia.com](https://build.nvidia.com/) |
| `openai_codex` | LLM (Codex, OAuth) | `nanobot provider login openai-codex --set-main` |
| `github_copilot` | LLM (GitHub Copilot, OAuth) | `nanobot provider login github-copilot` |
| `qianfan` | LLM (Baidu Qianfan) | [cloud.baidu.com](https://cloud.baidu.com/doc/qianfan/s/Hmh4suq26) |

| 提供商 | 用途 | 获取 API 密钥 |
|----------|---------|-------------|
| `custom` | 任意 OpenAI 兼容端点 | — |
| `openrouter` | 托管模型家族 + 语音转录 (STT 模型) 的 LLM 网关 | [openrouter.ai](https://openrouter.ai) |
| `opencode` | LLM 网关 (OpenCode Zen 编码代理模型) | [opencode.ai/docs/zen](https://opencode.ai/docs/zen/) |
| `opencode_zen` | LLM 网关 (OpenCode Zen 的遗留别名) | [opencode.ai/docs/zen](https://opencode.ai/docs/zen/) |
| `opencode_go` | LLM 网关 (OpenCode Go 低成本编码模型) | [opencode.ai/docs/go](https://opencode.ai/docs/go/) |
| `huggingface` | LLM (Hugging Face Inference Providers) | [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) |
| `skywork` | LLM (Skywork / APIFree API 网关) | [apifree.ai](https://www.apifree.ai) |
| `volcengine` | LLM (VolcEngine，按使用付费) | [编码计划](https://www.volcengine.com/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [volcengine.com](https://www.volcengine.com) |
| `volcengine_coding_plan` | LLM (VolcEngine 编码计划订阅端点) | [volcengine.com](https://www.volcengine.com/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) |
| `byteplus` | LLM (VolcEngine 国际版，按使用付费) | [编码计划](https://www.byteplus.com/en/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [byteplus.com](https://www.byteplus.com) |
| `byteplus_coding_plan` | LLM (BytePlus 编码计划订阅端点) | [byteplus.com](https://www.byteplus.com/en/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) |
| `anthropic` | LLM (Claude 直连) | [console.anthropic.com](https://console.anthropic.com) |
| `azure_openai` | LLM (Azure OpenAI) | [portal.azure.com](https://portal.azure.com) |
| `bedrock` | LLM (AWS Bedrock Converse, Claude/Nova/Llama 等) | [aws.amazon.com/bedrock](https://aws.amazon.com/bedrock/) |
| `openai` | LLM + 语音转录 (Whisper) | [platform.openai.com](https://platform.openai.com) |
| `assemblyai` | 仅语音转录 | [assemblyai.com](https://www.assemblyai.com/) |
| `deepseek` | LLM (DeepSeek 直连) | [platform.deepseek.com](https://platform.deepseek.com) |
| `groq` | LLM + 语音转录 (Whisper，默认) | [console.groq.com](https://console.groq.com) |
| `minimax` | LLM (MiniMax 直连) | [platform.minimaxi.com](https://platform.minimaxi.com) |
| `minimax_anthropic` | LLM (MiniMax Anthropic 兼容端点，思考模式) | [platform.minimaxi.com](https://platform.minimaxi.com) |
| `gemini` | LLM (Gemini 直连) | [aistudio.google.com](https://aistudio.google.com) |
| `aihubmix` | LLM (API 网关，访问所有模型) | [aihubmix.com](https://aihubmix.com) |
| `siliconflow` | LLM (SiliconFlow/硅基流动) | [siliconflow.cn](https://siliconflow.cn) |
| `novita` | LLM (Novita AI OpenAI 兼容网关) | [novita.ai](https://novita.ai) |
| `dashscope` | LLM (Qwen) | [dashscope.console.aliyun.com](https://dashscope.console.aliyun.com) |
| `moonshot` | LLM (Moonshot/Kimi) | [platform.kimi.com](https://platform.kimi.com?aff=nanobot) |
| `kimi_coding` | LLM (Kimi 编码计划，Anthropic Messages API) | [platform.kimi.com](https://platform.kimi.com?aff=nanobot) |
| `zhipu` | LLM (Zhipu GLM) | [open.bigmodel.cn](https://open.bigmodel.cn) |
| `xiaomi_mimo` | LLM (MiMo) | [platform.xiaomimimo.com](https://platform.xiaomimimo.com) |
| `longcat` | LLM (LongCat) | [longcat.chat](https://longcat.chat/platform/docs/zh/) |
| `ant_ling` | LLM (Ant Ling / 蚂蚁百灵) | [developer.ant-ling.com](https://developer.ant-ling.com/en/docs/api-reference/openai/) |
| `ollama` | LLM (本地，Ollama) | — |
| `lm_studio` | LLM (本地，LM Studio) | — |
| `atomic_chat` | LLM (本地，[Atomic Chat](https://atomic.chat/)) | — |
| `mistral` | LLM | [docs.mistral.ai](https://docs.mistral.ai/) |
| `stepfun` | LLM (Step Fun/阶跃星辰) + 语音转录 (ASR) | [platform.stepfun.com](https://platform.stepfun.com) |
| `ovms` | LLM (本地，OpenVINO Model Server) | [docs.openvino.ai](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html) |
| `vllm` | LLM (本地，任意 OpenAI 兼容服务器) | — |
| `nvidia` | LLM (NVIDIA NIM) | [build.nvidia.com](https://build.nvidia.com/) |
| `openai_codex` | LLM (Codex, OAuth) | `nanobot provider login openai-codex --set-main` |
| `github_copilot` | LLM (GitHub Copilot, OAuth) | `nanobot provider login github-copilot` |
| `qianfan` | LLM (百度千帆) | [cloud.baidu.com](https://cloud.baidu.com/doc/qianfan/s/Hmh4suq26) |

<details>
<summary><b>OpenAI</b></summary>

<details>
<summary><b>OpenAI</b></summary>

By default, OpenAI uses `apiType: "auto"`: nanobot calls Chat Completions normally and routes GPT-5/o-series or explicit `reasoningEffort` requests through the Responses API when useful. You can force a specific API surface:

默认情况下，OpenAI 使用 `apiType: "auto"`：nanobot 正常调用 Chat Completions，并在有用时通过 Responses API 路由 GPT-5/o 系列或显式 `reasoningEffort` 请求。您可以强制使用特定的 API 表面：

```json
{
  "providers": {
    "openai": {
      "apiKey": "${OPENAI_API_KEY}",
      "apiType": "chat_completions"
    }
  }
}
```

Valid `apiType` values are exactly `auto`, `chat_completions`, and `responses`.

有效的 `apiType` 值正好是 `auto`、`chat_completions` 和 `responses`。

`extraBody` follows the selected OpenAI API surface. With Chat Completions, nanobot passes it through as the SDK `extra_body` value. With Responses, configure it in Responses API body shape; nanobot merges ordinary top-level fields into the Responses request body, appends `extraBody.tools` after generated function tools, and merges `extraBody.include` without duplicates:

`extraBody` 遵循所选的 OpenAI API 规范。对于 Chat Completions，nanobot 将其作为 SDK 的 `extra_body` 值透传。对于 Responses，请在 Responses API 的请求体形状中配置它；nanobot 将普通顶层字段合并到 Responses 的请求体中，在生成的函数工具后附加 `extraBody.tools`，并去重合并 `extraBody.include`：

```json
{
  "providers": {
    "openai": {
      "apiKey": "${OPENAI_API_KEY}",
      "apiType": "responses",
      "extraBody": {
        "tools": [{ "type": "web_search" }],
        "include": ["web_search_call.action.sources"]
      }
    }
  }
}
```

</details>

<details>
<summary><b>Azure OpenAI</b></summary>

<details>
<summary><b>Azure OpenAI</b></summary>

The `azure_openai` provider talks to your Azure OpenAI resource via the OpenAI **Responses API** (`/openai/v1/responses`). Model names map to **deployment names**, not OpenAI model IDs. Two authentication modes are supported.

`azure_openai` 提供者通过 OpenAI **Responses API**（`/openai/v1/responses`）与你的 Azure OpenAI 资源通信。模型名称映射到 **部署名称**，而非 OpenAI 模型 ID。支持两种身份验证模式。

**Mode 1: Static API key** (simplest)

**模式 1：静态 API 密钥**（最简单）

```json
{
  "providers": {
    "azure_openai": {
      "apiKey": "${AZURE_OPENAI_API_KEY}",
      "apiBase": "https://my-resource.openai.azure.com"
    }
  },
  "modelPresets": {
    "azure": {
      "provider": "azure_openai",
      "model": "my-gpt-5-deployment"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "azure"
    }
  }
}
```

**Mode 2: Microsoft Entra ID (Azure AD) via `DefaultAzureCredential`**

**模式 2：通过 `DefaultAzureCredential` 使用 Microsoft Entra ID（Azure AD）**

Omit `apiKey` (or leave it empty / unset). The provider falls back to [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) and acquires a bearer token scoped to `https://cognitiveservices.azure.com/.default` for every request. The Azure SDK's own MSAL-backed cache returns valid tokens without a network round-trip.

省略 `apiKey`（或将其留空/未设置）。提供者会回退到 [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) 并针对 `https://cognitiveservices.azure.com/.default` 范围获取每次请求的持有者令牌。Azure SDK 自身的 MSAL 缓存会在不进行网络往返的情况下返回有效令牌。

```json
{
  "providers": {
    "azure_openai": {
      "apiBase": "https://my-resource.openai.azure.com"
    }
  },
  "modelPresets": {
    "azure": {
      "provider": "azure_openai",
      "model": "my-gpt-5-deployment"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "azure"
    }
  }
}
```

Install the optional dependency:

安装可选依赖项：

```bash
nanobot plugins enable azure
```

`DefaultAzureCredential` walks this chain in order and uses the first identity that succeeds:

`DefaultAzureCredential` 按顺序遍历该链并使用第一个成功的身份：

1. **EnvironmentCredential** — reads `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, and one of `AZURE_CLIENT_SECRET` / `AZURE_CLIENT_CERTIFICATE_PATH` / `AZURE_USERNAME` + `AZURE_PASSWORD`.
2. **WorkloadIdentityCredential** — for AKS workload-identity / federated tokens (`AZURE_FEDERATED_TOKEN_FILE`).
3. **ManagedIdentityCredential** — for Azure VMs, App Service, Functions, Container Apps, etc.
4. **AzureCliCredential** — uses the token from `az login` on your dev machine.
5. **AzurePowerShellCredential** — uses the token from `Connect-AzAccount`.
6. **AzureDeveloperCliCredential** — uses the token from `azd auth login`.
7. **InteractiveBrowserCredential** *(disabled by default)*.

1. **EnvironmentCredential** — 读取 `AZURE_TENANT_ID`、`AZURE_CLIENT_ID` 和其中一个 `AZURE_CLIENT_SECRET` / `AZURE_CLIENT_CERTIFICATE_PATH` / `AZURE_USERNAME` + `AZURE_PASSWORD`。
2. **WorkloadIdentityCredential** — 用于 AKS 工作负载身份 / 联合令牌（`AZURE_FEDERATED_TOKEN_FILE`）。
3. **ManagedIdentityCredential** — 用于 Azure VM、App Service、Functions、Container Apps 等。
4. **AzureCliCredential** — 使用你在开发机器上 `az login` 的令牌。
5. **AzurePowerShellCredential** — 使用 `Connect-AzAccount` 的令牌。
6. **AzureDeveloperCliCredential** — 使用 `azd auth login` 的令牌。
7. **InteractiveBrowserCredential** *（默认禁用）*。

The identity that ends up signing the request **must be assigned the `Cognitive Services OpenAI User` RBAC role** (or higher) on the Azure OpenAI resource. Without that role you will see `401`/`403` errors at the first request.

最终签署请求的身份**必须在 Azure OpenAI 资源上被分配了 `Cognitive Services OpenAI User` RBAC 角色**（或更高）。如果没有该角色，你将在第一次请求时看到 `401`/`403` 错误。

> `apiBase` remains mandatory in both modes — it's your Azure resource endpoint and cannot be inferred. If neither `apiKey` is set nor `azure-identity` is installed, the provider raises a clear error pointing you at `nanobot plugins enable azure`.

> `apiBase` 在两种模式下仍然是必需的 —— 它是你的 Azure 资源端点，无法推断。如果既未设置 `apiKey` 也没安装 `azure-identity`，提供者会抛出清晰的错误，引导你运行 `nanobot plugins enable azure`。

</details>

<details>
<summary><b>Skywork / APIFree</b></summary>

<details>
<summary><b>Skywork / APIFree</b></summary>

Skywork uses APIFree's OpenAI-compatible Agent API endpoint. Configure the provider once, then use Skywork model IDs such as `skywork-ai/skyclaw-v1`.

Skywork 使用 APIFree 的 OpenAI 兼容 Agent API 端点。只需配置一次提供者，然后使用 Skywork 模型 ID，例如 `skywork-ai/skyclaw-v1`。

```json
{
  "providers": {
    "skywork": {
      "apiKey": "${SKYWORK_API_KEY}",
      "apiBase": "https://api.apifree.ai/agent/v1"
    }
  },
  "modelPresets": {
    "skywork": {
      "provider": "skywork",
      "model": "skywork-ai/skyclaw-v1",
      "maxTokens": 32768,
      "contextWindowTokens": 131072
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "skywork"
    }
  }
}
```

You can also reference `${APIFREE_API_KEY}` in `apiKey` if that is how your environment names the credential.

你还可以在 `apiKey` 中引用 `${APIFREE_API_KEY}`，如果那是你的环境对凭证的命名方式。

</details>

<details>
<summary><b>AWS Bedrock (Converse API)</b></summary>

<details>
<summary><b>AWS Bedrock（Converse API）</b></summary>

Bedrock uses the native `bedrock-runtime` Converse API, so it can call Bedrock model IDs such as Claude Opus 4.7, Claude Sonnet, Amazon Nova, Meta Llama, Mistral, Qwen, and other models that support Converse. It supports normal chat, streaming, tool calling, tool results, token usage, and Bedrock error metadata.

Bedrock 使用原生 `bedrock-runtime` Converse API，因此可以调用 Claude Opus 4.7、Claude Sonnet、Amazon Nova、Meta Llama、Mistral、Qwen 以及其他支持 Converse 的模型。它支持普通聊天、流式传输、工具调用、工具结果、令牌使用情况和 Bedrock 错误元数据。

This provider is for Bedrock's native Converse API, not Bedrock's OpenAI-compatible `/openai/v1` endpoint. For OpenAI-compatible Bedrock models, you can still use `custom` if you specifically want that API surface.

此提供者用于 Bedrock 的原生 Converse API，而非 Bedrock 的 OpenAI 兼容 `/openai/v1` 端点。对于 OpenAI 兼容的 Bedrock 模型，如果明确需要该 API 规范，你仍然可以使用 `custom`。

Install Bedrock support first:

首先安装 Bedrock 支持：

```bash
nanobot plugins enable bedrock
```

> [!NOTE]
> If you configured Bedrock before `boto3` became an optional dependency, run
> `nanobot plugins enable bedrock` after upgrading. Otherwise the provider will
> fail when it first tries to create a Bedrock client.

> [!NOTE]
> 如果你是在 `boto3` 成为可选依赖之前配置了 Bedrock，请在升级后运行
> `nanobot plugins enable bedrock`。否则提供者将在第一次尝试创建 Bedrock 客户端时
> 失败。

**1. Configure credentials**

**1. 配置凭证**

Use the normal AWS credential chain (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`, an AWS profile, or an IAM role). The IAM identity needs:

使用常规 AWS 凭证链（`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`、AWS 配置文件或 IAM 角色）。IAM 身份需要：

```json
{
  "Effect": "Allow",
  "Action": [
    "bedrock:InvokeModel",
    "bedrock:InvokeModelWithResponseStream"
  ],
  "Resource": "*"
}
```

You can also set `providers.bedrock.apiKey` to a Bedrock API key; nanobot exports it as `AWS_BEARER_TOKEN_BEDROCK` for the AWS SDK.

你还可以将 `providers.bedrock.apiKey` 设置为 Bedrock API 密钥；nanobot 会将其作为 `AWS_BEARER_TOKEN_BEDROCK` 导出供 AWS SDK 使用。

Credential options:

凭证选项：

- **AWS CLI/default profile**: leave `apiKey` and `profile` empty, then run `aws configure` or provide `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`.
- **Named AWS profile**: set `profile` to a profile from `~/.aws/config` or `~/.aws/credentials`.
- **IAM role**: on EC2/ECS/Lambda, leave `apiKey` and `profile` empty and attach a role with Bedrock permissions.
- **Bedrock API key**: set `apiKey` or `AWS_BEARER_TOKEN_BEDROCK`; `profile` can stay `null`.

- **AWS CLI/默认配置文件**：将 `apiKey` 和 `profile` 留空，然后运行 `aws configure` 或提供 `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`。
- **命名 AWS 配置文件**：将 `profile` 设置为来自 `~/.aws/config` 或 `~/.aws/credentials` 的配置文件。
- **IAM 角色**：在 EC2/ECS/Lambda 上，将 `apiKey` 和 `profile` 留空并附加具有 Bedrock 权限的角色。
- **Bedrock API 密钥**：设置 `apiKey` 或 `AWS_BEARER_TOKEN_BEDROCK`；`profile` 可以保持为 `null`。

**2. Minimal config**

**2. 最小配置**

For a non-Anthropic model such as Amazon Nova:

对于非 Anthropic 模型，例如 Amazon Nova：

```json
{
  "providers": {
    "bedrock": {
      "region": "us-east-1"
    }
  },
  "modelPresets": {
    "bedrockNova": {
      "provider": "bedrock",
      "model": "bedrock/amazon.nova-lite-v1:0",
      "reasoningEffort": null
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "bedrockNova"
    }
  }
}
```

With a Bedrock API key:

拥有 Bedrock API 密钥：

```json
{
  "providers": {
    "bedrock": {
      "region": "us-east-1",
      "apiKey": "${AWS_BEARER_TOKEN_BEDROCK}"
    }
  },
  "modelPresets": {
    "bedrockNova": {
      "provider": "bedrock",
      "model": "bedrock/amazon.nova-lite-v1:0",
      "reasoningEffort": null
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "bedrockNova"
    }
  }
}
```

With a named AWS profile:

拥有命名 AWS 配置文件：

```json
{
  "providers": {
    "bedrock": {
      "region": "us-east-1",
      "profile": "my-bedrock-profile"
    }
  },
  "modelPresets": {
    "bedrockNova": {
      "provider": "bedrock",
      "model": "bedrock/amazon.nova-lite-v1:0"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "bedrockNova"
    }
  }
}
```

**3. Claude Opus 4.7 example**

**3. Claude Opus 4.7 示例**

```json
{
  "providers": {
    "bedrock": {
      "region": "us-east-1"
    }
  },
  "modelPresets": {
    "bedrockClaude": {
      "provider": "bedrock",
      "model": "bedrock/global.anthropic.claude-opus-4-7",
      "reasoningEffort": "medium",
      "maxTokens": 8192
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "bedrockClaude"
    }
  }
}
```

For regional routing, use one of Bedrock's inference IDs, for example `bedrock/us.anthropic.claude-opus-4-7`, `bedrock/eu.anthropic.claude-opus-4-7`, or `bedrock/jp.anthropic.claude-opus-4-7`.

对于区域路由，请使用 Bedrock 的一个推理 ID，例如 `bedrock/us.anthropic.claude-opus-4-7`、`bedrock/eu.anthropic.claude-opus-4-7` 或 `bedrock/jp.anthropic.claude-opus-4-7`。

Claude Opus 4.7 does not accept `temperature`, `top_p`, or `top_k`; nanobot omits `temperature` automatically for this model. If `reasoningEffort` is set to `low`, `medium`, `high`, `max`, or `adaptive`, nanobot sends Bedrock's adaptive thinking parameter.

Claude Opus 4.7 不接受 `temperature`、`top_p` 或 `top_k`；nanobot 会自动为该模型省略 `temperature`。如果将 `reasoningEffort` 设置为 `low`、`medium`、`high`、`max` 或 `adaptive`，nanobot 会发送 Bedrock 的自适应思考参数。

Anthropic models on Bedrock can also require Anthropic use-case registration and are subject to Anthropic-supported country/region restrictions. If Claude fails with a `ValidationException` about unsupported countries or regions, try a non-Anthropic Bedrock model such as Amazon Nova to verify the provider setup.

Bedrock 上的 Anthropic 模型可能还需要 Anthropic 用例注册，并受 Anthropic 支持的国家/地区限制。如果 Claude 报错 `ValidationException` 并提及不支持的国家或地区，请尝试一个非 Anthropic 的 Bedrock 模型（如 Amazon Nova）以验证提供商设置。

**4. Model IDs**

**4. 模型 ID**

Use Bedrock model IDs or inference profile IDs with a `bedrock/` prefix in nanobot config. nanobot removes the prefix before calling AWS.

在 nanobot 配置中使用带 `bedrock/` 前缀的 Bedrock 模型 ID 或推理配置文件 ID。nanobot 在调用 AWS 之前会移除该前缀。

Examples:

示例：

- `bedrock/amazon.nova-micro-v1:0`
- `bedrock/amazon.nova-lite-v1:0`
- `bedrock/global.anthropic.claude-opus-4-7`
- `bedrock/us.anthropic.claude-opus-4-7`
- `bedrock/openai.gpt-oss-20b-1:0`
- `bedrock/meta.llama...`
- `bedrock/mistral...`

- `bedrock/amazon.nova-micro-v1:0`
- `bedrock/amazon.nova-lite-v1:0`
- `bedrock/global.anthropic.claude-opus-4-7`
- `bedrock/us.anthropic.claude-opus-4-7`
- `bedrock/openai.gpt-oss-20b-1:0`
- `bedrock/meta.llama...`
- `bedrock/mistral...`

Check the Bedrock console for the exact model ID and region availability. Some models require cross-region inference profile IDs such as `us.*`, `eu.*`, or `global.*`.

请查看 Bedrock 控制台以获取准确的模型 ID 和区域可用性。某些模型需要跨区域推理配置文件 ID，例如 `us.*`、`eu.*` 或 `global.*`。

**5. Advanced model fields**

**5. 高级模型字段**

Model-specific fields can be supplied with `extraBody`; nanobot merges it into Converse `additionalModelRequestFields`:

可以使用 `extraBody` 提供特定于模型的字段；nanobot 会将其合并到 Converse 的 `additionalModelRequestFields` 中：

```json
{
  "providers": {
    "bedrock": {
      "region": "us-east-1",
      "extraBody": {
        "thinking": {
          "type": "adaptive",
          "effort": "medium",
          "display": "summarized"
        }
      }
    }
  }
}
```

Use `apiBase` only for a custom Bedrock Runtime endpoint URL, such as a VPC endpoint or proxy. It is not needed for normal AWS regions.

仅将 `apiBase` 用于自定义 Bedrock Runtime 端点 URL，例如 VPC 端点或代理。普通 AWS 区域不需要使用它。

Current scope: nanobot passes `messages`, `system`, `inferenceConfig`, `toolConfig`, and `additionalModelRequestFields`. Bedrock Prompt Management, Guardrails, `serviceTier`, and other top-level Converse options are not first-class config fields yet.

当前范围：nanobot 传递 `messages`、`system`、`inferenceConfig`、`toolConfig` 和 `additionalModelRequestFields`。Bedrock Prompt Management、Guardrails、`serviceTier` 以及其他顶层 Converse 选项尚未成为第一类配置字段。

**6. Quick checks**

**6. 快速检查**

```bash
# For AWS credential-chain usage:
aws sts get-caller-identity

# For API-key usage:
export AWS_BEARER_TOKEN_BEDROCK="your-bedrock-api-key"
export AWS_REGION="us-east-1"
```

Then run:

然后运行：

```bash
nanobot agent -m "Reply with one short sentence."
```

</details>


<details>
<summary><b>OpenAI Codex (OAuth)</b></summary>

<details>
<summary><b>OpenAI Codex（OAuth）</b></summary>

Codex uses OAuth instead of API keys and requires a ChatGPT Plus or Pro account. Authenticate it and make the current flagship model the active agent model with one command:

Codex 使用 OAuth 而不是 API 密钥，并且需要 ChatGPT Plus 或 Pro 账户。对其进行身份验证，并用一条命令将当前的旗舰模型设置为活动代理模型：

```bash
nanobot provider login openai-codex --set-main
```

Then run:

然后运行：

```bash
nanobot agent -m "Hello!"
```

For proxy, remote/headless login, model-name, or config-key errors, see [`troubleshooting.md`](./troubleshooting.md#provider-and-model-problems).

对于代理、远程/无头登录、模型名称或配置键错误，请参阅 [`troubleshooting.md`](./troubleshooting.md#provider-and-model-problems)。

</details>


<details>
<summary><b>GitHub Copilot (OAuth)</b></summary>

<details>
<summary><b>GitHub Copilot（OAuth）</b></summary>

GitHub Copilot uses OAuth instead of API keys. Requires a [GitHub account with a plan](https://github.com/features/copilot/plans) configured. No `providers.github_copilot` block is needed in `config.json`; `nanobot provider login` stores the OAuth session outside config.

GitHub Copilot 使用 OAuth 而不是 API 密钥。需要配置拥有[计划](https://github.com/features/copilot/plans)的 [GitHub 账户](https://github.com/features/copilot/plans)。`config.json` 中不需要 `providers.github_copilot` 块；`nanobot provider login` 会将 OAuth 会话存储在配置之外。

For GitHub Enterprise / Copilot for Business, set the endpoint overrides you need before login:

对于 GitHub Enterprise / Copilot for Business，请在登录之前设置您需要的端点覆盖：
```bash
export NANOBOT_GITHUB_COPILOT_CLIENT_ID="your-enterprise-client-id"
export NANOBOT_GITHUB_DEVICE_CODE_URL="https://ghe.example/login/device/code"
export NANOBOT_GITHUB_ACCESS_TOKEN_URL="https://ghe.example/login/oauth/access_token"
export NANOBOT_GITHUB_USER_URL="https://api.ghe.example/user"
export NANOBOT_COPILOT_TOKEN_URL="https://api.ghe.example/copilot_internal/v2/token"
export NANOBOT_COPILOT_BASE_URL="https://copilot-api.ghe.example"
```

**1. Login:**

**1. 登录：**
```bash
nanobot provider login github-copilot
```

**2. Set model** (merge into `~/.nanobot/config.json`):

**2. 设置模型** (合并到 `~/.nanobot/config.json`)：
```json
{
  "modelPresets": {
    "copilot": {
      "provider": "github_copilot",
      "model": "github-copilot/gpt-4.1"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "copilot"
    }
  }
}
```

**3. Chat:**

**3. 聊天：**
```bash
nanobot agent -m "Hello!"

# Target a specific workspace/config locally
nanobot agent -c ~/.nanobot-telegram/config.json -m "Hello!"

# One-off workspace override on top of that config
nanobot agent -c ~/.nanobot-telegram/config.json -w /tmp/nanobot-telegram-test -m "Hello!"
```

> Docker users: use `docker run -it` for interactive OAuth login.

> Docker 用户：使用 `docker run -it` 进行交互式 OAuth 登录。

</details>

<details>
<summary><b>OpenCode Zen / Go</b></summary>

<details>
<summary><b>OpenCode Zen / Go</b></summary>

OpenCode Zen and OpenCode Go are available through nanobot's built-in
OpenAI-compatible provider flow. They share the `OPENCODE_API_KEY` environment
variable, but use separate provider keys and default base URLs:

OpenCode Zen 和 OpenCode Go 可通过 nanobot 的内置
OpenAI 兼容提供商流程使用。它们共享 `OPENCODE_API_KEY` 环境变量，但使用独立的提供商密钥和默认基本 URL：

| Provider | Default API base | Model prefix accepted by nanobot |
|----------|------------------|-----------------------------------|
| `opencode` | `https://opencode.ai/zen/v1` | `opencode/<model-id>` |
| `opencode_zen` | `https://opencode.ai/zen/v1` | `opencode/<model-id>` |
| `opencode_go` | `https://opencode.ai/zen/go/v1` | `opencode-go/<model-id>` |

| 提供商 | 默认 API 基础地址 | nanobot 接受的模型前缀 |
|----------|------------------|-----------------------------------|
| `opencode` | `https://opencode.ai/zen/v1` | `opencode/<model-id>` |
| `opencode_zen` | `https://opencode.ai/zen/v1` | `opencode/<model-id>` |
| `opencode_go` | `https://opencode.ai/zen/go/v1` | `opencode-go/<model-id>` |

OpenCode Zen:

OpenCode Zen:

OpenCode Zen：

```json
{
  "providers": {
    "opencode": {
      "apiKey": "${OPENCODE_API_KEY}"
    }
  },
  "modelPresets": {
    "opencodeZen": {
      "provider": "opencode",
      "model": "opencode/deepseek-v4-pro"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "opencodeZen"
    }
  }
}
```

`providers.opencodeZen` / `provider: "opencode_zen"` still work as compatibility aliases for existing configs.

`providers.opencodeZen` / `provider: "opencode_zen"` 仍然作为现有配置的兼容别名有效。

OpenCode Go:

OpenCode Go：

```json
{
  "providers": {
    "opencodeGo": {
      "apiKey": "${OPENCODE_API_KEY}"
    }
  },
  "modelPresets": {
    "opencodeGo": {
      "provider": "opencode_go",
      "model": "opencode-go/deepseek-v4-flash"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "opencodeGo"
    }
  }
}
```

OpenCode's own docs list models across `responses`, `messages`,
provider-specific model endpoints, and `chat/completions`. nanobot's OpenCode
providers use the OpenAI-compatible `chat/completions` path, so pick model IDs
from that endpoint family. The `opencode/...` and `opencode-go/...` prefixes are
accepted for config readability and stripped before sending the request.

OpenCode 的官方文档列出了跨 `responses`、`messages`、
提供商特定模型端点和 `chat/completions` 的模型。nanobot 的 OpenCode
提供商使用 OpenAI 兼容的 `chat/completions` 路径，因此从该端点系列中选择模型 ID。
`opencode/...` 和 `opencode-go/...` 前缀被接受用于配置的可读性，并在发送请求之前被剥离。

</details>

<details>
<summary><b>LongCat (OpenAI-compatible)</b></summary>

<details>
<summary><b>LongCat (OpenAI-compatible)</b></summary>

LongCat is available through nanobot's built-in OpenAI-compatible provider flow. The default API base already points to `https://api.longcat.chat/openai/v1`, so you usually only need to set `apiKey`.

LongCat 可通过 nanobot 的内置 OpenAI 兼容提供商流程使用。默认 API 基础地址已经指向 `https://api.longcat.chat/openai/v1`，因此您通常只需要设置 `apiKey`。

```json
{
  "providers": {
    "longcat": {
      "apiKey": "${LONGCAT_API_KEY}"
    }
  },
  "modelPresets": {
    "longcat": {
      "provider": "longcat",
      "model": "LongCat-2.0-Preview",
      "maxTokens": 8192,
      "contextWindowTokens": 1048576
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "longcat"
    }
  }
}
```

Current LongCat API docs list `LongCat-2.0-Preview` as the supported model. The older `LongCat-Flash-*` models were retired by LongCat on 2026-05-29.

当前 LongCat API 文档将 `LongCat-2.0-Preview` 列为支持的模型。旧的 `LongCat-Flash-*` 模型已于 2026-05-29 被 LongCat 下线。

</details>

<details>
<summary><b>Xiaomi MiMo</b></summary>

<details>
<summary><b>Xiaomi MiMo</b></summary>

Xiaomi MiMo models are automatically detected by the `xiaomi_mimo` provider when the model name contains `mimo`. The default API base is `https://api.xiaomimimo.com/v1`.

当模型名称包含 `mimo` 时，`xiaomi_mimo` 提供商会自动检测 Xiaomi MiMo 模型。默认 API 基础地址是 `https://api.xiaomimimo.com/v1`。

> **Token Plan**: If you're using MiMo's token plan, override `apiBase` with the dedicated endpoint:
>
> ```json
> {
>   "providers": {
>     "xiaomi_mimo": {
>       "apiKey": "${XIAOMIMIMO_API_KEY}",
>       "apiBase": "https://token-plan-sgp.xiaomimimo.com/v1"
>     }
>   },
>   "modelPresets": {
>     "mimo": {
>       "provider": "xiaomi_mimo",
>       "model": "xiaomi/mimo-v2.5-pro"
>     }
>   },
>   "agents": {
>     "defaults": {
>       "modelPreset": "mimo"
>     }
>   }
> }
> ```
>
> Use the model ID and API key from the MiMo token plan console, and check the MiMo platform for the latest supported model names.

> **Token 计划**：如果您使用 MiMo 的 token 计划，请使用专用端点覆盖 `apiBase`：
>
> ```json
> {
>   "providers": {
>     "xiaomi_mimo": {
>       "apiKey": "${XIAOMIMIMO_API_KEY}",
>       "apiBase": "https://token-plan-sgp.xiaomimimo.com/v1"
>     }
>   },
>   "modelPresets": {
>     "mimo": {
>       "provider": "xiaomi_mimo",
>       "model": "xiaomi/mimo-v2.5-pro"
>     }
>   },
>   "agents": {
>     "defaults": {
>       "modelPreset": "mimo"
>     }
>   }
> }
> ```
>
> 使用 MiMo token 计划控制台中的模型 ID 和 API 密钥，并在 MiMo 平台上检查最新的支持模型名称。

</details>

<details>
<summary><b>StepFun Step Plan (subscription)</b></summary>

<details>
<summary><b>StepFun Step Plan (订阅制)</b></summary>

Step Plan is StepFun's subscription-based service for high-frequency AI developers. If you're on a Step Plan subscription, override `apiBase` in the existing `stepfun` provider config to point to the dedicated Step Plan endpoint.

Step Plan 是 StepFun 面向高频 AI 开发者的订阅制服务。如果您使用的是 Step Plan 订阅，请覆盖现有 `stepfun` 提供商配置中的 `apiBase`，使其指向专用的 Step Plan 端点。

```json
{
  "providers": {
    "stepfun": {
      "apiKey": "${STEPFUN_API_KEY}",
      "apiBase": "https://api.stepfun.ai/step_plan/v1"
    }
  },
  "modelPresets": {
    "stepfun": {
      "provider": "stepfun",
      "model": "step-3.5-flash"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "stepfun"
    }
  }
}
```

Supported models include `step-3.5-flash`, `step-3.5-flash-2603`, and `step-router-v1`.

支持的模型包括 `step-3.5-flash`、`step-3.5-flash-2603` 和 `step-router-v1`。

</details>

<details>
<summary><b>Ant Ling (OpenAI-compatible)</b></summary>

<details>
<summary><b>Ant Ling (OpenAI-compatible)</b></summary>

Ant Ling is available through nanobot's built-in OpenAI-compatible provider flow. The default API base points to `https://api.ant-ling.com/v1`, so you usually only need to set `apiKey`.

Ant Ling 可通过 nanobot 的内置 OpenAI 兼容提供商流程使用。默认 API 基础地址指向 `https://api.ant-ling.com/v1`，因此您通常只需要设置 `apiKey`。

```json
{
  "providers": {
    "antLing": {
      "apiKey": "${ANT_LING_API_KEY}"
    }
  },
  "modelPresets": {
    "antLing": {
      "provider": "ant_ling",
      "model": "Ling-2.6-flash"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "antLing"
    }
  }
}
```

Official OpenAI-compatible model names include `Ling-2.6-1T`, `Ling-2.6-flash`, `Ling-2.5-1T`, `Ling-1T`, `Ring-2.5-1T`, and `Ring-1T`.

官方 OpenAI 兼容模型名称包括 `Ling-2.6-1T`、`Ling-2.6-flash`、`Ling-2.5-1T`、`Ling-1T`、`Ring-2.5-1T` 和 `Ring-1T`。

</details>

<details>
<summary><b>Custom Provider (Any OpenAI-compatible API)</b></summary>

<details>
<summary><b>自定义提供商 (任何 OpenAI 兼容 API)</b></summary>

Connects directly to any OpenAI-compatible endpoint — llama.cpp, Together AI, Fireworks, Azure OpenAI, or any self-hosted server. Model name is passed as-is.

直接连接到任何 OpenAI 兼容端点 — llama.cpp、Together AI、Fireworks、Azure OpenAI 或任何自托管服务器。模型名称按原样传递。

```json
{
  "providers": {
    "custom": {
      "apiKey": "your-api-key",
      "apiBase": "https://api.your-provider.com/v1"
    }
  },
  "modelPresets": {
    "custom": {
      "provider": "custom",
      "model": "your-model-name"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "custom"
    }
  }
}
```

> For local servers that don't require authentication, set `apiKey` to `null`.
>
> `custom` is the right choice for providers that expose an OpenAI-compatible **chat completions** API. It does **not** force third-party endpoints onto the OpenAI/Azure **Responses API**.
>
> If your proxy or gateway is specifically Responses-API-compatible, configure the `azure_openai` provider shape and point `apiBase` at that endpoint:
>
> ```json
> {
>   "providers": {
>     "azure_openai": {
>       "apiKey": "your-api-key",
>       "apiBase": "https://api.your-provider.com",
>       "defaultModel": "your-model-name"
>     }
>   },
>   "modelPresets": {
>     "responsesProxy": {
>       "provider": "azure_openai",
>       "model": "your-model-name"
>     }
>   },
>   "agents": {
>     "defaults": {
>       "modelPreset": "responsesProxy"
>     }
>   }
> }
> ```
>
> Anthropic-compatible endpoints are separate: use `providers.anthropic.apiBase` and set the preset provider to `anthropic`. Arbitrary custom provider names do not use the Anthropic Messages API format.
>
> In short: **chat-completions-compatible endpoint → `custom` or a named custom provider**; **Responses-compatible endpoint → `azure_openai`**; **Anthropic-compatible endpoint → `anthropic` with `apiBase`**.

> 对于无需认证的本地服务器，将 `apiKey` 设置为 `null`。
>
> 对于暴露 OpenAI 兼容 **聊天补全** API 的提供商，`custom` 是正确选择。它不会强制将第三方端点绑定到 OpenAI/Azure **响应 API** 上。
>
> 如果您的代理或网关专门兼容响应 API，请配置 `azure_openai` 提供商形状，并将 `apiBase` 指向该端点：
>
> ```json
> {
>   "providers": {
>     "azure_openai": {
>       "apiKey": "your-api-key",
>       "apiBase": "https://api.your-provider.com",
>       "defaultModel": "your-model-name"
>     }
>   },
>   "modelPresets": {
>     "responsesProxy": {
>       "provider": "azure_openai",
>       "model": "your-model-name"
>     }
>   },
>   "agents": {
>     "defaults": {
>       "modelPreset": "responsesProxy"
>     }
>   }
> }
> ```
>
> Anthropic 兼容端点是分开的：使用 `providers.anthropic.apiBase` 并将预设提供商设置为 `anthropic`。任意自定义提供商名称不会使用 Anthropic 消息 API 格式。
>
> 简而言之：**聊天补全兼容端点 → `custom` 或命名自定义提供商**；**响应兼容端点 → `azure_openai`**；**Anthropic 兼容端点 → `anthropic` 并设置 `apiBase`**。

Some OpenAI-compatible gateways expose request-body extensions such as vLLM guided decoding or local sampling controls. Put those under `extraBody`; nanobot merges them into the chat-completions request body after its provider defaults:

某些 OpenAI 兼容网关会暴露请求体扩展，如 vLLM 引导解码或本地采样控制。将这些放在 `extraBody` 下；nanobot 会将其合并到聊天补全请求体中，优先级在其提供商默认值之后。

```json
{
  "providers": {
    "custom": {
      "apiKey": "your-api-key",
      "apiBase": "https://api.your-provider.com/v1",
      "extraBody": {
        "repetition_penalty": 1.15,
        "chat_template_kwargs": {
          "enable_thinking": false
        }
      }
    }
  }
}
```

If a custom OpenAI-compatible endpoint exposes a provider-specific thinking toggle, set `thinkingStyle` so nanobot can translate `reasoningEffort` into the right request body. Supported styles are `thinking_type` (`{"thinking":{"type":"enabled"}}`), `enable_thinking` (`{"enable_thinking": true}`), and `reasoning_split` (`{"reasoning_split": true}`):

如果自定义 OpenAI 兼容端点暴露了提供商特定的思维切换，请设置 `thinkingStyle`，以便 nanobot 可以将 `reasoningEffort` 翻译到正确的请求体中。支持的样式有 `thinking_type`（`{"thinking":{"type":"enabled"}}`）、`enable_thinking`（`{"enable_thinking": true}`）和 `reasoning_split`（`{"reasoning_split": true}`）：

```json
{
  "providers": {
    "companyProxy": {
      "apiKey": "${COMPANY_PROXY_API_KEY}",
      "apiBase": "https://api.your-provider.com/v1",
      "thinkingStyle": "enable_thinking"
    }
  },
  "modelPresets": {
    "company": {
      "provider": "companyProxy",
      "model": "served-model-name",
      "reasoningEffort": "high"
    }
  }
}
```

Leave `thinkingStyle` unset unless the endpoint explicitly documents one of those wire formats. `extraBody` is still applied last, so advanced users can override the generated value.

除非端点明确文档化了这些格式之一，否则不要设置 `thinkingStyle`。`extraBody` 仍然最后应用，因此高级用户可以覆盖生成的值。

</details>

<a id="local-providers"></a>
<a id="ollama-local"></a>
<details>
<summary><b>Ollama (local)</b></summary>

<a id="local-providers"></a>
<a id="ollama-local"></a>
<details>
<summary><b>Ollama (本地)</b></summary>

Run a local model with Ollama, then add to config:

使用 Ollama 运行本地模型，然后添加到配置中：

**1. Start Ollama** (example):

**1. 启动 Ollama**（示例）：
```bash
ollama run llama3.2
```

**2. Add to config** (partial — merge into `~/.nanobot/config.json`):

**2. 添加到配置**（部分内容 — 合并到 `~/.nanobot/config.json`）：
```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434"
    }
  },
  "modelPresets": {
    "ollama": {
      "provider": "ollama",
      "model": "llama3.2"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "ollama"
    }
  }
}
```

> `provider: "auto"` also works when `providers.ollama.apiBase` is configured, but pinning `"provider": "ollama"` inside the preset is the clearest option.

> 当配置了 `providers.ollama.apiBase` 时，`provider: "auto"` 也适用，但在预设中固定 `"provider": "ollama"` 是最清晰的选项。

</details>

<details>
<summary><b>LM Studio (local)</b></summary>

<details>
<summary><b>LM Studio (本地)</b></summary>

[LM Studio](https://lmstudio.ai/) provides a local OpenAI-compatible server for running LLMs. Download models through the LM Studio UI, then start the local server.

[LM Studio](https://lmstudio.ai/) 提供本地 OpenAI 兼容服务器以运行 LLM。通过 LM Studio UI 下载模型，然后启动本地服务器。

**1. Start LM Studio server:**
- Launch LM Studio
- Go to the "Local Server" tab
- Load a model (e.g., Llama, Mistral, Qwen)
- Click "Start Server" (default port: 1234)

**1. 启动 LM Studio 服务器：**
- 启动 LM Studio
- 转到“本地服务器”选项卡
- 加载模型（例如 Llama、Mistral、Qwen）
- 点击“启动服务器”（默认端口：1234）

**2. Add to config** (partial — merge into `~/.nanobot/config.json`):

**2. 添加到配置**（部分内容 — 合并到 `~/.nanobot/config.json`）：
```json
{
  "providers": {
    "lm_studio": {
      "apiKey": null,
      "apiBase": "http://localhost:1234/v1"
    }
  },
  "modelPresets": {
    "lmStudio": {
      "provider": "lm_studio",
      "model": "local-model"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "lmStudio"
    }
  }
}
```

> **Note:** Set `apiKey` to `null` for LM Studio since it runs locally and doesn't require authentication. The model name should match what's shown in the LM Studio UI. `provider: "auto"` also works when `providers.lm_studio.apiBase` is configured, but pinning `"provider": "lm_studio"` inside the preset is the clearest option.

> **注意：** 由于 LM Studio 本地运行且不需要认证，因此将 `apiKey` 设置为 `null`。模型名称应与 LM Studio UI 中显示的名称匹配。当配置了 `providers.lm_studio.apiBase` 时，`provider: "auto"` 也适用，但在预设中固定 `"provider": "lm_studio"` 是最清晰的选项。

</details>

<a id="atomic-chat-local"></a>
<details>
<summary><b>Atomic Chat (local)</b></summary>

<a id="atomic-chat-local"></a>
<details>
<summary><b>Atomic Chat (本地)</b></summary>

[Atomic Chat](https://atomic.chat/) is a local-first desktop app that exposes an **OpenAI-compatible** HTTP API (default `http://localhost:1337/v1`). This setup applies when you want to run nanobot against a model on your own machine instead of a hosted API provider.

[Atomic Chat](https://atomic.chat/) 是一个本地优先的桌面应用，它暴露了一个 **OpenAI 兼容** HTTP API（默认 `http://localhost:1337/v1`）。当您想在本地机器上运行模型而不是托管 API 提供商时，适用此设置。

**1. Start Atomic Chat**

**1. 启动 Atomic Chat**

- Install [Atomic Chat](https://atomic.chat/) on your machine.
- Open Atomic Chat, download a model, and keep the app running. The local API is enabled by default.
- Copy the model ID exposed by the local API. For example, the model ID for `Qwen 3 32B` might be `qwen3-32b`.

- 在您的机器上安装 [Atomic Chat](https://atomic.chat/)。
- 打开 Atomic Chat，下载模型，并保持应用运行。本地 API 默认已启用。
- 复制本地 API 暴露的模型 ID。例如，`Qwen 3 32B` 的模型 ID 可能是 `qwen3-32b`。

**2. Add to config** (partial — merge into `~/.nanobot/config.json`):

**2. 添加到配置**（部分内容 — 合并到 `~/.nanobot/config.json`）：

```json
{
  "providers": {
    "atomic_chat": {
      "apiKey": null,
      "apiBase": "http://localhost:1337/v1"
    }
  },
  "modelPresets": {
    "atomic": {
      "provider": "atomic_chat",
      "model": "qwen3-32b"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "atomic"
    }
  }
}
```

> **Note:** Replace `qwen3-32b` with the model ID from Atomic Chat. Set `apiKey` to `null` if your Atomic Chat server does not require a key. If it does, set `apiKey` (or the `ATOMIC_CHAT_API_KEY` environment variable) to the value Atomic Chat expects.

> **注意：** 将 `qwen3-32b` 替换为 Atomic Chat 中的模型 ID。如果您的 Atomic Chat 服务器不需要密钥，请将 `apiKey` 设置为 `null`。如果需要，将 `apiKey`（或 `ATOMIC_CHAT_API_KEY` 环境变量）设置为 Atomic Chat 期望的值。

> `provider: "auto"` also works when `providers.atomic_chat.apiBase` is configured, but pinning `"provider": "atomic_chat"` inside the preset is the clearest option.

> 当配置了 `providers.atomic_chat.apiBase` 时，`provider: "auto"` 也适用，但在预设中固定 `"provider": "atomic_chat"` 是最清晰的选项。

</details>

<details>
<summary><b>OpenVINO Model Server (local / OpenAI-compatible)</b></summary>

<details>
<summary><b>OpenVINO Model Server (本地 / OpenAI 兼容)</b></summary>

Run LLMs locally on Intel GPUs using [OpenVINO Model Server](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html). OVMS exposes an OpenAI-compatible API at `/v3`.

使用 [OpenVINO Model Server](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html) 在 Intel GPU 上本地运行 LLM。OVMS 在 `/v3` 处暴露一个 OpenAI 兼容 API。

> Requires Docker and an Intel GPU with driver access (`/dev/dri`).

> 需要 Docker 和具有驱动访问权限的 Intel GPU（`/dev/dri`）。

**1. Pull the model** (example):

**1. 拉取模型**（示例）：

```bash
mkdir -p ov/models && cd ov

docker run -d \
  --rm \
  --user $(id -u):$(id -g) \
  -v $(pwd)/models:/models \
  openvino/model_server:latest-gpu \
  --pull \
  --model_name openai/gpt-oss-20b \
  --model_repository_path /models \
  --source_model OpenVINO/gpt-oss-20b-int4-ov \
  --task text_generation \
  --tool_parser gptoss \
  --reasoning_parser gptoss \
  --enable_prefix_caching true \
  --target_device GPU
```

> This downloads the model weights. Wait for the container to finish before proceeding.

> 此操作会下载模型权重。在继续之前请等待容器完成。

**2. Start the server** (example):

**2. 启动服务器**（示例）：

```bash
docker run -d \
  --rm \
  --name ovms \
  --user $(id -u):$(id -g) \
  -p 8000:8000 \
  -v $(pwd)/models:/models \
  --device /dev/dri \
  --group-add=$(stat -c "%g" /dev/dri/render* | head -n 1) \
  openvino/model_server:latest-gpu \
  --rest_port 8000 \
  --model_name openai/gpt-oss-20b \
  --model_repository_path /models \
  --source_model OpenVINO/gpt-oss-20b-int4-ov \
  --task text_generation \
  --tool_parser gptoss \
  --reasoning_parser gptoss \
  --enable_prefix_caching true \
  --target_device GPU
```

**3. Add to config** (partial — merge into `~/.nanobot/config.json`):

**3. 添加到配置**（部分内容 — 合并到 `~/.nanobot/config.json` 中）：

```json
{
  "providers": {
    "ovms": {
      "apiBase": "http://localhost:8000/v3"
    }
  },
  "modelPresets": {
    "ovms": {
      "provider": "ovms",
      "model": "openai/gpt-oss-20b"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "ovms"
    }
  }
}
```

> OVMS is a local server — no API key required. Supports tool calling (`--tool_parser gptoss`), reasoning (`--reasoning_parser gptoss`), and streaming. See the [official OVMS docs](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html) for more details.
</details>

> OVMS 是一个本地服务器 — 无需 API 密钥。支持工具调用（`--tool_parser gptoss`）、推理（`--reasoning_parser gptoss`）和流式传输。有关更多详细信息，请参阅[官方 OVMS 文档](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html)。
</details>

<a id="vllm-local-openai-compatible"></a>
<details>
<summary><b>vLLM (local / OpenAI-compatible)</b></summary>

<a id="vllm-local-openai-compatible"></a>
<details>
<summary><b>vLLM（本地 / OpenAI 兼容）</b></summary>

Run your own model with vLLM or any OpenAI-compatible server, then add to config:

使用 vLLM 或任何 OpenAI 兼容服务器运行您自己的模型，然后添加到配置中：

**1. Start the server** (example):

**1. 启动服务器**（示例）：
```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --port 8000
```

**2. Add to config** (partial — merge into `~/.nanobot/config.json`):

**2. 添加到配置**（部分内容 — 合并到 `~/.nanobot/config.json` 中）：

*Provider (set API key to null for local servers):*

*提供商（对于本地服务器将 API 密钥设置为 null）：*
```json
{
  "providers": {
    "vllm": {
      "apiKey": null,
      "apiBase": "http://localhost:8000/v1"
    }
  }
}
```

*Model preset:*

*模型预设：*
```json
{
  "modelPresets": {
    "vllm": {
      "provider": "vllm",
      "model": "meta-llama/Llama-3.1-8B-Instruct"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "vllm"
    }
  }
}
```

</details>

Contributor notes for adding new providers live in [`development.md`](./development.md#adding-an-llm-provider).

添加新提供商的贡献者说明位于 [`development.md`](./development.md#adding-an-llm-provider) 中。

## Model Presets

## 模型预设

Model presets let you name a complete model configuration and switch it at runtime with `/model <preset>`. They are the recommended way to configure models because the same names can be reused for startup selection, chat-command switching, and fallback chains.

模型预设允许您命名完整的模型配置，并在运行时使用 `/model <preset>` 切换它们。这是配置模型的推荐方式，因为相同名称可用于启动选择、聊天命令切换和后备链。

Existing configs do not need to change. Direct `agents.defaults.model`, `provider`, `maxTokens`, `contextWindowTokens`, `temperature`, and `reasoningEffort` fields still define the implicit `default` preset. For new configs, prefer top-level `modelPresets` plus `agents.defaults.modelPreset`.

现有配置无需更改。直接 `agents.defaults.model`、`provider`、`maxTokens`、`contextWindowTokens`、`temperature` 和 `reasoningEffort` 字段仍然定义隐式的 `default` 预设。对于新配置，首选顶层 `modelPresets` 加上 `agents.defaults.modelPreset`。

```json
{
  "modelPresets": {
    "fast": {
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4.5",
      "maxTokens": 4096,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast",
      "fallbackModels": ["deep", "localSmall"]
    }
  },
  "modelPresets": {
    "fast": {
      "label": "Fast",
      "model": "gpt-4.1-mini",
      "provider": "openai",
      "maxTokens": 4096,
      "contextWindowTokens": 128000,
      "temperature": 0.2,
      "reasoningEffort": "low"
    },
    "deep": {
      "label": "Deep",
      "model": "claude-opus-4-5",
      "provider": "anthropic",
      "maxTokens": 8192,
      "contextWindowTokens": 200000,
      "reasoningEffort": "high"
    },
    "localSmall": {
      "label": "Local Small",
      "model": "llama3.2",
      "provider": "ollama",
      "maxTokens": 4096,
      "contextWindowTokens": 32768,
      "temperature": 0.2
    }
  }
}
```

`modelPresets` is a top-level object. The keys under it (`fast`, `deep`, `coding`, etc.) are user-defined preset names. Each preset supports:

`modelPresets` 是一个顶层对象。在其下的键（`fast`、`deep`、`coding` 等）是用户定义的预设名称。每个预设支持：

| Field | Description |
|-------|-------------|
| `label` | Optional display name shown in model lists. |
| `model` | Model name to use for this preset. |
| `provider` | Provider name, or `"auto"` to use provider auto-detection. |
| `maxTokens` | Maximum completion/output tokens. |
| `contextWindowTokens` | Context window size used by prompt building and consolidation decisions. |
| `temperature` | Sampling temperature. |
| `reasoningEffort` | Optional reasoning/thinking setting. Provider support varies. |

| 字段 | 描述 |
|-------|-------------|
| `label` | 在模型列表中显示的可选显示名称。 |
| `model` | 此预设要使用的模型名称。 |
| `provider` | 提供商名称，或使用提供商自动检测的 `"auto"`。 |
| `maxTokens` | 最大完成/输出令牌数。 |
| `contextWindowTokens` | 提示构建和合并决策所使用的上下文窗口大小。 |
| `temperature` | 采样温度。 |
| `reasoningEffort` | 可选推理/思考设置。提供商支持各不相同。 |

`default` is reserved and always means the implicit preset built from direct `agents.defaults.*` fields; do not define `modelPresets.default`. Use `/model default` to switch back to those direct fields in an existing config.

`default` 保留用于表示由直接 `agents.defaults.*` 字段构建的隐式预设；不要定义 `modelPresets.default`。使用 `/model default` 切换回现有配置中的那些直接字段。

Set `agents.defaults.modelPreset` to choose the startup preset. When `modelPreset` is `null` or omitted, startup uses the implicit `default` preset from direct `agents.defaults.*` fields. Runtime changes made with `/model <preset>` are not written back to `config.json`; they affect future turns until the process restarts or another model/config change replaces them.

设置 `agents.defaults.modelPreset` 以选择启动预设。当 `modelPreset` 为 `null` 或省略时，启动使用直接 `agents.defaults.*` 字段中的隐式 `default` 预设。使用 `/model <preset>` 进行的运行时更改不会写回 `config.json`；它们会影响后续轮次，直到进程重新启动或另一个模型/配置更改替换它们。

### Model Fallbacks

### 模型后备

`agents.defaults.fallbackModels` defines an ordered failover chain for the active model configuration. The primary model is still selected by `agents.defaults.modelPreset` or, in older configs, by the implicit `default` preset from direct `agents.defaults.*` fields.

`agents.defaults.fallbackModels` 定义了活动模型配置的有序故障转移链。主模型仍然由 `agents.defaults.modelPreset` 选择，或者在旧配置中由直接 `agents.defaults.*` 字段中的隐式 `default` 预设选择。

Each fallback candidate can be either:

每个后备候选项可以是以下之一：

- A preset name from `modelPresets`, such as `"deep"`. This is the recommended form. The preset's full model, provider, generation, and context-window config is used.
- An inline fallback object with at least `provider` and `model`. Optional `maxTokens`, `contextWindowTokens`, and `temperature` fields inherit from the active primary config when omitted. `reasoningEffort` does not inherit; omit it to leave reasoning off for that fallback, or set it explicitly for models that support reasoning.

- 来自 `modelPresets` 的预设名称，例如 `"deep"`。这是推荐的形式。预设的完整模型、提供商、生成和上下文窗口配置将被使用。
- 内联后备对象，至少包含 `provider` 和 `model`。可选的 `maxTokens`、`contextWindowTokens` 和 `temperature` 字段在省略时从活动主配置继承。`reasoningEffort` 不继承；省略它以关闭该后备的推理，或为支持推理的模型显式设置它。

Preset fallback chain:

预设后备链：

```json
{
  "modelPresets": {
    "fast": {
      "model": "gpt-4.1-mini",
      "provider": "openai",
      "maxTokens": 4096,
      "contextWindowTokens": 128000,
      "temperature": 0.2
    },
    "deep": {
      "model": "claude-opus-4-5",
      "provider": "anthropic",
      "maxTokens": 8192,
      "contextWindowTokens": 200000,
      "reasoningEffort": "high"
    },
    "localSmall": {
      "model": "llama3.2",
      "provider": "ollama",
      "maxTokens": 4096,
      "contextWindowTokens": 32768
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast",
      "fallbackModels": ["deep", "localSmall"]
    }
  }
}
```

String entries are preset names, not raw model names. In the example above, `"deep"` means `modelPresets.deep`; nanobot will not interpret it as a provider model ID. Changing a preset updates both `/model <preset>` switching and any fallback chain that references it.

字符串条目是预设名称，而非原始模型名称。在上述示例中，`"deep"` 表示 `modelPresets.deep`；nanobot 不会将其解释为提供商模型 ID。更改预设会更新 `/model <preset>` 切换以及任何引用它的后备链。

Inline fallback object:

内联后备对象：

```json
{
  "modelPresets": {
    "fast": {
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4.5",
      "maxTokens": 4096,
      "contextWindowTokens": 65536
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "fast",
      "fallbackModels": [
        {
          "provider": "deepseek",
          "model": "deepseek-v4-pro",
          "maxTokens": 4096,
          "contextWindowTokens": 262144
        }
      ]
    }
  }
}
```

Use inline objects only when a fallback is not worth naming as a reusable preset. `fallbackModels` belongs under `agents.defaults`, not inside individual `modelPresets` entries.

仅在不存在值得命名为可重用预设的回退方案时才使用内联对象。`fallbackModels` 属于 `agents.defaults`，而不是在单个 `modelPresets` 条目内部。

Failover normally runs when the primary provider returns a retryable model/provider error before any answer text has been streamed. Stream-stall timeouts are the recovery exception: if the provider already emitted partial answer text and then stalls, nanobot closes the current stream segment and retries/fails over in a new segment. Typical fallback cases include timeouts, connection errors, 5xx server errors, 429 rate limits, overloads, and quota/balance exhaustion. It does not run for malformed requests, authentication/permission errors, content filtering/refusals, or context-length/message-format errors.

当主要提供者返回可重试的模型/提供者错误且尚未流式传输任何答案文本时，故障转移通常会运行。流挂超时是恢复异常：如果提供者已经发出部分答案文本然后挂起，nanobot 将关闭当前流片段并在新片段中重试/故障转移。典型的回退情况包括超时、连接错误、5xx 服务器错误、429 速率限制、过载以及配额/余额耗尽。它不会为格式错误的请求、身份验证/权限错误、内容过滤/拒绝或上下文长度/消息格式错误运行。

If fallback candidates use smaller `contextWindowTokens` values, nanobot builds context using the smallest window in the active chain so every candidate can receive the same prompt.

如果回退候选项使用较小的 `contextWindowTokens` 值，nanobot 会使用活动链中的最小窗口来构建上下文，以便每个候选项都能收到相同的提示。

## Transcription Settings

## 转录设置

Audio transcription is a shared capability used by chat-channel voice messages and by WebUI microphone input. Chat-channel voice messages are transcribed automatically before they enter the agent. WebUI microphone input is transcribed into the composer first, so you can edit the text before sending.

音频转录是聊天频道语音消息和 WebUI 麦克风输入共用的功能。聊天频道语音消息在进入代理之前会自动转录。WebUI 麦克风输入首先被转录到编辑器，以便您可以在发送前编辑文本。

Configure transcription under the top-level `transcription` section:

在顶层 `transcription` 部分配置转录：

```json
{
  "transcription": {
    "enabled": true,
    "provider": "groq",
    "model": null,
    "language": null,
    "maxDurationSec": 120,
    "maxUploadMb": 25
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `enabled` | `true` | Enables audio transcription for both chat-channel voice messages and WebUI microphone input. |
| `provider` | `"groq"` | Transcription backend: `"groq"`, `"openai"`, `"openrouter"`, `"xiaomi_mimo"`, `"stepfun"`, or `"assemblyai"`. |
| `model` | provider default | Optional transcription model override. Defaults to `whisper-large-v3` for Groq, `whisper-1` for OpenAI, `openai/whisper-1` for OpenRouter, `mimo-v2.5-asr` for Xiaomi MiMo ASR, `stepaudio-2.5-asr` for StepFun ASR, and `universal-3-pro,universal-2` for AssemblyAI. OpenRouter accepts only speech-to-text models on its transcription endpoint, such as `nvidia/parakeet-tdt-0.6b-v3`, `openai/whisper-1`, or `openai/gpt-4o-transcribe`; chat LLMs are rejected there. AssemblyAI accepts a comma-separated model fallback list. |
| `language` | `null` | Optional ISO-639 language hint, e.g. `"en"`, `"zh"`, `"ko"`, or `"ja"`. |
| `maxDurationSec` | `120` | Maximum WebUI recording duration. |
| `maxUploadMb` | `25` | Maximum WebUI audio upload size. |

| 设置 | 默认值 | 描述 |
|---------|---------|-------------|
| `enabled` | `true` | 为聊天频道语音消息和 WebUI 麦克风输入启用音频转录。 |
| `provider` | `"groq"` | 转录后端：`"groq"`、`"openai"`、`"openrouter"`、`"xiaomi_mimo"`、`"stepfun"` 或 `"assemblyai"`。 |
| `model` | 提供者默认值 | 可选的转录模型覆盖。默认值为 Groq 的 `whisper-large-v3`、OpenAI 的 `whisper-1`、OpenRouter 的 `openai/whisper-1`、Xiaomi MiMo ASR 的 `mimo-v2.5-asr`、StepFun ASR 的 `stepaudio-2.5-asr` 以及 AssemblyAI 的 `universal-3-pro,universal-2`。OpenRouter 仅在其转录端点上接受语音转文本模型，例如 `nvidia/parakeet-tdt-0.6b-v3`、`openai/whisper-1` 或 `openai/gpt-4o-transcribe`；聊天 LLM 在那里被拒绝。AssemblyAI 接受逗号分隔的模型回退列表。 |
| `language` | `null` | 可选的 ISO-639 语言提示，例如 `"en"`、`"zh"`、`"ko"` 或 `"ja"`。 |
| `maxDurationSec` | `120` | 最大 WebUI 录制时长。 |
| `maxUploadMb` | `25` | 最大 WebUI 音频上传大小。 |

Provider and language resolution is intentionally ordered for backwards compatibility:

提供者和语言解析顺序是故意为向后兼容而设计的：

1. `transcription.provider` / `transcription.language`
2. Legacy `channels.transcriptionProvider` / `channels.transcriptionLanguage`
3. Built-in defaults (`provider: "groq"`, no language hint)

1. `transcription.provider` / `transcription.language`
2. 传统 `channels.transcriptionProvider` / `channels.transcriptionLanguage`
3. 内置默认值（`provider: "groq"`，无语言提示）

The legacy `channels.*` transcription fields existed before transcription became a shared capability across chat channels and WebUI microphone input. They are still read so older `config.json` files keep working, but they are no longer the preferred configuration surface. If both old and new fields are present, the top-level `transcription` values are the source of truth.

传统的 `channels.*` 转录字段存在于转录成为聊天频道和 WebUI 麦克风输入的共用功能之前。它们仍然被读取，以便旧的 `config.json` 文件继续工作，但它们不再是首选的配置界面。如果新旧字段都存在，顶层 `transcription` 值是真实来源。

Transcription credentials are intentionally not stored in `transcription`. Put the API key and optional endpoint in the matching provider config:

转录凭据故意不存储在 `transcription` 中。将 API 密钥和可选端点放入匹配的提供者配置中：

```json
{
  "providers": {
    "groq": {
      "apiKey": "gsk-...",
      "apiBase": "https://api.groq.com/openai/v1"
    }
  },
  "transcription": {
    "provider": "groq",
    "language": "zh"
  }
}
```

Selecting a transcription provider does not configure credentials by itself. For example, the effective provider may default to Groq for compatibility, but transcription is only usable when `providers.groq.apiKey` or the matching environment-backed config is available. The Settings UI writes only the top-level `transcription` fields.

选择转录提供者本身不会配置凭据。例如，有效提供者可能会默认为 Groq 以实现兼容性，但仅当 `providers.groq.apiKey` 或匹配的基于环境的配置可用时，转录才可用。设置 UI 仅写入顶层 `transcription` 字段。

If you are adding a new transcription provider, see [`development.md`](./development.md#adding-a-transcription-provider).

如果您正在添加新的转录提供者，请参阅 [`development.md`](./development.md#adding-a-transcription-provider)。

## Channel Settings

## 频道设置

Global settings that apply to all channels. Configure under the `channels` section in `~/.nanobot/config.json`:

适用于所有频道的全局设置。在 `~/.nanobot/config.json` 中的 `channels` 部分进行配置：

```json
{
  "channels": {
    "sendProgress": true,
    "sendToolHints": false,
    "extractDocumentText": true,
    "sendMaxRetries": 3,
    "telegram": {
      "enabled": false
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `sendProgress` | `true` | Stream agent's text progress to the channel |
| `sendToolHints` | `false` | Stream tool-call hints (e.g. `read_file("…")`) |
| `showReasoning` | `true` | Allow channels to surface model reasoning/thinking content (DeepSeek-R1 `reasoning_content`, Anthropic `thinking_blocks`, inline `<think>` tags). Reasoning flows as a dedicated stream with `_reasoning_delta` / `_reasoning_end` markers — channels override `send_reasoning_delta` / `send_reasoning_end` to render in-place updates. Even with `true`, channels without those overrides stay no-op silently. Currently surfaced on CLI and WebSocket/WebUI (italic shimmer header, auto-collapses after the stream ends); Telegram / Slack / Discord / Feishu / WeChat / Matrix / Mattermost keep the base no-op until their bubble UI is adapted. Independent of `sendProgress`. |
| `extractDocumentText` | `true` | Extract supported document/text attachments into the model prompt. PDF, DOCX, XLSX, and PPTX readers are included in the standard installation. Set to `false` to keep document content out of the prompt and include attachment path references instead. |
| `sendMaxRetries` | `3` | Max delivery attempts per outbound message, including the initial send (0-10 configured, minimum 1 actual attempt) |

| 设置 | 默认值 | 描述 |
|---------|---------|-------------|
| `sendProgress` | `true` | 将代理的文本进度流式传输到频道 |
| `sendToolHints` | `false` | 流式传输工具调用提示（例如 `read_file("…")`） |
| `showReasoning` | `true` | 允许频道显示模型推理/思考内容（DeepSeek-R1 的 `reasoning_content`、Anthropic 的 `thinking_blocks`、内联 `_SUSP_` 标签）。推理作为一个专用流流动，带有 `_reasoning_delta` / `_reasoning_end` 标记 —— 频道覆盖 `send_reasoning_delta` / `send_reasoning_end` 以进行就地更新。即使为 `true`，没有这些覆盖的频道也静默保持无操作。目前显示在 CLI 和 WebSocket/WebUI 上（斜体闪烁标题，流结束后自动折叠）；Telegram / Slack / Discord / 飞书 / 微信 / Matrix / Mattermost 均保持基础无操作，直到它们的气泡 UI 被适配。独立于 `sendProgress`。 |
| `extractDocumentText` | `true` | 将支持的文档/文本附件提取到模型提示中。PDF、DOCX、XLSX 和 PPTX 读取器包含在标准安装中。设置为 `false` 可将文档内容保持在提示之外，并包含附件路径引用。 |
| `sendMaxRetries` | `3` | 每条传出消息的最大交付尝试次数，包括初始发送（0-10 已配置，最少 1 次实际尝试） |

`channels.transcriptionProvider` and `channels.transcriptionLanguage` are deprecated compatibility fields. They remain as a read-only fallback for older configs, but new configuration should use top-level `transcription.provider` and `transcription.language`.

`channels.transcriptionProvider` 和 `channels.transcriptionLanguage` 是已弃用的兼容性字段。它们仍然作为旧配置的只读回退项，但新配置应使用顶层 `transcription.provider` 和 `transcription.language`。

`sendProgress` and `sendToolHints` can also be overridden per channel. The global values stay as defaults for channels that do not set their own value:

`sendProgress` 和 `sendToolHints` 也可以在每个频道上覆盖。全局值保持为未设置其 own 值的频道的默认值：

```json
{
  "channels": {
    "sendProgress": true,
    "sendToolHints": false,
    "telegram": {
      "enabled": true,
      "sendProgress": false
    },
    "websocket": {
      "enabled": true,
      "sendToolHints": true
    }
  }
}
```

Telegram `richMessages` defaults to `false`. Enable it only to opt in to Bot API 10.1 `sendRichMessage` rendering; leave it disabled for Telegram Web clients that show unsupported-message errors for rich messages.

Telegram `richMessages` 默认为 `false`。仅在订阅 Bot API 10.1 的 `sendRichMessage` 渲染时启用它；对于显示富消息不支持的错误消息的 Telegram Web 客户端，请将其保留为禁用。

### Retry Behavior

### 重试行为

Retry is intentionally simple.

重试是故意保持简单的。

When a channel `send()` raises, nanobot retries at the channel-manager layer. By default, `channels.sendMaxRetries` is `3`, and that count includes the initial send.

当频道 `send()` 抛出异常时，nanobot 在频道管理器层重试。默认情况下，`channels.sendMaxRetries` 为 `3`，该计数包括初始发送。

- **Attempt 1**: Send immediately
- **Attempt 2**: Retry after `1s`
- **Attempt 3**: Retry after `2s`
- **Higher retry budgets**: Backoff continues as `1s`, `2s`, `4s`, then stays capped at `4s`
- **Transient failures**: Network hiccups and temporary API limits often recover on the next attempt
- **Permanent failures**: Invalid tokens, revoked access, or banned channels will exhaust the retry budget and fail cleanly

- **尝试 1**：立即发送
- **尝试 2**：在 `1s` 后重试
- **尝试 3**：在 `2s` 后重试
- **更高重试预算**：退避继续为 `1s`、`2s`、`4s`，然后保持上限在 `4s`
- **临时故障**：网络抖动和临时 API 限制通常在下次尝试时恢复
- **永久故障**：无效令牌、撤销的访问权限或被禁止的频道将耗尽重试预算并干净地失败

> [!NOTE]
> This design is deliberate: channel implementations should raise on delivery failure, and the channel manager owns the shared retry policy.
>
> Some channels may still apply small API-specific retries internally. For example, Telegram separately retries timeout and flood-control errors before surfacing a final failure to the manager.
>
> If a channel is completely unreachable, nanobot cannot notify the user through that same channel. Watch logs for `Failed to send to {channel} after N attempts` to spot persistent delivery failures.

> [!NOTE]
> 此设计是故意的：频道实现应在交付失败时抛出，并且频道管理器拥有共享的重试策略。
>
> 某些频道可能仍然在内部应用小的特定于 API 的重试。例如，Telegram 在向管理器显示最终失败之前会单独重试超时和泛滥控制错误。
>
> 如果频道完全不可访问，nanobot 无法通过同一频道通知用户。观察日志中的 `Failed to send to {channel} after N attempts` 以发现持久交付失败。

## Web Tools

## Web 工具

nanobot incorporates basic tools for accessing the web. These include searching via APIs, and fetching arbitrary web pages in Markdown format. They are enabled by default, and can be configured in `~/.nanobot/config.json` under `tools.web`.

nanobot 集成了用于访问网页的基本工具。这些包括通过 API 搜索以及以 Markdown 格式获取任意网页。它们默认启用，可以在 `~/.nanobot/config.json` 下的 `tools.web` 中配置。

If you want to disable them, which removes both `web_search` and `web_fetch` from the tool list sent to the LLM, set `tools.web.enable` to `false`:

如果你想禁用它们，这将从发送到 LLM 的工具列表中移除 `web_search` 和 `web_fetch`，请将 `tools.web.enable` 设置为 `false`：

```json
{
  "tools": {
    "web": {
      "enable": false
    }
  }
}
```

nanobot uses a shared SSRF guard for built-in web fetches and HTTP/SSE MCP connections. By default it blocks loopback, RFC1918/private ranges, CGNAT/Tailscale ranges, link-local addresses, and cloud metadata endpoints. If you need to allow trusted private ranges, explicitly exempt them from SSRF blocking with `tools.ssrfWhitelist`:

nanobot 对内置的网页抓取和 HTTP/SSE MCP 连接使用共享的 SSRF 防护。默认情况下，它阻止回环、RFC1918/私有范围、CGNAT/Tailscale 范围、链路本地地址和云元数据端点。如果你需要允许受信任的私有范围，请使用 `tools.ssrfWhitelist` 显式将它们从 SSRF 阻护中豁免：

```json
{
  "tools": {
    "ssrfWhitelist": ["100.64.0.0/10"]
  }
}
```

Keep whitelist entries as narrow as possible, such as a single host CIDR (`192.168.1.50/32`). The whitelist is global for the shared SSRF guard; it is not limited to one tool or one MCP server.

请尽可能缩小白名单条目的范围，例如单个主机 CIDR（`192.168.1.50/32`）。白名单是针对共享 SSRF 防护的全局设置；它不会限制为某个工具或某个 MCP 服务器。

HTTP/SSE MCP connections use the same process-wide proxy environment behavior as `web_fetch`: proxied targets use the configured proxy, and URLs excluded by `NO_PROXY` remain DNS-pinned direct connections.

HTTP/SSE MCP 连接使用与 `web_fetch` 相同的进程级代理环境行为：被代理的目标使用配置的代理，而由 `NO_PROXY` 排除的 URL 保持 DNS 钳制直接连接。

> [!TIP]
> Use `proxy` in `tools.web` to route web requests through a proxy:
> ```json
> { "tools": { "web": { "proxy": "http://127.0.0.1:7890" } } }
> ```
> `web_fetch` applies DNS pinning for direct connections. When an explicit `tools.web.proxy` or a process-wide proxy environment variable applies to the target URL, nanobot still validates the requested URL locally, but DNS resolution for the outbound fetch happens at the proxy; configure only trusted proxies. URLs excluded by `NO_PROXY` keep the DNS-pinned direct path unless `tools.web.proxy` is configured.

> [!TIP]
> 在 `tools.web` 中使用 `proxy` 以通过代理路由网页请求：
> ```json
> { "tools": { "web": { "proxy": "http://127.0.0.1:7890" } } }
> ```
> `web_fetch` 针对直接连接应用 DNS 钳制。当存在显式的 `tools.web.proxy` 或进程级代理环境变量适用于目标 URL 时，nanobot 仍会在本地验证请求的 URL，但出站获取的 DNS 解析发生在代理处；仅配置可信代理。由 `NO_PROXY` 排除的 URL 保留 DNS 钳制直接路径，除非配置了 `tools.web.proxy`。

### `tools.web`

### `tools.web`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enable` | boolean | `true` | Enable or disable all built-in web tools (`web_search` + `web_fetch`) |
| `proxy` | string or null | `null` | Proxy for web requests, for example `http://127.0.0.1:7890`. `web_fetch` DNS pinning applies only to direct connections; proxied fetches rely on the configured proxy as the trusted network exit. |
| `userAgent` | string or null | `null` | User-Agent header for all web requests. If null, a browser one will be used |

| 选项 | 类型 | 默认值 | 描述 |
|--------|------|---------|-------------|
| `enable` | boolean | `true` | 启用或禁用所有内置网页工具（`web_search` + `web_fetch`） |
| `proxy` | string or null | `null` | 网页请求的代理，例如 `http://127.0.0.1:7890`。`web_fetch` 的 DNS 钳制仅适用于直接连接；通过代理的抓取依赖配置的代理作为可信网络出口。 |
| `userAgent` | string or null | `null` | 所有网页请求的 User-Agent 头。如果为 null，将使用浏览器 UA |

### Web Search

### 网页搜索

nanobot supports multiple web search providers. Configure in `~/.nanobot/config.json` under `tools.web.search`.

nanobot 支持多个网页搜索提供商。在 `~/.nanobot/config.json` 下的 `tools.web.search` 中进行配置。

By default, web search uses `duckduckgo`, and it works out of the box without an API key.

默认情况下，网页搜索使用 `duckduckgo`，无需 API 密钥即可开箱即用。

| Provider | Config fields | Env var fallback | Free |
|----------|--------------|------------------|------|
| `brave` | `apiKey` | `BRAVE_API_KEY` | No |
| `tavily` | `apiKey` | `TAVILY_API_KEY` | No |
| `jina` | `apiKey` | `JINA_API_KEY` | Free tier (10M tokens) |
| `kagi` | `apiKey` | `KAGI_API_KEY` | No |
| `olostep` | `apiKey` | `OLOSTEP_API_KEY` | No |
| `bocha` | `apiKey` | `BOCHA_API_KEY` | Free tier (1M calls for startups) |
| `volcengine` | `apiKey` | `VOLCENGINE_SEARCH_API_KEY` or `WEB_SEARCH_API_KEY` | Monthly quota, then paid |
| `keenable` | `apiKey` (optional) | `KEENABLE_API_KEY` | Yes (no key needed; key raises limits) |
| `searxng` | `baseUrl` | `SEARXNG_BASE_URL` | Yes (self-hosted) |
| `duckduckgo` (default) | — | — | Yes |

| 提供商 | 配置字段 | 环境变量回退 | 免费 |
|----------|--------------|------------------|------|
| `brave` | `apiKey` | `BRAVE_API_KEY` | 否 |
| `tavily` | `apiKey` | `TAVILY_API_KEY` | 否 |
| `jina` | `apiKey` | `JINA_API_KEY` | 免费层级（1000 万个令牌） |
| `kagi` | `apiKey` | `KAGI_API_KEY` | 否 |
| `olostep` | `apiKey` | `OLOSTEP_API_KEY` | 否 |
| `bocha` | `apiKey` | `BOCHA_API_KEY` | 免费层级（初创公司有 100 万次调用） |
| `volcengine` | `apiKey` | `VOLCENGINE_SEARCH_API_KEY` 或 `WEB_SEARCH_API_KEY` | 按月配额，随后付费 |
| `keenable` | `apiKey`（可选） | `KEENABLE_API_KEY` | 是（无需密钥；密钥可提升限制） |
| `searxng` | `baseUrl` | `SEARXNG_BASE_URL` | 是（自托管） |
| `duckduckgo`（默认） | — | — | 是 |

**Brave：**

**Brave：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "brave",
        "apiKey": "${BRAVE_API_KEY}"
      }
    }
  }
}
```

**Tavily：**

**Tavily：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "tavily",
        "apiKey": "${TAVILY_API_KEY}"
      }
    }
  }
}
```

**Jina** (free tier with 10M tokens):

**Jina**（10M 令牌的免费层级）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "jina",
        "apiKey": "${JINA_API_KEY}"
      }
    }
  }
}
```

**Kagi：**

**Kagi：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "kagi",
        "apiKey": "${KAGI_API_KEY}"
      }
    }
  }
}
```

**Olostep：**

**Olostep：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "olostep",
        "apiKey": "${OLOSTEP_API_KEY}"
      }
    }
  }
}
```

You can also set `OLOSTEP_API_KEY` in the environment instead of storing it in config.

你也可以在环境中设置 `OLOSTEP_API_KEY`，而不是将其存储在配置中。

**Bocha** (AI-optimized search, free tier available):

**Bocha**（AI 优化搜索，提供免费层级）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "bocha",
        "apiKey": "${BOCHA_API_KEY}"
      }
    }
  }
}
```

Create your API key at [open.bochaai.com](https://open.bochaai.com).
Bocha returns structured results optimized for AI consumption, with optional summaries.
You can set `BOCHA_API_KEY` in the environment instead of storing it in config.

在 [open.bochaai.com](https://open.bochaai.com) 创建你的 API 密钥。
Bocha 返回结构化结果，专为 AI 消费进行了优化，并提供可选摘要。
你可以通过设置环境变量 `BOCHA_API_KEY` 来代替在配置中存储它。

**Volcengine Search:**

**火山引擎搜索：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "volcengine",
        "apiKey": "${VOLCENGINE_SEARCH_API_KEY}"
      }
    }
  }
}
```

You can also set `WEB_SEARCH_API_KEY` for compatibility with the Volcengine web-search skill. Create the key in the [Volcengine web search console](https://console.volcengine.com/search-infinity/web-search), then copy it from [API keys](https://console.volcengine.com/search-infinity/api-key). Volcengine Ark keys are separate and do not work for this search provider.

你也可以设置 `WEB_SEARCH_API_KEY` 以与火山引擎网页搜索技能兼容。在 [火山引擎网页搜索控制台](https://console.volcengine.com/search-infinity/web-search) 创建密钥，然后从 [API 密钥](https://console.volcengine.com/search-infinity/api-key) 复制它。火山引擎 Ark 密钥是独立的，不适用于此搜索提供商。

**Keenable** (works without an API key on the free tier):

**Keenable**（在免费层级无需 API 密钥即可使用）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "keenable"
      }
    }
  }
}
```

Keenable search works out of the box with no account, via its token-less public endpoint (free tier, limited to 1,000 requests/hour). Set `apiKey` (or `KEENABLE_API_KEY`) from [keenable.ai](https://keenable.ai) to remove the hourly limit.

Keenable 搜索开箱即用，无需账户，通过其无令牌公共端点（免费层级，限制为每小时 1,000 次请求）。从 [keenable.ai](https://keenable.ai) 设置 `apiKey`（或 `KEENABLE_API_KEY`）以移除每小时限制。

**Serper** (Google Search API):

**Serper**（谷歌搜索 API）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "serper",
        "apiKey": "${SERPER_API_KEY}"
      }
    }
  }
}
```

Create a key at [serper.dev](https://serper.dev). You can also set `SERPER_API_KEY` in the environment instead of storing it in config.

在 [serper.dev](https://serper.dev) 上创建一个密钥。您也可以在环境变量中设置 `SERPER_API_KEY`，而不必将其存储在配置文件中。

**SearXNG** (self-hosted, no API key needed):

**SearXNG**（自托管，无需 API 密钥）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "searxng",
        "baseUrl": "https://searx.example"
      }
    }
  }
}
```

**DuckDuckGo** (zero config):

**DuckDuckGo**（零配置）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "duckduckgo"
      }
    }
  }
}
```

#### `tools.web.search`

#### `tools.web.search`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `provider` | string | `"duckduckgo"` | Search backend: `brave`, `tavily`, `jina`, `kagi`, `olostep`, `bocha`, `volcengine`, `keenable`, `serper`, `searxng`, `duckduckgo` |
| `apiKey` | string | `""` | API key for API-backed search providers |
| `baseUrl` | string | `""` | Base URL for SearXNG |
| `maxResults` | integer | `5` | Results per search (1–10) |

| 选项 | 类型 | 默认值 | 描述 |
|--------|------|---------|-------------|
| `provider` | string | `"duckduckgo"` | 搜索后端：`brave`、`tavily`、`jina`、`kagi`、`olostep`、`bocha`、`volcengine`、`keenable`、`serper`、`searxng`、`duckduckgo` |
| `apiKey` | string | `""` | 用于 API 后端搜索提供商的 API 密钥 |
| `baseUrl` | string | `""` | SearXNG 的基础 URL |
| `maxResults` | integer | `5` | 每次搜索的结果数（1–10） |

### Web Fetch

### Web Fetch

> [!TIP]
> If you are having issues with JS proof-of-work or Cloudflare captchas, set a random user agent and disable Jina Reader:
> ```json
> { "tools": { "web": { "userAgent": "Not-A-Browser", "fetch": { "useJinaReader": false } } } }
> ```

> [!TIP]
> 如果您遇到 JS 工作量证明或 Cloudflare 验证码的问题，请设置一个随机的用户代理并禁用 Jina Reader：
> ```json
> { "tools": { "web": { "userAgent": "Not-A-Browser", "fetch": { "useJinaReader": false } } } }
> ```

nanobot by default uses [Jina Reader](https://jina.ai/reader/), a third-party API, to convert arbitrary pages into Markdown format for easy digestion by the LLM, with a local fallback based on [readability-lxml](https://github.com/buriy/python-readability) if the former fails.

nanobot 默认使用 [Jina Reader](https://jina.ai/reader/)（一个第三方 API）将任意页面转换为 Markdown 格式，以便 LLM 更容易消化，如果前者失败，则回退到基于 [readability-lxml](https://github.com/buriy/python-readability) 的本地转换。

If you want to always use the local conversion, you can force it using:

如果您希望始终使用本地转换，可以使用以下方式强制启用：

```json
{
  "tools": {
    "web": {
      "fetch": {
        "useJinaReader": false
      }
    }
  }
}
```

#### `tools.web.fetch`

#### `tools.web.fetch`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `useJinaReader` | boolean | `true` | If true, Jina Reader will be preferred over the local conversion |

| 选项 | 类型 | 默认值 | 描述 |
|--------|------|---------|-------------|
| `useJinaReader` | boolean | `true` | 如果为 true，将优先使用 Jina Reader 而非本地转换 |

## Image Generation

## 图像生成

Image generation is configured under `tools.imageGeneration` and uses credentials from the selected provider's `providers.<name>` block.

图像生成配置在 `tools.imageGeneration` 下，并使用所选提供商的 `providers.<name>` 块中的凭据。

See [Image Generation](./image-generation.md) for WebUI usage, provider examples, artifact storage, and troubleshooting.

有关 WebUI 使用方法、提供商示例、工件存储和故障排除，请参阅 [Image Generation](./image-generation.md)。

## MCP (Model Context Protocol)

## MCP (Model Context Protocol)

> [!TIP]
> The config format is compatible with Claude Desktop / Cursor. You can copy MCP server configs directly from any MCP server's README.

> [!TIP]
> 配置格式与 Claude Desktop / Cursor 兼容。您可以直接从任何 MCP 服务器的 README 中复制 MCP 服务器配置。

nanobot supports [MCP](https://modelcontextprotocol.io/) — connect external tool servers and use them as native agent tools.

nanobot 支持 [MCP](https://modelcontextprotocol.io/) — 连接外部工具服务器并将其用作原生代理工具。

Add MCP servers to your `config.json`:

将 MCP 服务器添加到您的 `config.json` 中：

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
      },
      "my-remote-mcp": {
        "url": "https://example.com/mcp/",
        "headers": {
          "Authorization": "Bearer xxxxx"
        }
      }
    }
  }
}
```

Two transport modes are supported:

支持两种传输模式：

| Mode | Config | Example |
|------|--------|---------|
| **Stdio** | `command` + `args` | Local process via `npx` / `uvx` |
| **HTTP** | `url` + `headers` (optional) | Remote endpoint (`https://mcp.example.com/sse`) |

| 模式 | 配置 | 示例 |
|------|--------|---------|
| **Stdio** | `command` + `args` | 通过 `npx` / `uvx` 启动的本地进程 |
| **HTTP** | `url` + `headers`（可选） | 远程端点 (`https://mcp.example.com/sse`) |

> [!IMPORTANT]
> HTTP/SSE MCP URLs are validated before probing or connecting, and every outgoing MCP HTTP request is validated again before redirects are followed. `localhost`, `127.0.0.1`, RFC1918/private IPs, CGNAT/Tailscale ranges, link-local addresses, and cloud metadata endpoints are blocked by default. This can break previously working local or private HTTP MCP configs until the endpoint is explicitly allowed with `tools.ssrfWhitelist`, preferably with a single-host CIDR such as `127.0.0.1/32`, `::1/128`, or `192.168.1.50/32`. Stdio MCP servers are not affected.

> [!IMPORTANT]
> HTTP/SSE MCP URL 会在探测或连接之前进行验证，并且每次发出的 MCP HTTP 请求在跟随重定向之前也会再次验证。默认情况下，`localhost`、`127.0.0.1`、RFC1918/私有 IP、CGNAT/Tailscale 范围、链路本地地址和云元数据端点均被阻止。这可能会中断之前可用的本地或私有 HTTP MCP 配置，直到使用 `tools.ssrfWhitelist` 明确允许该端点，最好使用单主机 CIDR，如 `127.0.0.1/32`、`::1/128` 或 `192.168.1.50/32`。Stdio MCP 服务器不受影响。

Use `toolTimeout` to override the default 30s per-call timeout for slow servers:

使用 `toolTimeout` 来覆盖慢速服务器的默认每调用 30 秒超时：

```json
{
  "tools": {
    "mcpServers": {
      "my-slow-server": {
        "url": "https://example.com/mcp/",
        "toolTimeout": 120
      }
    }
  }
}
```

Use `enabledTools` to register only a subset of tools from an MCP server:

使用 `enabledTools` 来仅注册 MCP 服务器的子集工具：

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"],
        "enabledTools": ["read_file", "mcp_filesystem_write_file"]
      }
    }
  }
}
```

`enabledTools` accepts either the raw MCP tool name (for example `read_file`) or the wrapped nanobot tool name (for example `mcp_filesystem_write_file`).

`enabledTools` 接受原始 MCP 工具名称（例如 `read_file`）或包装后的 nanobot 工具名称（例如 `mcp_filesystem_write_file`）。

- Omit `enabledTools`, or set it to `["*"]`, to register all capabilities (tools, resources, and prompts).
- Set `enabledTools` to `[]` to register no tools from that server. Resources and prompts are also skipped, since they have no per-name filter.
- Set `enabledTools` to a non-empty list of names to register only those tools — resources and prompts are not registered.

- 省略 `enabledTools`，或将其设置为 `["*"]`，以注册所有功能（工具、资源和提示）。
- 将 `enabledTools` 设置为 `[]` 以从该服务器注册零个工具。资源和提示也将被跳过，因为它们没有按名称过滤。
- 将 `enabledTools` 设置为非空名称列表，以仅注册那些工具 — 资源和提示不会被注册。

MCP tools are automatically discovered and registered on startup. The LLM can use them alongside built-in tools — no extra configuration needed.

MCP 工具会在启动时自动发现和注册。LLM 可以将它们与内置工具一起使用 —— 无需额外配置。




## Security

## 安全

> [!TIP]
> For production deployments, set both `"restrictToWorkspace": true` and `"tools.exec.sandbox": "bwrap"` in your config. `restrictToWorkspace` enables nanobot's application-level workspace guards; `tools.exec.sandbox` provides process-level isolation for shell commands.

> [!TIP]
> 对于生产环境部署，请在配置中同时设置 `"restrictToWorkspace": true` 和 `"tools.exec.sandbox": "bwrap"`。`restrictToWorkspace` 启用 nanobot 的应用级工作区保护；`tools.exec.sandbox` 为 shell 命令提供进程级隔离。

For API keys, tokens, and other secrets, see [Environment Variables for Secrets](#environment-variables-for-secrets) — avoid storing them directly in `config.json`.

对于 API 密钥、令牌和其他密钥，请参阅 [环境变量用于密钥](#环境变量用于密钥) —— 避免直接将它们存储在 `config.json` 中。

| Option | Default | Description |
|--------|---------|-------------|
| `tools.restrictToWorkspace` | `false` | When `true`, enables nanobot's application-level workspace guards for workspace-aware tools. File tools resolve paths under the active workspace; selected internal roots can be added as read-only or explicitly write-enabled roots, and media uploads are read-only by default. Shell execution rejects workspace-external `working_dir` values and applies best-effort command path checks, but this is not an OS sandbox. |
| `tools.exec.sandbox` | `""` | Sandbox backend for shell commands. Set to `"bwrap"` to wrap exec calls in a [bubblewrap](https://github.com/containers/bubblewrap) sandbox — the process can only see the workspace (read-write) and media directory (read-only); config files and API keys are hidden. Automatically enables workspace restriction for file tools. **Linux only** — requires `bwrap` installed (`apt install bubblewrap`; pre-installed in the Docker image). Not available on macOS or Windows (bwrap depends on Linux kernel namespaces). |
| `tools.exec.enable` | `true` | When `false`, the shell `exec` tool is not registered at all. Use this to completely disable shell command execution. |
| `tools.exec.timeout` | `60` | Default hard timeout in seconds for shell commands. Config values may exceed the per-call tool cap; set `0` to disable the hard timeout for trusted long-running commands. |
| `tools.exec.pathPrepend` | `""` | Extra directories to prepend to `PATH` when running shell commands. Use this when configured tools should win executable lookup precedence, such as a Python virtual environment's `bin` or `Scripts` directory. |
| `tools.exec.pathAppend` | `""` | Extra directories to append to `PATH` when running shell commands (e.g. `/usr/sbin` for `ufw`). |
| `tools.webuiAllowRemotePackageInstall` | `false` | When `false`, the WebUI can install missing optional packages only from a browser opened on the same machine as nanobot. Set to `true` only when a trusted remote admin is allowed to install Python packages into this nanobot environment. |
| `tools.ssrfWhitelist` | `[]` | CIDR ranges exempted from the shared SSRF guard used by web fetches and HTTP/SSE MCP connections. Prefer exact host CIDRs such as `192.168.1.50/32`; broad ranges increase SSRF exposure. |
| `channels.*.allowFrom` | omitted | Access control per channel. Omit to use pairing-only mode; set `["*"]` to allow everyone; or list specific user IDs. See [Pairing](#pairing) for details. |

| 选项 | 默认值 | 描述 |
|--------|---------|-------------|
| `tools.restrictToWorkspace` | `false` | 当为 `true` 时，为工作区感知工具启用 nanobot 的应用级工作区保护。文件工具在活动工作区下解析路径；选定的内部根目录可以添加为只读或显式写权限根目录，媒体上传默认为只读。Shell 执行拒绝工作区外部的 `working_dir` 值并应用尽力而为的命令路径检查，但这不是 OS 沙盒。 |
| `tools.exec.sandbox` | `""` | Shell 命令的沙盒后端。设置为 `"bwrap"` 可将 exec 调用包裹在 [bubblewrap](https://github.com/containers/bubblewrap) 沙盒中 —— 进程只能看到工作区（读写）和媒体目录（只读）；配置文件和 API 密钥被隐藏。自动为文件工具启用工作区限制。**仅限 Linux** —— 需要安装 `bwrap`（`apt install bubblewrap`；Docker 镜像中预装）。在 macOS 或 Windows 上不可用（bwrap 依赖 Linux 内核命名空间）。 |
| `tools.exec.enable` | `true` | 当为 `false` 时，shell `exec` 工具根本不会被注册。使用此选项可完全禁用 shell 命令执行。 |
| `tools.exec.timeout` | `60` | Shell 命令的默认硬超时时间（秒）。配置值可能超过每次调用的工具上限；对于可信的长运行命令，设置 `0` 可禁用硬超时。 |
| `tools.exec.pathPrepend` | `""` | 运行 shell 命令时添加到 `PATH` 的额外目录。当配置工具应优先于可执行文件查找时使用，例如 Python 虚拟环境的 `bin` 或 `Scripts` 目录。 |
| `tools.exec.pathAppend` | `""` | 运行 shell 命令时添加到 `PATH` 的额外目录（例如 `ufw` 的 `/usr/sbin`）。 |
| `tools.webuiAllowRemotePackageInstall` | `false` | 当为 `false` 时，WebUI 仅能从与 nanobot 位于同一台机器上的浏览器安装缺失的可选包。仅在允许受信任的远程管理员将 Python 包安装到此 nanobot 环境时，才设置为 `true`。 |
| `tools.ssrfWhitelist` | `[]` | 网络抓取和 HTTP/SSE MCP 连接使用的共享 SSRF 守卫中豁免的 CIDR 范围。优先使用精确主机 CIDR，如 `192.168.1.50/32`；范围过广会增加 SSRF 风险。 |
| `channels.*.allowFrom` | omitted | 按频道访问控制。省略以使用仅配对模式；设置为 `["*"]` 以允许所有人；或列出特定的用户 ID。详情请参阅 [配对](#pairing)。 |

**Docker security**: The official Docker image runs as a non-root user (`nanobot`, UID 1000) with bubblewrap pre-installed. When using `docker-compose.yml`, the container drops all Linux capabilities except `SYS_ADMIN` (required for bwrap's namespace isolation).

**Docker 安全**：官方 Docker 镜像以非 root 用户（`nanobot`，UID 1000）运行，并预装了 bubblewrap。使用 `docker-compose.yml` 时，容器将丢弃除 `SYS_ADMIN`（bwrap 命名空间隔离所需）之外的所有 Linux 能力。


## Pairing

## 配对

Pairing lets users get access to the bot through a simple code exchange — no config editing required. This works for both new users and existing users connecting from a new channel (e.g. someone already approved on Telegram now setting up Discord).

配对允许用户通过简单的代码交换获得机器人的访问权限 —— 无需编辑配置。这适用于新用户以及在从新频道连接的现有用户（例如，在 Telegram 上已获批准的用户现在设置 Discord）。

### How it works

### 工作原理

1. A user sends a DM to the bot on a pairing-capable channel where they aren't yet approved. This includes Telegram, Discord, WeChat, and channels such as Slack or Mattermost when their DM policy is set to `allowlist`.
2. The bot replies with a pairing code (like `ABCD-EFGH`) and tells them to forward it to you.
3. You approve the code:

1. 用户在尚未批准其的配对频道上向机器人发送 DM。这包括 Telegram、Discord、微信以及当其 DM 策略设置为 `allowlist` 时的 Slack 或 Mattermost 等频道。
2. 机器人用配对代码（如 `ABCD-EFGH`）回复并告诉他们将代码转发给你。
3. 你批准代码：

```text
/pairing approve ABCD-EFGH
```

4. The user can now chat with the bot normally.

4. 用户现在可以正常与机器人聊天。

Pairing only works in **DMs** — unapproved users in group chats are silently ignored.

配对仅在 **DM** 中有效 —— 组聊中的未批准用户会被静默忽略。

### Pairing-only mode

### 仅配对模式

By default, if you don't set `allowFrom`, pairing-capable channels can issue a pairing code when an unapproved user DMs the bot. This means you can skip `allowFrom` entirely and manage access through pairing:

默认情况下，如果你未设置 `allowFrom`，配对频道在未批准的用户向机器人发送 DM 时可以签发配对代码。这意味着你可以完全跳过 `allowFrom` 并通过配对管理访问权限：

```json
{
  "channels": {
    "telegram": {
      "enabled": true
    }
  }
}
```

Slack and Mattermost DMs are open by default. To use pairing there, set the
channel's `dm.policy` to `"allowlist"` and leave `dm.allowFrom` empty until you
approve users:

Slack 和 Mattermost DM 默认是开放的。要在那里使用配对，请将
频道的 `dm.policy` 设置为 `"allowlist"` 并将 `dm.allowFrom` 留空，直到你
批准用户：

```json
{
  "channels": {
    "slack": {
      "enabled": true,
      "dm": { "policy": "allowlist" }
    }
  }
}
```

If you prefer to allow everyone without approval:

如果你希望不经批准就允许所有人：

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "allowFrom": ["*"]
    }
  }
}
```

### Managing access

### 管理访问权限

| Command | What it does |
|---------|-------------|
| `/pairing` | Show all pending pairing requests |
| `/pairing approve <code>` | Approve a request — the sender can now chat |
| `/pairing deny <code>` | Reject a pending request |
| `/pairing revoke <user_id>` | Remove a previously approved user from the current channel |
| `/pairing revoke <channel> <user_id>` | Remove a user from a specific channel |

| 命令 | 功能 |
|---------|-------------|
| `/pairing` | 显示所有待处理的配对请求 |
| `/pairing approve <code>` | 批准请求 —— 发送者现在可以聊天 |
| `/pairing deny <code>` | 拒绝待处理请求 |
| `/pairing revoke <user_id>` | 从当前频道移除之前批准的用户 |
| `/pairing revoke <channel> <user_id>` | 从特定频道移除用户 |

You can find user IDs in the output of `/pairing list`.

你可以在 `/pairing list` 的输出中找到用户 ID。

From the terminal:

从终端：

```bash
nanobot agent -m "/pairing list"
nanobot agent -m "/pairing approve ABCD-EFGH"
```


## Gateway Heartbeat

## 网关心跳

The gateway can run a protected heartbeat cron job that periodically checks `HEARTBEAT.md` in the active workspace. This is enabled by default when you run `nanobot gateway`.

网关可以运行受保护的心跳定时作业，定期检查活动工作区中的 `HEARTBEAT.md`。当你运行 `nanobot gateway` 时默认启用此项。

```json
{
  "gateway": {
    "heartbeat": {
      "enabled": true,
      "intervalS": 1800,
      "keepRecentMessages": 8
    }
  }
}
```

If `HEARTBEAT.md` has tasks under `## Active Tasks`, the agent executes them and sends only useful/actionable results to the most recently active chat target. If the file has no active tasks, or the result is routine with nothing useful to report, the heartbeat is skipped silently.

如果 `HEARTBEAT.md` 在 `## Active Tasks` 下有任务，代理会执行它们并将仅包含有用/可操作的 结果发送到最近活跃的聊天目标。如果文件没有活跃任务，或者结果是例行的没有有用的报告，心跳会被静默跳过。

This is intentionally different from user-created cron jobs. A cron job created with the `cron` tool runs as a scheduled turn in its origin chat/session and normally delivers the result back to that channel. Use `HEARTBEAT.md` for recurring background checks that should not notify the user on every run.

这故意与用户创建的定时作业不同。使用 `cron` 工具创建的定时作业在其来源聊天/会话中作为计划轮次运行，通常将结果发回该频道。对于每次运行都不应通知用户的重复后台检查，请使用 `HEARTBEAT.md`。

The heartbeat job is backed by the same cron service as user-created reminders. It is stored under the active workspace (`<workspace>/cron/jobs.json`) and shows up in `cron(action="list")` as `heartbeat`, but it is system-managed and cannot be removed with the `cron` tool. Disable it through config and restart the gateway if you do not want periodic heartbeat checks.

心跳作业由与用户创建的提醒相同的定时服务支持。它存储在活动工作区（`<workspace>/cron/jobs.json`）下，并在 `cron(action="list")` 中显示为 `heartbeat`，但它是系统管理的，无法使用 `cron` 工具移除。如果不想进行周期性的心跳检查，请通过配置禁用它并重启网关。

| Option | Default | Description |
|--------|---------|-------------|
| `gateway.heartbeat.enabled` | `true` | Register the built-in heartbeat cron job on gateway startup. |
| `gateway.heartbeat.intervalS` | `1800` | Seconds between heartbeat checks. |
| `gateway.heartbeat.keepRecentMessages` | `8` | Number of recent heartbeat-session messages to retain after each run. |
| `gateway.restartMode` | `auto` | Restart strategy for `/restart`: `auto` uses `spawn` on Windows foreground runs and `exec` elsewhere. Use `exit` with Windows service wrappers such as WinSW or nssm so the service manager owns the restart. |

| 选项 | 默认值 | 描述 |
|--------|---------|-------------|
| `gateway.heartbeat.enabled` | `true` | 在网关启动时注册内置心跳 cron 任务。 |
| `gateway.heartbeat.intervalS` | `1800` | 心跳检查之间的秒数。 |
| `gateway.heartbeat.keepRecentMessages` | `8` | 每次运行后保留的最近心跳会话消息数量。 |
| `gateway.restartMode` | `auto` | `/restart` 的重启策略：`auto` 在 Windows 前台运行时使用 `spawn`，其他地方使用 `exec`。使用带有 Windows 服务包装器（如 WinSW 或 nssm）的 `exit`，以便服务管理器拥有重启权。 |

### Custom heartbeat evaluator prompt

### 自定义心跳评估器提示

The notification gate runs on a built-in system prompt. Advanced users can override it, but you rarely need to — it's strongly advised to first read the evaluator code and the default `evaluator.md`. To override, drop your prompt at `<workspace>/prompts/evaluator.md`. It must still instruct the model to call the `evaluate_notification` tool; otherwise the gate fails closed and stays silent.

通知网关运行在内置系统提示之上。高级用户可以覆盖它，但很少需要 — 强烈建议先阅读评估器代码和默认的 `evaluator.md`。要覆盖，请将提示放在 `<workspace>/prompts/evaluator.md`。它仍必须指示模型调用 `evaluate_notification` 工具；否则网关将失败并保持静默。


## Subagent Concurrency

## 子代理并发

By default, nanobot only allows one spawned subagent at a time. When the limit is reached, the `spawn` tool returns an error so the agent can decide to wait or rearrange its work. This protects local LLM servers from loading multiple KV caches at once. If your provider can handle more parallel work, raise the limit:

默认情况下，nanobot 只允许同时存在一个生成的子代理。达到限制时，`spawn` 工具返回一个错误，以便代理可以决定等待或重新安排其工作。这可以防止本地 LLM 服务器同时加载多个 KV 缓存。如果您的提供商可以处理更多并行工作，请提高限制：

```json
{
  "agents": {
    "defaults": {
      "maxConcurrentSubagents": 2
    }
  }
}
```

Subagents also stop immediately when one of their tools returns an execution error. That default keeps failures visible to the parent agent. If your subagent workflows use tools that can fail transiently and should be retried or worked around by the model, disable hard-stop behavior:

当其工具之一返回执行错误时，子代理也会立即停止。该默认设置使失败对父代理可见。如果您的子代理工作流使用可以暂时失败且应该重试或由模型绕过的工具，请禁用硬停止行为：

```json
{
  "agents": {
    "defaults": {
      "failOnToolError": false
    }
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `agents.defaults.maxConcurrentSubagents` | `1` | Maximum number of spawned subagents that may run at the same time. Attempts to spawn beyond this limit return an error. |
| `agents.defaults.failOnToolError` | `true` | Stop a spawned subagent when a tool execution fails. Set to `false` to return tool errors to the subagent model so it can recover within the same run. |

| 选项 | 默认值 | 描述 |
|--------|---------|-------------|
| `agents.defaults.maxConcurrentSubagents` | `1` | 可能同时运行的最大生成子代理数量。超过此限制的生成尝试将返回错误。 |
| `agents.defaults.failOnToolError` | `true` | 当工具执行失败时停止生成的子代理。设置为 `false` 可将工具错误返回给子代理模型，以便它可以在同一运行中恢复。 |


## Auto Compact

## 自动压缩

When a user is idle for longer than a configured threshold, nanobot **proactively** compresses the older part of the session context into a summary while keeping a recent legal suffix of live messages. This reduces token cost and first-token latency when the user returns — instead of re-processing a long stale context with an expired KV cache, the model receives a compact summary, the most recent live context, and fresh input.

当用户空闲时间超过配置的阈值时，nanobot **主动** 将会话上下文的较旧部分压缩成摘要，同时保留最近合法的实时消息后缀。这减少了用户返回时的令牌成本和首令牌延迟——而不是使用已过期的 KV 缓存重新处理长时间的不活跃上下文，模型接收的是紧凑摘要、最新的实时上下文和新鲜的输入。

```json
{
  "agents": {
    "defaults": {
      "idleCompactAfterMinutes": 15
    }
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `agents.defaults.idleCompactAfterMinutes` | `15` | Minutes of idle time before auto-compaction starts. Set to `0` to disable. The default is close to a typical LLM KV cache expiry window, so stale sessions get compacted before the user returns. |

| 选项 | 默认值 | 描述 |
|--------|---------|-------------|
| `agents.defaults.idleCompactAfterMinutes` | `15` | 自动压缩开始前的空闲时间（分钟）。设置为 `0` 以禁用。默认值接近典型的 LLM KV 缓存过期窗口，因此在用户返回之前不活跃的会话会被压缩。 |

`sessionTtlMinutes` remains accepted as a legacy alias for backward compatibility, but `idleCompactAfterMinutes` is the preferred config key going forward.

`sessionTtlMinutes` 仍作为向后兼容性的遗留别名被接受，但 `idleCompactAfterMinutes` 是后续的首选配置键。

How it works:
1. **Idle detection**: On each idle tick (~1 s), checks all sessions for expiration.
2. **Background compaction**: Idle sessions summarize the older live prefix via LLM and keep the most recent legal suffix (currently 8 messages).
3. **Summary injection**: When the user returns, the summary is injected as runtime context (one-shot, not persisted) alongside the retained recent suffix.
4. **Restart-safe resume**: The summary is also mirrored into session metadata so it can still be recovered after a process restart.

工作原理：
1. **空闲检测**：在每次空闲滴答（约 1 秒）时，检查所有会话的过期情况。
2. **后台压缩**：空闲会话通过 LLM 汇总较旧的实时前缀，并保留最近合法的后缀（当前为 8 条消息）。
3. **摘要注入**：当用户返回时，摘要被注入为运行时上下文（一次性，不持久化）并附带保留的最近后缀。
4. **重启安全恢复**：摘要也被镜像到会话元数据中，以便在进程重启后仍能恢复。

> [!NOTE]
> Mental model: "summarize older context, keep the freshest live turns, **and overwrite the session file with the compact form.**" It is not a full `session.clear()`, but it is a write — not a soft cursor move.
>
> Concretely, auto compact rewrites `sessions/<key>.jsonl` in place: older messages (including their structured `tool_calls` / `tool_call_id` / `reasoning_content`) are replaced by just the retained recent suffix (currently 8 messages), while the archived prefix is preserved only as a plain-text summary appended to `memory/history.jsonl` (or a `[RAW] ...` flattened dump if LLM summarization fails). The original structured JSON of those turns is no longer recoverable from the session file.
>
> This differs from the **token-driven soft consolidation** that fires when a prompt exceeds the context budget: that path only advances an internal `last_consolidated` cursor and leaves the session file untouched, so the raw tool-call trail stays on disk and can still be replayed or audited. If you rely on that trail for debugging or auditing, set `idleCompactAfterMinutes` to `0` and let only the token-driven path run.

> [!NOTE]
> 心智模型：“总结较旧的上下文，保留最新鲜的实时轮次，**并覆盖会话文件为紧凑形式。**” 这不是完整的 `session.clear()`，但这是一个写入操作——而不是软光标移动。
>
> 具体来说，自动压缩会就地重写 `sessions/<key>.jsonl`：较旧的消息（包括其结构化的 `tool_calls` / `tool_call_id` / `reasoning_content`）被仅保留的最近后缀（当前为 8 条消息）替换，而归档的前缀仅作为纯文本摘要追加到 `memory/history.jsonl`（或如果 LLM 汇总失败则为 `[RAW] ...` 扁平化转储）。这些轮次的原始结构化 JSON 不再可以从会话文件中恢复。
>
> 这与触发提示超过上下文预算时的**基于令牌的软合并**不同：该路径仅推进内部 `last_consolidated` 光标并保持会话文件不变，因此原始工具调用轨迹保持在磁盘上并且仍然可以回放或审计。如果您依赖该轨迹进行调试或审计，请将 `idleCompactAfterMinutes` 设置为 `0` 并仅运行基于令牌的路径。

## Timezone

## 时区

Time is context. Context should be precise.

时间是上下文。上下文应当精确。

By default, nanobot uses `UTC` for runtime time context. If you want the agent to think in your local time, set `agents.defaults.timezone` to a valid [IANA timezone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones):

默认情况下，nanobot 在运行时时间上下文中使用 `UTC`。如果您希望代理使用您的本地时间思考，请将 `agents.defaults.timezone` 设置为有效的 [IANA 时区名称](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)：

```json
{
  "agents": {
    "defaults": {
      "timezone": "Asia/Shanghai"
    }
  }
}
```

This affects runtime time strings shown to the model, such as runtime context. It also becomes the default timezone for cron schedules when a cron expression omits `tz`, and for one-shot `at` times when the ISO datetime has no explicit offset.

这会影响显示给模型的运行时时间字符串，例如运行时上下文。它还成为 cron 调度表的默认时区，当 cron 表达式省略 `tz` 时，以及当 ISO 日期时间没有显式偏移量时的单次 `at` 时间。

Common examples: `UTC`, `America/New_York`, `America/Los_Angeles`, `Europe/London`, `Europe/Berlin`, `Asia/Tokyo`, `Asia/Shanghai`, `Asia/Singapore`, `Australia/Sydney`.

常见示例：`UTC`、`America/New_York`、`America/Los_Angeles`、`Europe/London`、`Europe/Berlin`、`Asia/Tokyo`、`Asia/Shanghai`、`Asia/Singapore`、`Australia/Sydney`。

> Need another timezone? Browse the full [IANA Time Zone Database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

> 需要另一个时区？浏览完整的 [IANA 时区数据库](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)。

## Unified Session

## 统一会话

By default, each channel × chat ID combination gets its own session. If you use nanobot across multiple channels (e.g. Telegram + Discord + CLI) and want them to share the same conversation, enable `unifiedSession`:

默认情况下，每个通道 × 聊天 ID 组合都有其自己的会话。如果您在多个通道（例如 Telegram + Discord + CLI）上使用 nanobot 并希望它们共享同一对话，请启用 `unifiedSession`：

```json
{
  "agents": {
    "defaults": {
      "unifiedSession": true
    }
  }
}
```

When enabled, all incoming messages — regardless of which channel they arrive on — are routed into a single shared session. Switching from Telegram to Discord (or any other channel) continues the same conversation seamlessly.

启用后，所有传入的消息——无论它们来自哪个通道——都被路由到单个共享会话。从 Telegram 切换到 Discord（或任何其他通道）可以无缝地继续相同的对话。

| Behavior | `false` (default) | `true` |
|----------|-------------------|--------|
| Session key | `channel:chat_id` | `unified:default` |
| Cross-channel continuity | No | Yes |
| `/new` clears | Current channel session | Shared session |
| `/stop` finds tasks | By channel session | By shared session |
| Existing `session_key_override` (e.g. Telegram thread) | Respected | Still respected — not overwritten |

| 行为 | `false`（默认） | `true` |
|----------|-------------------|--------|
| 会话密钥 | `channel:chat_id` | `unified:default` |
| 跨通道连续性 | 否 | 是 |
| `/new` 清除 | 当前通道会话 | 共享会话 |
| `/stop` 查找任务 | 按通道会话 | 按共享会话 |
| 现有 `session_key_override`（例如 Telegram 线程） | 尊重 | 仍然尊重——不被覆盖 |

> This is designed for single-user, multi-device setups. It is **off by default** — existing users see zero behavior change.

> 这旨在用于单用户、多设备设置。它默认为 **关闭** —— 现有用户看不到任何行为变化。

## Disabled Skills

## 已禁用的技能

nanobot ships with built-in skills, and your workspace can also define custom skills under `skills/`. If you want to hide specific skills from the agent, set `agents.defaults.disabledSkills` to a list of skill directory names:

nanobot 附带内置技能，您的 workspace 也可以在 `skills/` 下定义自定义技能。如果您想将特定技能从 agent 中隐藏，请将 `agents.defaults.disabledSkills` 设置为技能目录名称的列表：

```json
{
  "agents": {
    "defaults": {
      "disabledSkills": ["github", "weather"]
    }
  }
}
```

Disabled skills are excluded from the main agent's skill summary, from always-on skill injection, and from subagent skill summaries. This is useful when some bundled skills are unnecessary for your deployment or should not be exposed to end users.

禁用的技能将从主 agent 的技能摘要中排除，从不开启的技能注入中排除，以及从子 agent 的技能摘要中排除。这适用于某些打包的技能在您的部署中是不必要的，或者不应暴露给最终用户的情况。

| Option | Default | Description |
|--------|---------|-------------|
| `agents.defaults.disabledSkills` | `[]` | List of skill directory names to exclude from loading. Applies to both built-in skills and workspace skills. |

| 选项 | 默认值 | 描述 |
|--------|---------|-------------|
| `agents.defaults.disabledSkills` | `[]` | 要从加载中排除的技能目录名称列表。适用于内置技能和 workspace 技能。 |

## Tool Hint Max Length

## 工具提示最大长度

Tool hints are the short progress messages shown when the agent calls tools (e.g. `$ cd …/project && npm test`). By default, these are truncated at 40 characters, which can make long commands hard to read.

工具提示是 agent 调用工具时显示的简短进度消息（例如 `$ cd …/project && npm test`）。默认情况下，这些消息被截断为 40 个字符，这可能会使长命令难以阅读。

Set `agents.defaults.toolHintMaxLength` to control the truncation threshold:

设置 `agents.defaults.toolHintMaxLength` 以控制截断阈值：

```json
{
  "agents": {
    "defaults": {
      "toolHintMaxLength": 120
    }
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `agents.defaults.toolHintMaxLength` | `40` | Maximum characters for tool hint display. Range: 20–500. Higher values show more of the command or path; lower values keep hints compact. |

| 选项 | 默认值 | 描述 |
|--------|---------|-------------|
| `agents.defaults.toolHintMaxLength` | `40` | 工具提示显示的最大字符数。范围：20–500。较高的值会显示更多命令或路径；较低的值会保持提示简洁。 |
