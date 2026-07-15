# Tool Guard

Bare-bones agent plugin scaffold for **Cursor**, **Codex**, and **Claude**.

## Layout

```text
.
├── .cursor-plugin/plugin.json   # Cursor plugin manifest
├── AGENTS.md                    # Shared instructions (Codex / Cursor / others)
├── CLAUDE.md                    # Claude Code project instructions
├── agents/                      # Cursor custom agents
├── commands/                    # Cursor slash commands
├── hooks/hooks.json             # Cursor hooks
├── mcp.json                     # MCP server definitions
├── rules/                       # Cursor rules (.mdc)
├── skills/                      # Cursor / Agent Skills
├── assets/                      # Logos and static assets
├── scripts/                     # Hook / utility scripts
└── .claude/                     # Claude Code mirrors (skills, agents, commands, hooks)
```

## Status

Scaffold only — no behavior implemented yet.
