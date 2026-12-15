<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: earthtojake-text-to-cad-robot-simulation
description: "Author and validate URDF, SRDF and MJCF robot descriptions for ROS, MoveIt and MuJoCo"
---

# Robot simulation descriptions (URDF, SRDF, SDF)

Curated by Skill Harbor — @earthtojake's robot-simulation skill: author and validate robot descriptions for ROS, MoveIt and MuJoCo — a URDF for the robot's structure (links, joints, geometry, inertials, limits, transmissions), an SRDF beside it for MoveIt's planning semantics (planning groups, end effectors, group states, disabled collision pairs), and an MJCF for MuJoCo (bodies, joints, geoms, actuators, keyframes). A description is generated from a CAD model with cad model export, or written by hand; the simulation's choices (collision shapes, joint dynamics, actuators) go in a MuJoCo function, and a robot from a vendor STEP is declared, exported and compared as MJCF against URDF. Every hand-written file starts with a design ledger, SI units throughout, spatial transforms never guessed, computed numbers never freehanded, and each change checked with cad urdf validate, cad srdf validate or cad mujoco check, then reviewed with a snapshot or in MuJoCo Studio. Honest caveats: a clean check is a guardrail, not proof — it cannot show that a joint origin or axis matches the real robot; a generated file is never edited, the model is changed and exported again; MuJoCo Studio listens with no authentication, for this computer or a trusted network only; listed here with credit to its creator; MIT-licensed. Updated December 3, 2026: the pinned install moves from Release 0.11.3 to Release 0.11.15 — SDF and Gazebo are gone, replaced by MJCF and MuJoCo, and cad now installs with uv tool...

- Listing: https://theskillharbor.com/products/earthtojake-text-to-cad-robot-simulation
- Fiche en français: https://theskillharbor.com/fr/products/earthtojake-text-to-cad-robot-simulation
- Category: Engineering
- Price: Free
- Verification: unverified
- Source repo: https://github.com/earthtojake/text-to-cad/blob/main/skills/robot-simulation/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
