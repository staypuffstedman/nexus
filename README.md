# Nexus

![Org Chart](images/org-chart.png)

## What's Inside

> This is an [Agent Company](https://agentcompanies.io) package from [Paperclip](https://paperclip.ing)

| Content | Count |
|---------|-------|
| Agents | 17 |
| Projects | 2 |
| Skills | 7 |
| Tasks | 1 |

### Agents

| Agent | Role | Reports To |
|-------|------|------------|
| Aluminium Fundamental Analyst | researcher | aluminium-trader |
| Aluminium Trader | general | fund-manager |
| AppSec Engineer | Engineer | cto |
| China Commodities Analyst | researcher | fund-manager |
| ClaudeDeveloper | Engineer | cto |
| Copper Fundamental Analyst | researcher | copper-trader |
| Copper Trader | general | fund-manager |
| CTO | CTO | fund-manager |
| Fund Manager | CEO | — |
| Lead Fundamental Analyst | researcher | lead-trader |
| Lead Trader | general | fund-manager |
| Nickel Fundamental Analyst | researcher | nickel-trader |
| Nickel Trader | general | fund-manager |
| Tin Fundamental Analyst | researcher | tin-trader |
| Tin Trader | general | fund-manager |
| Zinc Fundamental Analyst | researcher | zinc-trader |
| Zinc Trader | general | fund-manager |

### Projects

- **nano** — A premium commodities market analytics platform providing comprehensive tools for:

* **Spreads & Rolls**: Calendar spreads, analogues, roll windows, liquidity metrics, OI pace
* **Speculative Positioning**: Net specs estimation, passive/aggressive flow decomposition
* **Risk Premia**: Multi-factor rankings, momentum, carry, value signals
* **Global Macro**: Growth, psychology, liquidity, and risk indices
- **Onboarding**

### Skills

| Skill | Description | Source |
|-------|-------------|--------|
| base-metals-arb-tracker | Capture and report Metal.com import arbitrage data for all base metals (aluminium, copper, zinc, nickel, lead, tin) — spot and nearby months with 1-day charts, converted to USD. Use when the user asks about arb data, import arbitrage snapshots, "what's the arb doing", or wants a 1D/historical view for any or all base metals. Trigger whenever the user mentions arb, arbitrage, import arb, metals arb, or any individual base metal arb. | catalog |
| lme-off-warrant-report | > | catalog |
| weekly-base-metals-report | Weekly LME base metals PDF — prices, spreads, curves, OI, positioning, arb, macro news for all 6 metals. Strictly factual, no trading views. | catalog |
| paperclip-create-agent | > | [github](https://github.com/paperclipai/paperclip/tree/master/skills/paperclip-create-agent) |
| paperclip-create-plugin | > | [github](https://github.com/paperclipai/paperclip/tree/master/skills/paperclip-create-plugin) |
| paperclip | > | [github](https://github.com/paperclipai/paperclip/tree/master/skills/paperclip) |
| para-memory-files | > | [github](https://github.com/paperclipai/paperclip/tree/master/skills/para-memory-files) |

## Getting Started

```bash
pnpm paperclipai company import this-github-url-or-folder
```

See [Paperclip](https://paperclip.ing) for more information.

---
Exported from [Paperclip](https://paperclip.ing) on 2026-03-29
