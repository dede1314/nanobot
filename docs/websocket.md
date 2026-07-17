# WebSocket Server Channel

# WebSocket Server Channel

Nanobot can act as a WebSocket server, allowing external clients (web apps, CLIs, scripts) to interact with the agent in real time via persistent connections.

Nanobot 可以充当 WebSocket 服务器，允许外部客户端（Web 应用、CLI、脚本）通过持久连接与代理实时交互。

## Features

## 特性

- Bidirectional real-time communication over WebSocket
- Streaming support — receive agent responses token by token
- Token-based authentication (static tokens and short-lived issued tokens)
- Multi-chat multiplexing — one connection can run many concurrent `chat_id`s
- TLS/SSL support (WSS) with enforced TLSv1.2 minimum
- Client allow-list via `allowFrom`
- Auto-cleanup of dead connections

- 通过 WebSocket 进行双向实时通信
- 流式支持 — 逐令牌接收代理响应
- 基于令牌的认证（静态令牌和短期签发令牌）
- 多聊天复用 — 一个连接可以运行多个并发的 `chat_id`
- TLS/SSL 支持（WSS），强制最低 TLSv1.2
- 通过 `allowFrom` 进行客户端白名单控制
- 自动清理死连接

## Quick Start

## 快速开始

### 1. Configure

### 1. 配置

The WebSocket channel is enabled by default. Add only the fields you want to
override under `channels.websocket`:

WebSocket 通道默认启用。仅在 `channels.websocket` 下添加您希望覆盖的字段：

```json
{
  "channels": {
    "websocket": {
      "host": "127.0.0.1",
      "port": 8765,
      "path": "/",
      "tokenIssueSecret": "your-webui-password",
      "websocketRequiresToken": true,
      "allowFrom": ["*"],
      "streaming": true
    }
  }
}
```

### 2. Start nanobot

### 2. 启动 nanobot

```bash
nanobot gateway
```

You should see:

您应该看到：

```text
WebSocket server listening on ws://127.0.0.1:8765/
```

### 3. Connect a client

### 3. 连接客户端

```bash
# Using websocat
websocat ws://127.0.0.1:8765/?client_id=alice

# Using Python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:8765/?client_id=alice") as ws:
        ready = json.loads(await ws.recv())
        print(ready)  # {"event": "ready", "chat_id": "...", "client_id": "alice"}
        await ws.send(json.dumps({"content": "Hello nanobot!"}))
        reply = json.loads(await ws.recv())
        print(reply["text"])

asyncio.run(main())
```

## Connection URL

## 连接 URL

