# Nanobot WebUI: Browser Workbench for Self-Hosted AI Agents

# Nanobot WebUI：用于自托管 AI 代理的浏览器工作台

<!-- Meta description: Run nanobot from a browser WebUI with persistent chat sessions, visible tool activity, workspace controls, Apps, MCP presets, Skills, settings, and Automations. -->

The WebUI is nanobot's browser workbench for persistent chat sessions, visible
agent activity, workspace controls, Apps, Skills, settings, and Automations in
one place.

WebUI 是 nanobot 的浏览器工作台，用于在同一位置维护持久聊天会话、可见的代理活动、工作区控制、Apps、Skills、设置和自动化。

The published `nanobot-ai` wheel already includes the WebUI bundle. You only need
the `webui/` source directory when you are changing the frontend itself.

发布的 `nanobot-ai` wheel 已包含 WebUI bundle。只有当您需要更改前端本身时，才需要 `webui/` 源目录。

## Open the WebUI

## 打开 WebUI

Use the launcher:

使用启动器：

```bash
nanobot webui
```

`nanobot webui` creates the config/workspace when needed, checks provider setup,
offers Quick Start when the model provider is not ready, enables the local
WebSocket channel after confirmation, generates a WebUI bootstrap secret when
one is missing, starts the gateway, and opens the browser. The first-run path
binds the WebUI to `127.0.0.1` by default, so it is not available from other
devices on your LAN.

`nanobot webui` 会在需要时创建 config/workspace，检查 provider 设置，在模型 provider 未准备好时提供 Quick Start，在确认后启用本地 WebSocket 通道，在缺少时生成 WebUI bootstrap secret，启动 gateway，并打开浏览器。首次运行路径默认将 WebUI 绑定到 `127.0.0.1`，因此无法从您 LAN 上的其他设备访问。

Run it in the background when you do not want to keep a terminal open:

当您不想保持终端打开时，在后台运行它：

```bash
nanobot webui --background
```

Manage the background gateway with `nanobot gateway status`, `nanobot gateway
logs`, `nanobot gateway restart`, and `nanobot gateway stop`.

使用 `nanobot gateway status`、`nanobot gateway logs`、`nanobot gateway restart` 和 `nanobot gateway stop` 管理后台 gateway。

Manual config still works. Same-machine localhost WebUI access can run without
a browser password. Set `tokenIssueSecret` when you intentionally expose the
WebUI beyond localhost or want a browser password:

手动配置仍然有效。同机 localhost WebUI 访问可以在没有浏览器密码的情况下运行。当您有意将 WebUI 暴露到 localhost 之外或想要一个浏览器密码时，请设置 `tokenIssueSecret`：

```json
{
  "channels": {
    "websocket": {
      "enabled": true,
      "host": "127.0.0.1",
      "tokenIssueSecret": "your-webui-password",
      "websocketRequiresToken": true
    }
  }
}
```

The WebUI is served by the WebSocket channel on port `8765` by default. The
gateway health endpoint, `18790` by default, is not the browser UI.

WebUI 默认通过端口 `8765` 上的 WebSocket 通道提供服务。gateway 健康端点默认为 `18790`，并非浏览器 UI。

## First 10 Minutes

## 前 10 分钟

Use the WebUI as the primary setup surface after Quick Start:

Quick Start 之后，使用 WebUI 作为主要的设置界面：

1. Send `Hello!` in a new chat to prove the selected model works.
2. Open **Settings → Models** and confirm the active model preset.
3. Start a separate chat before project work, then choose the intended workspace and access mode.
4. Add only one capability next: a chat channel in **Settings → Channels**, a web/voice/image provider in **Settings**, or an App/MCP integration in **Apps**.
5. Restart when the WebUI shows a restart requirement, then test that capability with the smallest possible request.

