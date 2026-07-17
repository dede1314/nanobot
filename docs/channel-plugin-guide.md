# Channel Plugin Guide

# 频道插件指南

Build a custom nanobot channel in three steps: subclass, package, install.

分三步构建自定义 nanobot 频道：子类化、打包、安装。

> **Note:** We recommend developing channel plugins against a source checkout of nanobot (`python -m pip install -e .`) rather than a PyPI release, so you always have access to the latest base-channel features and APIs.

> **注意：** 我们建议基于 nanobot 的源码检出进行频道插件开发（`python -m pip install -e .`）而非基于 PyPI 发行版，这样你可以始终访问最新的基础频道功能和 API。

## How It Works

## 工作原理

nanobot discovers channel plugins via Python [entry points](https://packaging.python.org/en/latest/specifications/entry-points/). When `nanobot gateway` starts, it scans:

nanobot 通过 Python [入口点](https://packaging.python.org/en/latest/specifications/entry-points/) 发现频道插件。当 `nanobot gateway` 启动时，它会扫描：

1. Built-in channels in `nanobot/channels/`
2. External packages registered under the `nanobot.channels` entry point group

1. `nanobot/channels/` 中的内置频道
2. 在 `nanobot.channels` 入口点组下注册的外部包

If a matching config section has `"enabled": true`, the channel is instantiated and started.

如果匹配的配置段包含 `"enabled": true`，则会实例化并启动该频道。

## Quick Start

## 快速入门

We'll build a minimal webhook channel that receives messages via HTTP POST and sends replies back.

我们将构建一个最小化的 webhook 频道，它通过 HTTP POST 接收消息并向回复。

### Project Structure

### 项目结构

```text
nanobot-channel-webhook/
├── nanobot_channel_webhook/
│   ├── __init__.py          # re-export WebhookChannel
│   └── channel.py           # channel implementation
└── pyproject.toml
```

### 1. Create Your Channel

### 1. 创建你的频道

```python
# nanobot_channel_webhook/__init__.py
from nanobot_channel_webhook.channel import WebhookChannel

__all__ = ["WebhookChannel"]
```

```python
# nanobot_channel_webhook/channel.py
import asyncio
from typing import Any

from aiohttp import web
from loguru import logger
from pydantic import Field

from nanobot.channels.base import BaseChannel
from nanobot.bus.events import OutboundMessage
from nanobot.bus.queue import MessageBus
from nanobot.config.schema import Base


class WebhookConfig(Base):
    """Webhook channel configuration."""
    enabled: bool = False
    port: int = 9000
    allow_from: list[str] = Field(default_factory=list)


class WebhookChannel(BaseChannel):
    name = "webhook"
    display_name = "Webhook"

    def __init__(self, config: Any, bus: MessageBus):
        if isinstance(config, dict):
            config = WebhookConfig(**config)
        super().__init__(config, bus)

    @classmethod
    def default_config(cls) -> dict[str, Any]:
        return WebhookConfig().model_dump(by_alias=True)

    async def start(self) -> None:
        """Start an HTTP server that listens for incoming messages.

        IMPORTANT: start() must block forever (or until stop() is called).
        If it returns, the channel is considered dead.
        """
        self._running = True
        port = self.config.port

        app = web.Application()
        app.router.add_post("/message", self._on_request)
        runner = web.AppRunner(app)
        await runner.setup()
        site = web.TCPSite(runner, "0.0.0.0", port)
        await site.start()
        logger.info("Webhook listening on :{}", port)

        # Block until stopped
        while self._running:
            await asyncio.sleep(1)

        await runner.cleanup()

    async def stop(self) -> None:
        self._running = False

    async def send(self, msg: OutboundMessage) -> None:
        """Deliver an outbound message.

        msg.content  — markdown text (convert to platform format as needed)
        msg.media    — list of local file paths to attach
        msg.chat_id  — the recipient (same chat_id you passed to _handle_message)
        msg.metadata — channel routing context such as message/thread ids
        msg.event    — typed runtime event for progress/status messages
        """
        logger.info("[webhook] -> {}: {}", msg.chat_id, msg.content[:80])
        # In a real plugin: POST to a callback URL, send via SDK, etc.

    async def _on_request(self, request: web.Request) -> web.Response:
        """Handle an incoming HTTP POST."""
        body = await request.json()
        sender = body.get("sender", "unknown")
        chat_id = body.get("chat_id", sender)
        text = body.get("text", "")
        media = body.get("media", [])       # list of URLs

        # This is the key call: validates allowFrom, then puts the
        # message onto the bus for the agent to process.
        await self._handle_message(
            sender_id=sender,
            chat_id=chat_id,
            content=text,
            media=media,
        )

        return web.json_response({"ok": True})
```

### 2. Register the Entry Point

### 2. 注册入口点

```toml
# pyproject.toml
[project]
name = "nanobot-channel-webhook"
version = "0.1.0"
dependencies = ["nanobot-ai", "aiohttp"]

[project.entry-points."nanobot.channels"]
webhook = "nanobot_channel_webhook:WebhookChannel"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["nanobot_channel_webhook"]
```

The key (`webhook`) becomes the config section name. The value points to your `BaseChannel` subclass.

键（`webhook`）将成为配置段名称。该值指向你的 `BaseChannel` 子类。

### 3. Install & Configure

### 3. 安装与配置

```bash
python -m pip install -e .
nanobot plugins list      # verify the installed example plugin appears as "webhook"
nanobot onboard           # auto-adds default config for detected plugins
```

Edit `~/.nanobot/config.json`:

编辑 `~/.nanobot/config.json`：

```json
{
  "channels": {
    "webhook": {
      "enabled": true,
      "port": 9000,
      "allowFrom": ["*"]
    }
  }
}
```

### 4. Run & Test

### 4. 运行与测试

```bash
nanobot gateway
```

In another terminal:

在另一个终端中：

```bash
curl -X POST http://localhost:9000/message \
  -H "Content-Type: application/json" \
  -d '{"sender": "user1", "chat_id": "user1", "text": "Hello!"}'
```

The agent receives the message and processes it. Replies arrive in your `send()` method.

代理接收消息并处理它。回复会到达你的 `send()` 方法中。

## BaseChannel API

## BaseChannel API

### Required (abstract)

### 必需（抽象）

| Method | Description |
|--------|-------------|
| `async start()` | **Must block forever.** Connect to platform, listen for messages, call `_handle_message()` on each. If this returns, the channel is dead. |
| `async stop()` | Set `self._running = False` and clean up. Called when gateway shuts down. |
| `async send(msg: OutboundMessage)` | Deliver an outbound message to the platform. Raise when the transport does not accept it. |

| 方法 | 描述 |
|--------|-------------|
| `async start()` | **必须永久阻塞。** 连接到平台，监听消息，并在每条消息上调用 `_handle_message()`。如果此方法返回，则频道已停止。 |
| `async stop()` | 设置 `self._running = False` 并清理。在网关关闭时调用。 |
| `async send(msg: OutboundMessage)` | 将出站消息传递给平台。当传输不接受时引发异常。 |

#### Outbound delivery contract

#### 出站传递约定

A normal return from `send()` means either the visible payload was accepted by the
platform transport/API, or the channel deliberately had nothing to deliver (for example,
an empty progress event). Do not log and return when the client is disconnected, still
starting, or the platform rejects the request. Raise an exception so `ChannelManager` can
apply the shared retry policy.

从 `send()` 正常返回意味着可见的负载已被平台传输/API 接受，或者频道故意没有要传递的内容（例如，空的进度事件）。不要在客户端断开连接、仍在启动或平台拒绝请求时记录并返回。引发异常，以便 `ChannelManager` 可以应用共享重试策略。

`send()` may run as soon as `is_running` becomes true. If a channel sets `_running` before
its transport is ready, it must keep raising until delivery can be attempted safely. Small
platform-specific retries are fine, but the final failure must still reach the manager.

`send()` 可在 `is_running` 变为 true 时立即运行。如果频道在传输准备好之前就设置了 `_running`，它必须持续引发异常，直到可以安全尝试传递。小的平台特定重试是可以的，但最终失败仍必须到达管理器。

### Interactive Login

### 交互式登录

If your channel requires interactive authentication (e.g. QR code scan), override `login(force=False)`:

如果您的频道需要交互式身份验证（例如扫码），请覆盖 `login(force=False)`：

```python
async def login(self, force: bool = False) -> bool:
    """
    Perform channel-specific interactive login.

    Args:
        force: If True, ignore existing credentials and re-authenticate.

    Returns True if already authenticated or login succeeds.
    """
    # For QR-code-based login:
    # 1. If force, clear saved credentials
    # 2. Check if already authenticated (load from disk/state)
    # 3. If not, show QR code and poll for confirmation
    # 4. Save token on success
```

Channels that don't need interactive login (e.g. Telegram with bot token, Discord with bot token) inherit the default `login()` which just returns `True`.

不需要交互式登录的频道（例如使用机器人令牌的 Telegram 和 Discord）继承默认的 `login()`，它仅返回 `True`。

Users trigger interactive login via:

用户通过以下方式触发交互式登录：
```bash
nanobot channels login <channel_name>
nanobot channels login <channel_name> --force  # re-authenticate
```

### Provided by Base

### 由基类提供

| Method / Property | Description |
|-------------------|-------------|
| `_handle_message(sender_id, chat_id, content, media?, metadata?, session_key?)` | **Call this when you receive a message.** Checks `is_allowed()`, then publishes to the bus. Automatically sets `_wants_stream` if `supports_streaming` is true. |
| `is_allowed(sender_id)` | Checks against `config.allow_from`; `"*"` allows all, `[]` denies all. |
| `default_config()` (classmethod) | Returns default config dict for `nanobot onboard`. Override to declare your fields. |
| `transcribe_audio(file_path)` | Transcribes audio via the shared top-level `transcription` config (if configured). |
| `supports_streaming` (property) | `True` when config has `"streaming": true` **and** subclass overrides `send_delta()`. |
| `is_running` | Returns `self._running`. |
| `login(force=False)` | Perform interactive login (e.g. QR code scan). Returns `True` if already authenticated or login succeeds. Override in subclasses that support interactive login. |
| `send_reasoning_delta(chat_id, delta, metadata?, *, stream_id?)` | Optional hook for streamed model reasoning/thinking content. Default is no-op. |
| `send_reasoning_end(chat_id, metadata?, *, stream_id?)` | Optional hook marking the end of a reasoning block. Default is no-op. |
| `send_reasoning(msg)` | Optional one-shot reasoning fallback. Default translates to `send_reasoning_delta()` + `send_reasoning_end()`. |

| 方法 / 属性 | 描述 |
|-------------------|-------------|
| `_handle_message(sender_id, chat_id, content, media?, metadata?, session_key?)` | **当收到消息时调用此方法。** 先检查 `is_allowed()`，然后发布到总线。如果 `supports_streaming` 为 true，自动设置 `_wants_stream`。 |
| `is_allowed(sender_id)` | 根据 `config.allow_from` 检查；`"*"` 允许所有，`[]` 拒绝所有。 |
| `default_config()` (classmethod) | 返回 `nanobot onboard` 的默认配置字典。重写以声明您的字段。 |
| `transcribe_audio(file_path)` | 通过共享顶层 `transcription` 配置转录音频（如果已配置）。 |
| `supports_streaming` (property) | 当配置中存在 `"streaming": true` **并且**子类重写了 `send_delta()` 时，返回 `True`。 |
| `is_running` | 返回 `self._running`。 |
| `login(force=False)` | 执行交互式登录（例如扫码）。如果已认证或登录成功则返回 `True`。在支持交互式登录的子类中重写。 |
| `send_reasoning_delta(chat_id, delta, metadata?, *, stream_id?)` | 流式模型推理/思考内容的可选钩子。默认为空操作。 |
| `send_reasoning_end(chat_id, metadata?, *, stream_id?)` | 标记推理块结束的可选钩子。默认为空操作。 |
| `send_reasoning(msg)` | 单次推理回退的可选方法。默认转换为 `send_reasoning_delta()` + `send_reasoning_end()`。 |

### Optional (streaming)

### 可选（流式）

| Method | Description |
|--------|-------------|
| `async send_delta(chat_id, delta, metadata?, *, stream_id?, stream_end=False, resuming=False)` | Override to receive streaming chunks. See [Streaming Support](#streaming-support) for details. |

| 方法 | 描述 |
|--------|-------------|
| `async send_delta(chat_id, delta, metadata?, *, stream_id?, stream_end=False, resuming=False)` | 重写以接收流式片段。详见[流式支持](#streaming-support)。 |

### Message Types

### 消息类型

```python
@dataclass
class OutboundMessage:
    channel: str        # your channel name
    chat_id: str        # recipient (same value you passed to _handle_message)
    content: str        # markdown text — convert to platform format as needed
    media: list[str]    # local file paths to attach (images, audio, docs)
    metadata: dict      # channel routing context, e.g. "message_id" for threading
    event: object | None # typed runtime/UI event; usually inspect with isinstance()
```

Runtime/UI semantics live on `msg.event`. Plugin-authored outbound messages should use typed events instead of legacy metadata flags such as `_progress`, `_stream_delta`, `_stream_end`, `_reasoning_delta`, `_turn_end`, or `_goal_status`. nanobot still accepts those old flags as a compatibility bridge for existing in-process extensions, but new plugin code should not add fresh dependencies on them.

运行时/UI 语义在 `msg.event` 上。插件发出的出站消息应使用类型化事件，而不是传统元数据标志，如 `_progress`、`_stream_delta`、`_stream_end`、`_reasoning_delta`、`_turn_end` 或 `_goal_status`。nanobot 仍接受这些旧标志以作为现有进程内扩展的兼容性桥梁，但新插件代码不应依赖它们。

## Streaming Support

## 流式支持

Channels can opt into real-time streaming — the agent sends content token-by-token instead of one final message. This is entirely optional; channels work fine without it.

频道可以选择加入实时流式传输——智能体逐令牌发送内容，而不是一次性发送最终消息。这是完全可选的；没有它频道也能正常工作。

### How It Works

### 工作原理

When **both** conditions are met, the agent streams content through your channel:

当**同时**满足以下两个条件时，智能体通过您的频道流式传输内容：

1. Config has `"streaming": true`
2. Your subclass overrides `send_delta()`

1. 配置中有 `"streaming": true`
2. 您的子类重写了 `send_delta()`

If either is missing, the agent falls back to the normal one-shot `send()` path.

如果缺少任一条件，智能体将回退到普通的单次 `send()` 路径。

### Implementing `send_delta`

### 实现 `send_delta`

Override `send_delta` to handle two types of calls:

重写 `send_delta` 以处理两种类型的调用：

```python
async def send_delta(
    self,
    chat_id: str,
    delta: str,
    metadata: dict[str, Any] | None = None,
    *,
    stream_id: str | None = None,
    stream_end: bool = False,
    resuming: bool = False,
) -> None:
    buffer_key = stream_id or chat_id
    if stream_end:
        # Streaming finished — do final formatting, cleanup, etc.
        return

    # Regular delta — append text, update the message on screen
    # delta contains a small chunk of text (a few tokens)
```

Streaming state is passed through keyword-only arguments, not `_stream_delta` or `_stream_end` metadata flags. Use `stream_id` to key any per-stream buffers; fall back to `chat_id` when it is missing.

流式状态通过仅关键字参数传递，而不是 `_stream_delta` 或 `_stream_end` 元数据标志。使用 `stream_id` 键入任何按流缓冲区；当它缺失时回退到 `chat_id`。

### Example: Webhook with Streaming

### 示例：带流式的 Webhook

```python
class WebhookChannel(BaseChannel):
    name = "webhook"
    display_name = "Webhook"

    def __init__(self, config: Any, bus: MessageBus):
        if isinstance(config, dict):
            config = WebhookConfig(**config)
        super().__init__(config, bus)
        self._buffers: dict[str, str] = {}

    async def send_delta(
        self,
        chat_id: str,
        delta: str,
        metadata: dict[str, Any] | None = None,
        *,
        stream_id: str | None = None,
        stream_end: bool = False,
        resuming: bool = False,
    ) -> None:
        buffer_key = stream_id or chat_id
        if stream_end:
            text = self._buffers.pop(buffer_key, "")
            # Final delivery — format and send the complete message
            await self._deliver(chat_id, text, final=True)
            return

        self._buffers.setdefault(buffer_key, "")
        self._buffers[buffer_key] += delta
        # Incremental update — push partial text to the client
        await self._deliver(chat_id, self._buffers[buffer_key], final=False)

    async def send(self, msg: OutboundMessage) -> None:
        # Non-streaming path — unchanged
        await self._deliver(msg.chat_id, msg.content, final=True)
```

### Config

### 配置

Enable streaming per channel:

按频道启用流式传输：

```json
{
  "channels": {
    "webhook": {
      "enabled": true,
      "streaming": true,
      "allowFrom": ["*"]
    }
  }
}
```

When `streaming` is `false` (default) or omitted, only `send()` is called — no streaming overhead.

当 `streaming` 为 `false`（默认）或省略时，仅调用 `send()`——无流式开销。

### BaseChannel Streaming API

### BaseChannel 流式 API

| Method / Property | Description |
|-------------------|-------------|
| `async send_delta(chat_id, delta, metadata?, *, stream_id?, stream_end=False, resuming=False)` | Override to handle streaming chunks. No-op by default. |
| `supports_streaming` (property) | Returns `True` when config has `streaming: true` **and** subclass overrides `send_delta`. |

| 方法 / 属性 | 描述 |
|-------------------|-------------|
| `async send_delta(chat_id, delta, metadata?, *, stream_id?, stream_end=False, resuming=False)` | 重写以处理流式片段。默认为空操作。 |
| `supports_streaming` (property) | 当配置中有 `streaming: true` **并且**子类重写了 `send_delta` 时返回 `True`。 |

## Progress, Tool Hints, and Reasoning

## 进度、工具提示和推理

Besides normal assistant text, nanobot can emit low-emphasis trace blocks. These are intended for UI affordances like status rows, collapsible "used tools" groups, or reasoning/thinking blocks. Platforms that do not have a good place for them can ignore them safely.

除了正常的助手文本外，nanobot 还可以发出低优先级的追踪块。这些块旨在用于 UI 交互元素，如状态行、可折叠的“已用工具”组或推理/思考块。没有合适位置的平台可以安全地忽略它们。

### Progress and Tool Hints

### 进度和工具提示

Progress and tool hints arrive through the normal `send(msg)` path. Check `msg.event` before rendering:

进度和工具提示通过常规的 `send(msg)` 路径到达。在渲染之前检查 `msg.event`：

```python
from nanobot.bus.outbound_events import ProgressEvent

async def send(self, msg: OutboundMessage) -> None:
    event = msg.event

    if isinstance(event, ProgressEvent) and event.tool_hint:
        # A short tool breadcrumb, e.g. read_file("config.json")
        await self._send_trace(msg.chat_id, msg.content, kind="tool")
        return

    if isinstance(event, ProgressEvent):
        # Generic non-final status, e.g. "Thinking..." or "Running command..."
        await self._send_trace(msg.chat_id, msg.content, kind="progress")
        return

    await self._send_message(msg.chat_id, msg.content, media=msg.media)
```

Tool hints are off by default for most channels. Users can enable them globally or per channel:

大多数频道的工具提示默认是关闭的。用户可以在全局或按频道启用它们：

```json
{
  "channels": {
    "sendToolHints": true,
    "webhook": {
      "enabled": true,
      "sendToolHints": true
    }
  }
}
```

### Reasoning Blocks

### 推理块

Reasoning is delivered through dedicated optional hooks, not `send()`. Override `send_reasoning_delta()` and `send_reasoning_end()` if your platform can show model reasoning as a subdued/collapsible block. The default implementation is a no-op, so unsupported channels simply drop reasoning content.

推理内容通过专用的可选钩子传递，而不是 `send()`。如果您的平台可以以低调/可折叠块的形式展示模型推理，请覆盖 `send_reasoning_delta()` 和 `send_reasoning_end()`。默认实现为空操作，因此不支持的频道将直接丢弃推理内容。

```python
class WebhookChannel(BaseChannel):
    name = "webhook"
    display_name = "Webhook"

    def __init__(self, config: Any, bus: MessageBus):
        if isinstance(config, dict):
            config = WebhookConfig(**config)
        super().__init__(config, bus)
        self._reasoning_buffers: dict[str, str] = {}

    async def send_reasoning_delta(
        self,
        chat_id: str,
        delta: str,
        metadata: dict[str, Any] | None = None,
        *,
        stream_id: str | None = None,
    ) -> None:
        buffer_key = stream_id or chat_id
        self._reasoning_buffers[buffer_key] = self._reasoning_buffers.get(buffer_key, "") + delta
        await self._update_reasoning_block(chat_id, self._reasoning_buffers[buffer_key], final=False)

    async def send_reasoning_end(
        self,
        chat_id: str,
        metadata: dict[str, Any] | None = None,
        *,
        stream_id: str | None = None,
    ) -> None:
        buffer_key = stream_id or chat_id
        text = self._reasoning_buffers.pop(buffer_key, "")
        if text:
            await self._update_reasoning_block(chat_id, text, final=True)
```

**Reasoning arguments:**

**推理参数：**

| Argument | Meaning |
|------|---------|
| `delta` | A reasoning/thinking chunk for `send_reasoning_delta()`. |
| `stream_id` | Stable id for this assistant turn/segment. Use it to key buffers instead of only `chat_id`. |
| `send_reasoning_end()` | The current reasoning block is complete. |

| 参数 | 含义 |
|------|---------|
| `delta` | `send_reasoning_delta()` 的推理/思考片段。 |
| `stream_id` | 此助手轮次/片段的稳定 ID。用它来缓冲数据，而不仅仅是 `chat_id`。 |
| `send_reasoning_end()` | 当前推理块已完成。 |

Reasoning visibility is controlled by `showReasoning` globally or per channel:

推理可见性由 `showReasoning` 全局或按频道控制：

```json
{
  "channels": {
    "showReasoning": true,
    "webhook": {
      "enabled": true,
      "showReasoning": true
    }
  }
}
```

Recommended rendering:

推荐渲染方式：

- Render tool hints and progress as trace/status UI, not as normal assistant replies.
- Render reasoning with lower visual emphasis and collapse it after completion when the platform supports that.
- Keep reasoning separate from final answer text. A final answer still arrives through `send()` or `send_delta()`.

- 将工具提示和进度渲染为追踪/状态 UI，而不是常规助手回复。
- 以较低的视觉强调渲染推理，并在支持的情况下在完成后折叠。
- 将推理与最终答案文本分开。最终答案仍然通过 `send()` 或 `send_delta()` 到达。

## Config

## 配置

### Why Pydantic model is required

### 为什么需要 Pydantic 模型

`BaseChannel.is_allowed()` reads the permission list via `getattr(self.config, "allow_from", [])`. This works for Pydantic models where `allow_from` is a real Python attribute, but **fails silently for plain `dict`** — `dict` has no `allow_from` attribute, so `getattr` always returns the default `[]`, causing all messages to be denied.

`BaseChannel.is_allowed()` 通过 `getattr(self.config, "allow_from", [])` 读取权限列表。这对 `allow_from` 是真实 Python 属性的 Pydantic 模型有效，但**对于普通 `dict` 会静默失败**——`dict` 没有 `allow_from` 属性，因此 `getattr` 始终返回默认的 `[]`，导致所有消息被拒绝。

Built-in channels use Pydantic config models (subclassing `Base` from `nanobot.config.schema`). Plugin channels **must do the same**.

内置频道使用 Pydantic 配置模型（继承自 `nanobot.config.schema.Base`）。插件频道**必须这样做**。

### Pattern

### 模式

1. Define a Pydantic model inheriting from `nanobot.config.schema.Base`:

1. 定义一个继承自 `nanobot.config.schema.Base` 的 Pydantic 模型：

```python
from pydantic import Field
from nanobot.config.schema import Base

class WebhookConfig(Base):
    """Webhook channel configuration."""
    enabled: bool = False
    port: int = 9000
    allow_from: list[str] = Field(default_factory=list)
```

`Base` is configured with `alias_generator=to_camel` and `populate_by_name=True`, so JSON keys like `"allowFrom"` and `"allow_from"` are both accepted.

`Base` 配置了 `alias_generator=to_camel` 和 `populate_by_name=True`，因此像 `"allowFrom"` 和 `"allow_from"` 这样的 JSON 键都会被接受。

2. Convert `dict` → model in `__init__`:

2. 在 `__init__` 中将 `dict` 转换为模型：

```python
from typing import Any
from nanobot.bus.queue import MessageBus

class WebhookChannel(BaseChannel):
    def __init__(self, config: Any, bus: MessageBus):
        if isinstance(config, dict):
            config = WebhookConfig(**config)
        super().__init__(config, bus)
```

3. Access config as attributes (not `.get()`):

3. 作为属性访问配置（不要使用 `.get()`）：

```python
async def start(self) -> None:
    port = self.config.port
    token = self.config.token
```

`allowFrom` is handled automatically by `_handle_message()` — you don't need to check it yourself.

`allowFrom` 由 `_handle_message()` 自动处理 —— 您不需要自己检查。

Override `default_config()` so `nanobot onboard` auto-populates `config.json`:

覆盖 `default_config()` 以使 `nanobot onboard` 自动填充 `config.json`：

```python
@classmethod
def default_config(cls) -> dict[str, Any]:
    return WebhookConfig().model_dump(by_alias=True)
```

> **Note:** `default_config()` returns a plain `dict` (not a Pydantic model) because it's used to serialize into `config.json`. The recommended way is to instantiate your config model and call `model_dump(by_alias=True)` — this automatically uses camelCase keys (`allowFrom`) and keeps defaults in a single source of truth.

> **注意：** `default_config()` 返回一个普通 `dict`（不是 Pydantic 模型），因为它用于序列化为 `config.json`。推荐方式是实例化您的配置模型并调用 `model_dump(by_alias=True)` —— 这会自动使用 camelCase 键（`allowFrom`），并将默认值保持在单一真实来源。

If not overridden, the base class returns `{"enabled": false}`.

如果未覆盖，基类返回 `{"enabled": false}`。

## Naming Convention

## 命名约定

| What | Format | Example |
|------|--------|---------|
| PyPI package | `nanobot-channel-{name}` | `nanobot-channel-webhook` |
| Entry point key | `{name}` | `webhook` |
| Config section | `channels.{name}` | `channels.webhook` |
| Python package | `nanobot_channel_{name}` | `nanobot_channel_webhook` |

| **是什么** | **格式** | **示例** |
|------|--------|---------|
| PyPI 包 | `nanobot-channel-{name}` | `nanobot-channel-webhook` |
| 入口点键 | `{name}` | `webhook` |
| 配置部分 | `channels.{name}` | `channels.webhook` |
| Python 包 | `nanobot_channel_{name}` | `nanobot_channel_webhook` |

## Local Development

## 本地开发

```bash
git clone https://github.com/you/nanobot-channel-webhook
cd nanobot-channel-webhook
python -m pip install -e .
nanobot plugins list    # should show the installed example plugin as "webhook"
nanobot gateway         # test end-to-end
```

## Verify

## 验证

```bash
$ nanobot plugins list

  Name       Type      Enabled
  discord    channel   no
  telegram   channel   yes
  webhook    channel   yes
```
