# Kami · 紙

> Category: Editorial / Print
> Warm parchment canvas, ink-blue accent, serif-led hierarchy. A constraint
> system for print-grade documents — resumes, one-pagers, white papers,
> portfolios, letters, decks. Ported from the standalone `kami` skill
> (`~/.claude/skills/kami/`) — original at `references/design.md`.

## Visual Theme & Atmosphere
Print-paper, never screen-paper. Warm cream background that feels like a printed page; restrained ink-blue as the only chromatic voice; serif carries every level of hierarchy. The mood is unhurried and editorial — like a New Yorker column, a Monocle spread, or an FT Weekend feature. Every gray has a yellow-brown undertone; cool blue-grays are forbidden. Authority comes from typography and whitespace, not chrome.

**Compresses to one sentence:** warm parchment canvas, ink-blue accent, serif carries hierarchy, avoid cool grays and hard shadows.

## Color Palette & Roles
- **Page background:** `#f5f4ed` (parchment) — never pure white
- **Lifted surface:** `#faf9f5` (ivory) — cards, callouts, code blocks
- **Interactive surface:** `#e8e6dc` (warm-sand) — secondary buttons
- **Accent (only chromatic):** `#1B365D` (ink-blue) — CTAs, section bars, links, key numbers; ≤ 5% of surface area
- **Accent variant:** `#2D5A8A` (ink-light) — links on dark surfaces only
- **Primary text:** `#141413` (near-black, warm olive undertone)
- **Secondary text:** `#3d3d3a` (dark-warm) — table headers, secondary copy
- **Subtext:** `#504e49` (olive) — captions, descriptions
- **Tertiary:** `#6b6a64` (stone) — dates, metadata, eyebrows
- **Border primary:** `#e8e6dc` — section dividers, table headers
- **Border soft:** `#e5e3d8` — row separators, subtle dividers
- **Dark theme page:** `#141413` (deep-dark) — slight olive undertone, never pure black
- **Dark theme container:** `#30302e` (dark-surface) — warm charcoal

**Forbidden:** `#ffffff`, `#000000`, `#f3f4f6`, `#f8f9fa`, any cool blue-gray (R<G<B), any second chromatic color. The mnemonic: in `rgb()`, warm gray is R ≈ G > B with a yellow-brown bias.

**Tag backgrounds must be solid hex, never `rgba()`** — WeasyPrint compositing produces a visible double rectangle. Pre-computed solids for ink-blue over parchment: `#EEF2F7` (lightest), `#E4ECF5` (default), `#D6E1EE` (stronger).

## Typography Rules
**One serif per page, sans only for UI elements.** `--sans` always equals `--serif` on English/Japanese pages.

- **English serif:** `Charter, Georgia, Palatino, "Times New Roman", serif`
- **Chinese serif:** `"TsangerJinKai02", "Source Han Serif SC", "Noto Serif CJK SC", "Songti SC", "STSong", Georgia, serif`
- **Japanese serif:** `"YuMincho", "Yu Mincho", "Hiragino Mincho ProN", "Noto Serif CJK JP", "Source Han Serif JP", "TsangerJinKai02", Georgia, serif`
- **Mono (with CJK fallback for comments / labels):** `"JetBrains Mono", "SF Mono", "Fira Code", Consolas, Monaco, "TsangerJinKai02", "Source Han Serif SC", monospace`

**Print scale (pt for A4, web ≈ pt × 1.33):**

| Role | Size | Weight | Line-height |
|---|---|---|---|
| Display (cover, hero) | 36pt | 500 | 1.10 |
| H1 Section | 22pt | 500 | 1.20 |
| H2 | 16pt | 500 | 1.25 |
| H3 | 13pt | 500 | 1.30 |
| Body Lead | 11pt | 400 | 1.55 |
| Body Reading | 10pt | 400 | 1.55 |
| Body Dense (resume) | 9.2pt | 400 | 1.42 |
| Caption | 9pt | 400 | 1.45 |
| Label | 9pt | 600 | 1.35 |

