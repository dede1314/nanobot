# Architecture

# 架构

This page maps nanobot's runtime behavior to source files. Use it when you are debugging internals, reviewing a PR, adding a provider/channel/tool, or trying to understand where a user-visible behavior comes from.

此页面将 nanobot 的运行时行为映射到源文件。在调试内部机制、审查 PR、添加提供者/频道/工具或尝试理解用户可见行为来源时，请使用此页面。

For the product-level mental model, read [`concepts.md`](./concepts.md) first.

关于产品层面的心智模型，请先阅读 [`concepts.md`](./concepts.md)。

## Core Flow

## 核心流程

```mermaid
flowchart LR
    Channel["Channel<br/>CLI, WebUI, chat apps"] --> Bus["MessageBus<br/>InboundMessage"]
    Bus --> Loop["AgentLoop<br/>session, workspace, context"]
    Loop --> Runner["AgentRunner<br/>provider/tool loop"]
    Runner --> Provider["Provider<br/>LLM backend"]
    Provider --> Runner
    Runner --> Tools["Tools<br/>files, shell, web, MCP, cron"]
    Tools --> Runner
    Runner --> Loop
    Loop --> Outbound["MessageBus<br/>OutboundMessage"]
    Outbound --> Channel

    Loop -. reads/writes .-> State["Session, memory,<br/>hooks, skills, templates"]
```

Main files:

主要文件：

| Area | Files |
|---|---|
| Message events and queue | `nanobot/bus/events.py`, `nanobot/bus/queue.py` |
| Turn orchestration | `nanobot/agent/loop.py` |
| Provider/tool conversation loop | `nanobot/agent/runner.py` |
| Context construction | `nanobot/agent/context.py` |
| Session storage and compaction | `nanobot/session/manager.py` |
| Long-term memory and Dream | `nanobot/agent/memory.py` |

| 区域 | 文件 |
|---|---|
| 消息事件和队列 | `nanobot/bus/events.py`、`nanobot/bus/queue.py` |
| 轮次编排 | `nanobot/agent/loop.py` |
| 提供者/工具对话循环 | `nanobot/agent/runner.py` |
| 上下文构建 | `nanobot/agent/context.py` |
| 会话存储和压缩 | `nanobot/session/manager.py` |
| 长期记忆和 Dream | `nanobot/agent/memory.py` |

## Agent Loop vs Agent Runner

## Agent 循环与 Agent Runner

`AgentLoop` owns the channel-facing turn:

`AgentLoop` 负责面向频道的轮次：

- receives inbound messages;
- determines the effective session and workspace scope;
- builds context;
- wires hooks, progress, and channel metadata;
- publishes outbound messages.

- 接收入站消息；
- 确定有效会话和工作空间范围；
- 构建上下文；
- 连接钩子、进度和频道元数据；
- 发布出站消息。

`AgentRunner` owns the model-facing loop:

`AgentRunner` 负责面向模型的循环：

- sends messages to the selected provider;
- handles streaming deltas and reasoning blocks;
- executes tool calls;
- feeds tool results back into the model;
- stops when a final answer is produced or runtime limits are hit.

- 向所选提供者发送消息；
- 处理流式增量块和推理块；
- 执行工具调用；
- 将工具结果反馈给模型；
- 当产生最终答案或达到运行时限制时停止。

Keep this split in mind when debugging. If a problem is about channel routing, session keys, workspace selection, or outbound delivery, start in `agent/loop.py`. If it is about provider calls, tool calls, streaming, or iteration limits, start in `agent/runner.py`.

调试时请牢记此分离。如果问题涉及频道路由、会话键、工作空间选择或出站投递，请从 `agent/loop.py` 开始。如果涉及提供者调用、工具调用、流式处理或迭代限制，请从 `agent/runner.py` 开始。

## Providers

## 提供者

Provider metadata is centralized in `nanobot/providers/registry.py`. Configuration fields live in `nanobot/config/schema.py`.

提供者元数据集中在 `nanobot/providers/registry.py` 中。配置字段位于 `nanobot/config/schema.py`。

Provider selection uses:

提供者选择使用：

- explicit `agents.defaults.provider` or preset provider;
- provider registry keywords;
- API key prefixes and API base URL hints;
- local provider fallback when `apiBase` is configured;
- gateway fallback for providers that can route many model families.

