# wow-two.standards — Claude rules

## What this repo is

The enforceable standards + ADR log for the WoW 2.0 ecosystem. Not teaching material, not a handbook — rules only, with rationale.

## When working here

- **Standards files** (`standards/*.md`): rule first, `**Why:**` second. No tutorials. Every rule must be verifiable.
- **ADRs** (`adr/*.md`): use `adr/template.md`. Number sequentially. Never edit an accepted ADR — supersede with a new one.
- **Playbooks** (`playbooks/*.md`): sequence links into `standards/`. Do not inline rule content.

## When working in OTHER wow-two repos

- Link to this repo for any rule, don't copy-paste.
- If you find a duplicated rule across repos, propose moving it here.
- If you make a non-obvious decision, open an ADR PR here *before* or *alongside* the code change.

## Commit style

Conventional Commits. `docs:`, `adr:`, `chore:` only — no `feat:`/`fix:` (this repo ships no code).
