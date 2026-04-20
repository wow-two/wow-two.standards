# ADR-0001: Adopt Architecture Decision Records

- **Status:** Accepted
- **Date:** 2026-04-20
- **Scope:** wow-two.standards (all orgs by reference)
- **Supersedes:** —

## Context

The ecosystem spans five GitHub orgs and will grow to ~50+ repos. Significant technical decisions (tokens, component philosophy, branching, versioning) are currently captured in chat transcripts, issue threads, or nowhere. Six months after a decision, the rationale is unrecoverable — commit messages rot, chat is unsearchable, issues close.

## Decision

Capture every significant technical decision as an ADR in `wow-two.standards/adr/`. Numbered sequentially, one decision per file, immutable once accepted.

## Alternatives considered

- **Inline in standards files** — rejected. Standards describe the rule; ADRs describe *why* the rule exists. Conflating them makes standards unreadable and ADR history un-queryable.
- **Separate repo per org** — rejected. Fragments the decision log across five URLs. Central ADR log mirrors central standards log.
- **GitHub Discussions or wiki** — rejected. Not versioned with the standards they govern; no PR review trail; no immutability guarantee.

## Consequences

- **Positive:** durable rationale, searchable history, PR review trail, stable URLs for citation from issues across all orgs.
- **Negative:** one more file per significant decision; contributors must learn the ADR format.
- **Follow-ups:** every `[DECISION]` issue in UI repo backlogs closes with an ADR file merged here.
