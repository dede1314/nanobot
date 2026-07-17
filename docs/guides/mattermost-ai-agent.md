# Build a Mattermost AI Agent with nanobot

# 使用 nanobot 构建 Mattermost AI 代理

This guide connects nanobot to Mattermost through the built-in Mattermost
channel, using WebSocket events and the Mattermost REST API.

本指南通过 Mattermost 内置频道，使用 WebSocket 事件和 Mattermost REST API 将 nanobot 连接到 Mattermost。

## What this guide builds

## 本指南构建内容

- a Mattermost bot account or token
- the `mattermost` channel enabled in nanobot
- mention-only group behavior for first deployment
- one pairing-approved DM or mention test

- Mattermost 机器人账号或令牌
- 在 nanobot 中启用的 `mattermost` 频道
- 首次部署时的仅提及组行为
- 一个配对已批准的私聊或提及测试

## Prerequisites

## 前提条件

- A working local nanobot reply:

- 一个可工作的本地 nanobot 回复：

```bash
nanobot agent -m "Hello!"
```

- A Mattermost server URL.
- A bot token or personal access token for the bot account.

- Mattermost 服务器 URL。
- 机器人账号的机器人令牌或个人访问令牌。

## Install nanobot

## 安装 nanobot

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

## Enable the Mattermost channel

## 启用 Mattermost 频道

Merge this snippet into `~/.nanobot/config.json`:

将此代码片段合并到 `~/.nanobot/config.json` 中：

```json
{
  "channels": {
    "mattermost": {
      "enabled": true,
      "serverUrl": "https://mattermost.example.com",
      "token": "YOUR_MATTERMOST_TOKEN",
      "teamId": "YOUR_TEAM_ID",
      "groupPolicy": "mention",
      "replyInThread": true,
      "dm": {
        "policy": "allowlist"
      }
    }
  }
}
```

`teamId` scopes the channel to a Mattermost team. Keep `groupPolicy` as
`mention` for the first test.

`teamId` 将频道限定到 Mattermost 团队。首次测试时保持 `groupPolicy` 为 `"mention"`。

Mattermost DMs are open by default. Setting `dm.policy` to `"allowlist"` with no
`dm.allowFrom` entries makes new DM senders receive a pairing code. Approve the
code before using the bot normally.

Mattermost 私聊默认是开放的。设置 `dm.policy` 为 `"allowlist"` 且没有 `dm.allowFrom` 条目将使新的私聊发送者收到配对码。在使用机器人之前，请先批准该代码。

## Run nanobot gateway

## 运行 nanobot 网关

```bash
nanobot channels status
nanobot gateway
```

## Test a message

## 测试消息

DM the bot account. It should return a pairing code. Approve it from a trusted
local surface:

向机器人账号发送私聊。它应该返回一个配对码。从一个受信任的本地界面批准该码：

```bash
nanobot agent -m "/pairing approve ABCD-EFGH"
```

Then DM the bot again, or mention it in a channel where the bot has access:

然后再次向机器人发送私聊，或在机器人有权访问的频道中提及它：

```text
@nanobot Hello from Mattermost
```

## Security notes

## 安全注意事项

- Store the Mattermost token in an environment variable for deployed services.
- Keep `dm.policy` as `"allowlist"` when you want pairing-based approval.
- Use mention-only group behavior before opening the bot to busy channels.
- Review file and shell tools before inviting broad channel access.

- 在环境变量中存储 Mattermost 令牌以用于已部署的服务。
- 当你想要基于配对的批准时，保持 `dm.policy` 为 `"allowlist"`。
- 在将机器人开放到繁忙频道之前，使用仅提及组行为。
- 在邀请广泛的频道访问之前，审查文件和 shell 工具。

## Troubleshooting

## 故障排除

- If startup logs say `serverUrl and token must be configured`, check the
  camelCase config keys.
- If DMs are ignored, review the `dm` policy and pairing approval state.
- If channel messages are ignored, confirm the bot is mentioned and belongs to
  the team/channel.
- If thread replies are surprising, review `replyInThread` and
  `includeThreadContext`.

- 如果启动日志显示 `serverUrl and token must be configured`，请检查驼峰式配置键。
- 如果私聊被忽略，请审查 `dm` 策略和配对批准状态。
- 如果频道消息被忽略，请确认机器人已被提及且属于该团队/频道。
- 如果线程回复令人惊讶，请审查 `replyInThread` 和 `includeThreadContext`。

## Next: memory, automations, MCP tools

## 下一步：记忆、自动化、MCP 工具

- [Chat Apps reference](../chat-apps.md)
- [Pairing](../configuration.md#pairing)
- [Long-running AI Agent](./long-running-ai-agent.md)
- [Deployment](../deployment.md)

- [聊天应用参考](../chat-apps.md)
- [配对](../configuration.md#pairing)
- [长期运行的 AI 代理](./long-running-ai-agent.md)
- [部署](../deployment.md)
