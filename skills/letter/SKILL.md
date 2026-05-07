---
name: letter
description: |
  A formal letter — cover letter, resignation, recommendation, customer memo.
  Generous margins, single column, signature block. Use when the brief
  mentions "letter", "cover letter", "resignation", "recommendation",
  "memo", "信件", "辞职信", or "推荐信".
triggers:
  - "letter"
  - "cover letter"
  - "resignation letter"
  - "recommendation letter"
  - "formal letter"
  - "memo"
  - "信件"
  - "辞职信"
  - "推荐信"
od:
  mode: prototype
  platform: desktop
  scenario: communication
  preview:
    type: html
    entry: index.html
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  example_prompt: "Draft a cover letter for a senior data engineer applying to a stealth healthcare startup — three paragraphs, warm but specific, signed."
---

# Letter Skill

Produce a single-page formal letter.

Ported from the kami skill. The letter form is the most ceremonial in the
kami library — 25mm margins on all sides, single-column body, generous
spacing between sender / recipient / date / salutation / body / closing
/ signature.

## Workflow

1. Read DESIGN.md.
2. Extract sender, recipient, intent, tone (formal / warm / direct) from brief.
3. Layout (vertical, top to bottom):
   - **Sender block** (top-right): name, title, company, address, contact.
   - **Date** below sender block, right-aligned.
   - **Recipient block** (top-left): name, title, company, address.
   - **Salutation**: "Dear {Name},"
   - **Body**: 3-5 paragraphs, 10-11pt serif, line-height 1.55.
     - Paragraph 1: hook / context.
     - Paragraph 2-3: substance.
     - Paragraph 4: ask / next step.
     - Paragraph 5 (optional): closing thought.
   - **Closing**: "Sincerely," / "Warm regards,"
   - **Signature line**: 0.5pt warm-gray, 60mm wide.
   - **Printed name** below signature line.
4. Margins per kami DESIGN.md: **25mm all sides** (most formal).
5. No tags, no metrics, no pull quotes — letter form is austere.
6. No emoji, no italic, no synthetic bold.

## Output contract

```
<artifact identifier="letter-name" type="text/html" title="Letter — {Subject}">
<!doctype html>...</artifact>
```

Example: `example.html` → symlinked from `~/.claude/skills/kami/assets/templates/letter-en.html`.
