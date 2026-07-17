# Build a Slack AI Agent with nanobot

# 使用 nanobot 构建 Slack AI 代理

This guide connects nanobot to Slack through Socket Mode. No public webhook URL
is required for the first working setup.

本指南通过 Socket 模式将 nanobot 连接到 Slack。首次设置无需公开 webhook URL。

## What this guide builds

## 本指南构建内容

- a Slack app with Socket Mode
- a bot token and app-level token
- the `slack` channel enabled in nanobot
- a DM pairing flow and mention test from an approved Slack user

- 带有 Socket 模式的 Slack 应用
- 机器人令牌和应用级令牌
- 在 nanobot 中启用的 `slack` 频道
- 来自已批准 Slack 用户的私信配对流程和提及测试

## Prerequisites

## 前置条件

- A working nanobot reply:

- 一个正常工作的 nanobot 回复：

```bash
nanobot agent -m "Hello!"
```

- Permission to create a Slack app in a workspace.

- 在工作区中创建 Slack 应用的权限。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the Slack channel

## 启用 Slack 频道

Install the optional channel dependency:

安装可选的频道依赖项：

```bash
nanobot plugins enable slack
```

In Slack, create an app, enable Socket Mode, create an app-level token with
`connections:write`, add bot scopes, subscribe to bot events, and install the
app to your workspace.

在 Slack 中创建应用，启用 Socket 模式，创建具有 `connections:write` 的应用级令牌，添加机器人作用域，订阅机器人事件，并将应用安装到您的工作区。

Merge this snippet into `~/.nanobot/config.json`:

将此代码片段合并到 `~/.nanobot/config.json`：

```json
{
  "channels": {
    "slack": {
      "enabled": true,
      "botToken": "xoxb-...",
      "appToken": "xapp-...",
      "groupPolicy": "mention",
      "dm": {
        "policy": "allowlist"
      }
    }
  }
}
```

Slack DMs are open by default. Setting `dm.policy` to `"allowlist"` with no
`dm.allowFrom` entries makes new DM senders receive a pairing code. Approve the
code before using the bot normally.

Slack 私信默认是开放的。设置 `dm.policy` 为 `"allowlist"` 且没有 `dm.allowFrom` 条目会使新的私信发送者收到一个配对代码。在使用机器人正常操作前，请先批准该代码。

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

DM the Slack bot directly. It should return a pairing code. Approve it from a
trusted local surface:

直接向 Slack 机器人发送私信。它应返回一个配对代码。从受信任的本地界面批准它：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

Then DM the bot again, or mention it in a channel:

然后再次向机器人发送私信，或在频道中提及它：

```text
@nanobot Hello from Slack
```

## Security notes

## 安全说明

- Keep `groupPolicy` as `mention` unless the bot is intentionally listening to
  every channel message.
- Keep `dm.policy` as `"allowlist"` when you want pairing-based approval.
- Use `groupAllowFrom` with allowlist mode for approved channels.
- Reinstall the Slack app after changing scopes.
- Keep bot and app tokens out of committed config files.

- 除非机器人有意监听每个频道消息，否则将 `groupPolicy` 保留为 `mention`。
- 当您希望使用基于配对的批准时，请将 `dm.policy` 保留为 `"allowlist"`。
- 在允许列表模式下使用 `groupAllowFrom`。
- 更改作用域后重新安装 Slack 应用。
- 不要将机器人令牌和应用级令牌提交到配置文件中。

## Troubleshooting

## 故障排除

- If Socket Mode fails, confirm the app-level token starts with `xapp-`.
- If the bot cannot send files, add `files:write`, reinstall the app, and
  restart nanobot.
- If a DM responds normally without pairing, check that `dm.policy` is
  `"allowlist"`.
- If channel messages are ignored, check event subscriptions and group policy.

- 如果 Socket 模式失败，请确认应用级令牌以 `xapp-` 开头。
- 如果机器人无法发送文件，请添加 `files:write`，重新安装应用，然后重启 nanobot。
- 如果私信无需配对即正常响应，请检查 `dm.policy` 是否为 `"allowlist"`。
- 如果频道消息被忽略，请检查事件订阅和组策略。

## Next: memory, automations, MCP tools

## 下一步：记忆、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [Configure web search](./configure-web-search.md)
- [Long-running AI Agent](./long-running-ai-agent.md)
- [Deployment](../deployment.md)

- [聊天应用参考](../chat-apps.md)
- [配置网络搜索](./configure-web-search.md)
- [长期运行的 AI 代理](./long-running-ai-agent.md)
- [部署](../deployment.md)
