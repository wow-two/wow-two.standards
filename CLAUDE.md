# wow-two.standards — Claude rules

## What this repo is

The single source of truth for engineering standards across wow-two ecosystem development. Not teaching material — rules with inline rationale.

## Layout

All standards live under `standards/`. Root is reserved for repo meta (README, CONTRIBUTING, LICENSE, future `scripts/`, `.github/`, etc.).

- `standards/engineering/` — coding standards (`shared/`, `backend/dotnet/`, `frontend/react/`)
- `standards/management/` — work organization standards (`repo/issues/`, `repo/prs/`, `repo/milestones/`, `repo/projects/`, `repo/labels/`)

**Invariant:** the `standards/` wrapper and its two immediate children (`engineering/`, `management/`) never move. All external references depend on these paths. Reorganize inside them, not around them.

Placement depth = scope depth. Universal rules live in `standards/engineering/shared/`. Stack-specific rules live one level deeper.

## When working here

- **Rule first, `**Why:**` second.** No tutorials. Every rule must be verifiable.
- **Inline rationale, not a separate ADR log.** The file that states the rule also holds the reasoning. When a rule reverses, update the file and note the change inline — git log is the audit trail.
- **Cross-reference, don't duplicate.** If a rule lives in another standard, link it.

## When working in OTHER wow-two repos

- Link to this repo for any rule, don't copy-paste.
- If you find a duplicated rule across repos, propose moving it here.

## Commit style

Conventional Commits. `docs:`, `chore:` only — this repo ships no code.
