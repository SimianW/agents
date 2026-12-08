---
name: review-loop
description: Use before pushing or merging a change meeting the repo's review rule or default triggers (sensitive areas, data, infra, public interfaces, >300 LOC), or on "review loop".
---

# review-loop

A **panel** of two models from two families reviews the diff **blind**.
Evidence settles findings, not votes or confidence.

Make the smallest changes that settle confirmed findings. Watch for scope
creep, and push back with evidence.

## Panel

| Seat | Model | Id prefix | T3 `target` |
|---|---|---|---|
| Sol | `gpt-6.1-sol` | `S` | the Hunt row of `~/.agents/delegation.md` |
| Opus | `claude-opus-5-5` | `O` | the Build row of `~/.agents/delegation.md` |

These seats replace the Hunt row as reviewers. Swap a seat only when the
user names another model.

**Routing.** In T3, call `orchestrator_capabilities` once per thread (again
only after an error). Every panel and cross-check call is a new
`delegate_task` (`role: "review"`, `mode: "async"`) with a new
`clientRequestId`; save each `taskId`. `childThreadId` is storage, not a
target: review runs only through `delegate_task`, never `t3_thread_send`,
`create_threads`, or `t3_thread_launch`. Outside T3, keep each subagent ID.

**Short seat.** A seat that cannot run (provider missing, credits out, two
failed starts) drops out. With one seat left, ask the user once which model
fills in. Name the seats that ran in the report and PR.

## Ledger

One row per merged finding, kept from round 1 to the report:

- `L` id, and the seat ids it merges (`L1` = `S1`, `O2`);
- severity: `blocker`, `should`, or `nit`;
- found by, and cross-check result (confirmed by / refuted by);
- outcome: `open`, `fixed`, `disputed`, `declined`, `deferred`, `narrowed`, or
  `overridden`;
- chain: the `L` id whose fix wrote the code it is in (`L8 ← L6`), if any;
- evidence: file:line trace, repro, or test output.

Also count each seat's calls (panel plus cross-check) and record usage when
a tool returns it. Never guess either.

## Default triggers

When the repo sets its own review rule, follow it instead. Otherwise run
`review-loop` before pushing or merging any change that meets a trigger below:

| Trigger | The change |
|---|---|
| **Sensitive areas** | touches auth, sessions, secrets, permissions, payments, or user data privacy |
| **Data** | adds or edits a database migration or schema, or deletes data |
| **Infrastructure** | changes deploy, CI, Docker/compose, hooks, cron/launchd/systemd, or sync/install scripts |
| **Interfaces** | changes a public API, CLI, or config format other code or machines depend on |
| **Size** | changes more than ~300 lines of behavior code (excluding generated, vendored, moved/imported files, prose, or throwaway prototypes) |

For anything else, your own verification suffices. If you skip review on a
change close to a trigger, say so in one line of your report.

## Budget

- With a tier script, run the tier command the repo's `AGENTS.md` or
  `docs/agents/workflow.md` names. Tier 1: up to 2 rounds. Tier 2: up to 3.
- No tier script: 2 rounds; 3 for security, permissions, auth, data loss,
  or state/concurrency, or when the user asks.
- 3 rounds is the ceiling; only the user lifts it. A lift adds one round
  unless the user names more.
- A round is one panel pass plus its merge and cross-check.
- Round 1 leaving only nits ends the loop, unless a nit fix touches a
  tier 1+ file (step 6). Declined nits and fixes to tier 0 files only need
  no new round.

## 1. Scope

Run `git status --short`. Leave unrelated changes out: no stash, no
discard. Limit review to the change paths if they separate cleanly.
Otherwise stop and ask.

Find the base after `git fetch origin`:

