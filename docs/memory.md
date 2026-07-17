# AI Agent Memory in nanobot

# nanobot 中的 AI 智能体记忆

This page explains how nanobot implements long-term AI agent memory: session
history, compressed archives, durable knowledge files, Dream consolidation, and
Git-backed memory changes.

此页面解释了 nanobot 如何实现长期 AI 代理内存：会话历史、压缩档案、持久化知识文件、Dream 整合以及 Git 备份的内存变更。

nanobot's memory is built on a simple belief: memory should feel alive, but it should not feel chaotic.

nanobot 的内存建立在一个简单的信念之上：内存应当感觉鲜活，但不应感觉混乱。

Good memory is not a pile of notes. It is a quiet system of attention. It notices what is worth keeping, lets go of what no longer needs the spotlight, and turns lived experience into something calm, durable, and useful.

良好的记忆不是一堆笔记。它是一个安静的关注系统。它注意到值得保留的内容，放手不再需要聚光灯的内容，并将经历过的体验转化为平静、持久且有用的东西。

That is the shape of memory in nanobot.

这就是 nanobot 中内存的形态。

## The Design

## 设计

nanobot does not treat memory as one giant file.

nanobot 并不将内存视为一个巨大的文件。

It separates memory into layers, because different kinds of remembering deserve different tools:

它将内存划分为层级，因为不同类型的记忆需要不同的工具：

- `session.messages` holds the living short-term conversation.
- `memory/history.jsonl` is the running archive of compressed past turns.
- `SOUL.md`, `USER.md`, and `memory/MEMORY.md` are the durable knowledge files.
- `GitStore` records how those durable files change over time.

- `session.messages` 存储活跃的短期对话。
- `memory/history.jsonl` 是压缩过去轮次的持续归档。
- `SOUL.md`、`USER.md` 和 `memory/MEMORY.md` 是持久化知识文件。
- `GitStore` 记录这些持久化文件随时间的变化。

This keeps the system light in the moment, but reflective over time.

这保持了系统在当下的轻量，同时实现了随时间的反思。

## The Flow

## 流程

Memory moves through nanobot in two stages.

内存在 nanobot 中通过两个阶段流动。

### Stage 1: Consolidator

### 阶段 1：Consolidator

When a conversation grows large enough to pressure the context window, nanobot does not try to carry every old message forever.

当对话增长到足以给上下文窗口带来压力时，nanobot 并不尝试永久保留每条旧消息。

Instead, the `Consolidator` summarizes the oldest safe slice of the conversation and appends that summary to `memory/history.jsonl`.

取而代之，`Consolidator` 会总结对话中最古老的安全片段，并将该摘要追加到 `memory/history.jsonl` 中。

This file is:

此文件具有以下特点：

- append-only
- cursor-based
- optimized for machine consumption first, human inspection second

- 仅追加
- 基于游标
- 优先优化机器消费，其次为人工检查

Each line is a JSON object:

每一行都是一个 JSON 对象：

```json
{"cursor": 42, "timestamp": "2026-04-03 00:02", "content": "- User prefers dark mode\n- Decided to use PostgreSQL"}
```

It is not the final memory. It is the material from which final memory is shaped.

它并非最终记忆。它是用于塑造最终记忆的原材料。

### Stage 2: Dream

### 阶段 2：Dream

`Dream` is the slower, more thoughtful layer. It runs on a cron schedule by default and can also be triggered manually.

`Dream` 是较慢、更深思熟虑的层级。它默认通过 cron 调度运行，也可以手动触发。

Dream reads:

Dream 读取以下内容：

- new entries from `memory/history.jsonl`
- the current `SOUL.md`
- the current `USER.md`
- the current `memory/MEMORY.md`

- 来自 `memory/history.jsonl` 的新条目
- 当前的 `SOUL.md`
- 当前的 `USER.md`
- 当前的 `memory/MEMORY.md`

Then it edits the long-term files surgically in a single pass — not by rewriting everything, but by making the smallest honest change that keeps memory coherent.

然后它在单次遍历中精确编辑长期文件——不是重写全部内容，而是做出最小诚实的改动，以保持内存的连贯性。

This is why nanobot's memory is not just archival. It is interpretive.

这就是 nanobot 的内存不仅仅是归档的原因。它是解释性的。

## The Files

## 文件

