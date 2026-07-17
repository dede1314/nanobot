# How to Connect an AI Agent to Chat Apps with nanobot

# 如何使用 nanobot 将 AI 代理连接到聊天应用

nanobot can run as a self-hosted chatbot or AI agent in Telegram, Discord,
Slack, WeChat, Email, Mattermost, and other chat apps. The gateway receives chat
messages, runs the agent, and sends replies back to the same channel.

nanobot 可以在 Telegram、Discord、
Slack、WeChat、Email、Mattermost 和其他聊天应用中作为自托管聊天机器人或 AI 代理运行。网关接收聊天
消息，运行代理，并将回复发送回同一频道。

## What you will build

## 你将构建什么

- a working local agent
- one enabled chat channel
- a running gateway
- a pairing-based approval flow or a narrow static allowlist

- 一个可工作的本地代理
- 一个已启用的聊天频道
- 一个运行中的网关
- 基于配对的审批流程或严格静态允许列表

## When to use this

## 何时使用本指南

Use chat apps when the agent should live where users already communicate:
private DMs, team channels, group chats, email threads, or bot workspaces.

当代理应该在用户已经沟通的地方运行时使用聊天应用：
私人私信、团队频道、群聊、邮件线程或机器人工作空间。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot webui
```

Send `Hello!` in the WebUI before adding a channel. Then choose one platform guide for the bot/account prerequisites:

在添加频道之前，请在 WebUI 中发送 `Hello!`。然后选择一个平台指南以获取机器人的账号先决条件：

- [Telegram AI agent](./telegram-ai-agent.md)
- [Discord AI agent](./discord-ai-agent.md)
- [Slack AI agent](./slack-ai-agent.md)
- [Feishu AI agent](./feishu-ai-agent.md)
- [WhatsApp AI agent](./whatsapp-ai-agent.md)
- [WeChat AI agent](./wechat-ai-agent.md)
- [QQ AI agent](./qq-ai-agent.md)
- [Email AI agent](./email-ai-agent.md)
- [Mattermost AI agent](./mattermost-ai-agent.md)

- [Telegram AI 代理](./telegram-ai-agent.md)
- [Discord AI 代理](./discord-ai-agent.md)
- [Slack AI 代理](./slack-ai-agent.md)
- [Feishu AI 代理](./feishu-ai-agent.md)
- [WhatsApp AI 代理](./whatsapp-ai-agent.md)
- [WeChat AI 代理](./wechat-ai-agent.md)
- [QQ AI 代理](./qq-ai-agent.md)
- [Email AI 代理](./email-ai-agent.md)
- [Mattermost AI 代理](./mattermost-ai-agent.md)

## Minimal working example

## 最小工作示例

Use the guided channel setup:

使用引导式频道设置：

1. Get the platform token, login state, webhook, or mailbox credentials.
2. Open **Settings → Channels** in the WebUI.
3. Choose the platform and open its setup panel.
4. Complete the credential or QR flow and install optional support if prompted.
5. Restart when the WebUI requests it.
6. Send a private test message.
7. Approve the pairing request in the WebUI when a DM-capable channel asks for one.

1. 获取平台令牌、登录状态、webhook 或邮箱凭据。
2. 在 WebUI 中打开 **设置 → 频道**。
3. 选择平台并打开其设置面板。
4. 完成凭据或二维码流程，并在提示时安装可选支持。
5. 当 WebUI 要求时重启。
6. 发送一条私人测试消息。
7. 当可私信的频道请求配对时，在 WebUI 中批准配对请求。

If your installed release does not show **Settings → Channels**, use the full [Chat Apps reference](../chat-apps.md#manual-setup-pattern) to configure the channel manually.

如果你安装的版本不显示 **设置 → 频道**，请使用完整的 [聊天应用参考](../chat-apps.md#manual-setup-pattern) 手动配置频道。

Check status from the terminal when you need a lower-level confirmation:

当需要更低级别的确认时，从终端检查状态：

```bash
nanobot channels status
```

The `nanobot webui` command already runs the gateway. For a chat-only or server deployment, start it directly:

`nanobot webui` 命令已经运行了网关。对于纯聊天或服务器部署，直接启动它：

```bash
nanobot gateway
```

Use the full [Chat Apps reference](../chat-apps.md) when you manage `config.json` directly or need platform-specific advanced settings.

当你直接管理 `config.json` 或需要平台特定的高级设置时，请使用完整的 [聊天应用参考](../chat-apps.md)。

## Production notes

## 生产环境说明

- Keep the gateway running as a service for always-on chat apps.
- Use mention-only group policies before opening a bot to busy channels.
- Use one channel at a time while debugging.
- Prefer DMs for first tests; pairing only works in DMs, and group chats add
  permissions and routing behavior.

- 将网关作为服务运行以保持聊天应用始终在线。
- 在向繁忙频道开放机器人之前，使用仅提及的群组策略。
- 在调试时一次只使用一个频道。
- 首次测试时首选私信；配对仅在私信中有效，且群聊会
  添加权限和路由行为。

## Security notes

## 安全说明

- Prefer pairing or explicit allowlists; do not use `allowFrom: ["*"]` outside
  an intentional sandbox.
- Rotate bot tokens if they are pasted into logs or shared files.
- Review file, shell, and web tool access before inviting other users.

- 优先使用配对或显式允许列表；不要在
  有意设计的沙盒之外使用 `allowFrom: ["*"]`。
- 如果机器人令牌被粘贴到日志或共享文件中，请轮换它们。
- 在邀请其他用户之前，请审查文件、shell 和 Web 工具的访问权限。

## Troubleshooting

## 故障排除

- If `nanobot channels status` does not show the channel, the config key or
  optional dependency is likely missing.
- If the first DM returns a pairing code, approve the pending request in the WebUI or use `/pairing approve <code>` from an authorized chat.
- If messages do not arrive, run `nanobot gateway --verbose` and compare
  platform credentials, event permissions, and allow lists.
- If group replies are unexpected, review that channel's group policy.

- 如果 `nanobot channels status` 没有显示该频道，很可能是配置键或
  可选依赖缺失。
- 如果第一条私信返回了配对码，请在 WebUI 中批准待处理的请求，或从已授权的聊天中使用 `/pairing approve <code>`。
- 如果消息未到达，请运行 `nanobot gateway --verbose` 并比较
  平台凭据、事件权限和允许列表。
- 如果群组回复出乎意料，请审查该频道的群组策略。

## Related nanobot docs

## 相关 nanobot 文档

- [Chat Apps](../chat-apps.md)
- [Configuration](../configuration.md#channel-settings)
- [Pairing](../configuration.md#pairing)
- [Deployment](../deployment.md)

- [聊天应用](../chat-apps.md)
- [配置](../configuration.md#channel-settings)
- [配对](../configuration.md#pairing)
- [部署](../deployment.md)
