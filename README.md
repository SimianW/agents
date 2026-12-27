# Shared Poteto skills

Claude Code, Codex and Antigravity share one pstack distribution. Open a new conversation after sync. Invoke `/poteto-mode` in Claude Code, `$poteto-mode` in Codex or ask Antigravity to read `~/.agents/skills/poteto-mode/SKILL.md`. No separate plugin install. Unified model choices from `/setup-pstack` live in `claude/rules/pstack-models.md` and reach every machine through sync. Inside T3 Code, all hosts layer [the T3 Code adapter](docs/harness/t3-code.md) on top of their host rules. See [upstream guide](PSTACK.md) and [Claude adapter](docs/harness/claude-code.md).

## Source and recovery

Imported [cursor/plugins, pstack 0.15.51](https://github.com/cursor/plugins/tree/7ec19946f5c1ff5b82155f0b52f60f3c57781abe/harness/pstack/claude-code) under the [MIT license](LICENSE), plus `skills/deslop` from `cursor-team-kit` in the same repo, and `skills/grill-me` + `skills/grilling` + `skills/writing-for-agents` from [mattpocock/skills](https://github.com/mattpocock/skills). The snapshot includes skills, docs and agents. We use direct skill names, link the two Claude agents, inherit the parent model when unspecified and keep the upstream README as PSTACK.md. Upstream hides most skills from the model with `disable-model-invocation: true`, which Codex ignores, so each of those skills also gets an `agents/openai.yaml` with `allow_implicit_invocation: false`; `bin/check-text` fails when the two disagree. Our own `skills/pr` replaces the upstream PR title and body rules: `skills/poteto-mode/playbooks/opening-a-pr.md` and `skills/poteto-mode/worker.md` point to it, and `pstack.json` lists it under `local`. The manifest pins the active names. Update by reviewing a new snapshot and reapplying these adaptations. Keep the old skills CLI lock inactive.

The [previous profile](archive/simian/) is outside discovery. Existing lead hooks exit silently. To roll back across machines, revert the switch commit on main, push and run sync on each machine. After reverting, remove only the two Claude agent symlinks pointing to the removed files in this repo. Restore any locally parked skills from the machine's backups/pre-poteto/skills folder before the last sync. Keep local skills outside skills/ during the trial, except those `pstack.json` lists under `local`.

Vendored frontend skills, listed under `vendored` in `pstack.json`. To update one, replace its folder with a reviewed upstream copy and reapply the local change.

| Skill | Source | License | Local change |
|---|---|---|---|
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/baf94cc174f06237455ae511b7c0fff5ee38390f/.agents/skills/impeccable) | Apache-2.0 | Runs only when invoked: `disable-model-invocation` in `SKILL.md`, `allow_implicit_invocation: false` in `agents/openai.yaml` |
| `animate` | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95/skills/animate) | MIT | None |
| `remotion-best-practices` | [remotion-dev/skills](https://github.com/remotion-dev/skills/tree/2d814248b8204fd4ee081ec67a8d334f020a3b88/skills/remotion-best-practices) | [Remotion License](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md) | None |

| Path | Read by |
|---|---|
| `AGENTS.md` | Claude Code through `@~/.agents/AGENTS.md` in `claude/CLAUDE.md`; Codex through the symlink `~/.codex/AGENTS.md`; Antigravity through the symlink `~/.gemini/AGENTS.md` |
| `claude/CLAUDE.md` | Claude Code, through the symlink `~/.claude/CLAUDE.md` (single line `@~/.agents/AGENTS.md`) |
| `claude/rules/` | Claude Code, through the symlink `~/.claude/rules` (and read on demand by Codex and Antigravity in T3 Code); holds `pstack-models.md`, the unified model choices `/setup-pstack` writes for every machine |
| `docs/harness/` | `README.md`, the Poteto entry point `AGENTS.md` names, and the host and T3 Code adapters it routes to (`claude-code.md`, `t3-code.md`), layered over upstream skills |
| `skills/<name>/` | Codex directly; Claude Code through the symlinks `~/.claude/skills/<name>`; Antigravity through the symlink `~/.gemini/config/skills` |
| `bin/sync`, `systemd/`, `launchd/` | the timer (Linux) or launchd agent (macOS) that pulls this repo every 10 minutes |
| `bin/session-check` | the SessionStart hook of Claude Code, Codex and Antigravity |
| `antigravity/hooks.json` | Antigravity, through the `agents` entry `bin/sync` writes into `~/.gemini/config/hooks.json`; Antigravity in T3 Code, through a symlink `bin/sync` adds to each T3 profile |
| `bin/poteto-sticky` | the UserPromptSubmit hook of Claude Code and Codex, and the PreInvocation hook of Antigravity: `/poteto-mode` (or `$poteto-mode`) stays on for the session until `/poteto-mode off`, and in T3 Code the thread title starts with 🥔 while it is on; test with `bin/test-poteto-sticky` |
| `bin/check-text`, `.github/workflows/check.yml` | CI on every PR and push to `main`: skill frontmatter, skill names, `~/.agents` paths and relative links, the Claude import, and the active pstack manifest; run `bin/check-text` before you push |
| `machine.md` | not tracked; facts and rules for this machine only (access, local page address, tools and paths), imported by `AGENTS.md` ("This machine") |
| `machine.example.md` | the headings a `machine.md` starts from |

The symlinks, `machine.md`, the installed timer, the hook entries, and any machine-local skills live on each machine, outside git.

## Edit

Edit the files in `~/.agents`, then commit and push:

```sh
cd ~/.agents && git add -A && git commit -m "..." && git pull --rebase && git push
```

## Sync

- **Pull**: on each machine, the `agents-sync` timer runs `bin/sync` every 10 minutes. It pulls with `--ff-only`, so it never overwrites local work, adds a `~/.claude/skills` link for every active skill with a SKILL.md, and removes links whose target is gone. It also links `~/.gemini/AGENTS.md` to `AGENTS.md` and `~/.gemini/config/skills` to `skills/` for Antigravity. It never replaces an existing file there: it logs `agents-sync: <path> exists ...` instead, and you move that file's content into this repo, delete the file, and run `sh ~/.agents/bin/sync`. T3 Code runs Antigravity with a private `--gemini-dir` (`~/.t3/userdata/providers/antigravity/<hash>/`) and, whenever it starts a session, links `AGENTS.md` and `config/mcp_config.json` from `~/.gemini` into it and lists `~/.gemini/config/skills` in its `config/skills.json`, so they reach T3's Antigravity too. T3 does not pass hooks on, so `bin/sync` links `antigravity/hooks.json` into each profile itself; a profile T3 has just created gets it at the next sync. Check it on Linux with `systemctl --user list-timers agents-sync.timer` and `journalctl --user -u agents-sync`; on macOS with `launchctl print gui/$(id -u)/com.github.simianw.agents-sync` (`last exit code`) and `~/Library/Logs/agents-sync.log` (errors only).
- **Push**: `AGENTS.md` tells agents to commit and push their edits here in the same task.
- **Check**: at session start, `bin/session-check` tells the agent when this checkout has uncommitted files, unpushed commits, or commits the timer could not pull. To resolve: commit or discard the uncommitted files, then `git pull --rebase && git push`.

## New machine

```sh
# 1. Check out the repo. If ~/.agents already exists, adopt it in place
#    so the skills directory never disappears:
cd ~/.agents && git init -b main && git remote add origin git@github.com:SimianW/agents.git \
  && git fetch origin && git reset origin/main && git checkout -- . && git branch -u origin/main
#    Otherwise: git clone git@github.com:SimianW/agents.git ~/.agents
#    Without a GitHub SSH key, use https://github.com/SimianW/agents.git with `gh auth setup-git`.

# 2. Machine file (AGENTS.md, "This machine"): copy the template, fill it in, and delete the
#    headings you have nothing for. Remote machine: <host> is the MagicDNS name (not `hostname`;
#    `tailscale status --self --json` shows it as DNSName).
cp ~/.agents/machine.example.md ~/.agents/machine.md && vim ~/.agents/machine.md

# 3. Symlinks:
mkdir -p ~/.claude/skills ~/.codex
ln -sfn ../.agents/AGENTS.md ~/.codex/AGENTS.md
ln -sfn ../.agents/claude/CLAUDE.md ~/.claude/CLAUDE.md
sh ~/.agents/bin/sync

# 4a. Timer on Linux (systemd user session; loginctl enable-linger keeps it running while logged out):
mkdir -p ~/.config/systemd/user && cp ~/.agents/systemd/agents-sync.* ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now agents-sync.timer

# 4b. Timer on macOS (launchd user agent; runs while you are logged in). Its PATH covers
#     /usr/bin and Homebrew; git must reach GitHub without a terminal, e.g. an SSH key
#     without a passphrase or in the macOS keychain, or HTTPS through `gh auth setup-git`.
P=com.github.simianw.agents-sync
mkdir -p ~/Library/LaunchAgents && cp ~/.agents/launchd/$P.plist ~/Library/LaunchAgents/
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/$P.plist
launchctl kickstart gui/$(id -u)/$P   # one run now; check `last exit code` in `launchctl print`
```

5. Hooks: add `sh "$HOME/.agents/bin/session-check"` as a `SessionStart` command hook in `~/.claude/settings.json` and in `~/.codex/hooks.json`, and `python3 "$HOME/.agents/bin/poteto-sticky"` as a `UserPromptSubmit` command hook in the same two files, then approve the new Codex hooks in Codex with `/hooks`. Antigravity needs no step here: `bin/sync` installs its hooks.
6. MCP servers: T3 Code passes its own servers (`t3_mcp_server_update`) to every agent. A server set up only in `~/.claude.json` and `~/.codex/config.toml` does not reach Antigravity; add it to `~/.gemini/config/mcp_config.json` too.