1. 在新聊天中发送 `Hello!` 以证明所选模型有效。
2. 打开 **Settings → Models** 并确认活动模型 preset。
3. 在项目工作之前开始单独的聊天，然后选择预期的工作区和访问模式。
4. 下一步只添加一个能力：**Settings → Channels** 中的聊天频道、**Settings** 中的 web/voice/image provider，或 **Apps** 中的 App/MCP 集成。
5. 当 WebUI 显示需要重启时重启，然后用尽可能小的请求测试该能力。

This path avoids hand-editing `config.json` for normal setup. Use the reference docs when you need an option the WebUI does not expose or when you manage config as code.

此路径避免了为常规设置手动编辑 `config.json`。当您需要 WebUI 未暴露的选项或您以代码形式管理配置时，请使用参考文档。

## What It Is For

## 用途

| Area | Use it for |
|---|---|
| Chat | Start, switch, search, fork, and delete browser sessions |
| Agent activity | See thinking, tool calls, file edits with diffs, command output, and generated artifacts in context |
| Workspace | Pick the project workspace before asking for file or shell work |
| Access | Choose the access mode for local capabilities allowed by your gateway configuration |
| Composer | Send text, images, voice input, slash commands, and `@` mentions for Apps or MCP presets |
| Channels | Connect and validate chat platforms, install their optional support, and manage saved channel setup |
| Apps | Install, test, update, and use local CLI App adapters and MCP presets |
| Skills | Inspect available built-in and workspace skills before relying on them |
| Automations | Review, search, run, pause, edit, and delete scheduled and local-trigger agent turns |
| Settings | Adjust models, providers, image generation, voice, web tools, runtime, and safety options |

| 区域 | 用于 |
|---|---|
| Chat | 开始、切换、搜索、分叉和删除浏览器会话 |
| Agent activity | 在上下文中查看思考、工具调用、文件编辑（带差异）、命令输出和生成的工件 |
| Workspace | 在请求文件或 shell 工作之前选择项目工作区 |
| Access | 选择 gateway 配置允许的本地功能的访问模式 |
| Composer | 发送文本、图像、语音输入、斜杠命令和 `@` 提及，用于 Apps 或 MCP preset |
| Channels | 连接并验证聊天平台、安装可选支持并管理保存的频道设置 |
| Apps | 安装、测试、更新和使用本地 CLI App 适配器和 MCP preset |
| Skills | 在依赖它们之前检查可用的内置和 workspace skills |
| Automations | 审核、搜索、运行、暂停、编辑和删除计划和本地触发的代理回合 |
| Settings | 调整模型、provider、图像生成、语音、web 工具、运行时和安全性选项 |

## Chat Workspace

## 聊天工作区

The sidebar is the session switcher. A session keeps its own history, title,
workspace metadata, and linked automations. Use a new session when you want a
separate context; use fork when you want to continue from an existing point
without changing the original thread.

侧边栏是会话切换器。会话保留自己的历史、标题、workspace 元数据和链接的自动化。当您想要单独的上下文时使用新会话；当您想在不改变原始线程的情况下从现有点继续时使用 fork。

The message timeline shows both user-visible replies and agent activity. Long
tool or reasoning sections can be expanded when you need the details.

消息时间线显示用户可见的回复和代理活动。当您需要详细信息时，可以展开长的工具或推理部分。

When the agent writes or edits files, the activity item shows the target path,
status, changed line counts, and, when available, a unified diff. Use **View
diff** to expand the change; large diffs may hide unchanged lines or truncate the
inline preview. Use **Open file** from a file edit to open the read-only file
preview panel.

当代理写入或编辑文件时，活动项显示目标路径、状态、更改的行数以及（如果可用）统一差异。使用 **View diff** 展开更改；较大的差异可能会隐藏未更改的行或截断内联预览。从文件编辑中使用 **Open file** 打开只读文件预览面板。

File previews follow the active session access mode. Restricted workspace access
previews only files under the selected workspace. Full Access can preview files
outside the workspace when that access mode is allowed by the gateway.

