<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: whale-hunting
description: "Detect institutional-sized options trades for one underlying over the latest two sessions: a Yahoo..."
---

# Whale Hunting

⚠️ Trading warning / Avertissement trading : informational only, not investment advice. A large options trade is not automatically a bullish or bearish bet: it can be a hedge, one leg of a spread, or a closing trade, and the detector cannot tell which; copying flow you cannot interpret carries a real risk of loss. No output here is a promise of return. Curated by Skill Harbor: a two-step detector for institutional-sized options activity on one underlying, over a two-session window (the latest trading session plus the one before it; past dates are not supported). The first step scans the Yahoo Finance chain for contracts whose daily invested dollars are anomalous against the rest of the chain. The second step, when a Massive API key is available, drills into each candidate with per-second bars and flags the seconds whose invested dollars are outliers, which is how a single block trade inside a busy contract gets isolated. One modified Z-score threshold (3.5 by default) now governs both steps, and a whale order is at least $50k per transaction. The output names the source honestly (massive for the per-second pass, yahoo for the daily fallback), totals the call and put dollars invested with their ratio, and lists each whale event with its time, contract, strike, spot, expiry, volume, transaction count, dollars invested, breakeven and distance from spot; an optional summary aggregates events per contract. It also reports open-interest positioning and the call and put walls (the...

- Listing: https://theskillharbor.com/products/whale-hunting
- Fiche en français: https://theskillharbor.com/fr/products/whale-hunting
- Category: Trading
- Price: Free
- Verification: unverified
- Source repo: https://github.com/staskh/trading_skills/blob/main/.claude/skills/whale-hunting/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
