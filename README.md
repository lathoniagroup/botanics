# botanics

Lathonia Botanics: sector workspace, open projects and tools.

| | |
|---|---|
| Sector | Botanics |
| Kind | sector |
| Default project type | `infrastructure-change` |
| Risk tier | high |
| Physical impact | yes |

## Systems in this repository

- `botanics.willow-structure`: Living willow structure
- `botanics.irrigation`: Irrigation

## What every pull request here must pass

- Environmental assessment (infrastructure-change)
- Licensed engineer sign-off (infrastructure-change)
- CAD models open and match the drawing register (hardware)
- Fits the Digital Twin (dimensions (hardware)
- Bill of materials and cost estimate (hardware)
- Test results attached (hardware)
- Return-to-safe-state plan (hardware)
- Independent safety review (hardware)
- Management approval to merge into the official line (hardware)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/botanics/security/advisories/new), never to an issue.
