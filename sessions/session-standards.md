# Standards Work Session

*Last updated: 2026-04-28*

Context for working on standards in `wow-two.standards`. Bullet-dump of decisions and conventions established for this repo. To be restructured into proper sections later.

## Repo overview

- Single source of truth for engineering standards across the wow-two ecosystem
- Consumers: the wow-two SDK, the wow-two platforms themselves, and any team adopting wow-two
- Coverage: technical AND non-technical work
- Visitor flow: `README.md` → `CONTRIBUTING.md` → `standards/meta/standard-standard.md` → copy `standards/meta/standard-template.md`
- Repo layout:
  - `standards/engineering/` — how code is built
  - `standards/management/` — how work is organized
  - `standards/meta/` — how to write a standard (`standard-standard.md` + `standard-template.md`)
  - Domain folders may nest (e.g. `management/repo/issues/`)
- `standards/` is path-stable — external references depend on it (per `CONTRIBUTING.md` repo invariants)

## The three-layer model

- **Philosophy** = `## Subject Philosophy` section in each standard — intent-level. What the subject IS and what it is FOR
- **Standard** = `## Standard Specification` section — concrete, verifiable rules with RFC 2119 keywords
- **SDR** = `## Standard Decision Record` section — per-rule rationale: what was decided, what was rejected
- All three layers live in the SAME standard file (no separate philosophy folder, no separate decision log)

## Role of philosophy

- One narrative paragraph, ≤200 words
- Defines what the subject IS and what it is FOR
- Principles are named inline as the paragraph's closing thought: `**name** — gloss; **name** — gloss; ...`
- MUST NOT use RFC 2119 keywords (those belong in Specification)
- MUST NOT contain bulleted lists, sub-headings, or sub-blocks
- "Storytelling-then-principles" — narrative carries the IDEATION track; principles crystallize as the closing thought
- A separate `Conduct:` sub-block was considered and rejected — adds ceremony without clarity once the paragraph is written well
- Test for a good principle: it must be usable to reject at least one plausible alternative

## Role of standard (specification)

- Numbered list, RFC 2119 vocabulary (MUST · SHOULD · MAY)
- Each item independently verifiable — a reviewer can point at the work product (code, doc, process) and say conforms / doesn't
- "Work product" not "code" — standards apply to non-technical work too
- Examples MUST live inside the item they illustrate (good/bad pairs where useful)
- Items MAY be grouped under H3 sub-headings if the list grows long
- Numbering MUST run continuously across H3 groups (1, 2, 3 across groups, not 1.1, 1.2)
- Stable citation: `[topic-standard](url), Specification.N`

## Role of SDR

- Per-item rationale: what was decided, what was rejected
- "Why this shape" preamble at top, then per-item entries
- Format: `Specification.N — ...`
- SHOULD cover every non-obvious specification item
- Earns its keep when a reviewer asks "why this and not X?"
- The file must survive the third reader who wants to challenge it

## Role of the template

- Pure structural skeleton — paste-and-replace
- Embodies rules through structure; does NOT state rules
- Carries: section structure (H1, Status field, ordered sections, optional markers), placeholder content showing form, template-usage instructions ("replace placeholders", "delete optional sections that don't apply")
- Does NOT carry: rule statements, word limits, format constraints, pointers to the governing standard, publishing-mechanism notes, citation format, filename rules
- Concrete examples (button etc.) read as tutorial — avoid; use abstract placeholders
- Templates are downstream of standards, not peer documents — they don't link back

## File and naming conventions

