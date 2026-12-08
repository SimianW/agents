# Delegation

Starting subagents and verifying their work.

## Roles

| Role | Work | Model | `T3 target` |
|---|---|---|---|
| **Build** | features, fixes, refactors, scripts; diagnosing and fixing a reported bug as one block; builds needing design decisions or spanning modules | Opus | `{"providerInstanceId": "claudeAgent", "model": "claude-opus-5-5", "options": {"effort": "high"}}` |
| **Build-light** | docs, packaging, small scripts, edits whose brief lists every change | Sonnet | `{"providerInstanceId": "claudeAgent", "model": "claude-sonnet-5-5", "options": {"effort": "medium"}}` |
| **Hunt-1** (`Hunt`) | review a diff, report, or design someone else wrote; proactive audits for unreported bugs; `review-loop` seat 1 (prefix `A`) | Sol | `{"providerInstanceId": "codex", "model": "gpt-6.1-sol", "options": {"reasoningEffort": "high", "serviceTier": "priority"}}` |
| **Hunt-2** | `review-loop` cross-family seat 2 & Round 2+ over-engineering counterweight (prefix `B`) | Opus | `{"providerInstanceId": "claudeAgent", "model": "claude-opus-5-5", "options": {"effort": "high"}}` |
| **Drive** | lab and browser runs, scripted (Playwright, CDP, harness scripts) or computer-use (screenshots, mouse, keyboard) | Sol | `{"providerInstanceId": "codex", "model": "gpt-6.2-sol", "options": {"reasoningEffort": "high", "serviceTier": "priority"}}` |
| **Chore** | read, extract, or summarize files, PDFs, logs, and web pages; locate code; rule-based edits; version bumps | Haiku | `{"providerInstanceId": "claudeAgent", "model": "claude-haiku-5-5", "options": {"effort": "high"}}` |

Three special cases:

- **Audit with lab or browser runs:** split it—Hunt plans the audit and judges findings, Drive runs the lab or browser steps.
- **Frontend build:** you own the design; brief the builder per `mockup-first`'s "Delegating the build".
- **Security-regression browser check (`Drive`):** verify escaping with benign DOM markers (e.g., confirm `<strong>marker</strong>` renders as plain text rather than an HTML element) instead of "XSS" or "exploit" phrasing so provider safety filters do not block the run.

## Briefs

- **Routing:** use your native subagent tool only for your provider's model, your settings and your checkout; in T3 Code, another provider's model, user-asked settings, or a separate checkout (`isolation: "worktree"`) goes through `delegate_task` with the role's `T3 target`.
- **Batch:** launch independent tasks together in one turn.
- **Self-contained prompt:** the goal, relevant paths and facts, and a done-check: a concrete command with its expected output, or an artifact to produce. If you cannot write one, the block is unscoped—split it or settle the open question first.
- **Failed or timed-out non-review delegate:** in T3 Code, first resume the child via `t3_thread_send` to its `childThreadId`. If that fails, or outside T3, inspect `git status` and `git diff` in a shared checkout, then either revert partial edits or launch a fresh delegate with a `Resume note`.
- **Ending:** close every brief with the block below (`review-loop` briefs use that skill's reply format instead):

```text
Do this work yourself; delegate further only if this prompt says so. Complete the assigned task. Report the result and any relevant findings. List the commands you ran and their actual output.
```

## Verify

Before reporting a delegate's result to the user:

- **Scope:** changes stay inside the brief's scope.
- **Done-check:** run it yourself; don't trust a reported pass.
- **Claims:** re-derive any claim you will repeat to the user.
