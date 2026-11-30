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
| ✅ | ⏳ | ⏳ | ⏳ | ⏳ |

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
| C4 1.1.2: cancel the pending scheduling needs of a discharged patient (version to be confirmed) | UC12 | [#301](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/301) |
| C5 1.2.2: cancel the appointments and waitlist entries of a discharged patient (version to be confirmed) | UC12 | [#302](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/302) |

## Analysis
Pending.

## Design
Pending.

## Implementation
Pending.

## Testing
Pending.

← [[It7 C7 Execution and reports]] · [[All iterations|Iterations]]
