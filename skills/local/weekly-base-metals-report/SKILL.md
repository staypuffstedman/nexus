---
name: "weekly-base-metals-report"
description: "Weekly LME base metals PDF — prices, spreads, curves, OI, positioning, arb, macro news for all 6 metals. Strictly factual, no trading views."
slug: "weekly-base-metals-report"
license: "Private"
metadata:
  paperclip:
    slug: "weekly-base-metals-report"
    skillKey: "local/29bd0e3b41/weekly-base-metals-report"
  paperclipSkillKey: "local/29bd0e3b41/weekly-base-metals-report"
  skillKey: "local/29bd0e3b41/weekly-base-metals-report"
key: "local/29bd0e3b41/weekly-base-metals-report"
---

# Weekly LME Base Metals Report

Sunday evening report covering the LME base metals complex (LP, LA, LX, LN, LT, LL). Designed to be sent Monday morning. Runs Sunday so MiFID positioning (published Friday evening) is fully current.

## ⚠️ EDITORIAL POLICY — STRICTLY FACTUAL

**Never** include trading recommendations, directional views, or positioning suggestions. No "we expect", "likely to rally/fall", or language implying what the reader should do. Standard market terminology is fine (long liquidation, short covering, backwardation tightening, arb open/closed). **Describe what happened, never prescribe what to do.**

---

## Process

### Step 0 — Data Freshness

Run `get_data_freshness()`. Verify `lme_prompt_prices`, `lme_spread_prices`, `import_arb_values`, `aggregate_open_interest`, and `cftc_cot` have data from the most recent trading day. If any table is stale >2 days, flag in report.

### Step 1 — Query All Data

Load `references/data-schema.md` for MCP tool and view documentation.
Load `references/sql-queries.md` and execute all queries (1A–1K) before writing anything.

Queries cover: metal snapshots (all 6), OHLCV prices, prior Friday close, cash-3M spreads, forward curves, SHFE arb, aggregate OI, contract OI, banding, MiFID positioning, inventory.

### Step 2 — Web Search & External Intelligence

Load `references/web-search-plan.md` — run at least 4 macro/metals news searches.
Load `references/smm-guide.md` — run at least 6 SMM searches (one per metal).

If Chrome MCP is available:
Load `references/mic-guide.md` — gather MIC Weekly Roundup, COTR, arb reports, live feed.
Also navigate SMM per-metal pages via Chrome for richer article extraction.

### Step 3 — Identify Notable Data Movements

Load `references/spread-conventions.md` for sign rules and OI interpretation.

Analyse the data and rank the top 3–5 movements by magnitude across:
- Price action (biggest WoW %, large single-day moves)
- Spreads & curve (shape changes, compression, divergence across metals)
- SHFE arb (sign flips, copper near zero, >20% WoW moves)
- OI (long liquidation, short covering, fresh positioning signals)
- MiFID positioning (>10% funds net change, net position flips)
- Banding (20%+ band populated)

### Step 4 — Select Charts

Load `references/chart-menu.md`. Choose 3–5 charts that illustrate the top data movements from Step 3. Never include a chart just because it's available.

### Step 5 — Build the PDF

Load `references/pdf-template.md` for ReportLab/matplotlib code patterns and page structure.
Load `references/report-sections.md` for the full 16-section layout specification.

Pipeline:
1. Generate each selected chart as matplotlib PNG → temp file
2. Assemble PDF with ReportLab Platypus, embedding charts as `Image()` objects
3. Save to `C:\Research\Weekly Reports\Weekly_Base_Metals_Report_[DDMMMYYYY].pdf`
4. Clean up temp PNGs

### Step 6 — Email Distribution

Load `references/email-template.md`. Create Gmail draft with HTML summary body. Notify user to attach PDF and send.

---

## Checklist

- [ ] `get_data_freshness()` — all key tables current
- [ ] All data queries (1A–1K) run before writing
- [ ] Top 3–5 notable movements identified and ranked
- [ ] 3–5 charts selected by data significance
- [ ] Chart captions: specific numbers, no interpretation
- [ ] **Editorial check: zero trading views anywhere**
- [ ] Weekend macro/news: 4–8 bullets from post-Friday sources
- [ ] Key metrics strip on page 1
- [ ] All 6 metals: daily OHLCV + volume, WoW %
- [ ] SHFE arb: arb_value_usd + arb_pct all 6 metals Mon–Fri
- [ ] Forward curve: shape described M2+ per metal, cross-checked against spread signs
- [ ] Aggregate + contract OI (M2–M6)
- [ ] MiFID funds net + WoW change (LP, LA, LX, LN, LL)
- [ ] Banding: dominant position flags
- [ ] Web searches: metals wrap, macro, COT (≥4)
- [ ] SMM searches: one per metal (≥6)
- [ ] MIC data (if Chrome available): attributed, paraphrased
- [ ] SMM data: attributed, paraphrased
- [ ] Events calendar for coming week
- [ ] File saved with Sunday date
- [ ] Gmail draft created, user notified to attach + send
