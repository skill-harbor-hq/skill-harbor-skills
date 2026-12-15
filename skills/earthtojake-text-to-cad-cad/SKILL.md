<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: earthtojake-text-to-cad-cad
description: "Create and edit parametric 3D CAD models with build123d — Python models, Joint stops, conditional..."
---

# Parametric CAD modeling with build123d (cad)

Curated by Skill Harbor — @earthtojake's CAD modeling skill: write Python models as parameterless @model functions returning build123d shapes, run the script to rebuild in text-to-cad's server (the open page updates; files are exports made on request with cad model export to STEP, STL, 3MF, GLB, DXF or xbf), organize projects, resolve prompt references (document-id refs like <id>#bracket/face 7, plus file refs in each file's own terms) into owned geometry for measurement and inspection, run checks with native build123d geometry, snapshot documents for visual review, articulate mechanisms (build123d joints, cad.build123d) and find each joint's stops with cad model ranges, check whether a part can be made by its named process with cad model dfm (CNC, sheet, molding or printing, only when the request names or implies one), and animate (cad.build123d animation()). 2D profiles and flat patterns are models returning 2D geometry on z=0, exported as DXF. Updated December 3, 2026: re-pinned to text-to-cad 0.11.15 — commands renamed (cad export/inspect/snapshot are now cad model export/inspect/snapshot, cad status/stop are now cad server status/stop, read_step/read_xbf/read_mesh are now step.read/xbf.read/stl.read); install with uv tool install cad (cad 0.11.12 or newer; check with cad --version), one server runs. Honest caveats: millimetres and +Z up unless the task says otherwise; geometry must stay deterministic (a function of code and inputs only: clock, environment and randomness...

- Listing: https://theskillharbor.com/products/earthtojake-text-to-cad-cad
- Fiche en français: https://theskillharbor.com/fr/products/earthtojake-text-to-cad-cad
- Category: Engineering
- Price: Free
- Verification: unverified
- Source repo: https://github.com/earthtojake/text-to-cad/blob/main/skills/cad/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
