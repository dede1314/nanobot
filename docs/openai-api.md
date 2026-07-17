# Nanobot OpenAI-Compatible API: Run a Local Agent Behind /v1/chat/completions

# Nanobot OpenAI兼容API：在 /v1/chat/completions 后面运行本地代理

nanobot can expose a minimal OpenAI-compatible endpoint for local integrations:

nanobot 可以公开一个极简的 OpenAI 兼容端点供本地集成使用：

```bash
nanobot plugins enable api
nanobot agent -m "Hello!"
nanobot serve
```

Run the CLI check first. If `nanobot agent -m "Hello!"` fails, fix provider or config setup before debugging the API server. By default, the API binds to `127.0.0.1:8900`. You can change this in `config.json`.

先运行 CLI 检查。如果 `nanobot agent -m "Hello!"` 失败，请在调试 API 服务器之前修复提供者或配置设置。默认情况下，API 绑定到 `127.0.0.1:8900`。您可以在 `config.json` 中更改此设置。

For setup help, see [`quick-start.md`](./quick-start.md), [`providers.md`](./providers.md), and [`troubleshooting.md`](./troubleshooting.md).

有关设置帮助，请参阅 [`quick-start.md`](./quick-start.md)、[`providers.md`](./providers.md) 和 [`troubleshooting.md`](./troubleshooting.md)。

## Authentication

## 身份验证

Local-only `127.0.0.1` usage does not require an API key. If you bind the API
server to all interfaces with `api.host: "0.0.0.0"` or `"::"`, nanobot requires
`api.apiKey`; otherwise startup fails to avoid exposing an unauthenticated agent
endpoint on the network.

仅本地的 `127.0.0.1` 使用不需要 API 密钥。如果您使用 `api.host: "0.0.0.0"` 或 `"::"` 将 API
服务器绑定到所有接口，nanobot 需要
`api.apiKey`；否则启动将失败，以避免在网络上暴露一个未经过身份验证的代理
端点。

```json
{
  "api": {
    "host": "0.0.0.0",
    "port": 8900,
    "apiKey": "${NANOBOT_API_KEY}"
  }
}
```

When `api.apiKey` is set, send it as a Bearer token on API routes. The health
endpoint remains unauthenticated so local probes and load balancers can still
check process health.

当设置 `api.apiKey` 时，请在 API 路由上将其作为 Bearer 令牌发送。
健康
端点保持未认证状态，以便本地探针和负载均衡器仍能
检查进程健康状况。

```bash
curl http://127.0.0.1:8900/v1/models \
  -H "Authorization: Bearer $NANOBOT_API_KEY"
```

## Behavior

## 行为

- Session isolation: pass `"session_id"` in the request body to isolate conversations; omit for a shared default session (`api:default`)
- Single-message input: each request must contain exactly one `user` message
- Fixed model: omit `model`, or pass the same model shown by `/v1/models`
- Streaming: set `stream=true` to receive Server-Sent Events (`text/event-stream`) with OpenAI-compatible delta chunks, terminated by `data: [DONE]`; omit or set `stream=false` for a single JSON response
- **File uploads**: supports images, PDF, Word (.docx), Excel (.xlsx), PowerPoint (.pptx) via JSON base64 or `multipart/form-data` (max 10MB per file)
- API requests run in the synthetic `api` channel, so the `message` tool does **not** automatically deliver to Telegram/Discord/etc. To proactively send to another chat, call `message` with an explicit `channel` and `chat_id` for an enabled channel.

