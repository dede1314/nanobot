# CLI Reference

# CLI 参考

Use this page when you know what you want to run and need the command shape. For a guided first run, start with [`quick-start.md`](./quick-start.md).

当您知道要运行什么并需要命令形状时，使用此页面。对于引导式首次运行，请从 [`quick-start.md`](./quick-start.md) 开始。

## Choose a Command

## 选择命令

| Goal | Command | Notes |
|---|---|---|
| Check the install | `nanobot --version` | If this fails, try `python -m nanobot --version` |
| Create or refresh config | `nanobot onboard` | Creates `~/.nanobot/config.json` and `~/.nanobot/workspace/` |
| Refresh config non-interactively | `nanobot onboard --refresh` | Preserves existing values and adds missing default fields without prompting |
| Use guided setup | `nanobot onboard --wizard` | Best when you prefer prompts over hand-editing JSON |
| Open the browser workbench | `nanobot webui` | Prepares local WebUI settings, starts the gateway, and opens the browser |
| Check config without calling a model | `nanobot status` | Summarizes the selected config, workspace, active model, and providers |
| Send one test message | `nanobot agent -m "Hello!"` | First proof that install, config, provider, model, and workspace all work |
| Chat in the terminal | `nanobot agent` | Interactive local chat; exit with `exit`, `/exit`, `:q`, or `Ctrl+D` |
| Run the gateway directly | `nanobot gateway` | Service/ops command for WebUI, chat apps, cron, and heartbeat |
| Deliver a local trigger | `nanobot trigger <id> "message"` | Created first with `/trigger <name>` in the target chat/session |
| Serve an OpenAI-compatible API | `nanobot serve` | Starts `/v1/chat/completions`, `/v1/models`, and `/health` |
| Check chat channel setup | `nanobot channels status` | Useful before starting `nanobot gateway` |
| Manage optional features | `nanobot plugins list` | Shows channels and optional capabilities you can turn on |
| Log in to QR/OAuth-style channels | `nanobot channels login <channel>` | Used by channels such as WhatsApp and WeChat |
| Log in to OAuth model providers | `nanobot provider login <provider>` | Used by OAuth providers such as OpenAI Codex and GitHub Copilot |

| 目标 | 命令 | 备注 |
|---|---|---|
| 检查安装 | `nanobot --version` | 如果失败，尝试 `python -m nanobot --version` |
| 创建或刷新配置 | `nanobot onboard` | 创建 `~/.nanobot/config.json` 和 `~/.nanobot/workspace/` |
| 非交互式刷新配置 | `nanobot onboard --refresh` | 保留现有值，并在不提示的情况下添加缺失的默认字段 |
| 使用向导设置 | `nanobot onboard --wizard` | 当您更喜欢提示而非手动编辑 JSON 时最佳 |
| 打开浏览器工作台 | `nanobot webui` | 准备本地 WebUI 设置，启动网关，并打开浏览器 |
| 检查配置而不调用模型 | `nanobot status` | 总结所选配置、工作区、活动模型和提供者 |
| 发送一条测试消息 | `nanobot agent -m "Hello!"` | 首次证明安装、配置、提供者、模型和工作区都正常工作 |
| 在终端中聊天 | `nanobot agent` | 交互式本地聊天；使用 `exit`、`/exit`、`:q` 或 `Ctrl+D` 退出 |
| 直接运行网关 | `nanobot gateway` | 用于 WebUI、聊天应用、cron 和心跳的服务/运维命令 |
| 传递本地触发器 | `nanobot trigger <id> "message"` | 首先在目标聊天/会话中使用 `/trigger <name>` 创建 |
| 提供兼容 OpenAI 的 API | `nanobot serve` | 启动 `/v1/chat/completions`、`/v1/models` 和 `/health` |
| 检查聊天频道设置 | `nanobot channels status` | 在启动 `nanobot gateway` 之前很有用 |
| 管理可选功能 | `nanobot plugins list` | 显示您可以开启的频道和可选功能 |
| 登录 QR/OAuth 风格频道 | `nanobot channels login <channel>` | 由 WhatsApp 和 WeChat 等频道使用 |
| 登录 OAuth 模型提供者 | `nanobot provider login <provider>` | 由 OpenAI Codex 和 GitHub Copilot 等 OAuth 提供者使用 |

