# nanobot Agent 框架源码学习路线

本文面向有编程经验、但刚接触 LLM 和 Agent 的开发者。目标不是一次读完所有源码，
而是沿着一次 Agent Turn 的真实执行链路，逐步建立可以用于调试和扩展的心智模型。

## 1. 最终需要理解什么

完成这条学习路线后，应当能够解释下面几个问题：

1. 用户消息如何进入 Agent。
2. System Prompt、历史消息、Memory 和 Skill 如何组成模型上下文。
3. LLM 为什么能够“调用工具”，真正执行工具的是谁。
4. 工具结果如何回到 LLM，并触发下一轮模型请求。
5. Agent 在什么情况下结束、重试或停止继续调用工具。
6. Session 和长期 Memory 有什么区别。
7. Provider、Channel、Tool 和 Skill 分别负责什么。

## 2. 核心心智模型

一次普通 Agent Turn 可以简化为：

```text
用户消息
  -> Channel / API / CLI
  -> MessageBus
  -> AgentLoop：选择 Session、Workspace，构建上下文
  -> AgentRunner：调用 LLM
  -> LLM 返回文本或 ToolCallRequest
  -> AgentRunner 执行 Tool
  -> 把工具结果追加为 role=tool 消息
  -> 再次调用 LLM
  -> 得到最终回答
  -> AgentLoop 保存 Session 并发送回复
```

学习源码时，始终关注两个对象：

- `messages`：模型这一轮实际看到了什么。
- `LLMResponse`：模型返回了最终文字，还是返回了工具调用请求。

## 3. 开始前需要掌握的 LLM 基础

不需要先学习 Transformer 数学原理，只需要理解下面几个工程概念。

### 3.1 消息角色

常见消息角色包括：

| Role | 用途 |
|---|---|
| `system` | 描述 Agent 身份、规则、工具契约和运行环境 |
| `user` | 用户请求或运行时补充信息 |
| `assistant` | 模型生成的回答或工具调用请求 |
| `tool` | 本地工具执行后返回给模型的结果 |

### 3.2 Token 和上下文窗口

LLM 每次只能读取有限数量的 Token。Session 历史、System Prompt、Tool Schema 和
工具结果都会占用上下文，因此框架必须裁剪历史、压缩结果并限制输出长度。

### 3.3 Tool Calling

LLM 不直接执行 Python、Shell 或网络请求。框架会把工具名称、描述和 JSON Schema
发送给 LLM，LLM 只返回类似下面的调用意图：

```json
{
  "name": "read_file",
  "arguments": {"path": "README.md"}
}
```

AgentRunner 和 ToolRegistry 负责校验并执行这个调用。

### 3.4 LLM 基本无状态

模型不会自动记住上一次请求。Session 和 Memory 之所以有效，是因为框架在下一次
请求时重新把相关内容放进 `messages` 或 System Prompt。

## 4. 第一阶段：从最小测试理解完整闭环

第一份源码不要看 CLI，也不要直接看庞大的 AgentLoop。先看：

- [`tests/agent/test_runner_core.py`](../tests/agent/test_runner_core.py)
- [`tests/agent/runner_helpers.py`](../tests/agent/runner_helpers.py)

重点阅读 `test_runner_preserves_reasoning_fields_and_tool_results`。

这个测试使用假的 Provider 模拟两次模型返回：

1. 第一次返回 `ToolCallRequest`。
2. ToolRegistry 执行工具。
3. Runner 把结果追加成 `role="tool"` 消息。
4. 第二次模型调用返回最终答案。

### 本阶段重点

- 第一次和第二次请求的 `messages` 有什么差异。
- `assistant.tool_calls` 与 `tool.tool_call_id` 如何关联。
- 为什么执行完工具后必须再次调用 LLM。
- 为什么测试使用 Mock Provider，而不是调用真实模型。

### 完成标准

能够画出下面的消息序列：

```text
system
user
assistant(tool_calls)
tool(tool_call_id, result)
assistant(final answer)
```

## 5. 第二阶段：阅读 AgentRunner 主循环

核心文件：

- [`nanobot/agent/runner.py`](../nanobot/agent/runner.py)

