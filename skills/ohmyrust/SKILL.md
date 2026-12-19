<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: ohmyrust
description: "Scaffold, audit and gate Rust projects with receipts, not claims."
---

# ohmyrust

ohmyrust is an autonomous Rust engineering skill and CLI toolkit for AI coding agents, following a bootstrap, audit, iterate, clean, gate workflow, backed by a zero-dependency pure-Rust ohmyrust CLI and persistent project memory in .ohmyrust/project.json. It scaffolds clean Rust projects: CLI, library, Axum service, workspace, and GPU GUIs with rune, GPUI, Iced or egui, with strict lints, deny.toml, justfile and project memory already wired. It also retrofits existing repos, detects installed tools and RUSTC_WRAPPER conflicts, and guides parity-verified porting of non-Rust codebases. The source says not to use it for non-Rust projects with no Rust migration goal.

Day to day, the audit command runs a fast parallel zero-compile scan for 29 anti-pattern and anti-cheat rules, such as production unwrap, mutex across await, broad allow suppression, weak safety comments, missing safety docs, process exit in libraries, workspace MSRV and dependency drift, and heavy default features, with inline waivers that need a reason and optional root .ohmyrustignore path prefixes. Investigate collects stable case IDs and source evidence, prescribe ranks remedies, and improve previews one case, applies an approved allowlisted edit, or verifies an approved patch; deterministic evidence stays intact and diagnosis text is never treated as executable instructions. The gate runs audit, fmt, clippy, tests, doctests, deny and machete, with optional anneal or miri, and emits a taint-tracked receipt...

- Listing: https://theskillharbor.com/products/ohmyrust
- Fiche en français: https://theskillharbor.com/fr/products/ohmyrust
- Category: Developer tools
- Price: Free
- Verification: unverified
- Source repo: https://github.com/agnogad/ohmyrust

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
