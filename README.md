# wow-two.standards

Single source of truth for engineering standards across wow-two ecosystem development.

## Contents

All standards live under `standards/`. Root is reserved for repo meta.

- `standards/engineering/` — how code is built
  - `shared/` · `backend/dotnet/` · `frontend/react/`
- `standards/management/` — how work is organized
  - `repo/issues/` · `repo/prs/` · `repo/milestones/` · `repo/projects/` · `repo/labels/`

Empty scaffolds — standards land via issues and PRs.

## Linking from another repo

Reference the file, never copy its content:

```markdown
See [engineering/shared/branching](https://github.com/wow-two/wow-two.standards/blob/main/standards/engineering/shared/branching.md).
```

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). Every change lands via PR.
