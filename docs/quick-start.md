# Install and Quick Start

# 安装与快速开始

This guide has one goal: get a normal nanobot reply in your browser. Do not add chat apps, MCP servers, fallback models, or deployment until this path works.

本指南只有一个目标：在你的浏览器中获取一个普通的 nanobot 回复。在此路径正常工作之前，不要添加聊天应用、MCP 服务器、备用模型或进行部署。

If terminals, Python, or API keys are unfamiliar, use the [beginner walkthrough](./start-without-technical-background.md), which explains each term and screen.

如果对终端、Python 或 API 密钥不熟悉，请使用 [新手引导](./start-without-technical-background.md)，其中解释了每个术语和屏幕。

These repository docs follow current `main`. The recommended installer uses the stable package, so a newly documented WebUI screen may not appear until the next release. Each advanced guide also provides a CLI or manual config path.

这些仓库文档遵循当前的 `main` 分支。推荐的安装程序使用稳定包，因此新文档的 WebUI 屏幕可能直到下一次发布才会出现。每个高级指南也提供了 CLI 或手动配置路径。

## What You Need

## 所需内容

- Python 3.11 or newer.
- Access to one supported AI provider, company endpoint, or local model server.
- The credential, endpoint URL, and model ID required by that service. Local providers such as Ollama may not require a key.

- Python 3.11 或更高版本。
- 访问一个支持的 AI 提供商、公司端点或本地模型服务器。
- 该服务所需的凭据、端点 URL 和模型 ID。本地提供商（如 Ollama）可能不需要密钥。

Git is only needed for a source install. The published package already contains the WebUI. A current-source install needs `bun` or `npm` so its WebUI bundle can be built.

Git 仅用于源码安装。已发布的包已经包含了 WebUI。当前源码安装需要 `bun` 或 `npm`，以便构建其 WebUI 打包文件。

## 1. Install nanobot

## 1. 安装 nanobot

The recommended installer keeps nanobot out of the system Python environment and opens the setup wizard when installation finishes.

推荐的安装程序将 nanobot 与系统 Python 环境隔离，并在安装完成后打开设置向导。

**macOS / Linux**

**macOS / Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.sh | sh
```

**Windows PowerShell**

**Windows PowerShell**

```powershell
irm https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.ps1 | iex
```

The installer chooses an active virtual environment, `uv`, `pipx`, or a managed environment under `~/.nanobot/venv`. It installs the stable PyPI release unless you explicitly pass `--dev`. At the end it prints the exact command it used to run nanobot; if `nanobot` is not on `PATH`, reuse that full command in the examples below.

安装程序会选择一个活跃的虚拟环境，即 `uv`、`pipx` 或 `~/.nanobot/venv` 下的托管环境。除非你明确传递 `--dev`，否则它会安装稳定的 PyPI 版本。最后它会打印用于运行 nanobot 的确切命令；如果 `nanobot` 不在 `PATH` 中，请在下面的示例中重用该完整命令。

If you prefer to inspect the scripts first, open [`install.sh`](../scripts/install.sh) or [`install.ps1`](../scripts/install.ps1).

如果你希望先检查脚本，请打开 [`install.sh`](../scripts/install.sh) 或 [`install.ps1`](../scripts/install.ps1)。

## 2. Complete Quick Start

## 2. 完成快速开始

The installer opens `nanobot onboard --wizard`. Choose **Quick Start** and follow the prompts:

安装程序会打开 `nanobot onboard --wizard`。选择 **Quick Start** 并按照提示操作：

1. Choose the provider or endpoint that owns your credential.
2. Enter its API key or base URL when requested.
3. Enter a model ID that the same provider can run.
4. Let Quick Start enable the local WebUI.
5. Set a WebUI password and review the summary.

1. 选择拥有你的凭据的提供商或端点。
2. 按要求输入其 API 密钥或基础 URL。
3. 输入同一提供商可以运行的模型 ID。
4. 让 Quick Start 启用本地 WebUI。
5. 设置 WebUI 密码并查看摘要。

Quick Start creates or updates:

Quick Start 会创建或更新：

| Path | Purpose |
|---|---|
| `~/.nanobot/config.json` | Provider, model, WebUI, channel, tool, and runtime settings |
| `~/.nanobot/workspace/` | Sessions, memory, skills, automations, and generated files |

| 路径 | 用途 |
|---|---|
| `~/.nanobot/config.json` | 提供商、模型、WebUI、渠道、工具和运行时设置 |
| `~/.nanobot/workspace/` | 会话、记忆、技能、自动化和生成文件 |

If the installer did not open the wizard, run it yourself:

如果安装程序没有打开向导，请自行运行：

```bash
nanobot onboard --wizard
```

Current source versions also provide `nanobot webui`. When run without a usable model, that launcher offers the same Quick Start flow before starting the browser.

当前源码版本还提供 `nanobot webui`。在没有可用模型运行时，该启动器会在启动浏览器之前提供相同的 Quick Start 流程。

## 3. Check the Setup

## 3. 检查设置

```bash
nanobot status
```

You want:

你想要：

- a check mark for **Config** and **Workspace**;
- the model or preset you selected;
- a configured state for the provider used by that model.

- **Config** 和 **Workspace** 的复选标记；
- 你选择的模型或预设；
- 该模型所使用的提供商的已配置状态。

Most other providers can say `not set`. This command validates local setup but does not call the model.

大多数其他提供商可以显示 `not set`。此命令验证本地设置，但不会调用模型。

## 4. Get the First Reply

## 4. 获取第一条回复

```bash
nanobot gateway
```

Quick Start has already prepared the local WebSocket channel. Leave the gateway terminal open and visit `http://127.0.0.1:8765`; the first-run WebUI is bound to localhost, so other devices on your network cannot reach it. On current source versions, you can run `nanobot webui` instead to perform the local WebUI checks, start the gateway, and open the browser automatically.