```text
ws://{host}:{port}{path}?client_id={id}&token={token}
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `client_id` | No | Identifier for `allowFrom` authorization. Auto-generated as `anon-xxxxxxxxxxxx` if omitted. Truncated to 128 chars. |
| `token` | Conditional | Authentication token. Required when `websocketRequiresToken` is `true` or `token` (static secret) is configured. |

| 参数 | 必需 | 描述 |
|-----------|----------|-------------|
| `client_id` | 否 | 用于 `allowFrom` 授权的标识符。如果省略，则自动生成为 `anon-xxxxxxxxxxxx`。截断至 128 个字符。 |
| `token` | 条件 | 认证令牌。当 `websocketRequiresToken` 为 `true` 或配置了 `token`（静态密钥）时需要。 |

## Wire Protocol

## 传输协议

All frames are JSON text. Each message has an `event` field.

所有帧均为 JSON 文本。每条消息都有一个 `event` 字段。

### Server → Client

### 服务端 → 客户端

**`ready`** — sent immediately after connection is established:

**`ready`** — 连接建立后立即发送：

```json
{
  "event": "ready",
  "chat_id": "uuid-v4",
  "client_id": "alice"
}
```

**`message`** — full agent response:

**`message`** — 完整的代理响应：

```json
{
  "event": "message",
  "chat_id": "uuid-v4",
  "text": "Hello! How can I help?",
  "media": ["/tmp/image.png"],
  "reply_to": "msg-id"
}
```

`media` and `reply_to` are only present when applicable.

仅当适用时才会出现 `media` 和 `reply_to`。

**`delta`** — streaming text chunk (only when `streaming: true`):

**`delta`** — 流式文本块（仅在 `streaming: true` 时）：

```json
{
  "event": "delta",
  "chat_id": "uuid-v4",
  "text": "Hello",
  "stream_id": "s1"
}
```

**`stream_end`** — signals the end of a streaming segment:

**`stream_end`** — 标志流式传输段结束：

```json
{
  "event": "stream_end",
  "chat_id": "uuid-v4",
  "stream_id": "s1"
}
```

**`reasoning_delta`** — incremental model reasoning / thinking chunk for the active assistant turn. Mirrors `delta` but targets the reasoning bubble above the answer rather than the answer body:

**`reasoning_delta`** — 当前助手轮次的增量模型推理/思考块。它镜像 `delta`，但作用于回答上方的推理气泡，而非回答正文：

```json
{
  "event": "reasoning_delta",
  "chat_id": "uuid-v4",
  "text": "Let me decompose ",
  "stream_id": "r1"
}
```

**`reasoning_end`** — close marker for the active reasoning stream. WebUI uses this to lock the in-place bubble and switch from the shimmer header to a static collapsed state:

**`reasoning_end`** — 当前推理流关闭标记。WebUI 使用此标记锁定原地气泡，并将头部从闪烁状态切换为静态折叠状态：

```json
{
  "event": "reasoning_end",
  "chat_id": "uuid-v4",
  "stream_id": "r1"
}
```

Reasoning frames only flow when the channel's `showReasoning` is `true` (default) and the model returns reasoning content (DeepSeek-R1 / Kimi / MiMo / OpenAI reasoning models, Anthropic extended thinking, or inline `<think>` / `<thought>` tags). Models without reasoning produce zero `reasoning_delta` frames.

仅当通道的 `showReasoning` 为 `true`（默认）且模型返回推理内容（DeepSeek-R1 / Kimi / MiMo / OpenAI 推理模型、Anthropic 延伸思考或内联 `persona` / `<thought>` 标签）时，推理帧才会流动。不带推理能力的模型不会产生零个 `reasoning_delta` 帧。

**`runtime_model_updated`** — broadcast when the gateway runtime model changes, for example after `/model <preset>`:

**`runtime_model_updated`** — 当网关运行时模型更改时广播，例如在 `/model <preset>` 之后：

```json
{
  "event": "runtime_model_updated",
  "model_name": "openai/gpt-4.1-mini",
  "model_preset": "fast"
}
```

`model_preset` is omitted when no named preset is active. WebUI clients use this event to keep the displayed model badge in sync across slash commands, config reloads, and settings changes.

没有命名预设处于活动状态时，`model_preset` 将被省略。WebUI 客户端使用此事件来保持模型徽章在斜杠命令、配置重载和设置更改之间同步。

**`attached`** — confirmation for `new_chat` / `attach` inbound envelopes (see [Multi-chat multiplexing](#multi-chat-multiplexing)):

**`attached`** — confirmation for `new_chat` / `attach` inbound envelopes (see [Multi-chat multiplexing](#multi-chat-multiplexing)):

```json
{"event": "attached", "chat_id": "uuid-v4"}
```

**`error`** — soft error for malformed inbound envelopes. The connection stays open:

**`error`** — soft error for malformed inbound envelopes. The connection stays open:

```json
{"event": "error", "detail": "invalid chat_id"}
```

### Client → Server

### Client → Server

**Legacy (default chat):** send a plain string, or a JSON object with a recognized text field:

**Legacy (default chat):** send a plain string, or a JSON object with a recognized text field:

```json
"Hello nanobot!"
```

```json
{"content": "Hello nanobot!"}
```

Recognized fields: `content`, `text`, `message` (checked in that order). Invalid JSON is treated as plain text. These frames route to the connection's default `chat_id` (the one announced in `ready`).

Recognized fields: `content`, `text`, `message` (checked in that order). Invalid JSON is treated as plain text. These frames route to the connection's default `chat_id` (the one announced in `ready`).

**Typed envelopes (multi-chat):** any JSON object with a string `type` field is a typed envelope:

**Typed envelopes (multi-chat):** any JSON object with a string `type` field is a typed envelope:

| `type` | Fields | Effect |
|--------|--------|--------|
| `new_chat` | — | Server mints a new `chat_id`, subscribes this connection, replies with `attached`. |
| `attach` | `chat_id` | Subscribe to an existing `chat_id` (e.g. after a page reload). Replies with `attached`. |
| `message` | `chat_id`, `content` | Send `content` on `chat_id`. First use auto-attaches; no explicit `attach` needed. |

| `type` | Fields | Effect |
|--------|--------|--------|
| `new_chat` | — | Server mints a new `chat_id`, subscribes this connection, replies with `attached`. |
| `attach` | `chat_id` | Subscribe to an existing `chat_id` (e.g. after a page reload). Replies with `attached`. |
| `message` | `chat_id`, `content` | Send `content` on `chat_id`. First use auto-attaches; no explicit `attach` needed. |

See [Multi-chat multiplexing](#multi-chat-multiplexing) for the full flow.

See [Multi-chat multiplexing](#multi-chat-multiplexing) for the full flow.

## Configuration Reference

## Configuration Reference

All fields go under `channels.websocket` in `config.json`.

All fields go under `channels.websocket` in `config.json`.

### Connection

### Connection

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable the WebSocket server. Set to `false` only when you intentionally do not want the bundled WebUI/WebSocket surface. |
| `host` | string | `"127.0.0.1"` | Bind address. Use `"0.0.0.0"` to accept external connections. |
| `port` | int | `8765` | Listen port. |
| `path` | string | `"/"` | WebSocket upgrade path. Trailing slashes are normalized (root `/` is preserved). |
| `maxMessageBytes` | int | `37748736` | Maximum inbound message size in bytes (1 KB – 40 MB). Default (36 MB) is sized to accept up to 4 base64-encoded image attachments at 8 MB each; lower it if the channel only carries text. |

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable the WebSocket server. Set to `false` only when you intentionally do not want the bundled WebUI/WebSocket surface. |
| `host` | string | `"127.0.0.1"` | Bind address. Use `"0.0.0.0"` to accept external connections. |
| `port` | int | `8765` | Listen port. |
| `path` | string | `"/"` | WebSocket upgrade path. Trailing slashes are normalized (root `/` is preserved). |
| `maxMessageBytes` | int | `37748736` | Maximum inbound message size in bytes (1 KB – 40 MB). Default (36 MB) is sized to accept up to 4 base64-encoded image attachments at 8 MB each; lower it if the channel only carries text. |

### Authentication

### Authentication

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `token` | string | `""` | Static shared secret. When set, clients must provide `?token=<value>` matching this secret (timing-safe comparison). Issued tokens are also accepted as a fallback. |
| `websocketRequiresToken` | bool | `true` | When `true` and no static `token` is configured, clients must still present a valid issued token. Set to `false` to allow unauthenticated connections (only safe for local/trusted networks). |
| `tokenIssuePath` | string | `""` | HTTP path for issuing short-lived tokens. Must differ from `path`. See [Token Issuance](#token-issuance). |
| `tokenIssueSecret` | string | `""` | Secret required to obtain tokens via the issue endpoint. If empty, any client can obtain WebSocket connection tokens from `tokenIssuePath` (logged as a warning). `/webui/bootstrap` still issues WebUI REST API tokens for same-machine localhost browser requests; remote or forwarded bootstrap requires `tokenIssueSecret` or `token`. |
| `tokenTtlS` | int | `300` | Time-to-live for issued tokens in seconds (30 – 86,400). |

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `token` | string | `""` | Static shared secret. When set, clients must provide `?token=<value>` matching this secret (timing-safe comparison). Issued tokens are also accepted as a fallback. |
| `websocketRequiresToken` | bool | `true` | When `true` and no static `token` is configured, clients must still present a valid issued token. Set to `false` to allow unauthenticated connections (only safe for local/trusted networks). |
| `tokenIssuePath` | string | `""` | HTTP path for issuing short-lived tokens. Must differ from `path`. See [Token Issuance](#token-issuance). |
| `tokenIssueSecret` | string | `""` | Secret required to obtain tokens via the issue endpoint. If empty, any client can obtain WebSocket connection tokens from `tokenIssuePath` (logged as a warning). `/webui/bootstrap` still issues WebUI REST API tokens for same-machine localhost browser requests; remote or forwarded bootstrap requires `tokenIssueSecret` or `token`. |
| `tokenTtlS` | int | `300` | Time-to-live for issued tokens in seconds (30 – 86,400). |

### Access Control

### 访问控制

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `allowFrom` | list of string | `["*"]` | Allowed `client_id` values. `"*"` allows all; `[]` denies all. |

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `allowFrom` | string 列表 | `["*"]` | 允许的 `client_id` 值。`"*"` 允许全部；`[]` 拒绝全部。 |

### Streaming

### 流式传输

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `streaming` | bool | `true` | Enable streaming mode. The agent sends `delta` + `stream_end` frames instead of a single `message`. |

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `streaming` | bool | `true` | 启用流式传输模式。代理发送 `delta` + `stream_end` 帧而不是单个 `message`。 |

### Keep-alive

### 保活

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `pingIntervalS` | float | `20.0` | WebSocket ping interval in seconds (5 – 300). |
| `pingTimeoutS` | float | `20.0` | Time to wait for a pong before closing the connection (5 – 300). |

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `pingIntervalS` | float | `20.0` | WebSocket ping 间隔（秒）（5 – 300）。 |
| `pingTimeoutS` | float | `20.0` | 等待 pong 以关闭连接的时间（秒）（5 – 300）。 |

### TLS/SSL

### TLS/SSL

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sslCertfile` | string | `""` | Path to the TLS certificate file (PEM). Both `sslCertfile` and `sslKeyfile` must be set to enable WSS. |
| `sslKeyfile` | string | `""` | Path to the TLS private key file (PEM). Minimum TLS version is enforced as TLSv1.2. |

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `sslCertfile` | string | `""` | TLS 证书文件路径（PEM）。要启用 WSS，必须同时设置 `sslCertfile` 和 `sslKeyfile`。 |
| `sslKeyfile` | string | `""` | TLS 私钥文件路径（PEM）。最低强制要求的 TLS 版本为 TLSv1.2。 |

