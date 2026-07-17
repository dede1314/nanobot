# Multiple Instances

# 多个实例

Run multiple nanobot instances simultaneously with separate configs and runtime data. Use `--config` as the main entrypoint. Optionally pass `--workspace` during `onboard` when you want to initialize or update the saved workspace for a specific instance.

同时运行多个 nanobot 实例，分别使用不同的配置和运行时数据。使用 `--config` 作为主要入口点。可选地，在 `onboard` 期间传递 `--workspace`，以便为特定实例初始化或更新保存的工作区。

## Quick Start

## 快速开始

If you want each instance to have its own dedicated workspace from the start, pass both `--config` and `--workspace` during onboarding.

如果您希望每个实例从一开始就拥有自己专用的工作区，请在 onboarding 期间同时传递 `--config` 和 `--workspace`。

**Initialize instances:**

**初始化实例：**

```bash
# Create separate instance configs and workspaces
nanobot onboard --config ~/.nanobot-telegram/config.json --workspace ~/.nanobot-telegram/workspace
nanobot onboard --config ~/.nanobot-discord/config.json --workspace ~/.nanobot-discord/workspace
nanobot onboard --config ~/.nanobot-feishu/config.json --workspace ~/.nanobot-feishu/workspace
```

**Configure each instance:**

**配置每个实例：**

Edit `~/.nanobot-telegram/config.json`, `~/.nanobot-discord/config.json`, etc. with different channel settings. The workspace you passed during `onboard` is saved into each config as that instance's default workspace.

使用不同的频道设置编辑 `~/.nanobot-telegram/config.json`、`~/.nanobot-discord/config.json` 等。您在 `onboard` 期间传递的工作区将保存到每个配置中，作为该实例的默认工作区。

**Run instances:**

**运行实例：**

```bash
# Check one instance before starting it
nanobot status --config ~/.nanobot-telegram/config.json

# Instance A - Telegram bot
nanobot gateway --config ~/.nanobot-telegram/config.json

# Instance B - Discord bot
nanobot gateway --config ~/.nanobot-discord/config.json

# Instance C - Feishu bot with custom port
nanobot gateway --config ~/.nanobot-feishu/config.json --port 18792
```

## Path Resolution

## 路径解析

When using `--config`, nanobot derives its runtime data directory from the config file location. The workspace still comes from `agents.defaults.workspace` unless you override it with `--workspace`.

当使用 `--config` 时，nanobot 从配置文件位置派生其运行时数据目录。工作区仍来自 `agents.defaults.workspace`，除非您使用 `--workspace` 进行覆盖。

To open a CLI session against one of these instances locally:

要在本地针对这些实例之一打开 CLI 会话：

```bash
nanobot agent -c ~/.nanobot-telegram/config.json -m "Hello from Telegram instance"
nanobot agent -c ~/.nanobot-discord/config.json -m "Hello from Discord instance"

# Open the browser workbench for a specific instance
nanobot webui -c ~/.nanobot-telegram/config.json

# Optional one-off workspace override
nanobot agent -c ~/.nanobot-telegram/config.json -w /tmp/nanobot-telegram-test
```

> `nanobot agent` starts a local CLI agent using the selected workspace/config. It does not attach to or proxy through an already running `nanobot gateway` process.

> `nanobot agent` 使用选定的工作区/配置启动本地 CLI 代理。它不附加到或代理到已运行的 `nanobot gateway` 进程。

| Component | Resolved From | Example |
|-----------|---------------|---------|
| **Config** | `--config` path | `~/.nanobot-A/config.json` |
| **Workspace** | `--workspace` or config | `~/.nanobot-A/workspace/` |
| **Cron Jobs** | workspace directory | `~/.nanobot-A/workspace/cron/` |
| **Media / runtime state** | config directory | `~/.nanobot-A/media/` |

