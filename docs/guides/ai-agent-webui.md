# How to Use an AI Agent WebUI with nanobot

# 如何使用 AI Agent WebUI 与 nanobot

nanobot includes a browser WebUI for persistent chat sessions, visible agent
activity, workspace controls, Apps, MCP presets, Skills, settings, and
Automations.

nanobot 包含一个浏览器 WebUI，用于持久化对话会话、可见的代理活动、工作区控制、Apps、MCP 预设、技能、设置和自动化。

## What you will build

## 你将构建的内容

- a local browser workbench
- one persistent chat session
- a visible timeline of agent messages, tool calls, and file edit diffs
- a gateway-backed WebSocket connection

- 一个本地浏览器工作台
- 一个持久化对话会话
- 代理消息、工具调用和文件编辑差异的可见时间轴
- 一个由网关支持的 WebSocket 连接

## When to use this

## 何时使用此功能

Use the WebUI when you want a local AI agent interface that is easier to operate
than a terminal, especially for project work, file attachments, model switching,
workspace selection, Apps, Skills, and scheduled automations.

当需要一个比终端更易于操作的本地 AI 代理界面时，请使用 WebUI，尤其是用于项目工作、文件附件、模型切换、工作区选择、Apps、技能和计划自动化时。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

The published wheel already includes the WebUI bundle. You only need the
`webui/` source directory when changing the frontend.

发布的 wheel 已经包含了 WebUI 组件包。仅当更改前端时才需要 `webui/` 源代码目录。

## Minimal working example

## 最小化工作示例

```bash
nanobot webui
```

The launcher checks setup, enables the local WebSocket channel after
confirmation, starts the gateway, and opens the browser.

启动器会检查设置，在确认后启用本地 WebSocket 通道，启动网关并打开浏览器。

When nanobot edits a file, the WebUI activity timeline can show the changed
line counts, a unified diff, and an **Open file** action for a read-only
preview. File previews use the chat's current workspace access mode: restricted
access stays inside the selected workspace, while Full Access can preview files
outside the workspace when the gateway allows it.

当 nanobot 编辑文件时，WebUI 活动时间轴可以显示更改的行数、统一差异（unified diff）以及用于只读预览的 **打开文件** 操作。文件预览使用当前工作区访问模式：受限访问仅保留在所选工作区内，而完全访问模式在网关允许时可以预览工作区外的文件。

## Production notes

## 生产环境备注

- Use `nanobot webui --background` when you do not want to keep a terminal open.
- Use `nanobot gateway status`, `logs`, `restart`, and `stop` to manage a
  background gateway.
- If you expose the WebUI beyond localhost, set a token issue secret and review
  workspace/tool access.

- 当不想保持终端打开时，请使用 `nanobot webui --background`。
- 使用 `nanobot gateway status`、`logs`、`restart` 和 `stop` 来管理后台网关。
- 如果将 WebUI 暴露到 localhost 以外，请设置令牌签发密钥并审查工作区/工具访问权限。

## Security notes

## 安全说明

- The first-run WebUI path binds to `127.0.0.1` by default.
- Do not expose the WebUI on a LAN or public host without an intentional access
  model.
- Keep file and shell tools scoped to the workspace before inviting other users.

- 首次运行的 WebUI 路径默认绑定到 `127.0.0.1`。
- 在没有明确的访问模型的情况下，不要将 WebUI 暴露在局域网或公共主机上。
- 在邀请其他用户之前，请确保文件和 shell 工具限定在特定工作区内。

## Troubleshooting

## 故障排除

- The WebUI is served by the WebSocket channel on port `8765` by default.
- The gateway health endpoint is separate from the browser UI.
- If the page opens but messages fail, check provider setup with
  `nanobot agent -m "Hello!"`.

- WebUI 默认通过端口 `8765` 的 WebSocket 通道提供。
- 网关健康检查端点与浏览器 UI 是分离的。
- 如果页面能打开但消息失败，请使用 `nanobot agent -m "Hello!"` 检查提供者设置。

## Related nanobot docs

## 相关 nanobot 文档

- [Nanobot WebUI](../webui.md)
- [Quick Start](../quick-start.md)
- [WebSocket protocol](../websocket.md)
- [Configuration](../configuration.md)

- [Nanobot WebUI](../webui.md)
- [快速开始](../quick-start.md)
- [WebSocket 协议](../websocket.md)
- [配置](../configuration.md)
