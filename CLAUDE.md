# CLAUDE.md

This file gives Claude Code (or Cursor) context about this repository so it can work effectively here.

## Project Summary

Replace with 2–3 sentences: what this project does, who it's for, and its current stage (early scaffold / MVP / etc).

## Stack

- **Language:** TypeScript
- **Runtime:** Node.js LTS
- **Package manager:** npm
- **Framework:** (e.g. Express / Next.js / none yet)
- **Testing:** (e.g. Vitest / Jest — fill in once chosen)
- **Formatting/Linting:** Prettier + ESLint

## Conventions

### Commits
Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):
- `feat: ...` — new feature
- `fix: ...` — bug fix
- `docs: ...` — documentation only
- `chore: ...` — tooling, config, deps
- `refactor: ...` — code change that neither fixes a bug nor adds a feature

### Code style
- Prefer small, focused functions.
- Use descriptive variable names over comments where possible.
- Keep files under ~200 lines where practical; split otherwise.

### File structure
- Source code lives in `src/`.
- Tests live alongside source files as `*.test.ts`.

## How the AI assistant should work here

- Before making changes, read the relevant file(s) in full rather than guessing.
- Propose a plan for multi-step changes before editing multiple files.
- After making changes, suggest a Conventional Commit message for the diff.
- Ask before adding new dependencies.
- Don't rewrite existing formatting/style unless asked.

## Known constraints

- (List any: no internet access at runtime, must support Node 18+, etc.)