## Token Issuance

## 令牌发放

For production deployments where `websocketRequiresToken: true`, use short-lived tokens instead of embedding static secrets in clients.

对于 `websocketRequiresToken: true` 的生产环境部署，请使用短期令牌，而不是在客户端中嵌入静态密钥。

### How it works

### 工作原理

1. Client sends `GET {tokenIssuePath}` with `Authorization: Bearer {tokenIssueSecret}` (or `X-Nanobot-Auth` header).
2. Server responds with a one-time-use token:

1. 客户端发送带有 `Authorization: Bearer {tokenIssueSecret}`（或 `X-Nanobot-Auth` 头）的 `GET {tokenIssuePath}`。
2. 服务器返回一次性令牌：

```json
{"token": "nbwt_aBcDeFg...", "expires_in": 300}
```

3. Client opens WebSocket with `?token=nbwt_aBcDeFg...&client_id=...`.
4. The token is consumed (single use) and cannot be reused.

3. 客户端使用 `?token=nbwt_aBcDeFg...&client_id=...` 打开 WebSocket。
4. 令牌被消耗（仅使用一次）且不可重用。

The embedded WebUI's `/webui/bootstrap` route also returns a WebSocket token.
It returns a separate `api_token` for REST routes to same-machine localhost
browser requests, or after the request proves knowledge of `tokenIssueSecret`
or the static `token`.