Quick Start 已经准备了本地 WebSocket 渠道。保持网关终端打开并访问 `http://127.0.0.1:8765`；首次运行的 WebUI 绑定到 localhost，因此网络上的其他设备无法访问它。在当前源码版本上，你可以运行 `nanobot webui` 来执行本地 WebUI 检查、启动网关并自动打开浏览器。

Send:

发送：

```text
Hello!
```

Any normal assistant answer is success. It proves that nanobot can load the config, reach the selected model, use the workspace, and serve the browser UI.

任何正常的助手回复都表示成功。这证明 nanobot 可以加载配置、访问选定的模型、使用工作空间并提供浏览器 UI。

Leave the terminal open while using the WebUI. If you prefer a managed background process, stop the foreground process with `Ctrl+C`, then run:

使用 WebUI 时保持终端打开。如果你更喜欢托管的后台进程，请使用 `Ctrl+C` 停止前台进程，然后运行：

```bash
nanobot gateway --background
nanobot gateway status
```

Use `nanobot gateway logs`, `restart`, and `stop` to manage that background gateway.

使用 `nanobot gateway logs`、`restart` 和 `stop` 来管理该后台网关。

## Terminal-Only Check

## 仅终端检查

If you do not want the browser or need to isolate a WebUI problem, send one message directly:

如果你不想使用浏览器或需要隔离 WebUI 问题，请直接发送一条消息：

```bash
nanobot agent -m "Hello!"
```

Then start an interactive terminal chat with:

然后使用以下命令开始交互式终端聊天：

```bash
nanobot agent
```

In interactive mode, `Enter` sends and `Alt+Enter` inserts a newline. Exit with `exit`, `/exit`, `:q`, or `Ctrl+D`.

在交互模式下，`Enter` 发送消息，`Alt+Enter` 插入换行符。使用 `exit`、`/exit`、`:q` 或 `Ctrl+D` 退出。

## Choose One Next Step

## 选择下一步

After the first reply works, add one capability and test again:

第一条回复正常工作后，添加一项功能并再次测试：

| Goal | Recommended path |
|---|---|
| Learn sessions, workspaces, tools, and access modes | [WebUI guide](./webui.md) |
| Connect a chat platform | Open **Settings → Channels**, then use [Chat Apps](./chat-apps.md) for platform prerequisites |
| Change or add a model | Open **Settings → Models**; use the [Provider Cookbook](./provider-cookbook.md) for a recipe |
| Add web search, voice, or image generation | Use the matching WebUI Settings page, then consult [Configuration](./configuration.md) for advanced fields |
| Add an App or MCP integration | Open **Apps** or follow [Configure MCP Tools](./guides/configure-mcp-tools.md) |
| Schedule agent work | Read [Automations](./automations.md) |
| Run continuously or remotely | Read [Deployment](./deployment.md) |
| Integrate from code | Use the [Python SDK](./python-sdk.md) or [OpenAI-Compatible API](./openai-api.md) |

