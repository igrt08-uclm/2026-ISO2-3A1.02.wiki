# Meeting 11 – date to be confirmed

| | |
|---|---|
| **Date** | To be confirmed (proposed: Sunday, 6 December 2026, 12:00) |
| **Place** | Discord, *Meetings* voice channel |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | It8 and It9 (Milestones 5 and 6) |

*Agenda published before the meeting. The minutes will be written on this page after the meeting.*

## Agenda
1. **Milestone 5 (It8), due 6 December.** UC12 is merged on `develop` ([#339](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/339) and [#340](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/340), 3 December) and so are the patches [#300](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/300) (C2 1.1.4, in [#342](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/342)), [#301](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/301), [#302](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/302) and [#320](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/320), and D79 ([#319](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/319)). Pending: UC03 and UC05 (not started), the patches [#337](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/337) (C7) and [#338](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/338) (C2 1.1.5) for UC03, and the release `v0.8.0`.
2. **Milestones 6 and 7** (It9 and It10). The requirements of UC02, UC08, UC11, UC16 and UC21 are agreed ([#344](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/344)); the use case diagrams are in pull request [#345](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/345), ready for review. The read patches that they need are [#346](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/346) (C1), [#347](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/347) (C2), [#348](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/348) (C3), [#349](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/349) (C4), [#350](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/350) (C5) and [#351](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/351) (C7): confirm their versions and the order of the analysis, because Milestones 5 and 6 are both due on 6 December.
3. **Maintenance plan** ([#308](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/308), Adam):
   - Review of the plan ([#322](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/322), merged: `doc/maintenance-plan.md`).
   - Roles: who requests, accepts or rejects, plans and implements a change.
   - Impact and cost analysis, acceptance tests and documentation of each change.
   - What we record for each change: type, location, size, effort, root cause and lessons.
4. **Maintainability.** Indicators to report.
   - Maven report with PMD and SpotBugs ([#323](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/323), merged): `mvn -Pmaintenance clean verify`.
   - Unused code removed in C5 ([#324](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/324), merged): whether the versions of the changed modules are raised.
   - SpotBugs findings: 0 left. Duplicated code: 10 of 11 blocks removed ([#327](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/327) to [#330](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/330), merged); the block of C6 is pending after UC03 and UC05, and [#325](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/325) stays open for it.
5. **Proposed decision D-049, maintenance process:** points 3 and 4.
6. **Course guidelines document** (`doc/guidelines.md`, [#321](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/321), merged, with rule 24 of `AGENTS.md`, [#331](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/331)): agree to follow it.
7. **Final delivery (15 December).** Add the testing plan and the maintenance plan to It11 in [[Iterations]] and [[Traceability and releases]]; who writes the user manual.
8. **T2, testing part:** status of the pending steps and the ZIP ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166), 13 December).
9. Any other business and next meeting.
