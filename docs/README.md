# nanobot Documentation

# nanobot 文档

Use these docs to get a working agent first, then open a task guide only when you need the next capability. Source-level design and extension details are kept in the contributor section.

使用这些文档先获得一个可用的代理，仅在需要下一项功能时再打开任务指南。源级设计和扩展细节保存在贡献者部分。

Repository docs follow the current source tree and can be newer than the latest package release. For published release docs, visit [nanobot.wiki](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview).

仓库文档遵循当前源码树，可能比最新包版本更新。若要查看已发布版本的文档，请访问 [nanobot.wiki](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview)。

## Start Here

## 从这里开始

| Your situation | Read this | You are done when... |
|---|---|---|
| Terminals, Python, or API keys are new to you | [Beginner walkthrough](./start-without-technical-background.md) | The browser can send `Hello!` and receive a reply |
| You are comfortable running commands | [Install and Quick Start](./quick-start.md) | `nanobot status` is healthy and the WebUI or CLI can get one reply |
| Something already failed | [Troubleshooting](./troubleshooting.md) | You have isolated the problem to install, config, model, gateway, channel, or tool access |

| 你的情况 | 阅读以下内容 | 当你完成后... |
|---|---|---|
| 终端、Python 或 API 密钥对你来说是全新的 | [新手演练](./start-without-technical-background.md) | 浏览器可以发送 `Hello!` 并收到回复 |
| 你习惯运行命令 | [安装与快速开始](./quick-start.md) | `nanobot status` 状态健康，且 WebUI 或 CLI 能收到一条回复 |
| 已经遇到失败 | [故障排除](./troubleshooting.md) | 你已将问题定位到安装、配置、模型、网关、频道或工具访问 |

The recommended first-run path is:

推荐的首次运行路径是：

1. Install nanobot.
2. Choose **Quick Start** in `nanobot onboard --wizard`.
3. Run `nanobot gateway` and open `http://127.0.0.1:8765`.
4. Send `Hello!` before configuring anything else.

1. 安装 nanobot。
2. 在 `nanobot onboard --wizard` 中选择 **Quick Start**。
3. 运行 `nanobot gateway` 并打开 `http://127.0.0.1:8765`。
4. 在配置其他任何内容之前先发送 `Hello!`。

Most people do not need to edit JSON for the first run. The wizard handles the initial provider, model, and local WebUI settings. Current source versions also provide `nanobot webui` to start the gateway and open the browser in one step. After the WebUI opens, use **Settings** for models and built-in capabilities, **Settings → Channels** for chat apps, and **Apps** for CLI App or MCP integrations.

大多数人在首次运行时无需编辑 JSON。向导会处理初始提供商、模型和本地 WebUI 设置。当前源码版本还提供了 `nanobot webui` 以一步启动网关并打开浏览器。WebUI 打开后，使用 **Settings** 进行模型和内置功能配置，使用 **Settings → Channels** 进行聊天应用配置，使用 **Apps** 进行 CLI App 或 MCP 集成。

## Add One Capability

## 添加一项功能

Pick the row that matches what you want to accomplish next:

选择与你下一步想要完成的任务相匹配的那一行：

| Goal | Guide |
|---|---|
| Learn the browser workbench | [WebUI](./webui.md) |
| Connect Telegram, Discord, Slack, Feishu, WeChat, Email, or another chat app | [Chat Apps](./chat-apps.md) |
| Choose a hosted, OAuth, company, or local model | [Provider Cookbook](./provider-cookbook.md) |
| Add model fallbacks | [Configure Model Fallback](./guides/configure-model-fallback.md) |
| Enable web search | [Configure Web Search](./guides/configure-web-search.md) |
| Add an MCP tool server | [Configure MCP Tools](./guides/configure-mcp-tools.md) |
| Generate images | [Image Generation](./image-generation.md) |
| Schedule work or create a local trigger | [Automations](./automations.md) |
| Understand and manage long-term memory | [Memory](./memory.md) |
| Run nanobot continuously | [Deployment](./deployment.md) |
| Run separate bots or workspaces | [Multiple Instances](./multiple-instances.md) |
| Call nanobot from Python | [Python SDK](./python-sdk.md) |
| Expose an OpenAI-compatible endpoint | [OpenAI-Compatible API](./openai-api.md) |

| 目标 | 指南 |
|---|---|
| 学习浏览器工作台 | [WebUI](./webui.md) |
| 连接 Telegram、Discord、Slack、飞书、微信、电子邮件或其他聊天应用 | [聊天应用](./chat-apps.md) |
| 选择托管、OAuth、公司或本地模型 | [提供商食谱](./provider-cookbook.md) |
| 添加模型回退 | [配置模型回退](./guides/configure-model-fallback.md) |
| 启用网页搜索 | [配置网页搜索](./guides/configure-web-search.md) |
| 添加 MCP 工具服务器 | [配置 MCP 工具](./guides/configure-mcp-tools.md) |
| 生成图像 | [图像生成](./image-generation.md) |
| 安排任务或创建本地触发器 | [自动化](./automations.md) |
| 理解和管理长期记忆 | [记忆](./memory.md) |
| 持续运行 nanobot | [部署](./deployment.md) |
| 运行独立的机器人或工作区 | [多实例](./multiple-instances.md) |
| 从 Python 调用 nanobot | [Python SDK](./python-sdk.md) |
| 暴露一个 OpenAI 兼容端点 | [OpenAI 兼容 API](./openai-api.md) |

