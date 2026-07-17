# Start Without Technical Background

# 无需技术背景起步

This walkthrough is for people who have not used a terminal, API key, or JSON config file before. The goal is only to get one reply in a browser. You do not need to understand nanobot's architecture or edit its config by hand.

本指南面向之前未使用过终端、API 密钥或 JSON 配置文件的人。目标只是通过浏览器获得一次回复。你无需了解 nanobot 的架构或手动编辑其配置。

## What You Will Need

## 你需要准备的东西

- A Windows, macOS, or Linux computer.
- Python 3.11 or newer.
- An account or endpoint that can run an AI model.
- The API key, login, endpoint, and model name required by that service. A local model such as Ollama may not require an API key.

- 一台 Windows、macOS 或 Linux 计算机。
- Python 3.11 或更高版本。
- 一个可以运行 AI 模型的账号或端点。
- 该服务所需的 API 密钥、登录信息、端点和模型名称。本地模型（如 Ollama）可能不需要 API 密钥。

An API key is password-like. Do not post it in an issue, screenshot, chat, or public config file.

API 密钥就像密码一样。不要将其发布在 issue、截图、聊天或公共配置文件中。

## A Few Useful Words

## 一些有用的词汇

| Word | Meaning |
|---|---|
| Terminal | A text window where you paste a command and press Enter |
| Command | One instruction typed into the terminal |
| Provider | The service or local server that runs the AI model |
| Model ID | The exact model name expected by that provider |
| API key | A secret credential that lets software call the provider |
| Wizard | A question-and-answer setup menu |
| WebUI | The local browser page where you use nanobot |

| 单词 | 含义 |
|---|---|
| 终端 | 你在其中粘贴命令并按 Enter 的文本窗口 |
| 命令 | 输入到终端的一条指令 |
| 提供商 | 运行 AI 模型的服务或本地服务器 |
| 模型 ID | 该提供商期望的精确模型名称 |
| API 密钥 | 软件调用提供商所需的密钥凭证 |
| 向导 | 问答设置菜单 |
| WebUI | 你使用 nanobot 的本地浏览器页面 |

## 1. Install Python

## 1. 安装 Python

