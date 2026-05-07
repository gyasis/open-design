---
name: portfolio
description: |
  A multi-page portfolio of case studies / projects — cover, intro,
  case-study spreads with hero image / metrics / process / outcome.
  Designed for designers, engineers, researchers, founders. Use when the
  brief mentions "portfolio", "case studies", "作品集", or "case study book".
triggers:
  - "portfolio"
  - "case studies"
  - "case study book"
  - "作品集"
  - "project showcase"
od:
  mode: prototype
  platform: desktop
  scenario: career
  preview:
    type: html
    entry: index.html
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  example_prompt: "Build a portfolio for a product designer — cover, three case studies (each: problem / process / outcome / metrics), about page."
---

# Portfolio Skill

Produce a multi-page A4 portfolio with case-study spreads.

Ported from the kami skill. The portfolio form sits between resume
(career-summarizing) and long-doc (chapter-organized) — each case is a
one-or-two-page spread with hero / process / outcome.

## Workflow

1. Read DESIGN.md.
2. Map outline: cover → about → 3-6 case studies → contact.
3. Layout per case study:
   - **Hero strip**: project title (display), client / role / year / duration.
   - **One-line outcome**: ink-blue, 14-16pt, the single takeaway.
   - **Hero image / mockup** in an ivory card with whisper shadow.
   - **Problem / Approach / Outcome** three-column or three-row block.
   - **Metrics tile** (3-4 numbers) — ink-blue values, olive labels, tabular-nums.
   - **Tags** for tech / role / collaborators (solid-hex pills).
   - **Optional process diagram** (use kami's `assets/diagrams/` primitives).
4. Margins per kami DESIGN.md: 12mm top/bottom, 15mm left/right (denser to give imagery room).
5. `break-inside: avoid` on each case-study spread; `break-before: page` between cases.
6. Image discipline: `object-fit: contain`, never stretch or crop.

## Output contract

```
<artifact identifier="portfolio-name" type="text/html" title="Portfolio — {Name}">
<!doctype html>...</artifact>
```

Example: `example.html` → symlinked from `~/.claude/skills/kami/assets/templates/portfolio-en.html`.
