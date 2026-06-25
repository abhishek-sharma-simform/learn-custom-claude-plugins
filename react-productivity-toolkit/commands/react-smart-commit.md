---
description: Generate professional Conventional Commit messages from staged changes or the working diff
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git add:*), Bash(git commit:*)
---

# /react-smart-commit

Generate professional Git commit message(s) for the current changes, following the
[Conventional Commits](https://www.conventionalcommits.org/) specification.

## Workflow

1. **Analyze changed files.** Run `git status` and inspect the diff:
   - Prefer staged changes: `git diff --cached`.
   - If nothing is staged, fall back to the unstaged working diff: `git diff`.
   - If there are no changes at all, tell the user and stop.
2. **Determine the intent of the changes.** Read the diff and group related changes
   logically. Identify whether the change adds a feature, fixes a bug, refactors,
   improves performance, updates docs, adds tests, or is a chore. If the diff spans
   several unrelated concerns, suggest splitting into multiple commits.
3. **Generate Conventional Commit message(s)** in the format:
   `type(optional-scope): concise description`

## Supported types

| Type       | When to use                                             |
| ---------- | ------------------------------------------------------- |
| `feat`     | A new feature                                           |
| `fix`      | A bug fix                                               |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf`     | A change that improves performance                      |
| `docs`     | Documentation only                                      |
| `test`     | Adding or correcting tests                              |
| `chore`    | Build process, tooling, deps, or other maintenance      |

## Requirements

- Follow the Conventional Commits specification strictly.
- Keep the subject line concise (≤ 72 chars), imperative mood, no trailing period.
- Include an **optional commit body** when the change is significant — explain the
  _what_ and _why_, wrapped at ~72 chars, as bullet points when there are multiple
  points.
- Add a `BREAKING CHANGE:` footer when the change is backwards-incompatible.
- Output the message(s) in a fenced code block so they're easy to copy.
- After presenting the message, ask whether to commit. Only run `git commit` if the
  user confirms — never commit automatically.

## Example outputs

```
feat: implement user search functionality
```

```
fix: resolve infinite re-render issue in dashboard table
```

```
refactor: extract reusable pagination hook
```

```
perf: optimize table rendering with React.memo
```

A significant change with a body:

```
feat(search): implement debounced user search

- Add useDebounce hook to throttle input to one query per 300ms
- Memoize the filtered result set to avoid re-sorting on every render
- Show empty and loading states for the results list
```
