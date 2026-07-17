# In-Chat Commands

# 聊天内命令

These commands work inside chat channels and interactive agent sessions:

这些命令可在聊天频道和交互式代理会话中使用：

| Command | Description |
|---------|-------------|
| `/new` | Stop current task and start a new conversation |
| `/stop` | Stop the current task |
| `/restart` | Restart the bot |
| `/status` | Show bot status |
| `/model` | Show the current model and available model presets |
| `/model <preset>` | Switch the runtime model preset for future turns |
| `/dream` | Run Dream memory consolidation now |
| `/dream-log` | Show the latest Dream memory change |
| `/dream-log <sha>` | Show a specific Dream memory change |
| `/dream-restore` | List recent Dream memory versions |
| `/dream-restore <sha>` | Restore memory to the state before a specific change |
| `/dream-prompt` | Show how Dream is being guided for memory |
| `/dream-prompt init` | Create an editable Dream memory guide at `prompts/dream.md` |
| `/skill` | List enabled skills and their descriptions |
| `/trigger` | Show local trigger usage |
| `/trigger <name>` | Create a named local trigger for the current chat/session |
| `/pairing` | List pending pairing requests |
| `/pairing approve <code>` | Approve a pairing code |
| `/pairing deny <code>` | Deny a pending pairing request |
| `/pairing revoke <user_id>` | Revoke a previously approved user on the current channel |
| `/pairing revoke <channel> <user_id>` | Revoke a previously approved user on a specific channel |
| `/help` | Show available in-chat commands |

| 命令 | 描述 |
|---------|-------------|
| `/new` | 停止当前任务并开始新对话 |
| `/stop` | 停止当前任务 |
| `/restart` | 重启机器人 |
| `/status` | 显示机器人状态 |
| `/model` | 显示当前模型和可用模型预设 |
| `/model <preset>` | 为后续轮次切换运行时模型预设 |
| `/dream` | 立即运行 Dream 内存整合 |
| `/dream-log` | 显示最新的 Dream 内存变更 |
| `/dream-log <sha>` | 显示特定的 Dream 内存变更 |
| `/dream-restore` | 列出最近的 Dream 内存版本 |
| `/dream-restore <sha>` | 将内存恢复到特定变更之前的状态 |
| `/dream-prompt` | 显示 Dream 在内存方面的引导方式 |
| `/dream-prompt init` | 在 `prompts/dream.md` 创建可编辑的 Dream 内存引导 |
| `/skill` | 列出已启用的技能及其描述 |
| `/trigger` | 显示本地触发器用法 |
| `/trigger <name>` | 为当前聊天/会话创建命名本地触发器 |
| `/pairing` | 列出待处理的配对请求 |
| `/pairing approve <code>` | 批准配对码 |
| `/pairing deny <code>` | 拒绝待处理的配对请求 |
| `/pairing revoke <user_id>` | 撤销当前频道中先前批准的用户 |
| `/pairing revoke <channel> <user_id>` | 撤销特定频道中先前批准的用户 |
| `/help` | 显示可用的聊天内命令 |

## Pairing

## 配对

When someone sends a DM to the bot and isn't on the allowlist — whether it's a new user or an existing user on a new channel — nanobot automatically replies with a **pairing code** (like `ABCD-EFGH`) that expires in 10 minutes. To grant them access:

当有人向机器人发送 DM 且不在白名单中——无论是新用户还是在新频道上的现有用户——nanobot 会自动回复一个 **配对码**（如 `ABCD-EFGH`），该配对码在 10 分钟后过期。要授予其访问权限：

```text
/pairing approve ABCD-EFGH
```

To see who's waiting, use `/pairing`. To remove someone later, use `/pairing revoke <user_id>` — you can find user IDs in the `/pairing list` output.

要查看等待配对的人，请使用 `/pairing`。稍后要移除某人，请使用 `/pairing revoke <user_id>`——您可以在 `/pairing list` 的输出中找到用户 ID。