嵌入式 WebUI 的 `/webui/bootstrap` 路由也返回一个 WebSocket 令牌。
它为同一机器 localhost 浏览器的 REST 路由返回一个单独的 `api_token`，
或者在请求证明知道 `tokenIssueSecret`
或静态 `token` 之后。

### Example setup

### 示例设置

```json
{
  "channels": {
    "websocket": {
      "port": 8765,
      "path": "/ws",
      "tokenIssuePath": "/auth/token",
      "tokenIssueSecret": "your-secret-here",
      "tokenTtlS": 300,
      "websocketRequiresToken": true,
      "allowFrom": ["*"],
      "streaming": true
    }
  }
}
```

Client flow:

客户端流程：

```bash
# 1. Obtain a token
curl -H "Authorization: Bearer your-secret-here" http://127.0.0.1:8765/auth/token

# 2. Connect using the token
websocat "ws://127.0.0.1:8765/ws?client_id=alice&token=nbwt_aBcDeFg..."
```

### Limits

### 限制

- Issued tokens are single-use — each token can only complete one handshake.
- Outstanding tokens are capped at 10,000. Requests beyond this return HTTP 429.
- Expired tokens are purged lazily on each issue or validation request.

- 发出的令牌是一次性的 —— 每个令牌只能完成一次握手。
- 未使用的令牌上限为 10,000 个。超出此限制的请求返回 HTTP 429。
- 过期的令牌在每次发出或验证请求时被懒惰地清除。

