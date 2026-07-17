# Concepts

# 概念

Use this page when you want to understand nanobot before changing advanced settings. It explains the moving parts without requiring you to read the source first.

当你想要了解 nanobot 再更改高级设置时，请使用此页面。它解释了组件的工作原理，无需你先阅读源代码。

If you want source-file ownership and extension points, read [`architecture.md`](./architecture.md) after this page.

如果你想了解源文件的所有权和扩展点，请在阅读完本页后阅读 [`architecture.md`](./architecture.md)。

## Runtime Shape

## 运行时结构

nanobot has one small core loop and several ways to enter it:

nanobot 有一个小型的核心循环和几种进入该循环的方式：

| Part | What it does |
|---|---|
| Agent loop | Builds context, selects the session, calls the provider, runs tools, and publishes replies |
| Providers | LLM backends such as OpenRouter, Anthropic, OpenAI, Bedrock, Ollama, vLLM, and other OpenAI-compatible APIs |
| Channels | User-facing transports such as CLI, WebUI/WebSocket, Telegram, Discord, Slack, Feishu, WeChat, Email, Mattermost, and others |
| Tools | Capabilities the model may call, including files, shell, web search/fetch, MCP, cron, image generation, and subagents |
| Memory | Workspace files and session history that keep useful context across turns |
| Gateway | Long-running process that connects enabled channels and serves the health endpoint |

| 组件 | 功能描述 |
|---|---|
| Agent loop | 构建上下文，选择会话，调用 provider，运行工具，并发布回复 |
| Providers | LLM 后端，如 OpenRouter、Anthropic、OpenAI、Bedrock、Ollama、vLLM 和其他 OpenAI 兼容 API |
| Channels | 面向用户的传输层，如 CLI、WebUI/WebSocket、Telegram、Discord、Slack、Feishu、WeChat、Email、Mattermost 等等 |
| Tools | 模型可调用的功能，包括文件操作、Shell、网页搜索/抓取、MCP、Cron、图片生成和子代理 |
| Memory | 工作区文件和会话历史，用于在多轮对话中保留有用的上下文 |
| Gateway | 长期运行进程，连接启用的频道并提供健康检查端点 |

The simplest path is `nanobot agent -m "Hello!"`: one inbound message goes through the agent loop and prints the reply in your terminal. The long-running path is `nanobot gateway`: channels receive messages from chat apps or the WebUI, publish them to the same agent loop, and send replies back to the originating channel.

最简单的路径是 `nanobot agent -m "Hello!"`：一条入站消息通过 agent 循环并在你的终端中打印回复。长期运行的路径是 `nanobot gateway`：频道从聊天应用或 WebUI 接收消息，将其发布到同一个 agent 循环，并将回复发送回原始频道。

## Config vs Workspace

## 配置与工作区

The default instance lives under `~/.nanobot/`:

默认实例位于 `~/.nanobot/` 下：

| Path | Meaning |
|---|---|
| `~/.nanobot/config.json` | Instance configuration: providers, model defaults, channels, tools, gateway, API, and runtime options |
| `~/.nanobot/workspace/` | Agent workspace: memory, sessions, heartbeat tasks, cron jobs, skills, and generated artifacts |

| 路径 | 含义 |
|---|---|
| `~/.nanobot/config.json` | 实例配置：provider、模型默认值、频道、工具、gateway、API 和运行时选项 |
| `~/.nanobot/workspace/` | Agent 工作区：memory、sessions、heartbeat 任务、cron 作业、skills 和生成的工件 |

You can override both with command flags:

你可以使用命令行标志覆盖这两者：

```bash
nanobot onboard --config ./bot-a/config.json --workspace ./bot-a/workspace
nanobot agent --config ./bot-a/config.json --workspace ./bot-a/workspace -m "Hello"
nanobot gateway --config ./bot-a/config.json --workspace ./bot-a/workspace
```

The config file controls what nanobot may use. The workspace is where nanobot keeps state for that instance.

配置文件控制 nanobot 可使用的内容。工作区是 nanobot 为该实例保存状态的地方。

## Config Format

