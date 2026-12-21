# Poteto mode by host

Read this before you follow [poteto-mode](../../skills/poteto-mode/SKILL.md), then use its playbook for the task. Resolve pstack paths under `~/.agents`, even through skill symlinks.

## Inside T3 Code

When `orchestrator_capabilities` or `delegate_task` is available, read [the T3 Code adapter](t3-code.md) and load per-role model choices from [pstack-models.md](../../claude/rules/pstack-models.md).

## Outside T3 Code

- Use the host's available tools, permissions and model list.
- In Codex and Antigravity, use native delegation when available and pass the [worker brief](../../skills/poteto-mode/worker.md) and [agent instructions](../../agents/poteto-agent.md). Keep model choices session-local unless the user requests persistent configuration.

## Every host

- In Claude Code, read [the Claude Code adapter](claude-code.md), inside T3 Code or not.
- Report unsupported steps.
- Cursor model IDs and settings do not configure these hosts.
- A skill grants no extra permissions.
