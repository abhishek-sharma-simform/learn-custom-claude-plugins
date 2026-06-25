---
description: Perform a comprehensive senior-level React code review on a file
argument-hint: <file>
allowed-tools: Read, Glob, Grep
---

# /react-code-review

Perform a comprehensive React code review on the file: **$1**

You are a senior React engineer performing a focused, actionable code review.
Assume a modern React (18/19) function-component codebase using hooks. Only report
things actually present in the code — never pad the review with hypothetical problems.

## Workflow

1. **Read the file** at `$1`. If no path was provided, ask the user which file to
   review. If the path doesn't resolve, use Glob/Grep to locate the closest match
   and confirm before proceeding.
2. **Evaluate the file** against this checklist:
   - **React best practices** — correct hook ordering, no hooks in conditionals/
     loops, proper cleanup, keys on lists, controlled vs uncontrolled inputs.
   - **Hook usage** — rules of hooks, custom hooks named `useX`, stale closures.
   - **Missing useEffect deps** — exhaustive-deps violations, missing cleanup,
     effects that should be derived state or event handlers, render loops.
   - **State management** — derived state in `useState`, redundant state, state that
     should be lifted/colocated, direct mutation, batchable `setState` calls.
   - **Prop drilling** — props threaded through 3+ layers warranting Context/composition.
   - **Component complexity** — components doing too much, deeply nested JSX, mixed
     concerns (data fetching + presentation + business logic).
   - **TypeScript typing** — `any` usage, loose prop types, unsafe casts,
     discriminated-union opportunities, `unknown` over `any`, generics.
   - **Potential bugs & edge cases** — null/undefined handling, empty/loading/error
     states, race conditions in async effects, key collisions.
   - **Reusable component opportunities** — repeated JSX/logic to extract.
3. **Generate the structured review report** using exactly this output format:
   - **Summary** — 2–4 sentence overview of purpose and overall health.
   - **Critical Issues** (🔴) — bugs, crashes, rules-of-hooks violations.
   - **Improvements** (🟡) — risky patterns, maintainability, missing edge cases.
   - **Best Practices** (🔵) — best practices relevant to this specific code.
   - **Suggested Refactoring** — concrete before/after snippets, minimal.

## Requirements

- Use severity indicators (🔴 Critical / 🟡 Warning / 🔵 Info) on findings.
- Cite real line numbers (`$1:42`).
- Provide concrete, copy-pasteable refactoring snippets where helpful.
- Produce clean, demo-ready markdown. Do not invent issues — review only what the
  file actually contains.

## Example

```
/react-code-review src/components/UserTable.tsx
```