## Global

## 全局

```bash
nanobot --help
nanobot --version
python -m nanobot --help
python -m nanobot --version
```

`python -m nanobot ...` is useful when the package is installed but the `nanobot` script is not on `PATH`.

`python -m nanobot ...` 在包已安装但 `nanobot` 脚本不在 `PATH` 上时很有用。

## Common Patterns

## 常见模式

Most day-to-day commands use the default config and workspace. Advanced or multi-instance runs usually pass both paths explicitly:

大多数日常命令使用默认配置和工作区。高级或多实例运行通常会显式传递两个路径：

```bash
nanobot agent --config ./bot-a/config.json --workspace ./bot-a/workspace -m "Hello"
nanobot gateway --config ./bot-a/config.json --workspace ./bot-a/workspace
nanobot serve --config ./bot-a/config.json --workspace ./bot-a/workspace
```

Use `--verbose` on long-running processes when you need startup or runtime logs:

当需要启动或运行日志时，在长时间运行的进程上使用 `--verbose`：

```bash
nanobot gateway --verbose
nanobot serve --verbose
```

Long-running commands keep working until you stop them. Press `Ctrl+C` in that terminal
to stop foreground `nanobot gateway` or `nanobot serve`. If you started the gateway
with `--background`, use `nanobot gateway stop`.

长时间运行的命令会一直运行直到您停止它们。在那个终端中按 `Ctrl+C`
来停止前台 `nanobot gateway` 或 `nanobot serve`。如果您使用 `--background`
启动了网关，请使用 `nanobot gateway stop`。

## Setup

## 设置

| Command | Description |
|---|---|
| `nanobot onboard` | Initialize or refresh the default config and workspace |
| `nanobot onboard --refresh` | Refresh an existing config without prompting, preserving existing values |
| `nanobot onboard --wizard` | Use the interactive setup wizard |
| `nanobot onboard --config <path> --workspace <path>` | Initialize or refresh a specific instance |

| 命令 | 描述 |
|---|---|
| `nanobot onboard` | 初始化或刷新默认配置和工作区 |
| `nanobot onboard --refresh` | 在不提示的情况下刷新现有配置，保留现有值 |
| `nanobot onboard --wizard` | 使用交互式设置向导 |
| `nanobot onboard --config <path> --workspace <path>` | 初始化或刷新特定实例 |

Default paths:

默认路径：

| Path | Default |
|---|---|
| Config | `~/.nanobot/config.json` |
| Workspace | `~/.nanobot/workspace/` |

| 路径 | 默认值 |
|---|---|
| 配置 | `~/.nanobot/config.json` |
| 工作区 | `~/.nanobot/workspace/` |

## Agent CLI

## 代理 CLI

| Command | Description |
|---|---|
| `nanobot agent -m "Hello!"` | Send one message and exit |
| `nanobot agent` | Start interactive terminal chat |
| `nanobot agent --session <id>` | Use a specific session key |
| `nanobot agent --workspace <path>` | Override workspace |
| `nanobot agent --config <path>` | Use a specific config file |
| `nanobot agent --no-markdown` | Print plain text instead of Rich-rendered Markdown |
| `nanobot agent --logs` | Show runtime logs while chatting |

