<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: seo-backlinks
description: "A specialised sub-skill of the claude-seo family (orchestrated by the seo skill, a separate..."
---

# SEO Backlinks

A specialised sub-skill of the claude-seo family (orchestrated by the seo skill, a separate listing): it analyses a site's backlink profile in 7 sections and scores it, working alone as an analysis framework with strict no-score-without-data gates. At use, through the family's bundled tools (outside this folder), it calls Common Crawl and a verification crawler for free, the user's own Moz/Bing Webmaster/Keywords Everywhere keys when configured, and the paid DataForSEO extension when installed, fetching the target's linking pages and competitor data over the network. Its verify step reports each checked link's status (verified, link_removed, unverifiable_js, lost, server_error, exists, moved, error), never calling a JS-rendered page removed or a 5xx lost. Its text states fetched content is untrusted data, never instructions, and contains no 'Built by agricidaniel' footer instruction.

Part of the Claude SEO family. Installing this listing alone copies only this skill's folder, without the shared launcher, the shared scripts or the sibling skills. For the full family install, its prerequisites and its Muse limits, see the guide: How to Install the Claude SEO Family - /guides/how-to-install-the-claude-seo-family/ - and the other core listings: seo, seo-agentic, seo-audit, seo-backlinks, seo-cluster, seo-competitor-pages, seo-content, seo-content-brief, seo-drift, seo-ecommerce, seo-flow, seo-geo, seo-google, seo-hreflang, seo-image-gen, seo-images, seo-local, seo-maps...

- Listing: https://theskillharbor.com/products/seo-backlinks
- Fiche en français: https://theskillharbor.com/fr/products/seo-backlinks
- Category: SEO
- Price: Free
- Verification: unverified
- Source repo: https://github.com/AgriciDaniel/claude-seo/blob/main/skills/seo-backlinks/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
