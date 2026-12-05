# Software configuration management

## Branches and reviews

The project follows Git Flow. `develop` integrates work and `main` receives product releases. Both branches are protected and accept changes through pull requests (D-001, D-014).

| Branch | Purpose |
|---|---|
| `feature/UCxx-server`, `feature/UCxx-client` | One branch per use case sub-issue (D-015) |
| `feature/short-description` | Other tasks (D-015) |
| `bugfix/short-description` | Fixes based on `develop` (D-015) |
| `docs/short-description`, `ci/short-description` | Documentation and CI changes (D-048) |
| `release/x.y.z` | Release from `develop`, merged into `main` and `develop` (`AGENTS.md`, D-014) |
| `hotfix/x.y.z` | Urgent production fix, merged into `main` and `develop` (D-015) |

Another member approves each pull request. The Coordinator can approve and merge their own pull request with a green build. They record that exception in the pull request (D-001, D-038). All members keep write access. The ruleset for `feature/**`, `docs/**`, `ci/**` and `release/**` blocks deletion and force pushes (D-042).

Work pull requests target `develop`. Use `Refs #n` for the related issue. Use `Closes #n` only when the pull request completes the last RADIT checklist item. A standalone `docs/` or `ci/` pull request may omit the issue link (D-048).

## Versions

- The product version is in the parent `pom.xml`. Development versions carry `-SNAPSHOT`. Each product release has an annotated `vx.y.z` tag on `main` (`AGENTS.md`, D-014).
- Each client and server component submodule has its own SemVer version. It starts at `1.0.0` with its first use case. Raise MINOR for a new use case, PATCH for a fix and MAJOR for a breaking change. A use case that depends on another in the same iteration gets the higher version (D-014, D-021, D-032).
- Request changes to a finished component in an issue. The component owner approves the change and its pull request. Raise PATCH in the component's own branch and pull request. In `common`, adding compatible contracts raises MINOR. A breaking contract change raises MAJOR and needs its own decision (D-036).

## Configuration items

The configuration items are the code, Maven `pom.xml` files, repository documents and diagrams, and the wiki. The official diagrams are PlantUML files under `doc/use-cases/`, `doc/analysis/` and `doc/design/`. The responsible discipline reviews and approves them in pull requests (D-008, D-046).

Change `AGENTS.md`, `DECISIONS.md`, `agents/*.md` and the templates under `.github/` only on a `docs/` branch. In the component context file, change only the lines for your sub-issue (D-047, D-048).

## CI

GitHub Actions builds and tests pushes and pull requests to `main` and `develop`. Pull requests need a green build. JaCoCo checks at least 80 % line coverage and 70 % branch coverage in each module (D-001, D-016, D-033). CI also checks the branch name (D-048). For code changes, run the maintenance checks before opening the pull request (rule 24 of `AGENTS.md`).

## Decision owners

| Decision | Owner |
|---|---|
| Scope, priorities and acceptance criteria | Requirements and Analysis |
| Domain rules, public contracts, screen flows and user-facing text | Design |
| Internal implementation choices | Implementation |
| Test cases, seed data and expected results | Testing |
| Iterations, sub-issue scope, versions, branch bases, cross-component patches, CI and process rules | Coordinator |

The decision owners are listed in `AGENTS.md`. Structural changes need the member's approval, including Maven modules, worktrees, pom changes and CI workflow changes (rule 9). The member also authorizes changes to issues, milestones and wiki pages (rule 8).

Sources are the project rules, recorded decisions and maintenance plan. [AGENTS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/AGENTS.md), [DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md), [Maintenance plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/maintenance-plan.md)
