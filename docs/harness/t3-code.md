# pstack in T3 Code

This adapter layers on top of the host adapter (such as [claude-code.md](claude-code.md)) whenever a session runs inside **T3 Code**—that is, when T3 Code instructions or T3 orchestration tools (`orchestrator_capabilities`, `delegate_task`) are present. Outside T3 Code, ignore this file completely and follow only the host's own adapter.

When a pstack skill or a host adapter conflicts with T3 Code's contract, this file wins. Never edit upstream files under `~/.agents/skills/` to patch around T3 differences; keep overrides here.

## 1. T3 tool surfaces

Discover non-core T3 tools via `tool_search` and call them via `tool_call({ name, arguments })`. If a T3 tool loads late, try calling it once before treating it as absent.

- **Claude Code (`claudeAgent`):** direct `mcp__t3-code__*` tools.
- **Codex (`codex`):** direct `mcp__t3_code_direct.*` tools (or `T3_ACP_MCP_NODE` ACP fallback if absent).
- **Antigravity (`antigravity`):** `call_mcp_tool` on lazy MCP server `t3-code` (`orchestrator_capabilities`, `delegate_task`, `task_status`, `tool_search`, `tool_call`).
- **OpenCode (`opencode`):** `t3-code-*` namespace via `search` / `execute`.

## 2. Multi-provider orchestration and subagents

Call `orchestrator_capabilities` **once per thread** before the first `delegate_task` call. Call it again only after an error or a user-named provider change.

### Native subagent vs `delegate_task`

- **Use the host's native subagent tool** when the child uses your current provider, a model it offers, no settings beyond yours, a shared checkout, and foreground execution:
  - Claude Code: `Agent` (`run_in_background: false`).
  - Codex: `spawn_agent`, then wait.
  - Antigravity: `invoke_subagent`.
- **Use `delegate_task`** (`mode: "async"` by default) for any cross-provider model, non-inherited model options, separate checkout (`isolation: "worktree"`), background agent, or whenever `delegate_task` is requested by name. Never use a background `Agent` for background work.
- **Mixed panels (`arena`, `interrogate`, `swarm`):** launch all seats in one turn—issue all `delegate_task` calls (`mode: "async"`) alongside any same-provider native subagent calls.

### Lifecycle and follow-ups

- Follow a running delegate's `next` instruction. Never poll (`task_status`, `sleep`, watchers, `schedule`). Wait for completion wakeup.
- Stop an unneeded or replaced delegate with `task_cancel`—never `t3_thread_interrupt` on a `childThreadId`.
- **Fresh delegates by default:** every new review round, re-check, or fix round is a fresh `delegate_task` with the original brief, findings, and prior report. Never use `t3_thread_send` for review rounds; reserve `t3_thread_send` for steering a long-lived worker that holds costly state (its checkout, uncommitted changes, or a running process). Fix small review findings yourself instead of spawning a delegate.

### Cursor `Task` parameter mapping

| Cursor / pstack | T3 Code |
|---|---|
| `subagent_type: generalPurpose` | `delegate_task` with `role` (`implementation`, `research`, `review`, `design`, `test`, or `general`) |
| `subagent_type: poteto-agent` | Open `task` with `Read ~/.agents/skills/poteto-mode/worker.md and ~/.agents/agents/poteto-agent.md before anything else.` and pass the absolute path `~/.agents/skills/poteto-mode/SKILL.md` |
| `subagent_type: comment-sicko` | Instruct the child to read `~/.agents/agents/comment-sicko.md` in full, then pass the scope |
| `readonly: true` | `role: "review"` or `"research"` plus explicit `"Do not create, edit, or delete repo files."` in `task`. Do not narrow `runtimeMode` (narrow modes pause for human approval) |
| `environment: "cloud"` / separate worktree | `isolation: "worktree"`. Never run `git worktree add` in the shell or inside `task`. For uncommitted changes (e.g. `interrogate`), write `git diff HEAD --binary` and any untracked files to a scratch folder and tell the child to apply them in its worktree |
| `environment: "local"` | Omit `isolation` (shared checkout) and give each child a unique output path |
| `run_in_background: true` | `delegate_task` with `mode: "async"` |
| `resume` | New `delegate_task` with original brief, later directives, and prior report |
| `file_attachments` | List absolute file paths inside `task` |

Children receive only `task`—no parent conversation history and no parent-activated slash skills. Keep every brief self-contained with absolute paths and concrete deliverables.

### Child rules (enforced by T3 Code)

