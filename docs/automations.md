# Automations

# 自动化

<!-- Meta description: Create, run, and manage nanobot scheduled automations, local triggers, and heartbeat-backed background checks. -->

Automations are agent turns that run later in a linked chat/session. Use them
when nanobot should do work without someone actively typing: reminders,
recurring checks, nightly summaries, CI follow-ups, local script reports, or
webhook-driven events.

自动化是会在链接的聊天/会话中稍后运行的代理回合。当 nanobot 应该在没有有人主动输入的情况下执行工作时使用它们：提醒、周期性检查、夜间摘要、CI 后续跟进、本地脚本报告或 webhook 驱动的事件。

Create automations from the chat, channel, or WebUI session where the result
should appear. That lets nanobot keep the right session history, workspace, and
reply target.

在结果应该出现的聊天、频道或 WebUI 会话中创建自动化。这能让 nanobot 保留正确的会话历史、工作区和回复目标。

## Choose an Automation Type

## 选择自动化类型

| Type | Starts from | Best for | Created with |
|---|---|---|---|
| Scheduled automation | Time, interval, or cron expression | Recurring reminders, scheduled summaries, one-time future tasks | Ask nanobot in the target session to schedule it with the `cron` tool |
| Local trigger | A local `nanobot trigger ...` command | CI jobs, webhooks, shell scripts, generated reports | `/trigger <name>` in the target session |
| Heartbeat | Protected system schedule | Quiet recurring checks that should only report useful results | Edit `<workspace>/HEARTBEAT.md` |

| 类型 | 起始 | 最适合 | 创建方式 |
|---|---|---|---|
| 定时自动化 | 时间、间隔或 cron 表达式 | 周期性提醒、定时摘要、一次性未来任务 | 在目标会话中要求 nanobot 使用 `cron` 工具安排它 |
| 本地触发 | 本地 `nanobot trigger ...` 命令 | CI 任务、webhook、shell 脚本、生成的报告 | 在目标会话中使用 `/trigger <名称>` |
| 心跳 | 保护的系统计划 | 静默周期性检查，只报告有用结果 | 编辑 `<workspace>/HEARTBEAT.md` |

The two user-created automation types are scheduled automations and local
triggers. Heartbeat uses the same background service but is system-managed and
protected from normal automation edits.

两种用户创建的自动化类型是定时自动化和本地触发。心跳使用相同的后台服务，但由系统管理，并受到普通自动化编辑的保护。

## Before You Create One

## 创建之前

Keep `nanobot gateway` running. The gateway owns background delivery for chat
apps, WebUI sessions, scheduled automations, local triggers, heartbeat, and
Dream jobs.

保持 `nanobot gateway` 运行。gateway 拥有聊天应用、WebUI 会话、定时自动化、本地触发、心跳和 Dream 作业的后台投递。

Use the same workspace and config for the gateway and any process that sends
local trigger messages. If you run multiple nanobot instances, pass the matching
`--config` or `--workspace` option to `nanobot trigger`.

为 gateway 和任何发送本地触发消息的进程使用相同的工作区和配置。如果您运行多个 nanobot 实例，请将匹配的 `--config` 或 `--workspace` 选项传递给 `nanobot trigger`。

Create each automation from the target session. An automation without a linked
chat/session cannot be enabled or run from the WebUI because nanobot would not
know where to deliver the turn.

每个自动化都应在目标会话中创建。如果没有链接的聊天/会话，自动化无法从 WebUI 启用或运行，因为 nanobot 不知道应将回合投递到哪里。

## Scheduled Automations

## 定时自动化

Scheduled automations are created by the agent's `cron` tool. In practice, ask
nanobot from the target chat or WebUI session:

定时自动化由代理的 `cron` 工具创建。实际上，在目标聊天或 WebUI 会话中要求 nanobot：

```text
Every weekday at 9am, check open pull requests and summarize blockers here.
```

or:

或者：

```text
Tomorrow at 4pm, remind me to send the release notes.
```

The cron tool supports interval schedules, cron expressions, and one-time
scheduled tasks. Cron expressions can include an IANA timezone such as
`America/Vancouver`; otherwise nanobot uses the runtime default timezone.

cron 工具支持间隔计划、cron 表达式和一次性计划任务。cron 表达式可以包含一个 IANA 时区，例如 `America/Vancouver`；否则 nanobot 使用运行时默认时区。