**Weights locked at 400 / 500 / 600 only.** No 700, no 900, no 100. Serif headings use 500 (real W05 file, not synthetic bold). `strong { font-weight: 500 }` in long-doc templates prevents synthetic-bold pile-on.

**Letter-spacing:**
- English body: `0`
- Chinese / Japanese body (TsangerJinKai02): `0.1–0.2pt`
- Chinese lede (14–22pt) with TsangerJinKai02: `0.03–0.06em`
- Chinese / Japanese display (24pt+): `0.2–1pt` optical
- All-caps overlines: `+0.5–1pt` mandatory
- Slide tracking = print value × 0.5 (8px tracking falls apart on screen)

**No italic anywhere.** Forbidden: `font-style: italic` in any template, demo, or override.

## Component Stylings
- **Section title:** serif 14pt / 500, ink-blue 2.5pt left bar with 1.5pt radius, 8pt left padding, 24pt top margin, 10pt bottom margin.
- **Cards:** `background: var(--ivory)`, `0.5pt solid var(--border-cream)`, `border-radius: 8pt`, `padding: 16pt 20pt`. Featured cards add `border-radius: 16pt` + whisper shadow.
- **Buttons (primary):** ink-blue fill, ivory label, `padding: 8pt 16pt`, `border-radius: 8pt`, ring shadow `0 0 0 1pt var(--brand)`.
- **Buttons (secondary):** warm-sand fill, dark-warm label, ring shadow `0 0 0 1pt var(--border)`.
- **Tags (default):** `background: #EEF2F7`, `color: var(--brand)`, `font-size: 9pt`, `font-weight: 600`, `padding: 1pt 5pt`, `border-radius: 2pt`, `letter-spacing: 0.4pt`, uppercase. Solid hex only.
- **Lists:** `padding-left: 16pt`, `line-height: 1.55`, `li::marker { color: var(--brand) }`. Editorial variant uses `\2013` en-dash instead of bullet.
- **Quote:** `border-left: 2pt solid var(--brand)`, `padding: 4pt 0 4pt 14pt`, `color: var(--olive)`.
- **Code block:** ivory background, `0.5pt solid var(--border-cream)`, `border-radius: 6pt`, `padding: 10pt 14pt`, mono 9pt / 1.5.
- **Tables (`.kami-table`):** `border-collapse: collapse`, header row in dark-warm with 1pt brand bottom-border, body rows with 0.3pt soft border. Variants: `.compact` (8pt), `.financial` (right-align + tabular-nums), `.striped` (ivory alternating). Total row: `.total` with 1pt brand top border.
- **Metric (key numbers):** flex row, gap 24pt. Value: serif 16pt / 500, ink-blue, tabular-nums. Label: 9pt olive.
- **Section header (`.kami-section-header`):** eyebrow (sans, 12px, 1.5px tracking, 6px ink-blue dot, `align-items: center`) + 1px warm border + serif H1 38px / 500 / 1.1. Gap below rule **≥ 36px** (≥ 2× the gap above).

## Layout Principles
**Page margins (A4) — denser = smaller, more formal = larger:**

| Document | Top | Right | Bottom | Left |
|---|---|---|---|---|
| Resume (dense) | 11mm | 13mm | 11mm | 13mm |
| One-Pager | 15mm | 18mm | 15mm | 18mm |
| Long Doc | 20mm | 22mm | 22mm | 22mm |
| Letter | 25mm | 25mm | 25mm | 25mm |
| Portfolio | 12mm | 15mm | 12mm | 15mm |

**Spacing scale (4pt base):** xs 2–3pt · sm 4–5pt · md 8–10pt · lg 16–20pt · xl 24–32pt · 2xl 40–60pt · 3xl 80–120pt (between chapters).

**Slide scale:** padding-top 72–80px (print is 96–120px), `--slide-pad: 80px`. Macro sizes × 1.6 vs print pt; micro sizes (tracking, border, radius) × 0.6.

## Depth & Elevation
**No hard drop shadows. Three sources of depth, in order of preference:**

