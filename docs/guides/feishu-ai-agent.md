# Build a Feishu AI Agent with nanobot

# 使用 nanobot 构建 Feishu AI 代理

This guide connects nanobot to Feishu or Lark through the `feishu` channel. The
channel uses a WebSocket long connection, so the first setup does not require a
public webhook URL.

本指南通过 `feishu` 通道将 nanobot 连接到 Feishu 或 Lark。该通道使用 WebSocket 长连接，因此初次设置不需要公开 webhook URL。

## What this guide builds

## 本指南构建的内容

- a Feishu/Lark bot app connected to nanobot
- the `feishu` channel enabled in `config.json`
- one pairing-approved Feishu or Lark user
- mention-only group behavior for first deployment

- 一个连接到 nanobot 的 Feishu/Lark 机器人应用
- 在 `config.json` 中启用了 `feishu` 通道
- 一个已批准配对的 Feishu 或 Lark 用户
- 首次部署时为仅提及组行为

## Prerequisites

## 前提条件

- A working local nanobot reply:

- 一个可用的本地 nanobot 回复：

```bash
nanobot agent -m "Hello!"
```

- A Feishu or Lark account that can create or approve bot apps.
- Permission to run `nanobot gateway` continuously.

- 一个可以创建或批准机器人应用的 Feishu 或 Lark 账户。
- 运行 `nanobot gateway` 连续运行（不间断运行）的权限。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the Feishu channel

## 启用 Feishu 通道

Install the optional channel dependency:

安装可选的通道依赖：

```bash
nanobot plugins enable feishu
```

The easiest path is QR login:

最简单的路径是二维码登录：

```bash
nanobot channels login feishu
```

Open the printed URL or scan the QR code. nanobot writes the generated `appId`,
`appSecret`, `domain`, and `enabled` fields into the active config.

打开打印出的 URL 或扫描二维码。nanobot 会将生成的 `appId`、`appSecret`、`domain` 和 `enabled` 字段写入当前配置。

If QR login is unavailable, create a Feishu/Lark app manually and merge this
shape into `~/.nanobot/config.json`:

如果二维码登录不可用，请手动创建一个 Feishu/Lark 应用并将其合并到 `~/.nanobot/config.json` 中：

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxx",
      "appSecret": "xxx",
      "groupPolicy": "mention",
      "streaming": true,
      "domain": "feishu"
    }
  }
}
```

Omitting `allowFrom` enables pairing-only mode. A new user should DM the bot,
get a pairing code, and be approved before using the bot normally.

省略 `allowFrom` 将启用仅配对模式。新用户应首先向机器人发送私信（DM），获取配对码，并在正常使用机器人之前进行批准。

For manual apps, enable the Bot capability, receive-message events, and Long
Connection mode. If your app cannot get the `cardkit:card:write` permission,
set `"streaming": false`.

对于手动创建的应用，启用机器人功能、接收消息事件和长连接模式。如果您的应用无法获取 `cardkit:card:write` 权限，请设置 `"streaming": false`。

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

DM the bot first. It should return a pairing code. Approve it from a trusted
local surface:

首先向机器人发送私信。它应返回一个配对码。从受信任的本地终端批准它：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

After approval, DM the bot again or mention it in a group chat:

批准后，再次向机器人发送私信或在群聊中提及它：

```text
@nanobot Hello from Feishu
```

## Security notes

## 安全说明

- Prefer pairing-only mode for first setup. Add `allowFrom` only when you want a
  static allowlist.
- Keep `groupPolicy` as `"mention"` before inviting the bot into busy groups.
- Store app secrets through environment variables for deployed services.
- Review file, shell, and web tool access before adding more users.

- 首次设置时首选仅配对模式。仅在您想要静态允许列表时才添加 `allowFrom`。
- 在将机器人邀请到繁忙群组之前，将 `groupPolicy` 保留为 `"mention"`。
- 通过环境变量存储应用密钥，用于已部署的服务。
- 在添加更多用户之前，请审查文件、shell 和 Web 工具的访问权限。

## Troubleshooting

## 故障排除

- If QR login is unavailable, use manual app setup from the full chat-apps
  reference.
- If streaming cards fail, confirm `cardkit:card:write` or set
  `"streaming": false`.
- If no messages arrive, check Feishu/Lark event permissions, Long Connection
  mode, and `nanobot gateway --verbose`.
- If a first DM returns a pairing code, approve it before testing normal
  replies.

- 如果二维码登录不可用，请使用完整聊天应用参考中的手动应用设置。
- 如果流式卡片失败，请确认 `cardkit:card:write` 或设置 `"streaming": false`。
- 如果没有收到消息，请检查 Feishu/Lark 事件权限、长连接模式和 `nanobot gateway --verbose`。
- 如果首次私信返回的是配对码，请在测试正常回复之前批准它。

## Next: memory, automations, MCP tools

## 下一步：记忆、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [Pairing](../configuration.md#pairing)
- [AI Agent Memory](./ai-agent-memory.md)
- [Configure MCP tools](./configure-mcp-tools.md)

- [聊天应用参考](../chat-apps.md)
- [配对](../configuration.md#pairing)
- [AI 代理记忆](./ai-agent-memory.md)
- [配置 MCP 工具](./configure-mcp-tools.md)
