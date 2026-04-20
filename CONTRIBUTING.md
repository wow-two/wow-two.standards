# Contributing

## Flow

1. Open an issue describing the proposed standard or change.
2. Branch from `main`: `docs/{scope}-{short-kebab}` or `chore/{short-kebab}`.
3. Write the change. One standard per PR.
4. Open PR. Title is a Conventional Commit — `docs: ...`, `chore: ...`.
5. Squash-merge once approved. Delete the branch.

## Writing standards

- **Rule first, rationale second.** State the rule. Then a `**Why:**` block.
- **Inline rationale** — no separate decision log. Each standard file carries the full reasoning for the rule it enforces. When a rule reverses, update the file and note the change inline (`**Superseded:**` or `**History:**` footer). Git log is the durable audit trail.
- **No tutorials** — link to `wow-two-kb` if context is needed.
- **Verifiable rules only** — a human or CI can point at code and say "conforms" / "does not conform".
- **Cross-reference, don't duplicate** — if a rule lives in another standard, link it.

## Commit style

Conventional Commits. Title becomes the squashed commit message.

- `docs(scope): ...` — standards / README edits
- `chore(scope): ...` — tooling, config, repo meta

## Branch protection

- `main` requires PR + linear history + squash merge.
- Admins included (no bypass).
- Force push and branch deletion disabled.

## Repo invariants

- **Path stability.** `standards/`, `standards/engineering/`, and `standards/management/` are permanent paths. External references across the ecosystem depend on them. Reorganize *inside* these folders, never move them.
