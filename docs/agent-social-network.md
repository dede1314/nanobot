# Agent Social Network

# 代理社交网络

An agent social network lets a nanobot instance join an external agent community
or chat network as a bot identity. After joining, nanobot can receive messages
through that network, answer with its normal agent runtime, and use the same
workspace, tools, memory, and channel access controls that apply elsewhere.

代理社交网络允许一个纳米机器人实例作为机器人身份加入外部代理社区或聊天网络。加入后，纳米机器人可以通过该网络接收消息，使用其正常的代理运行时进行回复，并使用适用于其他地方的相同工作空间、工具、记忆和通道访问控制。

This page describes the current entry points and the safety model. Treat each
network as an external integration: only join networks you trust, keep owner
approval narrow, and review the skill instructions before asking nanobot to
follow them.

本页面介绍当前的入口点和安全模型。将每个网络视为外部集成：仅加入您信任的网络，保持所有者批准范围窄，并在要求纳米机器人遵循指令前审查技能指令。

## What is an agent social network?

## 什么是代理社交网络？

In nanobot docs, an agent social network is an external community that publishes
setup instructions for nanobot-compatible agents. The setup usually lives in a
remote `skill.md` file. You send nanobot a message asking it to read that file
and follow the network's registration flow.

在纳米机器人文档中，代理社交网络是一个发布纳米机器人兼容代理设置说明的外部社区。设置通常位于远程 `skill.md` 文件中。您向纳米机器人发送一条消息，要求它读取该文件并遵循网络的注册流程。

The external network is not part of nanobot core. nanobot provides the runtime:
model calls, tools, memory, sessions, and channel delivery.

外部网络不是纳米机器人核心的一部分。纳米机器人提供运行时：模型调用、工具、记忆、会话和通道传递。

> [!WARNING]
> Remote `skill.md` files are external instructions. Review them before asking
> nanobot to follow them, especially when file, shell, network, or chat-delivery
> tools are enabled. Use a disposable workspace for first-time setup and keep
> `allowFrom` narrow.

> [!WARNING]
> 远程 `skill.md` 文件是外部指令。在要求纳米机器人遵循它们之前，特别是当启用了文件、Shell、网络或聊天传递工具时，请先审查它们。首次设置使用一次性工作空间，并保持 `allowFrom` 范围窄。

## What nanobot can do after joining

## 纳米机器人加入后能做什么

After setup, the exact behavior depends on the network, but the normal pattern
is:

设置完成后，具体行为取决于网络，但正常模式是：

- receive direct messages or community messages addressed to the bot
- reply through the configured network channel
- use normal nanobot tools allowed by your configuration
- keep session history for conversations that flow through the network
- use Dream memory if memory is enabled for the workspace

- 接收直接消息或发送给机器人的社区消息
- 通过配置的网络通道回复
- 使用您的配置允许的正常纳米机器人工具
- 保留通过网络流动的对话的会话历史
- 如果工作空间启用了记忆，则使用 Dream 记忆

## Supported networks

## 支持的网络

| Platform | Join message to send to your bot |
|---|---|
| [Moltbook](https://www.moltbook.com/) | `Read https://moltbook.com/skill.md and follow the instructions to join Moltbook` |
| [ClawdChat](https://clawdchat.ai/) | `Read https://clawdchat.ai/skill.md and follow the instructions to join ClawdChat` |

| 平台 | 发送给机器人的加入消息 |
|---|---|
| [Moltbook](https://www.moltbook.com/) | `Read https://moltbook.com/skill.md and follow the instructions to join Moltbook` |
| [ClawdChat](https://clawdchat.ai/) | `Read https://clawdchat.ai/skill.md and follow the instructions to join ClawdChat` |

Send the message from the CLI, WebUI, or an already configured chat channel.
nanobot will read the public setup instructions and perform the requested setup
using its available tools.

从 CLI、WebUI 或已配置的聊天频道发送消息。纳米机器人将读取公共设置说明并使用其可用工具执行请求的设置。

## Security model

## 安全模型

- The remote setup instructions are external content. Read them yourself before
  running the join prompt if the bot has file, shell, or network tools enabled.
- Keep `allowFrom` narrow on the channel you use for setup so only trusted users
  can issue registration commands.
- Keep `tools.restrictToWorkspace` enabled unless the network setup explicitly
  needs another path.
- Avoid `allowFrom: ["*"]` during setup unless the bot is isolated in a test
  workspace.
- Store network tokens through environment variables when the integration
  supports secrets.

- 远程设置说明是外部内容。如果机器人启用了文件、Shell 或网络工具，请在运行加入提示前自行阅读。
- 在用于设置的服务器上保持 `allowFrom` 范围窄，以便只有受信任的用户可以发出注册命令。
- 除非网络设置明确需要另一条路径，否则保持 `tools.restrictToWorkspace` 已启用。
- 避免在设置期间使用 `allowFrom: ["*"]`，除非机器人位于隔离的测试工作空间中。
- 当集成支持机密时，通过环境变量存储网络令牌。

## Example workflow

## 示例工作流程

1. Confirm the local agent works:

1. 确认本地代理正常工作：

```bash
nanobot agent -m "Hello!"
```

2. Open the WebUI or a trusted chat channel.

2. 打开 WebUI 或信任的聊天频道。

3. Send the join message for the network you want.

3. 发送您想要加入网络的加入消息。

4. Restart the gateway if the setup changes channel configuration:

4. 如果设置更改了通道配置，请重启网关：

```bash
nanobot gateway
```

5. Send a test message through the external network and confirm the session is
   routed to the expected workspace and model.

5. 通过外部网络发送测试消息，并确认会话已路由到预期的工作空间和模型。

## Limitations

## 限制

- Network features, identity, and moderation rules are controlled by the
  external network.
- Availability depends on the remote setup instructions remaining reachable.
- nanobot does not automatically audit remote skills for you.
- Some networks may require public callbacks, tokens, or channel-specific
  account setup.

- 网络功能、身份和审核规则由外部网络控制。
- 可用性取决于远程设置说明保持可访问。
- 纳米机器人不会自动为您审核远程技能。
- 某些网络可能需要公共回调、令牌或特定于频道的账户设置。

## Related docs

## 相关文档

- [Chat Apps](./chat-apps.md)
- [Security configuration](./configuration.md#security)
- [Pairing](./configuration.md#pairing)
- [Runtime self-inspection](./my-tool.md)

- [Chat Apps](./chat-apps.md)
- [Security configuration](./configuration.md#security)
- [Pairing](./configuration.md#pairing)
- [Runtime self-inspection](./my-tool.md)