1. **Ring shadow** — buttons only. `box-shadow: 0 0 0 1pt var(--ring-warm)` default; `var(--ring-deep)` on hover. Never on cards (creates digital three-layer stacking).
2. **Whisper shadow** — card hover and featured-card lift. `box-shadow: 0 4pt 24pt rgba(0, 0, 0, 0.05)`. Singular, soft, paper-like. Never use ring shadow on cards.
3. **Section-level light/dark alternation** — long docs alternate `#f5f4ed` parchment and `#141413` deep-dark. Section-level light change is the strongest contrast available.

**Forbidden:** `box-shadow: 0 2px 8px rgba(0,0,0,0.3)` and any relative. Hard shadows feel digital, not paper.

## Do's and Don'ts
- ✅ Serif carries authority, sans carries utility, warm gray carries rhythm, ink-blue carries focus.
- ✅ Use `color: var(--brand)` to emphasize a number — never bold.
- ✅ Tags get solid hex backgrounds even on screen (forward-compat with WeasyPrint print path).
- ✅ Big block quote → 2pt brand left border + olive color.
- ✅ Highlight one card → `border: 0.5pt solid var(--brand)` or `border-left: 3pt solid var(--brand)`.
- ❌ No pure white `#fff` page backgrounds. No pure black `#000` text.
- ❌ No cool blue-grays (`#f3f4f6`, `#e5e7eb`, etc.).
- ❌ No second chromatic color. One accent, one document.
- ❌ No italic. Period.
- ❌ No bold above weight 500 on serif. No synthetic 700.
- ❌ No `rgba()` on tag backgrounds — use the solid-hex equivalents above.
- ❌ No hard drop shadows on any surface.
- ❌ No line-heights ≥ 1.6 for print body — that's web rhythm, floats on the page.
- ❌ No emoji in body copy of formal documents (resumes, letters, white papers).

## Responsive Behavior
This system is **print-first**. Web previews map pt → px at ×1.33. Slides use a separate scale (see Layout). Document templates are A4-fixed and do not reflow — they re-paginate via `break-inside: avoid` and `@page` rules. For web demos / portfolio screens, breakpoints follow standard practice but **must not change the type scale** — the scale is the system.

Print pagination contract:
```css
.card, .metric, .project-item, .quote, .code-block, figure, .callout {
  break-inside: avoid;
}
.page-break { break-before: page; }
@page {
  size: A4;
  margin: 20mm 22mm;
  background: #f5f4ed;
}
```

## Agent Prompt Guide
When generating artifacts against this design system:
- **Read the constraints, don't invent.** Color tokens and font weights are non-negotiable. If the request needs a color outside the palette, leave a `<!-- kami: out-of-palette warning -->` comment and use the closest existing token.
- **Serif is default everywhere on EN pages.** Reach for sans only for labels, eyebrows, captions, and small UI metadata. On CN pages, body copy is sans (TsangerJinKai02 body is dense), but headings remain serif.
- **One accent per document.** If you find yourself reaching for a second chromatic color, you're decorating, not designing — return to the brand mnemonic.
- **Numbers get attention via color, not bold.** `color: var(--brand)` and `font-variant-numeric: tabular-nums` together do the work.
- **Whitespace is a component.** Treat margins on the table above as load-bearing. A resume that breaks 11mm margins reads as cramped; a letter that breaks 25mm reads as sloppy.
- **Pagination first.** Wrap cards, metrics, quotes, and figures in `break-inside: avoid` blocks. A page break inside a metric tile is an error.
- **No italic, no synthetic bold, no rgba on tags, no cool grays, no pure white.** These five rules catch 90% of slop.
- **For decks at 1920×1080:** halve print letter-spacing, use Display 64px (not H1 30px) for slide titles, keep eyebrow→rule→H1 gap ≥ 36px below the rule.

When the request is "modern / clean / Linear-style," this system is the wrong answer — pick `linear-app` or `vercel`. When the request is "presentable / formal / editorial / 排版 / 一页纸 / 简历 / 白皮书," kami is the right answer.
