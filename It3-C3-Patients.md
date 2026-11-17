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

## Testing
The findings of the tests of UC12 and of the manual tests are in [defects-C1-C3.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/defects-C1-C3.md)
([#122](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/122)); the fixes are tested in [#126](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/126).

## Decisions and meetings
- **Decisions of the iteration:** [D-037](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md), patient identifier.
- **Meetings:** [[Meeting 7]] (11/11) and [[Meeting 8]] (15/11), shared with Iteration 2.

← [[It2 C2 Configuration and integrations]] · [[All iterations|Iterations]] · [[It4 C4 Clinical orders]] →
