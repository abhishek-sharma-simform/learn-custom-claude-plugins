# Abhishek's Claude Code Plugins

A collection of Claude Code plugins built by **Abhishek Sharma**. Each plugin extends Claude Code with slash commands and skills tailored to specific workflows.

---

## Plugins

### 1. `my-first-plugin` — Greeting starter

A minimal plugin that demonstrates how to build a Claude Code skill. Great starting point for learning the plugin system.

| Type | Name | What it does |
|------|------|--------------|
| Skill | `greet` | Greets the user warmly and asks how it can help |

---

### 2. `react-productivity-toolkit` — Senior React engineer in your terminal

A full-featured plugin for React and TypeScript teams. Covers code review, performance analysis, and commit message generation.

| Type | Name | What it does |
|------|------|--------------|
| Command | `/react-code-review <file>` | Comprehensive senior-level React code review with 🔴/🟡/🔵 severity indicators |
| Command | `/react-smart-commit` | Generates Conventional Commit messages from staged changes or the working diff |
| Skill | `react-performance-analyzer` | Finds performance bottlenecks: re-renders, missing memo/useMemo/useCallback, expensive render work, React 18/19 patterns |

See [react-productivity-toolkit/README.md](react-productivity-toolkit/README.md) for full usage details.

---

## Structure

```
custom-claude-plugin/
├── .claude-plugin/
│   └── marketplace.json          # Plugin registry for this collection
├── my-first-plugin/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── skills/
│       └── greet/SKILL.md
└── react-productivity-toolkit/
    ├── .claude-plugin/
    │   └── plugin.json
    ├── commands/
    │   ├── react-code-review.md
    │   └── react-smart-commit.md
    ├── skills/
    │   └── react-performance-analyzer/SKILL.md
    └── README.md
```

---

## Author

**Abhishek Sharma** — abhishek.sharma@simformsolutions.com