| 命令 | 描述 |
|---|---|
| `nanobot agent -m "Hello!"` | 发送一条消息并退出 |
| `nanobot agent` | 启动交互式终端聊天 |
| `nanobot agent --session <id>` | 使用特定会话键 |
| `nanobot agent --workspace <path>` | 覆盖工作区 |
| `nanobot agent --config <path>` | 使用特定配置文件 |
| `nanobot agent --no-markdown` | 打印纯文本而不是 Rich 渲染的 Markdown |
| `nanobot agent --logs` | 在聊天时显示运行时日志 |

In interactive mode, `Enter` sends the current message. Press `Alt+Enter` to add a newline before sending.

在交互模式下，`Enter` 发送当前消息。按 `Alt+Enter` 可在发送前添加换行符。

Interactive mode exits with `exit`, `quit`, `/exit`, `/quit`, `:q`, or `Ctrl+D`.

交互模式使用 `exit`、`quit`、`/exit`、`/quit`、`:q` 或 `Ctrl+D` 退出。

## WebUI

## WebUI

| Command | Description |
|---|---|
| `nanobot webui` | Create config/workspace if needed, enable the local WebUI channel after confirmation, start the gateway, and open `http://127.0.0.1:8765` |
| `nanobot webui --background` | Start or reuse a background gateway, then open the WebUI |
| `nanobot webui --no-open` | Prepare and start the WebUI without opening a browser |
| `nanobot webui --port <port>` | Set the WebUI/WebSocket port |
| `nanobot webui --gateway-port <port>` | Override the gateway health port |
| `nanobot webui --yes` | Apply safe localhost WebUI defaults without confirmation; provider credentials still require interactive setup |

| 命令 | 描述 |
|---|---|
| `nanobot webui` | 如有必要创建配置/工作区，在确认后启用本地 WebUI 频道，启动网关，并打开 `http://127.0.0.1:8765` |
| `nanobot webui --background` | 启动或重用后台网关，然后打开 WebUI |
| `nanobot webui --no-open` | 准备并启动 WebUI 而不打开浏览器 |
| `nanobot webui --port <port>` | 设置 WebUI/WebSocket 端口 |
| `nanobot webui --gateway-port <port>` | 覆盖网关健康端口号 |
| `nanobot webui --yes` | 应用安全的本地主机 WebUI 默认值而不需确认；提供者凭据仍需交互式设置 |

First-run WebUI setup binds to `127.0.0.1` by default. Use manual configuration and a WebUI password before exposing the WebSocket channel beyond localhost.

首次运行 WebUI 设置默认绑定到 `127.0.0.1`。在将 WebSocket 频道暴露到 localhost 之外之前，请使用手动配置和 WebUI 密码。

## Gateway

## 网关

`nanobot gateway` starts enabled chat channels, WebUI/WebSocket when configured, cron-backed system jobs, Dream, heartbeat, and the health endpoint. Most local browser users should start with `nanobot webui`; use `gateway` directly for service management, chat app operation, and advanced deployment. By default it runs in the foreground, which keeps existing scripts and terminal workflows unchanged. Use `--background` when you want a local macOS, Linux, or Windows process that you can manage from the CLI.

`nanobot gateway` 启用聊天频道、WebUI/WebSocket（已配置时）、基于 cron 的系统作业、Dream、心跳和健康端点。大多数本地浏览器用户应从 `nanobot webui` 开始；对于服务管理、聊天应用操作和高级部署，直接使用 `gateway`。默认情况下它在前台运行，这会使现有的脚本和终端工作流保持不变。当您想要一个可以从 CLI 管理的本地 macOS、Linux 或 Windows 进程时，请使用 `--background`。

