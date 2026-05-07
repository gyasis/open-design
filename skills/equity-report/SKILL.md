---
name: equity-report
description: |
  A single-stock equity research / investment memo — cover, thesis,
  valuation, comps table, financial summary, candlestick chart, risk
  factors. Designed for buy-side / sell-side equity reports and
  investment memos. Use when the brief mentions "equity report", "stock
  analysis", "投资备忘录", "估值分析", "investment memo", or "股票分析".
triggers:
  - "equity report"
  - "stock analysis"
  - "investment memo"
  - "research note"
  - "估值分析"
  - "投资备忘录"
  - "个股研报"
  - "股票分析"
od:
  mode: prototype
  platform: desktop
  scenario: finance
  preview:
    type: html
    entry: index.html
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  example_prompt: "Write an equity report on TLRY — thesis, $5 price target, financial summary table, comps vs CGC and ACB, candlestick chart, three risks."
---

# Equity-Report Skill

Produce a single-page or short-form equity research / investment memo.

Ported from the kami skill. The equity-report form is the most data-dense
in the kami library — `kami-table.financial.striped` for comps, ink-blue
metric tiles for thesis numbers, candlestick chart embedded as inline
SVG.

## Workflow

1. Read DESIGN.md.
2. Extract ticker, recommendation (Buy / Hold / Sell), target price, time horizon from brief.
3. Layout (vertical):
   - **Header strip**: ticker + company, recommendation pill, current price, target, upside %.
   - **Thesis paragraph** (3-5 lines): the one-liner reason this is interesting.
   - **Key metrics tile row**: P/E, EV/EBITDA, FCF yield, growth — ink-blue values, tabular-nums.
   - **Financial summary table** (kami-table.financial.striped): revenue / EBITDA / FCF / margin / ROIC across 3-5 fiscal years, with `.total` row.
   - **Comps table** (kami-table.financial): peers across the same metrics.
   - **Candlestick chart** (kami diagrams primitive): 12-24 months of OHLC.
   - **Risk factors** (3-5 bullets, en-dash list).
   - **Disclaimer footer** in stone color.
4. Margins per kami DESIGN.md (long-doc bracket): 20mm top, 22mm sides, 22mm bottom.
5. Honest numbers only — never invent metrics. If unverified, mark with `*` and a footnote.
6. `font-variant-numeric: tabular-nums` on every metric column.

## Output contract

```
<artifact identifier="equity-report-name" type="text/html" title="Equity Report — {Ticker}">
<!doctype html>...</artifact>
```

Example: `example.html` → symlinked from `~/.claude/skills/kami/assets/templates/equity-report-en.html`.
