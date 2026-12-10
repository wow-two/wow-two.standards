# Contributing

## Flow

1. Open an issue describing the proposed standard or change.
2. Branch from `main`: `feat/{short-kebab}`, `fix/{short-kebab}`, or `chore/{short-kebab}`.
3. Write the change. One standard per PR.
4. Open PR. Title is a Conventional Commit — `feat: ...`, `fix: ...`, or `chore: ...`.
5. Squash-merge once approved. Delete the branch.

## Writing standards

See [`meta/standard-standard.md`](./standards/meta/standard-standard.md).

## Commit style

Conventional Commits — `feat(scope):` · `fix(scope):` · `chore(scope):`. Vocabulary aligned with [`branching-standard`](./standards/engineering/shared/branching-standard.md) — same tag across issue · branch · PR · commit. Title becomes the squashed commit message.

- `feat(scope): …` — adding a new standard, new capability, new automation
- `fix(scope): …` — correcting a broken or incorrect rule
- `chore(scope): …` — tooling, config, repo meta, housekeeping

## Branch protection

- `main` requires PR + linear history + squash merge.
- Admins included (no bypass).
- Force push and branch deletion disabled.

## Repo invariants

- **Path stability.** `standards/`, `standards/engineering/`, `standards/management/`, and `standards/meta/` are permanent paths. External references across the ecosystem depend on them. Reorganize *inside* these folders, never move them.
