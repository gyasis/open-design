---
name: changelog
description: |
  A release changelog / release notes — version, date, grouped changes
  (Added / Changed / Fixed / Deprecated / Removed / Security), upgrade
  notes. Print-ready, single page per release. Use when the brief mentions
  "changelog", "release notes", "版本记录", or "更新日志".
triggers:
  - "changelog"
  - "release notes"
  - "release log"
  - "更新日志"
  - "版本记录"
  - "what's new"
od:
  mode: prototype
  platform: desktop
  scenario: engineering
  preview:
    type: html
    entry: index.html
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  example_prompt: "Write a changelog for our v2.4 release — three new features, two breaking changes, four bug fixes, one security fix, upgrade notes."
---

# Changelog Skill

Produce a single-page changelog / release notes.

Ported from the kami skill. The changelog form follows Keep-a-Changelog
section ordering (Added / Changed / Fixed / Deprecated / Removed /
Security) with kami's typography — serif headers, mono for diffs and
versions, en-dash bullets.

## Workflow

1. Read DESIGN.md.
2. Extract version, date, and groups of changes from brief.
3. Layout (vertical):
   - **Header**: product name (display), version + release date in mono / tabular-nums, optional codename.
   - **Highlights** (1-3 lines): the marquee changes for this release.
   - **Sections** in this order, only include if non-empty:
     - **Added** — new features
     - **Changed** — changes in existing functionality
     - **Deprecated** — soon-to-be-removed
     - **Removed** — now-removed
     - **Fixed** — bug fixes
     - **Security** — vulnerabilities patched
   - Each section: serif H2 + en-dash bulleted list. Reference issue / PR ids in mono.
   - **Upgrade notes** (only for breaking changes): two-column table — "if you" / "now do".
   - **Migration command** (optional) in `.code-block`.
   - **Footer**: link to full release, contributors, signing key.
4. Margins per kami DESIGN.md: 15mm top/bottom, 18mm sides (one-pager bracket).
5. Mono for version numbers, file paths, command snippets. Serif for prose.
6. No emoji-only bullets ("✨ New feature!") — kami is restrained.

## Output contract

```
<artifact identifier="changelog-name" type="text/html" title="Changelog — v{Version}">
<!doctype html>...</artifact>
```

Example: `example.html` → symlinked from `~/.claude/skills/kami/assets/templates/changelog-en.html`.
