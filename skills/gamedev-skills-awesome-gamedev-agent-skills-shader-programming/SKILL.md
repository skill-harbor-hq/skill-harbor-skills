<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: gamedev-skills-awesome-gamedev-agent-skills-shader-programming
description: "Write game shaders from cross-engine fundamentals — the vertex→fragment pipeline, coordinate..."
---

# Cross-engine shader programming: GLSL/HLSL fundamentals and effects

Curated by Skill Harbor — @gamedev-skills's cross-engine shader programming skill: portable technique taught in GLSL with HLSL equivalents — the pipeline (vertex to clip space, fragment per pixel; most effects are fragment work), coordinate spaces (pick one space for lighting maths and convert every vector into it), driving effects with UVs (0..1), uniforms and a `time` uniform, branch-light per-pixel work (`mix`/`step`/`smoothstep`/`clamp` over `if`; uniform branches are cheap, per-pixel branches run both sides), and passing data via uniforms and varyings. Worked patterns: fragment basics (sample, tint, combine), frame-rate-independent scrolling UVs (prefer a repeat sampler, drop `fract()` (with mipmaps it leaves a seam where UV jumps 1 to 0)), dissolve (threshold a noise map with a cut formula, no specks at amount 0), and fresnel rim light (normals normalized in the fragment stage). A compile-first check section (`glslangValidator`, `naga`, the headless check in `godot-shaders`; endpoint checks; a visual check on target hardware) and a gotchas list (mixed spaces, unnormalized interpolated vectors, reversed `smoothstep` edges, `discard` vs early-Z on tiled mobile GPUs, mobile precision, GLSL≠HLSL mappings, outline clipped at the quad edge, a GLSL `ShaderMaterial` rendering nothing under three.js `WebGPURenderer`, a PixiJS 8 filter needing a vertex shader too) plus a references file with the full outline, vignette and color-grading shaders, the GLSL↔HLSL mapping table...

- Listing: https://theskillharbor.com/products/gamedev-skills-awesome-gamedev-agent-skills-shader-programming
- Fiche en français: https://theskillharbor.com/fr/products/gamedev-skills-awesome-gamedev-agent-skills-shader-programming
- Category: Game Development
- Price: Free
- Verification: unverified
- Source repo: https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/shader-programming/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
