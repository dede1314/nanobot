# How to Run a Long-Running AI Agent with nanobot

# 如何使用 nanobot 运行长运行 AI 智能体

nanobot can keep agent work alive across turns through sustained goals,
persistent sessions, scheduled automations, local triggers, and a gateway
process that stays running.

nanobot 可以通过持续目标、持久会话、调度自动化、本地触发器和保持运行的网关进程，使智能体工作在多轮对话中保持活跃。

## What you will build

## 你将构建什么

- a working local agent
- a persistent chat session
- a long-running goal or automation
- a gateway process for background delivery

- 一个可工作的本地智能体
- 一个持久聊天会话
- 一个长运行的目标或自动化
- 一个用于后台投递的网关进程

## When to use this

## 何时使用此功能

Use this when the task is not a one-shot answer: project work, recurring checks,
scheduled summaries, file maintenance, multi-step research, or local triggers
from scripts and build jobs.

当任务不是一次性回答时使用此功能：项目工作、定期检查、调度摘要、文件维护、多步骤研究，或来自脚本和构建作业的本地触发。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

## Minimal working example

## 最小可运行示例

Start a gateway:

启动网关：

```bash
nanobot gateway
```

From the WebUI or a chat session, start a sustained goal:

从 WebUI 或聊天会话开始，启动一个持续目标：

```text
/goal Review this workspace, identify missing tests, and propose the smallest next fix.
```

For scheduled or trigger-based runs, create the automation from the target chat
so nanobot can link it to the correct session and workspace.

对于基于调度或触发器的运行，请在目标聊天中创建自动化，以便 nanobot 可以将其链接到正确的会话和工作区。

## Production notes

## 生产说明

- Keep the gateway running for chat apps, WebUI sessions, automations, and local
  triggers.
- Use stable session keys or chat sessions for work that should preserve context.
- Keep goals bounded and explicit about done-ness.
- Review Automations in the WebUI before relying on a schedule.

- 保持网关运行以支持聊天应用、WebUI 会话、自动化和本地触发。
- 对应保持上下文的工作，使用稳定的会话密钥或聊天会话。
- 保持目标有界并明确完成状态。
- 在依赖调度之前，先在 WebUI 中检查自动化。

## Security notes

## 安全说明

- Treat long-running goals as delegated work with real tool access.
- Restrict workspaces and shell execution before scheduling unattended tasks.
- Keep chat access narrow so unknown users cannot create goals or automations.

- 将长运行目标视为拥有真实工具访问权限的委派工作。
- 在调度无人值守任务之前，限制工作区和 shell 执行。
- 保持聊天访问范围狭窄，以防未知用户创建目标或自动化。

## Troubleshooting

## 故障排除

- If a goal appears stuck, inspect the active session and gateway logs.
- If an automation does not run, check that it is linked to a chat/session and
  that the gateway is still running.
- If a local trigger fails, check the command copied from the WebUI Automations
  view.

- 如果目标看起来卡住，请检查活动会话和网关日志。
- 如果自动化没有运行，请检查它是否链接到聊天/会话，以及网关是否仍在运行。
- 如果本地触发失败，请检查从 WebUI 自动化视图中复制的命令。

## Related nanobot docs

## 相关 nanobot 文档

- [Automations](../automations.md)
- [WebUI Automations](../webui.md#automations)
- [Chat Commands](../chat-commands.md)
- [Memory](../memory.md)
- [Deployment](../deployment.md)

- [自动化](../automations.md)
- [WebUI 自动化](../webui.md#automations)
- [聊天命令](../chat-commands.md)
- [记忆](../memory.md)
- [部署](../deployment.md)
