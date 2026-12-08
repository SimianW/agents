# After approval

When the base branch moves after approval:

- Update the branch only when GitHub reports a merge conflict, and only by
  merging `origin/<base>` into it. Never rebase, amend, or force-push an
  approved branch.
- Leave the Verdict item as it is. Never point it at a commit that no seat and
  not the user saw, and never move a user's override.
- Run the PR-body check. Pass: push. Fail: if every flagged change comes from
  resolving the merge conflict, run one **merge round**, which does not count
  against the budget: every panel seat reviews only the resolution
  (`git show --remerge-diff <merge>`); on APPROVE set the Verdict to the merge
  commit and its `diff-hash origin/<base> <merge>`. Otherwise, or on a confirmed
  blocker or should, run a normal round, which counts; with no budget left, the
  loop is Stuck.
- An overridden PR whose check fails after the merge goes back to the user as
  Stuck; it gets no merge round.
