# Iteration 4 · C4 Clinical orders

← [[It3 C3 Patients]] · [[Iterations|All iterations]] · [[It5 C5 Appointment planning]] →

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C4 Clinical orders |
| **Use cases** | UC06 Order a diagnostic procedure (FR06) · UC07 Order periodic follow-up procedures (FR07). UC08 comes in Iteration 9 |
| **Versions** | Planned: C4 1.0.0 (UC06) → 1.1.0 (UC07) |
| **Dates** | Due 22/11/2026 · Milestone 3 |
| **Release** | v0.4.0 (pending) |
| **Effort** | Estimate with AI 20.2 h ([[Planification]]) |
| **Component issue** | [#65](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/65) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ⏳ | ⏳ | ⏳ | ⏳ |

## Requirements
The physician orders diagnostic procedures and periodic follow-up procedures for an active patient. Every order
creates the scheduling needs that the admissions staff book in C5.

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-4.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-4.jpg" alt="Use case diagram of C4" width="750"/></a>

<sub>Click the image to open it at full size.</sub>

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC06 Order a diagnostic procedure | [#66](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/66) | [#67](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/67) | [#68](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/68) |
| UC07 Order periodic follow-up procedures | [#69](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/69) | [#70](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/70) | [#71](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/71) |

The two pending decisions of Requirements of [#65](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/65) are closed: orders cannot be edited or cancelled
([D-039](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md)), and a follow-up order generates the scheduling needs of the next 12 months ([D-040](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md)).

## Analysis
*Pending.*

## Design
*Pending.*

## Implementation
*Pending.*

## Testing
*Pending.*

## Decisions and meetings
- **Decisions of the iteration:** [D-039](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) and [D-040](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) ([#148](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/148)).
- **Meetings:** Meeting 9 (Sunday 22/11, end of Milestone 3).

← [[It3 C3 Patients]] · [[Iterations|All iterations]] · [[It5 C5 Appointment planning]] →
