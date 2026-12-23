---
name: pr
description: "Use when opening a PR, or writing or updating a PR title or body."
---

# PR

Title: `type(scope): subject`, naming a real symbol when one carries the change.

Body: a one-minute briefing in this shape. Drop `Scope` and `Tradeoffs` when empty; every other heading stays. Keep it under 40 lines, not counting images and folded `<details>`.

```markdown
## Why

<the problem, as its user meets it, and its cause>

## What changed

<the change, in behavior first>

<visible change: the screen sketch>

## Scope

<what this leaves alone that a reader would expect it to cover>

## Tradeoffs

<rejected alternatives a reviewer would otherwise ask about>

## Evidence

- **Before:** <screenshot, output or failing test, at the base commit>
- **After:** <the same check, at the PR head>
- **Existing tests modified/removed:** <None, or each one and why>
- **Not verified:** <what no check here exercised>

## Merge danger

| Door | Blast radius |
|---|---|
| <one-way or two-way> | <who or what breaks if this is wrong> |

<one-way only: what a revert cannot undo, and what guards it>
```

## Screen sketch

Every visible change gets a **screen sketch** under `What changed`: a simplified before and after of the screen, side by side, that shows where the feature sits and what moved.

- Draw both sides at the same size and layout, with grey bars for content and only the changed part in color: red dashed for what is lost or wrong, green for what is new.
- Put a one-line caption under each side, in the user's words.
- Draw it as HTML or SVG, save a PNG on an opaque background so it reads in GitHub's light and dark themes, look at the PNG, then attach it like a screenshot.

The sketch explains the change; the screenshots under `Evidence` prove it. A visible change needs both.

## Evidence

**Before** and **After** are one check run twice, so the pair shows the change and nothing else. Give the command and the lines of output that decide it. New behavior has no before: write `new`.

- **Visible UI:** embed a real screenshot of the running UI, before and after, in the same state, theme and width. Motion or interaction gets a short recording. When no capture is possible, say why under **Not verified**.
- **Bug fix:** name the test or repro that fails before and passes after.
- **Existing tests modified/removed:** list every assertion loosened, changed or deleted. A reviewer reads an unlisted one as a weakened test.
- **Not verified:** name the concrete gaps (a browser, production config, load, concurrency).

## Where evidence lives

An upload is as public as its repo, and stays reachable by its link. Before uploading, look at each file and remove account names, private titles, URLs, message text and secrets.

| Evidence | Put it |
|---|---|
| Deciding lines of output | in the body, longer output in `<details>` |
| Screenshot, recording | on the PR: write `![alt](./after.png)` in the body, then `gh pr edit <n> --attach ./after.png` uploads it and rewrites the reference |
| HTML or Markdown report, interactive demo | a GitHub **issue artifact** on the issue the PR addresses: `gh issue artifact create <issue> report.html#Evidence`, then name the issue and the artifact in the body. PRs cannot hold artifacts. With no issue, use a PR comment |
| CI output (traces, coverage, builds) | a GitHub **Actions artifact**: link the run. It expires, so copy the deciding lines into the body |

## Merge danger

Judge the door by what a revert leaves behind.

- **Two-way:** reverting the PR restores the old state in full.
- **One-way:** something outlasts the revert: migrated or deleted data, a published release, a stored format or public API others already depend on, a message sent.
