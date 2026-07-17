# My Tool

# 我的工具

Let the agent sense and adjust its own runtime state — like asking a coworker "are you busy? can you switch to a bigger monitor?"

让智能体感知并调整其自身的运行时状态——就像向同事询问“你忙吗？能切换到更大的显示器吗？”

## Why You Need It

## 你为什么需要它

Normal tools let the agent operate on the outside world (read/write files, search code). But the agent knows nothing about itself — it doesn't know which model it's running on, how many iterations are left, or how many tokens it has consumed.

普通工具让智能体操作外部世界（读取/写入文件、搜索代码）。但智能体对自己的情况一无所知——它不知道自己在运行哪个模型，还剩多少次迭代，或者已经消耗了多少个令牌。

My tool fills this gap. With it, the agent can:

我的工具填补了这一空白。有了它，智能体可以：

- **Know who it is**: What model am I using? Where is my workspace? How many iterations remain?
- **Adapt on the fly**: Complex task? Expand the context window. Simple chat? Switch to a faster model.
- **Remember across turns**: Store notes in your scratchpad that persist into the next conversation turn.

- **认识它自己**：我在使用哪个模型？我的工作区在哪里？还剩多少次迭代？
- **动态适应**：复杂任务？扩展上下文窗口。简单聊天？切换到更快的模型。
- **跨轮次记忆**：在便笺中存储笔记，这些笔记会延续到下一个对话轮次。

## Configuration

## 配置

Enabled by default (read-only mode). The agent can check its state but not set it.

默认启用（只读模式）。智能体可以检查其状态，但不能设置。

```yaml
tools:
  my:
    enable: true       # default: true
    allow_set: false   # default: false (read-only)
```

To allow the agent to set its configuration (e.g. switch models, adjust parameters), set `tools.my.allow_set: true`.

要允许智能体设置其配置（例如切换模型、调整参数），请设置 `tools.my.allow_set: true`。

Legacy `tools.myEnabled` / `tools.mySet` keys are auto-migrated on load, and rewritten in-place the next time `nanobot onboard` refreshes the config.

旧的 `tools.myEnabled` / `tools.mySet` 键会在加载时自动迁移，并在下次 `nanobot onboard` 刷新配置时原地重写。

All modifications are held in memory only — restart restores defaults.

所有修改仅保存在内存中——重启后会恢复默认值。

---

## check — Check "my" current state

## check — 检查“我的”当前状态

Without parameters, returns a key config overview:

无参数时，返回一个键配置概览：

```text
my(action="check")
# → max_iterations: 40
#   context_window_tokens: 200000
#   model: 'anthropic/claude-sonnet-4-6'
#   workspace: PosixPath('/tmp/workspace')
#   provider_retry_mode: 'standard'
#   max_tool_result_chars: 16000
#   _current_iteration: 3
#   _last_usage: {'prompt_tokens': 45000, 'completion_tokens': 8000}
#   Note: prompt_tokens is cumulative across all turns, not current context window occupancy.
```

With a key parameter, drill into a specific config:

指定键参数时，深入查看特定配置：

```text
my(action="check", key="_last_usage.prompt_tokens")
# → How many prompt tokens I've used so far

my(action="check", key="model")
# → What model I'm currently running on

my(action="check", key="web_config.enable")
# → Whether web search is enabled
```

### What you can do with it

### 你可以用它做什么

| Scenario | How |
|----------|-----|
| "What model are you using?" | `check("model")` |
| "Which model preset is active?" | `check("model_preset")` |
| "How many more tool calls can you make?" | `check("max_iterations")` minus `check("_current_iteration")` |
| "How many tokens has this conversation used?" | `check("_last_usage")` — cumulative across all turns |
| "Where is your working directory?" | `check("workspace")` |
| "Show me your full config" | `check()` |
| "Are there any subagents running?" | `check("subagents")` — shows phase, iteration, elapsed time, tool events |

| 场景 | 方法 |
|----------|-----|
| “你在使用哪个模型？” | `check("model")` |
| “当前激活的是哪个模型预设？” | `check("model_preset")` |
| “你还可以进行多少次工具调用？” | `check("max_iterations")` 减去 `check("_current_iteration")` |
| “这次对话已经使用了多少令牌？” | `check("_last_usage")` — 所有轮次累计 |
| “你的工作目录在哪里？” | `check("workspace")` |
| “展示你的完整配置” | `check()` |
| “是否有子智能体在运行？” | `check("subagents")` — 显示阶段、迭代次数、已用时间、工具事件 |

---

## set — Runtime tuning

## set — 运行时调整

Changes take effect immediately, no restart required.

更改立即生效，无需重启。

```text
my(action="set", key="max_iterations", value=80)
# → Bump iteration limit from 40 to 80

my(action="set", key="model_preset", value="fast")
# → Switch to a configured model preset

my(action="set", key="model", value="fast-model")
# → Switch to a raw model and clear the active preset

my(action="set", key="context_window_tokens", value=262144)
# → Expand context window for long documents
```

You can also store custom state in your scratchpad:

你也可以在便笺中存储自定义状态：

```text
my(action="set", key="current_project", value="nanobot")
my(action="set", key="user_style_preference", value="concise")
my(action="set", key="task_complexity", value="high")
# → These values persist into the next conversation turn
```

### Protected parameters

### 受保护参数

These parameters have type and range validation — invalid values are rejected:

这些参数具有类型和范围验证——无效值会被拒绝：

| Parameter | Type | Range | Purpose |
|-----------|------|-------|---------|
| `max_iterations` | int | 1–100 | Max tool calls per conversation turn |
| `context_window_tokens` | int | 4,096–1,000,000 | Context window size |
| `model` | str | non-empty | LLM model to use |
| `model_preset` | str | configured preset name | Named preset to use |