Download Python from [python.org](https://www.python.org/downloads/) if you do not already have version 3.11 or newer. On Windows, enable **Add python.exe to PATH** if the installer shows that option.

如果你还没有 Python 3.11 或更高版本，请从 [python.org](https://www.python.org/downloads/) 下载 Python。在 Windows 上，如果安装程序显示该选项，请启用 **Add python.exe to PATH**。

Open a terminal:

打开终端：

| System | How |
|---|---|
| Windows | Press `Win`, type `PowerShell`, and open Windows PowerShell |
| macOS | Press `Command+Space`, type `Terminal`, and press Enter |
| Linux | Open your application menu and search for Terminal |

| 系统 | 方法 |
|---|---|
| Windows | 按 `Win`，输入 `PowerShell`，然后打开 Windows PowerShell |
| macOS | 按 `Command+Space`，输入 `Terminal`，然后按 Enter |
| Linux | 打开你的应用菜单并搜索 Terminal |

Check Python:

检查 Python：

```bash
python --version
```

The result should start with `Python 3.11` or a newer number. If the command is not found, close and reopen the terminal. You can also try `python3 --version` on macOS/Linux or `py --version` on Windows.

结果应该以 `Python 3.11` 或更新的数字开头。如果未找到该命令，请关闭并重新打开终端。你还可以在 macOS/Linux 上尝试 `python3 --version`，在 Windows 上尝试 `py --version`。

## 2. Prepare Your Model Details

## 2. 准备模型详情

nanobot does not create an AI provider account for you. Before setup, have these details nearby:

nanobot 不会为你创建 AI 提供商账号。在设置之前，请准备好以下信息：

1. The provider or company endpoint name.
2. Its API key, if it requires one.
3. Its base URL, if its documentation gives you one.
4. A model ID your account can use.

1. 提供商或公司端点名称。
2. 其 API 密钥（如果需要）。
3. 其基础 URL（如果文档中提供了）。
4. 你账号可以使用的模型 ID。

The provider, credential, endpoint, and model must belong together. For example, an API key from one provider usually cannot call a model name copied from a different provider.

提供商、凭证、端点和模型必须对应。例如，从一个提供商获取的 API 密钥通常无法调用从另一个提供商复制的模型名称。

## 3. Install nanobot

## 3. 安装 nanobot

Copy the command for your system, paste it into the terminal, and press Enter. Copy only the text inside the code block.

复制适用于你系统的命令，将其粘贴到终端中，然后按 Enter。只复制代码块内的文本。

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

The installer downloads the stable nanobot package into an isolated Python environment and opens the setup wizard. It can take a few minutes on the first run. When it finishes, it prints the exact command it used to run nanobot. Keep that command: if `nanobot` is not found later, reuse the whole printed command instead of switching to a different Python command.

安装程序会将稳定的 nanobot 包下载到隔离的 Python 环境中，并打开设置向导。首次运行可能需要几分钟。完成后，它会打印它用来运行 nanobot 的确切命令。保留该命令：如果稍后找不到 `nanobot`，请重新使用整个打印的命令，而不是切换到不同的 Python 命令。

If your organization blocks downloaded install scripts, use the [alternative install methods](./quick-start.md#other-install-methods) or ask your administrator to review the scripts first.

如果你的组织屏蔽了下载的安装脚本，请使用[替代安装方法](./quick-start.md#other-install-methods)或要求管理员先审查脚本。

## 4. Follow Quick Start

## 4. 遵循快速开始

The wizard shows a menu similar to:

向导将显示一个类似于以下的菜单：

```text
> What would you like to do?
  [Q] Quick Start
  [A] Advanced Settings
  [X] Exit
```

Choose **Quick Start**. Use the arrow keys to highlight an option and press `Enter`.

选择 **Quick Start**。使用方向键高亮一个选项，然后按 `Enter`。

The wizard asks for only the information needed for the first reply:

该向导仅要求提供首次回复所需的信息：

1. Choose your provider.
2. Choose an endpoint option if the provider offers several plans.
3. Paste the API key if asked.
4. Enter the base URL if asked.
5. Enter a model ID.
6. Confirm the local WebUI setup.
7. Choose a WebUI password.
8. Review the summary and save.

1. 选择您的提供商。
2. 如果提供商提供多种套餐，请选择一个端点选项。
3. 如果被问及，请粘贴 API 密钥。
4. 如果被问及，请输入基础 URL。
5. 输入模型 ID。
6. 确认本地 WebUI 设置。
7. 选择 WebUI 密码。
8. 查看摘要并保存。

When you paste a password or API key, the terminal may hide the characters. That is normal.

当您粘贴密码或 API 密钥时，终端可能会隐藏字符。这是正常的。

If the installer finishes without opening the wizard and `nanobot` is available, run:

如果安装程序完成且没有打开向导，且 `nanobot` 可用，请运行：

```bash
nanobot onboard --wizard
```

If the terminal cannot find `nanobot`, take the exact command printed by the installer and replace its final arguments with `onboard --wizard`. That command may begin with `uv tool run`, `pipx run`, or the full path to nanobot's private Python environment.

如果终端找不到 `nanobot`，请使用安装程序打印的确切命令，并将其末尾的参数替换为 `onboard --wizard`。该命令可能以 `uv tool run`、`pipx run` 开头，或为 nanobot 私有 Python 环境的完整路径。

## 5. Open the Browser

## 5. 打开浏览器

Run:

运行：

```bash
nanobot gateway
```

Leave the terminal open, then open `http://127.0.0.1:8765` in your browser. Enter the WebUI password from the wizard if the browser asks for it. Current source versions also provide `nanobot webui`, which starts the gateway and opens the browser automatically.

让终端保持打开，然后在浏览器中打开 `http://127.0.0.1:8765`。如果浏览器询问，请输入向导中的 WebUI 密码。当前源版本也提供 `nanobot webui`，它将启动网关并自动打开浏览器。

Send this message:

发送以下消息：

```text
Hello!
```

A normal assistant reply means setup is complete. The exact reply does not matter.

正常助手回复表示设置完成。具体的回复内容不重要。

The first-run address is local to your computer. It is not automatically available to other computers on your network.

首次运行的地址仅限您的计算机。它不会自动对您网络上的其他计算机可用。

## 6. Add One Thing at a Time

## 6. 一次添加一项

Do not configure every feature immediately. Choose one next goal:

不要立即配置所有功能。请选择下一个目标：

| Goal | What to do |
|---|---|
| Change the AI model | Open **Settings → Models** |
| Add a provider credential | Open **Settings → Models**, then find the provider |
| Connect Telegram, Discord, Slack, Feishu, WeChat, or another chat app | Open **Settings → Channels**, choose the platform, and follow its connection steps |
| Add a tool integration | Open **Apps** and choose an App or MCP integration |
| Schedule a reminder or recurring task | Ask nanobot in the target chat, then manage it in **Automations** |
| Work with project files | Start a new chat, choose the project workspace, and review the access setting before sending the task |

| 目标 | 操作 |
|---|---|
| 更改 AI 模型 | 打开 **Settings → Models** |
| 添加提供商凭据 | 打开 **Settings → Models**，然后找到提供商 |
| 连接 Telegram、Discord、Slack、飞书、微信或其他聊天应用 | 打开 **Settings → Channels**，选择平台，并遵循其连接步骤 |
| 添加工具集成 | 打开 **Apps** 并选择一个 App 或 MCP 集成 |
| 安排提醒或重复任务 | 在目标聊天中询问 nanobot，然后在 **Automations** 中管理 |
| 处理项目文件 | 开始新聊天，选择项目工作区，并在发送任务前审查访问设置 |

Repository docs show the current development version. If your stable package does not yet show **Settings → Channels**, use the [Chat Apps guide](./chat-apps.md) or update to a release that includes it.

仓库文档显示的是当前开发版本。如果您的稳定软件包尚未显示 **Settings → Channels**，请使用 [聊天应用指南](./chat-apps.md) 或更新到包含它的发行版。

Some runtime changes ask you to restart nanobot. Use the restart action shown by the WebUI, or return to the terminal, press `Ctrl+C`, and run `nanobot gateway` again.

某些运行时更改会要求您重启 nanobot。使用 WebUI 显示的重启操作，或返回终端，按 `Ctrl+C`，然后再次运行 `nanobot gateway`。

For a chat platform's account, bot, token, or permission prerequisites, use the [Chat Apps guide](./chat-apps.md). For local models and provider-specific recipes, use the [Provider Cookbook](./provider-cookbook.md).

对于聊天平台的账户、机器人、令牌或权限先决条件，请使用 [聊天应用指南](./chat-apps.md)。对于本地模型和提供商特定食谱，请使用 [提供商手册](./provider-cookbook.md)。

## If Something Fails

## 如果出现问题

Run these commands one at a time:

逐个运行以下命令：

```bash
nanobot --version
nanobot status
nanobot agent -m "Hello!"
```

| What you see | What it usually means |
|---|---|
| `nanobot: command not found` | Reuse the exact nanobot command printed by the installer; it points to the isolated environment that contains the package |
| `401`, unauthorized, or invalid API key | The key is wrong, expired, or belongs to a different provider |
| Model not found | The model ID is misspelled or unavailable to your provider account |
| Browser does not open | Open `http://127.0.0.1:8765` yourself and keep the terminal running |
| Browser opens but messages fail | Test `nanobot agent -m "Hello!"` to separate a model problem from a WebUI problem |
| A change was saved but nothing changed | Restart nanobot so the running process reloads the config |

| 您看到的 | 通常含义 |
|---|---|
| `nanobot: command not found` | 重用安装程序打印的确切 nanobot 命令；它指向包含该包的隔离环境 |
| `401`、unauthorized 或无效的 API 密钥 | 密钥错误、过期或属于不同的提供商 |
| 找不到模型 | 模型 ID 拼写错误或提供商账户不可用 |
| 浏览器未打开 | 手动打开 `http://127.0.0.1:8765` 并保持终端运行 |
| 浏览器打开但消息失败 | 测试 `nanobot agent -m "Hello!"` 以将模型问题与 WebUI 问题分开 |
| 已保存更改但未发生任何更改 | 重启 nanobot 以使运行中的进程重新加载配置 |

If you ask for help, include your operating system, `nanobot --version`, `nanobot status`, the exact command, and the exact error. Remove every API key, bot token, password, OAuth token, and private account ID first.

如果您需要帮助，请包含您的操作系统、`nanobot --version`、`nanobot status`、确切命令和确切错误。请先移除所有 API 密钥、机器人令牌、密码、OAuth 令牌和私人账户 ID。

Continue with the full [Troubleshooting guide](./troubleshooting.md) for an ordered diagnosis.

继续阅读完整的 [故障排除指南](./troubleshooting.md) 以进行有序的诊断。

## Open nanobot Later

## 稍后打开 nanobot

Run:

运行：

```bash
nanobot gateway
```

Leave that terminal open and visit `http://127.0.0.1:8765`. To stop nanobot, return to the terminal and press `Ctrl+C`. Use `nanobot gateway --background` only after the normal foreground start works; then manage it with `nanobot gateway status`, `logs`, `restart`, and `stop`.

保留该终端打开并访问 `http://127.0.0.1:8765`。要停止 nanobot，返回终端并按 `Ctrl+C`。仅在正常前台启动成功后再使用 `nanobot gateway --background`；然后使用 `nanobot gateway status`、`logs`、`restart` 和 `stop` 进行管理。