Scheduled automations normally deliver the result back to the session where they
were created. Use them for work that should run on a predictable schedule and
report each run.

定时自动化通常将结果投递到创建它们的会话。它们适用于应按可预测计划运行并报告每次运行的工作。

For background checks that should stay quiet unless there is something useful to
report, use heartbeat instead of a user-created scheduled automation.

对于应保持静默除非有有用可报告内容的情况，请使用心跳而不是用户创建的定时自动化。

## Local Triggers

## 本地触发

Local triggers let a local script or external service send a message into a
specific nanobot session later.

本地触发允许本地脚本或外部服务稍后将消息发送到特定的 nanobot 会话。

Create the trigger from the chat or WebUI session where future messages should
arrive:

在应接收未来消息的聊天或 WebUI 会话中创建触发器：

```text
/trigger PR review
```

nanobot replies with a trigger ID and a command shaped like:

nanobot 以触发器 ID 和类似以下形状的命令回复：

```bash
nanobot trigger trg_8K4P2Q9X "Review PR #4502"
```

Replace the quoted text with the message nanobot should receive. For generated
or longer content, pipe stdin:

将引号中的文本替换为 nanobot 应接收的消息。对于生成或较长的内容，使用 stdin 管道：

```bash
generate-report | nanobot trigger trg_8K4P2Q9X
```

For multiple instances, use the same config or workspace selector as the
gateway:

对于多个实例，请使用与 gateway 相同的配置或工作区选择器：

```bash
nanobot trigger --config ./bot-a/config.json trg_8K4P2Q9X "Nightly report"
nanobot trigger --workspace ./bot-a/workspace trg_8K4P2Q9X "Nightly report"
```

nanobot does not provide a built-in public webhook receiver for local triggers.
If GitHub, CI, or another external system should wake nanobot, run your own
small webhook service and have it call `nanobot trigger` after it builds the
final message.

nanobot 不为本地触发提供内置的公共 webhook 接收器。如果 GitHub、CI 或其他外部系统应唤醒 nanobot，请运行您自己的小型 webhook 服务，并在构建最终消息后调用 `nanobot trigger`。

## Heartbeat

## 心跳

Heartbeat is for recurring workspace checks that should usually stay quiet. It
reads `<workspace>/HEARTBEAT.md`, executes active tasks, and sends only useful or
actionable results to the most recently active chat target.

心跳用于应通常保持静默的周期性工作区检查。它读取 `<workspace>/HEARTBEAT.md`，执行活动任务，并将只有有用或可操作的结果发送到最近活跃的聊天目标。

Use heartbeat for checks such as "watch this repo for important failures" or
"periodically inspect this workspace and only tell me when action is needed." Use
a scheduled automation instead when every run should produce a visible reminder
or report.

使用心跳检查，例如“监视此仓库是否有重要失败”或“定期检查此工作区，仅在需要采取行动时告诉我。”如果每次运行都应该产生可见的提醒或报告，请使用计划自动化（Scheduled automation）代替。

