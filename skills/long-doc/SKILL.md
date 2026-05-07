---
name: long-doc
description: |
  Long-form document — white paper, technical report, annual review,
  research memo. Multi-page, chapter-organized, paginated for print.
  Editorial-grade typography with cover, TOC, chapters, figures, callouts.
  Use when the brief mentions "white paper", "白皮书", "long doc", "annual
  report", "technical report", "research memo", or "年度总结".
triggers:
  - "white paper"
  - "whitepaper"
  - "白皮书"
  - "long doc"
  - "long document"
  - "technical report"
  - "research memo"
  - "annual report"
  - "年度总结"
  - "年度报告"
od:
  mode: prototype
  platform: desktop
  scenario: editorial
  preview:
    type: html
    entry: index.html
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  example_prompt: "Write a 6-page white paper on the state of patient-data interoperability in EU clinical trials — cover, TOC, three chapters, two charts, conclusion."
---

# Long-Doc Skill

Produce a multi-page A4 long-form document — white paper, annual report,
technical report.

Ported from the kami skill. The template is print-first, paginated with
hard `break-before: page` between chapters, with editorial tracking and
serif body that's tight enough to read at 10pt without floating.

## Workflow

1. Read DESIGN.md.
2. Map outline: cover → TOC → chapters (2-6) → conclusion → appendix.
3. Layout per page:
   - **Cover**: display title (36pt), author / org / date right-aligned, heavy whitespace.
   - **TOC**: chapter list with leader dots and page numbers (tabular-nums).
   - **Chapter open**: serif H1 22pt with ink-blue 2.5pt left bar, optional pull quote.
   - **Body**: 10pt serif, line-height 1.55, generous paragraph spacing.
   - **Figures**: ivory cards with whisper shadow, en-dash captions.
   - **Pull quotes**: 2pt brand border-left, olive color, no italic.
   - **Section-level dark/light alternation** (per kami) for visual rhythm in long docs.
4. Margins per kami DESIGN.md: 20mm top, 22mm sides, 22mm bottom.
5. Pagination contract: `break-inside: avoid` on cards / metrics / quotes / figures; `break-before: page` between chapters.
6. Footer with page number + document mark, absolute-positioned.

## Output contract

```
<artifact identifier="longdoc-name" type="text/html" title="Long Doc — {Title}">
<!doctype html>...</artifact>
```

Example: `example.html` → symlinked from `~/.claude/skills/kami/assets/templates/long-doc-en.html`.
