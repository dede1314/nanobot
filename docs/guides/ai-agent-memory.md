# How AI Agent Memory Works in nanobot

# nanobot 中的 AI 代理内存工作原理

This guide explains how to use nanobot's long-term AI agent memory: session
history, compressed archives, durable memory files, Dream consolidation, and
Git-backed memory changes.

本指南解释如何使用 nanobot 的长期 AI 代理内存：会话历史、压缩归档、持久化内存文件、梦境融合以及基于 Git 的内存变更。

## What you will build

## 你将构建的内容

- a workspace with persistent session history
- compressed history archives for older turns
- durable memory files such as `USER.md` and `MEMORY.md`
- a Dream workflow for curating long-term memory

- 拥有持久会话历史的 workspace
- 用于旧轮次的压缩历史归档
- 持久化内存文件，如 `USER.md` 和 `MEMORY.md`
- 用于整理长期记忆的梦境工作流

## When to use this

## 何时使用此功能

Use memory when an agent should remember stable preferences, project facts,
decisions, and recurring context across sessions. Do not use memory as a dumping
ground for every raw transcript; nanobot separates short-term messages from
curated durable knowledge.

当代理应记住跨会话的稳定偏好、项目事实、决策和重复上下文时，请使用内存。请勿将内存用作所有原始转录文本的倾倒场；nanobot 将短期消息与精选的持久化知识分开。

## Install

## 安装

```bash
python -m pip install nanobot-ai
nanobot onboard --wizard
nanobot agent -m "Hello!"
```

## Minimal working example

## 最小可用示例

Ask the agent to remember a stable fact in a normal session, then run Dream:

要求代理在正常会话中记住一个稳定事实，然后运行 Dream：

```text
/dream
```

Inspect recent memory changes:

检查最近的内存变更：

```text
/dream-log
```

The exact files live in the active workspace, usually under
`~/.nanobot/workspace/`.

确切的文件位于活动 workspace 中，通常在 `~/.nanobot/workspace/` 下。

## Production notes

## 生产注意事项

- Use one workspace per project or personal context.
- Keep durable facts concise; old session details belong in `history.jsonl`.
- Use `/dream-prompt init` when a workspace needs custom memory guidance.
- Review Git-backed memory changes when memory affects important workflows.

- 每个项目或个人上下文使用一个 workspace。
- 保持持久化事实简洁；旧会话详情应属于 `history.jsonl`。
- 当 workspace 需要自定义内存引导时，使用 `/dream-prompt init`。
- 当内存影响重要工作流时，审查基于 Git 的内存变更。

## Security notes

## 安全注意事项

- Memory files may contain sensitive user or project facts.
- Avoid sharing workspaces without reviewing `SOUL.md`, `USER.md`, and
  `memory/MEMORY.md`.
- Use separate workspaces for personal and team contexts.

- 内存文件可能包含敏感用户或项目事实。
- 在不审查 `SOUL.md`、`USER.md` 和 `memory/MEMORY.md` 的情况下，避免共享 workspace。
- 为个人和团队上下文使用独立的 workspace。

## Troubleshooting

## 故障排除

- If memory feels stale, run `/dream` and inspect `/dream-log`.
- If memory changed incorrectly, use `/dream-restore` to inspect and restore
  previous versions.
- If a new session lacks context, confirm it uses the same workspace.

- 如果内存感觉陈旧，请运行 `/dream` 并检查 `/dream-log`。
- 如果内存变更不正确，请使用 `/dream-restore` 检查和还原之前的版本。
- 如果新会话缺乏上下文，请确认其使用相同的 workspace。

## Related nanobot docs

## 相关 nanobot 文档

- [AI Agent Memory in nanobot](../memory.md)
- [Concepts](../concepts.md)
- [Configuration](../configuration.md#auto-compact)
- [Chat Commands](../chat-commands.md)

- [nanobot 中的 AI 代理内存](../memory.md)
- [概念](../concepts.md)
- [配置](../configuration.md#auto-compact)
- [聊天命令](../chat-commands.md)