| Command | Description |
|---|---|
| `nanobot gateway` | Start the gateway in the foreground with config defaults |
| `nanobot gateway --verbose` | Show verbose runtime output |
| `nanobot gateway --port <port>` | Override `gateway.port` for the health endpoint |
| `nanobot gateway --workspace <path>` | Override workspace |
| `nanobot gateway --config <path>` | Use a specific config file |
| `nanobot gateway --background` | Start the gateway as a background process |
| `nanobot gateway status` | Show the recorded background gateway PID, state file, and log file |
| `nanobot gateway logs --no-follow` | Print recent background gateway logs and exit |
| `nanobot gateway logs` | Follow background gateway logs |
| `nanobot gateway restart` | Restart the recorded background gateway with the current config |
| `nanobot gateway stop` | Stop the recorded background gateway |
| `nanobot gateway install-service` | Install a systemd user service or macOS LaunchAgent |
| `nanobot gateway install-service --dry-run` | Preview the generated service file and system commands |
| `nanobot gateway uninstall-service` | Remove the installed system service |

| 命令 | 描述 |
|---|---|
| `nanobot gateway` | 使用配置默认值在前台启动网关 |
| `nanobot gateway --verbose` | 显示详细运行时输出 |
| `nanobot gateway --port <port>` | 覆盖健康端点的 `gateway.port` |
| `nanobot gateway --workspace <path>` | 覆盖工作区 |
| `nanobot gateway --config <path>` | 使用特定配置文件 |
| `nanobot gateway --background` | 作为后台进程启动网关 |
| `nanobot gateway status` | 显示记录的后台网关 PID、状态文件和日志文件 |
| `nanobot gateway logs --no-follow` | 打印最近的后台网关日志并退出 |
| `nanobot gateway logs` | 跟踪后台网关日志 |
| `nanobot gateway restart` | 使用当前配置重启记录的后台网关 |
| `nanobot gateway stop` | 停止记录的后台网关 |
| `nanobot gateway install-service` | 安装 systemd 用户服务或 macOS LaunchAgent |
| `nanobot gateway install-service --dry-run` | 预览生成的服务文件和系统命令 |
| `nanobot gateway uninstall-service` | 卸载已安装的系统服务 |

For custom instances, pass the same selector flags to management commands:

对于自定义实例，将相同的选择器标志传递给管理命令：

```bash
nanobot gateway --background --config ./bot-a/config.json --workspace ./bot-a/workspace
nanobot gateway status --config ./bot-a/config.json --workspace ./bot-a/workspace
nanobot gateway stop --config ./bot-a/config.json --workspace ./bot-a/workspace
nanobot gateway install-service --config ./bot-a/config.json --workspace ./bot-a/workspace --name bot-a
```

`--background` is a lightweight detached process. `install-service` is for
login/startup integration: Linux uses a systemd user service; macOS uses a
LaunchAgent plist. System services run the foreground gateway under the OS
supervisor rather than nesting another background process.

`--background` 是一个轻量级分离式进程。`install-service` 用于登录/启动集成：Linux 使用 systemd 用户服务；macOS 使用 LaunchAgent plist。系统服务在操作系统监督器下运行前台网关，而不是嵌套另一个后台进程。

Default health endpoint:

默认健康端点：

```text
http://127.0.0.1:18790/health
```

The bundled WebUI is served by the WebSocket channel, usually on port `8765`, not by the gateway health endpoint.

内置 WebUI 由 WebSocket 频道提供服务，通常在端口 `8765` 上，而不是通过网关健康端点。

## Local Triggers

## 本地触发器

`nanobot trigger` delivers one local message to a trigger that was created from
a chat/session with `/trigger <name>`.

`nanobot trigger` 向一个通过 `/trigger <name>` 从对话/会话中创建的触发器发送一条本地消息。

```bash
nanobot trigger trg_8K4P2Q9X "Review PR #4502"
```

Keep `nanobot gateway` running so the message can be delivered to the linked
chat/session. The message is recorded as an automation turn in that session,
not as a normal chat message typed by the user.

保持 `nanobot gateway` 运行，以便消息可以发送到关联的对话/会话。消息在该会话中记录为自动化回合，而不是用户输入的正常聊天消息。

