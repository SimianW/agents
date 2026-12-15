# Step 7 · Ship & report templates

## States

- **Approved:** the last round reviewed the committed `<sha>` you will record in
  the PR, every seat that ran in the last round has a Verdict header hash
  matching `diff-hash <base> <sha>` for that commit (any seat skipped by a
  single-seat re-check already approved the prior round), and after its merge
  and cross-check no blocker or should is `open` or `disputed`. A hash mismatch
  means a seat reviewed other content: re-run that seat on `<sha>`. A seat's
  CHANGES verdict does not block when all of its findings were declined,
  deferred, or refuted. You have no concern of your own.
- **Stuck:** a finding is still `disputed` after a round that re-checked it, the
  budget ends with a blocker or should open, or the budget ends with a fix to a
  tier ≥ 1 file committed that no round has reviewed yet. Show both sides in
  2–3 lines each (for an unreviewed fix: the findings it addresses and its
  diff). Budget end is not approval. The user decides among:
  - **Narrow:** cut the contested branch back to base behavior and file a
    follow-up issue; the cut gets one review round. Recommend it when open
    findings form a chain or sit on a branch no live run reached, and say how
    often live runs reached it.
  - **Another round:** fix and re-review (+1 round).
  - **Override:** ship as is (below).
- **Override:** if, after a stuck report, the user explicitly says to ship
  anyway, the user is the last reviewer and the current behavior diff counts as
  approved. Never override on your own. Mark each open item `overridden` in the
  ledger.

## PR body (`## Review`)

Pushing to a **draft PR** branch before review is allowed so CI runs early when
the user asked to open or ship a PR. **Marking a PR ready for review** or
pushing behavior changes to an already-ready PR requires approval first. When
updating a PR body after approval, add these items under `## Review` (layout in
the `pr` skill):

```markdown
- **Verdict:** approved at `<sha>` (diff `<12-hex>`) | overridden by <user> at `<sha>` (diff `<12-hex>`)
- **Reviewers:** <hunt-1-model> ×<a>, <hunt-2-model> ×<b>

<details>
<summary>Findings: <n> fixed, <n> declined, <n> deferred, <n> narrowed, <n> overridden</summary>

| ID | Severity | Outcome | Finding |
|---|---|---|---|
| L1 (A1, B2) | blocker | fixed | `<file>:<line>` <claim, one line> |
| L2 (B1) | nit | declined | <claim>: <reason> |

</details>
```

`<sha>` is the commit the panel approved or the user overrode; `<12-hex>` is the
hash verified against the approving seats' headers, never recomputed over an
unreviewed commit. A repo whose checker has no `diff-hash` mode keeps the plain
``approved at `<sha>` `` shape until `/simianize` upgrades it. Drop
`, <n> deferred`, `, <n> narrowed`, or `, <n> overridden` when there is none,
and the `<details>` block when no seat raised a finding.

## Chat report

```markdown
**Review loop: approved** at `<sha>` · <N> rounds · Hunt-1 ×<a>, Hunt-2 ×<b> · pushed: yes|no

| ID | Severity | Outcome | Finding |
|---|---|---|---|
| L1 (A1, B2) | blocker | fixed | <claim, one line> |
| L2 (B1) | nit | declined | <claim>: <reason> |

**Diff:** <shortstat before> → <shortstat after>

**Usage:** <per seat, or "not exposed">
```

A stuck loop reads **Review loop: stuck** instead, and the disputed items
follow. An overridden loop reads **Review loop: approved (override)**, and its
`overridden` items stay in the table.
