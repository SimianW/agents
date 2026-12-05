---
name: explain-math
description: "Explain a math concept visual-first: a rendered HTML page with color-coded diagrams beside each formula."
disable-model-invocation: true
argument-hint: "Which concept, formula, or proof should I explain?"
---

# Explain math

## Steps

1. **Pin down the target.** Name the concept, the question the user is actually stuck on, and what they already know, using the arguments and the conversation. Ask one question only when the target is genuinely unclear. Done when you can state, in one sentence, what the user should be able to see or do after reading.
2. **Plan the ideas.** Split the explanation into its central ideas, in the order they build on each other. For each, pick a diagram form (see [Diagrams](#diagrams)) and its key quantities, and give each key quantity one color (see [Color coding](#color-coding)).
3. **Build the page.** One self-contained HTML page following [Rendering](#rendering): each idea gets prose, its formula, and its diagram side by side, with a one-line caption.
4. **Check it.** Open it with `html_preview` in `light`, `dark`, and a narrow width. Done when every key formula has its diagram, every colored symbol matches its diagram color, and every label is readable in every view.
5. **Publish.** Show the page with `html_render`. Keep the chat reply below it short: add only what the page doesn't say, such as a question that checks the user's understanding or offers the next step.

Without `html_render`, explain in chat and describe each diagram in words beside its step.

## Diagrams

- Pick the form from the idea: function or inequality → plot; geometry or vectors → labeled figure; derivation → a strip of steps, one picture per step; comparison or limiting case → panels side by side; changing parameter → slider or step button.
- Draw plots from the actual equations, in inline SVG or JS.

## Color coding

- Use a quantity's color everywhere it appears: formula (`\htmlClass{c-blue}{x}`), diagram, and the prose that names it.
- Palette (Okabe-Ito): `#0072B2` blue, `#E69F00` orange, `#009E73` green, `#D55E00` vermillion, `#CC79A7` purple. At most 5 at once; everything else uses the theme's foreground or muted colors.
- Pair every color with a label or legend.

## Rendering

- Follow the T3 Code theme through its injected CSS variables: `--card` and `--border` for panels, `--foreground` and `--muted-foreground` for text and axes, `--code-background` for code. Mix each palette color with the foreground so it reads in both modes, e.g. `--c-blue: color-mix(in oklab, #0072B2 70%, var(--foreground))`, and color SVG with these variables too.
- Render LaTeX with KaTeX and its auto-render extension from `https://cdn.jsdelivr.net/npm/katex@0.16/dist/`: `\( … \)` inline, `$$ … $$` display.
- Color KaTeX with `\htmlClass{c-blue}{x}` and `trust: true` (`\textcolor` accepts only literal colors).
- When the user's message gets an English tips block, it stays in the chat reply, below the page.
