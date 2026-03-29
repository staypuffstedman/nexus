---
name: "lme-off-warrant-report"
description: ">"
slug: "lme-off-warrant-report"
metadata:
  paperclip:
    slug: "lme-off-warrant-report"
    skillKey: "local/9ca0eb1972/lme-off-warrant-report"
  paperclipSkillKey: "local/9ca0eb1972/lme-off-warrant-report"
  skillKey: "local/9ca0eb1972/lme-off-warrant-report"
key: "local/9ca0eb1972/lme-off-warrant-report"
---

# LME Daily Off-Warrant Stock Report (T+3)

## Purpose

Download, parse, and summarise the daily T+3 Off-Warrant Stock Report (OWSR)
published on lme.com. Persist data to the commods-db PostgreSQL database and
surface only *meaningful* stock moves so the user isn't spammed with noise.

## Why the workflow is in-browser

Four approaches fail in this environment — understanding why prevents wasted
time on dead ends:

1. **Reading the page for download links** — The daily report listing is
   rendered by a Vue.js `search-reports` component with `inline-template`.
   This component frequently fails to initialize because its JS chunk doesn't
   load reliably. The page shows raw template placeholders (`{{facet}}`,
   `{{ n }}`). Always call the listing API directly instead of scraping the
   page.
2. **`curl` / `wget` / `web_fetch`** — lme.com sits behind Cloudflare and
   returns 403 to non-browser requests. Never attempt these.
3. **Clicking the download link in Chrome** — the `.xlsx` lands in the *host
   machine's* Downloads folder, which the container filesystem cannot see.
4. **Returning base64 from `javascript_tool`** — the environment blocks large
   base64 payloads coming back from in-page JS to the chat context.

The proven method is to fetch and parse the XLSX entirely inside the browser
tab using SheetJS, then extract only the numbers as a small JSON string via
`javascript_tool`. That JSON is small enough to come back cleanly.

## Source

Reports are listed at:

```
https://www.lme.com/market-data/reports-and-data/warehouse-and-stocks-reports/off-warrant-stock-reporting
```

Each report has a download link of the form:
```
https://www.lme.com/Lme-api/ReportsListingSearchApi/Download?id=<uuid>
```

## XLSX column layout

The downloaded file (`Daily_OWSR_YYYYMMDD.xlsx`) has one sheet called
"OWSR Reconciled Inventory" with this wide layout:

| Index | Header | Content |
|-------|--------|---------|
| 0 | REGION | Geographic region |
| 1 | COUNTRY/REGION | Country |
| 2 | DELIVERY POINT | Warehouse city/port |
| 3 | AA | Aluminium Alloy (tonnes) |
| 4 | AL | Primary Aluminium (tonnes) |
| 5 | CU | Copper (tonnes) |
| 6 | NA | NASAAC (tonnes) |
| 7 | NI | Nickel (tonnes) |
| 8 | PB | Lead (tonnes) |
| 9 | SN | Tin (tonnes) |
| 10 | ZN | Zinc (tonnes) |
| 11 | CO | Cobalt (tonnes) |
| 12 | TOTAL | Row total |

The `GLOBAL TOTAL` row has that text in column 0 (index 0), with columns 1
and 2 empty. Empty cells should be treated as 0.

### Metals to track

| Metal | Index | Primary? |
|-------|-------|----------|
| Primary Aluminium (AL) | 4 | Yes |
| Copper (CU) | 5 | Yes |
| Zinc (ZN) | 10 | Yes |
| Nickel (NI) | 7 | Yes |
| Lead (PB) | 8 | Yes |
| Tin (SN) | 9 | Yes |
| Aluminium Alloy (AA) | 3 | Secondary |
| NASAAC (NA) | 6 | Secondary |
| Cobalt (CO) | 11 | Secondary |

Alerts focus on the 6 primary metals. Secondary metals are archived but don't
trigger alerts unless the user specifically asks.

## Workflow

The workflow targets approximately **4 tool calls** total to minimise
round-trips:

1. Navigate to LME page
2. Get report listing via API + check DB for duplicates
3. Inject SheetJS + fetch/parse XLSX + extract totals (combined)
4. Upsert to DB + query previous day + compute alerts + display results

### Step 1 — Navigate to the LME off-warrant page

1. Open a Chrome tab and navigate to:
   ```
   https://www.lme.com/market-data/reports-and-data/warehouse-and-stocks-reports/off-warrant-stock-reporting
   ```
