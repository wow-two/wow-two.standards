# Commit Messages Standard

Two commit types exist under the squash model, governed differently.

## Squashed commit (on `main`)

Identical to the PR title + body. Governed entirely by the [PR standard](../../management/repo/prs/pr-standard.md). Conventional Commits; types: `feat` · `fix` · `chore`; imperative; sentence case after prefix.

## Pre-merge commit (on feature branch)

Subject only — no body.

- Imperative, concise (~50 chars, 72 max)
- Lowercase — matches the informal, ephemeral nature
- CC type prefix optional — use when it adds clarity

Examples:
- `add validation logic`
- `fix null check in parser`
- `refactor error handling`
- `feat: add useToggle hook`

## Rules

- No body on pre-merge commits. Non-obvious context belongs in the PR body (which becomes the squashed commit body) — not scattered across ephemeral commits.
- Never use bare placeholders: `wip`, `fix`, `typo`, `update`. Always state what.
- Never force-push to shared branches.
- Subject stays ≤72 chars — rephrase if longer.
- Past tense is wrong in all commits (`added X` → `add X`).

## SDR

**Why pre-merge commits are structured, not freeform:** feature branches can live for days. Bare `wip` gives no progress visibility. Subjects like `add validation` let authors and reviewers scan branch history at a glance. The cost (a few extra words) is trivial; the gain (branch legibility) compounds.

**Why lowercase on pre-merge vs sentence case on squashed:** formality matches permanence. Pre-merge commits are ephemeral (discarded by squash) and informal; lowercase suits them. Squashed commits live forever in `git log`; sentence case matches the polish expected of permanent records. The visual split (lowercase vs sentence case) also distinguishes temporary and permanent commits at a glance in tooling.

**Why no body on pre-merge:** most pre-merge commits are obvious from subject + diff. Body adds friction without value. Context-rich information belongs in the PR body (which becomes the squashed commit body), not scattered across ephemeral commits.
