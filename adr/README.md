# Architecture Decision Records

Durable log of significant technical decisions across the WoW 2.0 ecosystem.

## Rules

- **Immutable once accepted.** Never edit an accepted ADR beyond typo fixes. To change a decision, write a new ADR with `Supersedes: NNNN` in the header.
- **One decision per ADR.** If a PR needs two decisions, it needs two ADRs.
- **Numbered sequentially.** `0001-*.md`, `0002-*.md`, gap-free.
- **Title = the decision, not the topic.** `0001-token-architecture-raw-plus-semantic.md`, not `0001-tokens.md`.

## Lifecycle

```
Proposed → Accepted    (merged PR)
         → Rejected    (closed PR, ADR kept for the log)
Accepted → Superseded  (later ADR supersedes it)
```

## Index

| # | Title | Status | Supersedes |
|---|---|---|---|
| — | — | — | — |

*(Update this table when ADRs are merged.)*

## Authoring

Copy [`template.md`](./template.md). Open PR titled `adr(scope): 0001 short decision`.