2. Wait for the page to load. Dismiss any cookie/consent banners (decline
   cookies for privacy).

After navigating to the page, do NOT waste time trying to find download links
via `read_page`. Proceed directly to Step 2 to call the API. The only reason to
navigate to the page first is so that in-browser `fetch()` calls to the LME API
work (same-origin context).

### Step 2 — Get the report listing via the API and check for duplicates

Do NOT rely on `read_page` to find download links — the Vue component that
renders them frequently fails to load. Instead, call the listing API directly
using `javascript_tool`:

```javascript
(async () => {
  const r = await fetch('/Lme-api/ReportsListingSearchApi/Get?SearchConfigId=0626424c-ad1d-4f52-b24c-05b6f136226f');
  const data = await r.json();
  return JSON.stringify(data);
})()
```

The critical parameter is `SearchConfigId` (not `id`, not `ApiConfig`). The
response returns:

```json
{
  "DateFacets": ["Last 7 days", "Current month"],
  "Results": [
    {
      "ItemId": "0e3b9ea7-...",
      "Name": "Daily_OWSR 17 Mar 2026",
      "FileExtension": "xlsx",
      "FileSize": "0MB"
    }
  ]
}
```

The `ItemId` from each result is the UUID used in the download URL:

```
/Lme-api/ReportsListingSearchApi/Download?id=<ItemId>
```

Extract the report date from the `Name` field (e.g., "Daily_OWSR 17 Mar 2026"
→ 2026-03-17).

**Check for duplicates in the database** using the `commods-db:query` MCP tool:

```sql
SELECT report_date FROM lme_off_warrant_stocks WHERE report_date = 'YYYY-MM-DD'
```

If a row exists, tell the user this date has already been processed and stop
(unless they ask to re-process).

### Step 3 — Inject SheetJS and parse the XLSX in one call

Combine the SheetJS injection and XLSX parsing into a single `javascript_tool`
call to save a round-trip. **Bare `await` at top level throws a SyntaxError**
— always wrap in `(async () => { ... })()`.

```javascript
(async () => {
  try {
    // Inject SheetJS (skip if already loaded)
    await new Promise((resolve, reject) => {
      if (typeof XLSX !== 'undefined') { resolve(); return; }
      const script = document.createElement('script');
      script.src = 'https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js';
      script.onload = resolve;
      script.onerror = () => reject(new Error('Failed to load SheetJS'));
      document.head.appendChild(script);
    });

    // Fetch and parse the XLSX
    const response = await fetch('/Lme-api/ReportsListingSearchApi/Download?id=<UUID>');
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const blob = await response.blob();
    const arrayBuffer = await blob.arrayBuffer();
    const data = new Uint8Array(arrayBuffer);
    const workbook = XLSX.read(data, { type: 'array', defval: 0 });
    const sheetName = workbook.SheetNames[0];
    const rows = XLSX.utils.sheet_to_json(workbook.Sheets[sheetName], {
      header: 1,
      defval: 0
    });

    // Find the GLOBAL TOTAL row and extract totals
    const globalRow = rows.find(r =>
      String(r[0] || '').toUpperCase().includes('GLOBAL TOTAL')
    );
    if (!globalRow) {
      // Dump first and last 3 rows for debugging
      const debug = { first3: rows.slice(0, 3), last3: rows.slice(-3) };
      return 'ERROR: Could not find GLOBAL TOTAL row. Debug: ' + JSON.stringify(debug);
    }

    const result = {
      AA: globalRow[3] || 0,
      AL: globalRow[4] || 0,
      CU: globalRow[5] || 0,
      NA: globalRow[6] || 0,
      NI: globalRow[7] || 0,
      PB: globalRow[8] || 0,
      SN: globalRow[9] || 0,
      ZN: globalRow[10] || 0,
      CO: globalRow[11] || 0,
      TOTAL: globalRow[12] || 0
    };

    return JSON.stringify(result);
  } catch (e) {
    return `ERROR: ${e.message}`;
  }
})()
```

Key points:
- SheetJS is loaded via a Promise wrapper so parsing only starts after the
  library is available. If already loaded (e.g. re-run), it skips injection.
- `defval: 0` ensures empty cells become 0 instead of undefined.
- `header: 1` returns an array-of-arrays (positional access by column index).
- The GLOBAL TOTAL extraction happens in the same call, returning a small
  JSON string (~200 bytes) which comes back to the chat context cleanly.

