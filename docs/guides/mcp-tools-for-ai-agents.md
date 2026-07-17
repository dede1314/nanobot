# How to Add MCP Tools to an AI Agent with nanobot

# 如何使用 nanobot 向 AI 代理添加 MCP 工具

nanobot can connect MCP servers and expose their tools to the agent alongside
built-in file, shell, web, cron, image generation, and subagent tools.

nanobot 可以连接 MCP 服务器，并将其工具暴露给代理，同时包括内置的文件、Shell、Web、Cron、图像生成和子代理工具。

## What you will build

## 你将构建什么

- a working nanobot agent
- one MCP server configured in `config.json`
- a restricted set of tools available to the model

- 一个可运行的 nanobot 代理
- 在 `config.json` 中配置的一个 MCP 服务器
- 模型可用的受限工具集

## When to use this

## 何时使用

Use MCP when a tool already exists as an MCP server, when another application
publishes an MCP adapter, or when you want a clean boundary between nanobot and
external tool logic.

当工具已作为 MCP 服务器存在，或另一个应用程序
发布了 MCP 适配器，或你希望在 nanobot 和
外部工具逻辑之间建立清晰的边界时，请使用 MCP。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

Install the MCP server's own runtime separately. For example, many local MCP
servers use `npx` or `uvx`.

单独安装 MCP 服务器的运行时。例如，许多本地 MCP
服务器使用 `npx` 或 `uvx`。

## Minimal working example

## 最小化工作示例

Add a stdio MCP server to `~/.nanobot/config.json`:

将 stdio MCP 服务器添加到 `~/.nanobot/config.json`：

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"],
        "enabledTools": ["read_file"]
      }
    }
  }
}
```

Restart nanobot, then ask a question that needs the MCP tool.

重启 nanobot，然后询问需要 MCP 工具的问题。

## Production notes

## 生产环境注意事项

- Use `enabledTools` to expose only the tools the agent actually needs.
- Set `toolTimeout` for slow MCP servers.
- Prefer stdio MCP for local tools and HTTP MCP for trusted remote services.
- Keep MCP server install/update steps outside nanobot config when possible.

- 使用 `enabledTools` 仅暴露代理实际需要的工具。
- 为慢速 MCP 服务器设置 `toolTimeout`。
- 本地工具优先使用 stdio MCP，可信远程服务优先使用 HTTP MCP。
- 尽可能将 MCP 服务器的安装/更新步骤放在 nanobot 配置之外。

## Security notes

## 安全注意事项

- HTTP/SSE MCP URLs use the same SSRF guard as web fetch.
- Local/private HTTP endpoints require an explicit `tools.ssrfWhitelist` entry.
- Stdio MCP servers run local processes; review their command and arguments.
- Do not pass secrets in command-line args when environment variables or headers
  are available.

- HTTP/SSE MCP URL 使用与 Web fetch 相同的 SSRF 防护。
- 本地/私有 HTTP 端点需要显式的 `tools.ssrfWhitelist` 条目。
- Stdio MCP 服务器运行本地进程；请审查其命令和参数。
- 当环境变量或头部可用时，请勿在命令行参数中传递密钥。

## Troubleshooting

## 故障排查

- Start `nanobot gateway --verbose` and check MCP startup logs.
- Confirm the MCP command works by itself before debugging nanobot.
- If an HTTP MCP server is blocked, review the SSRF whitelist and use a narrow
  host CIDR.

- 启动 `nanobot gateway --verbose` 并检查 MCP 启动日志。
- 在排查 nanobot 之前，先确认 MCP 命令本身可以运行。
- 如果 HTTP MCP 服务器被阻止，请审查 SSRF 白名单并使用较窄的主机 CIDR。

## Related nanobot docs

## 相关 nanobot 文档

- [Configure MCP tools](./configure-mcp-tools.md)
- [Configuration: MCP](../configuration.md#mcp-model-context-protocol)
- [Security](../configuration.md#security)

- [配置 MCP 工具](./configure-mcp-tools.md)
- [配置：MCP](../configuration.md#mcp-model-context-protocol)
- [安全](../configuration.md#security)
