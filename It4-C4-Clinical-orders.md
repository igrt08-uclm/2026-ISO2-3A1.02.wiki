# Iteration 4 · C4 Clinical orders

← [[It3 C3 Patients]] · [[All iterations|Iterations]] · [[It5 C5 Appointment planning]] →

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C4 Clinical orders |
| **Use cases** | UC06 Order a diagnostic procedure (FR06) · UC07 Order periodic follow-up procedures (FR07). UC08 comes in Iteration 9 |
| **Versions** | C4 1.0.0 (UC06) → 1.1.0 (UC07) |
| **Dates** | Due 22/11/2026 · Milestone 3 |
| **Release** | [v0.4.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.4.0) ([#234](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/234)), 26/11/2026 (Madrid time) |
| **Effort** | Estimate with AI 20.2 h · real 22.08 h ([[Planification]]) |
| **Component issue** | [#65](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/65) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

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
Analysis decisions in [AN-C4-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C4-DECISIONS.md) ([#152](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/152), moved to `doc/` in [#167](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/167)), with one sequence diagram per use case:
- UC06: [`UC06-order-procedure-sequence.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC06-order-procedure-sequence.puml)
- UC07: [`UC07-order-followup-sequence.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC07-order-followup-sequence.puml)

The physician who asked for an order is recorded (AN-C4 D31, approved in [[Meeting 9]]); the change is [#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178), closed after [#314](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/314).

## Design
Design class diagrams ([#168](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/168), [#201](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/201)), in PlantUML (D-046):
- **Server:** [`C4-server-design.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C4-server-design.puml) ([png](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C4-server-design.png))
- **Client:** [`C4-client-design.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C4-client-design.puml) ([png](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C4-client-design.png))
- **Shared contracts:** [`C4-common.puml`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/common/C4-common.puml)

## Implementation
Merged on `develop`: UC06 server [#202](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/202) and client [#204](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/204); UC07 server [#205](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/205) and client [#207](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/207); later fixes in [#226](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/226) to [#228](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/228). Released as v0.4.0 ([#234](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/234)).


## Testing
Test design and JUnit tests of the server in [#222](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/222) (UC06) and [#206](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/206) (UC07).

Published on [[Test Reports]] (`mvn clean verify site` on [#260](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/260), 29/11, with the later patches).

| Module | Tests | Lines | Branches |
|---|---:|---:|---:|
| `server/c4-orders` | 167 | 98.4 % | 100 % |
| `client/c4-orders` | 115 | 100 % | 98.8 % |


## Decisions and meetings
- **Decisions of the iteration:** [D-039](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) and [D-040](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) ([#148](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/148)).
- **Meetings:** [[Meeting 9]] (Sunday 22/11, end of Milestone 3) · [[Meeting 10]] (Sunday 29/11, the documents of #178).

← [[It3 C3 Patients]] · [[All iterations|Iterations]] · [[It5 C5 Appointment planning]] →
