# claude-config

Personal configuration for [Claude Code](https://claude.ai/claude-code) — the AI-powered CLI that lives in your terminal.

This repo is the source of truth for how Claude behaves on my machine: the instructions it follows, the agents it can summon, the commands at my fingertips, and the plugins that extend its capabilities.

---

## Structure

```
~/.claude/
├── CLAUDE.md                   # Global instructions — how Claude thinks and acts
├── settings.json               # Behaviour and feature flags
├── settings.local.json         # Local permissions (not synced)
├── figma-mcp.json              # Figma MCP server config
│
├── agents/                     # Specialised subagents
│   ├── code-reviewer.md
│   ├── file-migrator.md
│   └── technical-writer.md
│
├── commands/                   # Custom slash commands
│   └── check.md                # /check — lint, type-check, test
│
└── plugins/                    # Plugin registry
    ├── config.json
    └── installed_plugins.json
```

---

## Agents

Custom subagents that Claude can dispatch for focused, autonomous work.

| Agent | Purpose |
|---|---|
| `code-reviewer` | Reviews code for bugs, security issues, and quality |
| `file-migrator` | Moves and restructures files during refactors |
| `technical-writer` | Turns complex code into clear documentation |

---

## Commands

Slash commands available in any Claude Code session.

| Command | What it does |
|---|---|
| `/check` | Runs type-checking, linting, and tests in one shot |

---

## Plugins

Installed from the official Claude plugins marketplace and a private marketplace.

**claude-plugins-official**
- `superpowers` — Advanced agentic workflows and skills
- `feature-dev` — Guided feature development
- `frontend-design` — High-quality UI component generation
- `plugin-dev` — Tools for building Claude plugins
- `pr-review-toolkit` — Automated PR review agents
- `playground` — Interactive HTML playground builder
- `code-simplifier` — Clean code refactoring
- `security-guidance` — Security best practices
- `typescript-lsp` — TypeScript language server
- `lua-lsp` — Lua language server
- `gopls-lsp` — Go language server

**holidayextras-ai-marketplace**
- `spec` — Specification writing workflow
- `microfrontend-pr` — PR creation for the microfrontend monorepo
- `microfrontend-test-writer` — Integration test generation
- `microfrontend-code-simplifier` — Pre-review code cleanup
- `code-factory` — Autonomous SDLC agent (plan → implement → PR)

---

## Setup

Clone into `~/.claude`:

```sh
git clone git@github.com:JonClarke84/claude-config.git ~/.claude
```

Plugins are installed separately via Claude Code's plugin system and are not included in this repo — only the registry of what's installed is tracked.

---

## Philosophy

> Treat Claude like a senior engineer on the team. Give it context, hold it to standards, and let it push back when something doesn't make sense.

`CLAUDE.md` is where that contract lives — TDD by default, no auto-commits, challenge bad ideas, get to the point.
