# Build a QQ AI Agent with nanobot

# 使用 nanobot 构建 QQ AI Agent

This guide connects nanobot to QQ through the official `qq` channel. The
official channel uses the botpy SDK and currently focuses on private messages.
For QQ group chat and OneBot v11 workflows, use the Napcat section in the full
chat-apps reference.

本指南将 nanobot 通过官方 `qq` 频道连接到 QQ。
官方频道使用 botpy SDK，目前专注于私聊。
对于 QQ 群聊和 OneBot v11 工作流，请使用完整聊天应用参考中的 Napcat 章节。

## What this guide builds

## 本指南构建的内容

- a QQ bot application
- the `qq` channel enabled in nanobot
- one pairing-approved QQ private sender
- a running nanobot gateway

- 一个 QQ 机器人应用
- nanobot 中启用的 `qq` 频道
- 一个已通过配对批准的 QQ 私聊发送者
- 一个运行中的 nanobot 网关

## Prerequisites

## 前置条件

- A working local nanobot reply:

- 一个可用的本地 nanobot 回复：

```bash
nanobot agent -m "Hello!"
```

- Access to the QQ Open Platform.
- A QQ account added to the bot sandbox for testing.

- 能够访问 QQ 开放平台。
- 一个已添加到机器人沙箱测试成员的 QQ 账号。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the QQ channel

## 启用 QQ 频道

Install the optional channel dependency:

安装可选的频道依赖：

```bash
nanobot plugins enable qq
```

In the QQ Open Platform, create a bot application and copy the AppID and
AppSecret. Add your QQ account to the sandbox test members, then merge this
snippet into `~/.nanobot/config.json`:

在 QQ 开放平台上创建一个机器人应用并复制 AppID 和
AppSecret。将你的 QQ 账号添加到沙箱测试成员，然后将此
片段合并到 `~/.nanobot/config.json` 中：

```json
{
  "channels": {
    "qq": {
      "enabled": true,
      "appId": "YOUR_APP_ID",
      "secret": "YOUR_APP_SECRET",
      "msgFormat": "plain"
    }
  }
}
```

Omitting `allowFrom` enables pairing-only mode. A new private sender should get
a pairing code before normal agent access.

省略 `allowFrom` 将启用仅配对模式。新的私聊发送者应在获得
配对码后才能进行正常的 agent 访问。

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

Send the QQ bot a private message from a sandbox account. It should return a
pairing code. Approve it from a trusted local surface:

从沙箱账号向 QQ 机器人发送一条私聊消息。它应返回一个
配对码。从受信任的本地环境批准该配对码：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

Send the message again after approval.

批准后再次发送消息。

## Security notes

## 安全注意事项

- Prefer pairing-only mode for first setup. Add `allowFrom` only when you want a
  static allowlist.
- Keep sandbox testing separate from production publishing.
- Store QQ AppSecret through environment variables for deployed services.
- Use Napcat only when you intentionally need a QQ account bridge and group chat
  features.

- 首次设置时建议使用仅配对模式。仅在希望使用
  静态白名单时才添加 `allowFrom`。
- 将沙箱测试与生产发布分开进行。
- 在已部署的服务中通过环境变量存储 QQ AppSecret。
- 只有在有意需要 QQ 账号桥接和群聊功能时，才使用 Napcat。

## Troubleshooting

## 故障排除

- If private messages do not arrive, confirm the sender is in the QQ bot sandbox
  and the gateway is running.
- If output formatting is unreliable, keep `msgFormat` as `"plain"`.
- If a first private message returns a pairing code, approve it before testing
  normal replies.
- If you need QQ groups, see the Napcat section in the full chat-apps reference.

- 如果私聊消息未到达，请确认发送者已在 QQ 机器人沙箱中
  且网关正在运行。
- 如果输出格式不稳定，请保持 `msgFormat` 为 `"plain"`。
- 如果第一条私聊消息返回了配对码，请在测试
  正常回复之前批准它。
- 如果需要 QQ 群，请查看完整聊天应用参考中的 Napcat 章节。

## Next: memory, automations, MCP tools

## 下一步：内存、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [Pairing](../configuration.md#pairing)
- [AI Agent Memory](./ai-agent-memory.md)
- [Configure MCP tools](./configure-mcp-tools.md)

- [聊天应用参考](../chat-apps.md)
- [配对](../configuration.md#pairing)
- [AI Agent 内存](./ai-agent-memory.md)
- [配置 MCP 工具](./configure-mcp-tools.md)
