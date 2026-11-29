# Iteration 6 · C6 Patient portal

← [[It5 C5 Appointment planning]] · [[All iterations|Iterations]] · [[It7 C7 Execution and reports]] →

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C6 Patient portal |
| **Use cases** | UC01 View and manage own scheduled appointments (FR01) · UC04 Submit incident reports and satisfaction surveys (FR04). UC03 and UC05 come in Iteration 8 |
| **Versions** | Planned: C6 1.0.0 (UC01) → 1.1.0 (UC04) |
| **Dates** | Due 29/11/2026 · Milestone 4 |
| **Release** | v0.6.0 (pending) |
| **Effort** | Estimate with AI 23.0 h ([[Planification]]) |
| **Component issue** | [#186](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/186) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | 🔄 | 🔄 |

## Requirements
The patient sees their own scheduled appointments and confirms, cancels or asks to reschedule them (UC01); the
admissions staff do the rebooking in C5. The patient also sends incident reports on any of their appointments and
satisfaction surveys on past ones (UC04). Started in parallel with the end of Milestone 3, as agreed in
[[Meeting 9]] ([#179](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/179)).

The C6 use-case diagram was merged in [#211](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/211). The [PlantUML source](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/use-cases/C6-use-cases.puml) is available on `develop`, with a rendered PNG below.

![C6 use-case diagram](C6-use-cases.png)

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC01 View and manage own scheduled appointments | [#187](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/187) | [#188](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/188) | [#189](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/189) |
| UC04 Submit incident reports and satisfaction surveys | [#190](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/190) | [#191](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/191) | [#192](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/192) |

The assumptions of Requirements are in section 9 of [#186](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/186), and the questions left for Analysis and Design in its section 10.

## Analysis

Analysis of UC01 and UC04 was merged in [#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217). See [AN-C6-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/AN-C6-DECISIONS.md) for the analysis decisions and their background.

## Design
Design of UC01 and UC04 was merged in [#224](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/224). See the [design plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C6-design.md), [component context](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C6-context.md), [client diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C6-client-design.puml) and [server diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C6-server-design.puml). The design plan lists the cross-component code patches needed for implementation.

## Implementation
The server of UC01 ([#189](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/189)) was merged on 29/11 in [#257](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/257). The client ([#188](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/188)) is on [`feature/UC01-client`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/feature/UC01-client). UC04 has not started.

Patches of finished components (D-036), all merged on 29/11: C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)), C2 1.1.3 ([#254](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/254)), C4 1.1.1 ([#251](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/251)) and C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)).


## Testing
UC01 server: test design (46 cases) and JUnit tests merged in [#257](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/257); `server-c6-portal` 100 % of lines and branches. The tests of the client are on its branch, not merged yet.


## Decisions and meetings
- **Meetings:** [[Meeting 9]] (Sunday 22/11, the requirements of Milestone 4 start in parallel) · [[Meeting 10]] (Sunday 29/11, state of Milestone 4 and merge order of UC10 and UC01).

← [[It5 C5 Appointment planning]] · [[All iterations|Iterations]] · [[It7 C7 Execution and reports]] →
