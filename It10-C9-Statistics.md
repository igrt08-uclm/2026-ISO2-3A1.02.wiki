# Iteration 10 · C9 Statistics

← [[It9 C8 Notifications and C4 Orders]] · [[All iterations|Iterations]]

| | |
|---|---|
| **Phase** | Construction |
| **Components** | C9 Statistics |
| **Use cases** | UC11 Consult operational metrics about own orders (FR11) · UC16 Generate operational reports on schedule occupancy rates (FR16) · UC21 Generate global statistics and usage reports (FR21) |
| **Versions** | Planned: C9 1.0.0 (UC11) → 1.1.0 (UC16) → 1.2.0 (UC21) |
| **Dates** | Due 09/12/2026 · Milestone 7 |
| **Release** | Planned: `v0.10.0` |
| **Effort** | Estimate with AI 36.7 h ([[Planification]]) |
| **Component issue** | C9 [#287](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/287) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ⏳ | ⏳ | ⏳ | ⏳ |

## Requirements
The requirements of the three use cases were agreed on 03/12 by Requirements and the Coordinator, from the drafts and answers in each issue. The agreed scenarios and rules are in the description of each issue.

| Use case | Actor | Issue | Client | Server |
|---|---|---|---|---|
| UC11 Metrics about own orders | Physician | [#288](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/288) | [#289](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/289) | [#290](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/290) |
| UC16 Operational reports | Admissions staff | [#291](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/291) | [#292](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/292) | [#293](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/293) |
| UC21 Global statistics and usage reports | System administrator | [#294](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/294) | [#295](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/295) | [#296](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/296) |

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

The versions of the patches are proposed and the Coordinator confirms them (D-036).

## Analysis
Pending.

## Design
Pending.

## Implementation
Pending.

## Testing
Pending.

← [[It9 C8 Notifications and C4 Orders]] · [[All iterations|Iterations]]
