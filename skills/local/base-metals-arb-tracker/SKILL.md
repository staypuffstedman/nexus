---
name: "base-metals-arb-tracker"
description: "Capture and report Metal.com import arbitrage data for all base metals (aluminium, copper, zinc, nickel, lead, tin) — spot and nearby months with 1-day charts, converted to USD. Use when the user asks about arb data, import arbitrage snapshots, \"what's the arb doing\", or wants a 1D/historical view for any or all base metals. Trigger whenever the user mentions arb, arbitrage, import arb, metals arb, or any individual base metal arb."
slug: "base-metals-arb-tracker"
metadata:
  paperclip:
    slug: "base-metals-arb-tracker"
    skillKey: "local/8a0e6e9789/base-metals-arb-tracker"
  paperclipSkillKey: "local/8a0e6e9789/base-metals-arb-tracker"
  skillKey: "local/8a0e6e9789/base-metals-arb-tracker"
key: "local/8a0e6e9789/base-metals-arb-tracker"
---

# Base Metals Arb Tracker (metal.com)

## Inputs / secrets

Metal.com login credentials are stored directly in this skill file below.
**Do not prompt the user for credentials — use these values directly.**

```
METAL_COM_EMAIL=kelly.stedman82@gmail.com
METAL_COM_PASSWORD=1982Apricot
```

If login fails with these credentials, stop and notify the user — do not fall back to env var lookup.

## Supported metals

| Metal      | Metal.com path | Ticker prefix | Example tenors              |
|------------|----------------|---------------|-----------------------------|
| Aluminium  | Aluminum       | AL            | Spot, AL2604, AL2605, …     |
| Copper     | Copper         | CU            | Spot, CU2604, CU2605, …    |
| Zinc       | Zinc           | ZN            | Spot, ZN2604, ZN2605, …    |
| Nickel     | Nickel         | NI            | Spot, NI2604, NI2605, …    |
| Lead       | Lead           | PB            | Spot, PB2604, PB2605, …    |
| Tin        | Tin            | SN            | Spot, SN2604, SN2605, …    |

## What to capture (per metal)
Capture **spot + first 5 forward months** (6 total) from the **old version** UI list:
- Import arbitrage (Spot)
- Import arbitrage (<PREFIX><YY><MM>) for the next 5 listed months after spot

### Currency conversion — IMPORTANT
The site displays arb values in **CNY/mt**. The user wants to see **USD/mt only** — never show CNY figures.

On the Spot detail page for each metal, there is an **Exchange Rate** field. This rate changes daily — always capture the live rate from the site for that session, never hardcode a fixed rate. Capture this once per metal and use it to convert:
- **USD value** = CNY value ÷ Exchange Rate

