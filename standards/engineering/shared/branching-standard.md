# Branching Standard

## Standard

`{type}/{short-kebab}` where `type` ∈ `feat` · `fix` · `chore`.

**Types:**

- **`feat/`** — building a new capability (feature, new standard, new automation)
- **`fix/`** — fixing broken or incorrect behavior
- **`chore/`** — maintenance, config, infra, docs-as-work

## Rules

- Lowercase, kebab-case, no nested slashes beyond `{type}/`
- No issue number in the branch name — issue is linked via PR body
- Short-lived — auto-deleted on merge
- Nature of the change (`docs`, `refactor`, `config`, `ci`, etc.) lives in **labels**, not in the type

## SDR

**Why `feat`/`fix`/`chore` (CC-compliant):** matches PR type and issue type. Same vocabulary across issue, branch, PR, commit. Conventional Commits compliance means no custom tooling config for commitlint, semantic-release, Changesets.

**Why labels carry nature-of-change:** three types are enough for work-category (feat/fix/chore). Labels add the orthogonal "what kind of change" dimension (docs, config, refactor, ci, etc.) without exploding the type vocabulary.

**Why no issue number in branch:** branches are ephemeral; issue linkage happens in the PR body. Keeping branch names short and description-focused.

**Why distribution varies per repo:** a docs-focused repo naturally uses `chore/` exclusively. A product repo mixes all three. Grammar is constant; usage reflects the repo's nature.
