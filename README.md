# wow-two.standards

Single source of truth for engineering standards across wow-two ecosystem development.

## Contents

- `standards/engineering/` — how code is built
- `standards/management/` — how work is organized

## Backlog

### Foundation standards (priority)

Establish v1 fundamentals across all 5 domains:

- Backend
- Frontend
- Database
- Deployment
- UI design

### Publishing mechanism (deferred)

Tasks:

- Define release versioning scheme — repo-wide tags (e.g., `wow-two-standards 1.3`), not per-standard
- Reference format for consumers (e.g., `wow-two-standards 1.3 / dapper-standard, Specification.4`)
- Auto-generated changelogs from git diff between releases
- Version notification mechanism for downstream repos (subscribe → notified on bump)
- Consumer linking guide — how to reference a standard from another repo
- "Citing standards" section (verb `per`, link on standard name) — e.g., `Adds Dapper layer per [dapper-standard](url), Specification.3.`
- `Owner` field for routing — introduced and managed by the publishing service; assigns teams/people per standard or domain

### Repo housekeeping

- Migrate existing standards (`issue-standard`, `pr-standard`, `branching-standard`, `commit-messages-standard`) to current `meta/standard-template.md`

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). Every change lands via PR.
