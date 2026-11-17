# Iteration 3 · C3 Patients

← [[It2 C2 Configuration and integrations]] · [[All iterations|Iterations]] · [[It4 C4 Clinical orders]] →

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C3 Patients: `server-c3-patients` and `client-c3-patients` |
| **Use cases** | UC12 Manage patient demographic data: register and modify (FR12). The discharge comes in Iteration 8 |
| **Versions** | C3 1.0.0 (server and client) |
| **Dates** | 15/11/2026 · Milestone 2 |
| **Release** | [v0.3.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.3.0) ([#142](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/142)) |
| **Effort** | Estimate with AI 12 h · real 15.5 h ([[Planification]]) |
| **Component issue** | [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

## Requirements
The admissions staff register patients and modify their demographic data. A patient is never deleted: the
discharge deactivates the record (D-022, D-024). The identifier of a patient is the health card number (D-037).

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-3.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-3.jpg" alt="Use case diagram of C3" width="650"/></a>

<sub>Click the image to open it at full size.</sub>

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC12 Manage patient demographic data (register and modify) | [#44](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/44) | [#45](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/45) | [#46](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/46) |

## Analysis
The decisions of the analysis of C2 and C3 are in [AN-C2-C3-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C2-C3-DECISIONS.md).

**UC12 Manage patient demographic data**

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc12-patients.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc12-patients.jpg" alt="Communication diagram of UC12" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

## Design
Drawn in [#107](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/107), updated in [#127](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/127) and aligned with the code in [#145](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/145).

**Client**

<a href="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C3-client-design.png"><img src="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C3-client-design.png" alt="Client design class diagram of C3" width="700"/></a>

<sub>Click the image to open it at full size.</sub>

**Server**

<a href="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C3-server-design.png"><img src="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C3-server-design.png" alt="Server design class diagram of C3" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

## Implementation
| Use case | Plans | Server | Client |
|---|---|---|---|
| UC12 Patient demographic data | [UC12-server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC12-server.md), [UC12-client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC12-client.md) | [#120](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/120) | [#121](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/121) |
| Fixes of the findings of Testing | [UC12-testing-fixes](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC12-testing-fixes.md) | [#121](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/121) | [#121](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/121) |

The screen of UC12 is opened from the welcome screen of C1 with the button *Manage patients* (client of C1 1.2.3).

## Classes
The name of each class opens its page of the [Javadoc](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/) (D-034), published on GitHub Pages from `develop` ([#149](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/149)); the classes that are not public are not in it. The description is the first line of that Javadoc.

| Module | Package | Class | What it does (first line of its Javadoc) | Source |
|---|---|---|---|:---:|
| `client/c3-patients` | presentation | [IU_ManagePatients](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/patients/presentation/IU_ManagePatients.html) | Screen of UC12: the Admissions staff search for patients, and register a new patient or modify the demographic data of the one that is selected | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c3-patients/src/main/java/es/uclm/esi/iso2/client/patients/presentation/IU_ManagePatients.java) |
| `common` | contracts | [DuplicatePatientException](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/patients/contracts/DuplicatePatientException.html) | A patient with the same identifier already exists, so nothing was registered: it carries the existing record | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/patients/contracts/DuplicatePatientException.java) |
| `common` | contracts | [IPatientService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/patients/contracts/IPatientService.html) | Manages the demographic data of the patients (UC12): search, read, register and modify | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/patients/contracts/IPatientService.java) |
| `common` | domain | [Patient](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/patients/domain/Patient.html) | The demographic data of a patient (UC12) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/patients/domain/Patient.java) |
| `common` | domain | [Sex](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/patients/domain/Sex.html) | The sex of a patient, as it is written in the record (UC12) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/patients/domain/Sex.java) |
| `server/c3-patients` | persistence | [IPatientRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/patients/persistence/IPatientRepository.html) | Where the patients are kept (UC12) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c3-patients/src/main/java/es/uclm/esi/iso2/server/patients/persistence/IPatientRepository.java) |
| `server/c3-patients` | persistence | [InMemoryPatientRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/patients/persistence/InMemoryPatientRepository.html) | Keeps the patients in memory (D-030), so they are lost when the program closes | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c3-patients/src/main/java/es/uclm/esi/iso2/server/patients/persistence/InMemoryPatientRepository.java) |
| `server/c3-patients` | service | PatientSeedData | The example patients that the server loads when it starts with no data, so that the components that come next can be tried without registering patients first (UC12) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c3-patients/src/main/java/es/uclm/esi/iso2/server/patients/service/PatientSeedData.java) |
| `server/c3-patients` | service | [PatientService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/patients/service/PatientService.html) | Manages the demographic data of the patients (UC12) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c3-patients/src/main/java/es/uclm/esi/iso2/server/patients/service/PatientService.java) |

## Testing
Measured with `mvn verify` on the tag **`v0.3.0`** (BUILD SUCCESS, all the coverage checks met).

| Module | Tests | Lines | Branches |
|---|---:|---:|---:|
| `server-c3-patients` 1.0.0 | 143 | 100 % (124/124) | 100 % (74/74) |
| `client-c3-patients` 1.0.0 | 112 | 97.4 % (302/310) | 95.0 % (132/139) |
| `common` 1.5.0 | 52 | 99.0 % (200/202) | 100 % (14/14) |
| `client-c1-access` 1.2.3 | 91 | 87.7 % (476/543) | 83.3 % (75/90) |
| C2 and `server-c1-access` (unchanged) | 432 | | |
| **Total** | **830** | | |

C3 adds **255 tests** (143 in the server, 112 in the client). Adam also checked the screen of UC12 by hand on `develop`:
F-06, F-08 and F-09 are fixed (#45), and they have their own tests (TC12C-36, 38 and 39, [#126](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/126)). Everything is in [defects-C1-C3.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/defects-C1-C3.md).

## Quality gates
| Gate | Result |
|---|:---:|
| CI build green on the release ([#142](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/142)) | ✅ |
| Coverage ≥ 80 % of lines and 70 % of branches in every module (D-033) | ✅ |
| Every pull request approved by a member who is not its author (D-001); the release by the coordinator (D-038) | ✅ |
| Javadoc in every class (D-034) | ✅ |
| Manual tests of the screen, and their defects fixed (#45) | ✅ |
| Design diagrams aligned with the code ([#127](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/127), [#145](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/145)) | ✅ |

## Decisions and meetings
- **Decisions of the iteration:** [D-037](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md), patient identifier.
- **Meetings:** [[Meeting 7]] (11/11) and [[Meeting 8]] (15/11), shared with Iteration 2.

← [[It2 C2 Configuration and integrations]] · [[All iterations|Iterations]] · [[It4 C4 Clinical orders]] →