- 显式 `agents.defaults.provider` 或预设提供者；
- 提供者注册表关键词；
- API 密钥前缀和 API 基础 URL 提示；
- 当配置了 `apiBase` 时的本地提供者回退；
- 可路由多个模型族的提供者的网关回退。

Provider implementations live in `nanobot/providers/`. Most hosted providers use the OpenAI-compatible implementation, while Anthropic, Azure OpenAI, AWS Bedrock, OpenAI Codex, and GitHub Copilot have specialized paths.

提供者实现在 `nanobot/providers/` 中。大多数托管提供者使用 OpenAI 兼容实现，而 Anthropic、Azure OpenAI、AWS Bedrock、OpenAI Codex 和 GitHub Copilot 有专用路径。

Useful docs:

有用的文档：

- [`providers.md`](./providers.md) for practical setup;
- [`configuration.md#providers`](./configuration.md#providers) for exact provider reference.

- [`providers.md`](./providers.md) 用于实际设置；
- [`configuration.md#providers`](./configuration.md#providers) 用于精确提供者参考。

## Channels

## 频道

Channels translate external platforms into `InboundMessage` events and send `OutboundMessage` events back to the platform.

频道将外部平台翻译为 `InboundMessage` 事件，并向平台发送 `OutboundMessage` 事件。

Main files:

主要文件：

| Area | Files |
|---|---|
| Base channel contract | `nanobot/channels/base.py` |
| Built-in channels | `nanobot/channels/*.py` |
| Discovery and lifecycle | `nanobot/channels/manager.py` |
| WebSocket/WebUI channel | `nanobot/channels/websocket.py` |

| 区域 | 文件 |
|---|---|
| 基础频道契约 | `nanobot/channels/base.py` |
| 内置频道 | `nanobot/channels/*.py` |
| 发现和生命周期 | `nanobot/channels/manager.py` |
| WebSocket/WebUI 频道 | `nanobot/channels/websocket.py` |

Channels are discovered through built-in module scanning and plugin entry points. A custom channel should follow [`channel-plugin-guide.md`](./channel-plugin-guide.md).

频道通过内置模块扫描和插件入口点进行发现。自定义频道应遵循 [`channel-plugin-guide.md`](./channel-plugin-guide.md)。

## WebUI and Gateway

## WebUI 和网关

`nanobot gateway` starts:

`nanobot gateway` 启动：

- enabled chat channels;
- the WebSocket channel when configured;
- workspace-scoped cron service;
- system jobs such as Dream and heartbeat;
- the health endpoint on `gateway.port`.

- 启用聊天频道；
- 配置时提供的 WebSocket 频道；
- 工作区范围的 cron 服务；
- 系统任务（如 Dream 和心跳）；
- `gateway.port` 上的健康端点。

The packaged WebUI is served by the WebSocket channel, not the health endpoint:

打包的 WebUI 由 WebSocket 频道提供，而非健康端点：

| Surface | Default |
|---|---|
| Health endpoint | `http://127.0.0.1:18790/health` |
| WebUI/WebSocket | `http://127.0.0.1:8765` |

| 接口 | 默认 |
|---|---|
| 健康端点 | `http://127.0.0.1:18790/health` |
| WebUI/WebSocket | `http://127.0.0.1:8765` |

WebUI source lives in `webui/`. The production build is written to `nanobot/web/dist/` and bundled into the wheel.

WebUI 源代码位于 `webui/`。生产构建被写入 `nanobot/web/dist/` 并被打包进 wheel。

Useful docs:

有用的文档：

- [`webui.md`](./webui.md) for the WebUI user guide;
- [`../webui/README.md`](../webui/README.md) for frontend source development;
- [`websocket.md`](./websocket.md) for protocol details.

- [`webui.md`](./webui.md) 为 WebUI 用户指南；
- [`../webui/README.md`](../webui/README.md) 为前端源码开发说明；
- [`websocket.md`](./websocket.md) 为协议细节。

## Tools

## 工具

Tools are discovered from `nanobot/agent/tools/` and plugin entry points.

工具从 `nanobot/agent/tools/` 和插件入口点发现。

Important files:

重要文件：

| Tool area | Files |
|---|---|
| Tool base and schema | `nanobot/agent/tools/base.py`, `nanobot/agent/tools/schema.py` |
| Discovery | `nanobot/agent/tools/registry.py` |
| Shell execution | `nanobot/agent/tools/shell.py` |
| Filesystem tools | `nanobot/agent/tools/filesystem.py` |
| Web search/fetch | `nanobot/agent/tools/web.py` |
| MCP tools | `nanobot/agent/tools/mcp.py` |
| Cron | `nanobot/agent/tools/cron.py`, `nanobot/cron/` |
| Image generation | `nanobot/agent/tools/image_generation.py` |
| Runtime self-inspection | `nanobot/agent/tools/self.py` |

| 工具区域 | 文件 |
|---|---|
| 工具基础和模式 | `nanobot/agent/tools/base.py`, `nanobot/agent/tools/schema.py` |
| 发现机制 | `nanobot/agent/tools/registry.py` |
| Shell 执行 | `nanobot/agent/tools/shell.py` |
| 文件系统工具 | `nanobot/agent/tools/filesystem.py` |
| Web 搜索/获取 | `nanobot/agent/tools/web.py` |
| MCP 工具 | `nanobot/agent/tools/mcp.py` |
| Cron | `nanobot/agent/tools/cron.py`, `nanobot/cron/` |
| 图像生成 | `nanobot/agent/tools/image_generation.py` |
| 运行时自检 | `nanobot/agent/tools/self.py` |

Tool behavior is part of the model contract. Keep user-visible tool names, schemas, and error messages stable unless a change is intentional.

工具行为属于模型契约的一部分。除非更改是有意的，否则应保持用户可见的工具名称、模式和错误信息稳定。

## Config and Paths

## 配置与路径

The config schema lives in `nanobot/config/schema.py`. Loading and saving live in `nanobot/config/loader.py`. Runtime path helpers live in `nanobot/config/paths.py`.

配置模式位于 `nanobot/config/schema.py`。加载与保存逻辑位于 `nanobot/config/loader.py`。运行时路径辅助函数位于 `nanobot/config/paths.py`。

Defaults:

默认值：

| Path | Default |
|---|---|
| Config | `~/.nanobot/config.json` |
| Workspace | `~/.nanobot/workspace/` |
| Sessions | `<workspace>/sessions/*.jsonl` |
| Memory | `<workspace>/memory/` |
| Cron store | `<workspace>/cron/jobs.json` |
| WebUI/media/log runtime data | config directory subdirectories such as `webui/`, `media/`, and `logs/` |

| 路径 | 默认 |
|---|---|
| 配置文件 | `~/.nanobot/config.json` |
| 工作区 | `~/.nanobot/workspace/` |
| 会话 | `<workspace>/sessions/*.jsonl` |
| 记忆 | `<workspace>/memory/` |
| Cron 存储 | `<workspace>/cron/jobs.json` |
| WebUI/media/log 运行时数据 | 配置目录下的子目录，例如 `webui/`、`media/` 和 `logs/` |

The schema accepts both camelCase and snake_case keys, but saves config with camelCase aliases.

该模式同时接受 camelCase 和 snake_case 键，但以 camelCase 别名保存配置。

## Memory and Sessions

## 记忆与会话

Session history is the near-term conversation replay. Memory is the longer-term workspace state.

会话历史是近期的对话回放。记忆是更长期的工作区状态。

| Store | File area |
|---|---|
| Session JSONL files | `<workspace>/sessions/` |
| Long-term memory | `<workspace>/memory/MEMORY.md` |
| Consolidation source history | `<workspace>/memory/history.jsonl` |
| Bootstrap identity files | `<workspace>/SOUL.md`, `<workspace>/USER.md`, templates under `nanobot/templates/` |

| 存储 | 文件区域 |
|---|---|
| 会话 JSONL 文件 | `<workspace>/sessions/` |
| 长期记忆 | `<workspace>/memory/MEMORY.md` |
| 合并来源历史 | `<workspace>/memory/history.jsonl` |
| 引导身份文件 | `<workspace>/SOUL.md`、`<workspace>/USER.md`、`nanobot/templates/` 下的模板 |

Dream is implemented in `nanobot/agent/memory.py` and scheduled by the runtime when enabled.

Dream 在 `nanobot/agent/memory.py` 中实现，并在启用时由运行时调度。

## Security Boundaries

## 安全边界

Security-sensitive code paths include:

安全敏感的代码路径包括：

| Boundary | Files |
|---|---|
| Workspace scope | `nanobot/security/workspace_access.py`, `nanobot/security/workspace_policy.py` |
| Shell sandboxing | `nanobot/agent/tools/shell.py` |
| SSRF/network checks | `nanobot/security/network.py`, `nanobot/agent/tools/web.py` |
| PTH guard and CLI startup security | `nanobot/security/` and CLI entrypoints |
| Channel access control | channel config in `nanobot/channels/*.py` |

| 边界 | 文件 |
|---|---|
| 工作区作用域 | `nanobot/security/workspace_access.py`、`nanobot/security/workspace_policy.py` |
| Shell 沙箱 | `nanobot/agent/tools/shell.py` |
| SSRF/网络检查 | `nanobot/security/network.py`、`nanobot/agent/tools/web.py` |
| PTH 守卫和 CLI 启动安全 | `nanobot/security/` 和 CLI 入口点 |
| 频道访问控制 | `nanobot/channels/*.py` 中的频道配置 |

When changing tools, channels, file access, WebUI workspace behavior, or network fetching, treat security as part of the functional behavior and update docs if the user-facing boundary changes.

更改工具、频道、文件访问、WebUI 工作区行为或网络获取时，应将安全视为功能性行为的一部分；如果用户可见的边界发生变化，请更新文档。

## Extension Points

## 扩展点

| Extension | How |
|---|---|
| Provider | Add `ProviderSpec` in `providers/registry.py`, add schema field in `config/schema.py`, implement provider only if the generic backend is not enough |
| Channel | Implement `BaseChannel`, expose an entry point, follow [`channel-plugin-guide.md`](./channel-plugin-guide.md) |
| Tool | Implement a tool under `agent/tools/` or expose a plugin entry point |
| MCP | Add `tools.mcpServers` config |
| Skill | Add workspace skill files under `<workspace>/skills/` or built-in skills under `nanobot/skills/` |

| 扩展 | 方式 |
|---|---|
| 提供者 | 在 `providers/registry.py` 中添加 `ProviderSpec`，在 `config/schema.py` 中添加架构字段，仅当通用后端不足以实现时才实现提供者 |
| 频道 | 实现 `BaseChannel`，暴露入口点，遵循 [`channel-plugin-guide.md`](./channel-plugin-guide.md) |
| 工具 | 在 `agent/tools/` 下实现工具或暴露插件入口点 |
| MCP | 添加 `tools.mcpServers` 配置 |
| 技能 | 在 `<workspace>/skills/` 下添加工作区技能文件，或在 `nanobot/skills/` 下添加内置技能 |

Prefer existing registry/discovery patterns over ad hoc wiring.

优先使用现有的注册/发现模式，而非临时拼装。

## Testing and Verification

## 测试与验证

Common checks:

常见检查：

```bash
pytest tests/test_openai_api.py::test_function -v
ruff check nanobot/
cd webui && bun run test
cd webui && bun run build
```

Choose tests based on the changed surface:

根据变更的覆盖面选择测试：

| Change | Minimum useful verification |
|---|---|
| Provider behavior | Provider unit tests or a mocked API path; `nanobot agent -m "Hello!"` with safe config when possible |
| Channel behavior | Channel tests plus `nanobot gateway` startup path |
| WebUI behavior | WebUI tests/build and, for routing/settings/chat changes, browser-level verification through the gateway |
| Tool behavior | Tool unit tests and an agent-run path when schema or model-facing behavior changes |
| Docs | Link checks, command accuracy against CLI/schema, and `git diff --check` |

| 变更 | 最低有用的验证 |
|---|---|
| 提供者行为 | 提供者单元测试或模拟 API 路径；若可能，使用安全配置运行 `nanobot agent -m "Hello!"` |
| 频道行为 | 频道测试及 `nanobot gateway` 启动路径 |
| WebUI 行为 | WebUI 测试/构建，以及通过网关进行路由/设置/聊天变更的浏览器级验证 |
| 工具行为 | 工具单元测试，若架构或面向模型的行为发生变化，则添加代理运行路径 |
| 文档 | 链接检查，命令与 CLI/架构的一致性，以及 `git diff --check` |

For user-facing flows, prefer at least one verification path through the public surface the user actually touches: CLI command, HTTP endpoint, WebSocket/WebUI, chat channel, or packaged import.

对于面向用户的工作流，建议至少有一条验证路径通过用户实际接触的公开接口：CLI 命令、HTTP 端点、WebSocket/WebUI、聊天频道或打包后的导入。