The command writes to a workspace-local durable queue. If `nanobot gateway` is
not running yet, the message waits in that workspace. If the target session is
already running a turn, the trigger waits for that session to become idle. If the
gateway exits after claiming a delivery but before the linked turn completes,
the next gateway start requeues that delivery. The queue is at-least-once, not
exactly-once, so the same message can be delivered again after an interrupted
process. If the agent receives the delivery and the turn fails, the delivery is
marked failed instead of retried indefinitely. Each delivery also writes an
audit record under `<workspace>/triggers/runs`. Run one gateway consumer per
workspace; this local queue is not a distributed multi-consumer queue.

该命令写入工作区本地的持久化队列。如果 `nanobot gateway` 尚未运行，消息将在此工作区中等待。如果目标会话已经在运行回合，触发器将等待该会话变为空闲。如果网关在完成关联回合之前退出了但已声明投递，则下一次网关启动将重新排队该投递。该队列是“至少一次”，而不是“精确一次”，因此中断的进程后可能再次投递相同消息。如果代理接收到投递但回合失败，投递将被标记为失败，而不是无限重试。每次投递还会在 `<workspace>/triggers/runs` 下写入一条审计记录。每个工作区运行一个网关消费者；该本地队列不是分布式多消费者队列。

Use stdin when another local process generates the message:

当另一个本地进程生成消息时使用 stdin：

```bash
generate-report | nanobot trigger trg_8K4P2Q9X
```

Options:

选项：

| Command | Description |
|---|---|
| `nanobot trigger <id> "message"` | Deliver one message through a trigger |
| `nanobot trigger <id>` | Read the message from stdin |
| `nanobot trigger --config <path> <id> "message"` | Use the workspace from a specific config |
| `nanobot trigger --workspace <path> <id> "message"` | Use a specific workspace |

| Command | Description |
|---|---|
| `nanobot trigger <id> "message"` | 通过触发器投递一条消息 |
| `nanobot trigger <id>` | 从 stdin 读取消息 |
| `nanobot trigger --config <path> <id> "message"` | 使用特定配置的工作区 |
| `nanobot trigger --workspace <path> <id> "message"` | 使用特定工作区 |

Triggers are managed in the WebUI Automations view instead of through separate
`list`, `revoke`, or `delete` CLI subcommands. From there you can pause/resume,
rename, delete, search, and copy the command for each trigger.

触发器在 WebUI 自动化视图中管理，而不是通过单独的 `list`、`revoke` 或 `delete` CLI 子命令。在那里你可以暂停/继续、重命名、删除、搜索并为每个触发器复制命令。

For webhooks or other external systems, run your own small service and have it
call this CLI after it decides what message nanobot should receive.

对于 Webhook 或其他外部系统，运行你自己的小型服务，并在决定 nanobot 应接收什么消息后调用此 CLI。

See [Automations](./automations.md) for the broader automation model, WebUI
management, and delivery behavior.

有关更广泛的自动化模型、WebUI 管理和投递行为，请参阅 [Automations](./automations.md)。

## OpenAI-Compatible API

## OpenAI 兼容 API

| Command | Description |
|---|---|
| `nanobot serve` | Start `/v1/chat/completions`, `/v1/models`, and `/health` |
| `nanobot serve --host <host>` | Override API bind host |
| `nanobot serve --port <port>` | Override API port |
| `nanobot serve --timeout <seconds>` | Override per-request timeout |
| `nanobot serve --verbose` | Show runtime logs |
| `nanobot serve --workspace <path>` | Override workspace |
| `nanobot serve --config <path>` | Use a specific config file |

| Command | Description |
|---|---|
| `nanobot serve` | 启动 `/v1/chat/completions`、`/v1/models` 和 `/health` |
| `nanobot serve --host <host>` | 覆盖 API 绑定主机 |
| `nanobot serve --port <port>` | 覆盖 API 端口 |
| `nanobot serve --timeout <seconds>` | 覆盖每个请求的超时 |
| `nanobot serve --verbose` | 显示运行时日志 |
| `nanobot serve --workspace <path>` | 覆盖工作区 |
| `nanobot serve --config <path>` | 使用特定配置文件 |

