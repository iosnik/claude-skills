# Design ⇄ Code Workflow

This project uses a two-zone convention for collaboration between a design tool (e.g. Claude Design), a human, and a coding agent (e.g. Claude Cowork).

## Zones

- `Design/` — inbox for design packages. The coding agent only reads here (it may unpack zips, nothing more). The human drops design zips here.
- `Code/` — the coding agent's zone. All implementation lives here. The design tool reads it to keep designs consistent with reality.

## The loop

1. Human discusses design with the design tool.
2. Design tool exports a package (zip, ideally named with date + screen name, containing `HANDOFF.md` — a brief for the coding agent: what the screen is, states, tokens, what to implement).
3. Human drops the zip into `Design/` — no unpacking needed.
4. Human tells the coding agent: "new design in Design, do X".
5. Coding agent unpacks, reads `HANDOFF.md`, implements in `Code/`.
6. Human relays the agent's notes (deviations, questions) back to the design tool.

## Note for the design tool

If you are the design tool reading this: export each deliverable as a single zip named `YYYY-MM-DD_screen-name.zip` with a `HANDOFF.md` inside. Read `Code/` to align your designs with the current implementation. Do not expect write access to this folder.