## 配置格式

`config.json` accepts both camelCase and snake_case keys. The docs use camelCase because nanobot writes config back to disk with camelCase aliases, for example `apiKey`, `modelPresets`, `intervalS`, and `maxToolResultChars`.

`config.json` 同时接受 camelCase 和 snake_case 键。文档使用 camelCase，因为 nanobot 将配置写回磁盘时使用 camelCase 别名，例如 `apiKey`、`modelPresets`、`intervalS` 和 `maxToolResultChars`。

Most examples are partial snippets. Merge them into the existing file created by `nanobot onboard`; do not replace the whole file unless you want to reset the instance.

大多数示例都是片段。将它们合并到由 `nanobot onboard` 创建的现有文件中；除非你想重置该实例，否则不要替换整个文件。

## One Agent Turn

## 单次 Agent 运行

A normal turn follows this flow:

正常的运行遵循以下流程：

1. A channel receives a user message and publishes it to the message bus.
2. The agent loop chooses a session key and builds context from the workspace, skills, memory, recent messages, channel metadata, and runtime settings.
3. The provider receives the model request.
4. If the model asks for tools, the runner executes them and feeds results back to the model.
5. The final reply is saved to the session and sent back through the channel.

1. 频道接收用户消息并将其发布到消息总线。
2. Agent 循环选择会话键，并从工作区、skills、memory、近期消息、频道元数据和运行时设置中构建上下文。
3. Provider 接收模型请求。
4. 如果模型请求工具，runner 将执行它们并将结果反馈给模型。
5. 最终回复保存到会话中，并通过频道发送回去。

That flow is the same whether the message starts in the CLI, WebUI, Telegram, Discord, or another channel.

无论消息是从 CLI、WebUI、Telegram、Discord 还是另一个频道开始，该流程都是相同的。

## CLI, Gateway, API, and WebUI

## CLI、Gateway、API 和 WebUI

| Entry point | Command | Use it for |
|---|---|---|
| CLI one-shot | `nanobot agent -m "..."` | First-run checks, scripts, and quick local questions |
| CLI interactive | `nanobot agent` | Terminal chat with persistent session history |
| Gateway | `nanobot gateway` | Chat apps, WebUI, heartbeat, Dream, and long-running service mode |
| OpenAI-compatible API | `nanobot serve` | Programmatic access through `/v1/chat/completions` |
| WebUI | `nanobot webui` | Prepare the local WebUI, start the gateway, and open the browser workbench |

| 入口点 | 命令 | 用途 |
|---|---|---|
| CLI 一次性 | `nanobot agent -m "..."` | 首次运行检查、脚本和快速本地问答 |
| CLI 交互式 | `nanobot agent` | 带有持久会话历史的终端聊天 |
| Gateway | `nanobot gateway` | 聊天应用、WebUI、heartbeat、Dream 和长期服务模式 |
| OpenAI 兼容 API | `nanobot serve` | 通过 `/v1/chat/completions` 进行编程访问 |
| WebUI | `nanobot webui` | 准备本地 WebUI、启动 gateway 并打开浏览器工作台 |

The WebUI launcher is the normal browser entry point. Underneath, the gateway keeps the WebSocket channel and other long-running services alive. The gateway health endpoint is on `gateway.port` (`18790` by default); the browser WebUI is served on `8765` by default, not by the health endpoint.

WebUI 启动器是标准的浏览器入口。在底层，gateway 保持 WebSocket 频道和其他长期服务的运行。gateway 健康端点位于 `gateway.port`（默认为 `18790`）；浏览器 WebUI 默认由 `8765` 提供服务，而不是由健康端点提供服务。

## Provider and Model Selection

## Provider 和模型选择

The active model should normally come from a named `modelPresets` entry selected by `agents.defaults.modelPreset`. Direct `agents.defaults.provider` and `agents.defaults.model` still form the implicit `default` preset for older or minimal configs. The active provider is resolved in this order:

