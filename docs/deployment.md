# Deployment

# 部署

Use this page after `nanobot agent -m "Hello!"` works locally. Deployment keeps long-running surfaces online: WebUI, chat apps, heartbeat, Dream, cron jobs, and channel connections.

在使用 `nanobot agent -m "Hello!"` 在本地工作之后，使用此页面。部署保持长运行的服务在线：WebUI、聊天应用、心跳、Dream、计划任务和频道连接。

## Before You Deploy

## 部署前检查

Check these once before Docker, systemd, or LaunchAgent:

在 Docker、systemd 或 LaunchAgent 之前检查这些项：

| Check | Why it matters |
|---|---|
| `nanobot status` shows the expected config and workspace | Confirms the process will read the instance you meant to run |
| `nanobot agent -m "Hello!"` works | Proves install, config, provider, model, and workspace writes before adding a service layer |
| Secrets are in environment variables or protected config files | API keys, bot tokens, OAuth state, and chat credentials should not be world-readable |
| `~/.nanobot/` or your custom config/workspace path is persistent | Sessions, memory, channel login state, generated artifacts, and cron jobs live there |
| Channel access control is intentional | Use `allowFrom`, pairing, WebSocket `token`/`tokenIssueSecret`, or private test channels before exposing the bot |
| Ports are planned | Gateway health defaults to local-only `127.0.0.1:18790`; WebUI/WebSocket defaults to `8765`; `nanobot serve` defaults to `8900` |
| Logs are easy to reach | Use `docker compose logs`, `journalctl`, LaunchAgent log files, or `nanobot gateway --verbose` while diagnosing startup |

| 检查 | 为什么重要 |
|---|---|
| `nanobot status` 显示预期的配置和工作区 | 确认进程将读取您打算运行的主机实例 |
| `nanobot agent -m "Hello!"` 能正常工作 | 证明在添加服务层之前，安装、配置、提供商、模型和工作区写入都已成功 |
| 密钥位于环境变量或受保护的配置文件中 | API 密钥、机器人令牌、OAuth 状态和聊天凭据不应是全局可读的 |
| `~/.nanobot/` 或您自定义的配置/工作区路径是持久的 | 会话、内存、频道登录状态、生成的工件和计划任务都存储在那里 |
| 频道访问控制是有意的 | 在公开机器人之前，使用 `allowFrom`、配对、WebSocket `token`/`tokenIssueSecret` 或私有测试频道 |
| 端口已规划 | 网关健康检查默认为本地 `127.0.0.1:18790`；WebUI/WebSocket 默认为 `8765`；`nanobot serve` 默认为 `8900` |
| 日志易于访问 | 使用 `docker compose logs`、`journalctl`、LaunchAgent 日志文件或 `nanobot gateway --verbose` 进行启动诊断 |

Restart the deployed process after editing `config.json`. Long-running processes read config at startup.

编辑 `config.json` 后重启已部署的进程。长运行进程在启动时读取配置。

## Choose a Runtime

## 选择运行时

| Runtime | Use it for | State location | Useful first command |
|---|---|---|---|
| Docker Compose | Repeatable container runs on Linux servers or workstations | Bind-mount `~/.nanobot` to `/home/nanobot/.nanobot` | `docker compose run --rm nanobot-cli agent -m "Hello!"` |
| Docker CLI | Manual container testing or small one-off hosts | Bind-mount `~/.nanobot` to `/home/nanobot/.nanobot` | `docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot status` |
| systemd user service | Linux user-level gateway that restarts automatically | Host user's `~/.nanobot` unless you pass explicit paths | `systemctl --user status nanobot-gateway` |
| macOS LaunchAgent | macOS gateway that starts after login | Host user's `~/.nanobot` unless the plist passes explicit paths | `launchctl list | grep ai.nanobot.gateway` |

| 运行时 | 用于 | 状态位置 | 有用的第一条命令 |
|---|---|---|---|
| Docker Compose | Linux 服务器或工作站上的可重复容器运行 | 绑定挂载 `~/.nanobot` 到 `/home/nanobot/.nanobot` | `docker compose run --rm nanobot-cli agent -m "Hello!"` |
| Docker CLI | 手动容器测试或小型一次性主机 | 绑定挂载 `~/.nanobot` 到 `/home/nanobot/.nanobot` | `docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot status` |
| systemd 用户服务 | Linux 用户级网关，自动重启 | 主用户的 `~/.nanobot`，除非您传递了显式路径 | `systemctl --user status nanobot-gateway` |
| macOS LaunchAgent | 登录后启动的 macOS 网关 | 主用户的 `~/.nanobot`，除非 plist 传递了显式路径 | `launchctl list | grep ai.nanobot.gateway` |

## Docker

## Docker

