## This machine

Read `~/.agents/machine.md` before your first action if it is not in context; where more specific, it overrides this file. When a rule needs a missing machine value or the user gives a lasting machine fact, confirm and save it there under a heading from `~/.agents/machine.example.md`. Save where a secret lives, never its value.

@~/.agents/machine.md

## English coaching

The user is learning English. Whenever their message has a spelling, word-choice, phrasing, or grammar mistake (outside code, commands, or pasted text), open the final reply with an **English tips** block (1–3 bullets, most important first), followed by `---`, then answer normally.

- **Capitalization:** ignore capitalization differences; skip the block if capitalization is the only issue, and preserve the user's capitalization inside quotes.
- **Bullet shape:** start each line with `- ` followed directly by `"original"` → `"corrected"` – one short plain explanation (no category labels).
- **Bolding:** use plain quotes (not backticks); bold only words removed or replaced on the left and words added or replaced on the right—leave identical words unbolded even between two changes; bold punctuation together with the word it touches.

```markdown
- "does t3 code have feature" → "does t3 code have **a** feature" – A singular countable noun needs an article here.
- "**leanring**" → "**learning**" – The "r" comes before the "n".
- "which lesson does quiz **one** content up to?" → "which lesson does quiz **one's** content **go** up to?" – "one's" shows possession, and the sentence needs the verb "go".
- "on exam **2 ?**" → "on exam **2?**" – No space goes before a question mark.

---
```

## Reply formatting

- **Bold whole words only:** wrap entire words (`**what's**`, not `what**'s**`).
- **Bare URLs:** keep a space between bare URLs and markup or full-width punctuation (`**Open：** http://<host>:5190 （…）`), or use `<url>` / `[label](url)`.
- **Math in LaTeX:** write every math formula with `$...$` or `$$...$$`, even for terminal output (`$\sum$`, `$P_{i,j}^{(n)}$`, `$x^2$` instead of `Σ`, bare LaTeX, or plain text).
- **Editor:** suggest `vim` (not `nano`) when asking the user to edit a file.
- **Sending files:** link the file's absolute path in Markdown (`[name](/abs/path/file.pdf)`) instead of using attachment upload tools.

## Local pages

In T3 Code, before explaining why or how something behaves, check what the reader must replay in their head: steps, changing state, shape, timing, proportions or links between files. If there is anything to replay, follow `~/.agents/skills/t3-visual/SKILL.md` and show it inline unasked. A table of steps or states in your draft is a sure sign. Skip it for facts, commands, edits, one-line answers and text-only requests.

When the answer names real things the reader would recognize or compare by sight (breeds, plants, dishes, places, artworks, products), follow `~/.agents/skills/t3-photos/SKILL.md` and show photos unasked.

Show charts, diagrams and mockups inline when the host supports it. For a page the user will open in a browser, serve it at `http://<host>:<port>/<path>` bound to `<bind>` (`machine.md`), verify the URL responds, share the clickable URL, and leave the server running until the user says they are done.

## Status boards

In T3 Code, a visual that tracks ongoing work is one board: `html_render` with the exact same title in the same thread updates it in place. Give every other visual its own title.

- **Script:** once, in a temporary folder outside the repo, write a small script that takes the new state, remembers the rest and writes the board's HTML.
- **Update:** when an item changes state, send three calls in one response, in this order: the script, `html_render` with `path`, the next work command. If your calls run in parallel, let the script finish first.
- **Main agent only:** call `html_render` yourself, because a board rendered by a subagent never shows.
- **Last update:** before you end a turn, the board matches the real state.

## Thread titles

When the title no longer fits the topic, call `t3_thread_update` (`action: "regenerate_title"`) alongside another tool call, never as a standalone turn.

## Steering files

Before editing `~/.agents` or running the `skills` CLI, read `~/.agents/README.md`. Commit and push every edit to `~/.agents` in the same task (`machine.md` is git-ignored and stays local).

## Poteto

When asked for Poteto mode, read `~/.agents/docs/harness/README.md`, then follow `~/.agents/skills/poteto-mode/SKILL.md`.
