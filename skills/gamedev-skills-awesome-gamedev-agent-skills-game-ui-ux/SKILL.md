<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: gamedev-skills-awesome-gamedev-agent-skills-game-ui-ux
description: "Design and build game UI/UX that survives every screen — anchor-based responsive layout, resolution..."
---

# Engine-neutral game UI/UX: responsive HUDs, menus, focus navigation

Curated by Skill Harbor — @gamedev-skills's skill for engine-neutral game UI/UX architecture (it owns the architecture and defers the concrete widget API to the engine's UI skill): an 8-step core workflow — anchors + containers, never absolute pixels; a reference-resolution scaling strategy (expand by default, letterbox for fixed frames); respect the safe area, applied on mobile only (elsewhere the OS call returns the usable screen rect); make every screen keyboard/gamepad navigable (initial focus, focus neighbors, visible highlight, focus trapped inside modals); screens as a push/pop stack (pause over game, resume); drive the HUD from events (`health_changed`, `score_changed`), never per-frame polling, initial value set once on connect; verify with a runnable check: a headless focus script failing when nothing is focused, a size sweep at 1280x720, 2560x1080, 1080x2340 (xvfb-run if headless), and a gamepad-only playthrough. Patterns with Godot 4.7 and Unity 6.3 LTS examples (Godot anchors presets, Unity RectTransform anchors and CanvasScaler, `DisplayServer.get_display_safe_area()` / `Screen.safeArea`, `grab_focus()` / `EventSystem.SetSelectedGameObject`). 11 gotchas (no focus on open, focus escaping modals, `set_process_input(false)` not disabling menus, Unity UGUI ignoring the gamepad after the Input System switch, pixel-art shimmer at fractional scale, text too small on TV, colour as the only signal, hardcoded English strings, boolean-flag menu flow, pause freezing the...

- Listing: https://theskillharbor.com/products/gamedev-skills-awesome-gamedev-agent-skills-game-ui-ux
- Fiche en français: https://theskillharbor.com/fr/products/gamedev-skills-awesome-gamedev-agent-skills-game-ui-ux
- Category: Game Development
- Price: Free
- Verification: unverified
- Source repo: https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/game-ui-ux/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
