<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: machina-sports-golf-data
description: "PGA, LPGA, DP World Tour scores, schedules, and golfer stats — no API keys"
---

# Golf Data Skill for Muse

New in October 2026: the skill also describes an optional, paid Machina Agent Storefront (agents.machina.gg) for pay-per-call services beyond the free data — discovery is read-only, a paid call needs explicit approval, and prices come from the live manifest, never from memory. Turns Muse into a golf-data interface for PGA Tour, LPGA, and DP World Tour via a bundled CLI (`sports-skills`) on ESPN public endpoints — zero config, no API keys: current tournament leaderboards, hole-by-hole scorecards, full season schedules, golfer profiles and season overviews (stats, rankings, recent results), and tour news. It comes with golf-aware guardrails: tournaments not games, scores relative to par, one event per week per tour, and explicit lists of commands that don't exist (no betting odds, no FedEx Cup standings). Discovered via skills.sh. Honest note: it runs on unofficial ESPN public endpoints — they work today but can change or break without notice; the CLI needs `pip install sports-skills` (Python 3.10+); player IDs must come from leaderboard results or ESPN URLs, never guessed. skills.sh Trust Hub: unverified. Skill Harbor never reviews the code, review it yourself before use. Not verified.

- Listing: https://theskillharbor.com/products/machina-sports-golf-data
- Fiche en français: https://theskillharbor.com/fr/products/machina-sports-golf-data
- Category: Fitness
- Price: Free
- Verification: unverified
- Source repo: https://github.com/machina-sports/sports-skills

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
