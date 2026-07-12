# Design ⇄ Code Workflow

This project uses a shared-folder convention for collaboration between a design tool (e.g. Claude Design), a human, and a coding agent (e.g. Claude Cowork).

## Zones

- `Design/` — inbox for design packages. The coding agent only reads here (it may unpack zips, nothing more). The human drops design zips here.
- `Code/` — the coding agent's zone. All implementation lives here. The design tool reads it to keep designs consistent with reality.
- `Context/` — shared project memory: `PROJECT.md` (living product description), `DECISIONS.md` (append-only decision log; later entries supersede earlier ones, "later" measured by when the decision was made, not when it was logged), and `STATUS.md` (what the coding side is doing / last finished — information, not a lock). Written by the coding agent, read by everyone.

## The loop

1. Human discusses design with the design tool.
2. Design tool exports a package (zip named `YYYY-MM-DD_screen-name.zip`) containing:
   - the mockups (HTML/CSS/assets),
   - `HANDOFF.md` — brief for the coding agent: what the screen is, states, tokens, what to implement,
   - `CONTEXT-PATCH.md` — any new agreements or decisions made in the design chat since the last package.
3. Human drops the zip into `Design/` — no unpacking needed.
4. Human tells the coding agent: "new design in Design, do X".
5. Coding agent unpacks, merges `CONTEXT-PATCH.md` into `Context/` (asking the human to resolve contradictions if any), reads `HANDOFF.md`, implements in `Code/`.
6. Context thus syncs automatically through the packages — the human never copies agreements by hand.

## Note for the design tool

If you are the design tool reading this:

- Read `Context/` first — it's the up-to-date project memory, including decisions made in the coding chat that you never saw.
- Export each deliverable as a single zip named `YYYY-MM-DD_screen-name.zip` with `HANDOFF.md` inside.
- Include `CONTEXT-PATCH.md` in **every** package: a short dated list of agreements/decisions from your chat since the last package (product decisions, design tokens, renamed concepts — anything durable). If nothing new, write "no changes".
- Start `CONTEXT-PATCH.md` with a base line: `Based on Context as of: <date of the last DECISIONS.md entry you saw>`. The coding agent works concurrently and may have added entries you haven't seen; this line lets it detect and resolve overlaps instead of silently overwriting newer decisions. Date each decision by when it was actually made in your chat.
- Read `Code/` to align your designs with the current implementation.
- Do not expect write access to this folder — your packages are your only output channel.
