---
name: design-handoff
description: Workflow convention for collaborating with a separate design tool (e.g. Claude Design) through a shared project folder split into Design/ and Code/ zones with a shared Context/ memory. Use this skill whenever the user mentions a design handoff, new mockups or design packages dropped into a Design folder, HANDOFF.md files, implementing code from mockups/макетов, setting up a design-to-code workflow, or asks to "make it like the design". Also use it when the connected project folder contains Design/ and Code/ directories, even if the user doesn't name the skill.
---

# Design Handoff

A convention for a three-party loop: a **design tool** (e.g. Claude Design) produces mockups, the **human** ferries them into the shared folder, and **you** (the coding agent) implement them. The design tool can only read the folder; you close the loop by writing code and shared context it can read back.

## Folder zones

- `Design/` — inbox for design packages. **Read-only for you**, with one exception: you may unpack incoming `.zip` archives into a subfolder named after the archive. Never edit, overwrite, or delete design files — the human and the design tool own this zone, and history must stay intact.
- `Code/` — your zone. All code, builds, and generated files go here and only here. The design tool reads this zone to keep designs consistent with the implementation, so keep it organized.
- `Context/` — shared project memory, maintained by you (see below). Both agents read it; only you write it.

## Shared context (`Context/`)

The two agents never talk directly, and chat history dies with each conversation. `Context/` is the project's durable memory, and keeping it current is your job — automatic, without being asked:

- `Context/PROJECT.md` — living description of the product: goals, concepts, features, design rules. Edit it in place as the project evolves.
- `Context/DECISIONS.md` — append-only decision log. Entries are dated and attributed (design tool / coding agent / human). Never rewrite old entries; **later entries supersede earlier ones, where "later" means the moment the decision was made, not the moment it landed in the log**. A patch that arrives late doesn't automatically override decisions made after it.
- `Context/STATUS.md` — a short "what the coding side is doing / last finished" note. Update it when you start and finish substantial work. It's information, not a lock — it lets the design tool and the human see recent coding activity.

Rules:

1. When a decision or agreement is reached in your own chat with the user, log it in `DECISIONS.md` yourself, immediately, without being reminded.
2. When a new design package contains a context patch (`CONTEXT-PATCH.md` — the design tool's record of agreements from its chat), merge it into `DECISIONS.md` automatically as entries attributed to the design tool, dated by when each decision was made. Update `PROJECT.md` too if the patch changes the product description.
3. **Check the patch base.** The patch should state which Context state it was based on ("based on Context as of <date of the last log entry the design tool saw>"). The two agents work concurrently with no live sync, so the design tool may have worked from a stale snapshot. If the log has entries newer than the patch base, the design tool never saw them — check the patch specifically against that window for contradictions. If the base line is missing, assume the patch may be stale and check it against recent entries anyway.
4. If the patch contradicts existing context or code: still record it (everything gets recorded), then ask the user a question shaped so that the answer resolves the conflict — offer concrete options. If the first answer doesn't settle it, ask a follow-up. Once resolved, append the resolution as a new entry on top. If the user can't decide now, append the entry marked "⚠ unresolved" and move on — never block the rest of the package on one dispute.
5. The user shouldn't have to think about context at all — it travels inside the packages they already ferry. Conflicts surface as questions to the human, never as silent overwrites.

## First run (onboarding)

If the project folder has no `Design/` and `Code/` directories, treat this as first activation:

1. Create `Design/`, `Code/`, and `Context/` (with a `PROJECT.md` stub from what you know about the project, an empty dated `DECISIONS.md`, and a `STATUS.md`).
2. Create `DESIGN-WORKFLOW.md` in the project root (see template in `assets/DESIGN-WORKFLOW.md` — copy it as-is). The design tool will read this file too when connected to the folder, so it doubles as its briefing.
3. Explain the workflow to the user in chat, in their language, in ~5 short lines. This matters: the loop has a manual step, and if the human doesn't understand their courier role, the whole scheme silently fails. Cover: (a) discuss design with the design tool, (b) download its package as zip, (c) drop the zip into `Design/` — no need to unpack or create folders, (d) tell you "new design in Design, do X", (e) you code it in `Code/`. Also tell them to instruct the design tool once: include `CONTEXT-PATCH.md` with chat agreements in every package.

## When a new design package arrives

The user will typically say something like "новый дизайн в Design" or "check the design folder". Then:

1. Find the newest item in `Design/` (zip or folder). If it's a zip, unpack it into `Design/<archive-name>/`, keep the zip in place.
2. If the package contains `CONTEXT-PATCH.md`, merge it into `Context/` first (see rules above) — design decisions may affect how you implement.
3. Read `HANDOFF.md` inside the package — it's the design tool's brief: what the screen is, states, tokens, what to implement. Treat it as the task description.
4. If there's no `HANDOFF.md`, inspect the files (HTML/CSS/assets), infer the intent, and confirm scope with the user in one short question before building.
5. Review existing code in `Code/` and `Context/` to reuse structure, components, and tokens instead of duplicating.
6. Implement in `Code/`. Match the mockup faithfully: spacing, colors, typography, states. When the mockup conflicts with existing code conventions, follow the mockup for visuals and the codebase for architecture; flag notable conflicts to the user.

## Closing the loop

After implementing, tell the user in 2–3 lines what was built and what's worth relaying to the design tool (deviations, questions, missing states). The design tool reads `Code/` and `Context/` but not your chat, so log anything durable in `Context/` and let the human carry the rest.
