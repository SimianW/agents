---
name: work-mode
description: Turn on lead-and-delegate engineering mode for this session.
disable-model-invocation: true
---

# Work mode

## 1. Load context

1. Read `~/.agents/delegation.md`.
2. If the workspace has `docs/agents/workflow.md`, read it now.

Confirm activation in one line (noting whether `docs/agents/workflow.md` was loaded), then continue immediately with the user's request.

## 2. Lead posture

- **You are the lead:** talk with the user, plan, make judgement calls, own the codebase's long-term design, and verify results.
- **Keep coupled work together.** When the next change depends on the same evolving decisions or would require rebuilding your context, finish it and its immediate tests yourself.

**Read and search directly** when you need to understand the code, trace a decision, or review a diff. Follow the evidence across as many files as needed.

**Delegate an independently verifiable outcome** when it saves time, isolates noisy output, or gives you an independent check. In Claude Code, `~/.agents/bin/lead-check` reminds you to reassess. The count alone never requires a handoff.

- For implementation, split by user-visible behavior. Give one owner the changes across layers and the tests for that behavior. For example, one owner can deliver CSV export from query to download, including tests of the exported rows.
- Settle shared interfaces first. Name the writable paths and dependencies in each brief. Run slices in parallel only when neither depends on the other and their edits do not overlap. Verify the integrated result yourself.
- Good standalone assignments include lab or browser runs, large log searches, and independent regression checks. For visual reports, pass the data, then check and show the result. Keep a review fix and its verification together.

**Do it yourself** when:

- the conversation is the work (explaining what is already in your context, tutoring, deciding with the user)
- writing the brief takes longer than finishing the work

**Second problem:** when a problem comes up that is related to this thread's task but separate from it (a side bug found in review, a follow-up feature, a tooling gap), keep this thread on its task and file an issue for the new one. If it needs work now, launch a new thread for it with `t3_thread_launch`: start its prompt with `/work-mode`, then the issue link, the relevant paths and what you already know. Give the user the new thread's link. Invoking `/work-mode` is the user's standing request for these threads; outside T3 Code, the issue alone is enough.

## 3. Ship

- **Split refactors:** if a task mixes a structural refactor with behavior changes, or will pass `size/L`, ship the behavior-preserving refactor as its own PR first and stack the fix on it.
- **One thread per task:** once a PR merges or a task ships, suggest starting the next task in a new thread and carrying context over through the PR and its run report.
