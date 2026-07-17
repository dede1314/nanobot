# Nanobot Python SDK: Run an AI Agent from Python

# Nanobot Python SDK：从 Python 运行 AI 代理

Use nanobot as a Python library. The SDK gives you the same agent runtime used
by the CLI, but from code: model routing, tools, workspace access, conversation
history, memory, streaming events, and runtime helpers.

将 nanobot 用作 Python 库。SDK 提供与 CLI 相同的代理运行时，但通过代码提供：模型路由、工具、工作区访问、对话历史、记忆、流式事件和运行时辅助功能。

If you have used the OpenAI SDK before, the most important difference is this:

如果您之前使用过 OpenAI SDK，最重要的区别在于：

- OpenAI SDK calls a model.
- nanobot SDK runs an agent around a model.

- OpenAI SDK 调用一个模型。
- nanobot SDK 在模型周围运行一个代理。

That means one SDK call can read files, call tools, keep session history, use
memory, stream progress, and return structured runtime information.

这意味着一次 SDK 调用可以读取文件、调用工具、维护会话历史、使用记忆、流式输出进度，并返回结构化的运行时信息。

```text
your Python code
  -> Nanobot SDK
    -> agent runtime
      -> configured model provider
      -> tools
      -> workspace
      -> session history
      -> memory
```

## Before You Start

## 开始前

Install and configure nanobot first. If you have not done that yet, follow the
[Quick Start](quick-start.md) and complete the setup wizard. For SDK-only Python
environments, install the package with:

首先安装并配置 nanobot。如果尚未完成，请遵循 [快速入门](quick-start.md) 并完成设置向导。对于仅 SDK 的 Python 环境，请使用以下命令安装包：

```bash
python -m pip install nanobot-ai
```

