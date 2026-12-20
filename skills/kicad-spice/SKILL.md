<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: kicad-spice
description: "Auto-generate and run SPICE testbenches for KiCad subcircuits, with a structured pass, warn and..."
---

# SPICE Simulation

Curated by Skill Harbor: the simulation skill in the KiCad collection, and a useful inversion of the usual simulation workflow. Instead of asking the user to build simulation sources and configure an analysis, it generates and runs SPICE testbenches automatically for subcircuits detected by the kicad skill's schematic analyzer: resistor-capacitor filters, inductor-capacitor filters, voltage dividers, opamp circuits and crystal oscillators. It validates calculated values, filter frequencies, divider ratios, opamp gains and crystal load capacitance, against actual simulation results, and produces a structured pass, warn and fail report. Generated testbenches run on ngspice only, and it uses parametric data from the distributor skills for behavioral part models. By @aklofas, listed here with credit to its creator. Honest caveats: it works best paired with the kicad skill, which detects the subcircuits to simulate; ngspice must be installed on the machine for generated testbenches, the skill does not install it, and LTspice or Xyce alone stops with exit 1; and simulation results validate a model of the circuit, not the built board, so real measurements still have the last word. Plainly: generated testbenches run on ngspice only; LTspice and Xyce are not auto-detected for them, selecting one stops with exit 1, and only a complete external deck can run through run_external_deck.py. Parametric spec lookup may query LCSC with no key, and DigiKey, element14 or Mouser when their...

- Listing: https://theskillharbor.com/products/kicad-spice
- Fiche en français: https://theskillharbor.com/fr/products/kicad-spice
- Category: Engineering
- Price: Free
- Verification: unverified
- Source repo: https://github.com/aklofas/kicad-happy/tree/main/skills/spice

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
