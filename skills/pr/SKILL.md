---
name: pr
description: "Use when opening a PR, or writing or updating a PR title or body."
---

# PR

Title: `type(scope): subject`, naming a real symbol when one carries the change.

Body: a one-minute briefing in this shape. Drop `Scope` and `Tradeoffs` when empty; every other heading stays. Keep it under 40 lines, not counting images, diagrams and folded `<details>`.

```markdown
## Why

<the problem, as its user meets it, and its cause>

## What changed

<the change, in behavior first>

<visible change: the before and after pictures>

<the change diagram>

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

## Before and after pictures

Every visible change shows its **before** and **after** together under `What changed`, in the same state, theme and width, each with a one-line caption in the user's words. Put wide screens one above the other, so details stay readable.

1. **Real screenshots** of the running product, one at the base commit and one at the PR head. Motion or interaction gets a short recording instead. Crop to the part that matters, which also removes sidebars and titles, and outline a small change (red before, green after).
2. **A screen sketch**, only when the product cannot be captured. Label it `Sketch` and give the reason under **Not verified**. Draw both screens in one image: grey bars for content, color only on the part that changed (red dashed for what is lost or wrong, green for what is new). Save it as a PNG on an opaque background, so it reads in GitHub's light and dark themes.

Look at every image before attaching it.

## Change diagram

Every PR has one diagram under `What changed` that explains the change itself: what now happens differently inside, which the pictures of the screen cannot show. Pick the kind by what changed:

| What changed | Mermaid diagram |
|---|---|
| Who tells whom, or in what order | `sequenceDiagram`, with a `Before` and an `After` block; the default |
| What you get depends on what happened earlier | `stateDiagram-v2` |
| Which code calls or owns which | `flowchart` |

- Show old and new in one diagram. Mark each removed step `−` and each added one `+`, and color them with exactly these lines. GitHub draws the text light in dark mode and dark in light mode, so a color has to be translucent or an outline for the text to show in both:

  ```text
  rect rgba(248, 81, 73, 0.15)                 sequenceDiagram: around Before
  rect rgba(46, 160, 67, 0.15)                 sequenceDiagram: around After
  style A stroke:#f85149,stroke-dasharray:5    flowchart: removed box A
  style B stroke:#2da44e                       flowchart: added box B
  linkStyle 0 stroke:#2da44e                   flowchart: added arrow, counted from 0
  ```
- Draw only the changed parts and their direct neighbors, about 10 boxes or messages at most. A PR with separate changes gets one small diagram for each.
- Take every step from the code, a test or a run, and use the names a reader finds in the diff.
- After opening the PR or editing its body, check the diagram twice:
  1. `gh pr view <n> --json body -q .body | grep -nE 'rect (rgb\(|#|[a-z]+$)|fill:|[ ,]color:'` prints nothing. A line it prints is a color that hides text in one of the themes.
  2. Open the PR on GitHub, scroll to the diagram and look at it: every label is readable, no box sits under the zoom buttons in the bottom right corner (a `flowchart TB` that ends in one box leaves it free), and there is no error box. GitHub draws it only on screen.

## Evidence

**Before** and **After** are one check run twice, so the pair shows the change and nothing else. Give the command and the lines of output that decide it. New behavior has no before: write `new`.

- **Visible UI:** real screenshots under `What changed` count as the before and after; point to them.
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
