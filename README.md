# Claude Skills

English | [Русский](README.ru.md)

A collection of skills for Claude (Cowork, Claude Code, Claude.ai).

## Skills

### design-handoff

A workflow convention for collaborating between an AI design tool (e.g. Claude Design) and an AI coding agent (e.g. Claude Cowork) through a shared local folder.

The problem: design and coding agents have no direct integration. The solution: a shared project folder with two zones and a human courier.

- `Design/` — inbox for design packages. The human drops zip exports from the design tool here. The coding agent only reads this zone (it may unpack zips, nothing more).
- `Code/` — the coding agent's zone. All implementation lives here. The design tool reads it to keep designs consistent with the actual code.

The loop: discuss design with the design tool → download its package as a zip → drop the zip into `Design/` → tell the coding agent "new design in Design, do X" → it reads `HANDOFF.md` inside the package and implements in `Code/` → relay its notes back to the design tool.

**Shared context.** The two agents never talk directly, so the project keeps a durable memory in `Context/`: `PROJECT.md` (living product description), `DECISIONS.md` (append-only decision log), `STATUS.md` (recent coding activity). The coding agent logs its own decisions automatically; the design tool ships its decisions as a `CONTEXT-PATCH.md` inside each package, and the coding agent merges them on arrival. The human never copies agreements by hand — context syncs through the packages they already ferry.

**Concurrency without locks.** The agents work in parallel with no live sync, so a design package may be based on a stale context snapshot. Instead of locking, the convention uses optimistic, git-style merging: each patch declares its base ("based on Context as of ..."), entries are dated by when decisions were made (not when they were logged), and the later decision wins. The merge is semantic — the coding agent detects real contradictions and resolves them by asking the human targeted questions, never by silent overwrite. Unresolved disputes are logged as "⚠ unresolved" and don't block the rest of the package.

On first activation the skill creates the folder structure, explains the workflow to the user in chat, and adds a `DESIGN-WORKFLOW.md` briefing to the project root that the design tool will also read.

## Installation

Download the `.skill` file from [Releases](../../releases) and open it in Claude — a "Save skill" button will appear. Alternatively, zip a skill's folder yourself and rename the archive to `<skill-name>.skill`.

## License

MIT
