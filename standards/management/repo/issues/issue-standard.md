# Issue Standard

**Status:** active

## Subject Philosophy

An issue is a record that documents the ask: current state, desired state, gap, constraints. The ask stops short of implementation — *how* belongs to whoever picks up the work, not the issue's author. Pull requests reference the issue; the issue does not reference, accommodate, or comply with any PR unless a concrete inconsistency surfaces, in which case the issue is updated, not the PR. The issue's value is that it survives the work — readable years later by someone reconstructing why this happened. Three properties shape every issue: **ask, not answer** — *what/why* lives here, *how* belongs in the PR; **self-contained at close** — links rot, paste essential context; **vocabulary continuity** — the type (`feat`/`fix`/`chore`) flows unchanged into branch, PR, merge commit.

## Scope

**Applies to:** every issue opened in a repository that adopts wow-two standards.

## Standard Specification

1. **MUST title the issue with imperative + sentence case, no type prefix, no issue number.**
   - *Example — good:* `Add config validation for empty connection strings`
   - *Example — bad:* `[feat] adds config validation` (type prefix; plural verb)
   - *Example — bad:* `Adding config validation` (gerund — not imperative)

2. **Body MUST contain these sections in order:** `Summary` (one-liner naming the outcome) · `Context` (current state and its consequences, not the solution) · `Goal` (outcome-focused end state, not specific files or paths) · `Acceptance` (observable, independently-checkable signals that the Goal is met). **MAY include** `References` *(when present, each link MUST state its relation: `{Relation}: {target}` — vocabulary `Parent` · `Related` · `Blocks` · `Blocked-by` · `See-also`; targets `#N`, `owner/repo#N`, or URL)*.

3. **MUST cover one coherent goal.** Split the issue if the goal fragments into independent outcomes.

4. **MUST NOT prescribe implementation.** *What/why* lives in the issue; *how* lives in the PR. Test: could two engineers solve this differently and both be correct?

5. **MUST be readable standalone at any future date.** Paste essential context into the body — chat threads and external docs rot.

6. **MUST carry exactly one type label** — `feat`, `fix`, or `chore` — matching the eventual branch, PR, and commit prefix per [`branching-standard`](../../../engineering/shared/branching-standard.md).

## Standard Decision Record

**Why this shape:** issues are read by three audiences — the implementer (to start), the reviewer (to verify), the archaeologist (years later) — and one body must serve all three. Predictable structure (Summary → Context → Goal → Acceptance) makes the issue scannable on boards yet substantive on close. Outcome-focused language survives implementation churn.

**Per item:**

- **Specification.1** — title is the issue's billboard; cluttering it with type prefixes (which live on labels) or issue numbers (which GitHub renders in UI) wastes prime real estate. Imperative + sentence case is the GitHub-canonical form. Rejected: brackets like `[feat]` — duplicates the label.
- **Specification.2** — section order forces *why* (Context) before *what* (Goal) before *how-we-verify* (Acceptance). Summary up front makes board scanning possible. References last because they're optional and supplementary; explicit relation vocabulary stops "see this thing" links from accumulating without context.
- **Specification.3** — one goal forces the issue to be a unit of work. Multi-goal issues fragment under review or paper over independent decisions. Rejected: "epics" as a separate type — adds taxonomy without solving the splitting problem.
- **Specification.4** — implementation belongs to the PR, not the issue. Prescribing files or APIs makes acceptance fragile and review redundant. The two-engineers test forces the right level of abstraction.
- **Specification.5** — chat threads and external docs rot. The archaeologist three years later doesn't have access to the Slack channel that explained the context. Paste it.
- **Specification.6** — the type label connects the issue to its branch, PR, and commit — the same-tag rule from `branching-standard`. Without the label, the work-category vocabulary breaks at the issue layer.

## Related Standards

- [`branching-standard`](../../../engineering/shared/branching-standard.md) — branch naming and the same-tag rule across issue · branch · PR · commit
- [`pr-standard`](../prs/pr-standard.md) — PR side of the same workflow
- [`commit-messages-standard`](../../../engineering/shared/commit-messages-standard.md) — commit subject and body rules