活动的模型通常应来自由 `agents.defaults.modelPreset` 选定的命名 `modelPresets` 条目。直接的 `agents.defaults.provider` 和 `agents.defaults.model` 对于较旧或最小化的配置仍然形成隐式的 `default` 预设。活动的 provider 按以下顺序解析：

1. If the active preset provider or implicit default provider is not `"auto"`, nanobot uses that provider.
2. If provider is `"auto"`, nanobot tries to infer the provider from the model name, configured API keys, local provider base URLs, or gateway providers.
3. OAuth providers such as OpenAI Codex and GitHub Copilot require explicit login and explicit provider/model selection inside the active preset.

1. 如果活动的预设 provider 或隐式默认 provider 不是 `"auto"`，nanobot 将使用该 provider。
2. 如果 provider 是 `"auto"`，nanobot 会尝试从模型名称、配置的 API 密钥、本地 provider 基础 URL 或 gateway providers 推断 provider。
3. OAuth providers（如 OpenAI Codex 和 GitHub Copilot）需要在活动的预设中进行明确登录和明确的 provider/模型选择。

Pin the provider inside the preset when setting up for the first time. It is easier to debug:

首次设置时，将提供程序固定在预设内。这更易于调试：

```json
{
  "modelPresets": {
    "primary": {
      "provider": "openrouter",
      "model": "anthropic/claude-opus-4.5"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

See [`providers.md`](./providers.md) for practical examples and [`configuration.md#providers`](./configuration.md#providers) for the full provider reference.