文件预览遵循活动会话访问模式。受限的 workspace 访问预览仅预览所选工作区下的文件。Full Access 可以预览工作区之外的文件，前提是 gateway 允许该访问模式。

## Workspace and Access

## Workspace 和 Access

Use the workspace picker before starting project-specific work. This gives the
agent the right project context for file paths, shell commands, and session
metadata.

在开始项目特定工作之前使用 workspace picker。这为 agent 提供正确的项目上下文，用于文件路径、shell 命令和会话元数据。

The access control in the composer controls the local capability level for the
chat. It does not bypass your gateway, provider, shell sandbox, or operating
system configuration; it only selects among the capabilities that are already
available to this WebUI session.

composer 中的访问控制控制聊天的本地能力级别。它不会绕过您的 gateway、provider、shell sandbox 或操作系统配置；它只是从此 WebUI 会话已经可用的能力中选择。

Remote WebUI sessions may reduce access for the current workspace. Selecting a
different workspace or enabling Full Access remains limited to local and native
clients.

远程 WebUI 会话可能会降低当前 workspace 的访问权限。选择不同的 workspace 或启用 Full Access 仍然仅限于本地和原生客户端。

## Composer

## 编辑器

The composer supports plain messages, image attachments, voice input when
transcription is configured, slash commands, and `@` mentions for installed Apps
or MCP presets. The model badge shows the current model or preset and links back
to model settings when setup is incomplete.

Composer 支持纯文本消息、图片附件、配置转录后的语音输入、斜杠命令，以及为已安装应用或 MCP 预设的 `@` 提及。模型徽章显示当前模型或预设，并在设置不完整时链接回模型设置。

For image generation, configure an image provider first and then use the WebUI
image mode from the composer. See [`image-generation.md`](./image-generation.md)
for provider setup and output behavior.

对于图片生成，先配置图片提供商，然后在 Composer 中使用 WebUI 图片模式。有关提供商设置和输出行为，请参阅 [`image-generation.md`](./image-generation.md)。

## Channels

## 频道

Open **Settings → Channels** to connect chat apps without assembling JSON by hand. Search for a platform, open its setup panel, and follow the fields or QR flow shown for that channel. The guided setup can:

打开 **设置 → 频道** 可在不手动组装 JSON 的情况下连接聊天应用。搜索平台，打开其设置面板，并遵循该频道显示的字段或二维码流程。引导式设置可以：

- install missing optional channel support when the WebUI is running locally;
- collect platform credentials while preserving previously saved values;
- handle supported QR-based login flows;
- validate the connection and show actionable setup errors;
- tell you when the gateway needs to restart.

- 在 WebUI 本地运行时安装缺失的可选频道支持；
- 在保留之前保存值的同时收集平台凭据；
- 处理支持的基于二维码的登录流程；
- 验证连接并显示可操作的设置错误；
- 告知您网关需要重启。

The platform itself may still require you to create a bot, enable event permissions, copy a token, or configure a webhook. Use [`chat-apps.md`](./chat-apps.md) for those platform-side prerequisites and for manual JSON/reference options.

平台本身可能仍要求您创建机器人、启用事件权限、复制令牌或配置 webhook。对于这些平台端先决条件和手动 JSON/参考选项，请使用 [`chat-apps.md`](./chat-apps.md)。

Test a new channel with a private DM. When a supported channel sends a pairing code, the WebUI surfaces the pending request so you can approve the sender. Keep access narrow; do not use a wildcard allowlist unless public access is intentional.

使用私聊测试新频道。当支持的频道发送配对码时，WebUI 会显示待处理的请求，以便您可以批准发送者。请保持访问范围狭窄；除非有意开放访问，否则不要使用通配符允许列表。

## Apps

## 应用

Open Apps from the sidebar to manage tools that nanobot can attach to a chat
turn. The default **Ready** view shows only tools that can be used immediately:

