# Contributing

## Flow

1. Open an issue describing the proposed standard, ADR, or playbook change.
2. Branch from `main`: `docs/{scope}-{short-kebab}` or `adr/{nnnn}-{slug}`.
3. Write the change. One standard or ADR per PR.
4. Open PR. Title is a Conventional Commit — `docs: ...`, `adr: ...`, `chore: ...`.
5. Squash-merge once approved. Delete the branch.

## Writing standards

- State the rule first. Rationale second (`**Why:**` block).
- No tutorials, no terminology primers — link to `wow-two-kb` if context is needed.
- Every rule must be verifiable: a human or CI can point at code and say "conforms" / "does not conform".
- Cross-reference other standards by relative path.

## Writing ADRs

- Copy [`adr/template.md`](./adr/template.md), number sequentially.
- One decision per ADR. Keep to ~1 page.
- Once `Status: Accepted`, the file is immutable. Typos aside, changes require a new ADR with `Supersedes: NNNN`.

## Commit style

Conventional Commits. Title becomes the squashed commit message.

- `docs(scope): ...` — standards / playbooks / README edits
- `adr(scope): ...` — new or superseding ADRs
- `chore(scope): ...` — tooling, config, repo meta

## Branch protection

- `main` requires PR + linear history + squash merge.
- Admins included (no bypass).
- Force push and branch deletion disabled.
