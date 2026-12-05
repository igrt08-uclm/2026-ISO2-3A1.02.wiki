# Iteration 8 · C6 Patient portal and C3 Patients

← [[It7 C7 Execution and reports]] · [[All iterations|Iterations]]

| | |
|---|---|
| **Phase** | Construction |
| **Components** | C6 Patient portal (part 2) · C3 Patients (discharge) |
| **Use cases** | UC03 Consult the history of own completed diagnostic procedures (FR03) · UC05 Consult clinical guidelines and scheduling information for follow-up examinations (FR05) · UC12 Manage patient demographic data, discharge (FR12) |
| **Versions** | C3 1.1.0 (UC12 discharge, `1.1.0-SNAPSHOT` on `develop` since 3/12) · planned: C6 1.2.0 (UC03) → 1.3.0 (UC05) |
| **Dates** | Due 06/12/2026 · Milestone 5 |
| **Release** | Planned: `v0.8.0` |
| **Effort** | Estimate with AI 30.3 h ([[Planification]]) |
| **Component issues** | C6 [#186](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/186) · C3 [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | 🔄 | 🔄 |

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

| Patch | Needed by | Issue | State |
|---|---|---|---|
| C2 1.1.4: clinical guidelines of each test type | UC05 | [#300](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/300) | Merged in [#342](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/342) (3/12); the issue is still open |
| C4 1.1.2: read the follow-ups of a patient | UC05 | [#320](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/320) | Merged in [#332](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/332) (1/12) |
| C4 1.1.3: cancel the pending scheduling needs of a discharged patient | UC12 | [#301](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/301) | Merged in [#334](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/334) (2/12; version provisional until the Coordinator confirms it) |
| C5 1.2.2: cancel the appointments and waitlist entries of a discharged patient | UC12 | [#302](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/302) | Merged in [#335](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/335) (2/12; version provisional until the Coordinator confirms it) |
| C7 1.1.1: patient read service for performed procedures, validated reports and studies | UC03 | [#337](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/337) | Open, pending approval of the owner of C7 |
| C2 1.1.5: internal imaging reader for validated reports | UC03 | [#338](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/338) | Open, pending approval of the owner of C2 (depends on the merge order with [#300](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/300)) |

## Analysis
Analysis of UC03 and UC05 was merged in [#315](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/315) and of the discharge of UC12 in [#316](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/316), both on 30/11. See [AN-C6-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/AN-C6-DECISIONS.md) (D68–D75) and [AN-C2-C3-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C2-C3-DECISIONS.md) (D76–D80), with the sequence diagrams of [UC03](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC03-procedure-history-sequence.puml), [UC05](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC05-follow-up-guidelines-sequence.puml) and [UC12](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/UC12-manage-patients-sequence.puml). In the same iteration, [#314](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/314) recorded in the analysis of C4 the physician who asks for each order ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178), AN-C4 D31).

## Design
Design of UC03 and UC05 was merged in [#317](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/317) ([design plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C6-design.md), C6 [client diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C6-client-design.png) and [server diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C6-server-design.png)) and design of the discharge of UC12 in [#318](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/318) ([design plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C3-design.md), C3 [client diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C3-client-design.png) and [server diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C3-server-design.png)), both on 30/11. The contracts that the discharge needs from C4 and C5 are in their diagrams.

Open points:
- The read that UC03 needs from C7 and the imaging contract of C2 now have their patch issues ([#337](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/337) and [#338](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/338)) but still need the approval of each owner and the versions confirmed by the Coordinator (D-036); see the review of [#317](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/317).

Requirements answered on 01/12 that a reschedule request does not change when a discharge cancels its appointment (AN-C2-C3 D79, [#319](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/319)).

## Implementation
**UC12, discharge of a patient (C3 1.1.0): done on `develop` on 3/12.** The server ([#282](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/282), [#339](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/339)) coordinates C5 and C4 to cancel the appointments, the waitlist entries and the pending scheduling needs of the patient, writes the audit log and undoes everything if one step fails. The client ([#281](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/281), [#340](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/340)) adds the *Status* column and the *Discharge* button (`Alt+C`, only for active patients) with a confirmation dialog. `common` is at `1.22.0-SNAPSHOT` on `develop`. The four patches of the table above that are marked merged were done first, because UC05 and UC12 depend on them: [#332](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/332), [#334](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/334), [#335](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/335) and [#342](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/342).

**UC05 (C6 1.3.0): done on `develop`**, server [#353](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/353) and client [#378](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/378). **UC03 (C6 1.2.0): in review.** Both patches it needs are merged ([#375](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/375) for C7 and [#354](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/354) for C2). The server is [#379](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/379) (CI green; Javier requested changes, fixed, re-review requested) and the client, `IU_PatientProcedureHistory`, is [#386](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/386), stacked on #379. UC03 is the last pending use case of this iteration.

## Testing
Each merged change has its test design (T.04) and its JUnit tests, and `mvn -B -ntp clean verify` was green in every pull request:

| Change | Test design | Tests |
|---|---|---|
| UC12 server | [UC12-discharge-server-test-design.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/UC12-discharge-server-test-design.md) (TC12D-01 to 37) | 37 JUnit tests |
| UC12 client | [UC12-discharge-client-test-design.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/UC12-discharge-client-test-design.md) (TC12E-01 to 23) | 23 headless Swing tests; `client-c3-patients` has 135 tests, 0 failures; the manual test on a real desktop is in a comment of [#340](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/340) |
| C4 1.1.2 | [C4-patch-1.1.2-test-design.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/C4-patch-1.1.2-test-design.md) (TC4P-01 to 21) | `PatientFollowUpReadServiceTest` and others |
| C4 1.1.3 | [C4-patch-1.1.3-test-design.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/C4-patch-1.1.3-test-design.md) (TC4Q-01 to 18) | `ClinicalOrderServiceTest` and others |
| C5 1.2.2 | [C5-patch-1.2.2-test-design.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/C5-patch-1.2.2-test-design.md) (TC5P-01 to 26) | 26 tests |
| C2 1.1.4 | [C2-patch-1.1.4-test-design.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/C2-patch-1.1.4-test-design.md) (TC17S-47 to 75, TC17C-28 to 43) | server and client tests |

The maintenance report (`-Pmaintenance`) gives 0 findings of CPD, PMD and SpotBugs in the modules changed by UC12. The whole reactor on `develop` on 3/12 has 2,185 tests, no failures, 96.2 % of lines and 94.9 % of branches covered ([[Test Reports]]); the report of `v0.8.0` will be added when the release is made. UC03 and UC05 have no test design yet.

← [[It7 C7 Execution and reports]] · [[All iterations|Iterations]]