1. **Children are leaves by default.** Only explicit permission in the incoming kickoff allows a child to delegate. Reading this adapter or a playbook grants no permission.
2. **Children never watch PRs:** T3 forbids `watch_pull_request` on delegated children, even if the brief mentions babysitting. A child ends PR work with the final line `PR <full URL>, head <SHA>, checks and reviews <state>` and reports waits back to the parent thread. The parent thread owns `watch_pull_request` for every PR and dispatches follow-up work when woken.

### Before sending a Poteto kickoff

Classify the assignment by responsibility, including for native subagents. When handing off a whole playbook, automatically include the authorization below in the owner's initial task. Select only roles required for this scope. Respect user limits and any narrower incoming permission.

| Assignment | Roles the owner may need |
|---|---|
| Feature owner | Implementation, or Arena runners and cross-judge for competing designs |
| Refactoring owner | Mechanical edits and verification |
| Complex bug-fix owner | Investigation, implementation and verification |
| Autopilot PR owner | Implementation, Comment Sicko, trail reviewers and verifiers |

After the worker instructions, fill in this sentence before dispatch. Never send placeholders.

> You are authorized to start direct subagents only for [specific roles and work]. Follow the playbook's delegation steps for those roles. Each subagent must do its own work and may not delegate further.

An individual implementation assignment, Swarm worker, Arena runner, reviewer or standalone test is a leaf, even within a feature. Omit the authorization for leaves. Never pass it down from an owner to its workers. If a required role falls outside the kickoff, report it to the parent for separate dispatch.

## 3. Unified model configuration and `/setup-pstack`

- **Single canonical file:** `~/.agents/claude/rules/pstack-models.md` (auto-loaded in Claude Code via `~/.claude/rules`; read on demand in Codex and Antigravity inside T3 Code; synced across machines by `bin/sync`). Ignore `~/.cursor/rules/pstack-models.mdc`.
- **Entry syntax:**
  - Concrete target: `<providerInstanceId>/<modelId>` plus optional space-separated `<optionId>=<value>` pairs. Split on the first `/` so model IDs containing `/` stay intact.
  - Alias: `inherit-parent` or `auto` (omits `target` / `model` so the child inherits the parent model).
  - Map options from `orchestrator_capabilities`: `effort` on `claudeAgent`, `reasoningEffort` on `codex`, `thought_level` on `antigravity`. Omit `fastMode` on T3 Code (it enables billed fast mode).
- **Running `/setup-pstack` in T3 Code:**
  - Detect available models from `orchestrator_capabilities` across all enabled providers with `canRunChildTask: true`.
  - Cap all budget targets at `xhigh` (ladder: `xhigh` > `high` > `medium` > `low`).
  - Preserve multi-vendor panel entries (at least two distinct model families; `claude-fable-*` is its own family, same vendor as Claude). Never collapse cross-vendor seats to `inherit-parent`.
  - Write only `~/.agents/claude/rules/pstack-models.md` (no YAML frontmatter), then commit and push `~/.agents` per `AGENTS.md`.
- **Unavailable provider or model:** never silently switch providers or collapse a cross-vendor seat onto the parent model.
  - **Panel seat (`arena runners`, `interrogate reviewers`):** drop the unavailable seat and report `Seat dropped: <entry>. <reason>.`. A required independent review with no reviewer from another model family stays `BLOCKED: independent review`.
  - **Cross-judge (`arena cross-judge pool`):** check vendor against `inheritedProviderInstanceId` and parent model family; pick the first available entry from another vendor, or skip the judge and say so.
  - **Single-model role:** stop and report the unavailable provider/model so the user can pick an available one.

## 4. Pull requests, Babysit, Shipping, CI, and issues

- **Link every PR** you create, take over, or push to with `link_pull_request` (or `link_pull_requests` for a stack)—full URL, every layer, as your next call. (`pull_request_create` links automatically.)
- **Prefer T3 forge/CI tools** when exposed via `tool_search`: `pull_request_create`, `pull_request_read`, `pull_request_respond`, `pull_request_review`, `pull_request_merge`, `ci_logs`, and `ci_rerun`. Fall back to `gh` only when those tools are absent or the user asks, and link immediately with `link_pull_request`.
- **PR waits (`babysit`, `shipping`):** register the PR with `watch_pull_request`, then end your turn. Never poll with `scripts/watch-pr/watch-pr`, `sleep`, `gh --watch`, `/loop`, or `schedule_task`.
  - **Initial-state check:** `watch_pull_request` does not wake for a state the PR already has. Right after registering the watch, run one non-looping status pass (`pull_request_read` or `watch-pr --status-only --timeout 120 --max-query-errors 2`), act on any existing conflict/failure/thread, and only end the turn while the PR is genuinely waiting.
  - **Merge queue and review settling:** `watch_pull_request` does not wake on merge-queue progress or review-settling quiet windows; use bounded `watch-pr` (e.g. `--queued-stack`) only for that narrow phase if needed.
  - Call `unwatch_pull_request` on any watched PR before handing back to the user.
