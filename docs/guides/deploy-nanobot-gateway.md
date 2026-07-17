# How to Deploy a Long-Running nanobot AI Agent Gateway

# 如何部署一个长运行的 nanobot AI 代理网关

The nanobot gateway is the long-running self-hosted AI agent process that keeps
WebUI sessions, chat apps, automations, local triggers, heartbeat jobs, Dream,
and WebSocket delivery online.

nanobot 网关是一个长期运行的自我托管 AI 代理进程，它确保 WebUI 会话、聊天应用、自动化、本地触发器、心跳作业、Dream 和 WebSocket 传输始终在线。

## What you will build

## 你将构建的内容

- a verified nanobot config
- a gateway process
- a service or container deployment path with Docker, systemd, or macOS
  LaunchAgent

- 一个经过验证的 nanobot 配置
- 一个网关进程
- 使用 Docker、systemd 或 macOS LaunchAgent 的服务或容器部署路径

## When to use this

## 何时使用

Use this when nanobot should keep running after a single CLI turn. Chat apps,
browser sessions, background automations, local triggers, and server-side
integrations all depend on a live gateway.

当 nanobot 应在单次 CLI 操作后继续运行时使用。聊天应用、浏览器会话、后台自动化、本地触发器和服务器端集成都依赖于一个活动的网关。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot status
nanobot agent -m "Hello!"
```

## Minimal working example

## 最小化工作示例

Run the gateway in the foreground:

在前台运行网关：

```bash
nanobot gateway
```

For WebUI background usage:

用于 WebUI 后台使用：

```bash
nanobot webui --background
nanobot gateway status
nanobot gateway logs
```

## Production notes

## 生产说明

- Docker Compose is the most repeatable Linux container path.
- systemd user services are useful for Linux user-level gateway deployments.
- macOS LaunchAgent keeps the gateway alive after login.
- Persist config, workspace, sessions, memory files, channel login state, and
  generated artifacts.
- Restart the gateway after editing `config.json`.

- Docker Compose 是 Linux 容器最可重复的路径。
- systemd 用户服务对于 Linux 用户级网关部署很有用。
- macOS LaunchAgent 可在登录后保持网关运行。
- 持久化配置、工作区、会话、记忆文件、通道登录状态以及生成的工件。
- 编辑 `config.json` 后重启网关。

## Security notes

## 安全说明

- Plan ports before exposing services. Gateway health defaults to `18790`,
  WebUI/WebSocket defaults to `8765`, and `nanobot serve` defaults to `8900`.
- Bind externally only when you have configured tokens or API keys.
- Keep chat access control intentional before deploying.
- Use Docker or Linux sandboxing when shell tools are enabled for unattended
  work.

- 在暴露服务前规划端口。网关健康检查默认为 `18790`，WebUI/WebSocket 默认为 `8765`，而 `nanobot serve` 默认为 `8900`。
- 仅在配置了令牌或 API 密钥时才进行外部绑定。
- 在部署前确保聊天访问控制合乎预期。
- 对于无人值守工作，当 shell 工具启用时，请使用 Docker 或 Linux 沙箱。

## Troubleshooting

## 故障排除

- Use the same `--config` and `--workspace` flags for status checks and service
  startup.
- Check logs with `docker compose logs`, `journalctl`, LaunchAgent logs, or
  `nanobot gateway --verbose`.
- If Docker port publishing does not work, confirm the service is not bound only
  to container loopback.

- 对状态检查和服务启动使用相同的 `--config` 和 `--workspace` 标志。
- 使用 `docker compose logs`、`journalctl`、LaunchAgent 日志或 `nanobot gateway --verbose` 检查日志。
- 如果 Docker 端口发布不工作，请确认服务未仅绑定到容器环回地址。

## Related nanobot docs

## 相关 nanobot 文档

- [Deployment](../deployment.md)
- [Multiple Instances](../multiple-instances.md)
- [Configuration](../configuration.md)

- [部署](../deployment.md)
- [多实例](../multiple-instances.md)
- [配置](../configuration.md)