For shorter, outcome-focused walkthroughs, browse the [task guide index](./guides/README.md).

若要阅读更简短、聚焦结果的演练，请浏览 [任务指南索引](./guides/README.md)。

## Operate nanobot

## 运行 nanobot

| Need | Read |
|---|---|
| Commands and flags | [CLI Reference](./cli-reference.md) |
| In-chat slash commands | [In-Chat Commands](./chat-commands.md) |
| Config, workspace, gateway, sessions, tools, and memory in plain language | [Concepts](./concepts.md) |
| Provider/model matching and selection | [Providers and Models](./providers.md) |
| Setup and runtime diagnosis | [Troubleshooting](./troubleshooting.md) |
| Older development highlights | [Release Archive](./release-archive.md) |

| 需求 | 阅读 |
|---|---|
| 命令和标志 | [CLI 参考](./cli-reference.md) |
| 聊天中的斜杠命令 | [聊天命令](./chat-commands.md) |
| 以通俗语言说明配置、工作区、网关、会话、工具和记忆 | [概念](./concepts.md) |
| 提供商/模型匹配与选择 | [提供商与模型](./providers.md) |
| 设置和运行时诊断 | [故障排除](./troubleshooting.md) |
| 旧版开发亮点 | [版本归档](./release-archive.md) |

## Reference

## 参考

Use reference pages to look up an exact option after you know what you are trying to configure:

在知道要配置什么之后，使用参考页面查阅确切选项：

| Area | Reference |
|---|---|
| Every configuration field and default | [Configuration](./configuration.md) |
| Provider and model behavior | [Providers and Models](./providers.md) |
| Chat channel prerequisites and manual JSON | [Chat Apps](./chat-apps.md) |
| WebSocket authentication and wire protocol | [WebSocket](./websocket.md) |
| Python SDK classes, events, sessions, and hooks | [Python SDK](./python-sdk.md) |
| OpenAI-compatible HTTP routes and payloads | [OpenAI-Compatible API](./openai-api.md) |
| Runtime self-inspection and tuning | [My Tool](./my-tool.md) |

| 范围 | 参考 |
|---|---|
| 每个配置字段和默认值 | [配置](./configuration.md) |
| 提供商和模型行为 | [提供商与模型](./providers.md) |
| 聊天频道前提条件和手动 JSON | [聊天应用](./chat-apps.md) |
| WebSocket 认证和传输协议 | [WebSocket](./websocket.md) |
| Python SDK 类、事件、会话和钩子 | [Python SDK](./python-sdk.md) |
| OpenAI 兼容 HTTP 路由和负载 | [OpenAI 兼容 API](./openai-api.md) |
| 运行时自检和调优 | [我的工具](./my-tool.md) |

Configuration examples are usually snippets to merge into `~/.nanobot/config.json`, not complete replacement files. The docs use camelCase because nanobot writes config that way. Keep real API keys, bot tokens, and passwords out of issues and public logs.

配置示例通常是可合并到 `~/.nanobot/config.json` 的代码片段，并非完整的替代文件。文档使用 camelCase，因为 nanobot 以这种方式写入配置。请勿在问题和公开日志中泄露真实的 API 密钥、机器人令牌和密码。

## Extend or Contribute

## 扩展或贡献

These pages explain implementation and extension points. You do not need them to install or operate nanobot.

这些页面说明实现和扩展点。安装或运行 nanobot 不需要它们。

| Goal | Read |
|---|---|
| Understand source ownership and runtime flow | [Architecture](./architecture.md) |
| Set up a development environment | [Development](./development.md) and [CONTRIBUTING.md](../CONTRIBUTING.md) |
| Add a channel package | [Channel Plugin Guide](./channel-plugin-guide.md) |
| Build the WebUI source | [WebUI Development](../webui/README.md) |

| 目标 | 阅读 |
|---|---|
| 理解源码所有权和运行时流程 | [架构](./architecture.md) |
| 设置开发环境 | [开发](./development.md) 和 [CONTRIBUTING.md](../CONTRIBUTING.md) |
| 添加频道包 | [频道插件指南](./channel-plugin-guide.md) |
| 构建 WebUI 源码 | [WebUI 开发](../webui/README.md) |

If a command or screen no longer matches these docs, please [open an issue](https://github.com/HKUDS/nanobot/issues) with your nanobot version, operating system, and the page that needs correction.

如果某个命令或界面不再与这些文档匹配，请 [提交 issue](https://github.com/HKUDS/nanobot/issues)，附上你的 nanobot 版本、操作系统以及需要更正的页面。
