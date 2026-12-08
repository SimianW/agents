---
name: review-loop
description: Use before pushing or merging a change meeting the repo's review rule or default triggers (sensitive areas, data, infra, public interfaces, >300 LOC), or on "review loop".
---

# review-loop

A **panel** of cross-family models reviews the diff **blind**. Evidence settles
findings, not votes or confidence.

Make the smallest changes that settle confirmed findings. Watch for scope creep,
and push back with evidence.

## Panel

Read `~/.agents/delegation.md` and run every `Hunt-*` row in its **Roles** table
(currently `Hunt-1` with prefix `A` and `Hunt-2` with prefix `B`; adding
`Hunt-3` (`C`), … scales the panel to N seats). Swap or drop a seat only when
the user names another model.

**Routing.** In T3, call `orchestrator_capabilities` once per thread (again only
after an error). Every panel and cross-check call is a new `delegate_task`
(`role: "review"`, `mode: "async"`) with a new `clientRequestId`; save each
`taskId`. `childThreadId` is storage, not a target: review runs only through
`delegate_task`, never `t3_thread_send`, `create_threads`, or
`t3_thread_launch`. Outside T3, keep each subagent ID.

**Short seat.** A seat that cannot run (provider missing, credits out, two
failed starts) drops out. With one seat left, ask the user once which model
fills in. Name the seats that ran in the report and PR.

## Ledger

One row per merged finding, kept from Round 1 to the report:

- `L` id, and the seat ids it merges (`L1 (A1, B2)`);
- severity: `blocker`, `should`, or `nit`;
- found by, and cross-check result (`confirmed` / `refuted` / `deferred`);
- outcome: `open`, `fixed`, `disputed`, `declined`, `deferred`, `narrowed`, or
  `overridden`;
- chain: the `L` id whose fix wrote the code it is in (`L8 ← L6`), if any;
- evidence: file:line trace, repro, or test output.

Count each seat's calls (panel plus cross-check) and record usage when a tool
returns it. Never guess either.

## Default triggers

When the repo sets its own review rule, follow it instead. Otherwise run
`review-loop` before pushing or merging any change that touches: **sensitive
areas** (auth, sessions, secrets, permissions, payments, privacy), **data**
(migrations, schema, deletes), **infrastructure** (deploy, CI, Docker, hooks,
cron/systemd/launchd, sync/install scripts), **interfaces** (public API, CLI,
shared config), or **size** (> ~300 behavior lines, excluding generated,
vendored, prose, or prototypes). Skip on smaller work; say so in one line if
close to a trigger.

## Budget

- With a tier script, run the tier command named in `AGENTS.md` or
  `docs/agents/workflow.md`. Tier 1: up to 2 rounds. Tier 2: up to 3.
- No tier script: 2 rounds; 3 for security, permissions, auth, data loss, or
  state/concurrency, or when the user asks.
- 3 rounds is the ceiling; only the user lifts it (+1 round unless named).
- A round is one panel pass plus its merge and cross-check.
- Round 1 leaving only nits ends the loop, unless a nit fix touches a tier 1+
  file (Step 6). Declined/deferred items and tier 0 fixes need no new round.

## 1. Scope

Run `git status --short`. Leave unrelated changes out (no stash, no discard).
Limit review to the change paths if they separate cleanly; otherwise stop and
ask.

Find `<base>` after `git fetch origin`:

- **PR:** read base and head (`pull_request_read` in T3, else
  `gh pr view <n> --json baseRefName,headRefOid`). Confirm `HEAD` is the PR head
  or ahead only by this change. Base: `git merge-base HEAD origin/<baseRefName>`.
- **Local:** `git merge-base HEAD origin/<default-branch>`, or
  `origin/<parent-branch>` (falling back to `<parent-branch>`) for a stacked
  branch targeting an unmerged parent PR. No remote: user-named base or starting
  commit.

Commit the change in scoped paths before Round 1 (untracked files included) so
nothing sits outside `<head>`. Use one diff command all rounds and compute its
12-char diff hash with the command below.

State intent and out-of-scope in 1–2 sentences. Check
`git diff --shortstat <base> <head>` (or `python3 scripts/pr-size.py`): if the
change spans unrelated top-level modules and approaches `size/XL` (~500+
behavior lines), pause and ask whether to split into stacked PRs first. Run
covering checks; send only passing code (note missing or pre-failing checks in
`Checks:`).

## 2. Round 1: blind panel

Start every panel seat in parallel with the same brief. Each seat is blind to
other seats' findings. Wait for every seat's notice without polling (timeout,
error, or empty reply: cancel, confirm stopped, restart once). Report to the
user once per round after merge and cross-check settle.