| 组件 | 解析来源 | 示例 |
|-----------|---------------|---------|
| **Config** | `--config` 路径 | `~/.nanobot-A/config.json` |
| **Workspace** | `--workspace` 或 config | `~/.nanobot-A/workspace/` |
| **Cron Jobs** | 工作区目录 | `~/.nanobot-A/workspace/cron/` |
| **Media / runtime state** | 配置目录 | `~/.nanobot-A/media/` |

## How It Works

## 工作原理

- `--config` selects which config file to load
- By default, the workspace comes from `agents.defaults.workspace` in that config
- If you pass `--workspace`, it overrides the workspace from the config file

- `--config` 选择要加载的配置文件
- 默认情况下，工作区来自该配置中的 `agents.defaults.workspace`
- 如果您传递了 `--workspace`，它将覆盖配置文件中的工作区

## Minimal Setup

## 最小化设置

1. Copy your base config into a new instance directory.
2. Set a different `agents.defaults.workspace` for that instance.
3. Start the instance with `--config`.

1. 将您的基配置复制到新的实例目录。
2. 为该实例设置不同的 `agents.defaults.workspace`。
3. 使用 `--config` 启动实例。

Example config fragment:

配置片段示例：

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.nanobot-telegram/workspace"
    }
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  },
  "gateway": {
    "host": "127.0.0.1",
    "port": 18790
  }
}
```

The copied base config can keep using the same `modelPresets` and `agents.defaults.modelPreset`. If this instance needs a different model, add another preset and set `agents.defaults.modelPreset` to that preset name.

复制的基配置可以继续使用相同的 `modelPresets` 和 `agents.defaults.modelPreset`。如果此实例需要使用不同的模型，请添加另一个预设并将 `agents.defaults.modelPreset` 设置为该预设名称。

Start separate instances:

启动独立的实例：

```bash
nanobot status --config ~/.nanobot-telegram/config.json
nanobot gateway --config ~/.nanobot-telegram/config.json
nanobot gateway --config ~/.nanobot-discord/config.json
```

Each gateway instance also exposes a lightweight HTTP health endpoint on `gateway.host:gateway.port`. By default, the gateway binds to `127.0.0.1`, so the endpoint stays local unless you explicitly set `gateway.host` to a public or LAN-facing address.

每个网关实例还在 `gateway.host:gateway.port` 上公开一个轻量级 HTTP 健康端点。默认情况下，网关绑定到 `127.0.0.1`，因此除非您明确将 `gateway.host` 设置为公共或面向局域网 (LAN) 的地址，否则该端点保持本地。

- `GET /health` returns `{"status":"ok"}`
- Other paths return `404`

- `GET /health` 返回 `{"status":"ok"}`
- 其他路径返回 `404`

Override workspace for one-off runs when needed:

需要时，为一时性运行覆盖工作区：

```bash
nanobot gateway --config ~/.nanobot-telegram/config.json --workspace /tmp/nanobot-telegram-test
```

## Common Use Cases

## 常见用例

- Run separate bots for Telegram, Discord, Feishu, and other platforms
- Keep testing and production instances isolated
- Use different models or providers for different teams
- Serve multiple tenants with separate configs and runtime data

- 为 Telegram、Discord、Feishu 和其他平台运行独立的机器人
- 将测试和生产实例隔离
- 为不同的团队使用不同的模型或提供商
- 使用单独的配置和运行时数据为多个租户提供服务

## Notes

## 注意事项

- Each instance must use a different port if they run at the same time
- Use a different workspace per instance if you want isolated memory, sessions, and skills
- `--workspace` overrides the workspace defined in the config file
- Cron jobs are stored in the active workspace; runtime media/state is derived from the config directory

- 如果同时运行，每个实例必须使用不同的端口
- 如果希望内存、会话和技能相互隔离，请为每个实例使用不同的工作区
- `--workspace` 覆盖配置文件中定义的工作区
- Cron 任务存储在活动工作区中；运行时媒体/状态从配置目录派生
