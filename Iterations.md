# Iterations

The project is built in **one iteration per component** (D-012), in the order of their dependencies (D-013). Each
iteration has its own page with everything that was done in it, discipline by discipline (RADIT): the use case
diagram, the analysis and design diagrams, the pull requests of the implementation and the tests, the decisions
taken and the meetings held. The versions and tags of every iteration are in [[Traceability and releases]].

✅ Released · 🔄 In progress · ⏳ Planned

| | Iteration | Component | Use cases | Milestone | Due | Release |
|:---:|---|---|---|---|---|---|
| ✅ | It0 · Inception | Project plan | — | — | 25/10/2026 | — |
| ✅ | [[It1 C1 Access and security]] | C1 Access and security | UC22, UC18, UC19 | Milestone 1 | 07/11/2026 | [v0.1.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.1.0) |
| ✅ | [[It2 C2 Configuration and integrations]] | C2 Configuration and integrations | UC17, UC20 | Milestone 2 | 15/11/2026 | [v0.2.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.2.0) |
| ✅ | [[It3 C3 Patients]] | C3 Patients | UC12 (register, modify) | Milestone 2 | 15/11/2026 | [v0.3.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.3.0) |
| 🔄 | [[It4 C4 Clinical orders]] | C4 Clinical orders | UC06, UC07 | Milestone 3 | 22/11/2026 | v0.4.0 |
| 🔄 | [[It5 C5 Appointment planning]] | C5 Appointment planning | UC13, UC15, UC14 | Milestone 3 | 22/11/2026 | v0.5.0 |
| ⏳ | It6 | C6 Patient portal | UC01, UC04 | Milestone 4 | 29/11/2026 | v0.6.0 |
| ⏳ | It7 | C7 Execution and reports | UC10, UC09 | Milestone 4 | 29/11/2026 | v0.7.0 |
| ⏳ | It8 | C6 Patient portal, C3 Patients | UC03, UC05, UC12 (discharge) | Milestone 5 | 06/12/2026 | v0.8.0 |
| ⏳ | It9 | C8 Notifications, C4 Clinical orders | UC02, UC08 | Milestone 6 | 06/12/2026 | v0.9.0 |
| ⏳ | It10 | C9 Statistics | UC11, UC16, UC21 | Milestone 7 | 09/12/2026 | v0.10.0 |
| ⏳ | It11 · Transition | Integration, deployment and user manual | — | — | before 15/12/2026 | **v1.0.0** |

The page of each iteration is written when it starts and completed when it ends.

## The whole system

### Use cases
Every use case of the iterations done so far, with its actors. *User* holds the login, and the roles inherit
from it (D-004); *Physician* inherits from *Patient*.

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-general.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-general.jpg" alt="General use case diagram" width="800"/></a>

<sub>Click the image to open it at full size.</sub>

### Analysis classes
The boundary, control and entity classes of the use cases analysed so far (D07 of the
[analysis decisions](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-IT1-DECISIONS.md)).

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-class-diagram.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-class-diagram.jpg" alt="Analysis class diagram" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

## How each page is organised
| Section | What it shows | Where the source is |
|---|---|---|
| Summary | Component, use cases, versions, dates, release, estimated and real hours | [[Traceability and releases]], [[Planification]] |
| Requirements | Use case diagram of the component, and the issue of each use case with its client and server sub-issues (D-015) | Issues, [Visual Paradigm project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp) |
| Analysis | Communication diagram of each use case | Visual Paradigm project, analysis decisions |
| Design | Client and server design class diagrams | [`doc/design/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/design) |
| Implementation | Plan of each sub-issue (D-025) and its pull request | [`doc/plans/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/plans) |
| Testing | Tests and findings | Pull requests, [`doc/testing/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/testing) |
| Decisions and meetings | What was decided during the iteration | [[Decisions]], [[Minutes of meetings]] |
