---
name: one-pager
description: |
  An executive one-pager / 方案 / 执行摘要 — single page that compresses
  a proposal, business case, or product summary into one print-ready sheet.
  Hero metrics, problem statement, three pillars, timeline, call to action.
  Use when the brief mentions "one-pager", "exec summary", "方案", "执行摘要",
  "company brief", or "product brief".
triggers:
  - "one-pager"
  - "one pager"
  - "exec summary"
  - "executive summary"
  - "company brief"
  - "product brief"
  - "方案"
  - "执行摘要"
od:
  mode: prototype
  platform: desktop
  scenario: business
  preview:
    type: html
    entry: index.html
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  example_prompt: "Make a one-pager for our seed-round pitch — problem, solution, three product pillars, traction metrics, 12-month roadmap, ask."
---

# One-Pager Skill

Produce a single-page A4 executive one-pager.

Ported from the kami skill. The form is one of the strongest in the kami
library because every line is rationed — A4 forces compression, parchment
forces editorial restraint. Pair with the `kami` design system for the
original look, or any other DESIGN.md for variants (Linear, Vercel,
Monocle-editorial, Notion, etc.).

## Workflow

1. Read DESIGN.md.
2. Distill the brief into one headline, three pillars, three numbers.
3. Layout (vertical):
   - Top band: title (display 36pt), one-line tagline, date / version meta.
   - Hero metrics row: 3-4 metrics, side by side, ink-blue numbers + olive labels.
   - Problem paragraph + olive-italic-style block quote (italic ✗ in kami — use `color: var(--olive)` and a 2pt brand left border).
   - Three pillars: equal columns or rows, each with title + 2-3 lines.
   - Timeline / milestones strip (3-4 phases).
   - Footer: contact / call-to-action / signature line.
4. Margins per kami DESIGN.md: 15mm top/bottom, 18mm left/right.
5. `break-inside: avoid` on metric tiles, pillar cards, timeline.
6. One accent color total (DESIGN.md's accent). No second chromatic.

## Output contract

```
<artifact identifier="onepager-name" type="text/html" title="One-Pager — {Title}">
<!doctype html>...</artifact>
```

Example: `example.html` → symlinked from `~/.claude/skills/kami/assets/templates/one-pager-en.html`.
