# Nanobot Python SDK: Run an AI Agent from Python

# Nanobot Python SDK：从 Python 运行 AI 智能体

This guide shows when to use the Nanobot Python SDK instead of calling a model
directly. The SDK runs the same agent runtime used by the CLI: model routing,
tools, workspace access, session history, memory, streaming events, and runtime
helpers.

本指南介绍何时应使用 Nanobot Python SDK 而非直接调用模型。SDK 运行与 CLI 相同的智能体运行时：模型路由、工具、工作区访问、会话历史、记忆、流式事件和运行时辅助工具。

## What you will build

## 你将构建的内容

- a Python script that creates a `Nanobot`
- one agent run from code
- an optional streamed run with tool visibility

- 一个创建 `Nanobot` 的 Python 脚本
- 从代码运行的一个智能体
- 带有工具可见性的可选流式运行

## When to use this

## 何时使用

Use the Python SDK for notebooks, evals, product backends, local scripts,
workflow runners, and integrations that need direct access to agent sessions,
memory, hooks, runtime state, or structured run results.

对于笔记本、评估、产品后端、本地脚本、工作流运行器以及需要直接访问智能体会话、记忆、钩子、运行时状态或结构化运行结果的集成，请使用 Python SDK。

Use the OpenAI-compatible API instead when another language or process should
call nanobot over HTTP.

当另一个语言或进程需要通过 HTTP 调用 nanobot 时，请改用 OpenAI 兼容 API。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

## Minimal working example

## 最小可运行示例

```python
import asyncio

from nanobot import Nanobot


async def main() -> None:
    async with Nanobot.from_config() as bot:
        result = await bot.run("List the top-level files in this workspace.")
    print(result.content)


asyncio.run(main())
```

## Production notes

## 生产环境注意事项

- Reuse one `Nanobot` instance for related work.
- Pass `session_key` when a user, job, or eval case needs persistent history.
- Use `bot.stream(...)` when the caller needs live text, tool, or failure
  events.
- Use hooks for audit logs or custom observability.

- 重用一个 `Nanobot` 实例处理相关工作。
- 当用户、作业或评估案例需要持久历史记录时，请传递 `session_key`。
- 当调用方需要实时文本、工具或失败
  事件时，请使用 `bot.stream(...)`。
- 使用钩子进行审计日志或自定义可观测性记录。

## Security notes

## 安全注意事项

- The SDK uses the same config, workspace, tools, and secrets as the CLI.
- Do not run untrusted prompts with broad file or shell access.
- Keep separate config/workspace paths for separate products or tenants.

- SDK 使用与 CLI 相同的配置、工作区、工具和密钥。
- 请勿使用广泛的文件或 Shell 访问权限运行不受信任的提示。
- 为不同的产品或租户保持单独的配置/工作区路径。

## Troubleshooting

## 故障排除

- If SDK code fails, first run `nanobot agent -m "Hello!"` in the same
  environment.
- Print `bot.runtime.workspace` and `bot.runtime.model` to confirm the expected
  config loaded.
- Use explicit `config_path` and `workspace` when scripts run from services.

- 如果 SDK 代码失败，请先在相同的环境下运行 `nanobot agent -m "Hello!"`。
- 打印 `bot.runtime.workspace` 和 `bot.runtime.model` 以确认已加载预期的配置。
- 当脚本从服务运行时，请使用显式的 `config_path` 和 `workspace`。

## Related nanobot docs

## 相关 nanobot 文档

- [Nanobot Python SDK](../python-sdk.md)
- [OpenAI-Compatible API](../openai-api.md)
- [Configuration](../configuration.md)
- [Concepts](../concepts.md)

- [Nanobot Python SDK](../python-sdk.md)
- [OpenAI 兼容 API](../openai-api.md)
- [配置](../configuration.md)
- [概念](../concepts.md)
