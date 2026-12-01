# Iteration 8 · C6 Patient portal and C3 Patients

← [[It7 C7 Execution and reports]] · [[All iterations|Iterations]]

| | |
|---|---|
| **Phase** | Construction |
| **Components** | C6 Patient portal (part 2) · C3 Patients (discharge) |
| **Use cases** | UC03 Consult the history of own completed diagnostic procedures (FR03) · UC05 Consult clinical guidelines and scheduling information for follow-up examinations (FR05) · UC12 Manage patient demographic data, discharge (FR12) |
| **Versions** | Planned: C6 1.2.0 (UC03) → 1.3.0 (UC05) · C3 1.1.0 (UC12 discharge) |
| **Dates** | Due 06/12/2026 · Milestone 5 |
| **Release** | Planned: `v0.8.0` |
| **Effort** | Estimate with AI 30.3 h ([[Planification]]) |
| **Component issues** | C6 [#186](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/186) · C3 [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ⏳ | ⏳ |

## Requirements
The requirements of the three use cases were agreed on 30/11 by Requirements and the Coordinator; the scenarios are in each issue.
The patient consults the history of their completed procedures, with their reports and images (UC03), and the clinical
guidelines and dates of their follow-up examinations (UC05). The admissions staff discharge a patient, which
deactivates the record and cancels the scheduled appointments (UC12, D-024).

The use-case diagram of C6 with UC03 and UC05 was updated in [#297](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/297) ([PlantUML source](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/use-cases/C6-use-cases.puml)).

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC03 History of own completed procedures | [#274](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/274) | [#275](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/275) | [#276](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/276) |
| UC05 Clinical guidelines and follow-ups | [#277](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/277) | [#278](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/278) | [#279](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/279) |
| UC12 Discharge of a patient | [#280](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/280) | [#281](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/281) | [#282](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/282) |

Patches of finished components that these use cases need (D-036):

| Patch | Needed by | Issue |
|---|---|---|
| C2 1.1.4: clinical guidelines of each test type | UC05 | [#300](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/300) |
| C4 1.1.2: read the follow-ups of a patient | UC05 | [#320](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/320) |
| C4 1.1.3: cancel the pending scheduling needs of a discharged patient | UC12 | [#301](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/301) |
| C5 1.2.2: cancel the appointments and waitlist entries of a discharged patient (version to be confirmed) | UC12 | [#302](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/302) |

## Analysis
Analysis of UC03 and UC05 was merged in [#315](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/315) and of the discharge of UC12 in [#316](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/316), both on 30/11. See [AN-C6-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/AN-C6-DECISIONS.md) (D68–D75) and [AN-C2-C3-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C2-C3-DECISIONS.md) (D76–D80), with the sequence diagrams of [UC03](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC03-procedure-history-sequence.puml), [UC05](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC05-follow-up-guidelines-sequence.puml) and [UC12](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC12-manage-patients-sequence.puml). In the same iteration, [#314](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/314) recorded in the analysis of C4 the physician who asks for each order ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178), AN-C4 D31).

## Design
Design of UC03 and UC05 was merged in [#317](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/317) ([design plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C6-design.md), C6 [client diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C6-client-design.png) and [server diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C6-server-design.png)) and design of the discharge of UC12 in [#318](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/318) ([design plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C3-design.md), C3 [client diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C3-client-design.png) and [server diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C3-server-design.png)), both on 30/11. The contracts that the discharge needs from C4 and C5 are in their diagrams.

Open points:
- The read that UC03 needs from C7 and the imaging contract of C2 still need their patch issues and the approval of each owner (D-036); see the review of [#317](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/317). For the imaging contract, a separate C2 1.1.5 patch was proposed in [#300](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/300).

Requirements answered on 01/12 that a reschedule request does not change when a discharge cancels its appointment (AN-C2-C3 D79, [#319](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/319)).

## Implementation
In progress: the C4 patch [#320](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/320) is on the branch [`feature/C4-patch-1.1.2`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/feature/C4-patch-1.1.2), reviewed on 01/12 and passed to Testing; it has no pull request yet. The rest is pending.

## Testing
Pending.

← [[It7 C7 Execution and reports]] · [[All iterations|Iterations]]
