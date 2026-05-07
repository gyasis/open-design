# Kami Port — Local Fork Notes

> What's different about this checkout of `nexu-io/open-design`, why, and how
> to use it. Read this before pushing to a personal fork or upstream PR.

---

## TL;DR

This fork adds the [`kami`](https://github.com/tw93/kami) typesetting design
language to OD as **1 design system + 7 new skills**. The standalone
`~/.claude/skills/kami/` skill is untouched — both invocation surfaces work
in parallel:

| Where | What you get | When to use |
|---|---|---|
| **Regular Claude Code chat** (`/kami` triggers, "make me a resume") | Standalone kami skill — single bundled aesthetic + layout, fixed parchment look | Quick one-shot documents, ambient access, pipeline use (resume-tailor, daily-apply) |
| **OD web app** (`pnpm dev:all` → `:5174`) | 7 kami-derived skills × 73 design systems = 510+ combinations | Comparing aesthetics, exploring "what if my resume looked like Linear / Vercel / Monocle / Notion?" |

The two stay in sync because OD's `example.html` files are **symlinks** into
`~/.claude/skills/kami/assets/templates/`. Update kami's templates → OD picks
up the change automatically.

---

## What was added

### 1 design system

| File | What it carries |
|---|---|
| `design-systems/kami/DESIGN.md` | Full 9-section spec — color (warm parchment + ink-blue), typography (Charter / TsangerJinKai02 / YuMincho serif stacks), spacing (4pt base, A4 margins by document type), components (kami-table, metrics, section-title with brand left bar, ring/whisper shadows), do's-and-don'ts. Ported from kami's `references/design.md`. |

### 7 new skills

Each is `skills/<name>/SKILL.md` (with OD's extended `od:` frontmatter)
plus `example.html` (a symlink to the corresponding `~/.claude/skills/kami/assets/templates/<name>-en.html`).

| Skill | Scenario | Doc type | Margins (A4) | Triggers (en/cn) |
|---|---|---|---|---|
| `resume` | career | dense single-page CV | 11mm × 13mm | "resume / cv / 简历 / 履歴書" |
| `one-pager` | business | exec summary, hero metrics, three pillars | 15mm × 18mm | "one-pager / exec summary / 方案 / 执行摘要" |
| `long-doc` | editorial | multi-page white paper, technical report, annual review | 20mm × 22mm | "white paper / 白皮书 / annual report / technical report" |
| `letter` | communication | formal letter (cover, resignation, recommendation) | 25mm all sides | "letter / cover letter / 信件 / 辞职信 / 推荐信" |
| `portfolio` | career | multi-page case-study book | 12mm × 15mm | "portfolio / case studies / 作品集" |
| `equity-report` | finance | single-stock investment memo with comps + candlestick | 20mm × 22mm | "equity report / stock analysis / 投资备忘录 / 估值分析" |
| `changelog` | engineering | release notes (Keep-a-Changelog ordering) | 15mm × 18mm | "changelog / release notes / 更新日志 / 版本记录" |

### Decks — intentionally not added

OD already ships `simple-deck` and `guizang-ppt`. Pair either with the `kami`
design system to get kami-styled slides. Add a dedicated `kami-deck` skill
later if kami's deck-specific rules (1920×1080 fixed canvas, slide tracking
= print/2, Display 64px not H1 30px, eyebrow→rule→H1 ≥ 36px) deserve their
own folder.

---

## Architecture: why this works

OD separates two concerns kami originally fused:

```
┌─────────────────┐         ┌─────────────────┐
│  Skill (layout) │   ×     │ DS (aesthetic)  │   = the artifact
│  resume         │         │  kami           │     (one of many
│  one-pager      │         │  linear-app     │      possible
│  long-doc       │         │  vercel         │      combinations)
│  …              │         │  …              │
└─────────────────┘         └─────────────────┘
```

Kami originally bundled both into one skill — *one aesthetic × eight
layouts*. After the port, OD picks them independently:

- `resume × kami` → original parchment / Charter look
- `resume × linear-app` → clean modern, Inter sans, white background
- `resume × monocle-editorial` (if available) → magazine grid
- `resume × notion` → utility blocks, warm-but-pragmatic
- …and so on for one-pager, long-doc, portfolio, equity-report, changelog

Each combination is a **fresh agent generation** — the agent reads the active
`SKILL.md` (layout intent) + `DESIGN.md` (aesthetic constraints) and emits a
single `<artifact>` HTML. Different DS picks produce genuinely different
skeletons, not just re-skinned kami.

---

## File map of additions

```
open-design/
├── KAMI-PORT.md                                ← this file
│
├── design-systems/
│   └── kami/
│       └── DESIGN.md                           ← ported from kami's references/design.md
│
└── skills/
    ├── resume/
    │   ├── SKILL.md                            ← OD od: frontmatter + workflow
    │   └── example.html → ~/.claude/skills/kami/assets/templates/resume-en.html
    ├── one-pager/
    │   ├── SKILL.md
    │   └── example.html → …/one-pager-en.html
    ├── long-doc/
    │   ├── SKILL.md
    │   └── example.html → …/long-doc-en.html
    ├── letter/
    │   ├── SKILL.md
    │   └── example.html → …/letter-en.html
    ├── portfolio/
    │   ├── SKILL.md
    │   └── example.html → …/portfolio-en.html
    ├── equity-report/
    │   ├── SKILL.md
    │   └── example.html → …/equity-report-en.html
    └── changelog/
        ├── SKILL.md
        └── example.html → …/changelog-en.html
```

**No upstream files were modified.** Adding-only port — safe to rebase or
upstream-PR later.

---

## Running OD locally (test-drive workflow)

### One-time setup

Already done if you got this far. Reference for re-runs:

```bash
cd ~/Documents/code/open-design
nvm use            # Node 22 from .nvmrc
corepack enable    # if pnpm not on PATH
pnpm install       # ~40s, 269 packages
```

### Start

```bash
pnpm dev:all       # daemon (:7456) + Vite (:5173 or next free port)
```

The daemon scans `PATH` and detects `claude` automatically. First run also
auto-creates `.od/` (gitignored) for SQLite + per-project artifacts.

### Open

Vite prints the actual URL on startup. **Heads-up: it bumps to `:5174` if
something else is on `:5173`.** Open whichever URL the log shows:

```
[web]   ➜  Local:   http://localhost:5174/
```

### Test-drive a resume across design systems

1. **Pick `resume`** in the skill picker (your port — should be visible)
2. **Pick `kami`** as design system (also your port — gives original look)
3. Type a prompt, e.g.:
   > Build a resume for a senior data engineer with 8 years in healthcare
   > data — Python, dbt, Snowflake, three featured projects, UC Berkeley CS.
4. Fill the question form when it appears (Turn-1 discovery — surface, audience, tone, brand context, scale)
5. Watch the artifact stream into the sandboxed iframe
6. **Save the project**, click **New Project**, repeat with a different DS:
   - `linear-app` (clean modern)
   - `vercel` (minimalist)
   - `notion` (utility / warm)
   - `monocle-editorial` (if available — print magazine)
   - `claude` (anthropic palette)
   - `warm-editorial` (terracotta + GT Sectra, OD starter)
7. Compare the saved projects side-by-side in OD's project list

**Each variant is a fresh generation** — ~30-60s and a few cents of token
spend per variant.

### Stop

```bash
pkill -f 'pnpm dev:all'
# or use the background task ID printed when starting
```

To clean state entirely:

```bash
pkill -f 'pnpm dev:all'
rm -rf ~/Documents/code/open-design/.od
```

---

## Relationship to `~/.claude/skills/kami/`

**Untouched.** The standalone kami skill remains the source of truth:

| Asset | Source of truth | Used by OD how |
|---|---|---|
| HTML templates (resume-en.html, one-pager-en.html, …) | `~/.claude/skills/kami/assets/templates/*.html` | OD's `example.html` files **symlink into** these |
| Design tokens (colors, typography, spacing) | `~/.claude/skills/kami/references/design.md` | OD's `design-systems/kami/DESIGN.md` is a **port**, not a symlink — they could drift if either is edited. Re-port if kami's design.md changes substantively. |
| Diagram primitives | `~/.claude/skills/kami/assets/diagrams/*.html` | Not symlinked into OD; agent can reference them via absolute path when running inside OD (filesystem access is real) |
| Build pipeline (WeasyPrint PDF) | `~/.claude/skills/kami/scripts/build.py` | Not used by OD — OD's PDF export uses browser print. For high-quality PDF, run kami's build.py against the OD-generated HTML. |

### Pipelines that depend on standalone kami (preserved)

- **`resume-tailor`** — produces "kami-styled HTML/PDF" for tailored job applications. Hits `~/.claude/skills/kami/` directly. Unchanged.
- **`daily-apply`** — orchestrates `/jobsearch` + `/resume-tailor`. Hits resume-tailor → kami chain. Unchanged.

The OD port is **additive** — it gives you a comparison/exploration UI on
top of OD's web app, without breaking the daily-application workflow.

---

## When to use which

| Situation | Use |
|---|---|
| "Make me a resume right now" (any chat) | Standalone kami via Claude Code triggers |
| "Tailor a resume for this job posting" | `resume-tailor` (uses standalone kami) |
| "Run today's job applications" | `daily-apply` (uses resume-tailor → kami) |
| "What would my resume look like in 5 different aesthetics?" | OD web app — `resume × {kami, linear-app, vercel, notion, …}` |
| "Build a one-pager / portfolio / white paper / changelog" | Either path — OD if you want DS variety, standalone kami if you want the parchment look fast |
| Slides / decks | OD with `simple-deck × kami` or `guizang-ppt × kami` |
| Equity report with comps table + candlestick | OD `equity-report × kami` (or any other DS for variants) |

---

## Pushing to GitHub (when ready)

This checkout is currently a vanilla clone of `nexu-io/open-design` with
the kami port committed locally **only if** you've run `git commit`. Right
now it's an uncommitted working tree.

To prepare for sharing:

```bash
cd ~/Documents/code/open-design
git checkout -b kami-port
git add design-systems/kami skills/{resume,one-pager,long-doc,letter,portfolio,equity-report,changelog} KAMI-PORT.md
git commit -m "Add kami design system + 7 typesetting skills (resume, one-pager, long-doc, letter, portfolio, equity-report, changelog)"
```

Then either:
- Fork `nexu-io/open-design` on GitHub, push the branch, keep as a personal fork
- Open a PR upstream — note that `example.html` symlinks into the user's
  `~/.claude/skills/kami/`, which won't resolve for upstream contributors.
  For an upstream PR, replace symlinks with **copies** of the HTML files
  and add a CONTRIBUTING note about kami's MIT LICENSE attribution (the
  templates originate from `tw93/kami`).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Vite says "port 5173 busy" and bumps to 5174 | Another dev server is running | Use whichever port Vite prints. Or `pkill` the offender. |
