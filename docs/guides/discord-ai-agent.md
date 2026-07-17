# Build a Discord AI Agent with nanobot

# 使用 nanobot 构建Discord AI代理

This guide connects nanobot to Discord so a Discord user or server channel can
talk to your self-hosted AI agent through the nanobot gateway.

本指南将 nanobot 连接到 Discord，以便 Discord 用户或服务器频道可以通过 nanobot 网关与您的自托管 AI 代理进行对话。

## What this guide builds

## 本指南将构建的内容

- a Discord bot application
- Message Content intent enabled
- the `discord` channel enabled in nanobot
- one direct message or mention test

- 一个 Discord 机器人应用
- 启用了消息内容意图（Message Content intent）
- 在 nanobot 中启用了 `discord` 频道
- 一个直接消息或提及测试

## Prerequisites

## 前置要求

- A working local nanobot reply:

- 一个可工作的本地 nanobot 回复：

```bash
nanobot agent -m "Hello!"
```

- Access to the Discord Developer Portal.
- A Discord server where you can invite a bot.

- 访问 Discord 开发者门户。
- 一个您可以邀请机器人的 Discord 服务器。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the Discord channel

## 启用 Discord 频道

Install the optional channel dependency:

安装可选的频道依赖：

```bash
nanobot plugins enable discord
```

Create a Discord application, add a bot, copy the token, and enable
`MESSAGE CONTENT INTENT` in the bot settings.

创建一个 Discord 应用，添加一个机器人，复制令牌，并在机器人设置中启用
`MESSAGE CONTENT INTENT`。

Merge this snippet into `~/.nanobot/config.json`:

将此代码片段合并到 `~/.nanobot/config.json` 中：

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowChannels": [],
      "groupPolicy": "mention",
      "streaming": true
    }
  }
}
```

Omitting `allowFrom` enables pairing-only mode. A new user should DM the bot
first, get a pairing code, and be approved before using the bot in servers.

省略 `allowFrom` 将启用仅配对模式。新用户应先向机器人发送 DM
，获取配对码，并在使用机器人的服务器之前获得批准。

Invite the bot with permissions to read history and send messages.

使用读取历史和发送消息的权限邀请机器人。

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

Send the bot a DM first. It should return a pairing code. Approve it from a
trusted local surface:

首先向机器人发送 DM。它应该返回一个配对码。从受信任的本地界面批准它：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

After approval, mention it in an allowed server channel:

批准后，在允许的服务器频道中提及它：

```text
@your-bot Hello from Discord
```

## Security notes

## 安全说明

- Keep `groupPolicy` as `mention` for first deployment.
- Use `allowChannels` for server channels where the bot should operate.
- Prefer pairing-only mode for user access; add `allowFrom` only when you want a
  static allowlist.
- Avoid open group behavior in busy channels until session routing is clear.
- Review tool access before inviting the bot into shared servers.

- 首次部署时保持 `groupPolicy` 为 `mention`。
- 对机器人应操作的服务器频道使用 `allowChannels`。
- 对用户访问优先使用仅配对模式；仅在需要静态白名单时添加 `allowFrom`。
- 在会话路由明确之前，避免在繁忙频道中采用开放的群组行为。
- 在将机器人邀请到共享服务器之前，审查工具访问权限。

## Troubleshooting

## 故障排除

- If no messages arrive, confirm Message Content intent is enabled.
- If a DM returns a pairing code, approve it before testing normal replies.
- If server messages are ignored, check pairing approval, `allowChannels`, and
  whether the bot was mentioned.
- If the bot cannot reply, confirm the invite permissions and channel overrides.

- 如果没有消息到达，请确认已启用消息内容意图。
- 如果 DM 返回了配对码，请在测试普通回复之前批准它。
- 如果服务器消息被忽略，请检查配对批准、`allowChannels` 以及是否提及了机器人。
- 如果机器人无法回复，请确认邀请权限和频道覆盖设置。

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