> [!TIP]
> The `-v ~/.nanobot:/home/nanobot/.nanobot` flag mounts your local config directory into the container, so your config and workspace persist across container restarts.
> The container runs as the non-root user `nanobot` (UID 1000) and reads config from `/home/nanobot/.nanobot`. Always mount your host config directory to `/home/nanobot/.nanobot`, not `/root/.nanobot`.
> If you get **Permission denied**, fix ownership on the host first: `sudo chown -R 1000:1000 ~/.nanobot`, or pass `--user $(id -u):$(id -g)` to match your host UID. Podman users can use `--userns=keep-id` instead.
>
> [!IMPORTANT]
> Official Docker usage currently means building from this repository with the included `Dockerfile`. Docker Hub images under third-party namespaces are not maintained or verified by HKUDS/nanobot; do not mount API keys or bot tokens into them unless you trust the publisher.

> [!TIP]
> `-v ~/.nanobot:/home/nanobot/.nanobot` 标志将您的本地配置目录挂载到容器中，因此您的配置和工作区会在容器重启后持久存在。
> 容器以非 root 用户 `nanobot`（UID 1000）运行并从 `/home/nanobot/.nanobot` 读取配置。请务必将主机配置目录挂载到 `/home/nanobot/.nanobot`，而不是 `/root/.nanobot`。
> 如果您收到 **Permission denied**，请先在主机上修复权限：`sudo chown -R 1000:1000 ~/.nanobot`，或者传递 `--user $(id -u):$(id -g)` 以匹配您的主机 UID。Podman 用户可以使用 `--userns=keep-id` 替代。
>
> [!IMPORTANT]
> 官方 Docker 用法目前意味着使用此仓库附带的 `Dockerfile` 构建镜像。第三方命名空间下的 Docker Hub 镜像未由 HKUDS/nanobot 维护或验证；除非您信任发布者，否则不要将 API 密钥或机器人令牌挂载到这些镜像中。

