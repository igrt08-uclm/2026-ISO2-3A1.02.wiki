# Iterations

The project started with planning (It0). The team developed nine components over ten iterations and packaged the application in It11. C3 and C6 returned in It8, and C4 returned in It9. Each development page links the work across the five RADIT disciplines. See [[Traceability and releases]] for the version history.

✅ Completed. Dates use Madrid time. The table shows the planned date and the release date where they differ.

| | Iteration | Component | Use cases | Milestone | Plan → release | Release |
|:---:|---|---|---|---|---|---|
| ✅ | It0 · Inception | Project plan | — | — | 25/10/2026 | — |
| ✅ | [[It1 C1 Access and security]] | C1 Access and security | UC22, UC18, UC19 | Milestone 1 | 28/10/2026 → **07/11/2026** | [v0.1.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.1.0) |
| ✅ | [[It2 C2 Configuration and integrations]] | C2 Configuration and integrations | UC17, UC20 | Milestone 2 | 15/11/2026 | [v0.2.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.2.0) |
| ✅ | [[It3 C3 Patients]] | C3 Patients | UC12 (register, modify) | Milestone 2 | 15/11/2026 | [v0.3.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.3.0) |
| ✅ | [[It4 C4 Clinical orders]] | C4 Clinical orders | UC06, UC07 | Milestone 3 | 22/11/2026 → **26/11/2026** | [v0.4.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.4.0) |
| ✅ | [[It5 C5 Appointment planning]] | C5 Appointment planning | UC13, UC15, UC14 | Milestone 3 | 22/11/2026 → **26/11/2026** | [v0.5.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.5.0) |
| ✅ | [[It6 C6 Patient portal]] | C6 Patient portal | UC01, UC04 | Milestone 4 | 29/11/2026 → **30/11/2026** | [v0.6.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.6.0) |
| ✅ | [[It7 C7 Execution and reports]] | C7 Execution and reports | UC10, UC09 | Milestone 4 | 29/11/2026 → **30/11/2026** | [v0.7.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.7.0) |
| ✅ | [[It8 C6 Portal and C3 Patients]] | C6 Patient portal, C3 Patients | UC03, UC05, UC12 (discharge) | Milestone 5 | 06/12/2026 → **05/12/2026** | [v0.10.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.10.0) ([PR #402](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/402)) |
| ✅ | [[It9 C8 Notifications and C4 Orders]] | C8 Notifications, C4 Clinical orders | UC02, UC08 | Milestone 6 | 06/12/2026 → **05/12/2026** | [v0.10.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.10.0) ([PR #402](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/402)) |
| ✅ | [[It10 C9 Statistics]] | C9 Statistics | UC11, UC16, UC21 | Milestone 7 | 09/12/2026 → **05/12/2026** | [v0.10.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.10.0) ([PR #402](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/402)) |
| ✅ | It11 · Transition | Integration, deployment and user manual | — | Milestone 7 | 15/12/2026 → **06/12/2026** | [v1.0.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v1.0.0) ([PR #411](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/411)) |

`v0.8.0` and `v0.9.0` were not tagged on their own: Iterations 8 and 9 went out in `v0.10.0`, together with Iteration 10.

## It11 · Transition

The team packaged the [runnable JAR](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v1.0.0) in [#406](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/406), fixed a discharge failure in [#408](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/408) and checked the [manual](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/user-manual.md) in [#409](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/409). The [release](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/411) passed all 2,743 tests. Testing then checked the downloaded JAR on 7 December ([[Test Reports]]). The [final plans](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/413) document testing and maintenance. The team confirmed 13 hours for the transition ([[Planification]]).

## Calendar

```mermaid
gantt
    title Milestone windows and release dates
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Inception
    It0 Project plan                     :done,   it0, 2026-10-11, 2026-10-25
    section Milestone 1
    It1 C1 Access and security           :done,   it1, 2026-10-26, 2026-11-07
    section Milestone 2
    It2 C2 Configuration and integrations :done,  it2, 2026-11-08, 2026-11-15
    It3 C3 Patients                      :done,   it3, 2026-11-08, 2026-11-15
    section Milestone 3
    It4 C4 Clinical orders               :done,   it4, 2026-11-16, 2026-11-26
    It5 C5 Appointment planning          :done,   it5, 2026-11-16, 2026-11-26
    section Milestone 4
    It6 C6 Patient portal                :done,          it6, 2026-11-23, 2026-11-30
    It7 C7 Execution and reports         :done,          it7, 2026-11-23, 2026-11-30
    section Milestones 5 and 6
    It8 C6 and C3                        :done,   it8, 2026-11-30, 2026-12-05
    It9 C8 and C4                        :done,   it9, 2026-11-30, 2026-12-05
    section Milestone 7
    It8 to It10 release v0.10.0          :milestone, m10, 2026-12-05, 0d
    It11 release v1.0.0                  :milestone, m11, 2026-12-06, 0d
    Delivery deadline                    :milestone, due, 2026-12-15, 0d
```

The bars show milestone windows through It9. The last three markers distinguish the two December releases from the course deadline. It1 ended ten days late (E-10). [[Meeting 6]] records the revised schedule (D-028).

## Hours: estimate with AI and real

```mermaid
xychart-beta
    title "Hours per iteration"
    x-axis ["It1 C1", "It2 C2", "It3 C3", "It4 C4", "It5 C5", "It6 C6", "It7 C7", "It8 C6/C3", "It9 C8/C4", "It10 C9"]
    y-axis "Hours" 0 --> 60
    bar [54.5, 24.41, 15.5, 22.08, 24, 18.2, 16.3, 31, 30.5, 37]
    line [22, 20.5, 12, 20.2, 32.6, 23.0, 22.1, 30.3, 23.8, 36.7]
```

Bars show real hours and the line shows the estimate with AI. It1 includes 31 hours of project setup outside RADIT. The team estimated 13 hours for It11, which had a fixed planned cost. See [[Planification]] for the split and how the estimate was made.

## The whole system

### Use cases
The 22 use cases and their actors. *User* holds the login, and the roles inherit
from it (D-004); *Physician* inherits from *Patient*.

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-general.png"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-general.png" alt="General use case diagram" width="800"/></a>

<sub>Click the image to open it at full size.</sub>

### Analysis classes
The [analysis class diagram for C1–C9](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/analysis-class-diagram.puml) includes the updates from [#360](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/360). The [analysis folder](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/analysis) contains the sequence diagram for each use case.

## How each page is organised
| Section | What it shows | Where the source is |
|---|---|---|
| Summary | Component, use cases, versions, dates, release, estimated and real hours | [[Traceability and releases]], [[Planification]] |
| Requirements | Use case diagram of the component, and the issue of each use case with its client and server sub-issues (D-015) | Issues, [`doc/use-cases/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/use-cases) (PlantUML, D-046) |
| Analysis | Analysis class diagram and sequence diagram of each use case | [`doc/analysis/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/analysis) (PlantUML, D-046), analysis decisions |
| Design | Client and server design class diagrams | [`doc/design/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/design) |
| Implementation | Plan of each sub-issue (D-025) and its pull request | [`doc/plans/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/plans) |
| Classes | The classes of the component, with the first line of their Javadoc | The code on `develop` |
| Testing | Tests and coverage of each module, measured on the release tag, and the findings | Pull requests, [`doc/testing/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/testing) |
| Quality gates | CI, coverage (D-033), reviews (D-001), Javadoc (D-034), manual tests, diagrams aligned with the code | |
| Decisions and meetings | What was decided during the iteration | [[Decisions]], [[Minutes of meetings]] |
