# How to Run a Self-Hosted AI Agent with nanobot

# 如何使用 nanobot 运行自托管 AI 代理

This guide sets up nanobot as a self-hosted AI agent runtime on your own
machine or server. The result is a gateway process that can serve the WebUI,
chat apps, automations, and API integrations.

本指南将 nanobot 设置为您自己机器或服务器上的自托管 AI 代理运行时。结果是一个网关进程，可以提供 WebUI、聊天应用、自动化和 API 集成服务。

## What you will build

## 您将构建什么

- a nanobot config and workspace under your control
- a model provider connected through `config.json`
- a long-running `nanobot gateway`
- optional browser, chat app, and API access

- 您控制下的 nanobot 配置和工作空间
- 通过 `config.json` 连接的模型提供商
- 长期运行的 `nanobot gateway`
- 可选的浏览器、聊天应用和 API 访问

## When to use this

## 何时使用此方式

Use this path when you want local or server-side ownership of the agent process,
workspace files, memory files, and provider keys. It is also the right path when
the agent must keep running after one terminal command finishes.

当您希望对代理进程、工作空间文件、内存文件和提供商密钥拥有本地或服务器端的所有权时，使用此方式。当代理必须在单个终端命令完成后仍需保持运行时，这也是正确的路径。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

Complete the CLI check before deploying the gateway. A deployment problem is
much easier to debug after the provider and model are known to work.

在部署网关之前，请完成 CLI 检查。在提供商和模型已知可正常工作后，调试部署问题要容易得多。

## Minimal working example

## 最小化可用示例

For chat apps, automations, and WebSocket delivery, start the gateway:

对于聊天应用、自动化和 WebSocket 交付，请启动网关：

```bash
nanobot gateway
```

For the browser surface, use the WebUI launcher instead. It can start and manage
the local gateway for you:

对于浏览器界面，请改用 WebUI 启动器。它可以为您启动和管理本地网关：

```bash
nanobot webui
```

Or connect a channel in `~/.nanobot/config.json`, then keep the same gateway
process running for messages.

或者在 `~/.nanobot/config.json` 中连接一个频道，然后保持同一个网关进程运行以处理消息。

## Production notes

## 生产环境说明

- Use Docker, systemd, or a macOS LaunchAgent when the process should survive
  terminal exits.
- Give every deployed instance a distinct config path, workspace path, and port
  set.
- Keep secrets in environment variables and start the service from the same
  environment.
- Use health checks against the gateway or API process, not chat app delivery as
  the only signal.

- 当进程需要在终端退出后继续运行时，请使用 Docker、systemd 或 macOS LaunchAgent。
- 为每个部署实例配置一个独特的配置路径、工作空间路径和端口组合。
- 将密钥保存在环境变量中，并从相同的环境中启动服务。
- 使用针对网关或 API 进程的健康检查，而不是仅以聊天应用交付作为唯一信号。

## Security notes

## 安全说明

- Bind local-only services to `127.0.0.1` unless you intentionally expose them.
- Set an API key before binding the OpenAI-compatible API to a public interface.
- Prefer pairing for DM-capable chat apps, and keep any static `allowFrom`
  allowlists strict.
- Enable `tools.restrictToWorkspace`; on Linux, use the bubblewrap sandbox for
  shell execution.

- 除非有意暴露，否则将仅本地服务绑定到 `127.0.0.1`。
- 在将 OpenAI 兼容 API 绑定到公共接口之前，请设置 API 密钥。
- 优先为支持 DM（直接消息）的聊天应用进行配对，并严格保持任何静态 `allowFrom` 允许列表。
- 启用 `tools.restrictToWorkspace`；在 Linux 上，为 shell 执行使用 bubblewrap 沙箱。

## Troubleshooting

## 故障排除

- Run `nanobot status` with the same `--config` and `--workspace` flags used by
  the service.
- Run `nanobot gateway --verbose` while debugging channel startup.
- Check port conflicts if the WebUI, WebSocket channel, or API endpoint fails to
  bind.

- 使用服务使用的相同 `--config` 和 `--workspace` 标志运行 `nanobot status`。
- 在调试频道启动时运行 `nanobot gateway --verbose`。
- 如果 WebUI、WebSocket 频道或 API 端点无法绑定，请检查端口冲突。

## Related nanobot docs

## 相关 nanobot 文档

- [Deployment](../deployment.md)
- [Multiple Instances](../multiple-instances.md)
- [Configuration](../configuration.md)
- [Chat Apps](../chat-apps.md)
- [OpenAI-Compatible API](../openai-api.md)

- [部署](../deployment.md)
- [多实例](../multiple-instances.md)
- [配置](../configuration.md)
- [聊天应用](../chat-apps.md)
- [OpenAI 兼容 API](../openai-api.md)
