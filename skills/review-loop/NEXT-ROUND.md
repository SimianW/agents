# Step 6 · Next round

Start one only if budget remains and a finding is `disputed` or Step 5 changed
any file at tier 1 or above (behavior code or an agent steering file). By
default, start every panel seat (`Hunt-1`, `Hunt-2`, …) in parallel with a fresh
call: the Round 1 brief with the new `<head>`, the ledger (`fixed:` /
`disputed:` / `declined:` / `deferred:` + evidence), the same base, and the
change since last round.

**Single-seat re-check:** on a tier 1 change, you may run **only** the raising
seat when all four hold: (1) no finding is `disputed`, and every other seat
already approved the prior round with no fixed, open, disputed, or
declined/downgraded blocker or should of its own; (2) every fixed blocker or
should came from that single seat; (3) the fix diff since last round touches
only files already in the diff, adds no new file, and changes ≤ 40 behavior
lines (excluding comments and blanks) with no new async or state-machine path;
and (4) no tier 2 / high-risk file was touched. Already-approving seats are
skipped for that round.

Each seat that runs has this scope:

- its own ids that are fixed, open, or disputed;
- its own blockers and shoulds you declined, deferred, or downgraded, so it can
  answer;
- the change since last round.

Each seat lists its ids under `### Earlier findings` as `resolved` or
`still open: <reason>`; a seat with no ids writes `None.` there and reviews only
the change. A decline or defer the seat still contests with new evidence becomes
`disputed`. Seats raise new findings only in changed code; those go through
Steps 3–5.

**Round 2+ over-engineering audit (`Hunt-2`):** in Round 2+, `Hunt-2` (prefix
`B`, or the non-raising seat when `Hunt-2` was the sole raiser) also audits the
fix diff since last round for **over-engineering** (disproportionate state,
branches, guards, or test weight for the bug solved). Flag any such fix as
`<P># · over-engineering` and recommend a simpler fix, `narrow`, or `defer`.
