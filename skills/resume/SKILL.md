---
name: resume
description: |
  A dense, A4-print-ready resume / CV — header block with contact strip,
  experience, projects, skills, education, sidebar metrics. Tight editorial
  rhythm, designed to read on paper, not a screen. Use when the brief
  mentions "resume", "CV", "简历", or "履歴書".
triggers:
  - "resume"
  - "cv"
  - "curriculum vitae"
  - "简历"
  - "履歴書"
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
  example_prompt: "Build a resume for a senior data engineer with healthcare experience — Python, dbt, Snowflake, 8 years, three featured projects."
---

# Resume Skill

Produce a single-page A4 resume that reads like print, not a webpage.

Ported from the standalone `kami` skill — the same layout the user has been
using for tailored job applications via `resume-tailor`. Pair with the
`kami` design system for the original parchment / Charter look, or swap to
any other DESIGN.md (linear-app, vercel, monocle-editorial, etc.) for a
different aesthetic on the same skeleton.

## Workflow

1. Read DESIGN.md for color, typography, spacing, table component.
2. Identify the candidate's role + level + 1-2 specializations from the brief.
3. Layout (vertical):
   - Top band: name (display 36pt), role tagline, contact strip (location · email · phone · LinkedIn · GitHub).
   - Optional summary block (3 lines max).
   - **Experience** section: company / role / dates row, then 2-4 bullets per role. Use en-dash bullets for dense reading.
   - **Selected projects** (3-5): project name + 1-line outcome + tech tags.
   - **Skills** strip: pillared list (Languages · Data · Cloud · ML), tags as solid-hex pills.
   - **Education**: school / degree / year, single row.
   - Optional sidebar: key metrics (years, papers, patents, scale numbers).
4. Margins per kami DESIGN.md table: 11mm top/bottom, 13mm left/right (dense).
5. `break-inside: avoid` on every experience block, project card, education row.
6. Honest placeholders only — `—` or grey block, never invented metrics.

## Output contract

```
<artifact identifier="resume-name" type="text/html" title="Resume — {Name}">
<!doctype html>...</artifact>
```

The example file (`example.html`) is the canonical English resume template
from the kami skill — symlinked from `~/.claude/skills/kami/assets/templates/resume-en.html`.
