# PR Standard

## Standard

**Title:** Conventional Commits — `{type}(scope)?: {imperative description in sentence case}`. Types: `feat` · `fix` · `chore`. No issue number.

**Body, in order:**

1. **Closes** — bullets: `- Closes #N` (one per closed issue; required)
2. **Summary** — 2–3 noun-phrase bullets of what was done
3. **Acceptance** — checkboxes mirroring the issue's acceptance criteria
4. **Self-review** — standard author-hygiene checklist
5. **Verification** — *optional*. Proof log: steps, commands, screenshots
6. **Breaking changes** — *optional*. Migration notes if any
7. **References** — *optional*. Flat list of related links, each prefixed with relation
8. **Notes** — *optional*. Call-outs, open questions, deferred work

**Reference format** (in the References section): `{Relation}: {target}`. Vocabulary: `Parent`, `Related`, `Blocks`, `Blocked-by`, `See-also`, `Refs` (non-closing mention). Targets: `#N`, `owner/repo#N`, or URL.

## Rules

- Every PR closes at least one issue via `Closes #N`. Multiple closes allowed — one bullet per issue.
- Squash merge only (enforced by repo settings + ruleset).
- Feature-branch commits are ungoverned — see [commit messages standard](../../../engineering/shared/commit-messages-standard.md).
- Labels (not the PR type) convey nature-of-change: `docs`, `refactor`, `config`, `ci`, etc.

## SDR

**Why CC on PR title:** enforced by CI, compatible with downstream tooling (commitlint, Changesets). Becomes the squashed commit message on `main`.

**Why `Closes #N` mandatory:** auto-closes the issue on merge. Prevents orphaned issues. One-to-one issue↔PR mapping is enforced.

**Why no issue number in title:** GitHub appends `(#PR)` on squash automatically — the PR number links to the PR body, which links to the issue. Triple redundancy of numbers isn't useful.

**Why labels for nature-of-change:** PR type (`feat`/`fix`/`chore`) describes work-category. Labels describe the orthogonal "what kind of change" dimension. Separating them keeps both vocabularies simple.

**Why imperative mood:** PR title becomes the squashed commit message on `main` — `git log` entries conventionally read in imperative ("add X", not "adds X" or "added X"). Matches Git's documented convention, ~90% of OSS projects, and every CC example. Reviewer reads it as *"[If merged, ] add X"*.

**Why sentence case after the type prefix:** issue titles, PR bodies, issue bodies, and general prose across wow-two all use sentence case. First-word capitalization keeps the system internally consistent — only types, slugs, and identifiers stay lowercase.

See [`pr-template.md`](./pr-template.md) for the skeleton *(to be added)*.