| Daemon says "no agent on PATH" | `claude` not on PATH for the daemon's environment | `which claude` should return a path; if not, add to `~/.bashrc` and restart |
| OD picker doesn't show `kami` design system or new skills | Daemon was started before files were added | Restart `pnpm dev:all` to re-scan |
| `example.html` shows a broken-link icon in the picker | Symlink target missing — `~/.claude/skills/kami/` was deleted or moved | Verify `~/.claude/skills/kami/assets/templates/*.html` exists; recreate symlinks if needed |
| Generation produces parchment background even though I picked Linear DS | The agent didn't read DESIGN.md | Re-run with explicit prompt: "use the active design system's tokens — do not default to kami's parchment" |
| Print produces white edges instead of background color | Browser dropped `@page { background: ... }` | Enable "Background graphics" in the print dialog |

---

## Future work

- [ ] Add `kami-deck` skill — port the slide-specific recipe (1920×1080, /2 tracking, Display 64px not H1 30px, eyebrow→rule→H1 ≥ 36px) into a dedicated SKILL.md so it's pickable independently of `simple-deck`/`guizang-ppt`
- [ ] Add a `references/checklist.md` to each skill with P0/P1/P2 gates (kami's anti-AI-slop checklist style)
- [ ] CN/JA template variants — currently only `*-en.html` is symlinked. Add `example.zh.html` / `example.ja.html` if OD picker supports per-language previews
- [ ] Integrate kami's `references/diagrams.md` selection guide into `long-doc`, `portfolio`, `equity-report` SKILL.md so the agent picks the right primitive automatically
- [ ] WeasyPrint PDF export path — wire kami's `scripts/build.py` into OD's export pipeline as a "high-fidelity PDF" option (currently PDF is browser-print only)
- [ ] Fork on GitHub + push the branch
