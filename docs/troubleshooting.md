# Troubleshooting

# 故障排查

Use this page to isolate where a failure lives. Start with the smallest surface that proves the most: local CLI first, then gateway, then WebUI or chat apps.

使用此页面来隔离故障所在的层级。从能证明最多的最小范围开始：本地 CLI 优先，然后是 gateway，接着是 WebUI 或聊天应用。

## Fast Diagnosis Order

## 快速诊断顺序

Run these in order:

按此顺序运行：

```bash
nanobot --version
nanobot status
nanobot agent -m "Hello!"
```

Then, only if the CLI works:

然后，仅当 CLI 工作正常时：

```bash
nanobot gateway
```

This separates failures into layers:

这会将故障分为若干层：

| Layer | What it proves |
|---|---|
| `nanobot --version` | Install and shell command discovery |
| `nanobot status` | Config path, workspace path, active model, and provider summary |
| `nanobot agent -m "Hello!"` | Config loading, provider/model access, workspace writes, and agent loop |
| `nanobot gateway` | Channel startup, cron system jobs, heartbeat, WebUI/WebSocket, and health endpoint |

| Layer | What it proves |
|---|---|
| `nanobot --version` | Install and shell command discovery |
| `nanobot status` | Config path, workspace path, active model, and provider summary |
| `nanobot agent -m "Hello!"` | Config loading, provider/model access, workspace writes, and agent loop |
| `nanobot gateway` | Channel startup, cron system jobs, heartbeat, WebUI/WebSocket, and health endpoint |

If `nanobot agent -m "Hello!"` fails, fix that before debugging WebUI, Telegram, Discord, Docker, systemd, or any chat app.

如果 `nanobot agent -m "Hello!"` 失败，在调试 WebUI、Telegram、Discord、Docker、systemd 或任何聊天应用之前，先修复它。

## How to Read `nanobot status`

## 如何阅读 `nanobot status`

`nanobot status` does not call a model. It only checks whether nanobot can find the selected config, selected workspace, active model or preset, and provider setup summary.

`nanobot status` 不会调用模型。它仅检查 nanobot 是否能找到所选配置、所选工作区、活动模型或预设，以及提供程序设置摘要。

The output has this shape:

输出具有以下结构：

```text
nanobot Status

Config: /path/to/config.json ✓
Workspace: /path/to/workspace ✓
Model: provider/model-name (preset: primary)
Provider A: not set
Provider B: ✓
Local Provider: ✓ http://localhost:11434/v1
OAuth Provider: ✓ (OAuth)
```

Read it like this:

像这样阅读：

| Line | Good sign | What to do if it looks wrong |
|---|---|---|
| `Config` | It points to the config file you meant to use and shows `✓`. | Run `nanobot onboard`, or pass `--config` to `nanobot agent`, `gateway`, or `serve` when testing a non-default instance. |
| `Workspace` | It points to the workspace you meant to use and shows `✓`. | Run `nanobot onboard`, create the folder, fix permissions, or pass `--workspace` on commands that support it. |
| `Model` | It shows the active model or the preset name you expect. | Set `agents.defaults.modelPreset` to the intended preset, or check `/model` if you changed models during a chat session. |
| Provider rows | The provider used by the active preset shows `✓`, an OAuth marker, or a local URL. | Configure only the active provider first. It is normal for unused providers to say `not set`. |

| Line | Good sign | What to do if it looks wrong |
|---|---|---|
| `Config` | It points to the config file you meant to use and shows `✓`. | Run `nanobot onboard`, or pass `--config` to `nanobot agent`, `gateway`, or `serve` when testing a non-default instance. |
| `Workspace` | It points to the workspace you meant to use and shows `✓`. | Run `nanobot onboard`, create the folder, fix permissions, or pass `--workspace` on commands that support it. |
| `Model` | It shows the active model or the preset name you expect. | Set `agents.defaults.modelPreset` to the intended preset, or check `/model` if you changed models during a chat session. |
| Provider rows | The provider used by the active preset shows `✓`, an OAuth marker, or a local URL. | Configure only the active provider first. It is normal for unused providers to say `not set`. |

