# How to Configure MCP Tools in nanobot

# 如何在 nanobot 中配置 MCP 工具

This guide adds an MCP server to nanobot so the agent can use external tools
through the Model Context Protocol.

本指南将一个 MCP 服务器添加到 nanobot，以便代理能够通过模型上下文协议使用外部工具。

## What you will build

## 你将构建的内容

- a working nanobot agent
- one MCP integration configured through Apps or `~/.nanobot/config.json`
- a restricted set of MCP tools exposed to the model

- 一个可运行的 nanobot 代理
- 通过 Apps 或 `~/.nanobot/config.json` 配置的一个 MCP 集成
- 限定的一组 MCP 工具，供模型使用

## When to use this

## 何时使用

Use MCP when the capability you need already exists as an MCP server, or when
you want external tools to be managed outside nanobot core.

当所需功能已存在为 MCP 服务器时，或当你希望外部工具由 nanobot 核心之外管理时，请使用 MCP。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

Install the MCP server runtime separately. Many examples use `npx`, `uvx`, or a
remote HTTP endpoint.

请单独安装 MCP 服务器运行时。许多示例使用 `npx`、`uvx` 或远程 HTTP 端点。

## Minimal working example

## 最小可用示例

For local interactive setup:

对于本地交互式设置：

1. Run `nanobot webui` and open **Apps**.
2. Choose a known integration preset, or add a custom stdio, HTTP, or SSE server.
3. Limit the enabled tools when the server exposes more than the task needs.
4. Save and restart when prompted.
5. Mention the integration with `@` in the next message and ask for a small test action.

1. 运行 `nanobot webui` 并打开 **Apps**。
2. 选择一个已知的集成预设，或添加自定义的 stdio、HTTP 或 SSE 服务器。
3. 当服务器暴露的工具多于任务所需时，限制已启用的工具。
4. 按提示保存并重启。
5. 在下一条消息中使用 `@` 提及集成，并要求执行一个小测试操作。

For manual or deployment-managed config, add this to `~/.nanobot/config.json`:

对于手动或由部署管理的配置，请将以下内容添加到 `~/.nanobot/config.json`：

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

Restart nanobot and ask a question that requires the MCP tool.

重启 nanobot 并询问一个需要 MCP 工具的问题。

## Production notes

## 生产环境注意事项

- Prefer `enabledTools` over exposing every tool by default.
- Use `toolTimeout` for slow MCP operations.
- Use HTTP MCP only for endpoints you trust.
- Keep MCP server commands stable and versioned in deployment docs or scripts.

- 优先使用 `enabledTools`，而不是默认暴露所有工具。
- 对缓慢的 MCP 操作使用 `toolTimeout`。
- 仅对值得信任的端点使用 HTTP MCP。
- 保持 MCP 服务器命令稳定，并在部署文档或脚本中版本化。

## Security notes

## 安全注意事项

- Stdio MCP starts a local process; review the command before enabling it.
- HTTP/SSE MCP uses nanobot's SSRF guard.
- Allow private HTTP MCP hosts only with narrow `tools.ssrfWhitelist` CIDRs.
- Do not place secrets in command arguments when environment variables or
  headers can be used.

- Stdio MCP 会启动本地进程；在启用前请审查命令。
- HTTP/SSE MCP 使用 nanobot 的 SSRF 保护机制。
- 仅在窄范围 `tools.ssrfWhitelist` CIDR 允许的情况下，才允许私有的 HTTP MCP 主机。
- 当可以使用环境变量或头信息时，不要将机密信息放在命令参数中。

## Troubleshooting

## 故障排查

- Run the MCP command outside nanobot first.
- Start `nanobot gateway --verbose` and inspect tool registration logs.
- If an HTTP MCP URL is blocked, check whether it points to loopback or a
  private address that needs explicit allowlisting.

- 首先在 nanobot 外运行 MCP 命令。
- 启动 `nanobot gateway --verbose` 并检查工具注册日志。
- 如果 HTTP MCP URL 被阻止，请检查它是否指向回环地址或需要显式列入白名单的私有地址。

## Related nanobot docs

## 相关 nanobot 文档

- [MCP tools for AI agents](./mcp-tools-for-ai-agents.md)
- [Configuration: MCP](../configuration.md#mcp-model-context-protocol)
- [Security](../configuration.md#security)

- [适用于 AI 代理的 MCP 工具](./mcp-tools-for-ai-agents.md)
- [配置：MCP](../configuration.md#mcp-model-context-protocol)
- [安全](../configuration.md#security)
