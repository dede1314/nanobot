# Build an Email AI Agent with nanobot

# 使用 nanobot 构建一个邮件 AI 代理

This guide turns nanobot into an email AI agent that polls IMAP for accepted
messages and replies through SMTP.

本指南将 nanobot 转换为一个邮件 AI 代理，用于轮询 IMAP 接收已接受的消息，并通过 SMTP 回复。

## What this guide builds

## 本指南构建内容

- a dedicated mailbox for nanobot
- IMAP and SMTP credentials in `config.json`
- an allowed sender list
- a gateway process that polls and replies

- 为 nanobot 设置一个专用邮箱
- 在 `config.json` 中配置 IMAP 和 SMTP 凭据
- 设置一个允许的发件人列表
- 一个用于轮询和回复的网关进程

## Prerequisites

## 前置条件

- A working local nanobot reply:

- 一个可用的本地 nanobot 回复指令：

```bash
nanobot agent -m "Hello!"
```

- A mailbox for the bot.
- IMAP and SMTP access. For Gmail, use an app password rather than your account
  password.

- 为机器人设置一个邮箱。
- 具有 IMAP 和 SMTP 访问权限。对于 Gmail，请使用应用专用密码，而不是您的账户密码。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the Email channel

## 启用邮件通道

Merge this snippet into `~/.nanobot/config.json` and replace the addresses and
passwords:

将此代码片段合并到 `~/.nanobot/config.json` 中，并替换地址和密码：

```json
{
  "channels": {
    "email": {
      "enabled": true,
      "consentGranted": true,
      "imapHost": "imap.gmail.com",
      "imapPort": 993,
      "imapUsername": "my-nanobot@gmail.com",
      "imapPassword": "your-app-password",
      "smtpHost": "smtp.gmail.com",
      "smtpPort": 587,
      "smtpUsername": "my-nanobot@gmail.com",
      "smtpPassword": "your-app-password",
      "fromAddress": "my-nanobot@gmail.com",
      "allowFrom": ["your-real-email@gmail.com"],
      "autoReplyEnabled": true
    }
  }
}
```

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

Send an email from an address in `allowFrom` to the bot mailbox. Keep the
gateway running long enough for the polling interval to receive it.

从 `allowFrom` 中的地址向机器人邮箱发送一封邮件。保持网关运行足够长的时间，以便轮询间隔能够接收到邮件。

## Security notes

## 安全注意事项

- Use a dedicated mailbox, not your primary personal inbox.
- Set `consentGranted` to `false` to fully disable mailbox access.
- Email does not use DM pairing. Keep `allowFrom` narrow; `["*"]` accepts mail
  from anyone.
- Use environment variables for mailbox passwords.
- Enable attachment types only when the agent needs them.

- 使用专用邮箱，而不是您的主要个人收件箱。
- 将 `consentGranted` 设置为 `false` 以完全禁用邮箱访问。
- 邮件不使用 DM 配对。请保持 `allowFrom` 收窄；`["*"]` 会接受来自任何人的邮件。
- 使用环境变量存储邮箱密码。
- 仅在代理需要时启用附件类型。

## Troubleshooting

## 故障排除

- If login fails, confirm IMAP/SMTP access and app-password setup.
- If the bot reads but does not reply, check `autoReplyEnabled`, SMTP settings,
  and allowed sender addresses.
- If attachments are missing, review `allowedAttachmentTypes`, size limits, and
  gateway logs.

- 如果登录失败，请确认 IMAP/SMTP 访问权限和应用专用密码设置。
- 如果机器人只读取但不回复，请检查 `autoReplyEnabled`、SMTP 设置和允许的发件人地址。
- 如果附件缺失，请检查 `allowedAttachmentTypes`、大小限制和网关日志。

## Next: memory, automations, MCP tools

## 下一步：记忆、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [Secure local AI agent](./secure-local-ai-agent.md)
- [AI Agent Memory](./ai-agent-memory.md)
- [OpenAI-compatible agent API](./openai-compatible-agent-api.md)

- [聊天应用参考](../chat-apps.md)
- [安全本地 AI 代理](./secure-local-ai-agent.md)
- [AI 代理记忆](./ai-agent-memory.md)
- [OpenAI 兼容代理 API](./openai-compatible-agent-api.md)