- PR: read its base and head (`pull_request_read` in T3, else
  `gh pr view <n> --json baseRefName,headRefOid`). Check out the branch
  only if clean. Confirm `HEAD` is the PR head, or ahead only by this
  change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<default-branch>`, or
  `git merge-base HEAD origin/<parent-branch>` (falling back to `<parent-branch>`)
  when reviewing a stacked branch whose PR will target an unmerged parent PR.
  No remote: a base the user names, or the commit the uncommitted change
  started from.

Commit the change in those paths before round 1, untracked files included,
so nothing reviewed sits outside the hash. The change is `<base>..<head>`,
where `<head>` is that commit's sha. Use one diff command all rounds.
Compute its 12-char diff hash with the command the brief below gives.

State intent and out-of-scope in 1-2 sentences. Before round 1, check
`git diff --shortstat <base> <head>` (or `python3 scripts/pr-size.py` when
present): when the change spans two unrelated top-level modules and
approaches `size/XL` (~500+ behavior lines), pause and ask the user whether
to split it into stacked PRs before starting the panel.
Run covering checks; send only code that passes them. If a check needs
set-up (dependencies, browsers), do it before round 1 and say so in
`Checks:`, so every seat can rerun it. Note missing or pre-failing checks in
the brief.

## 2. Round 1: blind panel

Start every seat with the same brief. Each seat sees only its own brief,
never another seat's findings: blindness is what makes overlap meaningful.
Wait for every seat's notice, with scoped files untouched and no polling. A
timeout, error, or empty reply is not approval: cancel that seat, confirm it
stopped, and restart it once.

Report to the user once per round, after its merge and cross-check settle.
A seat that finishes while others are still out goes into the ledger, and
the turn ends with no message.

If the repo has `CODING_STANDARDS.md`, paste its full text where the brief
says `Standards`; otherwise drop that block and the `### Standards` table.
If the diff adds or edits an agent steering file or operational
runbook/checklist (`AGENTS.md`, `CLAUDE.md`, `docs/agents/*`, or a manual
test/release guide), append this line to the brief: `Runbook check: walk
every step from a clean environment; flag missing prerequisites,
permissions or prompts, and any step that can alter or wipe the user's
existing setup.`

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

- Read each finding against the code yourself and set its severity by the
  brief's rules.
- Findings with the same root cause become one `L` id that lists every seat
  id.
- Found by both seats: **confirmed**; no cross-check.
- Seats that agree on a finding but not its severity: set it yourself from
  the evidence. Lowering a seat's blocker or should needs your own evidence
  (repro, trace) in the ledger.
- Solo blocker or should: if it includes a reproducible failing test or an
  unambiguous static crash/fault path **and** you verify it in code, agree to
  fix it, and the fix is small and proportionate to live risk, mark it
  **confirmed** directly and skip cross-check. Send all other solo blockers and
  shoulds (uncertain, likely decline/defer or downgrade, disproportionate fix
  cost, no repro, or design trade-off) to cross-check. Solo nit: you decide
  alone.

## 4. Cross-check

Send each seat, in parallel, the unconfirmed solo blockers and shoulds the
*other* seat raised: one call per seat, all its findings in one list, with
the raising seat's name left out. Skip the call for a seat that has none.

```
Check findings only. Do not edit, commit, push, or start subagents.
Repo: <abs path> Base: <sha> Head: <sha> Intent: <intent>
See: git diff <base> <head> [-- <paths>]
For each finding, read the code and decide confirm, refute, defer, or unsure.
Back confirm, refute, or defer with evidence: a file:line trace, a repro, test
output, or fix-cost vs. live-risk trade-off. Use defer when the path is
technically possible but fixing it adds disproportionate state, branches, or
tests relative to live risk (file as a follow-up instead of fixing in this PR).
On a Tier 2 diff, when you refute a finding on stateful, windowed, or branching
code, do not stop at refuting the reported trace: trace every read and write of
the involved state in the enclosing function against the stated intent (not just
the PR's new tests) and try 2-3 minimal boundary sequences (such as an idle/grace
step, a gap between calls, reset/re-entry, or early exit). Report any real bug
on a real path introduced or worsened by this diff with a repro trace, or write
"adjacent: clean".

- **L2 · should** `<file>:<line>`: <claim>
  **Evidence given:** <evidence>

Reply in Markdown, one line per finding:
- **L2:** confirm | refute (adjacent: clean | <new bug + evidence>) | defer: <fix cost vs. live risk> | unsure: <evidence>
```