先找到 `AgentRunner._run_core()`，第一遍只跟踪主干流程：

1. 通过 ContextGovernor 准备 `messages_for_model`。
2. 调用 `_request_model()`。
3. 检查 `response.should_execute_tools`。
4. 调用 `_execute_tools()`。
5. 把工具结果追加为 `role="tool"` 消息。
6. `continue` 进入下一轮模型调用。
7. 没有工具调用时保存最终回答并退出循环。

### 第一遍暂时跳过

- 中途消息注入。
- Goal continue。
- Streaming。
- 空回复恢复。
- 输出截断恢复。
- SSRF 和 Workspace 重复违规处理。
- `max_iterations` 耗尽后的总结请求。

### 第二遍重点

理解为什么 AgentRunner 需要这些保护：

- `max_iterations`：防止模型无限调用工具。
- `llm_timeout_s`：防止一次模型请求永久占用 Session 锁。
- Tool 参数校验：模型生成的 JSON 不一定正确。
- 空回复恢复：Provider 可能返回成功状态但没有有效文本。
- Finalization：循环次数耗尽时，禁止继续调用工具并要求模型总结已有结果。

### 推荐断点

```text
AgentRunner.run
AgentRunner._run_core
AgentRunner._request_model
AgentRunner._execute_tools
AgentRunner._run_tool
```

每次停下时检查：

- `iteration`
- `messages`
- `messages_for_model`
- `response.content`
- `response.tool_calls`
- `stop_reason`

## 6. 第三阶段：理解 Tool Calling

按下面顺序阅读：

1. [`nanobot/providers/base.py`](../nanobot/providers/base.py)
2. [`nanobot/agent/tools/base.py`](../nanobot/agent/tools/base.py)
3. [`nanobot/agent/tools/registry.py`](../nanobot/agent/tools/registry.py)
4. [`nanobot/agent/tools/loader.py`](../nanobot/agent/tools/loader.py)

### 6.1 ToolCallRequest

`ToolCallRequest` 是模型生成的执行意图，主要包含：

- `id`：本次调用的唯一标识。
- `name`：要调用的工具名。
- `arguments`：模型生成的参数。

### 6.2 Tool

每个 Tool 最重要的四部分是：

```text
name         模型调用时使用的精确名称
description  告诉模型工具能做什么
parameters   JSON Schema，告诉模型参数格式
execute      本地真正执行代码
```

Tool 的描述和 Schema 也是 Prompt 的一部分。描述不清楚会导致模型选错工具或生成
错误参数。

### 6.3 ToolRegistry

重点看：

- `get_definitions()`：把工具转成发给模型的 Schema。
- `prepare_call()`：精确查找工具、转换参数并做 Schema 校验。
- `execute()`：执行工具并把可恢复错误返回给模型。

注意：工具名必须精确匹配。Registry 可以提示相似名称，但不会自动执行另一个具有
副作用的工具。

### 6.4 ToolLoader

ToolLoader 负责发现内置工具和外部插件，然后把启用的工具注册到 ToolRegistry。
它只在装配阶段工作，不参与每一次工具执行。

### 实践任务

实现一个只读练习工具，例如 `count_words(text)`：

1. 定义名称、描述和参数 Schema。
2. 注册到 ToolRegistry。
3. Mock Provider 第一次返回对应 ToolCallRequest。
4. 验证工具执行结果被追加为 `role="tool"`。
5. Mock Provider 第二次返回最终答案。

## 7. 第四阶段：理解 Context

依次阅读：

- [`nanobot/agent/context.py`](../nanobot/agent/context.py)
- [`nanobot/agent/context_governance.py`](../nanobot/agent/context_governance.py)

### 7.1 ContextBuilder

重点看：

- `build_system_prompt()`
- `build_messages()`

System Prompt 可能包含：

- Agent 身份和平台规则。
- 工作区中的 `AGENTS.md`、`SOUL.md`、`USER.md`。
- Tool 使用契约。
- 长期 Memory。
- Skill 摘要或完整 Skill 内容。
- Session 摘要和运行时上下文。

