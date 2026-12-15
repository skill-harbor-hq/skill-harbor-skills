<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: dart-lang-skills-dart-use-pattern-matching
description: "Apply Dart 3 switch expressions, patterns, and destructuring idiomatically — with pattern-selection..."
---

# Dart pattern matching, the idiomatic way

Curated by Skill Harbor — an official Dart-lang guide that teaches an agent to apply Dart 3 pattern matching idiomatically. Covers a pattern-selection strategy (which pattern type for JSON validation, URI/path segments, polymorphic payloads, records, algebraic data types, numeric ranges), switch statements vs. expressions, and the full pattern syntax (logical-or/and, relational, cast, null-check, wildcard, list/map/record/object patterns). Its real value is the pragmatic boundaries: six named anti-patterns (prefer `is` promotion over `if-case`, destructure only when unpacking 3+ fields, don't silently drop malformed data…), plus verification workflows — exhaustiveness checking via `dart analyze` and runtime Map/JSON key-semantics checks, plus a compound-filename classification section that replaces multi-dot regular expressions with list patterns, with an executable `examples/filename_patterns.dart`. Honest caveats: the guidance is verified against the Dart 3 analyzer of its era and may drift as the language evolves; `dart analyze` cannot statically verify dynamic Map keys, so runtime checks remain necessary. Credit to its creator. Skill Harbor never reviews the code, review it yourself before use. Discovered via skills.sh.

- Listing: https://theskillharbor.com/products/dart-lang-skills-dart-use-pattern-matching
- Fiche en français: https://theskillharbor.com/fr/products/dart-lang-skills-dart-use-pattern-matching
- Category: Developer tools
- Price: Free
- Verification: unverified
- Source repo: https://github.com/dart-lang/skills/blob/main/skills/dart-use-pattern-matching/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