从侧边栏打开 Apps 以管理 nanobot 可附加到对话的工具。默认的 **Ready** 视图仅显示立即可用的工具：

- **Apps** are local command-line adapters that nanobot runs on your machine.
  Installing an adapter does not modify the native desktop or web app it
  connects to.
- **Integrations** are MCP servers. Presets provide known configurations, and
  the custom integration panel accepts stdio, HTTP, and SSE servers.

- **Apps** 是 nanobot 在您的机器上运行的本地命令行适配器。
  安装适配器不会修改它连接的原生桌面应用或 Web 应用。
- **Integrations** 是 MCP 服务器。预设提供已知配置，自定义集成面板接受 stdio、HTTP 和 SSE 服务器。

Apps intentionally does not list nanobot runtime support packages such as
`api` or `bedrock`. Those packages enable providers, servers, or channels; they
are not tools that can be attached to a turn with `@`. Manage them from
**System**, **Models**, or **Web**. PDF and common Office document readers are
included in nanobot and activate automatically when a file is attached. The
equivalent CLI for optional integrations remains `nanobot plugins`. See
[`cli-reference.md`](./cli-reference.md#optional-features).

Apps 故意不列出 nanobot 运行时支持包，例如 `api` 或 `bedrock`。这些包启用提供商、服务器或频道；它们不是可以用 `@` 附加到对话的工具。请在 **System**、**Models** 或 **Web** 中管理它们。PDF 和常见 Office 文档阅读器包含在 nanobot 中，并在附加文件时自动激活。可选集成的等效 CLI 仍然是 `nanobot plugins`。有关详细信息，请参阅 [`cli-reference.md`](./cli-reference.md#optional-features)。

Some MCP presets connect to hosted keyless endpoints. For example, the Firecrawl
preset uses Firecrawl's hosted MCP endpoint for search, scrape, crawl, and
extraction tools without requiring an API key. This does not replace nanobot's
built-in web search provider; mention the Firecrawl MCP preset with `@` when a
turn needs Firecrawl's richer web data tools.

某些 MCP 预设连接到托管的无密钥端点。例如，Firecrawl 预设使用 Firecrawl 的托管 MCP 端点进行搜索、抓取、爬取和提取工具，而无需 API 密钥。这不会替换 nanobot 的内置网络搜索提供商；当对话需要 Firecrawl 的更丰富的网络数据工具时，请使用 `@` 提及 Firecrawl MCP 预设。

After an App or integration is available, mention it from the composer with
`@` to attach that tool to the next message.

App 或集成可用后，在 Composer 中使用 `@` 提及它，以将该工具附加到下一条消息。

## Skills

## 技能

The Skills view shows the skill instructions available to the agent, including
built-in skills and workspace-provided skills. Check this view when you want to
know whether nanobot already has a focused workflow for a task before you ask it
to perform that task.

Skills 视图显示代理可用的技能指令，包括内置技能和工作空间提供的技能。当您想知道在要求其执行任务之前 nanobot 是否已拥有针对该任务的工作流时，请查看此视图。

## Automations

## 自动化

Automations are agent turns that run later in a linked chat/session. They should
be created from the chat, channel, or session where they are supposed to run so
nanobot keeps the correct target context. When an automation runs, it normally
delivers the result back to that linked chat.

自动化是链接的对话/会话中稍后运行的代理对话。它们应从它们应该运行的对话、频道或会话中创建，以便 nanobot 保持正确的目标上下文。当自动化运行时，它通常将结果返回到该链接的对话中。

For the full automation model, creation flow, trigger CLI usage, and delivery
semantics, see [`automations.md`](./automations.md).

有关完整的自动化模型、创建流程、触发器 CLI 用法和传递语义，请参阅 [`automations.md`](./automations.md)。

There are two user-facing automation types:

有两种面向用户的自动化类型：

- Scheduled automations, created by the agent's cron tool, run at a time,
  interval, or cron expression.
- Local triggers, created with `/trigger <name>`, run when you call a local
  command such as `nanobot trigger trg_8K4P2Q9X "Review PR #4502"`.

- 定时自动化，由代理的 cron 工具创建，在特定时间、间隔或 cron 表达式运行。
- 本地触发器，使用 `/trigger <name>` 创建，当您调用本地命令时运行，例如 `nanobot trigger trg_8K4P2Q9X "Review PR #4502"`。

For recurring background checks that should stay quiet unless there is something
useful to report, use the protected heartbeat job by editing `HEARTBEAT.md`
instead of creating a chat automation.

对于应在没有可报告内容时保持静默的重复后台检查，请通过编辑 `HEARTBEAT.md` 使用受保护的心跳任务，而不是创建对话自动化。

Use the Automations view to:

使用 Automations 视图来：

- Filter by all, active, paused, needs-attention, or system jobs.
- Search by task name, message, trigger command, linked chat, schedule, or status.
- Sort by next run, last run, updated time, or name.
- Run scheduled automations now.
- Pause or resume, rename, or delete user-created automations.
- Copy the CLI command for local triggers.
- Inspect protected system automations without changing them.

- 按全部、活跃、暂停、需要关注或系统任务进行筛选。
- 按任务名称、消息、触发器命令、链接对话、计划或状态进行搜索。
- 按下次运行、上次运行、更新时间或名称进行排序。
- 立即运行计划自动化。
- 暂停或恢复、重命名或删除用户创建的自动化。
- 复制本地触发器的 CLI 命令。
- 检查受保护的系统自动化而不进行更改。

Search accepts plain text and field filters such as `name:backup`,
`chat:WeChat`, `schedule:09:30`, `cron:"0 23 * * *"`, `trigger`, and
`status:paused`.

搜索接受纯文本和字段筛选器，如 `name:backup`、`chat:WeChat`、`schedule:09:30`、`cron:"0 23 * * *"`、`trigger` 和 `status:paused`。

An automation without a linked chat cannot be enabled or run from the WebUI,
because nanobot would not know where to deliver the scheduled turn. Recreate it
from the target chat or channel so the automation has complete context.

没有关联聊天的自动化无法在 WebUI 中启用或运行，
因为 nanobot 无法知道应该将计划的轮次发送到哪里。请从目标聊天或频道重新创建该自动化，
以便自动化拥有完整的上下文。

Local triggers do not have a WebUI "Run now" action because each run needs a
message. Use the copied `nanobot trigger ...` command and replace `"message"`
with the content that should be delivered.

本地触发器没有 WebUI 的“立即运行”操作，因为每次运行都需要一条消息。请使用复制的 `nanobot trigger ...` 命令，并将 `"message"` 替换为应传递的内容。

## Settings

## 设置

Settings is the control surface for the browser session and gateway-backed
runtime configuration. Use it to review or adjust model presets, providers,
image generation, voice transcription, web tools, chat channels, Apps,
Automations, Skills, runtime identity, and advanced safety controls.

设置是浏览器会话和网关支持的运行时配置的控制面。使用它来查看或调整模型预设、提供商、图像生成、语音转录、网络工具、聊天频道、应用、自动化、技能、运行时身份和高级安全控件。

Some settings take effect immediately. Runtime settings that affect the gateway
or agent process may require a restart; the WebUI shows that requirement next to
the relevant control.

某些设置会立即生效。影响网关或代理进程的运行时设置可能需要重启；WebUI 会在相关控件旁边显示该要求。

Browser-only display preferences, such as file edit display mode, take effect
immediately for the current browser and do not change gateway configuration.

仅限浏览器的显示偏好（如文件编辑显示模式）会对当前浏览器立即生效，并且不会更改网关配置。

## LAN Access

## 局域网访问

To open the WebUI from another device on the same network, bind the WebSocket
channel to all interfaces and set a token or token issue secret:

要来自同一网络上的另一台设备的 WebUI，
请将 WebSocket 通道绑定到所有接口，并设置令牌或令牌颁发密钥：

```json
{
  "channels": {
    "websocket": {
      "host": "0.0.0.0",
      "port": 8765,
      "tokenIssueSecret": "your-secret-here"
    }
  }
}
```

The gateway refuses to start with `host` set to `"0.0.0.0"` unless `token` or
`tokenIssueSecret` is configured. After the gateway starts, open
`http://<your-ip>:8765` from the other device and enter the secret in the login
form.

除非配置了 `token` 或 `tokenIssueSecret`，否则网关拒绝在 `host` 设置为 `"0.0.0.0"` 时启动。网关启动后，
请从另一台设备打开 `http://<your-ip>:8765` 并在登录表单中输入密钥。

Remote WebUI clients with a valid token can view and use Apps. Actions that
install missing nanobot support packages, such as adding a channel dependency,
are blocked by default. To let trusted remote administrators change the Python
environment through the WebUI, opt in explicitly:

拥有有效令牌的远程 WebUI 客户端可以查看和使用应用。安装缺少的 nanobot 支持包（如添加频道依赖项）的操作默认被阻止。
要允许可信的远程管理员通过 WebUI 更改 Python 环境，请明确选择加入：

```json
{
  "tools": {
    "webuiAllowRemotePackageInstall": true
  }
}
```

Use this only for a private deployment where every authenticated WebUI user is
trusted to change the Python environment that nanobot runs in. If you publish
the WebUI through Nginx, Caddy, Cloudflare Tunnel, or a similar service, treat it
as remote access and leave package installs disabled unless that is intentional.

仅在将 WebUI 发布到 Nginx、Caddy、Cloudflare Tunnel 或类似服务的私有部署中使用此选项，
其中每个已认证的 WebUI 用户都被视为可信，可以更改 nanobot 运行所在的 Python 环境。
如果通过 Nginx、Caddy、Cloudflare Tunnel 或类似服务公开 WebUI，请将其视为远程访问，
除非有意为之，否则请保留包安装的禁用状态。

Optional feature installs use pip's configured package index, including
`PIP_INDEX_URL`.

可选功能安装使用 pip 的配置包索引，包括 `PIP_INDEX_URL`。

Leave remote package installs disabled when the WebUI is exposed beyond a
private, trusted network.

当 WebUI 暴露在私有、受信任的网络之外时，请保持远程包安装的禁用状态。

## Troubleshooting

## 故障排查

If the page does not open, check these in order:

如果页面无法打开，请按顺序检查以下几点：

1. `nanobot agent -m "Hello!"` works in the same Python environment.
2. `~/.nanobot/config.json` does not explicitly set `channels.websocket.enabled` to `false`.
3. `nanobot gateway` is still running.
4. You are opening port `8765`, not the gateway health port.
5. LAN access uses `host: "0.0.0.0"` and a token or token issue secret.

1. `nanobot agent -m "Hello!"` 在同一个 Python 环境中可以运行。
2. `~/.nanobot/config.json` 没有明确将 `channels.websocket.enabled` 设置为 `false`。
3. `nanobot gateway` 仍在运行。
4. 你打开的是端口 `8765`，而不是网关健康检查端口。
5. 局域网访问使用 `host: "0.0.0.0"` 和令牌或令牌颁发密钥。

For detailed diagnostics, see
[`troubleshooting.md#webui-problems`](./troubleshooting.md#webui-problems).
For frontend development, see [`../webui/README.md`](../webui/README.md).

有关详细诊断，请参阅
[`troubleshooting.md#webui-problems`](./troubleshooting.md#webui-problems)。
有关前端开发，请参阅 [`../webui/README.md`](../webui/README.md)。