| 目标 | 推荐路径 |
|---|---|
| 学习会话、工作空间、工具和访问模式 | [WebUI 指南](./webui.md) |
| 连接聊天平台 | 打开 **Settings → Channels**，然后使用 [Chat Apps](./chat-apps.md) 进行平台先决条件操作 |
| 更改或添加模型 | 打开 **Settings → Models**；使用 [Provider Cookbook](./provider-cookbook.md) 获取配方 |
| 添加网页搜索、语音或图像生成 | 使用相应的 WebUI 设置页面，然后参考 [Configuration](./configuration.md) 了解高级字段 |
| 添加应用或 MCP 集成 | 打开 **Apps** 或遵循 [Configure MCP Tools](./guides/configure-mcp-tools.md) |
| 安排代理工作 | 阅读 [Automations](./automations.md) |
| 持续运行或远程运行 | 阅读 [Deployment](./deployment.md) |
| 从代码集成 | 使用 [Python SDK](./python-sdk.md) 或 [OpenAI-Compatible API](./openai-api.md) |

## Other Install Methods

## 其他安装方法

Use one method, then continue at [Complete Quick Start](#2-complete-quick-start).

使用一种方法，然后在 [Complete Quick Start](#2-complete-quick-start) 继续操作。

**uv**

**uv**

```bash
uv tool install nanobot-ai
nanobot onboard --wizard
```

**pip in a virtual environment**

**虚拟环境中的 pip**

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
```

If pip reports `externally-managed-environment`, use the recommended installer, `uv tool install nanobot-ai`, `pipx install nanobot-ai`, or create a virtual environment. Do not force a system-wide install.

如果 pip 报告 `externally-managed-environment`，请使用推荐的安装程序 `uv tool install nanobot-ai`、`pipx install nanobot-ai` 或创建一个虚拟环境。不要强制进行系统级安装。

**Current source**

**当前源码**

`bun` or `npm` must be available. Activate a virtual environment first, then run:

`bun` 或 `npm` 必须可用。先激活虚拟环境，然后运行：

```bash
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
python -m pip install .
nanobot onboard --wizard
```

On Windows, if `python -m pip install .` reports that it cannot launch `npm`, run `cd webui`, `npm.cmd install --package-lock=false`, `npm.cmd run build`, and `cd ..` in order, then retry the install.

在 Windows 上，如果 `python -m pip install .` 报告无法启动 `npm`，请依次运行 `cd webui`、`npm.cmd install --package-lock=false`、`npm.cmd run build` 和 `cd ..`，然后重试安装。

The source path follows current `main` and can be newer than the published package. A non-editable install triggers the build hook that bundles the current WebUI. For editable Python or frontend development, follow [`../CONTRIBUTING.md`](../CONTRIBUTING.md) and [`../webui/README.md`](../webui/README.md).

源码路径遵循当前的 `main` 分支，可能比发布的包更新。非可编辑安装会触发构建挂钩，该挂钩会打包当前的 WebUI。对于可编辑的 Python 或前端开发，请遵循 [`../CONTRIBUTING.md`](../CONTRIBUTING.md) 和 [`../webui/README.md`](../webui/README.md)。

If the package is installed but the shell cannot find `nanobot`, use the runner that owns the installation. The recommended installer prints the exact command to reuse. Common forms are:

如果已安装包但 shell 找不到 `nanobot`，请使用拥有该安装的运行器。推荐的安装程序会打印可重用的确切命令。常见形式有：

```bash
uv tool run --from nanobot-ai nanobot --version
pipx run --spec nanobot-ai nanobot --version
~/.nanobot/venv/bin/python -m nanobot --version
```

On Windows, the managed-environment form is `& "$HOME\.nanobot\venv\Scripts\python.exe" -m nanobot --version`. Replace `--version` with `onboard --wizard`, `gateway`, or any other arguments you need. Use plain `python -m nanobot` only when that Python executable belongs to the environment where nanobot was installed.

在 Windows 上，托管环境形式为 `& "$HOME\.nanobot\venv\Scripts\python.exe" -m nanobot --version`。将 `--version` 替换为 `onboard --wizard`、`gateway` 或你需要的任何其他参数。仅当该 Python 可执行文件属于安装 nanobot 的环境时，才使用纯 `python -m nanobot`。

## Manual Configuration Fallback

## 手动配置备选方案

Use this only when the wizard is unavailable or you intentionally manage JSON. First run `nanobot onboard`, then merge a provider and a named model preset into `~/.nanobot/config.json`.

仅当向导不可用或你有意管理 JSON 时才使用此方法。首先运行 `nanobot onboard`，然后将一个提供商和一个命名模型预设合并到 `~/.nanobot/config.json` 中。

A generic OpenAI-compatible setup has this shape:

通用的 OpenAI 兼容设置具有以下形状：

```json
{
  "providers": {
    "custom": {
      "apiKey": "${PROVIDER_API_KEY}",
      "apiBase": "https://api.example.com/v1"
    }
  },
  "modelPresets": {
    "primary": {
      "provider": "custom",
      "model": "model-id-from-your-provider"
    }
  },
  "agents": {
    "defaults": {
      "modelPreset": "primary"
    }
  }
}
```

Replace the provider, endpoint, and model together. Do not pair a credential from one service with a model ID from another. See [Provider Cookbook](./provider-cookbook.md) for hosted, OAuth, company, and local examples, and [Configuration](./configuration.md) for exact fields.

同时替换提供商、端点和模型。不要将一个服务的凭据与另一个服务的模型 ID 配对。有关托管、OAuth、公司级和本地示例，请参阅 [Provider Cookbook](./provider-cookbook.md)，有关确切字段，请参阅 [Configuration](./configuration.md)。

## Updating

## 更新

Upgrade with the same method you used to install:

使用与你安装时相同的方法进行升级：

```bash
# Recommended installer
curl -fsSL https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.sh | sh

# Or one of these
uv tool upgrade nanobot-ai
pipx upgrade nanobot-ai
python -m pip install -U nanobot-ai
```

For a source checkout:

对于源码检出：

```bash
git pull
python -m pip install .
```

Then check `nanobot --version`. Run `nanobot onboard --refresh` when you want to add newly introduced default fields while preserving existing settings.

然后检查 `nanobot --version`。当你想添加新引入的默认字段同时保留现有设置时，运行 `nanobot onboard --refresh`。

## If the First Reply Fails

## 如果第一条回复失败

Do not change several settings at once. Start with:

不要一次更改多个设置。从以下内容开始：

```bash
nanobot --version
nanobot status
nanobot agent -m "Hello!"
```

| Symptom | First check |
|---|---|
| `nanobot: command not found` | Reuse the installer command or method-specific runner described under [Other Install Methods](#other-install-methods) |
| JSON parse error | Check commas and braces; remember that docs examples are usually snippets |
| `401` or invalid API key | Verify the selected provider owns that key and remove accidental spaces |
| Model not found | Use a model ID available from the provider selected in the active preset |
| CLI works but WebUI does not open | Use port `8765`, not gateway health port `18790` |
| WebUI works but a chat app does not | Check **Settings → Channels**, then run `nanobot channels status` |

| 症状 | 首次检查 |
|---|---|
| `nanobot: command not found` | 重用安装程序命令或 [Other Install Methods](#other-install-methods) 下描述的方法特定运行器 |
| JSON 解析错误 | 检查逗号和大括号；记住文档示例通常是片段 |
| `401` 或无效的 API 密钥 | 验证选定的提供商拥有该密钥并删除意外的空格 |
| 未找到模型 | 使用在活动预设中选择提供商中可用的模型 ID |
| CLI 可用但 WebUI 无法打开 | 使用端口 `8765`，而不是网关健康检查端口 `18790` |
| WebUI 可用但聊天应用无法使用 | 检查 **Settings → Channels**，然后运行 `nanobot channels status` |

Continue with the ordered [Troubleshooting guide](./troubleshooting.md) if the cause is still unclear.

如果原因仍不明确，请继续按照有序的 [故障排除指南](./troubleshooting.md) 进行操作。