```text
workspace/
├── SOUL.md              # The bot's long-term voice and communication style
├── USER.md              # Stable knowledge about the user
├── prompts/
│   ├── README.md        # Notes for memory guidance files
│   └── dream.md         # Optional instructions for how Dream organizes memory
└── memory/
    ├── MEMORY.md        # Project facts, decisions, and durable context
    ├── history.jsonl    # Append-only history summaries
    ├── .cursor          # Consolidator write cursor
    ├── .dream_cursor    # Dream consumption cursor
    └── .git/            # Version history for long-term memory files
```

These files play different roles:

这些文件扮演不同的角色：

- `SOUL.md` remembers how nanobot should sound.
- `USER.md` remembers who the user is and what they prefer.
- `MEMORY.md` remembers what remains true about the work itself.
- `history.jsonl` remembers what happened on the way there.

- `SOUL.md` 记忆纳米机器人应如何发声。
- `USER.md` 记忆用户是谁以及他们的偏好。
- `MEMORY.md` 记忆关于工作本身什么仍然为真。
- `history.jsonl` 记忆在此过程中的发生之事。

## Why `history.jsonl`

## 为什么是 `history.jsonl`

The old `HISTORY.md` format was pleasant for casual reading, but it was too fragile as an operational substrate.

旧的 `HISTORY.md` 格式便于休闲阅读，但作为操作底层数据太脆弱了。

`history.jsonl` gives nanobot:

`history.jsonl` 为纳米机器人提供：

- stable incremental cursors
- safer machine parsing
- easier batching
- cleaner migration and compaction
- a better boundary between raw history and curated knowledge

- 稳定的增量游标
- 更安全的机器解析
- 更简单的批处理
- 更清晰的迁移与压缩
- 在原始历史与精选知识之间更好的边界

You can still search it with familiar tools:

您仍然可以使用熟悉的工具对其进行搜索：

```bash
# grep
grep -i "keyword" memory/history.jsonl

# jq
cat memory/history.jsonl | jq -r 'select(.content | test("keyword"; "i")) | .content' | tail -20

# Python
python -c "import json; [print(json.loads(l).get('content','')) for l in open('memory/history.jsonl','r',encoding='utf-8') if l.strip() and 'keyword' in l.lower()][-20:]"
```

The difference is philosophical as much as technical:

这种区别既是哲学上的，也是技术上的：

- `history.jsonl` is for structure
- `SOUL.md`, `USER.md`, and `MEMORY.md` are for meaning

- `history.jsonl` 用于结构
- `SOUL.md`、`USER.md` 和 `MEMORY.md` 用于含义

## Commands

## 命令

Memory is not hidden behind the curtain. Users can inspect and guide it.

记忆并非隐藏在幕后。用户可以检查并引导它。

| Command | What it does |
|---------|--------------|
| `/dream` | Run Dream immediately |
| `/dream-log` | Show the latest Dream memory change |
| `/dream-log <sha>` | Show a specific Dream change |
| `/dream-restore` | List recent Dream memory versions |
| `/dream-restore <sha>` | Restore memory to the state before a specific change |
| `/dream-prompt` | Show how Dream is being guided for memory |
| `/dream-prompt init` | Create an editable Dream memory guide at `prompts/dream.md` |

| 命令 | 功能 |
|---------|--------------|
| `/dream` | 立即运行 Dream |
| `/dream-log` | 显示最新的 Dream 记忆变更 |
| `/dream-log <sha>` | 显示特定的 Dream 变更 |
| `/dream-restore` | 列出最近的 Dream 记忆版本 |
| `/dream-restore <sha>` | 将记忆恢复到特定变更之前的状态 |
| `/dream-prompt` | 显示 Dream 的记忆引导方式 |
| `/dream-prompt init` | 在 `prompts/dream.md` 创建可编辑的 Dream 记忆指南 |

These commands exist for a reason: automatic memory is powerful, but users should always retain the right to inspect, understand, and restore it.

这些命令存在是有原因的：自动记忆很强大，但用户始终应保留检查、理解并恢复它的权利。

## Versioned Memory

## 版本化记忆

After Dream changes long-term memory files, nanobot can record that change with `GitStore`.

当 Dream 修改长期记忆文件时，纳米机器人可以使用 `GitStore` 记录该变更。

This gives memory a history of its own:

这使记忆拥有了属于自己的历史：

- you can inspect what changed
- you can compare versions
- you can restore a previous state

- 您可以检查发生了什么变化
- 您可以比较不同版本
- 您可以恢复到之前的状态

That turns memory from a silent mutation into an auditable process.

这使记忆从静默的变异转变为可审计的过程。

## Guiding Dream

## 引导 Dream

Dream decides what to keep, update, or forget using nanobot's built-in memory instructions. Most users can leave this alone.

Dream 使用纳米机器人的内置记忆指令来决定保留、更新或遗忘什么。大多数用户可以不必理会这一点。

If one workspace needs a different memory style, create an editable guide:

如果某个工作区需要不同的记忆风格，请创建一个可编辑的指南：

```text
/dream-prompt init
```

This creates:

这会创建：

```text
workspace/prompts/dream.md
```

Edit that file in plain Markdown. When it has content, Dream follows it for this workspace before reading the latest conversation history. You do not need to paste history into the file; Dream adds the current `## Conversation History` block automatically.

使用纯 Markdown 编辑该文件。当其有内容时，Dream 在读取最新的对话历史之前将遵循它以管理此工作区的记忆。您无需将历史记录粘贴到文件中；Dream 会自动添加当前的 `## Conversation History` 块。

To return to nanobot's default behavior, delete `prompts/dream.md` or leave it empty.

要返回纳米机器人的默认行为，请删除 `prompts/dream.md` 或将其留空。

Each workspace has its own guide. Changing this file does not affect other nanobot workspaces.

每个工作空间都有自己的指南。更改此文件不会影响其他 nanobot 工作空间。

## Configuration

## 配置

Dream is configured under `agents.defaults.dream`:

Dream 在 `agents.defaults.dream` 下进行配置：

```json
{
  "agents": {
    "defaults": {
      "dream": {
        "intervalH": 2,
        "modelOverride": null,
        "maxBatchSize": 20,
        "maxIterations": 10
      }
    }
  }
}
```

| Field | Meaning |
|-------|---------|
| `intervalH` | How often Dream runs, in hours |
| `cron` | Cron expression override (takes precedence over `intervalH`) |
| `modelOverride` | Optional Dream-specific model override *(pending implementation)* |
| `maxBatchSize` | *(Deprecated — not used)* |
| `maxIterations` | *(Deprecated — not used)* |

| 字段 | 含义 |
|-------|---------|
| `intervalH` | Dream 的运行频率，以小时为单位 |
| `cron` | Cron 表达式覆盖（优先级高于 `intervalH`） |
| `modelOverride` | 可选的 Dream 专用模型覆盖 *(待实现)* |
| `maxBatchSize` | *(已弃用 — 未使用)* |
| `maxIterations` | *(已弃用 — 未使用)* |

In practical terms:

在实际操作中：

- `intervalH` is the normal way to configure Dream frequency. Internally it runs as an `every` schedule.
- `cron` overrides `intervalH` when set, allowing precise cron expressions (e.g. `0 */4 * * *`).
- `modelOverride` is reserved for a future release. Currently Dream uses the same model as the main agent.
- `maxBatchSize` and `maxIterations` are preserved for config compatibility but no longer affect behavior.

- `intervalH` 是配置 Dream 频率的常规方式。内部它作为 `every` 调度运行。
- `cron` 在设置时覆盖 `intervalH`，允许使用精确的 cron 表达式（例如 `0 */4 * * *`）。
- `modelOverride` 为未来的版本预留。目前 Dream 使用与主 agent 相同的模型。
- `maxBatchSize` 和 `maxIterations` 保留是为了配置兼容性，但不再影响行为。

## In Practice

## 实际应用

What this means in daily use is simple:

在日常使用中，这意味着：

- conversations can stay fast without carrying infinite context
- durable facts can become clearer over time instead of noisier
- the user can inspect and restore memory when needed

- 对话可以保持快速，而无需承载无限上下文
- 可靠的事实随时间推移会变得更加清晰，而不会变得更嘈杂
- 用户可以在需要时检查并恢复记忆

Memory should not feel like a dump. It should feel like continuity.

记忆不应感觉像是一堆杂乱无章的数据。它应该感觉是一种连贯性。

That is what this design is trying to protect.

这就是该设计试图保护的内容。