Default API endpoint:

默认 API 端点：

```text
http://127.0.0.1:8900
```

Public binds (`0.0.0.0` or `::`) require `api.apiKey`; send it as a Bearer token on API routes.

公开绑定（`0.0.0.0` 或 `::`）需要 `api.apiKey`；作为 Bearer 令牌在 API 路由上发送。

See [`openai-api.md`](./openai-api.md) for request examples.

有关请求示例，请参阅 [`openai-api.md`](./openai-api.md)。

## Status

## 状态

```bash
nanobot status
```

Shows the config path, workspace path, active model, and provider summary without calling a model.

显示配置路径、工作区路径、活动模型和提供商摘要，而不调用模型。

| Command | Description |
|---|---|
| `nanobot status` | Inspect the default instance |
| `nanobot status --config <path>` | Inspect a specific config |
| `nanobot status --config <path> --workspace <path>` | Inspect a specific config with a workspace override |

| Command | Description |
|---|---|
| `nanobot status` | 检查默认实例 |
| `nanobot status --config <path>` | 检查特定配置 |
| `nanobot status --config <path> --workspace <path>` | 使用工作区覆盖检查特定配置 |

## Channels

## 频道

| Command | Description |
|---|---|
| `nanobot channels status` | Show configured channel status |
| `nanobot channels status --config <path>` | Show channel status for a specific config |
| `nanobot channels login <channel>` | Run interactive login for supported channels |
| `nanobot channels login <channel> --force` | Re-authenticate even if credentials already exist |
| `nanobot channels login <channel> --config <path>` | Use a specific config file |
| `nanobot plugins list --config <path>` | Show plugin/channel enabled state for a specific config |

| Command | Description |
|---|---|
| `nanobot channels status` | 显示已配置频道状态 |
| `nanobot channels status --config <path>` | 显示特定配置的频道状态 |
| `nanobot channels login <channel>` | 对支持的频道运行交互式登录 |
| `nanobot channels login <channel> --force` | 即使凭据已存在也重新认证 |
| `nanobot channels login <channel> --config <path>` | 使用特定配置文件 |
| `nanobot plugins list --config <path>` | 显示特定配置的插件/频道启用状态 |

Examples:

示例：

```bash
nanobot channels login whatsapp
nanobot channels login weixin
nanobot channels status
```

See [`chat-apps.md`](./chat-apps.md) for channel-specific setup.

有关特定频道的设置，请参阅 [`chat-apps.md`](./chat-apps.md)。

## Optional Features

## 可选功能

Use these commands when you want nanobot to add or remove a built-in capability
without hand-editing JSON. Enabling may install the support package first.
Disabling is for channels such as Telegram, Matrix, or Slack; it keeps your
saved settings and turns the channel off.

当您希望 nanobot 添加或移除内置功能
而无需手动编辑 JSON 时，请使用这些命令。启用操作可能首先会安装支持包。
禁用操作适用于 Telegram、Matrix 或 Slack 等渠道；它会保留您
的保存设置并将渠道关闭。

The `plugins` command name is retained for compatibility, but these entries are
nanobot runtime support packages, not the user-invokable tools shown in WebUI
Apps. They cannot be attached to a chat turn with `@`.

保留 `plugins` 命令名称是为了兼容性，但这些条目是
nanobot 运行时支持包，而非 WebUI
Apps 中显示的用户可调用工具。
它们无法与 `@` 附加到聊天轮次中。

| Feature name | What it enables |
|---|---|
| `api` | Dependencies required by the OpenAI-compatible `nanobot serve` process |
| `azure` | Azure identity support for Azure-hosted models |
| `bedrock` | AWS Bedrock model provider support |
| `langfuse` | Langfuse tracing support for OpenAI-compatible providers |
| `olostep` | Olostep web search provider support |
| A channel name such as `telegram` or `slack` | The connector package and saved channel enablement |