Settle each finding:

| Checker | Result |
|---|---|
| confirms with evidence | **confirmed** |
| refutes with evidence | check the involved state's reads and writes yourself once; if the adjacent code is clean, `declined` as a nit; if refutation or your check surfaces an adjacent bug, log it as a new `L` id and fix it |
| defers with fix-cost vs. live-risk reasoning | mark `deferred` and file a follow-up issue (do not fix in this PR) |
| anything else | you judge from the evidence; still unclear: `disputed` |

You may still dispute a confirmed finding, with evidence.

## 5. Fix

Confirmed means real; severity and fix cost set the action. Fix every confirmed
blocker and proportionate should in one batch. A confirmed should whose fix adds
disproportionate state, branches, or test weight for a rare path is `deferred`
and filed as a follow-up. A nit, confirmed or not, is declined unless it is a
one-line change inside the intent.

- Agree: smallest fix. Prefer delete or narrow over new lock, cache,
  helper, or option. Fix the case that happened. Add one focused test
  that fails without the fix; when the repo's standards require one, it is
  mandatory. Show it failing on the old code.
- Disagree: mark `disputed` and write why, with evidence (file:line, test,
  output).
- Out of scope or disproportionate cost: `declined` (out of scope) or `deferred`
  (real but high fix cost vs. live risk) in one line. List as follow-up.
- Chain: on the first fix-on-fix link for a non-blocker (`L_new ← L_old`), or
  the second link for a blocker (`L8 ← L6 ← L1`), narrow or defer instead of
  patching again. Put that branch back to its base behavior, or switch it off
  where it starts, with a test that shows the base behavior; mark its findings
  `narrowed` (or `deferred`) and file them as one follow-up issue. If the user's
  request named that branch, ask before cutting it.

Bloat tripwire: before committing the fix batch, run
`git diff --shortstat <base> HEAD` against the pre-review diff. If review fixes
add `>= 40%` (and `> 50` lines) or `> 150` lines of behavior+test code over the
pre-review diff, stop and ask the user whether to `narrow` or `defer` before
committing. Update the ledger, commit the fixes (that commit is the new
`<head>`), and re-run checks. Agree only on the evidence, never to end the loop.

## 6. Next round

Start one only if budget remains and a finding is `disputed` or step 5
changed any file at tier 1 or above (behavior code or an agent steering
file). By default, start every seat in parallel with a fresh call: the
round 1 brief with the new `<head>`, the ledger (`fixed:` / `disputed:` /
`declined:` + evidence), the same base, and the change since last round.

**Single-seat re-check:** on a tier 1 change, you may run **only** the
raising seat when all four hold: (1) no finding is `disputed`, and the other
seat already approved the prior round with no fixed, open, disputed, or
declined/downgraded blocker or should of its own; (2) every fixed blocker or
should came from that single seat; (3) the fix diff since last round touches
only files already in the diff, adds no new file, and changes ≤ 40 behavior
lines (excluding comments and blanks) with no new async or state-machine path;
and (4) no tier 2 / high-risk file was touched. The already-approving seat is
skipped for that round. Each seat that runs has this scope:

- its own ids that are fixed, open, or disputed;
- its own blockers and shoulds you declined or downgraded, so it can answer;
- the change since last round.

Each seat lists its ids under `### Earlier findings` as `resolved` or
`still open: <reason>`; a seat with no ids writes `None.` there and reviews
only the change. A decline the seat still contests with new evidence becomes
`disputed`. Seats raise new findings only in changed code; those go through
steps 3-5. In Round 2+, Opus also audits the fix diff since last round for
**over-engineering** (disproportionate state, branches, guards, or test weight
for the bug solved): flag any such fix as `O# · over-engineering` and recommend
a simpler fix, `narrow`, or `defer`.

## 7. Stop and ship

