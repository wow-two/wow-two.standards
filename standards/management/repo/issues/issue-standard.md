# Issue Standard

## Standard

**Title:** imperative, sentence case, no type prefix, no issue number.

**Body, in order:**

1. **Summary** — one-liner
2. **Context** — current state and its consequences
3. **Goal** — outcome-focused end state
4. **Acceptance** — observable signals
5. **References** — *optional*. Related issues, parent, external links.

## Rules

- **Outcome, not deliverables.** Goal and Acceptance describe observable outcomes, never specific files, paths, or implementation choices.
- **One issue = one coherent goal.** Split the issue if the goal fragments into independent outcomes.
- **Every reference states its relation.** Format: `{Relation}: {target}`. Vocabulary: `Parent`, `Related`, `Blocks`, `Blocked-by`, `See-also`. Targets: `#N`, `owner/repo#N`, or URL.

## SDR

**Why this shape:** forces WHY (Context) before WHAT (Goal) before HOW-we-verify (Acceptance). Summary up front makes issues scannable on boards.

**Per section:**

- **Summary** — dense one-liner for board-level scanning
- **Context** — preserves the "why" for readers six months out; without it, issues become inscrutable
- **Goal** — separates desired outcome from current state; frames discussion
- **Acceptance** — operationalizes the Goal; without it, closure is subjective
- **References** — captures relationships (parent, dupes, external) without cluttering the body

**Why outcome over deliverables:** implementations change; observable outcomes hold. Fixating on file paths makes acceptance fragile.

**Why no type prefix in title:** the title's job is to state the goal. Type is metadata — it belongs on labels and branches, not inside the title.

See [`issue-template.md`](./issue-template.md) for the skeleton.