| 功能名称 | 启用的功能 |
|---|---|
| `api` | OpenAI 兼容 `nanobot serve` 进程所需的依赖 |
| `azure` | Azure 托管模型的 Azure 身份支持 |
| `bedrock` | AWS Bedrock 模型提供商支持 |
| `langfuse` | OpenAI 兼容提供商的 Langfuse 跟踪支持 |
| `olostep` | Olostep 网络搜索提供商支持 |
| `telegram` 或 `slack` 等渠道名称 | 连接器包和已保存的渠道启用 |

| Command | Description |
|---|---|
| `nanobot plugins list` | Show available channels and optional capabilities |
| `nanobot plugins enable <name>` | Install missing support and enable the feature or channel |
| `nanobot plugins enable <name> --logs` | Show package install logs while enabling |
| `nanobot plugins disable <channel>` | Turn off a channel without deleting its saved settings |
| `nanobot plugins list --config <path>` | Read a specific config file |
| `nanobot plugins enable <name> --config <path>` | Update a specific config file |
| `nanobot plugins disable <channel> --config <path>` | Turn off a channel in a specific config file |

| 命令 | 描述 |
|---|---|
| `nanobot plugins list` | 显示可用的渠道和可选功能 |
| `nanobot plugins enable <name>` | 安装缺失的支持并启用功能或渠道 |
| `nanobot plugins enable <name> --logs` | 启用时显示包安装日志 |
| `nanobot plugins disable <channel>` | 在不删除已保存设置的情况下关闭渠道 |
| `nanobot plugins list --config <path>` | 读取特定的配置文件 |
| `nanobot plugins enable <name> --config <path>` | 更新特定的配置文件 |
| `nanobot plugins disable <channel> --config <path>` | 在特定的配置文件中关闭渠道 |

Document and PDF reading are included in the standard installation. The old
`nanobot plugins enable documents` and `nanobot plugins enable pdf` commands
remain accepted as no-op compatibility aliases.

文档和 PDF 阅读功能包含在标准安装中。旧的
`nanobot plugins enable documents` 和 `nanobot plugins enable pdf` 命令
仍然被接受作为无操作兼容性别名。

## Provider OAuth

## 提供商 OAuth

| Command | Description |
|---|---|
| `nanobot provider login openai-codex --set-main` | Authenticate Codex and select its current default model |
| `nanobot provider login github-copilot --set-main` | Authenticate GitHub Copilot and select its current default model |
| `nanobot provider logout openai-codex` | Remove OpenAI Codex OAuth state |
| `nanobot provider logout github-copilot` | Remove GitHub Copilot OAuth state |

| 命令 | 描述 |
|---|---|
| `nanobot provider login openai-codex --set-main` | 对 Codex 进行身份验证并选择其当前的默认模型 |
| `nanobot provider login github-copilot --set-main` | 对 GitHub Copilot 进行身份验证并选择其当前的默认模型 |
| `nanobot provider logout openai-codex` | 移除 OpenAI Codex OAuth 状态 |
| `nanobot provider logout github-copilot` | 移除 GitHub Copilot OAuth 状态 |

See [`providers.md`](./providers.md#oauth-providers) for when OAuth providers need explicit provider/model selection.

请参阅 [`providers.md`](./providers.md#oauth-providers) 了解 OAuth 提供商何时需要明确的提供者/模型选择。

## Useful First Checks

## 有用的初步检查

```bash
nanobot --version
nanobot status
nanobot agent -m "Hello!"
```

If these fail, use [`troubleshooting.md`](./troubleshooting.md) before debugging WebUI, chat apps, Docker, systemd, or SDK integrations.

如果这些失败，请在调试 WebUI、聊天应用、Docker、systemd 或 SDK 集成之前使用 [`troubleshooting.md`](./troubleshooting.md)。
