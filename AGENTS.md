# Tool Guard

Shared agent instructions for Codex, Cursor, and other AGENTS.md-compatible tools.

## Mission

Tool Guard is a cross-platform agent plugin that enforces safe, auditable tool use before agents execute shell commands, file edits, or MCP calls.

## Core principles

1. **Verify before execute** — Treat every tool invocation as a security boundary.
2. **Fail closed** — When policy is unclear, block and ask rather than proceed.
3. **Stay portable** — One plugin surface for Cursor, Codex, and Claude Code.