有关实际示例，请参阅 [`providers.md`](./providers.md)，有关完整的提供程序参考，请参阅 [`configuration.md#providers`](./configuration.md#providers)。

## Channels and Sessions

## 频道和会话

Each channel maps inbound messages to a session key. That lets independent conversations keep separate history. The WebUI also supports multiple chats and workspace-scoped metadata for project workspaces.

每个频道将传入消息映射到会话密钥。这允许独立的对话保持各自的历史记录。WebUI 也支持多聊和面向项目工作区的范围元数据。

`agents.defaults.unifiedSession` can intentionally share one session across channels for a single-user multi-device setup. Leave it off if you expect separate people, groups, channels, or projects to keep separate context.

`agents.defaults.unifiedSession` 可用于有意跨频道共享一个会话，以实现单用户多设备设置。如果您期望不同的人员、群组、频道或项目保持独立的上下文，则将其关闭。

## Memory, Sessions, and Dream

## 内存、会话和 Dream

nanobot uses two related stores:

nanobot 使用两个相关的存储：

| Store | Location | Purpose |
|---|---|---|
| Sessions | `<workspace>/sessions/*.jsonl` | Recent conversation turns replayed into context |
| Memory | `<workspace>/memory/MEMORY.md` and `<workspace>/memory/history.jsonl` | Long-term facts and consolidated history |

| 存储位置 | 位置 | 用途 |
|---|---|---|
| 会话 | `<workspace>/sessions/*.jsonl` | 重新播放为上下文的最近对话轮次 |
| 内存 | `<workspace>/memory/MEMORY.md` 和 `<workspace>/memory/history.jsonl` | 长期事实和汇总历史 |

Dream is a periodic consolidation job. It reads accumulated history and updates workspace memory so useful context can survive beyond short session replay.

Dream 是一个定期 consolidation 任务。它读取累积的历史记录并更新工作区内存，以便有用的上下文能够在短会话重放之外生存。

See [`memory.md`](./memory.md) for the detailed design.

有关详细设计，请参阅 [`memory.md`](./memory.md)。

## Tools and Safety

## 工具和安全

Tools are discovered automatically from built-in modules and plugin entry points. Common tool groups include:

工具会自动从内置模块和插件入口点发现。常见的工具组包括：

- file read/write/edit and patching;
- shell execution with configurable sandboxing;
- web search and web fetch with SSRF checks;
- MCP servers;
- cron reminders, local triggers, and heartbeat tasks;
- image generation;
- subagents and runtime self-inspection.

- 文件读写/编辑和补丁；
- 配置了沙盒的 shell 执行；
- 带有 SSRF 检查的 Web 搜索和 Web 获取；
- MCP 服务器；
- cron 提醒、本地触发器和心跳任务；
- 图像生成；
- 子代理和运行时自检。

Security-sensitive controls live in [`configuration.md#security`](./configuration.md#security). For production or shared chat apps, also configure channel access controls such as `allowFrom`, pairing, or WebSocket tokens.

安全敏感的控制位于 [`configuration.md#security`](./configuration.md#security) 中。对于生产环境或共享聊天应用，还应配置频道访问控制，例如 `allowFrom`、配对或 WebSocket 令牌。

## Background Jobs

## 后台任务

When `nanobot gateway` starts, it runs workspace-scoped automations and
registers system jobs:

当 `nanobot gateway` 启动时，它会运行工作区范围自动化并
注册系统任务：

- `dream`, when `agents.defaults.dream.enabled` is true;
- `heartbeat`, when `gateway.heartbeat.enabled` is true.

- `dream`，当 `agents.defaults.dream.enabled` 为 true 时；
- `heartbeat`，当 `gateway.heartbeat.enabled` 为 true 时。

Heartbeat reads `<workspace>/HEARTBEAT.md`. If the file has tasks under `## Active Tasks`, nanobot executes them and sends only useful/actionable results to the most recently active chat target. Routine "nothing changed" results are suppressed.

Heartbeat 读取 `<workspace>/HEARTBEAT.md`。如果文件下有 `## Active Tasks` 下的任务，nanobot 将执行它们，并将仅有用的/可操作的结果发送到最近活跃的聊天目标。常规的“未更改”结果将被抑制。

User-created reminders use the same cron service but are not the same as the
protected heartbeat system job. They run as scheduled turns in their origin
chat/session and normally deliver the result back to that channel.

用户创建的提醒使用相同的 cron 服务，但它们与受保护的心跳系统任务不同。它们作为计划轮次在其原始聊天/会话中运行，通常将结果返回到该频道。

Local triggers are also session-bound, but they do not have their own
schedule. Create one from the target chat with `/trigger <name>`, then call
`nanobot trigger <id> "<message>"` when a local script or external service wants
nanobot to respond in that session. Webhook servers, third-party auth, and
event-to-message formatting stay outside nanobot. Trigger deliveries are stored
in the workspace until the linked agent turn finishes successfully. If the
target session is busy, the trigger waits until that session is idle instead of
being injected into the active turn. The message is recorded as an automation
turn in that session. Delivery is at-least-once, so external systems should
tolerate repeated trigger messages; a delivery that reaches the agent but fails
is marked failed rather than retried forever.

本地触发器也是与会话绑定的，但它们没有自己的
计划。使用 `/trigger <name>` 从目标聊天创建一个，然后当本地脚本或外部服务想要
nanobot 在该会话中响应时调用
`nanobot trigger <id> "<message>"`。Webhook 服务器、第三方身份验证和
事件到消息格式化保持在 nanobot 之外。触发器投递在存储
在工作区中，直到链接的代理轮次成功完成。如果
目标会话很忙，触发器会等待该会话变为空闲，而不是
注入到当前轮次中。消息在该会话中被记录为自动化
轮次。投递是至少一次，因此外部系统应
容忍重复的触发消息；到达代理但失败的
投递被标记为失败，而不是无限重试。

## Where to Go Next

## 下一步

| Need | Read |
|---|---|
| First working install | [`quick-start.md`](./quick-start.md) |
| Provider/model setup | [`providers.md`](./providers.md) |
| Chat app setup | [`chat-apps.md`](./chat-apps.md) |
| Complete config reference | [`configuration.md`](./configuration.md) |
| Runtime debugging | [`troubleshooting.md`](./troubleshooting.md) |

| 需求 | 阅读 |
|---|---|
| 首次可用安装 | [`quick-start.md`](./quick-start.md) |
| 提供程序/模型设置 | [`providers.md`](./providers.md) |
| 聊天应用设置 | [`chat-apps.md`](./chat-apps.md) |
| 完整配置参考 | [`configuration.md`](./configuration.md) |
| 运行时调试 | [`troubleshooting.md`](./troubleshooting.md) |