See [Configuration: Pairing](./configuration.md#pairing) for the full setup guide.

有关完整设置指南，请参阅 [配置：配对](./configuration.md#pairing)。

## Model Presets

## 模型预设

Use `/model` to inspect the current runtime model:

使用 `/model` 查看当前运行时模型：

```text
/model
```

The response shows the current model, the current preset, and the available preset names. Named presets come from the top-level `modelPresets` config and are the recommended way to configure model choices. `default` is always available and represents the model settings from direct `agents.defaults.*` fields.

响应结果会显示当前模型、当前预设以及可用预设名称。命名预设来自顶层 `modelPresets` 配置，是配置模型选择的推荐方式。`default` 始终可用，代表来自直接 `agents.defaults.*` 字段的模型设置。

To switch presets for future turns:

要切换后续轮次的预设：

```text
/model fast
/model deep
/model default
```

Preset names come from the top-level `modelPresets` config. Switching is runtime-only: it does not rewrite `config.json`, and an in-progress turn keeps using the model it started with. See [Configuration: Model presets](./configuration.md#model-presets) for setup details.

预设名称来自顶层 `modelPresets` 配置。切换仅在运行时进行：它不会重写 `config.json`，进行中的轮次将继续使用其启动时的模型。有关设置详情，请参阅 [配置：模型预设](./configuration.md#model-presets)。

## Local triggers

## 本地触发器

Use `/trigger <name>` when a local script or another service should be able to
send a message into the current chat/session later. A name is required; plain
`/trigger` only shows the usage hint.

当本地脚本或另一个服务需要向当前聊天/会话发送消息时，请使用 `/trigger <name>`。需要提供一个名称；仅使用 `/trigger` 只会显示用法提示。

Create the trigger from the chat where future messages should arrive:

在应该接收未来消息的聊天中创建触发器：

```text
/trigger PR review
```

nanobot replies with a trigger ID and a command shaped like:

nanobot 会回复一个触发器 ID 和一个类似以下格式的命令：

```bash
nanobot trigger trg_8K4P2Q9X "Review PR #4502"
```

Replace `"Review PR #4502"` with the message you want nanobot to receive. The
trigger is bound to the session where it was created, so the message goes back
to that same chat. Keep `nanobot gateway` running so trigger messages can be
delivered. The trigger message starts an automation turn recorded in that
session with the message you passed to the CLI; it is not treated as a normal
user message. If that session is already running a turn, the trigger waits
until the session is idle instead of being injected into the active turn.

将 `"Review PR #4502"` 替换为希望 nanobot 接收的消息。该触发器绑定到创建它的会话，因此消息会发回同一个聊天。保持 `nanobot gateway` 运行，以便触发消息能够送达。触发消息会启动在该会话中记录的一次自动化轮次，传递给 CLI 的消息即为内容；它不会被视为普通用户消息。如果该会话已经在运行轮次，触发器会等待会话变为空闲状态，而不是注入到活动轮次中。

Trigger deliveries are stored in the workspace until their linked agent turn
finishes successfully. If the gateway exits after claiming a delivery but before
the turn completes, the next gateway start requeues that delivery. This is an
at-least-once local queue: a delivery may run more than once if the process
exits at the wrong time, so external scripts should make repeated trigger
messages safe. If the delivery reaches the agent and the agent turn fails, the
delivery is marked failed in Automations instead of retrying forever.

触发投递会存储在工作区中，直到其关联的代理轮次成功完成。如果网关在声明投递后但在轮次完成前退出，下一次网关启动会重新排队该投递。这是一个至少一次的本地队列：如果进程在错误的时间退出，投递可能会运行多次，因此外部脚本应确保重复触发消息是安全的。如果投递到达代理且代理轮次失败，投递会在 Automations 中被标记为失败，而不是无限重试。

For longer or generated content, omit the message argument and pipe stdin:

对于较长或生成的内容，请省略消息参数并使用 stdin 管道：

```bash
printf '%s\n' "Review the latest failed CI job" | nanobot trigger trg_8K4P2Q9X
```

If an external webhook should wake nanobot up, run your own small webhook
service and have it call the trigger command after it builds the final message:

如果外部 webhook 应唤醒 nanobot，请运行您自己的小型 webhook 服务，并在构建最终消息后调用触发命令：

```bash
nanobot trigger <trigger-id> "<message>"
```

If you run multiple nanobot instances, pass the same config or workspace
selector used by the gateway:

如果您运行多个 nanobot 实例，请传递网关所使用的相同配置或工作区选择器：

```bash
nanobot trigger --config ./bot-a/config.json trg_8K4P2Q9X "Nightly report"
nanobot trigger --workspace ./bot-a/workspace trg_8K4P2Q9X "Nightly report"
```

Manage triggers from the WebUI Automations view. You can search, pause/resume,
rename, delete, and copy the trigger command there. A session may have multiple
triggers, just like it may have multiple scheduled automations.

可以从 WebUI Automations 视图中管理触发器。您可以在那里搜索、暂停/恢复、重命名、删除和复制触发器命令。一个会话可以有多个触发器，就像它可以有多个计划自动化一样。

See [Automations](./automations.md) for how local triggers fit with scheduled
automations, heartbeat, and gateway delivery.

有关本地触发器如何与计划自动化、心跳和网关投递配合使用，请参阅 [Automations](./automations.md)。

## Periodic Tasks

## 定期任务

Periodic background checks are driven by `HEARTBEAT.md` in your workspace (`~/.nanobot/workspace/HEARTBEAT.md`). When `nanobot gateway` starts, it registers a protected heartbeat cron job by default. Every 30 minutes, that job checks the file; if it finds tasks under `## Active Tasks`, the agent executes them and delivers only results that pass the notification gate to your most recently active chat channel. If there are no active tasks, or the result is routine with nothing useful to report, the heartbeat is skipped silently.

定期后台检查由您工作区中的 `HEARTBEAT.md` 驱动（`~/.nanobot/workspace/HEARTBEAT.md`）。当 `nanobot gateway` 启动时，默认会注册一个受保护的心跳 cron 任务。每隔 30 分钟，该任务会检查文件；如果它在 `## Active Tasks` 下找到任务，代理会执行它们，并且仅将通过通知阈值的投递结果发送给您最近活动的聊天频道。如果没有活动任务，或结果属于常规情况且没有可报告的有用信息，则静默跳过心跳。

Use heartbeat for recurring checks that should usually stay quiet. User-created cron jobs are different: they run as scheduled turns in the chat/session where they were created and normally deliver the result back to that channel.

对于通常应该保持安静的定期检查，使用心跳。用户创建的定时任务有所不同：它们在创建它们的聊天/会话中按计划运行，通常将结果返回到该频道。

**Setup:** edit `~/.nanobot/workspace/HEARTBEAT.md` (created automatically by `nanobot onboard`):

**设置：** 编辑 `~/.nanobot/workspace/HEARTBEAT.md`（由 `nanobot onboard` 自动创建）：

```markdown
## Active Tasks

- Check weather forecast and notify me only if storms are expected
- Scan inbox for urgent emails and notify me if any are found
```

The agent can also manage this file itself - ask it to "add a periodic background check" or "check this periodically but only notify me if something changes" and it will update `HEARTBEAT.md` for you. Completed tasks should be deleted from the file, not moved to another section.

代理也可以自行管理此文件——要求它“添加一个周期性后台检查”或“定期检查此内容，但仅在发生变化时通知我”，它会为你更新 `HEARTBEAT.md`。完成的任务应从文件中删除，而不是移动到另一部分。

You can change the interval or disable the built-in heartbeat in `~/.nanobot/config.json`:

你可以在 `~/.nanobot/config.json` 中更改间隔或禁用内置心跳：

```json
{
  "gateway": {
    "heartbeat": {
      "enabled": true,
      "intervalS": 1800
    }
  }
}
```

The heartbeat job is visible in `cron(action="list")` as `heartbeat`, but it is system-managed and cannot be removed with the `cron` tool. To stop it, set `gateway.heartbeat.enabled` to `false` and restart the gateway.

心跳任务在 `cron(action="list")` 中显示为 `heartbeat`，但它是由系统管理的，无法使用 `cron` 工具移除。要停止它，请将 `gateway.heartbeat.enabled` 设置为 `false` 并重启网关。

> **Note:** The gateway must be running (`nanobot gateway`) and you must have chatted with the bot at least once so it knows which channel to deliver to.

> **注意：** 网关必须正在运行（`nanobot gateway`），并且你必须至少与机器人聊天一次，以便它知道要发送到哪个频道。