- **Issues:** use `create_issue` for follow-up items and `link_issue` for every issue you take on or file.

## 5. Browser, visuals, charts, and devices

- **Browser verification (`preview_*` vs `control-ui`):**
  - **Inside `/poteto-mode`:** when a playbook step verifies a UI or web change (`prove-it-works`, `visual-parity`, `prototype`, or when no project `verify-*` skill exists), you may directly drive T3's browser: `preview_status` -> `preview_open` -> `preview_snapshot` / `preview_act` (prefer snapshot locators over coordinates), plus `preview_recording_start` / `preview_recording_stop` for video proof. Always close tabs you opened with `t3_preview_close` before replying.
  - **Outside `/poteto-mode`:** follow T3's default rule—never call `preview_*` unasked to verify edits.
  - T3's built-in preview browser cannot load Chrome extensions; extension repos still use their project-local `verify-*` skill or Playwright harness.
- **Charts, diagrams, and mockups (`ketchup`, `benchmark-checklist`, `/visualize`):** pass self-contained HTML to `html_preview`, then `html_render` inline. Never start a local server for inline display. If the user asks for an image file to post or send elsewhere, save a `.png` file and return its path instead of `html_render`.
- **Explanations (`how`, `why`):** the figure is part of the answer. Before presenting, read [t3-visual](../../skills/t3-visual/SKILL.md) and apply its trigger to the user's question. When it fires, build the figure from the subagent's findings and let t3-visual set the reply's shape and length. Present only once `html_render` has returned.
- **Mobile simulators:** use `device_list`, `device_open`, `device_screenshot`, and `device_close`.
- **Missing `control-cli`:** drive CLIs and TUIs through shell/PTY harnesses.

## 6. Scheduling, webhooks, and secrets

- **Schedules and webhooks:** replace `/loop` (non-PR cadences in `autonomous-run`, `autopilot-full`, `bug-fix`, `visual-parity`) and `make-bot-ui` webhook routines (`update_state`) with `schedule_task` (`interval`, `fixed_time`, `once`, or `webhook` with `{{body.path}}` placeholders). Delete finished schedules with `delete_scheduled_task`. When asked only to schedule, call `schedule_task` without running its prompt immediately.
- **Secrets:** replace chat secret asks and `SendToUser` secret cards with `request_secret` (`delivery: "secretRef"` for T3 tools and webhook signing secrets; `delivery: "file"` for shell commands or `sudo -S -p '' <cmd> < "$file"`).

## 7. Worktrees, threads, transcripts, and remote environments

- **Worktrees:** separate child checkouts use `delegate_task` with `isolation: "worktree"`. Move the current thread into a worktree with `t3_worktree_handoff`.
- **Top-level threads (`t3_thread_launch`, `create_threads`):** create only when the user explicitly asks for new threads—never for subagents, delegates, or parallel fan-outs. Always cite threads by their verbatim `link`. Settle a finished thread with `t3_thread_organize`.
- **`worktree-cleanup`:** cross-check active and pinned T3 threads via `t3_thread_list` (`includeSubagents: true`) plus `t3_thread_read` (`worktreePath`) alongside `scripts/worktree-audit.sh`.
- **Transcripts (`recall`, `reflect`, `session-pickup`, `show-me-your-work`, `eval`):** query T3 thread history first via `t3_thread_list`, `t3_thread_search`, and `t3_thread_read` (`view: "activity"`). Stay within the current project unless the user asks otherwise. Fall back to local transcript files only when raw tool logs are needed.
- **MCP and linked machines:** edit T3 MCP servers with `t3_mcp_server_update` (never `settings.json`). For other machines, use `t3_environment_links`, `t3_environment_link`, and `t3_thread_handoff`.

## 8. Reporting

For delegated panels or multi-vendor runs, list the exact tool, `providerInstanceId`, `model`, and `options` executed for each seat, plus any dropped seats and the reason.
