---
name: design-handoff
description: Workflow convention for collaborating with a separate design tool (e.g. Claude Design) through a shared project folder split into Design/ and Code/ zones. Use this skill whenever the user mentions a design handoff, new mockups or design packages dropped into a Design folder, HANDOFF.md files, implementing code from mockups/макетов, setting up a design-to-code workflow, or asks to "make it like the design". Also use it when the connected project folder contains Design/ and Code/ directories, even if the user doesn't name the skill.
---

# Design Handoff

A convention for a three-party loop: a **design tool** (e.g. Claude Design) produces mockups, the **human** ferries them into the shared folder, and **you** (the coding agent) implement them. The design tool can only read the folder; you close the loop by writing code it can read back.

## Folder zones

- `Design/` — inbox for design packages. **Read-only for you**, with one exception: you may unpack incoming `.zip` archives into a subfolder named after the archive. Never edit, overwrite, or delete design files — the human and the design tool own this zone, and history must stay intact.
- `Code/` — your zone. All code, builds, and generated files go here and only here. The design tool reads this zone to keep designs consistent with the implementation, so keep it organized.

## First run (onboarding)

If the project folder has no `Design/` and `Code/` directories, treat this as first activation:

1. Create `Design/` and `Code/`.
2. Create `DESIGN-WORKFLOW.md` in the project root (see template in `assets/DESIGN-WORKFLOW.md` — copy it as-is). The design tool will read this file too when connected to the folder, so it doubles as its briefing.
3. Explain the workflow to the user in chat, in their language, in ~5 short lines. This matters: the loop has a manual step, and if the human doesn't understand their courier role, the whole scheme silently fails. Cover: (a) discuss design with the design tool, (b) download its package as zip, (c) drop the zip into `Design/` — no need to unpack or create folders, (d) tell you "new design in Design, do X", (e) you code it in `Code/`.

## When a new design package arrives

The user will typically say something like "новый дизайн в Design" or "check the design folder". Then:

1. Find the newest item in `Design/` (zip or folder). If it's a zip, unpack it into `Design/<archive-name>/`, keep the zip in place.
2. Read `HANDOFF.md` inside the package **first** — it's the design tool's brief: what the screen is, states, tokens, what to implement. Treat it as the task description.
3. If there's no `HANDOFF.md`, inspect the files (HTML/CSS/assets), infer the intent, and confirm scope with the user in one short question before building.
4. Review existing code in `Code/` to reuse structure, components, and tokens instead of duplicating.
5. Implement in `Code/`. Match the mockup faithfully: spacing, colors, typography, states. When the mockup conflicts with existing code conventions, follow the mockup for visuals and the codebase for architecture; flag notable conflicts to the user.

## Closing the loop

After implementing, tell the user in 2–3 lines what was built and what's worth relaying to the design tool (deviations, questions, missing states). The design tool reads `Code/` but not your chat, so the human carries context back.
