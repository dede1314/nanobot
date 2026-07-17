# Build a WeChat AI Agent with nanobot

# 使用 nanobot 构建微信 AI 代理

This guide connects nanobot to WeChat through the `weixin` channel. The channel
uses HTTP long polling with QR-code login through the supported upstream API.

本指南将 nanobot 通过 `weixin` 频道连接到微信。该频道
使用 HTTP 长轮询并通过支持的上游 API 扫码登录。

## What this guide builds

## 本指南构建的内容

- the `weixin` channel enabled in nanobot
- a QR-code login session
- one pairing-approved WeChat sender
- a running gateway for message delivery

- 启用了 `weixin` 频道的 nanobot
- 扫码登录会话
- 一对已授权的微信发送者
- 运行中的消息传递网关

## Prerequisites

## 前置条件

- A working local nanobot reply:

- 一个可用的本地 nanobot 回复：

```bash
nanobot agent -m "Hello!"
```

- A WeChat account that can complete QR-code login.

- 一个可以完成扫码登录的微信账号。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the WeChat channel

## 启用微信频道

Install the optional channel dependency:

安装可选的频道依赖项：

```bash
nanobot plugins enable weixin
```

Merge this snippet into `~/.nanobot/config.json`:

将以下代码片段合并到 `~/.nanobot/config.json` 中：

```json
{
  "channels": {
    "weixin": {
      "enabled": true
    }
  }
}
```

Omitting `allowFrom` enables pairing-only mode. The first private WeChat message
from a new sender gets a pairing code instead of agent access.

省略 `allowFrom` 将启用仅配对模式。新发送者的第一条私密微信消息
将收到配对码，而不是代理访问权限。

Log in:

登录：

```bash
nanobot channels login weixin
```

Use `--force` if you need to discard saved login state and authenticate again.

如果你需要丢弃保存的登录状态并重新进行身份验证，请使用 `--force`。

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

Send a private WeChat message to the bot. It should reply with a pairing code.
Approve it from a trusted local surface:

向机器人发送一条私密微信消息。它应该回复一个配对码。
从受信任的本地界面批准它：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

Send the message again after approval and watch gateway logs for the sender ID
and reply.

批准后再次发送消息，并在网关日志中查看发送者 ID
和回复。

## Security notes

## 安全说明

- Prefer pairing-only mode for first setup. Add `allowFrom` only when you want a
  static allowlist.
- Treat saved login state as sensitive account access.
- Avoid connecting personal accounts to untrusted workspaces or broad tool
  permissions.

- 首次设置时首选仅配对模式。仅在需要静态允许列表时
  添加 `allowFrom`。
- 将保存的登录状态视为敏感的账户访问信息。
- 避免将个人账号连接到不受信任的工作区或广泛的工具
  权限。

## Troubleshooting

## 故障排查

- If login fails, rerun `nanobot channels login weixin --force`.
- If a first private message returns a pairing code, that is expected. Approve
  the code before testing normal agent replies.
- If messages are denied without a pairing code, check gateway logs for whether
  WeChat provided the context token required for nanobot to reply.
- If polling disconnects, restart the gateway and check network reachability to
  the upstream service.

- 如果登录失败，请重新运行 `nanobot channels login weixin --force`。
- 如果第一条私密消息返回配对码，这是预期的。在测试正常代理回复
  之前，请先批准该代码。
- 如果在没有配对码的情况下消息被拒绝，请检查网关日志，查看
  微信是否提供了 nanobot 进行回复所需的上下文令牌。
- 如果轮询断开连接，请重启网关并检查到上游服务的
  网络可达性。

## Next: memory, automations, MCP tools

## 下一步：记忆、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [AI Agent Memory](./ai-agent-memory.md)
- [Secure local AI agent](./secure-local-ai-agent.md)
- [Deployment](../deployment.md)

- [聊天应用参考](../chat-apps.md)
- [AI 代理记忆](./ai-agent-memory.md)
- [安全的本地 AI 代理](./secure-local-ai-agent.md)
- [部署](../deployment.md)