If `nanobot status` looks right but `nanobot agent -m "Hello!"` fails, the install and config paths are probably fine. Continue with [Provider and Model Problems](#provider-and-model-problems).

如果 `nanobot status` 看起来正确，但 `nanobot agent -m "Hello!"` 失败，那么安装和配置路径可能是正常的。请继续阅读 [Provider and Model Problems](#provider-and-model-problems)。

## Installation Problems

## 安装问题

Use the same Python command for install checks and module fallback. On macOS/Linux that may be `python3`; on Windows it may be `python` or `py`.

在安装检查和模块回退时使用相同的 Python 命令。在 macOS/Linux 上可能是 `python3`；在 Windows 上可能是 `python` 或 `py`。

| Symptom | Check |
|---|---|
| `python: command not found` | Try `python3 --version` on macOS/Linux or `py --version` on Windows. Then replace `python` in docs commands with the command that worked. |
| `curl: command not found` | The macOS/Linux one-command installer could not download the script. Install curl, or use a manual isolated install such as `uv tool install nanobot-ai` or `pipx install nanobot-ai`. |
| `irm` is not recognized | PowerShell could not run the download helper. Use manual install: `uv tool install nanobot-ai`, `pipx install nanobot-ai`, or `py -m pip install nanobot-ai` inside an environment you control. |
| Could not download `raw.githubusercontent.com` | Your network, proxy, or firewall blocked the installer script download. Use manual install from PyPI, or configure your proxy and rerun the command. |
| `nanobot: command not found` | Use the module form, for example `python -m nanobot ...`, `python3 -m nanobot ...`, or `py -m nanobot ...`. Reinstall with the same Python command, or add that Python's scripts directory to `PATH`. |
| `No module named nanobot` | You are running a different Python than the one used for installation. Run `python -m pip show nanobot-ai`, `python3 -m pip show nanobot-ai`, or `py -m pip show nanobot-ai`, matching the command that installed nanobot. |
| `pip is not available` | When the installer uses a virtual environment, it tries `python -m ensurepip --upgrade`. If that fails, install pip for that Python, or use a Python installer/distribution that includes pip. |
| `externally-managed-environment` | Your system Python blocks global pip installs. Use the one-command installer, `uv tool install nanobot-ai`, `pipx install nanobot-ai`, or create a virtual environment; do not add `--break-system-packages` for nanobot. |
| Installer chose the wrong Python | Set `PYTHON` before running the installer, such as `curl -fsSL https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.sh | PYTHON=python3 sh` or `$env:PYTHON="py"` before the PowerShell command. |
| Editable source install does not update | From the repo root, run `python -m pip install -e .` again with the Python command used for development, then check `python -m nanobot --version` or `nanobot --version`. |
| WebUI build tools missing | They are only needed for WebUI development. Packaged installs already include the WebUI bundle. |

| Symptom | Check |
|---|---|
| `python: command not found` | Try `python3 --version` on macOS/Linux or `py --version` on Windows. Then replace `python` in docs commands with the command that worked. |
| `curl: command not found` | The macOS/Linux one-command installer could not download the script. Install curl, or use a manual isolated install such as `uv tool install nanobot-ai` or `pipx install nanobot-ai`. |
| `irm` is not recognized | PowerShell could not run the download helper. Use manual install: `uv tool install nanobot-ai`, `pipx install nanobot-ai`, or `py -m pip install nanobot-ai` inside an environment you control. |
| Could not download `raw.githubusercontent.com` | Your network, proxy, or firewall blocked the installer script download. Use manual install from PyPI, or configure your proxy and rerun the command. |
| `nanobot: command not found` | Use the module form, for example `python -m nanobot ...`, `python3 -m nanobot ...`, or `py -m nanobot ...`. Reinstall with the same Python command, or add that Python's scripts directory to `PATH`. |
| `No module named nanobot` | You are running a different Python than the one used for installation. Run `python -m pip show nanobot-ai`, `python3 -m pip show nanobot-ai`, or `py -m pip show nanobot-ai`, matching the command that installed nanobot. |
| `pip is not available` | When the installer uses a virtual environment, it tries `python -m ensurepip --upgrade`. If that fails, install pip for that Python, or use a Python installer/distribution that includes pip. |
| `externally-managed-environment` | Your system Python blocks global pip installs. Use the one-command installer, `uv tool install nanobot-ai`, `pipx install nanobot-ai`, or create a virtual environment; do not add `--break-system-packages` for nanobot. |
| Installer chose the wrong Python | Set `PYTHON` before running the installer, such as `curl -fsSL https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.sh | PYTHON=python3 sh` or `$env:PYTHON="py"` before the PowerShell command. |
| Editable source install does not update | From the repo root, run `python -m pip install -e .` again with the Python command used for development, then check `python -m nanobot --version` or `nanobot --version`. |
| WebUI build tools missing | They are only needed for WebUI development. Packaged installs already include the WebUI bundle. |

## Config Problems

## 配置问题

Default config path:

默认配置路径：

```text
~/.nanobot/config.json
```

Default workspace path:

默认工作区路径：

```text
~/.nanobot/workspace/
```

`nanobot status` reads the default config unless you pass explicit paths. Use the same `--config` and `--workspace` across status checks and runtime commands when debugging multiple instances:

`nanobot status` 读取默认配置，除非你传递了显式路径。在调试多个实例时，请在状态检查和运行时命令中使用相同的 `--config` 和 `--workspace`：

```bash
nanobot status --config ./bot-a/config.json --workspace ./bot-a/workspace
nanobot agent --config ./bot-a/config.json --workspace ./bot-a/workspace -m "Hello"
nanobot gateway --config ./bot-a/config.json --workspace ./bot-a/workspace
```

Common config mistakes:

常见的配置错误：

| Symptom | Check |
|---|---|
| JSON parse error | Validate commas, braces, and quotes. Most docs examples are partial snippets to merge. |
| Unknown or missing provider | Use provider registry names such as `openrouter`, `anthropic`, `openai`, `ollama`, `vllm`, `lm_studio`, or define a custom OpenAI-compatible provider key under `providers` and reference that exact key from the active preset. |
| snake_case vs camelCase confusion | Both are accepted, but docs use camelCase because nanobot writes config with aliases such as `apiKey`, `modelPresets`, `intervalS`. |
| Environment variable error | `${VAR_NAME}` references are resolved at startup. Set the variable before running nanobot. |
| Edited config but behavior did not change | Restart `nanobot gateway`; long-running processes read config at startup. |

| Symptom | Check |
|---|---|
| JSON parse error | Validate commas, braces, and quotes. Most docs examples are partial snippets to merge. |
| Unknown or missing provider | Use provider registry names such as `openrouter`, `anthropic`, `openai`, `ollama`, `vllm`, `lm_studio`, or define a custom OpenAI-compatible provider key under `providers` and reference that exact key from the active preset. |
| snake_case vs camelCase confusion | Both are accepted, but docs use camelCase because nanobot writes config with aliases such as `apiKey`, `modelPresets`, `intervalS`. |
| Environment variable error | `${VAR_NAME}` references are resolved at startup. Set the variable before running nanobot. |
| Edited config but behavior did not change | Restart `nanobot gateway`; long-running processes read config at startup. |

To refresh missing defaults without overwriting existing settings, run:

要刷新缺失的默认值而不会覆盖现有设置，请运行：

```bash
nanobot onboard --refresh
```

For an interactive choice between resetting and refreshing, run `nanobot onboard` and choose the option that keeps current values and merges missing defaults.

要在重置和刷新之间进行交互式选择，请运行 `nanobot onboard` 并选择保留当前值并合并缺失默认值的选项。

## Provider and Model Problems

## 提供商和模型问题

First prove the provider in the CLI:

首先在 CLI 中证明提供商：

```bash
nanobot agent -m "Hello!"
```

Then compare your config against [`providers.md`](./providers.md).

然后将您的配置与 [`providers.md`](./providers.md) 进行比较。

If you need a known-good snippet instead of diagnosis, use [`provider-cookbook.md`](./provider-cookbook.md).

如果您需要一个已知良好的代码片段而不是进行诊断，请使用 [`provider-cookbook.md`](./provider-cookbook.md)。

| Symptom | Likely cause |
|---|---|
| 401, unauthorized, invalid API key | Key is missing, expired, pasted with whitespace, or under the wrong provider key. |
| Model not found | The model ID belongs to a different provider or gateway. |
| Provider cannot be inferred | Pin `modelPresets.<name>.provider` in the active preset instead of using `"auto"`. For legacy direct configs, pin `agents.defaults.provider`. |
| Local model connection refused | Ollama, vLLM, LM Studio, or another local server is not running, or `apiBase` points to the wrong port. |
| Bedrock validation error | Check AWS region, credentials, model access, model ID, and whether the model supports Converse. |
| OAuth provider fails | Run `nanobot provider login openai-codex --set-main` or `nanobot provider login github-copilot --set-main`. |
| Codex OAuth needs a proxy | Set `providers.openaiCodex.proxy` before running the login command. The proxy applies to login, token refresh, and Codex API requests. |
| Codex login runs on a remote/headless machine | Open the printed URL in a local browser, then paste the final `http://localhost:1455/auth/callback?...` URL back into the terminal. |
| Codex login runs in Docker | Start the container with `docker run -it` so the OAuth flow has an interactive terminal. |
| Codex says a model is not supported with a ChatGPT account | Use provider `openai_codex` with a Codex model such as `openai-codex/gpt-5.6-sol`. Do not use the direct-API `openai/...` prefix with Codex OAuth. |
| Config says `providers.openai_codex` conflicts with the built-in provider | Under `providers`, keep only the canonical `openaiCodex` settings key and remove a duplicate `openai_codex` key. A model preset's `provider` value remains `openai_codex`. |

| 症状 | 可能的原因 |
|---|---|
| 401、未授权、无效的 API 密钥 | 密钥缺失、已过期、粘贴时包含空格，或属于错误的提供商密钥。 |
| 找不到模型 | 模型 ID 属于不同的提供商或网关。 |
| 无法推断提供商 | 在活动预设中固定 `modelPresets.<name>.provider` 而不是使用 `"auto"`。对于遗留的直接配置，固定 `agents.defaults.provider`。 |
| 本地模型连接被拒绝 | Ollama、vLLM、LM Studio 或其他本地服务器未运行，或 `apiBase` 指向错误的端口。 |
| Bedrock 验证错误 | 检查 AWS 区域、凭据、模型访问权限、模型 ID，以及模型是否支持 Converse。 |
| OAuth 提供商失败 | 运行 `nanobot provider login openai-codex --set-main` 或 `nanobot provider login github-copilot --set-main`。 |
| Codex OAuth 需要代理 | 在运行登录命令之前设置 `providers.openaiCodex.proxy`。代理适用于登录、令牌刷新和 Codex API 请求。 |
| Codex 登录在远程/无头机器上运行 | 在本地浏览器中打开打印的 URL，然后将最终的 `http://localhost:1455/auth/callback?...` URL 粘贴回终端。 |
| Codex 登录在 Docker 中运行 | 使用 `docker run -it` 启动容器，以便 OAuth 流程具有交互式终端。 |
| Codex 显示使用 ChatGPT 账户不支持该模型 | 使用提供商 `openai_codex` 和 Codex 模型，例如 `openai-codex/gpt-5.6-sol`。不要将直接-API 的 `openai/...` 前缀与 Codex OAuth 一起使用。 |
| 配置显示 `providers.openai_codex` 与内置提供商冲突 | 在 `providers` 下，仅保留标准的 `openaiCodex` 设置键，并删除重复的 `openai_codex` 键。模型预设的 `provider` 值仍为 `openai_codex`。 |

## Langfuse Problems

## Langfuse 问题

Langfuse tracing is optional and controlled by environment variables.

Langfuse 追踪是可选的，并由环境变量控制。

| Symptom | Check |
|---|---|
| `LANGFUSE_SECRET_KEY is set but langfuse is not installed` | Install `langfuse` in the same Python environment that runs nanobot, then restart the process. |
| No traces appear | Set `LANGFUSE_SECRET_KEY`, `LANGFUSE_PUBLIC_KEY`, and `LANGFUSE_BASE_URL` before starting nanobot. |
| Wrong Langfuse project or region | Check that the key pair and `LANGFUSE_BASE_URL` come from the same Langfuse project/region. |
| Only some providers trace | Langfuse tracing applies to OpenAI-compatible provider calls; native providers may not use that client path. |

| 症状 | 检查 |
|---|---|
| `LANGFUSE_SECRET_KEY` 已设置但 langfuse 未安装 | 在与运行 nanobot 的同一 Python 环境中安装 `langfuse`，然后重启进程。 |
| 未显示追踪 | 在启动 nanobot 之前设置 `LANGFUSE_SECRET_KEY`、`LANGFUSE_PUBLIC_KEY` 和 `LANGFUSE_BASE_URL`。 |
| Langfuse 项目或区域错误 | 检查密钥对和 `LANGFUSE_BASE_URL` 是否来自同一个 Langfuse 项目/区域。 |
| 仅某些提供商进行追踪 | Langfuse 追踪适用于 OpenAI 兼容的提供商调用；原生提供商可能不使用该客户端路径。 |

See [`configuration.md#langfuse-observability`](./configuration.md#langfuse-observability) for setup commands.

设置命令请参阅 [`configuration.md#langfuse-observability`](./configuration.md#langfuse-observability)。

## Gateway Problems

## 网关问题

`nanobot gateway` is required for WebUI, chat apps, heartbeat, Dream, and long-running channel connections.

WebUI、聊天应用、心跳、Dream 和长连接通道需要 `nanobot gateway`。

Default ports:

默认端口：

| Surface | Default |
|---|---|
| Gateway health endpoint | `http://127.0.0.1:18790/health` |
| WebUI/WebSocket channel | `http://127.0.0.1:8765` |
| OpenAI-compatible API (`nanobot serve`) | `http://127.0.0.1:8900` |

| 表面 | 默认值 |
|---|---|
| 网关健康端点 | `http://127.0.0.1:18790/health` |
| WebUI/WebSocket 通道 | `http://127.0.0.1:8765` |
| OpenAI 兼容的 API (`nanobot serve`) | `http://127.0.0.1:8900` |

Common gateway checks:

常见的网关检查：

```bash
nanobot gateway --verbose
```

| Symptom | Check |
|---|---|
| Port already in use | Change `gateway.port`, `channels.websocket.port`, or the `--port` CLI flag for the relevant command. |
| WebUI opened on `18790` but shows nothing useful | Open `8765`; `18790` is the health endpoint. |
| Config changes ignored | Restart the gateway. |
| Heartbeat never runs | Keep the gateway running, add tasks under `<workspace>/HEARTBEAT.md` -> `## Active Tasks`, and make sure `gateway.heartbeat.enabled` is true. |
| Cron jobs disappeared after switching workspaces | Cron jobs are workspace-scoped at `<workspace>/cron/jobs.json`; check you are using the intended workspace. |

| 症状 | 检查 |
|---|---|
| 端口已被占用 | 更改 `gateway.port`、`channels.websocket.port` 或相关命令的 `--port` CLI 标志。 |
| WebUI 在 `18790` 上打开但显示无实用信息 | 打开 `8765`；`18790` 是健康端点。 |
| 配置更改被忽略 | 重启网关。 |
| 心跳从未运行 | 保持网关运行，在 `<workspace>/HEARTBEAT.md` -> `## Active Tasks` 下添加任务，并确保 `gateway.heartbeat.enabled` 为 true。 |
| 切换工作区后 Cron 任务消失 | Cron 任务是作用域于工作区的，位于 `<workspace>/cron/jobs.json`；检查您是否使用了预期的工作区。 |

## WebUI Problems

## WebUI 问题

The packaged WebUI is served by the WebSocket channel.

打包的 WebUI 由 WebSocket 通道提供。

Minimal config:

最小配置：

```json
{
  "channels": {
    "websocket": {
      "enabled": true
    }
  }
}
```

Then run:

然后运行：

```bash
nanobot gateway
```

Open:

打开：

```text
http://127.0.0.1:8765
```

If accessing from another device, bind the WebSocket channel to `0.0.0.0` and set `token` or `tokenIssueSecret`. The WebSocket channel refuses public binds without a token or token issue secret.

如果从其他设备访问，请将 WebSocket 通道绑定到 `0.0.0.0` 并设置 `token` 或 `tokenIssueSecret`。没有 token 或 token issue secret，WebSocket 通道会拒绝公网绑定。

See [`webui.md#lan-access`](./webui.md#lan-access) for LAN setup and [`../webui/README.md`](../webui/README.md) for frontend development.

LAN 设置请参阅 [`webui.md#lan-access`](./webui.md#lan-access)，前端开发请参阅 [`../webui/README.md`](../webui/README.md)。

## Chat App Problems

## 聊天应用问题

Before debugging a chat app:

在调试聊天应用之前：

```bash
nanobot agent -m "Hello!"
nanobot channels status
nanobot gateway
```

Then check:

然后检查：

| Symptom | Check |
|---|---|
| Bot never replies | Gateway is not running, the channel is not enabled, or the bot/app token is wrong. |
| Unknown sender ignored | Configure `allowFrom`, pairing, or the channel-specific allow list. |
| Telegram fails | Confirm the BotFather token and `allowFrom` user ID. |
| Discord replies missing | Enable Message Content intent and invite the bot with the required permissions. |
| WhatsApp or WeChat login expired | Re-run `nanobot channels login whatsapp` or `nanobot channels login weixin`. |
| Chat app works but WebUI does not | The provider and gateway are likely fine; debug the WebSocket channel separately. |

| 症状 | 检查 |
|---|---|
| 机器人从不回复 | 网关未运行、渠道未启用或机器人/应用令牌错误。 |
| 忽略未知发件人 | 配置 `allowFrom`、配对或渠道特定的允许列表。 |
| Telegram 失败 | 确认 BotFather 令牌和 `allowFrom` 用户 ID。 |
| Discord 回复缺失 | 启用消息内容意图（Message Content intent）并邀请具有所需权限的机器人。 |
| WhatsApp 或 WeChat 登录过期 | 重新运行 `nanobot channels login whatsapp` 或 `nanobot channels login weixin`。 |
| 聊天应用可工作但 WebUI 不可工作 | 提供商和网关可能正常；分别调试 WebSocket 渠道。 |

See [`chat-apps.md`](./chat-apps.md) for channel-specific setup.

有关渠道特定设置，请参阅 [`chat-apps.md`](./chat-apps.md)。

## Tool and Workspace Problems

## 工具和工作区问题

| Symptom | Check |
|---|---|
| File access denied | Check `tools.restrictToWorkspace` and whether the target path is inside the active workspace. |
| Shell commands fail in Docker | Sandbox settings may need Linux capabilities; see [`deployment.md`](./deployment.md). |
| Web fetch blocked | SSRF protection blocks unsafe targets; use `tools.ssrfWhitelist` only for trusted private networks. |
| MCP tools missing | Check `tools.mcpServers`, server startup command, environment variables, and tool allow list. |
| Generated artifacts are missing | Check the active workspace and channel media directory. |

| 症状 | 检查 |
|---|---|
| 文件访问被拒绝 | 检查 `tools.restrictToWorkspace` 以及目标路径是否在活动工作区内。 |
| Docker 中 Shell 命令失败 | 沙盒设置可能需要 Linux 权限；请参阅 [`deployment.md`](./deployment.md)。 |
| Web 请求被阻止 | SSRF 保护阻止了不安全的目标；仅对受信任的专用网络使用 `tools.ssrfWhitelist`。 |
| MCP 工具缺失 | 检查 `tools.mcpServers`、服务器启动命令、环境变量和工具允许列表。 |
| 生成的工件缺失 | 检查活动工作区和渠道媒体目录。 |

## Memory and Session Problems

## 内存和会话问题

| Symptom | Check |
|---|---|
| Conversation context seems wrong | Confirm the active workspace and session. WebUI chats and chat app threads may use different sessions. |
| Memory does not update immediately | Dream consolidation is periodic; recent turns still live in session history. |
| Old sessions appear after moving config | Session files are stored under `<workspace>/sessions/`; verify the workspace path. |
| You want one shared session across devices | Set `agents.defaults.unifiedSession` intentionally; otherwise keep separate sessions. |

| 症状 | 检查 |
|---|---|
| 对话上下文似乎错误 | 确认活动工作区和会话。WebUI 聊天和聊天应用线程可能使用不同的会话。 |
| 内存未立即更新 | 梦境整合是周期性的；最近的轮次仍保留在会话历史中。 |
| 移动配置后出现旧会话 | 会话文件存储在 `<workspace>/sessions/` 下；请验证工作区路径。 |
| 你想在跨设备上拥有一个共享会话 | 故意设置 `agents.defaults.unifiedSession`；否则请保持单独的会话。 |

## Collect Useful Evidence

## 收集有用的证据

When opening an issue or asking for help, include:

在提出问题或寻求帮助时，请包含：

- install method and `nanobot --version`;
- operating system and Python version;
- the command you ran;
- relevant `nanobot status` output;
- sanitized config snippets, especially provider, model, channel, and tool settings;
- gateway logs from `nanobot gateway --verbose`;
- whether `nanobot agent -m "Hello!"` works.

- 安装方式和 `nanobot --version`；
- 操作系统和 Python 版本；
- 你运行的命令；
- 相关的 `nanobot status` 输出；
- 经过清理的配置片段，特别是提供商、模型、渠道和工具设置；
- `nanobot gateway --verbose` 的网关日志；
- `nanobot agent -m "Hello!"` 是否有效。

Never paste real API keys, bot tokens, OAuth tokens, or private chat IDs into public issues.

切勿将真实的 API 密钥、机器人令牌、OAuth 令牌或私人聊天 ID 粘贴到公开问题中。

If you find a docs mistake, outdated command, or confusing step, please open an issue: <https://github.com/HKUDS/nanobot/issues>.

如果你发现文档错误、过时的命令或令人困惑的步骤，请提出问题： <https://github.com/HKUDS/nanobot/issues>。