| 参数 | 类型 | 范围 | 用途 |
|-----------|------|-------|---------|
| `max_iterations` | int | 1–100 | 每个对话轮次的最大工具调用次数 |
| `context_window_tokens` | int | 4,096–1,000,000 | 上下文窗口大小 |
| `model` | str | 非空 | 使用的 LLM 模型 |
| `model_preset` | str | 已配置的预设名称 | 使用的命名预设 |

Other parameters (e.g. `workspace`, `provider_retry_mode`, `max_tool_result_chars`) can be set freely, as long as the value is JSON-safe.

其他参数（如 `workspace`、`provider_retry_mode`、`max_tool_result_chars`）可以自由设置，只要其值为 JSON 安全即可。

---

## Practical Scenarios

## 实际场景

### "This task is complex, I need more room"

### “这个任务很复杂，我需要更多空间”

```text
Agent: This codebase is large, let me expand my context window to handle it.
→ my(action="set", key="context_window_tokens", value=262144)
```

### "Simple question, don't waste compute"

### "简单问题，别浪费计算资源"

```text
Agent: This is a straightforward question, let me switch to the fast preset.
→ my(action="set", key="model_preset", value="fast")
```

### "Remember user preferences across turns"

### "跨轮次记住用户偏好"

```text
Turn 1: my(action="set", key="user_prefers_concise", value=True)
Turn 2: my(action="check", key="user_prefers_concise")
# → True (still remembers the user likes concise replies)
```

### "Self-diagnosis"

### "自我诊断"

```text
User: "Why aren't you searching the web?"
Agent: Let me check my web config.
→ my(action="check", key="web_config.enable")
# → False
Agent: Web search is disabled — please set web.enable: true in your config.
```

### "Token budget management"

### "令牌预算管理"

```text
Agent: Let me check how much budget I have left.
→ my(action="check", key="_last_usage")
# → {"prompt_tokens": 45000, "completion_tokens": 8000}
Agent: I've used ~53k tokens total so far. I'll keep my remaining replies concise.
```

### "Subagent monitoring"

### "子代理监控"

```text
Agent: Let me check on the background tasks.
→ my(action="check", key="subagents")
# → 2 subagent(s):
#   [task-1] 'Code review'
#     phase: running, iteration: 5, elapsed: 12.3s
#     tools: read(✓), grep(✓)
#     usage: {'prompt_tokens': 8000, 'completion_tokens': 1200}
#   [task-2] 'Write tests'
#     phase: pending, iteration: 0, elapsed: 0.2s
#     tools: none
Agent: The code review is progressing well. The test task hasn't started yet.
```

---

## Safety Mechanisms

## 安全机制

Core design principle: **All modifications live in memory only. Restart restores defaults.** The agent cannot cause persistent damage.

核心设计原则：**所有修改仅存在于内存中。重启即恢复默认值。** 代理无法造成持久性破坏。

### Off-limits (BLOCKED)

### 禁止访问（BLOCKED）

Cannot be checked or modified — fully hidden:

无法被检查或修改 —— 完全隐藏：

| Category | Attributes | Reason |
|----------|-----------|--------|
| Core infrastructure | `bus`, `provider`, `_running` | Changes would crash the system |
| Tool registry | `tools` | Must not remove its own tools |
| Subsystems | `runner`, `sessions`, `consolidator`, etc. | Affects other users/sessions |
| Sensitive data | `_mcp_servers`, `_pending_queues`, etc. | Contains credentials and message routing |
| Security boundaries | `restrict_to_workspace`, `channels_config` | Bypassing would violate isolation |
| Python internals | `__class__`, `__dict__`, etc. | Prevents sandbox escape |

| 类别 | 属性 | 原因 |
|----------|-----------|--------|
| 核心基础设施 | `bus`, `provider`, `_running` | 更改会导致系统崩溃 |
| 工具注册表 | `tools` | 不能删除其自身的工具 |
| 子系统 | `runner`, `sessions`, `consolidator` 等 | 影响其他用户/会话 |
| 敏感数据 | `_mcp_servers`, `_pending_queues` 等 | 包含凭据和消息路由 |
| 安全边界 | `restrict_to_workspace`, `channels_config` | 绕过将违反隔离原则 |
| Python 内部组件 | `__class__`, `__dict__` 等 | 防止沙箱逃逸 |

### Read-only (check only)

### 只读（仅检查）

Can be checked but not set:

可以检查但不能设置：

| Category | Attributes | Reason |
|----------|-----------|--------|
| Subagent manager | `subagents` | Observable, but replacing breaks the system |
| Execution config | `exec_config` | Can check sandbox/enable status, cannot change it |
| Web config | `web_config` | Can check enable status, cannot change it |
| Iteration counter | `_current_iteration` | Updated by runner only |

| 类别 | 属性 | 原因 |
|----------|-----------|--------|
| 子代理管理器 | `subagents` | 可观察，但替换会破坏系统 |
| 执行配置 | `exec_config` | 可检查沙箱/启用状态，不能更改 |
| Web 配置 | `web_config` | 可检查启用状态，不能更改 |
| 迭代计数器 | `_current_iteration` | 仅由 runner 更新 |

### Sensitive field protection

### 敏感字段保护

Sub-fields matching sensitive names (`api_key`, `password`, `secret`, `token`, etc.) are blocked from both check and set, regardless of parent path. This prevents credential leaks via dot-path traversal (e.g. `web_config.search.api_key`).

匹配敏感名称（如 `api_key`、`password`、`secret`、`token` 等）的子字段被禁止进行检查和设置，无论其父路径如何。这可以防止通过点路径遍历（例如 `web_config.search.api_key`）泄露凭据。