Heartbeat is enabled by default when `nanobot gateway` starts. Configure it in
[`configuration.md#gateway-heartbeat`](./configuration.md#gateway-heartbeat).

当 `nanobot gateway` 启动时，心跳默认启用。请在 [`configuration.md#gateway-heartbeat`](./configuration.md#gateway-heartbeat) 中配置。

## Manage Automations

## 管理自动化

Use the WebUI Automations view to:

使用 WebUI 自动化视图来：

- filter by all, active, paused, needs-attention, or system jobs;
- search by task name, message, trigger command, linked chat, schedule, or
  status;
- sort by next run, last run, updated time, or name;
- run scheduled automations now;
- pause or resume, rename, or delete user-created automations;
- copy the CLI command for local triggers;
- inspect protected system automations without changing them.

- 按全部、活跃、暂停、需关注或系统任务进行筛选；
- 按任务名称、消息、触发命令、关联聊天、计划或状态进行搜索；
- 按下次运行、上次运行、更新时间或名称进行排序；
- 立即运行计划自动化；
- 暂停或恢复、重命名或删除用户创建的自动化；
- 复制用于本地触发器的 CLI 命令；
- 检查受保护的系统自动化而不进行更改。

Local triggers do not have a WebUI "Run now" action because each run needs a
message. Copy the `nanobot trigger ...` command from the WebUI and replace
`"message"` with the content that should be delivered.

本地触发器没有 WebUI“立即运行”操作，因为每次运行都需要一条消息。从 WebUI 复制 `nanobot trigger ...` 命令，并将 `"message"` 替换为应传递的内容。

## Delivery and Reliability

## 交付与可靠性

Automation delivery is workspace-local. Scheduled jobs and local trigger
deliveries use the same workspace as the gateway.

自动化交付是工作区本地的。计划任务和本地触发器交付使用与网关相同的工作区。

Local trigger messages are written to a durable queue. If the gateway is not
running yet, the message waits in that workspace. If the linked session is
already running a turn, the trigger waits until the session becomes idle instead
of being injected into the active turn.

本地触发器消息写入持久队列。如果网关尚未运行，消息将在此工作区等待。如果关联会话正在运行一轮，触发器将等待会话变为空闲，而不是注入到活跃轮次中。

The local trigger queue is at-least-once, not exactly-once. If the gateway exits
after claiming a delivery but before the linked turn completes, the next gateway
start requeues that delivery. External scripts should make repeated trigger
messages safe. If the delivery reaches the agent and the turn fails, the
delivery is marked failed instead of retrying forever.

本地触发器队列是至少一次交付，而不是恰好一次交付。如果网关在确认交付后但在关联轮次完成之前退出，下一个网关启动将重新排队该交付。外部脚本应使重复触发消息安全。如果交付到达代理且轮次失败，则将交付标记为失败，而不是无限重试。

Each local trigger delivery writes an audit record under
`<workspace>/triggers/runs`. Run one gateway consumer per workspace; the local
queue is not a distributed multi-consumer queue.

每个本地触发器交付在 `<workspace>/triggers/runs` 下写入一条审计记录。每个工作区运行一个网关消费者；本地队列不是分布式多消费者队列。

## Common Patterns

## 常见模式

For a nightly report, ask from the target session:

对于每晚报告，从目标会话请求：

```text
Every night at 9pm, review today's workspace changes and summarize anything I should handle tomorrow.
```

For a CI follow-up, create a trigger once:

对于 CI 后续操作，创建一次触发器：

```text
/trigger CI follow-up
```

Then have your CI or webhook adapter call:

然后让您的 CI 或 webhook 适配器调用：

```bash
nanobot trigger <trigger-id> "Build failed on main. Inspect the logs and suggest the next fix."
```

For a local report script:

对于本地报告脚本：

```bash
generate-report | nanobot trigger <trigger-id>
```

## Troubleshooting

## 故障排除

If an automation does not run, check that `nanobot gateway` is running, the
automation is enabled, and it was created from a linked chat/session.

如果自动化未运行，请检查 `nanobot gateway` 是否正在运行、自动化是否已启用，以及它是否从关联聊天/会话创建。

If a local trigger waits forever, confirm the command uses the same workspace or
config as the gateway.

如果本地触发器无限等待，请确认命令使用与网关相同的工作区或配置。

If a trigger message appears twice after a restart, treat it as expected
at-least-once delivery and make the external message idempotent.

如果触发消息在重启后出现两次，将其视为预期的至少一次交付，并使外部消息幂等。

If you need to edit, pause, resume, rename, delete, or inspect automations, use
the WebUI Automations view.

如果需要编辑、暂停、恢复、重命名、删除或检查自动化，请使用 WebUI 自动化视图。

## Related Docs

## 相关文档

- [`webui.md#automations`](./webui.md#automations) for the browser management view
- [`chat-commands.md#local-triggers`](./chat-commands.md#local-triggers) for `/trigger`
- [`cli-reference.md#local-triggers`](./cli-reference.md#local-triggers) for `nanobot trigger`
- [`configuration.md#gateway-heartbeat`](./configuration.md#gateway-heartbeat) for heartbeat settings
- [`guides/long-running-ai-agent.md`](./guides/long-running-ai-agent.md) for long-running agent work

- [`webui.md#automations`](./webui.md#automations) 用于浏览器管理视图
- [`chat-commands.md#local-triggers`](./chat-commands.md#local-triggers) 用于 `/trigger`
- [`cli-reference.md#local-triggers`](./cli-reference.md#local-triggers) 用于 `nanobot trigger`
- [`configuration.md#gateway-heartbeat`](./configuration.md#gateway-heartbeat) 用于心跳设置
- [`guides/long-running-ai-agent.md`](./guides/long-running-ai-agent.md) 用于长期运行的代理工作