最终模型请求通常是：

```text
system prompt
session history
current user message
```

### 7.2 ContextGovernor

ContextGovernor 处理“模型输入是否合法、是否过长”：

- 删除非法或残缺的工具调用。
- 清理孤立 Tool Result。
- 为缺失的 Tool Result 添加占位内容。
- 限制工具结果长度。
- 必要时把大型结果持久化到文件。
- 根据上下文窗口裁剪历史。

需要特别注意：

```text
messages            真实、需要持久化的会话历史
messages_for_model  当前请求临时修复或裁剪后的副本
```

不能为了减少 Token 而直接破坏原始 Session。

## 8. 第五阶段：理解 AgentLoop

核心文件：

- [`nanobot/agent/loop.py`](../nanobot/agent/loop.py)

AgentLoop 是产品层编排器，负责：

- 从 MessageBus 消费 InboundMessage。
- 计算 Session Key。
- 选择 Workspace Scope。
- 加载 Session 历史。
- 调用 ContextBuilder。
- 创建 AgentRunSpec 并调用 AgentRunner。
- 保存本轮消息。
- 发布 OutboundMessage。

### AgentLoop 与 AgentRunner 的区别

| 模块 | 主要职责 |
|---|---|
| AgentLoop | Session、Workspace、Context、消息路由、持久化 |
| AgentRunner | LLM 调用、Tool 执行、迭代和终止条件 |

第一遍重点看：

- `run()`
- `_dispatch()`
- `_process_message()`

普通消息在 AgentLoop 中通过 TurnState 状态机完成恢复、准备、运行、保存和回复组装。

第一遍可以跳过：

- Cron 和本地 Trigger。
- Subagent 完成消息。
- WebUI 专用事件。
- Goal 持续运行。
- 自动压缩和崩溃恢复细节。

## 9. 第六阶段：理解 Session 和 Memory

阅读：

- [`nanobot/session/manager.py`](../nanobot/session/manager.py)
- [`nanobot/agent/memory.py`](../nanobot/agent/memory.py)
- [`memory.md`](memory.md)

### Session

Session 保存近期对话消息，下一轮会从中取出部分历史重新发送给模型。

重点看：

- `Session.get_history()`
- `SessionManager.get_or_create()`
- `SessionManager.save()`

SessionManager 使用临时文件和原子替换保存 JSONL，避免进程中断后留下半个会话文件。

### Memory

Memory 是长期信息，主要存放在工作区的：

```text
memory/MEMORY.md
memory/history.jsonl
SOUL.md
USER.md
```

区别如下：

| 数据 | 用途 | 如何进入模型 |
|---|---|---|
| Session | 近期对话过程 | 作为历史 messages 重放 |
| Memory | 长期事实和偏好 | 加入 System Prompt |
| Dream | 定期整理过程 | 从历史提炼并更新 Memory |

## 10. 第七阶段：理解 Provider

阅读顺序：

1. [`nanobot/providers/base.py`](../nanobot/providers/base.py)
2. [`nanobot/providers/registry.py`](../nanobot/providers/registry.py)
3. [`nanobot/providers/factory.py`](../nanobot/providers/factory.py)
4. [`nanobot/agent/model_runtime.py`](../nanobot/agent/model_runtime.py)
5. 最后再看具体 Provider 实现。

### 重点概念

- Provider：模型服务适配器。
- Model：Provider 下的具体模型 ID。
- ModelPreset：模型、Provider 和生成参数的组合。
- LLMRuntime：某一轮 Agent 实际使用的不可变运行快照。
- ProviderSpec：描述 Provider 如何匹配、鉴权和选择后端的静态元数据。

Provider 层的目标是把不同厂商的协议统一成：

```text
messages + tools + generation settings
                 ->
LLMResponse(content, tool_calls, usage, error)
```

初学阶段只需深入一个 OpenAI-compatible Provider。Anthropic、Bedrock、Codex、
Copilot 等特殊实现可以后看。

## 11. 最后阅读的模块

### MessageBus 和 Channel

阅读：

