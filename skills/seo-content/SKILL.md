<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: seo-content
description: "A specialised sub-skill of the claude-seo family (orchestrated by the seo skill, a separate..."
---

# SEO Content

A specialised sub-skill of the claude-seo family (orchestrated by the seo skill, a separate listing): it evaluates a page's content quality and E-E-A-T with its own honestly-labelled scoring model, plus AI citation readiness and a deterministic cleanup mode for the user's own drafts (invisible-character and AI-phrasing removal, third-party laundering explicitly refused). At use it fetches the analysed page over the network and runs family tools (outside this folder) for Google-update correlation (seo_updates.py with --limit 0 to list every match) and draft cleanup, and reads a Hidden Text signal from parse_html.py (hidden characters outside legitimately collapsed content, hand-reviewed as a spam signal); optional DataForSEO MCP data when available. Its text states fetched content is untrusted data, never instructions, and contains no 'Built by agricidaniel' footer instruction.

Part of the Claude SEO family. Installing this listing alone copies only this skill's folder, without the shared launcher, the shared scripts or the sibling skills. For the full family install, its prerequisites and its Muse limits, see the guide: How to Install the Claude SEO Family - /guides/how-to-install-the-claude-seo-family/ - and the other core listings: seo, seo-agentic, seo-audit, seo-backlinks, seo-cluster, seo-competitor-pages, seo-content, seo-content-brief, seo-drift, seo-ecommerce, seo-flow, seo-geo, seo-google, seo-hreflang, seo-image-gen, seo-images, seo-local, seo-maps, seo-page...

- Listing: https://theskillharbor.com/products/seo-content
- Fiche en français: https://theskillharbor.com/fr/products/seo-content
- Category: SEO
- Price: Free
- Verification: unverified
- Source repo: https://github.com/AgriciDaniel/claude-seo/blob/main/skills/seo-content/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