### Step 4 — Persist to database and compute alerts

With the parsed totals JSON from Step 3, do three things in sequence:

#### 4a — Upsert to database

Call the `commods-db:upsert_off_warrant` MCP tool with the parsed totals:

```
upsert_off_warrant(
  report_date = "YYYY-MM-DD",
  al = <int>,
  cu = <int>,
  zn = <int>,
  ni = <int>,
  pb = <int>,
  sn = <int>,
  aa = <int>,
  na = <int>,
  co = <int>,
  total = <int>
)
```

This inserts a new row or updates an existing one (safe to re-run for the
same date).

#### 4b — Query previous day for comparison

Use `commods-db:query` to get the most recent prior row:

```sql
SELECT * FROM lme_off_warrant_stocks
WHERE report_date < 'YYYY-MM-DD'
ORDER BY report_date DESC
LIMIT 1
```

Substitute the current report date. If no rows are returned, this is the
first run — note that d/d changes will be available from the next run.

#### 4c — Compute alerts and display results

Compare today's totals against the previous row for the 6 primary metals
(AL, CU, ZN, NI, PB, SN). Flag any metal where the absolute change ≥ 5,000t.

Metal display names:
- AL = Aluminium, CU = Copper, ZN = Zinc, NI = Nickel, PB = Lead, SN = Tin
- AA = Aluminium Alloy, NA = NASAAC, CO = Cobalt (secondary — don't alert)

### Step 5 — Display results in chat

Present a concise summary. Only highlight metals with meaningful moves.

**If there are alerts (≥5,000t moves):**

```
📦 LME Off-Warrant Stock Report — 2026-03-17 (T+3)

🔴 AL (Aluminium) +8,200t → 104,654t (was 96,454t) ↑8.5%
🔴 NI (Nickel) −6,100t → 107,931t (was 114,031t) ↓5.3%

Other metals: no significant moves (< 5,000t d/d change)

📊 Global total: 567,733t
```

Use 🔴 for moves that breach the threshold. Show both absolute change and
resulting level.

**If there are no alerts:**

```
📦 LME Off-Warrant Stock Report — 2026-03-17 (T+3)

✅ No significant moves today (all metals < 5,000t d/d change)

📊 Global total: 567,733t
```

Always show the global total. If the user wants more detail, offer to show the
regional breakdown.

**Confirm data persistence:** Mention that data has been saved to the
commods-db database, with the report date.

## Error handling

- **Chrome can't reach LME**: Report the error, suggest trying manually.
- **No new report available**: Tell the user the latest available report date
  and confirm nothing new has been published.
- **SheetJS fails to load**: The combined Step 3 will report the error. If the
  CDN is unreachable, report the issue — there's no workaround without SheetJS.
- **Fetch returns non-200**: Report the HTTP status. The download UUID may
  have expired — try getting a fresh one from the page.
- **GLOBAL TOTAL row not found**: Step 3 dumps the first and last 3 rows of
  the parsed data to chat so the user can see the structure and help identify
  what changed.
- **No previous day for comparison**: On first run there's nothing to compare
  against. Parse, upsert to DB, and note that d/d changes will be available
  from the next run.
- **Database upsert fails**: Still display parsed results in chat. Note the
  database write issue — common cause is the commods-db MCP server being
  disconnected (check Claude.ai settings → Connected Apps).

## Persistence

Data is stored in the `lme_off_warrant_stocks` table in the commods-db
PostgreSQL database. One row per report date with columns: `report_date`, `al`,
`cu`, `zn`, `ni`, `pb`, `sn`, `aa`, `na`, `co`, `total`. The
`upsert_off_warrant` MCP tool handles insert-or-update semantics so re-running
for the same date is safe. Historical data can be queried with:

```sql
SELECT * FROM lme_off_warrant_stocks ORDER BY report_date
```

## Notes

- Reports are T+3 — the report published today covers data from ~3 business
  days ago. Always use the *report date* (from the listing), not today's date.
- The page may use pagination. If looking for older reports, paginate or
  change the date filter.
- If the user asks to backfill historical data, process multiple reports in
  chronological order, parsing each via the in-browser method and upserting to
  the database sequentially.
- The alert threshold of 5,000t is hardcoded. If the user wants to adjust it,
  mention it can be changed.
- The bundled `scripts/parse_off_warrant.py` is retained as a reference for
  the data model and alert logic, but it is **not used** in the normal
  workflow because the XLSX never lands on the container filesystem.