**Approved:** the last round reviewed the committed `<sha>` you will record
in the PR, every seat that ran in the last round has a Verdict header hash
matching `diff-hash <base> <sha>` for that commit (any seat skipped by a
single-seat re-check already approved the prior round), and after its merge
and cross-check no blocker or should is `open` or `disputed`. A hash mismatch
means a seat reviewed other content: re-run that seat on `<sha>`.
A seat's CHANGES verdict does not block when all of its findings were
declined or refuted. You have no concern of your own.

**Stuck:** a finding is still `disputed` after a round that re-checked it,
the budget ends with a blocker or should open, or the budget ends with a
fix to a tier ≥ 1 file committed that no round has reviewed yet. Show both
sides in 2-3 lines each (for an unreviewed fix: the findings it addresses
and its diff). Budget end is not approval. The user decides among:

- **Narrow:** cut the contested branch back to base behavior and file a
  follow-up issue; the cut gets one review round. Recommend it when the
  open findings form a chain or sit on a branch no live run reached, and
  say how often live runs reached it.
- **Another round:** fix and re-review.
- **Override:** ship as is (below).

**Override:** if, after a stuck report, the user explicitly says to ship
anyway, the user is the last reviewer and the current behavior diff counts
as approved. Never override on your own. Mark each open item `overridden`
in the ledger.

Pushing to a **draft PR** branch before review is allowed so CI runs early,
when the user asked to open or ship a PR. **Marking a PR ready for review**
or pushing behavior changes to an already-ready PR requires approval first.
If you update a PR body after approval, add these items under its
`## Review` section (layout in the `pr` skill):

```markdown
- **Verdict:** approved at `<sha>` (diff `<12-hex>`) | overridden by <user> at `<sha>` (diff `<12-hex>`)
- **Reviewers:** gpt-6.1-sol ×<a>, claude-opus-5-5 ×<b>

<details>
<summary>Findings: <n> fixed, <n> declined, <n> deferred, <n> narrowed, <n> overridden</summary>

| ID | Severity | Outcome | Finding |
|---|---|---|---|
| L1 (S1, O2) | blocker | fixed | `<file>:<line>` <claim, one line> |
| L2 (O1) | nit | declined | <claim>: <reason> |

</details>
```

`<sha>` is the commit the panel approved or the user overrode; `<12-hex>`
is the hash you verified against the approving seats' headers, never one
recomputed over a commit no seat reviewed. A repo whose checker has no
`diff-hash` mode keeps the plain `` approved at `<sha>` `` shape until
`/simianize` upgrades it. Drop `, <n> deferred`, `, <n> narrowed`, or
`, <n> overridden` when there is none, and the `<details>` block when no seat
raised a finding.

Report to the user in this shape:

```markdown
**Review loop: approved** at `<sha>` · <N> rounds · Sol ×<a>, Opus ×<b> · pushed: yes|no

| ID | Severity | Outcome | Finding |
|---|---|---|---|
| L1 (S1, O2) | blocker | fixed | <claim, one line> |
| L2 (O1) | nit | declined | <claim>: <reason> |

**Diff:** <shortstat before> → <shortstat after>

**Usage:** <per seat, or "not exposed">
```

A stuck loop reads **Review loop: stuck** instead, and the disputed items
follow. An overridden loop reads **Review loop: approved (override)**, and
its `overridden` items stay in the table.

## After approval

When the base branch moves after approval:

- Update the branch only when GitHub reports a merge conflict, and only by
  merging `origin/<base>` into it. Never rebase, amend, or force-push an
  approved branch.
- Leave the Verdict item as it is. Never point it at a commit that no seat
  and not the user saw, and never move a user's override.
- Run the PR-body check. Pass: push. Fail: if every flagged change comes
  from resolving the merge conflict, run one **merge round**, which does not
  count against the budget: every seat reviews only the resolution
  (`git show --remerge-diff <merge>`); on APPROVE set the Verdict to the
  merge commit and its `diff-hash origin/<base> <merge>`. Otherwise, or on a
  confirmed blocker or should, run a normal round, which counts; with no
  budget left, the loop is Stuck.
- An overridden PR whose check fails after the merge goes back to the user
  as Stuck; it gets no merge round.
