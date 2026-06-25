# react-productivity-toolkit

A senior React engineer in your terminal. This Claude Code plugin helps React
teams improve **code quality**, **performance**, and **developer productivity** —
reviewing code, hunting performance bottlenecks, and writing clean commit messages.

Works with both **JavaScript** and **TypeScript** React projects.

## Skills

| Skill | What it does |
|-------|--------------|
| **React Performance Analyzer** | Finds performance bottlenecks: unnecessary re-renders, missing `React.memo`/`useMemo`/`useCallback`, expensive render-time work, and unoptimized lists. Returns a 1–10 performance score. |

The skill is model-invoked — just ask Claude "why is this component slow?" and it
kicks in. For full code reviews, use the `/react-code-review` slash command below.

## Slash commands

### `/react-code-review <file>`

Comprehensive React code review of a single file.

```
/react-code-review src/components/UserTable.tsx
```

Outputs: **Summary → Critical Issues → Improvements → Best Practices → Suggested Refactoring**, with 🔴/🟡/🔵 severity indicators.

### `/react-smart-commit`

Generates Conventional Commit messages from your staged changes (or working diff).

```
/react-smart-commit
```

Supports `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, includes an
optional body for significant changes, and asks before committing.

## Hooks

### `react-file-edited` — PostToolUse reminder

Configured in [`.claude/settings.json`](.claude/settings.json). After Claude edits or writes a `.tsx` or `.jsx` file, it prints a one-line reminder to run `/react-code-review` on that file:

```
  [react-productivity-toolkit] React file edited: src/components/Button.tsx
  Run /react-code-review src/components/Button.tsx for a full code review.
```

The hook is a thin shell script at [`.claude/hooks/react-file-edited.sh`](.claude/hooks/react-file-edited.sh) — easy to extend or silence.

## Design notes

- **React-focused** and practical — prefers concrete examples over generic advice.
- **Demo-friendly** — clear section headers, severity indicators, and performance
  scores make the output easy to follow in a live session.
- **Honest** — the skills review only what the code actually contains and call out
  when an "optimization" isn't worth it.
