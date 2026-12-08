# Step 4 · Cross-check

Send each seat, in parallel, the unconfirmed solo blockers and shoulds raised by
any *other* seat: one call per seat, all those findings in one list, with the
raising seat's name left out. Skip the call for a seat that has none.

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
