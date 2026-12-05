---
name: review-loop-deprecated
description: Deprecated single-reviewer review loop (Sol rounds, then an Opus pass); run only when the user names it.
disable-model-invocation: true
---

# review-loop-deprecated

Deprecated: `review-loop` replaces this with a two-model panel.

Make the most minimal possible changes to appease the reviewers. Be careful
of scope creep and don't be scared to push back.

## Budget

- If the repo has `scripts/review-tier.py` or `scripts/check-pr-body.py`, run
  it against the base (`check-pr-body.py tier <base>`); its tier sets the
  budget: tier 0 needs no review, tier 1 gets the default, tier 2 may extend
  to 5. Otherwise use the rules below.
- Default: 3 rounds total. Round 1 is full. Later rounds check only
  changed code and open findings.
- Extend to 5 only for security, permissions, auth, data loss, or
  state/concurrency, while a blocker or should stays open with evidence. Or when
  the user asks.
- Stop early if a round returns only nits. Declined nits and comment,
  doc, or format-only fixes need no new round.
- Stop at the first APPROVE on the current behavior diff. 5 rounds is the
  hard ceiling.
- After the reviewer approves, a final Opus pass (step 5) has its own budget: 2 rounds
  (tier 1, or the default), 3 (tier 2, or an extended loop). Tier 0 gets none.
- One reviewer at a time.
- Keep a ledger: id, severity, outcome, usage if returned. Never guess it.

## 1. Scope

Scope and base as in `review-loop` step 1, except: the change is base to
working tree in those paths, with untracked files, and is not committed
first. Use one diff command all rounds. State intent and out-of-scope in 1-2
sentences. Run covering checks. Do not send code this change breaks. Note
missing or pre-failing checks in the brief.

## 2. Start the reviewer

The reviewer is the Hunt row of `~/.agents/delegation.md` unless the user
named another. Route each round as `review-loop`'s **Routing** does, and
record provider, model, and effort only if exposed. In Claude Code outside
T3, use a custom subagent only if it is set up to run the Hunt model. If no
route runs it (for example, Codex credits ran out), ask the user once which
model to use instead, run the whole loop on that one model, and name it in
the PR line.

Do not edit scoped files while review runs. Wait for the notice. Do not
poll or start a second reviewer. On failure, cancel, verify stop, restart
with the ledger.

Round 1 brief: `review-loop`'s round 1 brief (and its Standards rule), with
these differences: no `Head:` or diff-hash lines, `See: git diff <base>
[-- <paths>]; git status --short (read untracked).`, findings numbered
`R1, R2, ...`, no `**Evidence:**` line, and `should = real bug callers will
hit, in intent.`

## 3. Answer findings

Check each finding and severity yourself.

- Agree: smallest fix. Prefer delete or narrow over new lock, cache,
  helper, or option. Fix the case that happened. Add one focused test
  that fails without the fix; when the repo's standards require one, it is
  mandatory. Show it failing on the old code.
- Disagree: say why, with evidence (file:line, test, output).
- Out of scope or nit: decline in one line. List as follow-up.

Update the ledger. Re-run checks and `git diff --shortstat <base>`. If
review grew the diff, cut first. Do not agree just to end the loop.

## 4. Next round

Start one only if budget remains and a blocker or should is open, behavior code
changed, or approval does not cover the current behavior diff. Use a fresh
`delegate_task` in T3, or follow up the saved native ID. Send the round 1 brief,
the ledger (`fixed:` / `disagree:` / `declined:` + evidence), the same base
diff, and the change since last round. Tell the reviewer: open ids and changed
code only, and list each old id under `### Earlier findings` as `resolved` or
`still open: <reason>`.

## 5. Final Opus pass

Once the reviewer approves, run one more full review with Opus 5.5 on extra-high effort
(T3 target: `{"providerInstanceId": "claudeAgent", "model": "claude-opus-5-5",
"options": {"effort": "xhigh"}}`). Send the round 1 brief with the full base
diff, plus the ledger so Opus skips settled ids, and tell Opus to number its
findings F1, F2, .... If you fix a blocker or should, the next Opus round
checks open ids and changed code only; it does not go back to the reviewer.
Opus's APPROVE on the current behavior diff closes the loop. Skip this pass
when the whole loop already ran on Opus 5.5.

## 6. Stop and ship

Agreed: APPROVE from the last reviewer on the current behavior diff, no
blocker or should open, no concern of your own. Stuck: an item stays disputed
after two replies, or budget ends. Show both sides in 2-3 lines each. The
user decides. Budget end is not approval. Override works as in `review-loop`
step 7.

Do not push during the loop. Push after agreement only if the user asked
to push, ship, or update the PR. If you push to a PR, add the Verdict,
Reviewers, and folded ledger in `review-loop`'s step 7 shape, but with the
plain Verdict `` approved at `<sha>` `` | `` overridden by <user> at `<sha>` ``
(no diff hash; `<sha>` holds the approved diff), with Reviewers as
`<model> ×<N> → <final model> ×<M>` (drop `→ <final model> ×<M>` when the
whole loop ran on one model) and `R`/`F` ids in the ledger. Report to the
user in `review-loop`'s report shape with `<N> rounds <model>, <M> <final
model>` in the header.
