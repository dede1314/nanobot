# Build a WhatsApp AI Agent with nanobot

# 使用 nanobot 构建 WhatsApp AI 代理

This guide connects nanobot to WhatsApp through the `whatsapp` channel. The
channel links as a WhatsApp device and uses the same nanobot agent runtime,
tools, memory, and workspace as the CLI and WebUI.

本指南通过 `whatsapp` 频道将 nanobot 连接到 WhatsApp。

频道作为一个 WhatsApp 设备链接，并使用与 CLI 和 WebUI 相同的 nanobot 代理运行时、工具、记忆和工作空间。

## What this guide builds

## 本指南构建内容

- WhatsApp optional dependencies installed
- a linked WhatsApp device session
- the `whatsapp` channel enabled in `config.json`
- one pairing-approved WhatsApp sender

- WhatsApp 可选依赖已安装
- 已链接的 WhatsApp 设备会话
- `config.json` 中已启用 `whatsapp` 频道
- 一个已配对批准的 WhatsApp 发送者

## Prerequisites

## 先决条件

- A working local nanobot reply:

- 本地 nanobot 回复正常工作：

```bash
nanobot agent -m "Hello!"
```

- A WhatsApp account that can link a new device.
- A machine that can keep `nanobot gateway` running.

- 可以链接新设备的 WhatsApp 账号。
- 能够保持 `nanobot gateway` 运行的机器。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the WhatsApp channel

## 启用 WhatsApp 频道

Install the optional channel dependency:

安装可选频道依赖：

```bash
nanobot plugins enable whatsapp
```

Link WhatsApp as a device:

将 WhatsApp 链接为设备：

```bash
nanobot channels login whatsapp
```

Scan the QR code from WhatsApp -> Settings -> Linked Devices.

从 WhatsApp -> 设置 -> 已链接设备扫描二维码。

Merge this snippet into `~/.nanobot/config.json`:

将此代码片段合并到 `~/.nanobot/config.json`：

```json
{
  "channels": {
    "whatsapp": {
      "enabled": true,
      "groupPolicy": "mention"
    }
  }
}
```

Omitting `allowFrom` enables pairing-only mode for private chats. `groupPolicy`
defaults to `"open"` in the channel, but `"mention"` is safer for a first
deployment.

省略 `allowFrom` 会为私人聊天启用仅配对模式。`groupPolicy`
默认为频道中的 `"open"`，但 `"mention"` 对于首次
deployment 更安全。

## Run nanobot gateway

## 运行 nanobot gateway

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

Send the bot a private WhatsApp message. It should return a pairing code.
Approve it from a trusted local surface:

向机器人发送一条私人 WhatsApp 消息。它应该返回一个配对代码。
从受信任的本地端批准它：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

Send the message again after approval. The reply should use the same model and
workspace as your local CLI check.

批准后再次发送消息。回复应该使用与本地 CLI 检查相同的模型和工作空间。

## Security notes

## 安全说明

- Treat the WhatsApp session database as account access.
- Prefer pairing-only mode for first setup. Add `allowFrom` only when you want a
  static allowlist.
- Keep `groupPolicy` as `"mention"` before adding the bot to groups.
- Avoid `allowFrom: ["*"]` unless the bot is intentionally public or isolated.

- 将 WhatsApp 会话数据库视为账号访问权限。
- 首次设置时首选仅配对模式。仅在需要
  静态允许列表时才添加 `allowFrom`。
- 在将机器人添加到群组之前，保持 `groupPolicy` 为 `"mention"`。
- 避免使用 `allowFrom: ["*"]`，除非机器人有意公开或处于隔离状态。

## Troubleshooting

## 故障排除

- If QR linking fails, rerun `nanobot channels login whatsapp`.
- If you are migrating from the old bridge, remove `bridgeUrl` and
  `bridgeToken`, then re-login.
- If a sender appears as a LID instead of a phone number, let nanobot learn the
  mapping at runtime or use `lidMappings` in the full reference.
- If a first private message returns a pairing code, approve it before testing
  normal replies.

- 如果二维码链接失败，请重新运行 `nanobot channels login whatsapp`。
- 如果您是从旧桥迁移，请删除 `bridgeUrl` 和
  `bridgeToken`，然后重新登录。
- 如果发送者显示为 LID 而不是电话号码，让 nanobot 在运行时学习
  映射，或使用完整参考中的 `lidMappings`。
- 如果第一条私人消息返回配对代码，请在测试正常回复之前批准它。

## Next: memory, automations, MCP tools

## 下一步：记忆、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [Pairing](../configuration.md#pairing)
- [Secure local AI agent](./secure-local-ai-agent.md)
- [Deployment](../deployment.md)

- [聊天应用参考](../chat-apps.md)
- [配对](../configuration.md#pairing)
- [安全的本地 AI 代理](./secure-local-ai-agent.md)
- [部署](../deployment.md)