- Standards: `{topic}-standard.md` — topic singular, lowercase, hyphenated
- Templates: `{topic}-template.md` — same convention
- File H1 mirrors filename: `# {Topic} Standard`
- Standards live under `standards/{domain}/...` — nesting allowed
- The template itself (`standard-template.md`) is exempt from filename match (it's not a standard)

## Section structure (canonical)

In order:

1. `# {Topic} Standard` (H1)
2. `**Status:**` field — values: `active` · `suspended` · `legacy`
3. `## Subject Philosophy`
4. `## Scope` with `**Applies to:** …`
5. `## Standard Specification` (optionally H3-grouped)
6. `## Standard Decision Record`
7. `## Compliance Verification` *(optional — include only if a check exists)*
8. `## Related Standards` *(optional — only ACTUAL standards; not templates, not README, not CONTRIBUTING)*

## Boundaries

- No tutorials — link to `wow-two-kb` if context is needed
- No version, changelog, supersession, or Owner metadata in-file — handled by the repo-wide publishing mechanism (deferred)
- Cross-reference sibling standards rather than duplicate rules
- One source per kind of fact
- Path stability — `standards/`, `standards/engineering/`, `standards/management/` are permanent

## Validation approach

- Self-conformance is the strongest test — does the file pass its own rules?
- Audit pattern: spec-by-spec table (Spec.N → test → result, ✅ / ⚠️ / ❌)
- The self-applying file (`standard-standard.md`) is the canary — friction in writing it surfaces real problems
- "Embodiment vs statement" — templates and structure embody; standards state in prose

## Decisions locked

- Three-layer model: philosophy / standard / SDR — adopted
- Conduct sub-block in Subject Philosophy: REJECTED
- "Related Standards" only lists actual standards (not templates, not README, not CONTRIBUTING)
- Template links back to its governing standard: REJECTED (templates stay unaware)
- Constraints/rules duplicated in template: REJECTED (template embodies, standard states)
- "code" → "work product" in verification language
- Status field stays mandatory even when only `active` is in real use
- "Citable / bounded / auditable" as the philosophical principles for what a standard IS
- "Document that standardizes" as the canonical opening frame
- Spec.1 of `standard-standard.md` mandates conformance to `standard-template.md` (one source for shape)
- H3 grouping with continuous numbering — encoded in template's example structure, allowed by Spec.5
- `Owner` field placement: belongs under Publishing mechanism in README (publishing service is what reliably assigns teams/people per standard or domain)
- CLAUDE.md infrastructure: stays a single file; no `.claude/rules/` folder yet — session file already covers the deeper-rules role
- Commit style for this repo: `feat / fix / chore` aligned with `branching-standard` (same tag across issue · branch · PR · commit)
- Branching-standard is the source of truth for the same-tag rule across artifacts

## Backlog (deferred — captured in README)

- **Foundation standards (priority):** backend · frontend · database · deployment · UI design
- **Publishing mechanism (deferred):**
  - Versioning scheme (repo-wide tags like `wow-two-standards 1.3`, not per-standard)
  - Reference format (`wow-two-standards 1.3 / dapper-standard, Specification.4`)
  - Auto-generated changelogs from git diff
  - Version notification for downstream repos
  - Consumer linking guide
  - "Citing standards" verb (`per`) and link format
- **Repo housekeeping:**
  - Migrate existing standards (`issue-standard`, `pr-standard`, `branching-standard`, `commit-messages-standard`) to current template
  - Add `Owner` field to standard header — once publishing service is ready (it's the system that reliably assigns teams/people per standard or domain)
- **README backlog item to relocate:** "Add `Owner` field" currently sits under Repo housekeeping; by the publishing-service logic, it belongs under Publishing mechanism

## Discovery and consumption

- Consumer cites: `[topic-standard](url), Specification.N`
- Contributor lands: README → CONTRIBUTING (Writing standards link) → `standard-standard.md` → copies template
- Validation happens against `standard-standard.md` (the rule source), not against the template
- The standard governs · the template demonstrates · the SDR justifies

## Working principles for this repo

- Rule-first, rationale-second
- Verifiable rules only — aspirational rules get cut
- No tutorials in standards
- Cross-reference, don't duplicate
- One standard per file
- Anchor stability — section heading anchors are part of the contract (e.g. `CONTRIBUTING.md#writing-standards`)
- Path stability — `standards/`, `standards/engineering/`, `standards/management/` permanent

## Open threads

- Migrate existing standards (`issue-standard`, `issue-template`, `pr-standard`, `branching-standard`, `commit-messages-standard`) to current `standard-standard.md` / `standard-template.md` shape — they predate the meta layer
- During migration of `branching-standard`: soften its SDR claim "same vocabulary across issue, branch, PR, commit" — commit-type vocabulary in CC is broader than branch-type vocabulary. Resolution adopted: `feat / fix / chore` is the same-tag rule across all four artifacts; SDR wording needs to reflect this without overstating
- First standard to complete: `issue-standard.md` (priority)

## When working in this repo

- Read this session file first for context
- For a new standard: copy `meta/standard-template.md`, replace placeholders, validate against `meta/standard-standard.md`
- For an audit: spec-by-spec self-conformance check
- For a migration: compare file structure to template, list gaps, propose changes before editing
- Never duplicate rules across standards — link instead
- Never write tutorials in standards — link to `wow-two-kb` instead
- Never carry version/changelog/supersession/Owner in-file
- Update this session file as decisions evolve
