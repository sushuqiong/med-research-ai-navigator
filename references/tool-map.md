# Tool Map

Use this file to connect AI tools and local workflow choices to medical research tasks.

## Tool Layers

| Layer | Role in medical research | Typical use |
|---|---|---|
| Chat/coding agent | Reasoning, planning, code generation, document drafting | Codex, OpenCode, Claude Code-style terminal workflows |
| Agent workbench | Manage multiple coding sessions and diffs | Nimbalyst, Claude Squad, Orca-like tools |
| Skill system | Domain-specific procedures | statistics, bioinformatics, paper writing, figure generation skills |
| MCP/tools | Connect AI to external apps and data sources | browser, GitHub, Figma, Origin, MATLAB, Feishu, local files |
| Knowledge base | Store papers, notes, decisions | Obsidian, Feishu, Zotero-like workflows |
| Analysis software | Execute methods and figures | R, Python, Stata, MATLAB, Origin, GraphPad-like tools |

## Practical Selection

- For "I don't know where to start": use this navigator first.
- For "I need code": use a coding agent with a clean project folder and reproducible scripts.
- For "I need several approaches compared": use an agent workbench with separate sessions/branches.
- For "I need a stable repeated workflow": create or invoke a specific skill.
- For "I need to operate another app": use MCP only when the app connection is already configured and the data are safe.
- For "I need paper-ready output": route to figure/reporting and writing templates.

## Local-First Research Stack

Preferred local pattern for medical research users:

- Keep raw/private data local and de-identified.
- Put analysis outputs under `reports/`, `figures/`, or a dedicated project folder.
- Use Obsidian/Feishu for paper cards, reading queues, and project decisions.
- Use R/Python for reproducible analysis; use Origin/Illustrator/Inkscape/Blender for presentation-level figures when needed.
- Use Codex/OpenCode/Nimbalyst/Claude Squad for AI-assisted coding and workflow orchestration.

## AI Tool Safety

- Never paste API keys, passwords, or row-level identifiable clinical data into public tools.
- For public datasets, still document source, version/date, filtering, and preprocessing.
- For local hospital data, confirm de-identification before any AI-assisted analysis.
- Keep AI-generated methods text tied to actual executed scripts and parameters.
- Use browser or web-connected tools only for public information, software documentation, papers, and repository checks.
- Keep private datasets in local analysis scripts and share only schemas, aggregate summaries, or synthetic examples with AI tools.