- [`nanobot/bus/events.py`](../nanobot/bus/events.py)
- [`nanobot/bus/queue.py`](../nanobot/bus/queue.py)
- [`nanobot/channels/base.py`](../nanobot/channels/base.py)
- [`nanobot/channels/manager.py`](../nanobot/channels/manager.py)

先理解 BaseChannel 和 ChannelManager，再选择一个具体平台实现阅读。没有必要把所有
Telegram、Discord、Slack、飞书等适配器都读一遍。

### Skill 和 Hook

阅读：

- [`nanobot/agent/skills.py`](../nanobot/agent/skills.py)
- [`nanobot/agent/hook.py`](../nanobot/agent/hook.py)

Skill 是加入 Prompt 的知识说明，Hook 是 Runner 生命周期的代码扩展点，两者不要混淆。

### 安全边界

阅读：

- [`nanobot/security/network.py`](../nanobot/security/network.py)
- [`nanobot/security/workspace_policy.py`](../nanobot/security/workspace_policy.py)
- [`nanobot/security/workspace_access.py`](../nanobot/security/workspace_access.py)

Agent 可以操作文件、Shell 和网络，因此安全检查是功能的一部分：

- Workspace Policy 防止访问未授权路径。
- SSRF Guard 防止访问内网、回环和云元数据地址。
- 应用层路径检查不等于操作系统进程隔离。

## 12. 推荐的一周学习安排

| 时间 | 学习内容 | 产出 |
|---|---|---|
| 第 1 天 | LLM 消息角色、Token、Tool Calling | 手动画出一次 Tool Calling 消息序列 |
| 第 2 天 | Runner Core 测试 | 能解释两次 Provider 调用的 messages 差异 |
| 第 3 天 | AgentRunner._run_core | 能解释循环、continue、break 和 max_iterations |
| 第 4 天 | Tool、Registry、Loader | 完成一个 Mock Tool 测试 |
| 第 5 天 | ContextBuilder、ContextGovernor | 能说清 Prompt 来源和 Token 裁剪 |
| 第 6 天 | AgentLoop、Session、Memory | 能解释一轮消息如何保存和恢复 |
| 第 7 天 | Provider、Channel、安全边界 | 能指出新增 Provider、Tool、Channel 应修改的位置 |

## 13. 阅读源码时的检查问题

每阅读一个函数，可以使用下面的问题检查自己是否真正理解：

1. 这个函数属于产品层、模型层还是工具层。
2. 输入数据是什么，输出数据是什么。
3. 它会不会修改 Session 或外部状态。
4. 它操作的 messages 是持久化原始数据，还是发给模型的临时副本。
5. 出错后是终止整个 Run，还是作为 Tool Result 返回给模型。
6. 是否存在 Token、超时、循环次数或并发限制。
7. 这个行为应该由确定性代码完成，还是交给 LLM 决策。

## 14. 暂时不要投入太多时间的部分

在理解主链路前，暂时跳过：

- WebUI 页面和 WebSocket 协议细节。
- 每一个聊天平台 Channel。
- 每一个 Provider 的兼容性分支。
- Cron、Heartbeat、Trigger。
- Dream 的完整整理策略。
- Subagent 和 Sustained Goal。
- OAuth 登录和后台 Gateway 服务管理。

这些模块都建立在 AgentLoop、AgentRunner、Context、Tool 和 Session 之上。先掌握
主链路，再阅读高级模块会容易很多。

## 15. 最核心的验收标准

如果能够不看源码解释下面这段过程，就已经完成了 Agent 框架的核心入门：

```text
框架把 System Prompt、历史记录和用户消息发送给 LLM。
LLM 根据 Tool Schema 返回工具名称和 JSON 参数。
AgentRunner 通过 ToolRegistry 校验并执行工具。
工具结果作为 role=tool 消息追加到 messages。
AgentRunner 再次调用 LLM。
LLM 基于原始问题和工具结果生成最终回答。
AgentLoop 保存本轮消息，并通过原 Channel 回复用户。
```

阅读过程中最值得持续观察的变量不是某个复杂类，而是每次模型请求前的 `messages`。
只要能够解释其中每条消息为什么存在，就基本理解了这个 Agent 框架。
