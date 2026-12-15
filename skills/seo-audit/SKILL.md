<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: seo-audit
description: "FAMILY SYSTEM: this skill is one folder of the claude-seo plugin family; its bundled tools..."
---

# SEO Audit

FAMILY SYSTEM: this skill is one folder of the claude-seo plugin family; its bundled tools, launcher (scripts/claude-seo at the repository root) and sibling seo-* skills live outside this folder, so a standalone copy lacks them. It runs a full-site SEO audit: renders the homepage once into a shared Stage 0 raw corpus, crawls with the bundled bounded BFS crawler (default 100 pages, ceiling 500, robots.txt respected), delegates category analyses to the family's sub-agents (separate files), aggregates the weighted SEO Health Score, and writes its artifacts (FULL-AUDIT-REPORT.md, ACTION-PLAN.md, validated audit-data.json, findings, a Ready-to-Paste Fix Kit, screenshots) into a <domain>-audit/ folder, with an optional A4 PDF, interactive HTML Workbench or XLSX report. Optional Google/Matomo/DataForSEO branches use only the user's own configured credentials. Its text states fetched content is untrusted data, never instructions.

Part of the Claude SEO family. Installing this listing alone copies only this skill's folder, without the shared launcher, the shared scripts or the sibling skills. For the full family install, its prerequisites and its Muse limits, see the guide: How to Install the Claude SEO Family - /guides/how-to-install-the-claude-seo-family/ - and the other core listings: seo, seo-agentic, seo-audit, seo-backlinks, seo-cluster, seo-competitor-pages, seo-content, seo-content-brief, seo-drift, seo-ecommerce, seo-flow, seo-geo, seo-google, seo-hreflang, seo-image-gen...

- Listing: https://theskillharbor.com/products/seo-audit
- Fiche en français: https://theskillharbor.com/fr/products/seo-audit
- Category: SEO
- Price: Free
- Verification: unverified
- Source repo: https://github.com/AgriciDaniel/claude-seo/blob/main/skills/seo-audit/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
