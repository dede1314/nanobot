# How to Run an OpenAI-Compatible Agent API with nanobot

# 如何运行一个 OpenAI 兼容的 Agent API

nanobot can expose a local OpenAI-compatible endpoint behind
`/v1/chat/completions`. This lets existing OpenAI-style clients talk to a
tool-using nanobot agent instead of a raw model.

nanobot 可以在 `/v1/chat/completions` 后面暴露一个本地 OpenAI 兼容的端点。这可以让现有的 OpenAI 风格的客户端与一个工具使用的 nanobot agent 通信，而不是与原始模型通信。

## What you will build

## 你将构建什么

- a working nanobot agent
- a local API server on `127.0.0.1:8900`
- a `/v1/chat/completions` request
- optional session isolation with `session_id`

- 一个工作的 nanobot agent
- `127.0.0.1:8900` 上的本地 API 服务器
- 一个 `/v1/chat/completions` 请求
- 使用 `session_id` 进行可选的会话隔离

## When to use this

## 何时使用

Use this when an existing client, another language, or a separate process
already knows how to call an OpenAI-compatible API. Use the Python SDK when you
want in-process access to sessions, memory, runtime helpers, and hooks.

当一个现有的客户端、另一种语言或一个单独的进程已经知道如何调用 OpenAI 兼容 API 时使用。当您想要对会话、内存、运行时辅助工具和钩子进行进程内访问时，请使用 Python SDK。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot plugins enable api
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

## Minimal working example

## 最小工作示例

Start the API server:

启动 API 服务器：

```bash
nanobot serve
```

Call the chat endpoint:

调用聊天端点：

```bash
curl http://127.0.0.1:8900/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "hi"}],
    "session_id": "demo"
  }'
```

## Production notes

## 生产注意事项

- Pass `session_id` to isolate users, jobs, or workflows.
- Streaming uses Server-Sent Events when `stream` is `true`.
- `/v1/models` reports the fixed model surface expected by compatible clients.
- File uploads are supported through JSON base64 or multipart form data.

- 将 `session_id` 传递以隔离用户、作业或工作流。
- 当 `stream` 为 `true` 时，流式传输使用服务器发送事件 (Server-Sent Events)。
- `/v1/models` 向兼容的客户端报告兼容客户端期望的固定模型表面。
- 文件上传通过 JSON base64 或 multipart 表单数据支持。

## Security notes

## 安全注意事项

- Local `127.0.0.1` usage does not require an API key.
- If `api.host` is `0.0.0.0` or `::`, configure `api.apiKey` before startup.
- Treat the API as agent access, not just model access: tools and workspace
  permissions still matter.

- 本地 `127.0.0.1` 使用不需要 API 密钥。
- 如果 `api.host` 是 `0.0.0.0` 或 `::`，请在启动前配置 `api.apiKey`。
- 将 API 视为 agent 访问，而不仅仅是模型访问：工具和工作区权限仍然很重要。

## Troubleshooting

## 故障排除

- If `/v1/chat/completions` fails, test `nanobot agent -m "Hello!"` first.
- If remote clients cannot connect, check `api.host`, `api.port`, firewall, and
  API key configuration.
- If sessions mix together, pass unique `session_id` values.

- 如果 `/v1/chat/completions` 失败，请先测试 `nanobot agent -m "Hello!"`。
- 如果远程客户端无法连接，请检查 `api.host`、`api.port`、防火墙和 API 密钥配置。
- 如果会话混在一起，请传递唯一的 `session_id` 值。

## Related nanobot docs

## 相关 nanobot 文档

- [Nanobot OpenAI-Compatible API](../openai-api.md)
- [Python SDK](../python-sdk.md)
- [Configuration](../configuration.md)
- [Deployment](../deployment.md)

- [Nanobot OpenAI 兼容 API](../openai-api.md)
- [Python SDK](../python-sdk.md)
- [配置](../configuration.md)
- [部署](../deployment.md)
