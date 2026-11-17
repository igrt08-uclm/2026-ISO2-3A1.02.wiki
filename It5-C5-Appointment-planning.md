# Iteration 5 · C5 Appointment planning

← [[It4 C4 Clinical orders]] · [[All iterations|Iterations]]

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C5 Appointment planning |
| **Use cases** | UC13 Manage the appointment schedule (FR13) · UC15 Manage waitlists, triage priority tiers and calendar openings (FR15) · UC14 Prepare the daily schedule and manage the worklists (FR14) |
| **Versions** | Planned: C5 1.0.0 (UC13) → 1.1.0 (UC15) → 1.2.0 (UC14) |
| **Dates** | Due 22/11/2026 · Milestone 3 |
| **Release** | v0.5.0 (pending) |
| **Effort** | Estimate with AI 32.6 h ([[Planification]]) |
| **Component issue** | [#138](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/138) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ⏳ | ⏳ | ⏳ | ⏳ |

## Requirements
The admissions staff turn the orders of the physicians into appointments: they book, reschedule and cancel them
(UC13), keep a waitlist ordered by priority tier to fill the slots that become free (UC15), and prepare the daily
schedule and the worklists of the medical staff (UC14). Filling an opening of the waitlist books the appointment
through UC13, so UC15 `<<include>>` UC13.

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-5.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-5.jpg" alt="Use case diagram of C5" width="800"/></a>

<sub>Click the image to open it at full size.</sub>

<sub>The diagram is in [#147](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/147), waiting for review.</sub>

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC13 Manage the appointment schedule | [#129](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/129) | [#130](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/130) | [#131](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/131) |
| UC15 Manage waitlists, triage priority tiers and calendar openings | [#132](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/132) | [#133](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/133) | [#134](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/134) |
| UC14 Prepare the daily schedule and manage the worklists | [#135](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/135) | [#136](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/136) | [#137](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/137) |

They are developed in this order, because UC15 and UC14 use the appointments of UC13. While C4 is not merged,
its scheduling needs are simulated (D-023).

## Analysis
*Pending.*

## Design
*Pending.*

## Implementation
*Pending.*

## Testing
*Pending.*

## Decisions and meetings
- **Meetings:** Meeting 9 (Sunday 22/11, end of Milestone 3).

← [[It4 C4 Clinical orders]] · [[All iterations|Iterations]]