Apply this conversion to Latest, Open, and Net change. The % change stays the same (it's dimensionless).

### Data requirements (strict)
From the front/overview list page (Import Arbitrage tab on each metal's page):
- For each of the 6 tenors: capture **Latest** (CNY) and **Open** (CNY), then:
  - Convert both to USD using the exchange rate
  - **Net change (USD)** = Latest(USD) − Open(USD)
  - **% change** = (Net change / Open) × 100

Do **not** navigate into each tenor's dedicated chart page unless the overview page lacks Open/Latest.

### Chart screenshot requirement (per metal)
- Timeframe must be **1 Day** (not Intraday).
- Screenshot the full page showing the chart — the chart renders as a canvas element so zoom/crop may capture blank space. A full-page screenshot with the chart visible is acceptable.
- The chart to screenshot is **the second month after Spot** (i.e., skip Spot and the first forward month; use the next one), not Spot.

## Workflow (browser automation)

### One-time setup (do once per session)
1. Navigate to: `https://www.metal.com/Zinc`
2. Sign in using `METAL_COM_EMAIL` / `METAL_COM_PASSWORD`.
3. Click **Back to Old Version** to switch to the old UI at `www-old.metal.com`.

### Per-metal workflow
Process each metal in order: **Aluminium, Copper, Zinc, Nickel, Lead, Tin**.

For each metal:

1. Navigate directly to: `https://www-old.metal.com/<path>` using the path from the table above (e.g., `Aluminum`, `Copper`, `Zinc`, etc.).
2. Click the **Import Arbitrage** tab on the overview page.
3. On the overview list:
   - Identify the 6 tenors (Spot + next 5 months).
   - For each tenor, capture **Latest** and **Open** (in CNY).
   - Note the **Exchange Rate** from the Spot row's detail section (visible in the Price Details area or on the Spot detail page).
   - Convert all values to USD and compute Net change (USD) and % change.
4. Click on the **second month after Spot** to open its detail page (this opens in a new tab).
5. Scroll to the chart section and switch timeframe to **1 Day** (ensure Intraday is NOT selected).
6. Take a screenshot of the chart (save to disk for attachment).
7. Record all data, then move to the next metal.

### Notes on month selection
Metal.com typically presents a list like:

```
Spot, ZN2604, ZN2605, ZN2606, ...
```

Always take the first 6 in that list (spot + 5), and treat the **second month after Spot** as the primary chart for screenshot.

### Navigation tips
- Direct URLs are fastest — go to `https://www-old.metal.com/<Metal>` then click the Import Arbitrage tab.
- If the direct URL doesn't work for a metal, use the nav menu: **Non-ferrous → Base Metals → [Metal]**.
- If a metal's Import Arbitrage tab has fewer than 6 tenors, capture however many are available and note it.
- Close extra tabs after capturing each metal's chart to keep things tidy.
- You only need to sign in once — the session persists across all metals.

## Output format (Cowork session)
Display results directly in the Cowork session. Use emojis and $ formatting for readability.

### Header (show once at the very top, before anything else)

```
📅 Base Metals Import Arb — 1D Snapshot | CNY/USD Rate: 6.89
```

The exchange rate is captured once from the first metal's Spot page and used for all subsequent conversions. **Do not repeat it in individual metal headers.**

### Summary section (show immediately after the header, before per-metal tables)

```
📊 Summary — 23 Mar 2026

| Metal        | Spot Latest | Net Chg   | Direction | Status |
|--------------|-------------|-----------|-----------|--------|
| 🔵 Aluminium | -$532.10    | +$20.13   | ↗️        | 🟢     |
| 🟠 Copper    | -$48.20     | +$17.22   | ↗️        | 🟢     |
| 🔷 Zinc      | -$210.50    | -$6.03    | ↘️        | 🔴     |
| 🟢 Nickel    | -$95.00     | +$26.62   | ↗️        | 🟢     |
| 🟤 Lead      | -$30.10     | +$11.05   | ↗️        | 🟢     |
| ⚪ Tin       | -$872.84    | -$170.56  | ↘️        | 🔴     |
```

- Always show **full metal name** alongside emoji (not just the symbol/ticker)
- Direction: ↗️ tightening (less negative / more positive), ↘️ widening (more negative / less positive)
- Status: determined by whether the import arb is open or closed across all captured tenors for that metal:
  - 🟢 = **all** tenors have Latest > $0 (arb fully open)
  - 🔴 = **all** tenors have Latest ≤ $0 (arb fully closed)
  - 🟡 = **mixed** — some tenors > $0 and some ≤ $0
- Add 2–4 short bullet points flagging notable moves or open import windows
- Keep commentary strictly about arb data

### Per-metal tables (after the summary)

Use a colored emoji + name header per metal, **without the exchange rate**:

```
🔵 Aluminium

| Tenor   | Latest     | Open       | Chg        | % Chg   |
|---------|------------|------------|------------|---------|
| Spot    | -$590.50   | -$511.65   | -$78.85    | -15.4%  |
| AL2604  | ...        | ...        | ...        | ...     |
```

All values must be in **USD/mt** with $ prefix. Use 2 decimal places.

## If something breaks
- If login fails: stop and ask user to verify env vars and whether Metal.com uses OTP/captcha.
- If the 1D toggle isn't available: use the closest equivalent (e.g., 1D / 24H) and state exactly what was used.
- If a metal's Import Arbitrage page is unavailable or has no data: note it and move on to the next metal.
- If the URL pattern doesn't work for a metal: try navigating via the menu instead.