- 会话隔离：在请求正文中传递 `"session_id"` 以隔离对话；省略则使用共享的默认会话 (`api:default`)
- 单消息输入：每个请求必须恰好包含一条 `user` 消息
- 固定模型：省略 `model`，或传递 `/v1/models` 显示的相同模型
- 流式传输：设置 `stream=true` 以接收兼容 OpenAI 的增量块的服务器发送事件 (`text/event-stream`)，并以 `data: [DONE]` 结束；省略或设置 `stream=false` 以获取单个 JSON 响应
- **文件上传**：支持通过 JSON base64 或 `multipart/form-data`（每个文件最大 10MB）上传图片、PDF、Word (.docx)、Excel (.xlsx)、PowerPoint (.pptx)
- API 请求在合成的 `api` 频道中运行，因此 `message` 工具不会自动发送到 Telegram/Discord 等平台。要主动发送到其他聊天，请调用 `message` 并指定启用频道的 `channel` 和 `chat_id`。

Example tool call for cross-channel delivery from an API session:

从 API 会话进行跨频道传递的工具调用示例：

```json
{
  "content": "Build finished successfully.",
  "channel": "telegram",
  "chat_id": "123456789"
}
```

If `channel` points to a channel that is not enabled in your config, nanobot will queue the outbound event but no platform delivery will occur.

如果 `channel` 指向您配置中未启用的频道，nanobot 将排队出站事件，但不会发生平台传递。

## Endpoints

## 端点

- `GET /health`
- `GET /v1/models`
- `POST /v1/chat/completions`

- `GET /health`
- `GET /v1/models`
- `POST /v1/chat/completions`

## curl

## curl

```bash
curl http://127.0.0.1:8900/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "hi"}],
    "session_id": "my-session"
  }'
```

## File Upload (JSON base64)

## 文件上传 (JSON base64)

Send images inline using the OpenAI multimodal content format:

使用 OpenAI 多模态内容格式内联发送图片：

```bash
curl http://127.0.0.1:8900/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": [
      {"type": "text", "text": "Describe this image"},
      {"type": "image_url", "image_url": {"url": "data:image/png;base64,iVBOR..."}}
    ]}]
  }'
```

## File Upload (multipart/form-data)

## 文件上传 (multipart/form-data)

Upload any supported file type (images, PDF, Word, Excel, PPT) via multipart:

通过 multipart 上传任何受支持的文件类型（图片、PDF、Word、Excel、PPT）：

```bash
# Single file
curl http://127.0.0.1:8900/v1/chat/completions \
  -F "message=Summarize this report" \
  -F "files=@report.docx"

# Multiple files with session isolation
curl http://127.0.0.1:8900/v1/chat/completions \
  -F "message=Compare these files" \
  -F "files=@chart.png" \
  -F "files=@data.xlsx" \
  -F "session_id=my-session"
```

Supported file types:
- **Images**: PNG, JPEG, GIF, WebP (sent to AI as base64 for vision analysis)
- **Documents**: PDF, Word (.docx), Excel (.xlsx), PowerPoint (.pptx) (text extracted and sent to AI)
- **Text**: TXT, Markdown, CSV, JSON, etc. (read directly)

支持的文件类型：
- **图片**：PNG、JPEG、GIF、WebP（作为 base64 发送给 AI 进行视觉分析）
- **文档**：PDF、Word (.docx)、Excel (.xlsx)、PowerPoint (.pptx)（提取的文本发送给 AI）
- **文本**：TXT、Markdown、CSV、JSON 等（直接读取）

## Python (`requests`)

## Python (`requests`)

```python
import requests

resp = requests.post(
    "http://127.0.0.1:8900/v1/chat/completions",
    json={
        "messages": [{"role": "user", "content": "hi"}],
        "session_id": "my-session",  # optional: isolate conversation
    },
    timeout=120,
)
resp.raise_for_status()
print(resp.json()["choices"][0]["message"]["content"])
```

## Python (`openai`)

## Python (`openai`)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8900/v1",
    api_key="dummy",
)

resp = client.chat.completions.create(
    model="MiniMax-M2.7",
    messages=[{"role": "user", "content": "hi"}],
    extra_body={"session_id": "my-session"},  # optional: isolate conversation
)
print(resp.choices[0].message.content)
```
