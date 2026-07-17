# Build a Telegram AI Agent with nanobot

# 使用 nanobot 构建 Telegram AI Agent

This guide connects nanobot to Telegram so a paired Telegram user can message a
self-hosted AI agent backed by your normal nanobot config, tools, memory, and
workspace.

本指南将 nanobot 连接到 Telegram，使配对的 Telegram 用户能够向一个基于你正常 nanobot 配置、工具、记忆和工作区的自托管 AI 智能体发送消息。

## What this guide builds

## 本指南构建的内容

- a Telegram bot created through BotFather
- the `telegram` channel enabled in nanobot
- a running nanobot gateway
- one pairing-approved Telegram account

- 一个通过 BotFather 创建的 Telegram 机器人
- nanobot 中启用的 `telegram` 通道
- 一个运行的 nanobot 网关
- 一个通过配对审核的 Telegram 账户

## Prerequisites

## 前提条件

- A working nanobot CLI reply:

- 一个工作的 nanobot CLI 回复：

```bash
nanobot agent -m "Hello!"
```

- A Telegram account.
- A bot token from `@BotFather`.

- 一个 Telegram 账户。
- 一个来自 `@BotFather` 的机器人令牌。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the Telegram channel

## 启用 Telegram 通道

Install the optional channel dependency:

安装可选的通道依赖：

```bash
nanobot plugins enable telegram
```

Merge this snippet into `~/.nanobot/config.json`:

将此代码片段合并到 `~/.nanobot/config.json` 中：

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN"
    }
  }
}
```

Omitting `allowFrom` enables pairing-only mode. The first DM from a new user
gets a pairing code instead of agent access.

省略 `allowFrom` 启用仅配对模式。新用户的第一条私信会收到配对码而不是代理访问权限。

Telegram uses long polling by default. Webhook mode is available for public
HTTPS deployments; start with long polling for the first test.

Telegram 默认使用长轮询。Webhook 模式适用于公开的 HTTPS 部署；初次测试时请先使用长轮询。

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

Leave the gateway running while you test messages.

测试消息时保持网关运行。

## Test a message

## 测试消息

Open Telegram, DM the bot, and send:

打开 Telegram，向机器人发送私信并发送：

```text
Hello from Telegram
```

The bot should reply with a pairing code. Approve it from an already trusted
surface, such as the local CLI:

机器人应回复一个配对码。在已信任的界面（例如本地 CLI）中批准该代码：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

Send the message again after approval. The reply should use the same model and
workspace as your local CLI check.

批准后再次发送消息。回复应使用与你本地 CLI 检查相同的模型和工作区。

## Security notes

## 安全注意事项

- Prefer pairing-only mode for first setup. Add `allowFrom` only when you want a
  static allowlist instead of code approval.
- Do not use `allowFrom: ["*"]` unless the bot is isolated or intentionally public.
- Rotate the BotFather token if it is pasted into logs or shared files.
- Review tool access before adding group chats or more users.

- 首次设置时建议使用仅配对模式。仅当你想要静态允许列表而不是代码审核时才添加 `allowFrom`。
- 除非机器人已隔离或有意公开，否则不要使用 `allowFrom: ["*"]`。
- 如果 BotFather 令牌粘贴在日志或共享文件中，请轮换它。
- 在添加群聊或更多用户之前，请审查工具访问权限。

## Troubleshooting

## 故障排除

- If the channel is not listed, run `nanobot plugins enable telegram` again in
  the same Python environment.
- If messages do not arrive, run `nanobot gateway --verbose` and check the bot
  token.
- If a first DM returns a pairing code, that is expected. Approve the code before
  testing normal agent replies.
- If Telegram Web shows unsupported rich messages, keep `richMessages` disabled.

- 如果未列出该通道，请在相同的 Python 环境中再次运行 `nanobot plugins enable telegram`。
- 如果消息未到达，请运行 `nanobot gateway --verbose` 并检查机器人令牌。
- 如果第一条私信返回配对码，这是正常的。在测试正常代理回复之前，请先批准该代码。
- 如果 Telegram Web 显示不支持富消息，请保持 `richMessages` 禁用。

## Next: memory, automations, MCP tools

## 下一步：记忆、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [AI Agent Memory](./ai-agent-memory.md)
- [Long-running AI Agent](./long-running-ai-agent.md)
- [Configure MCP tools](./configure-mcp-tools.md)

- [聊天应用参考](../chat-apps.md)
- [AI 代理记忆](./ai-agent-memory.md)
- [长时间运行的 AI 代理](./long-running-ai-agent.md)
- [配置 MCP 工具](./configure-mcp-tools.md)
