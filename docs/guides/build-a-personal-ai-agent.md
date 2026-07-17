# How to Build a Personal AI Agent with nanobot

# 如何使用 nanobot 构建个人 AI 代理

This guide builds a personal AI agent you can run locally, talk to from the
terminal or browser, and later connect to chat apps, memory, tools, and
automations.

本指南将构建一个可以在本地运行、可通过终端或浏览器与之对话的个人 AI 代理，并稍后连接到聊天应用、记忆、工具和自动化功能。

## What you will build

## 你将构建的内容

- a configured nanobot install
- one working model provider
- one local agent reply
- a browser WebUI session for ongoing work

- 已配置的 nanobot 安装
- 一个可用的模型提供方
- 一个本地代理回复
- 用于持续工作的浏览器 WebUI 会话

## When to use this

## 何时使用此功能

Use this when you want a personal AI agent that you control rather than a hosted
chat-only interface. nanobot is useful when the agent needs local workspace
access, tool calls, session history, memory, scheduled work, or chat app
delivery.

当你希望拥有一个可控的个人 AI 代理，而不是托管式的仅聊天界面时，使用此功能。nanobot 在代理需要本地工作空间访问、工具调用、会话历史、记忆、计划任务或聊天应用投递时非常有用。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

The wizard creates `~/.nanobot/config.json` and helps you choose a provider and
model. If terminals and config files are new to you, use
[Start Without Technical Background](../start-without-technical-background.md)
instead.

向导会创建 `~/.nanobot/config.json` 并帮助你选择提供方和模型。如果你不熟悉终端和配置文件，请改用[无技术背景起步](../start-without-technical-background.md)。

## Minimal working example

## 最小可用示例

First prove the runtime can answer:

首先证明运行时可以回答：

```bash
nanobot agent -m "Hello!"
```

Then open the browser workbench:

然后打开浏览器工作台：

```bash
nanobot webui
```

The WebUI starts the local gateway, opens a browser, and keeps persistent chat
sessions for longer work.

WebUI 启动本地网关，打开浏览器，并保持持久聊天会话以进行长时间工作。

## Production notes

## 生产环境说明

- Keep one workspace per project or personal context.
- Use `modelPresets` when you want stable names for fast, deep, local, or
  fallback models.
- Keep `nanobot gateway` running for WebUI, chat apps, automations, and the
  WebSocket channel.
- Use the Python SDK or OpenAI-compatible API when another program should call
  the agent.

- 每个项目或个人上下文保持一个工作空间。
- 当你需要为快速、深度、本地或后备模型提供稳定名称时，使用 `modelPresets`。
- 保持 `nanobot gateway` 运行以支持 WebUI、聊天应用、自动化和 WebSocket 频道。
- 当另一个程序需要调用代理时，使用 Python SDK 或 OpenAI 兼容 API。

## Security notes

## 安全说明

- Do not store API keys directly in shared files; use environment variables.
- Prefer chat app pairing for first setup. Use `allowFrom` only for static
  allowlists, and keep those lists narrow.
- Enable workspace restriction before exposing file or shell tools to other
  users.
- Use a separate workspace for experiments that can modify files.

- 不要在共享文件中直接存储 API 密钥；使用环境变量。
- 首次设置时，优先使用聊天应用配对。仅在静态允许列表中使用 `allowFrom`，并保持这些列表严格。
- 在将文件或 shell 工具暴露给其他用户之前，启用工作空间限制。
- 为可以修改文件的实验使用独立的工作空间。

## Troubleshooting

## 故障排查

- `nanobot status` shows the config path, workspace path, and active model.
- If `nanobot agent -m "Hello!"` fails, fix provider setup before opening the
  WebUI or chat apps.
- If the WebUI opens but does not answer, check gateway logs and provider
  credentials.

- `nanobot status` 显示配置路径、工作空间路径和活动模型。
- 如果 `nanobot agent -m "Hello!"` 失败，请在打开 WebUI 或聊天应用之前修复提供方设置。
- 如果 WebUI 已打开但不回复，请检查网关日志和提供方凭据。

## Related nanobot docs

## 相关 nanobot 文档

- [Quick Start](../quick-start.md)
- [Concepts](../concepts.md)
- [WebUI](../webui.md)
- [Configuration](../configuration.md)
- [Troubleshooting](../troubleshooting.md)

- [快速入门](../quick-start.md)
- [概念](../concepts.md)
- [WebUI](../webui.md)
- [配置](../configuration.md)
- [故障排查](../troubleshooting.md)
