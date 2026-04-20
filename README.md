# wow-two.standards

Enforceable engineering standards for the WoW 2.0 ecosystem.

> **Scope:** Rules, not teaching. What to do, and why — nothing about *how the terminology works*. Learning material lives in `wow-two-kb`.
>
> **Audience:** Every contributor (human or AI) working on any repo across the `wow-two`, `wow-two-sdk`, `wow-two-platform`, `wow-two-kb`, and `wow-two-apps` orgs.

---

## How to use this repo

- **Writing code in any wow-two repo?** Conform to the standards in [`standards/`](./standards).
- **Proposing a new library, architecture, or tooling choice?** Open a PR adding an ADR in [`adr/`](./adr).
- **Bootstrapping a new repo?** Follow the relevant playbook in [`playbooks/`](./playbooks).
- **Linking from an issue or PR?** Link the specific file + line — e.g. `standards/repo-bootstrap.md#ci-workflows`. Never paste the content.

---

## Layout

```
standards/    ← Enforceable rules. Single source of truth for every repo.
playbooks/    ← End-to-end setup recipes per repo type (npm lib, .NET lib, etc.).
adr/          ← Architecture Decision Records. Immutable once accepted.
```

---

## Standards (planned)

Each file = one enforceable standard. Issues track authoring.

| File | Covers |
|---|---|
| `repo-bootstrap.md` | Baseline files, scripts, config every new repo must have |
| `branching.md` | GitHub Flow, branch naming, protection settings |
| `commits-and-prs.md` | Conventional Commits, PR titles, squash merge policy |
| `ci-workflows.md` | Canonical `ci.yml` + `release.yml` |
| `changesets.md` | Changesets config, snapshot/preview flow |
| `commitlint.md` | Shared commitlint config |
| `versioning.md` | SemVer rules, breaking-change policy per layer |
| `licensing.md` | MIT everywhere; exceptions process |
| `claude-md.md` | Per-repo-type CLAUDE.md templates |
| `readme.md` | Required README sections for libs vs apps vs kb |

---

## Playbooks (planned)

Step-by-step recipes combining multiple standards into a single onboarding path.

| File | Covers |
|---|---|
| `npm-library.md` | Bootstrap → publish → maintain for `wow-two-sdk.*` npm repos |
| `dotnet-library.md` | Same for NuGet-published .NET repos |
| `kb-module.md` | Bootstrap for `wow-two-kb.*` learning modules |

---

## ADRs

See [`adr/README.md`](./adr/README.md). ADRs capture *why* a standard exists. Once accepted, an ADR is immutable — supersede with a new one, never edit.

---

## Governance

- Every change lands via PR. No direct pushes to `main`.
- Standards changes require an ADR if the rationale isn't already captured elsewhere.
- ADRs are append-only. Lifecycle: `Proposed` → `Accepted` / `Rejected` → `Superseded` (by a later ADR).
- See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the PR flow.

---

## Related

- `wow-two.refinement` — vision, state, roadmap context
- `wow-two.roadmap` — milestones and timing
- `wow-two-ws` — workspace operator config (scripts, clone tooling)
