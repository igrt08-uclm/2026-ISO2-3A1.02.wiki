# Iteration 10 · C9 Statistics

← [[It9 C8 Notifications and C4 Orders]] · [[All iterations|Iterations]]

| | |
|---|---|
| **Phase** | Construction |
| **Components** | C9 Statistics |
| **Use cases** | ✅ UC11 Consult operational metrics about own orders (FR11) · ✅ UC16 Generate operational reports on schedule occupancy rates (FR16) · ✅ UC21 Generate global statistics and usage reports (FR21) |
| **Versions in `v0.10.0`** | C9 `1.2.0` (server and client). |
| **Dates** | Due 09/12/2026 · Milestone 7 |
| **Release** | [v0.10.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.10.0), published on 05/12/2026 ([PR #402](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/402)). |
| **Effort** | Estimate with AI 36.7 h · confirmed 37 h ([[Planification]]) |
| **Component issue** | C9 [#287](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/287) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

## Requirements
The requirements of the three use cases were agreed on 03/12 by Requirements and the Coordinator, from the drafts and answers in each issue. The agreed scenarios and rules are in the description of each issue.

| Use case | Actor | Issue | Client | Server |
|---|---|---|---|---|
| ✅ UC11 Metrics about own orders | Physician | [#288](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/288) | [#289](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/289) | [#290](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/290) |
| ✅ UC16 Operational reports | Admissions staff | [#291](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/291) | [#292](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/292) | [#293](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/293) |
| ✅ UC21 Global statistics and usage reports | System administrator | [#294](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/294) | [#295](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/295) | [#296](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/296) |

The three use cases only read existing data and share the same definitions (agreed on 03/12):
- **Waiting time:** from the creation of the order to the **start of its appointment**, as average, minimum and maximum. C5 does not store when an appointment was booked or cancelled, and no patch to store it was asked for.
- **Cancellations:** counted by state, in the period of the date of the cancelled appointment.
- **Occupancy** (UC16) and **resource utilisation** (UC11): booked time over the time offered by the schedules of the rooms.
- **Follow-up adherence** (UC11): share of the scheduling needs of the follow-up orders whose appointment was executed.
- UC21 shows totals only (patients, orders, appointments by state, executed procedures, validated reports, logins and actions per role), never data of a patient or a user. Nothing is stored and nothing is exported to a file: the figures are shown on the screen.

The use case diagram is on `develop`, merged in [#345](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/345): [C9](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/use-cases/C9-use-cases.puml).

Patches of finished components that these use cases need (D-036). They say what must be readable and by whom; Design proposes the contracts:

| Patch | Needed by | Issue |
|---|---|---|
| C1 1.2.6: permissions `CONSULT_OWN_METRICS`, `GENERATE_REPORTS` and `GENERATE_STATISTICS` (one single patch) | UC11, UC16, UC21 | [#346](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/346) |
| C2 1.1.6: schedules and test types without `CONFIGURE_SYSTEM` | UC11, UC16 | [#347](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/347) |
| C3 1.1.1: number of active and inactive patients | UC21 | [#348](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/348) |
| C4 1.1.4: orders and scheduling needs of a period | UC11, UC16, UC21 | [#349](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/349) |
| C5 1.2.3: appointments of a period | UC11, UC16, UC21 | [#350](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/350) |
| C7 1.1.2: number of validated reports of a period | UC21 | [#351](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/351) |

The release versions are recorded in [[Traceability and releases]] (D-036).

## Analysis
Merged in `develop` (decisions D83 to D95 and the class diagram of C1 to C9, [#360](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/360)).

Diagrams and decisions:
- [Analysis class diagram of C1 to C9](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/analysis-class-diagram.puml)
- Sequence diagrams: [UC11](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC11-own-metrics-sequence.puml), [UC16](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC16-operational-reports-sequence.puml) and [UC21](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC21-global-statistics-sequence.puml)
- [Decisions of the analysis of C9](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/AN-C9-DECISIONS.md)

## Design
The C9 diagrams cover UC11 and UC16 ([#361](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/361)) and UC21 ([#368](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/368)).

Diagrams of C9:
- Client: [diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C9-client-design.png) ([PlantUML source](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C9-client-design.puml))
- Server: [diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C9-server-design.png) ([PlantUML source](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C9-server-design.puml))
- Shared contracts and domain in `common`: [C9-common.puml](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/common/C9-common.puml)
- C8, for the notifications: [client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C8-client-design.png), [server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C8-server-design.png) and [common](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/common/C8-common.puml)

## Implementation
The six patches above merged in [#371](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/371) (C1), [#372](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/372) (C2), [#377](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/377) (C3), [#373](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/373) (C4), [#374](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/374) (C5) and [#376](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/376) (C7).

- **UC11 server (C9 1.0.0):** pull request [#381](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/381) merged into `develop`. The new `c9-statistics` module shows physicians their own metrics (orders, waiting time, resource use and follow-up adherence).
- **UC16 and UC21 servers (C9 1.1.0 and 1.2.0):** pull requests [#384](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/384) and [#385](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/385) merged into `develop`.
- **Client:** All three screens merged into `develop` on 5 December 2026. The `client/c9-statistics` module provides `IU_OwnMetrics` ([#388](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/388)), `IU_OperationalReports` ([#389](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/389)) and `IU_GlobalStatistics` ([#390](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/390)). [#390](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/390) also adds the three welcome buttons (*My Order Metrics*, *Operational Reports*, *Global Statistics*, each with its permission) and the wiring of the three services in the client `Main`, per the decision of Javier.
- The SpotBugs rule for `GlobalStatisticsReport` and the shared C9 screen parts were fixed in [#394](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/394) and [#395](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/395), both merged on 5 December 2026. `Main` is excluded from the JaCoCo check of `client-c1-access` because it builds the window and wires the services ([#390](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/390)). The C1 client is `1.2.25` in `v0.10.0`.

The team corrected the *My Order Metrics* shortcut in [#393](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/393) and the *Global Statistics* button label in [#400](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/400).

## Testing

The team released these changes in [v0.10.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.10.0). The final regression run passed all 2,743 tests across the project. [[Test Reports]] gives the results by module. The [[Requirements traceability matrix]] links the tests for each use case.

The test tables of UC11, UC16 and UC21 (server: TC11S/TC11K, TC16S, TC21S; client: TC11C, TC16C, TC21C; welcome buttons: TC11W, TC16W, TC21W) were written by Requirements and confirmed by Testing. The JUnit tests are written from them before the code (rule 17): 15 for `IU_OwnMetrics`, 18 for `IU_OperationalReports`, 15 for `IU_GlobalStatistics` and 12 for the welcome buttons, all green.

← [[It9 C8 Notifications and C4 Orders]] · [[All iterations|Iterations]]
