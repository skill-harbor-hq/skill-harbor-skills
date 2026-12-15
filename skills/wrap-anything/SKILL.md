<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: wrap-anything
description: "Turn your own data into a Wrapped-style year-in-review video."
---

# Wrap Anything

Wrap Anything creates Wrapped videos in the style of Spotify, but with your own content and style. It starts by gathering the data: manual content, images or video, or a JSON or CSV dump from an external service. An official data export is preferred when the service offers one, with the wait time stated up front, since some exports take hours or days. Only with no export does it fall back to scraping the service's pages in the browser, which may need you to sign in yourself, and which is slow page by page; for long scrolling lists it suggests injecting a script that scrolls to the needed date, then reads all items in one pass, adapting a provided example whose selectors are site-specific.

Next you pick a style, a direct parody of Spotify Wrapped using the reference code for that year, or a custom style inspired by the references and your brand motifs, with visual references attached before designing unless it is only a recolor. The references folder holds standalone runnable HTML p5.js sketches for 2024, 2025, 2026 and stretchy-wrapped styles: intros, backgrounds, ranking lists, stat counters, album grids and more, plus an easing library. Scenes are then picked, intro required, then count, spotlight, multi spotlight, archetype, fact, transition and an optional end card, each around seven seconds and parseable in about ten. Assembly copies the provided template and writes a single p5.js 2.4.0 sketch combining backgrounds and foreground content, timing scenes back to back...

- Listing: https://theskillharbor.com/products/wrap-anything
- Fiche en français: https://theskillharbor.com/fr/products/wrap-anything
- Category: Video
- Price: Free
- Verification: unverified
- Source repo: https://github.com/Butter-Creatives/wrap-anything

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
