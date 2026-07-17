# How to Secure a Local AI Agent with nanobot

# 如何使用 nanobot 安全地保护本地 AI 代理

This guide covers the practical controls to review before letting a nanobot
agent access files, shell commands, web fetch, chat apps, or remote users.

本指南涵盖了在让 nanobot 代理访问文件、Shell 命令、网络请求、聊天应用或远程用户之前，需要审查的实际控制措施。

## What you will build

## 你将要构建的内容

- a workspace-scoped agent setup
- narrow channel access
- safer secrets handling
- optional shell sandboxing on Linux

- 工作区作用域的代理设置
- 限制通道访问
- 更安全的密钥处理
- 可选的 Linux Shell 沙箱

## When to use this

## 何时使用此功能

Use this before exposing nanobot to teammates, chat apps, public networks, broad
web access, or unattended automations.

在向团队成员、聊天应用、公共网络、广泛网络访问或无人值守自动化暴露 nanobot 之前使用此功能。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

## Minimal working example

## 最小可用示例

Start with workspace restriction:

从工作区限制开始：

```json
{
  "tools": {
    "restrictToWorkspace": true,
    "exec": {
      "enable": true,
      "sandbox": "bwrap"
    }
  }
}
```

`bwrap` is Linux-only and requires bubblewrap. On macOS or Windows, keep
`restrictToWorkspace` enabled and review shell access carefully.

`bwrap` 仅支持 Linux，并需要 bubblewrap。在 macOS 或 Windows 上，请保持 `restrictToWorkspace` 启用，并仔细审查 Shell 访问权限。

## Production notes

## 生产环境注意事项

- Use environment variables for provider keys, bot tokens, and mailbox
  passwords.
- Keep one workspace per trust boundary.
- Prefer pairing for DM-capable chat apps, use narrow `allowFrom` lists only
  when static allowlists are intentional, and keep group policy mention-only at
  first.
- Bind WebUI, WebSocket, and API services to localhost unless remote access is
  intentional.

- 使用环境变量存储提供商密钥、机器人令牌和邮箱密码。
- 每个信任边界保持一个工作区。
- 对于支持 DM 的聊天应用，首选配对模式；仅在明确需要静态允许列表时使用狭窄的 `allowFrom` 列表，并且最初仅将组策略设置为仅提及。
- 除非远程访问是预期行为，否则将 WebUI、WebSocket 和 API 服务绑定到 localhost。

## Security notes

## 安全注意事项

- `restrictToWorkspace` is an application-level guard, not an OS sandbox.
- `tools.exec.enable: false` removes shell execution entirely.
- HTTP web fetch and HTTP MCP use SSRF protections by default.
- Adding broad `tools.ssrfWhitelist` ranges increases exposure.
- `allowFrom: ["*"]` bypasses pairing and means anyone who can reach that
  channel can talk to the bot.

- `restrictToWorkspace` 是应用级别的防护措施，而非操作系统沙箱。
- `tools.exec.enable: false` 会完全移除 Shell 执行能力。
- HTTP 网络请求和 HTTP MCP 默认使用 SSRF 防护。
- 添加广泛的 `tools.ssrfWhitelist` 范围会增加暴露风险。
- `allowFrom: ["*"]` 会绕过配对机制，意味着任何能访问该频道的人都可以与机器人对话。

## Troubleshooting

## 故障排查

- If a needed file cannot be read, confirm the active workspace path.
- If a shell command fails under `bwrap`, check whether the command needs files
  outside the sandbox.
- If local HTTP tools are blocked, review the SSRF whitelist and use a narrow
  CIDR.

- 如果无法读取所需的文件，请确认当前工作区路径。
- 如果 Shell 命令在 `bwrap` 下执行失败，请检查命令是否需要沙箱之外的文件。
- 如果本地 HTTP 工具被阻止，请审查 SSRF 白名单并使用狭窄的 CIDR。

## Related nanobot docs

## 相关 nanobot 文档

- [Configuration: Security](../configuration.md#security)
- [Pairing](../configuration.md#pairing)
- [Deployment](../deployment.md)
- [Chat Apps](../chat-apps.md)

- [配置：安全性](../configuration.md#security)
- [配对](../configuration.md#pairing)
- [部署](../deployment.md)
- [聊天应用](../chat-apps.md)
