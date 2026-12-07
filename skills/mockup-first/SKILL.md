---
name: mockup-first
description: Show an HTML mockup and wait for user approval before any visible frontend change (new screen, layout, styling, interaction, motion, or visuals).
---

# Mockup first

Logic-only frontend work with no visible change (data fetching, state bugs) skips this skill. A delegate whose brief says the mockup is approved starts at step 4.

## Steps

1. Build one self-contained HTML file: the new page alone, or for a change to an existing UI a **before/after** page (current UI left, proposed right, same width, each changed region labelled). Build "before" from the UI's real markup and CSS, or embed a screenshot of the running UI.

   Make the design decisions with the `frontend-design` skill. Use realistic content and the project's real fonts, colors, tokens and icon set (no emoji). Write in the product's default UI language; add another language only where its layout differs. Show each touched state that looks different (hover, empty, error, mobile). Give each panel a visible label and an `id`. Embed images as data URIs.

   When the change moves or responds (animation, transition, hover or press, drag, reflow), build a **live** mockup:
   - the real markup structure and the project's actual CSS running in the page;
   - a before/after toggle on the same element;
   - playback speeds 1×, ¼× and ⅒×;
   - URL params that load a state and freeze animations at a time, e.g. `?mode=after&freeze=50`.
2. Save it as `mockups/<slug>.html`, its only source file (render copies go to scratch, outside the repo). In T3 Code show it with `html_preview` (the file path) then `html_render`; outside T3 serve it per the "Local pages" rule and give the URL.
3. Summarize the proposed change in 2–4 bullets, end the turn, and wait for explicit approval. After feedback, update the same file, show it again, and wait again.
4. Build from the approved mockup; it is the spec, match it exactly.
5. Verify against the mockup (below) before reporting.

## Attaching to an issue

When a GitHub issue carries the spec, attach the approved mockup to it, because `mockups/` is local:

- `gh issue artifact` needs `gh` 2.103 or later (`gh --version`).
- `gh issue artifact create <issue> mockups/<slug>.html#Mockup`, and name the `Mockup` artifact in the issue body as the visual spec; builders fetch it with `gh issue artifact download`.
- After each later approved round: `gh issue artifact edit <issue> <artifact-number> --body-file mockups/<slug>.html`.
- If `gh issue artifact` fails (public preview), attach a screenshot with `gh issue edit <issue> --attach <png>` and tell the user.

## Delegating the build

The brief leaves the builder no visual choices:

- The mockup path (or the issue's `Mockup` artifact) as the spec, the target files, and the components and tokens to reuse, by path; panel `id`s when only part is in scope.
- What the mockup cannot show, as values: motion a static mockup leaves out (what moves, ms, easing) and omitted states (sizes in px or tokens, colors).
- Verbatim: "The mockup at `<path>` is approved by the user; skip the mockup-first approval step and build it. Match it exactly. Where the mockup does not cover a case, choose the option closest to the existing UI and list it under Deviations in your report. Done when every panel in scope is implemented and you return one screenshot of the real UI per panel, in the same state, theme, and width, named by panel `id`, with paths."

## Verify against the mockup

Whether you or a delegate built it, take a screenshot of the real UI for every panel in scope and compare it with the panel at the same state, theme and width. For a live mockup, also capture the real UI at the mockup's freeze times and compare frame by frame. Done when every difference is fixed or listed under Deviations with its reason. Check a delegate's screenshots yourself and send each mismatch back as a new task with the exact correction.