## Multi-chat multiplexing

## 多聊天多路复用

A single WebSocket can carry many concurrent chats. The server tracks `chat_id -> {connections}` as a fan-out set, so the same chat can also be mirrored across multiple connections (e.g. two browser tabs).

单个 WebSocket 可以承载许多并发的聊天。服务器跟踪 `chat_id -> {connections}` 作为投递集，以便同一个聊天也可以在多个连接之间镜像（例如两个浏览器标签页）。

### Typical flow (web UI with a sidebar)

### 典型流程（带有侧边栏的 Web UI）

```text
client                                server
  | --- connect -------------------->  |
  | <-- {"event":"ready",              |
  |      "chat_id":"d3..."}   (default)|
  |                                     |
  | --- {"type":"new_chat"} --------->  |
  | <-- {"event":"attached",            |
  |      "chat_id":"a1..."}             |
  |                                     |
  | --- {"type":"message",              |
  |      "chat_id":"a1...",             |
  |      "content":"hi"} ------------>  |
  | <-- {"event":"delta", ...}          |
  | <-- {"event":"stream_end", ...}     |
  |                                     |
  | --- {"type":"attach",               |  # after page reload
  |      "chat_id":"a1..."} --------->  |
  | <-- {"event":"attached", ...}       |
```

### Rules

### 规则

- Every outbound event carries `chat_id`. Clients must dispatch by that field.
- `chat_id` format: `^[A-Za-z0-9_:-]{1,64}$`. Non-matching values return `error`.
- `message` auto-attaches on first use — no separate `attach` is required for chats the server minted (`new_chat`) on the same connection.
- Errors (invalid envelope, unknown `type`, bad `chat_id`) are soft: the server replies with `{"event":"error","detail":"..."}` and keeps the connection open.

- 每个传出事件都携带 `chat_id`。客户端必须根据该字段进行分发。
- `chat_id` 格式：`^[A-Za-z0-9_:-]{1,64}$`。不匹配的值返回 `error`。
- `message` 在首次使用时自动附加 —— 对于服务器在同连接上创建的聊天（`new_chat`），不需要单独的 `attach`。
- 错误（无效的信封、未知 `type`、错误的 `chat_id`）是软性的：服务器用 `{"event":"error","detail":"..."}` 回复并保持连接打开。

### Backward compatibility

### 向后兼容性

Legacy clients that only send plain text or `{"content": ...}` keep working unchanged: those frames route to the connection's default `chat_id` (the one from `ready`). No config flag is needed.

仅发送纯文本或 `{"content": ...}` 的遗留客户端保持不变：这些帧路由到连接的默认 `chat_id`（来自 `ready` 的那个）。不需要配置标志。

### Security boundary

### 安全边界

