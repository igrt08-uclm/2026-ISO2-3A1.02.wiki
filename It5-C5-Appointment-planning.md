# Iteration 5 · C5 Appointment planning

← [[It4 C4 Clinical orders]] · [[All iterations|Iterations]] · [[It6 C6 Patient portal]] →

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C5 Appointment planning |
| **Use cases** | UC13 Manage the appointment schedule (FR13) · UC15 Manage waitlists, triage priority tiers and calendar openings (FR15) · UC14 Prepare the daily schedule and manage the worklists (FR14) |
| **Versions** | C5 1.0.0 (UC13) → 1.1.0 (UC15) → 1.2.0 (UC14) |
| **Dates** | Due 22/11/2026 → **26/11/2026** · Milestone 3 |
| **Release** | [v0.5.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.5.0) (26/11/2026) |
| **Effort** | Estimate with AI 32.6 h · real 24 h so far ([[Planification]]) |
| **Component issue** | [#138](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/138) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

## Requirements
The admissions staff turn the orders of the physicians into appointments: they book, reschedule and cancel them
(UC13), keep a waitlist ordered by priority tier to fill the slots that become free (UC15), and prepare the daily
schedule and the worklists of the medical staff (UC14). Filling an opening of the waitlist books the appointment
through UC13, so UC15 `<<include>>` UC13.

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-5.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-5.jpg" alt="Use case diagram of C5" width="800"/></a>

<sub>Click the image to open it at full size.</sub>

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC13 Manage the appointment schedule | [#129](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/129) | [#130](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/130) | [#131](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/131) |
| UC15 Manage waitlists, triage priority tiers and calendar openings | [#132](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/132) | [#133](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/133) | [#134](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/134) |
| UC14 Prepare the daily schedule and manage the worklists | [#135](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/135) | [#136](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/136) | [#137](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/137) |

They are developed in this order, because UC15 and UC14 use the appointments of UC13. While C4 is not merged,
its scheduling needs are simulated (D-023).

## Analysis
Analysis decisions in [AN-C5-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C5-DECISIONS.md) ([#154](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/154)), with one sequence diagram per use case:
- UC13: [`UC13-manage-appointments-sequence.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC13-manage-appointments-sequence.puml)
- UC15: [`UC15-manage-waitlist-sequence.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC15-manage-waitlist-sequence.puml)
- UC14: [`UC14-daily-schedule-sequence.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC14-daily-schedule-sequence.puml)

## Design
Design class diagrams ([#169](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/169), [#201](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/201)), in PlantUML (D-046):
- **Server:** [`C5-server-design.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C5-server-design.puml) ([png](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C5-server-design.png))
- **Client:** [`C5-client-design.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C5-client-design.puml) ([png](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C5-client-design.png))
- **Shared contracts:** [`C5-common.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/common/C5-common.puml)

## Implementation
Merged on `develop`: UC13 server [#208](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/208) and client [#210](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/210); UC15 server [#236](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/236) and client [#237](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/237); UC14 server [#238](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/238) and client [#239](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/239). Released as v0.5.0 ([#241](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/241)).


## Testing
Published on [[Test Reports]] (`mvn clean verify site` on [#260](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/260), 29/11, with the later patches).

| Module | Tests | Lines | Branches |
|---|---:|---:|---:|
| `server/c5-appointments` | 227 | 98.7 % | 98.9 % |
| `client/c5-appointments` | 94 | 95.5 % | 86.0 % |


## Decisions and meetings
- **Meetings:** [[Meeting 9]] (Sunday 22/11, end of Milestone 3).

← [[It4 C4 Clinical orders]] · [[All iterations|Iterations]] · [[It6 C6 Patient portal]] →