If the repo has `CODING_STANDARDS.md`, paste its full text under `Standards`;
otherwise drop that block and the `### Standards` table. If the diff adds or
edits an agent steering file or operational runbook (`AGENTS.md`, `CLAUDE.md`,
`docs/agents/*`, release/test guide), append: `Runbook check: walk every step
from a clean environment; flag missing prerequisites, permissions or prompts,
and any step that can alter or wipe the user's existing setup.`

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path> Base: <sha> Head: <sha> Tier: <tier, if a tier script exists>
Intent: <intent> Out of scope: <scope> Checks: <results>
Test changes: <Existing tests modified/removed entry from PR body or draft evidence, or "None">
See: git diff <base> <head> [-- <paths>]
Compute the 12-char diff hash of exactly <base>..<head> and put it in your Verdict header:
<the repo's PR-body checker diff-hash command, e.g. python3 scripts/check-pr-body.py diff-hash <base> <head>>
or, with no checker or no diff-hash mode:
python3 -c 'import hashlib,subprocess,sys; g=lambda *a:subprocess.check_output(["git",*a],text=True).strip(); b,h=g("merge-base",sys.argv[2],sys.argv[1]),sys.argv[2]; t=lambda r:g("rev-parse","--verify",r+"^{tree}"); print(hashlib.sha256((t(b)+".."+t(h)+"\n").encode()).hexdigest()[:12])' <base> <head>
Standards (apply every rule to the diff):
<full text of CODING_STANDARDS.md>
Read surrounding code. Find bugs, broken callers, mismatch with intent.
Skip formatting unless it hides a bug. Hold to the smallest change. Flag code,
tests, or guards the intent does not need. Flag unexplained removal or weakening
of existing test assertions as `should`; `Test changes:` gives the author's
reasons. Other paths, rare cases, small perf, extra compat: nits.
blocker = intended case wrong. should = real bug on a real path, in intent. nit = rest.
A real path is a user action or a call the repo's own code makes. A defect only
tests or hand-built inputs reach is a nit unless the intent names that path.
A defect in internal tooling (one-off lab/eval scripts, fixtures, or test
helpers) is a nit unless it invalidates a reported result or leaks secrets.
A standards rule sets its own severity when it names one.
Every blocker or should needs evidence: a file:line trace of the failing path,
a repro, or a failing test. Without evidence it counts as a nit.
Reply in Markdown, in this shape. Number findings <P>1, <P>2, ... and keep ids
stable across rounds; write "None." under Findings when there are none.

## Verdict: APPROVE | CHANGES (diff `<12-hex>`)

### Findings
- **<P>1 · blocker|should|nit** `<file>:<line>`: <claim>
  **Evidence:** <trace, repro, or test>
  **Fix:** <suggestion>

### Standards
| Rule | Result |
|---|---|
| <each standards rule by heading> | pass, or <finding id> |
```

## 3. Merge

- Read each finding against the code yourself and set severity by the brief's
  rules. Merge findings with the same root cause into one `L` id listing every
  seat id.
- Found by two or more seats: **confirmed** (no cross-check). If severities
  differ, judge from evidence (lowering a blocker/should needs your own evidence
  in the ledger).
- Solo blocker or should: mark **confirmed** directly only if it has a
  reproducible failing test or unambiguous static crash/fault path **and** you
  verify it, agree to fix it, and the fix is small and proportionate to live
  risk. Send every other solo blocker or should to **Step 4 Cross-check**.
- Solo nit: you decide alone.

## 4. Cross-check

When any solo blocker or should needs cross-check, read
[CROSS-CHECK.md](CROSS-CHECK.md) and send each seat its parallel cross-check
brief (`confirm | refute | defer | unsure`). Skip this step if none exists.

## 5. Fix

Confirmed means real; severity and fix cost set the action. Fix every confirmed
blocker and proportionate should in one batch. A confirmed should whose fix adds
disproportionate state, branches, or test weight for a rare path is `deferred`
and filed as a follow-up. A nit is declined unless it is a one-line change
inside the intent.

- **Agree:** smallest fix; prefer delete or narrow over new lock, cache, helper,
  or option. Add one focused failing-first test (mandatory when standards require
  one).
- **Disagree:** mark `disputed` with evidence (`file:line`, test, output).
- **Out of scope / disproportionate cost:** `declined` (out of scope) or
  `deferred` (real, high fix cost vs. live risk) in one line; file follow-up.
- **Chain:** on the **first** fix-on-fix link for a non-blocker
  (`L_new ← L_old`), or the **second** link for a blocker (`L8 ← L6 ← L1`),
  `narrow` or `defer` back to base behavior with a base-behavior test and file
  one follow-up issue (ask before cutting a user-requested branch).

**Bloat tripwire:** before committing the fix batch, run
`git diff --shortstat <base> HEAD` against the pre-review diff. If review fixes
add `>= 40%` (and `> 50` lines) or `> 150` lines of behavior+test code over the
pre-review diff, stop and ask the user whether to `narrow` or `defer` before
committing. Update the ledger, commit fixes (new `<head>`), and re-run checks.

## 6. Next round

Start a next round only if budget remains and a finding is `disputed` or Step 5
changed a tier 1+ file: read [NEXT-ROUND.md](NEXT-ROUND.md) for the Round 2+
brief, Tier 1 single-seat re-check rules, and `Hunt-2`'s `over-engineering`
audit.

## 7. Stop and ship

Once settled (Approved, Stuck, or Override), read
[SHIP-TEMPLATES.md](SHIP-TEMPLATES.md) for the state criteria, PR-body
`## Review` block, and chat report templates.

When the base branch moves after approval, read
[AFTER-APPROVAL.md](AFTER-APPROVAL.md).