`chat_id` is a *capability*: anyone holding a valid WebSocket auth credential and the chat_id can attach to that conversation and see its output. This is safe for nanobot's local, single-user model. Multi-tenant deployments should namespace chat_ids per user (or introduce a per-tenant auth gate) — nanobot does not do this today.

`chat_id` 是一个 *能力*：任何持有有效 WebSocket 认证凭据和 `chat_id` 的人都可以附加到该对话并查看其输出。这对于 nanobot 的本地、单用户模型是安全的。多租户部署应该按用户命名空间 `chat_ids`（或引入每租户认证网关）—— nanobot 今天不做这个。

## Security Notes

## 安全说明

- **Timing-safe comparison**: Static token validation uses `hmac.compare_digest` to prevent timing attacks.
- **Defense in depth**: `allowFrom` is checked at both the HTTP handshake level and the message level.
- **chat_id as capability**: see [Multi-chat multiplexing](#multi-chat-multiplexing). Auth on the WebSocket handshake is the single line of defense; callers who pass it can attach to any chat_id they know.
- **TLS enforcement**: When SSL is enabled, TLSv1.2 is the minimum allowed version.
- **Default-secure**: `websocketRequiresToken` defaults to `true`. Explicitly set it to `false` only on trusted networks.

- **定时安全比较**：静态令牌验证使用 `hmac.compare_digest` 来防止定时攻击。
- **深度防御**：`allowFrom` 在 HTTP 握手级别和消息级别都被检查。
- **`chat_id` 作为能力**：参见 [多聊天多路复用](#multi-chat-multiplexing)。WebSocket 握手上的认证是唯一的防线；传递它的调用者可以附加到他们知道的任何 `chat_id`。
- **TLS 强制执行**：当启用 SSL 时，TLSv1.2 是允许的最低版本。
- **默认安全**：`websocketRequiresToken` 默认为 `true`。仅在受信任的网络中显式将其设置为 `false`。

## Media Files

## 媒体文件

Outbound `message` events may include a `media` field containing local filesystem paths. Remote clients cannot access these files directly — they need either:

传出 `message` 事件可能包含一个带有本地文件系统路径的 `media` 字段。远程客户端无法直接访问这些文件 —— 他们需要：

- A shared filesystem mount, or
- An HTTP file server serving the nanobot media directory

- 共享的文件系统挂载，或
- 提供纳米机器人媒体目录的 HTTP 文件服务器

## Common Patterns

## 常见模式

### Trusted local network (no auth)

### 受信任的本地网络（无需认证）

```json
{
  "channels": {
    "websocket": {
      "host": "0.0.0.0",
      "port": 8765,
      "websocketRequiresToken": false,
      "allowFrom": ["*"],
      "streaming": true
    }
  }
}
```

### Static token (simple auth)

### 静态令牌（简单认证）

```json
{
  "channels": {
    "websocket": {
      "token": "my-shared-secret",
      "allowFrom": ["alice", "bob"]
    }
  }
}
```

Clients connect with `?token=my-shared-secret&client_id=alice`.

客户端使用 `?token=my-shared-secret&client_id=alice` 连接。

### Public endpoint with issued tokens

### 携带已发行令牌的公开端点

```json
{
  "channels": {
    "websocket": {
      "host": "0.0.0.0",
      "port": 8765,
      "path": "/ws",
      "tokenIssuePath": "/auth/token",
      "tokenIssueSecret": "production-secret",
      "websocketRequiresToken": true,
      "sslCertfile": "/etc/ssl/certs/server.pem",
      "sslKeyfile": "/etc/ssl/private/server-key.pem",
      "allowFrom": ["*"]
    }
  }
}
```

### Custom path

### 自定义路径

```json
{
  "channels": {
    "websocket": {
      "path": "/chat/ws",
      "allowFrom": ["*"]
    }
  }
}
```

Clients connect to `ws://127.0.0.1:8765/chat/ws?client_id=...`. Trailing slashes are normalized, so `/chat/ws/` works the same.

客户端连接到 `ws://127.0.0.1:8765/chat/ws?client_id=...`。尾部斜杠会被规范化，因此 `/chat/ws/` 效果相同。
