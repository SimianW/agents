---
name: ask-simian
description: "Map of which workflow file to edit for a change: the repo files simianize sets up and the global steering behind them."
disable-model-invocation: true
---

# Ask Simian

Find the file that holds the rule, then read it before you answer. Answer with the file to edit, the section in it, and the **scope** the edit will have. For which skill or flow fits a situation, send the user to `/ask-matt`.

## Scope

Every rule lives at one of four scopes. Settle the scope first; it picks the file.

- **Everywhere**: the global steering in `~/.agents`; `~/.agents/README.md` maps its files.
- **Every repo set up from now on**: a template in `~/.agents/skills/simianize/` (its `SKILL.md` names the template behind each repo file, and which copies a re-run of `/simianize` refreshes). A repo that is already set up holds a copy; make the same edit there by hand when a re-run would not refresh it.
- **This repo only**: the repo's own file; its `AGENTS.md` points to each.
- **This machine only**: `~/.agents/machine.md`.

The Tier and Verdict item formats live in three places that change together: `review-loop/SKILL.md`, `pr/SKILL.md`, and every repo's PR-body checker.
