# wow-two.standards — Claude rules

## What this repo is

Single source of truth for engineering standards across wow-two ecosystem development.

## Lazy loading

- Do NOT pre-read or scan files at conversation start
- Open a file only when the current task requires it
- The pointers below are a **lookup table**, not a reading list

## Where to start

- [`sessions/session-standards.md`](./sessions/session-standards.md) — read first when resuming standards work; carries decisions locked, working principles, and the three-layer model in detail
- [`standards/meta/standard-standard.md`](./standards/meta/standard-standard.md) — what every standard must contain
- [`standards/meta/standard-template.md`](./standards/meta/standard-template.md) — paste-and-replace skeleton for new standards

## Repo layout

- `standards/engineering/` — how code is built
- `standards/management/` — how work is organized
- `standards/meta/` — how to write a standard

Domain folders may nest (e.g. `standards/management/repo/issues/`).

## When working here

- **Three layers in every standard.** Subject Philosophy (intent) · Standard Specification (verifiable rules with RFC 2119 keywords) · Standard Decision Record (per-rule rationale). All in the same file.
- **No tutorials** — link to `wow-two-kb` for context.
- **Cross-reference, don't duplicate.** If a rule lives in another standard, link it.
- **Verifiable rules only** — aspirational rules get cut.
- **One standard per file.**

## When working in OTHER wow-two repos

- Link to this repo for any rule, don't copy-paste.
- If you find a duplicated rule across repos, propose moving it here.

## Commit style

Conventional Commits. See [`CONTRIBUTING.md`](./CONTRIBUTING.md#commit-style) for this repo's prefix rules.
