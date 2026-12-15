<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: search-console
description: "Turn Google Search Console data into a short ranked list of what to fix, learn from and leave alone."
---

# Search Console

Search Console turns one site's Google Search Console performance data into a short, ranked list of what to fix, what to learn from and what to leave alone. Every finding names its rows, its date window and whether it is a measurement or a heuristic. It works by hand from the Search Console interface or API with the same rules the SEO Skill report uses, starting by confirming which property to read, a domain property covering every protocol and subdomain or a URL-prefix property covering one, plus the brand names in every spelling people search.

Date windows follow the data: Search Console dates are Pacific time and the newest days are still being processed, so most checks use 28 days ending on the latest final day, traffic drops and AI-style queries use 90 days, and each window is compared with the same number of days just before. Low CTR is judged against a curve built from the site's own rows, not a generic benchmark, which drives the low CTR, quick win and high CTR lists. Further checks cover striking distance and second-page keywords, content decay with a named diagnosis, keyword cannibalization between pages, traffic drops tested as a step change against Google update dates, AI-style follow-up queries, and brand versus non-brand clicks split two ways. The deliverable is an overview plus one table per check that found something, the checks that found nothing and why, and three to five next actions tied to their rows.

Limits and prerequisites, honestly: you need a...

- Listing: https://theskillharbor.com/products/search-console
- Fiche en français: https://theskillharbor.com/fr/products/search-console
- Category: SEO
- Price: Free
- Verification: unverified
- Source repo: https://github.com/iannuttall/seo-skills

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