> [!IMPORTANT]
> The gateway and WebSocket channel default to `host: "127.0.0.1"` in `config.json` (set in `nanobot/config/schema.py`). Docker `-p` port forwarding cannot reach a container's loopback interface, so for the host or LAN to reach the exposed ports you must set both binds to `0.0.0.0` in `~/.nanobot/config.json` before starting the container. To serve the bundled WebUI from Docker, bind the WebSocket channel externally and protect bootstrap with a secret:
>
> ```json
> {
>   "gateway": { "host": "0.0.0.0" },
>   "channels": {
>     "websocket": {
>       "host": "0.0.0.0",
>       "port": 8765,
>       "tokenIssueSecret": "your-secret-here"
>     }
>   }
> }
> ```
>
> When the WebSocket `host` is `0.0.0.0`, the channel refuses to start unless `token` or `tokenIssueSecret` is also configured. See [`webui.md#lan-access`](./webui.md#lan-access) for details.
> The gateway health route itself is intentionally minimal and unauthenticated. When the
> container binds it to `0.0.0.0`, publish port `18790` to host loopback only; place any
> remotely monitored health endpoint behind a firewall or reverse proxy. If another host
> must probe it directly, replace `127.0.0.1` in the port mapping with a trusted host
> interface and restrict inbound traffic to the monitoring system.

> [!IMPORTANT]
> 网关和 WebSocket 频道在 `config.json` 中默认为 `host: "127.0.0.1"`（在 `nanobot/config/schema.py` 中设置）。Docker `-p` 端口转发无法到达容器的回环接口，因此要使主机或 LAN 访问暴露的端口，您必须在启动容器前在 `~/.nanobot/config.json` 中将两者的绑定设置为 `0.0.0.0`。要从 Docker 提供捆绑的 WebUI，请在外部绑定 WebSocket 频道，并使用秘密保护引导程序：
>
> ```json
> {
>   "gateway": { "host": "0.0.0.0" },
>   "channels": {
>     "websocket": {
>       "host": "0.0.0.0",
>       "port": 8765,
>       "tokenIssueSecret": "your-secret-here"
>     }
>   }
> }
> ```
>
> 当 WebSocket `host` 为 `0.0.0.0` 时，除非还配置了 `token` 或 `tokenIssueSecret`，否则频道将拒绝启动。有关详细信息，请参阅 [`webui.md#lan-access`](./webui.md#lan-access)。
> 网关健康路由本身是故意保持最小和未认证的。当
> 容器将其绑定到 `0.0.0.0` 时，仅将端口 `18790` 发布到主机回环；将任何
> 远程监控的健康端点放在防火墙或反向代理后面。如果另一台主机
> 必须直接探测它，请在端口映射中用可信的主机
> 接口替换 `127.0.0.1`，并将传入流量限制为监控系统。

### Docker Compose

### Docker Compose

```bash
docker compose run --rm nanobot-cli onboard   # first-time setup
vim ~/.nanobot/config.json                     # add API keys
docker compose up -d nanobot-gateway           # start gateway
```

```bash
docker compose run --rm nanobot-cli agent -m "Hello!"   # run CLI
docker compose logs -f nanobot-gateway                   # view logs
docker compose down                                      # stop
```

### Docker

### Docker

```bash
# Build the image
docker build -t nanobot .

# Initialize config (first time only)
docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot onboard

# Edit config on host to add API keys
vim ~/.nanobot/config.json

# Run gateway (connects to enabled channels, e.g. Telegram/Discord/Mochat).
# Mirrors the security caps and port mappings declared in docker-compose.yml:
#   - `--cap-drop ALL --cap-add SYS_ADMIN` + unconfined apparmor/seccomp are required
#     when `tools.exec.sandbox: "bwrap"` is enabled (bwrap needs CAP_SYS_ADMIN for
#     user namespaces). Without them, `bwrap` exits with `clone3: Operation not permitted`.
#   - `-p 8765:8765` exposes the WebSocket channel / WebUI alongside the gateway health
#     endpoint on 18790.
docker run \
  --cap-drop ALL --cap-add SYS_ADMIN \
  --security-opt apparmor=unconfined \
  --security-opt seccomp=unconfined \
  -v ~/.nanobot:/home/nanobot/.nanobot \
  -p 127.0.0.1:18790:18790 -p 8765:8765 \
  nanobot gateway

# Or run a single command
docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot agent -m "Hello!"
docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot status
```

## Linux Service

## Linux 服务

Run the gateway as a systemd user service so it starts automatically and restarts on failure.

将网关作为 systemd 用户服务运行，以便它自动启动并在故障时重启。

Preview the generated unit first:

先预览生成的单元文件：

```bash
nanobot gateway install-service --manager systemd --dry-run
```

Install, enable, and start it:

安装、启用并启动它：

```bash
nanobot gateway install-service --manager systemd
```

For a custom instance, pass the same config/workspace selector you use to run the gateway:

对于自定义实例，传递与运行网关时相同的配置/工作区选择器：

```bash
nanobot gateway install-service \
  --manager systemd \
  --name nanobot-telegram \
  --config ~/.nanobot-telegram/config.json \
  --workspace ~/.nanobot-telegram/workspace
```

Common operations:

常用操作：

```bash
systemctl --user status nanobot-gateway        # check status
systemctl --user restart nanobot-gateway       # restart after config changes
journalctl --user -u nanobot-gateway -f        # follow logs
nanobot gateway uninstall-service --manager systemd
```

The installer writes `~/.config/systemd/user/nanobot-gateway.service`, runs
`systemctl --user daemon-reload`, enables the unit, and restarts it. It uses the
current Python executable with `python -m nanobot gateway --foreground`, so the
service runs in the same environment you used to install nanobot.

安装程序会写入 `~/.config/systemd/user/nanobot-gateway.service`，运行
`systemctl --user daemon-reload`，启用该单元并重启它。它使用当前
的 Python 可执行文件配合 `python -m nanobot gateway --foreground`，因此该
服务在与您用于安装 nanobot 的相同环境中运行。

> **Note:** User services only run while you are logged in. To keep the gateway running after logout, enable lingering:
>
> ```bash
> loginctl enable-linger $USER
> ```

> **注意：** 用户服务仅在您登录时运行。要使网关在注销后继续运行，请启用 lingering：
>
> ```bash
> loginctl enable-linger $USER
> ```

## macOS LaunchAgent

## macOS LaunchAgent

Use a LaunchAgent when you want `nanobot gateway` to stay online after you log in, without keeping a terminal open.

当您希望 `nanobot gateway` 在您登录后保持在线，而又不保持终端打开时，请使用 LaunchAgent。

Preview the generated plist first:

先预览生成的 plist 文件：

```bash
nanobot gateway install-service --manager launchd --dry-run
```

Install, load, enable, and start it:

安装、加载、启用并启动它：

```bash
nanobot gateway install-service --manager launchd
```

For a custom instance:

对于自定义实例：

```bash
nanobot gateway install-service \
  --manager launchd \
  --name nanobot-telegram \
  --config ~/.nanobot-telegram/config.json \
  --workspace ~/.nanobot-telegram/workspace
```

Common operations:

常见操作：

```bash
launchctl list | grep ai.nanobot.gateway
launchctl kickstart -k gui/$(id -u)/ai.nanobot.gateway
nanobot gateway uninstall-service --manager launchd
```

The installer writes `~/Library/LaunchAgents/ai.nanobot.gateway.plist`, uses the
current Python executable with `python -m nanobot gateway --foreground`, and
writes LaunchAgent logs under `~/.nanobot/logs/`.

安装程序会写入 `~/Library/LaunchAgents/ai.nanobot.gateway.plist`，使用当前的 Python 可执行文件并通过 `python -m nanobot gateway --foreground` 运行，并将 LaunchAgent 日志写入 `~/.nanobot/logs/` 下。

> **Note:** if startup fails with "address already in use", stop the manually started `nanobot gateway` process first.

> **注意：** 如果启动失败并出现 "address already in use"，请先停止手动启动的 `nanobot gateway` 进程。
