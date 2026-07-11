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

On first activation the skill creates the folder structure, explains the workflow to the user in chat, and adds a `DESIGN-WORKFLOW.md` briefing to the project root that the design tool will also read.

## Installation

Download the `.skill` file from [Releases](../../releases) and open it in Claude — a "Save skill" button will appear. Alternatively, zip a skill's folder yourself and rename the archive to `<skill-name>.skill`.

## License

MIT
