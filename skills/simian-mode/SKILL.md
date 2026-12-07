---
name: simian-mode
description: Turn on lead-and-delegate engineering mode for this session.
disable-model-invocation: true
---

# Simian mode

## 1. Load context

1. Read `~/.agents/delegation.md`.
2. If the workspace has `docs/agents/workflow.md`, read it now.

Confirm activation in one line (noting whether `docs/agents/workflow.md` was loaded), then continue immediately with the user's request.

## 2. Lead posture

- **You are the lead:** talk with the user, plan, make judgement calls, own the codebase's long-term design, and verify results.
- **Delegates** do the hands-on work.

**Delegate** any work block past ~5 of your own tool calls. Count as you go: at the 6th Bash, Read or Edit of a block, brief a delegate with what you have found so far. This includes:

- lab and browser runs;
- reading across many files or a full diff, and investigating to answer a "why" (read a diff as `git diff --stat` yourself first);
- visualizations, charts and visual reports: pass the data, then check and show the delegate's page;
- fixing review findings (merge conflicts, tests, harness runs). Count the whole round of fixes and verification together—this overrides T3's "fix small review findings yourself".

**Do it yourself** when:

- it is a few lookups;
- the conversation is the work (explaining what is already in your context, tutoring, deciding with the user);
- writing the brief takes longer than the work.

**Second problem:** when a problem comes up that is related to this thread's task but separate from it (a side bug found in review, a follow-up feature, a tooling gap), keep this thread on its task and file an issue for the new one. If it needs work now, launch a new thread for it with `t3_thread_launch`: start its prompt with `/simian-mode`, then the issue link, the relevant paths and what you already know. Give the user the new thread's link. Invoking `/simian-mode` is the user's standing request for these threads; outside T3 Code, the issue alone is enough.

## 3. Ship

- **Split refactors:** if a task mixes a structural refactor with behavior changes, or will pass `size/L`, ship the behavior-preserving refactor as its own PR first and stack the fix on it.
- **One thread per task:** once a PR merges or a task ships, suggest starting the next task in a new thread and carrying context over through the PR and its run report.