`Nanobot.from_config()` reuses your normal `~/.nanobot/config.json` and
`~/.nanobot/workspace/`. Provider, model, tools, memory, and session behavior
match the CLI unless you override them. For the difference between config and
workspace, see [Concepts: Config vs Workspace](concepts.md#config-vs-workspace).

`Nanobot.from_config()` 会复用您的常规 `~/.nanobot/config.json` 和 `~/.nanobot/workspace/`。除非覆盖，否则提供者、模型、工具、记忆和会话行为与 CLI 一致。有关配置和工作区的区别，请参阅 [概念：配置与工作区](concepts.md#config-vs-workspace)。

Before writing SDK code, run the same first-run checks from the main
[Install and Quick Start](quick-start.md):

在编写 SDK 代码之前，请在主 [安装和快速入门](quick-start.md) 页面运行相同的首次运行检查：

```bash
nanobot status
```

`nanobot status` should show the config path, workspace path, active model or
preset, and provider summary. Then send one real message:

`nanobot status` 应显示配置路径、工作区路径、活动模型或预设以及提供者摘要。然后发送一条真实消息：

```bash
nanobot agent -m "Hello!"
```

A normal assistant reply means install, config, provider/model selection, and
workspace access are all usable. Once that works, the SDK should see the same
runtime.

正常的助手回复意味着安装、配置、提供者/模型选择和工作区访问都可以正常使用。一旦工作正常，SDK 应能看到相同的运行时。

## 5-Minute Quick Start

## 5 分钟快速入门

### Ask One Question

### 提一个问题

```python
import asyncio

from nanobot import Nanobot


async def main() -> None:
    async with Nanobot.from_config() as bot:
        result = await bot.run("What time is it in Tokyo?")
    print(result.content)


asyncio.run(main())
```

Use `async with` when possible so tool connections and background cleanup are
closed before the event loop exits. If you manage the instance manually, call
`await bot.aclose()` in a `finally` block.

在可能的情况下使用 `async with`，以便在事件循环退出前关闭工具连接和后台清理。如果您手动管理实例，请在 `finally` 块中调用 `await bot.aclose()`。

The SDK is async-first because agent runs may stream tokens, execute tools, and
wait on external services. In a normal Python script, wrap your async function
with `asyncio.run(...)` as shown above. In a notebook or another async app, call
`await bot.run(...)` directly from your existing event loop.

SDK 采用异步优先，因为代理运行可能会流式输出标记、执行工具，并等待外部服务。在常规 Python 脚本中，请如上所示使用 `asyncio.run(...)` 包装您的异步函数。在笔记本或另一个异步应用中，请从现有的事件循环直接调用 `await bot.run(...)`。

### Inspect What Happened

### 检查发生了什么

`bot.run(...)` returns a `RunResult`, not just a string:

`bot.run(...)` 返回一个 `RunResult`，而不仅仅是字符串：

```python
result = await bot.run("Review this repository")

print(result.content)     # final answer
print(result.tools_used)  # tools the agent used
print(result.usage)       # token usage when available
print(result.stop_reason) # why the run stopped
```

### Continue A Conversation

### 继续对话

Use a `session_key` when you want history to carry across turns. Different
session keys are isolated from each other:

当您希望历史记录在轮次之间保持时，请使用 `session_key`。不同的会话键彼此隔离：

```python
await bot.run("My name is Alice.", session_key="user:alice")
result = await bot.run("What is my name?", session_key="user:alice")

print(result.content)
```

This is the SDK equivalent of giving each user, task, eval case, or workflow
its own conversation thread.

这相当于为每个用户、任务、评估案例或工作流提供其自己的对话线程。

### Stream A Long Answer

### 流式输出长答案

For live output, use `bot.stream(...)`:

要获取实时输出，请使用 `bot.stream(...)`：

```python
from nanobot import STREAM_EVENT_TEXT_DELTA

async for event in bot.stream("Write a migration plan"):
    if event.type == STREAM_EVENT_TEXT_DELTA:
        print(event.delta, end="", flush=True)
```

Streaming returns structured events, so you can also observe tool calls,
reasoning chunks, completion, and failures.

流式输出会返回结构化事件，因此您也可以观察工具调用、推理块、完成状态和失败情况。

## Complete Starter Script

## 完整入门脚本

Save this as `sdk_demo.py` after `nanobot agent -m "Hello!"` works:

确保 `nanobot agent -m "Hello!"` 工作后，将此保存为 `sdk_demo.py`：

```python
import asyncio
import sys

from nanobot import (
    STREAM_EVENT_RUN_COMPLETED,
    STREAM_EVENT_RUN_FAILED,
    STREAM_EVENT_TEXT_DELTA,
    STREAM_EVENT_TOOL_STARTED,
    Nanobot,
)


async def main() -> None:
    prompt = " ".join(sys.argv[1:]) or "Explain what nanobot is in one paragraph."
    session_key = "sdk:demo"

    async with Nanobot.from_config() as bot:
        print(f"model: {bot.runtime.model}")
        print(f"workspace: {bot.runtime.workspace}")
        print()

        final_result = None
        async for event in bot.stream(prompt, session_key=session_key):
            if event.type == STREAM_EVENT_TEXT_DELTA:
                print(event.delta, end="", flush=True)
            elif event.type == STREAM_EVENT_TOOL_STARTED:
                print(f"\n[tool] {event.name}", flush=True)
            elif event.type == STREAM_EVENT_RUN_COMPLETED:
                final_result = event.result
            elif event.type == STREAM_EVENT_RUN_FAILED:
                raise RuntimeError(event.error or "nanobot run failed")

        print()
        if final_result is not None:
            print(f"\nstop_reason: {final_result.stop_reason}")
            print(f"tools_used: {final_result.tools_used}")
            print(f"usage: {final_result.usage}")


if __name__ == "__main__":
    asyncio.run(main())
```

Run it:

运行它：

```bash
python sdk_demo.py "List the top-level files in the current workspace."
```

You should see the configured model, workspace path, streamed assistant text,
and final run metadata. The exact answer depends on your config and workspace,
but a file-listing prompt may look like this:

你应该看到已配置的模型、工作区路径、流式助手文本，以及最终的运行元数据。确切答案取决于您的配置和工作区，但文件列表提示可能如下所示：

```text
model: openai/gpt-4.1-mini
workspace: /Users/alice/.nanobot/workspace

[tool] list_dir
Here are the top-level files I found...

stop_reason: completed
tools_used: ['list_dir']
usage: {'prompt_tokens': ..., 'completion_tokens': ..., 'total_tokens': ...}
```

This script shows the usual production shape: create one `Nanobot`, choose a
stable `session_key`, stream events, keep the final `RunResult`, and let
`async with` close runtime resources.

此脚本展示了典型的生产形态：创建一个 `Nanobot`，选择一个稳定的 `session_key`，流式处理事件，保留最终的 `RunResult`，并让 `async with` 关闭运行时资源。

## Core Concepts

## 核心概念

| Concept | Meaning |
|---------|---------|
| `Nanobot` | The SDK object that owns one configured agent runtime. |
| Run | One call to `bot.run(...)`, `bot.run_streamed(...)`, or `bot.stream(...)`. |
| `session_key` | The conversation history key. Reuse it to continue a thread; change it to isolate a thread. |
| Workspace | The local directory where file tools and shell tools operate. |
| Tools | Capabilities the agent may call, such as file access, shell, web, or custom tools from your config. |
| Memory | Long-term memory files managed by nanobot. |
| Stream event | A typed event such as `text.delta`, `tool.started`, or `run.completed`. |
| Model override | A temporary model or model preset used for one SDK instance or one run. |

| 概念 | 含义 |
|---------|---------|
| `Nanobot` | 拥有一个已配置代理运行时的 SDK 对象。 |
| Run | 对 `bot.run(...)`、`bot.run_streamed(...)` 或 `bot.stream(...)` 的调用。 |
| `session_key` | 对话历史键。重复使用它以继续线程；更改它以隔离线程。 |
| Workspace | 文件工具和 Shell 工具操作所在的本地目录。 |
| Tools | 代理可能调用的功能，如文件访问、Shell、Web 或来自您配置的自定义工具。 |
| Memory | 由 Nanobot 管理的长期记忆文件。 |
| Stream event | 类型化事件，例如 `text.delta`、`tool.started` 或 `run.completed`。 |
| Model override | 为一个 SDK 实例或一次运行而使用的临时模型或模型预设。 |

For most users, the mental model is:

对于大多数用户，心智模型是：

1. Create a `Nanobot` from config.
2. Pick a `session_key`.
3. Call `run` or `stream`.
4. Read `RunResult` or stream events.
5. Use session/memory/runtime helpers only when you need more control.

1. 从配置创建一个 `Nanobot`。
2. 选择一个 `session_key`。
3. 调用 `run` 或 `stream`。
4. 读取 `RunResult` 或流式处理事件。
5. 仅在您需要更多控制时才使用会话/内存/运行时辅助工具。

## SDK Or OpenAI-Compatible API?

## 使用 SDK 还是 OpenAI 兼容 API？

nanobot has two programming surfaces:

Nanobot 有两个编程接口：

| Use | Choose | Why |
|-----|--------|-----|
| Python code running in the same process as nanobot | Python SDK | Direct access to `RunResult`, sessions, memory, runtime helpers, hooks, and stream events. |
| Existing OpenAI-compatible clients, another language, or a separate process | [OpenAI-Compatible API](openai-api.md) | HTTP `/v1/chat/completions` compatibility with familiar client libraries. |

| 使用 | 选择 | 原因 |
|-----|--------|-----|
| 在与 Nanobot 相同进程中运行的 Python 代码 | Python SDK | 直接访问 `RunResult`、会话、内存、运行时辅助工具、钩子和流式事件。 |
| 现有的 OpenAI 兼容客户端、另一种语言或独立进程 | [OpenAI 兼容 API](openai-api.md) | 兼容 HTTP `/v1/chat/completions`，并支持熟悉的客户端库。 |

The Python SDK is best when you are writing evals, notebooks, benchmark
runners, product backends, local scripts, or integrations that should control
nanobot directly.

当您正在编写评估、笔记本、基准测试运行器、产品后端、本地脚本或需要直接控制 Nanobot 的集成时，Python SDK 是最佳选择。

The OpenAI-compatible API is best when you already have an HTTP client, want
process isolation, or need to call nanobot from a non-Python service.

当您已经拥有 HTTP 客户端、需要进程隔离，或者需要从非 Python 服务调用 Nanobot 时，OpenAI 兼容 API 是最佳选择。

## Common Patterns

## 常见模式

### Use a specific config or workspace

### 使用特定配置或工作区

Set the workspace when your agent should work inside a specific project:

当您的代理应在特定项目内工作时，请设置工作区：

```python
from nanobot import Nanobot

async with Nanobot.from_config(workspace="/my/project") as bot:
    result = await bot.run("Explain the project structure")
```

Use a custom config when you run multiple nanobot instances or test an isolated
setup:

当您运行多个 Nanobot 实例或测试隔离设置时，请使用自定义配置：

```python
async with Nanobot.from_config(
    config_path="./bot-a/config.json",
    workspace="./bot-a/workspace",
) as bot:
    result = await bot.run("Hello from bot A")
```

The config controls what nanobot may use. The workspace is where nanobot keeps
state for that instance. See [multiple-instances.md](multiple-instances.md) for
multi-instance CLI and gateway examples.

配置控制 Nanobot 可能使用的内容。工作区是 Nanobot 为该实例保存状态的位置。有关多实例 CLI 和网关示例，请参阅 [multiple-instances.md](multiple-instances.md)。

### Choose a default or per-run model

### 选择默认模型或每次运行时模型

Set the SDK instance default model when you create the bot:

创建机器人时，请设置 SDK 实例的默认模型：

```python
bot = Nanobot.from_config(model="openai/gpt-4.1")
```

Override the model for one run without changing the instance default:

在更改实例默认值的情况下，覆盖单次运行的模型：

```python
result = await bot.run("Summarize this file", model="openai/gpt-4.1-mini")
```

Model presets from `config.json` work the same way:

来自 `config.json` 的模型预设工作方式相同：

```python
bot = Nanobot.from_config(model_preset="fast")

result = await bot.run("Think deeply about this bug", model_preset="reasoning")
```

`model` and `model_preset` are mutually exclusive.

`model` 和 `model_preset` 是互斥的。

For first setup, prefer named presets in `config.json`. Mixing an API key from
one provider with a model ID from another is the most common first-run failure.
For the exact difference between `provider`, `model`, `apiKey`, and `apiBase`,
see [Providers: Provider, Model, API Key, and Base URL](providers.md#provider-model-api-key-and-base-url).
If a run fails before the SDK does anything interesting, confirm the same
provider and model work with `nanobot agent -m "Hello!"` first.

对于首次设置，优先在 `config.json` 中使用命名预设。将一个提供商的 API 密钥与另一个提供商的模型 ID 混用是最常见的首次运行失败原因。有关 `provider`、`model`、`apiKey` 和 `apiBase` 之间的确切差异，请参阅 [提供商：提供商、模型、API 密钥和基础 URL](providers.md#provider-model-api-key-and-base-url)。如果运行在 SDK 执行任何有趣操作之前失败，请先使用 `nanobot agent -m "Hello!"` 确认相同的提供商和模型有效。

### Isolate conversations with `session_key`

### 使用 `session_key` 隔离对话

Different session keys keep independent conversation history:

不同的会话键可保持独立的对话历史：

```python
await bot.run("hi", session_key="user-alice")
await bot.run("hi", session_key="task-42")
```

Use stable keys in product code:

在产品代码中使用稳定的键：

```python
session_key = f"user:{user_id}"
result = await bot.run(user_message, session_key=session_key)
```

Avoid using the default `"sdk:default"` for multiple users or unrelated
workflows. It is convenient for local experiments, but stable product code
should choose explicit keys such as `user:<id>`, `project:<id>`, or
`eval:<case-id>`.

避免对多个用户或不相关的
工作流使用默认 `"sdk:default"`。这虽然方便进行本地实验，但稳定的产品代码
应选择显式键，例如 `user:<id>`、`project:<id>` 或
`eval:<case-id>`。

### Handle failures

### 处理失败

For a normal non-streamed run, catch exceptions around `bot.run(...)` and inspect
`RunResult.error` when the runtime returns a structured failure:

对于正常的非流式运行，请在 `bot.run(...)` 周围捕获异常，并在运行时返回结构化失败时
检查 `RunResult.error`：

```python
try:
    result = await bot.run("Review this repo", session_key="project:demo")
except Exception as exc:
    print(f"SDK call failed before a result was returned: {exc}")
else:
    if result.error:
        print(f"Agent run failed: {result.error}")
    else:
        print(result.content)
```

For streamed runs, either consume the stream to completion or close it:

对于流式运行，要么消耗流直到完成，要么将其关闭：

```python
run = await bot.run_streamed("Write a long answer", session_key="task:123")
try:
    async for event in run.stream_events():
        ...
finally:
    if not run.done:
        await run.aclose()
```

Use `await run.cancel()` when the user presses a stop button or leaves the page
before the stream finishes.

当用户按下停止按钮或在流完成前离开页面时，使用 `await run.cancel()`。

### Stream long-running output

### 流式输出长运行过程

Use `bot.stream()` when you want Cursor/OpenAI-style live events instead of
waiting for the final `RunResult`:

当您希望获得 Cursor/OpenAI 风格的实时事件而不是等待最终的 `RunResult` 时，请使用 `bot.stream()`：

```python
from nanobot import (
    STREAM_EVENT_RUN_COMPLETED,
    STREAM_EVENT_TEXT_DELTA,
    STREAM_EVENT_TOOL_STARTED,
)

async for event in bot.stream("Review this repository"):
    if event.type == STREAM_EVENT_TEXT_DELTA:
        print(event.delta, end="", flush=True)
    elif event.type == STREAM_EVENT_TOOL_STARTED:
        print(f"\nusing {event.name}")
    elif event.type == STREAM_EVENT_RUN_COMPLETED:
        print("\nfinal:", event.result.content)
```

Use `run_streamed()` when you also want a handle you can wait on:

当您也想要一个可以等待的句柄时，使用 `run_streamed()`：

```python
from nanobot import STREAM_EVENT_TEXT_DELTA

run = await bot.run_streamed("Write a detailed migration plan")

async for event in run.stream_events():
    if event.type == STREAM_EVENT_TEXT_DELTA:
        print(event.delta, end="", flush=True)

result = await run.wait()
```

Always either consume the stream, call `await run.wait()` / `await run.text()`,
or close it with `await run.cancel()` / `await run.aclose()`. Exiting
`stream_events()` or `bot.stream()` early cancels the underlying run so a
half-consumed stream cannot leave a background task stuck behind backpressure.

始终要么消耗流，调用 `await run.wait()` / `await run.text()`，
要么使用 `await run.cancel()` / `await run.aclose()` 将其关闭。过早退出
`stream_events()` 或 `bot.stream()` 会取消底层运行，因此
无法留下半消费的流导致后台任务因背压而卡住。

### Import an existing transcript

### 导入现有会话记录

This is useful for evals, benchmark runners, migrations, and tests.

这对评估、基准测试运行程序、迁移和测试很有用。

Use `bot.sessions.ingest()` when you already have a transcript and want it to
become nanobot session history. Ingesting a transcript does not call the model,
execute tools, update memory, or compact automatically.

当您已有会话记录并希望使其成为 nanobot 会话历史时，请使用 `bot.sessions.ingest()`。导入会话记录不会调用模型、
执行工具、更新记忆或自动压缩。

```python
await bot.sessions.ingest(
    "eval:case-1",
    [
        {
            "role": "user",
            "content": "I graduated with a degree in Business Administration.",
            "timestamp": "2023/05/30 (Tue) 17:27",
            "source_session_id": "answer_280352e9",
        },
        {
            "role": "assistant",
            "content": "Congratulations on your degree.",
            "timestamp": "2023/05/30 (Tue) 17:27",
        },
    ],
    source="longmemeval",
)

await bot.runtime.compact_session("eval:case-1")

result = await bot.run(
    "Current Date: 2023/05/30 (Tue) 23:40\n"
    "Question: What degree did I graduate with?",
    session_key="eval:case-1",
)
print(result.content)
```

### Attach hooks for observability

### 为可观察性附加钩子

Hooks are an advanced escape hatch. Use them when you want custom logging,
metrics, tracing, or output post-processing without modifying nanobot internals:

钩子是高级出口。当您希望自定义日志记录、
指标、追踪或输出后处理，而无需修改 nanobot 内部时，请使用它们：

```python
from nanobot.agent import AgentHook, AgentHookContext


class AuditHook(AgentHook):
    async def before_execute_tools(self, context: AgentHookContext) -> None:
        for tc in context.tool_calls:
            print(f"[tool] {tc.name}")


result = await bot.run("Review this change", hooks=[AuditHook()])
```

## Where To Go Next

## 接下来去哪里

The SDK page is the programming entry point. The fuller conceptual and
configuration docs remain the source of truth for the runtime around it:

SDK 页面是编程入口点。更完整的概念和
配置文档仍然是其周围运行时的权威来源：

| Need | Read |
|------|------|
| First working install and config | [Install and Quick Start](quick-start.md) |
| Mental model for config, workspace, sessions, tools, and memory | [Concepts](concepts.md) |
| Provider/model/API key/base URL matching | [Providers and Models](providers.md) |
| Pasteable provider recipes | [Provider Cookbook](provider-cookbook.md) |
| Complete configuration reference | [Configuration](configuration.md) |
| Long-term memory design | [Memory](memory.md) |
| HTTP API instead of Python SDK | [OpenAI-Compatible API](openai-api.md) |
| Debugging install, config, provider, or runtime failures | [Troubleshooting](troubleshooting.md) |

| 需要 | 阅读 |
|------|------|
| 第一次正常安装和配置 | [Install and Quick Start](quick-start.md) |
| 配置、工作区、会话、工具和记忆的心智模型 | [Concepts](concepts.md) |
| 提供者/模型/API 密钥/基本 URL 匹配 | [Providers and Models](providers.md) |
| 可粘贴的提供者配方 | [Provider Cookbook](provider-cookbook.md) |
| 完整配置参考 | [Configuration](configuration.md) |
| 长期记忆设计 | [Memory](memory.md) |
| 使用 HTTP API 而不是 Python SDK | [OpenAI-Compatible API](openai-api.md) |
| 调试安装、配置、提供者或运行时失败 | [Troubleshooting](troubleshooting.md) |

## API Reference

## API 参考

### `Nanobot.from_config(config_path=None, *, workspace=None, model=None, model_preset=None)`

### `Nanobot.from_config(config_path=None, *, workspace=None, model=None, model_preset=None)`

Create a `Nanobot` instance from a config file.

从配置文件创建一个 `Nanobot` 实例。

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `config_path` | `str \| Path \| None` | `None` | Path to `config.json`. Defaults to `~/.nanobot/config.json`. |
| `workspace` | `str \| Path \| None` | `None` | Override the workspace directory from config. |
| `model` | `str \| None` | `None` | Override the instance default model. |
| `model_preset` | `str \| None` | `None` | Override the instance default model preset from `config.json`. |

| 参数 | 类型 | 默认值 | 描述 |
|------|------|-------|------|
| `config_path` | `str \| Path \| None` | `None` | `config.json` 的路径。默认为 `~/.nanobot/config.json`。 |
| `workspace` | `str \| Path \| None` | `None` | 覆盖配置中的工作区目录。 |
| `model` | `str \| None` | `None` | 覆盖实例默认模型。 |
| `model_preset` | `str \| None` | `None` | 覆盖 `config.json` 中的实例默认模型预设。 |

Raises `FileNotFoundError` if an explicit config path does not exist.
Raises `ValueError` if both `model` and `model_preset` are provided.

如果指定的配置路径不存在，则引发 `FileNotFoundError`。
如果同时提供了 `model` 和 `model_preset`，则引发 `ValueError`。

### `await bot.run(...)`

### `await bot.run(...)`

Run the agent once and return a `RunResult`.

运行一次代理并返回一个 `RunResult`。

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `message` | `str` | *(required)* | The user message to process. |
| `session_key` | `str` | `"sdk:default"` | Session identifier for conversation isolation. Different keys get independent history. |
| `channel` | `str` | `"cli"` | Logical channel label used in runtime context. |
| `chat_id` | `str` | `"direct"` | Logical chat identifier used in runtime context. |
| `sender_id` | `str` | `"user"` | Logical sender identifier used in runtime context. |
| `media` | `list[str] \| None` | `None` | Optional local media paths attached to the message. |
| `ephemeral` | `bool` | `False` | Run without persisting the turn or compacting session history. |
| `hooks` | `list[AgentHook] \| None` | `None` | Lifecycle hooks for this run only. |
| `model` | `str \| None` | `None` | Override the model for this run only. |
| `model_preset` | `str \| None` | `None` | Override the model preset for this run only. |

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|-------------|
| `message` | `str` | *(必填)* | 待处理的用户消息。 |
| `session_key` | `str` | `"sdk:default"` | 用于对话隔离的会话标识符。不同的键会获得独立的历史记录。 |
| `channel` | `str` | `"cli"` | 运行时上下文中使用的逻辑渠道标签。 |
| `chat_id` | `str` | `"direct"` | 运行时上下文中使用的逻辑聊天标识符。 |
| `sender_id` | `str` | `"user"` | 运行时上下文中使用的逻辑发送者标识符。 |
| `media` | `list[str] \| None` | `None` | 附加到消息的可选本地媒体路径。 |
| `ephemeral` | `bool` | `False` | 在不持久化回合或压缩会话历史的情况下运行。 |
| `hooks` | `list[AgentHook] \| None` | `None` | 仅限本次运行的周期性钩子。 |
| `model` | `str \| None` | `None` | 仅限本次运行的模型覆盖。 |
| `model_preset` | `str \| None` | `None` | 仅限本次运行的模型预设覆盖。 |

`model` and `model_preset` are per-run overrides and do not change
`bot.runtime.model` after the run completes. They are mutually exclusive.

`model` 和 `model_preset` 是每次运行的覆盖项，它们不会在运行完成后
改变 `bot.runtime.model`。它们是互斥的。

### `await bot.run_streamed(...)`

### `await bot.run_streamed(...)`

Start a streamed agent turn and return a `RunStream`. It accepts the same
parameters as `bot.run(...)`.

启动一个流式化代理回合并返回一个 `RunStream`。它接受与 `bot.run(...)` 相同的
参数。

```python
run = await bot.run_streamed("Generate a long answer")

async for event in run.stream_events():
    ...

result = await run.wait()
```

### `bot.stream(...)`

### `bot.stream(...)`

Convenience wrapper around `run_streamed()` for direct event iteration. It
accepts the same parameters as `bot.run(...)`.

直接事件迭代的 `run_streamed()` 便捷包装器。它
接受与 `bot.run(...)` 相同的参数。

```python
async for event in bot.stream("Generate a long answer"):
    ...
```

### `RunStream`

### `RunStream`

| Method | Description |
|--------|-------------|
| `stream_events()` | Single-consumer async iterator of `StreamEvent` objects. |
| `await wait()` | Wait for the run to finish and return `RunResult`. |
| `await text()` | Wait for the run to finish and return `RunResult.content`. |
| `await cancel()` | Cancel the run and release stream resources. |
| `await aclose()` | Close the stream; equivalent cleanup primitive for `async with` / manual lifecycle code. |

| 方法 | 描述 |
|--------|-------------|
| `stream_events()` | `StreamEvent` 对象的单消费者异步迭代器。 |
| `await wait()` | 等待运行完成并返回 `RunResult`。 |
| `await text()` | 等待运行完成并返回 `RunResult.content`。 |
| `await cancel()` | 取消运行并释放流资源。 |
| `await aclose()` | 关闭流；相当于 `async with` / 手动生命周期代码的等效清理原语。 |

Normal SDK runs with different session keys may overlap. Runs that use per-run
`model` or `model_preset` overrides are exclusive while the override is active,
because the current `AgentLoop` provider/model state is mutable.

使用不同会话键的正常 SDK 运行可能会重叠。使用每次运行
`model` 或 `model_preset` 覆盖项的运算是互斥的，因为当前 `AgentLoop` 提供者/模型状态是可变的。

### `StreamEvent`

### `StreamEvent`

| Field | Type | Description |
|-------|------|-------------|
| `type` | `StreamEventType` | Event type, such as `text.delta` or `run.completed`. |
| `delta` | `str` | Incremental text or reasoning chunk. |
| `content` | `str` | Completed text segment or final content. |
| `result` | `RunResult \| None` | Present on `run.completed`. |
| `name` | `str \| None` | Tool name for tool events. |
| `tool_call_id` | `str \| None` | Provider tool call id when available. |
| `arguments` | `dict \| None` | Tool arguments when available. |
| `iteration` | `int \| None` | Agent loop iteration when available. |
| `resuming` | `bool \| None` | Whether a text segment ended before more tool work. |
| `usage` | `dict[str, int]` | Token usage on completion events. |
| `error` | `str \| None` | Error text on failed events. |
| `metadata` | `dict` | Additional event metadata. |

| 字段 | 类型 | 描述 |
|------|------|-------------|
| `type` | `StreamEventType` | 事件类型，如 `text.delta` 或 `run.completed`。 |
| `delta` | `str` | 增量文本或推理块。 |
| `content` | `str` | 已完成的文本片段或最终内容。 |
| `result` | `RunResult \| None` | 在 `run.completed` 上出现。 |
| `name` | `str \| None` | 工具事件的工具名称。 |
| `tool_call_id` | `str \| None` | 可用时的提供者工具调用 ID。 |
| `arguments` | `dict \| None` | 可用时的工具参数。 |
| `iteration` | `int \| None` | 可用时的代理循环迭代。 |
| `resuming` | `bool \| None` | 文本片段是否在更多工具工作之前结束。 |
| `usage` | `dict[str, int]` | 完成事件上的 token 使用情况。 |
| `error` | `str \| None` | 失败事件上的错误文本。 |
| `metadata` | `dict` | 额外的事件元数据。 |

Use the exported constants instead of hard-coded strings when possible:

尽可能使用导出的常量而不是硬编码的字符串：

| Constant | Value |
|----------|-------|
| `STREAM_EVENT_RUN_STARTED` | `run.started` |
| `STREAM_EVENT_TEXT_DELTA` | `text.delta` |
| `STREAM_EVENT_TEXT_COMPLETED` | `text.completed` |
| `STREAM_EVENT_REASONING_DELTA` | `reasoning.delta` |
| `STREAM_EVENT_REASONING_COMPLETED` | `reasoning.completed` |
| `STREAM_EVENT_TOOL_STARTED` | `tool.started` |
| `STREAM_EVENT_TOOL_COMPLETED` | `tool.completed` |
| `STREAM_EVENT_TOOL_FAILED` | `tool.failed` |
| `STREAM_EVENT_RUN_COMPLETED` | `run.completed` |
| `STREAM_EVENT_RUN_FAILED` | `run.failed` |

| 常量 | 值 |
|----------|-------|
| `STREAM_EVENT_RUN_STARTED` | `run.started` |
| `STREAM_EVENT_TEXT_DELTA` | `text.delta` |
| `STREAM_EVENT_TEXT_COMPLETED` | `text.completed` |
| `STREAM_EVENT_REASONING_DELTA` | `reasoning.delta` |
| `STREAM_EVENT_REASONING_COMPLETED` | `reasoning.completed` |
| `STREAM_EVENT_TOOL_STARTED` | `tool.started` |
| `STREAM_EVENT_TOOL_COMPLETED` | `tool.completed` |
| `STREAM_EVENT_TOOL_FAILED` | `tool.failed` |
| `STREAM_EVENT_RUN_COMPLETED` | `run.completed` |
| `STREAM_EVENT_RUN_FAILED` | `run.failed` |

`STREAM_EVENT_TYPES` contains all stable v1 event values.

`STREAM_EVENT_TYPES` 包含所有稳定的 v1 事件值。

### `await bot.aclose()`

### `await bot.aclose()`

Release resources held by the SDK instance, including tool connections. The async context manager calls this automatically:

释放 SDK 实例持有的资源，包括工具连接。异步上下文管理器会自动调用此方法：

```python
async with Nanobot.from_config() as bot:
    result = await bot.run("Summarize this repo")
```

### `RunResult`

### `RunResult`

| Field | Type | Description |
|-------|------|-------------|
| `content` | `str` | The agent's final text response. |
| `tools_used` | `list[str]` | Tool names used during the run. |
| `messages` | `list[dict]` | Final message list from the run. |
| `usage` | `dict[str, int]` | Token usage reported or estimated by the runtime. |
| `stop_reason` | `str \| None` | Why the run stopped, such as `"completed"` or `"max_iterations"`. |
| `error` | `str \| None` | Error text when the run failed inside the agent runtime. |
| `metadata` | `dict` | Outbound metadata such as latency. |

| 字段 | 类型 | 描述 |
|------|------|-------------|
| `content` | `str` | 代理的最终文本响应。 |
| `tools_used` | `list[str]` | 运行期间使用的工具名称。 |
| `messages` | `list[dict]` | 来自运行的最终消息列表。 |
| `usage` | `dict[str, int]` | 运行时报告或估计的 token 使用情况。 |
| `stop_reason` | `str \| None` | 运行停止的原因，如 `"completed"` 或 `"max_iterations"`。 |
| `error` | `str \| None` | 运行在代理运行时内部失败时的错误文本。 |
| `metadata` | `dict` | 出站元数据，如延迟。 |

## Session, Memory, And Runtime Helpers

## 会话、内存与运行时助手

### `bot.sessions`

### `bot.sessions`

| Method | Description |
|--------|-------------|
| `await ingest(session_key, messages, metadata=None, source=None, save=True)` | Import existing transcript messages without running the model. |
| `get(session_key)` | Return a `SessionSnapshot`, or `None` if missing. |
| `list()` | Return compact `SessionInfo` rows. |
| `export(session_key)` | Return a trusted full `SessionSnapshot`, including model-only runtime context, suitable for JSON serialization. |
| `await restore(snapshot, session_key=None, save=True)` | Restore a trusted exported snapshot into an empty session; the returned snapshot is display-safe. |
| `clear(session_key)` | Clear and persist one session. |
| `delete(session_key)` | Delete one session from disk and cache. |
| `flush()` | Flush cached sessions to durable storage. |

| 方法 | 描述 |
|--------|-------------|
| `await ingest(session_key, messages, metadata=None, source=None, save=True)` | 导入现有的记录消息而不运行模型。 |
| `get(session_key)` | 返回一个 `SessionSnapshot`，如果缺失则返回 `None`。 |
| `list()` | 返回紧凑的 `SessionInfo` 行。 |
| `export(session_key)` | 返回一个受信任的完整 `SessionSnapshot`，包括仅模型运行时上下文，适用于 JSON 序列化。 |
| `await restore(snapshot, session_key=None, save=True)` | 将受信任的导出快照恢复到空会话；返回的快照是显示安全的。 |
| `clear(session_key)` | 清除并持久化一个会话。 |
| `delete(session_key)` | 从磁盘和缓存中删除一个会话。 |
| `flush()` | 将缓存的会话刷新到持久存储。 |

Ingested messages must include `role` and `content`. Roles may be `user`,
`assistant`, `tool`, or `system`. Other fields, such as `timestamp`,
`source_session_id`, or `source_date`, are persisted as message metadata.

导入的消息必须包含 `role` 和 `content`。角色可能是 `user`、
`assistant`、`tool` 或 `system`。其他字段，如 `timestamp`、
`source_session_id` 或 `source_date`，会作为消息元数据持久化。

`get()` and snapshots returned by ordinary SDK operations are display-safe and omit
model-only runtime context. `export()` is an explicit backup boundary and includes
that internal context so `restore()` can preserve the exact model-visible history.
Do not expose exported snapshots directly to chat users.

`get()` 和普通 SDK 操作返回的快照是显示安全的，并省略
仅模型运行时上下文。`export()` 是一个显式的备份边界，并包含
该内部上下文，以便 `restore()` 可以保留精确的模型可见历史。
不要直接向聊天用户暴露导出的快照。

### `bot.memory`

### `bot.memory`

| Method | Description |
|--------|-------------|
| `read()` | Read `memory/MEMORY.md`. |
| `write(text)` | Overwrite `memory/MEMORY.md`. |
| `append_history(text, session_key=None)` | Append one `memory/history.jsonl` entry and return its cursor. |
| `read_history(session_key=None)` | Read memory history entries, optionally filtered by session key. |

| 方法 | 描述 |
|--------|-------------|
| `read()` | 读取 `memory/MEMORY.md`。 |
| `write(text)` | 覆盖 `memory/MEMORY.md`。 |
| `append_history(text, session_key=None)` | 追加一个 `memory/history.jsonl` 条目并返回其游标。 |
| `read_history(session_key=None)` | 读取内存历史条目，可选择按会话键过滤。 |

### `bot.runtime`

### `bot.runtime`

| Method / Property | Description |
|-------------------|-------------|
| `model` | Current runtime model name. |
| `workspace` | Current runtime workspace path. |
| `await compact_session(session_key)` | Run token/replay-window consolidation for a session. |
| `await compact_idle_session(session_key, max_suffix=8)` | Run idle-session compaction and return its summary. |

| 方法/属性 | 描述 |
|-------------------|-------------|
| `model` | 当前运行时模型名称。 |
| `workspace` | 当前运行时工作区路径。 |
| `await compact_session(session_key)` | 对会话运行 token/重放窗口合并。 |
| `await compact_idle_session(session_key, max_suffix=8)` | 运行空闲会话压缩并返回其摘要。 |

## Hooks

## 钩子

Hooks let you observe or customize the agent loop. Subclass `AgentHook` and override the methods you need.

钩子允许您观察或自定义代理循环。子类化 `AgentHook` 并重写所需的方法。

### Hook lifecycle

### 钩子生命周期

| Method | When |
|--------|------|
| `wants_streaming()` | Return `True` if you want token-by-token `on_stream()` callbacks |
| `before_iteration(context)` | Before each LLM call |
| `on_stream(context, delta)` | On each streamed token when streaming is enabled |
| `on_stream_end(context, *, resuming)` | When streaming finishes |
| `before_execute_tools(context)` | Before tool execution |
| `after_iteration(context)` | After each iteration |
| `finalize_content(context, content)` | Transform final output text |

| 方法 | 触发时机 |
|--------|------|
| `wants_streaming()` | 当您希望逐个 token 的 `on_stream()` 回调时返回 `True` |
| `before_iteration(context)` | 每次调用 LLM 之前 |
| `on_stream(context, delta)` | 启用流式传输时每个流式 token 触发 |
| `on_stream_end(context, *, resuming)` | 流式传输结束时 |
| `before_execute_tools(context)` | 工具执行之前 |
| `after_iteration(context)` | 每次迭代之后 |
| `finalize_content(context, content)` | 转换最终输出文本 |

Useful fields on `AgentHookContext` include:

`AgentHookContext` 上的有用字段包括：

- `iteration`
- `messages`
- `response`
- `usage`
- `tool_calls`
- `tool_results`
- `tool_events`
- `final_content`
- `stop_reason`
- `error`

- `iteration`
- `messages`
- `response`
- `usage`
- `tool_calls`
- `tool_results`
- `tool_events`
- `final_content`
- `stop_reason`
- `error`

### Example: audit tool calls

### 示例：审计工具调用

```python
from nanobot.agent import AgentHook, AgentHookContext


class AuditHook(AgentHook):
    def __init__(self) -> None:
        super().__init__()
        self.calls: list[str] = []

    async def before_execute_tools(self, context: AgentHookContext) -> None:
        for tc in context.tool_calls:
            self.calls.append(tc.name)
            print(f"[audit] {tc.name}({tc.arguments})")
```

```python
hook = AuditHook()
result = await bot.run("List files in /tmp", hooks=[hook])
print(result.content)
print(f"Tools observed: {hook.calls}")
```

### Example: receive streaming tokens

### 示例：接收流式 token

```python
from nanobot.agent import AgentHook, AgentHookContext


class StreamingHook(AgentHook):
    def wants_streaming(self) -> bool:
        return True

    async def on_stream(self, context: AgentHookContext, delta: str) -> None:
        print(delta, end="", flush=True)

    async def on_stream_end(self, context: AgentHookContext, *, resuming: bool) -> None:
        print()
```

### Compose multiple hooks

### 组合多个钩子

Pass multiple hooks when you want to combine behaviors:

当您想组合行为时，传入多个钩子：

```python
result = await bot.run("hi", hooks=[AuditHook(), MetricsHook()])
```

Async hook methods are fan-out with error isolation. `finalize_content` is a pipeline: each hook receives the previous hook's output.

异步钩子方法通过错误隔离进行广播。`finalize_content` 是一个管道：每个钩子接收前一个钩子的输出。

### Example: post-process final content

### 示例：后处理最终内容

```python
from nanobot.agent import AgentHook


class Censor(AgentHook):
    def finalize_content(self, context, content):
        return content.replace("secret", "***") if content else content
```

## Full Example

## 完整示例

```python
import asyncio
import time

from nanobot import Nanobot
from nanobot.agent import AgentHook, AgentHookContext


class TimingHook(AgentHook):
    def __init__(self) -> None:
        super().__init__()
        self._started_at = 0.0

    async def before_iteration(self, context: AgentHookContext) -> None:
        self._started_at = time.perf_counter()

    async def after_iteration(self, context: AgentHookContext) -> None:
        elapsed_ms = (time.perf_counter() - self._started_at) * 1000
        print(f"[timing] iteration {context.iteration} took {elapsed_ms:.1f}ms")


async def main() -> None:
    async with Nanobot.from_config(workspace="/my/project") as bot:
        result = await bot.run(
            "Explain the main function",
            session_key="sdk:demo",
            hooks=[TimingHook()],
        )
    print(result.content)


asyncio.run(main())
```
