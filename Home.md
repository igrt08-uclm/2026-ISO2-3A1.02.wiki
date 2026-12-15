> ## 🎉 Project finished
> Final release [v1.0.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v1.0.0) (6 December 2026): all 22 use cases, 2,743 automated tests and one runnable JAR.
> Thanks to the whole team 3A1.02.

<img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/team-3a102.jpg" alt="Team 3A1.02 with lecturer Ismael Caballero" width="520"/>

*Team 3A1.02 with our lecturer Ismael Caballero.*

<img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/esi-logo.jpg" alt="Logo of the ESI, School of Computer Science of Ciudad Real (UCLM)" width="110"/>


# Welcome to the 2026-ISO2-3A1.02 wiki!

Lab project of **Software Engineering II** (UCLM, academic year 2026/27). We plan and build the **Radiodiagnostics and Medical Imaging Management System** of SESCAM: a client–server application for patients, physicians, admissions staff and system administrators. The project follows the Unified Process, and we use AI agents (GitHub Copilot, and others when its quota runs out, D-034) to help in each iteration: *the agent suggests, we decide*.

This wiki is the reading guide of the project: every plan, record and decision is linked from here.

## Run and assess the release

[Download the desktop JAR](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/download/v1.0.0/radiodiagnostics-1.0.0.jar) and follow the [user manual](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/user-manual.md). The Swing application uses simulated hospital services and keeps data in memory. [PR #113](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/113) records the lecturer’s confirmation that one client was enough. The team left mobile and web clients and a DICOM viewer outside the scope of this version (D-027).

| Question | Evidence |
|---|---|
| Where was each use case implemented and tested? | [[Requirements traceability matrix]] |
| What passed, what failed and how was it fixed? | [[Test Reports]] and [[Quality and maintenance]] |
| How did recorded hours compare with the plan? | [[Planification]] and the [hours workbook](https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/Real_hours.xlsx) |
| Who approved the changes and which versions did the team release? | [[Software configuration management]] and [[Traceability and releases]] |

The tag preserves the files from 6 December. The updated C2 diagrams ([#410](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/410)) and final testing and maintenance plans ([#413](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/413)) are on `develop`. The Java sources and Maven configuration match the tag.

## Where we are
| | |
|---|---|
| **Current phase** | The team published [v1.0.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v1.0.0) on 6 December 2026 ([#411](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/411)) and merged the release back into `develop` ([#412](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/412)). The [Transition milestone](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/milestone/7) is closed and the T2 ZIP was submitted to the Virtual Campus ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166#issuecomment-7463605914)). |
| **Implementation** | [[Iterations]] links each delivery to the diagrams, patches, pull requests and test evidence. The final three development iterations share one release (`v0.10.0`). |
| **Versions in `v1.0.0`** (`main`, server / client) | C1 `1.2.6` / `1.2.26` · C2 `1.1.7` / `1.1.3` · C3 `1.1.1` / `1.1.1` · C4 `1.2.0` / `1.2.1` · C5 `1.2.4` / `1.2.1` · C6 `1.4.0` / `1.4.0` · C7 `1.1.2` / `1.1.1` · C8 `1.0.0` / `1.0.0` · C9 `1.2.0` / `1.2.0` · `common 1.39.0` · product `1.0.0` ([release](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v1.0.0)). |
| **Review and testing** | The 19 code modules passed the coverage checks. [[Test Reports]] includes the results, screenshots and manual checks of the downloaded JAR. |
| **Project plan** | 13 November 2026 (Theory Assignment 1) |
| **Final delivery** | 15 December 2026 |
| **Latest meeting** | [[Meeting 10]] – 29 November 2026 |

## Reading guide
| Page | What you will find |
|---|---|
| [[Team and roles]] | Who's who and who is in charge of each RADIT discipline |
| [[Minutes of meetings]] | One page per meeting: agenda, decisions, action items, hours and conduct |
| [[Requirements and Use Cases]] | Functional requirements, actors, use cases and diagrams |
| [[Iterations]] | One page per iteration with its diagrams (use cases, analysis, design), pull requests, tests and decisions |
| [[Planification]] | Phases, iterations, effort, costs, dates and versions |
| [[Traceability and releases]] | Release calendar: versions of each iteration, with their issues, diagrams and tags |
| [[Decisions]] | Link to DECISIONS.md: why the project is the way it is |
| [[Working with AI]] | How we use the AI agents: Spec-Driven Development, step by step |
| [[Glossary]] | The words of the hospital, of the method and of the tools, explained |
| [[Errors and lessons learned]] | Every mistake we made, how we found it and how we corrected it |
| [[Self-assessment and experience]] | How each member feels at each stage, and their final self-assessment |
| [[Testing Part]] | Second theoretical exercise: the three testing repositories, which subgroup did each step, and the test design PDFs |

**New here?** Start with *Requirements and Use Cases*, then *Iterations*, *Planification*, and then the latest meeting.

## In the repository
- [DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md): log of the project decisions
- [AGENTS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/AGENTS.md): rules for the AI agents, and [plans of each sub-issue](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/plans)
- [Effort spreadsheet](https://docs.google.com/spreadsheets/d/1bkVS8IKEQhBJjI7nlQjtzXkywqMT65zWisyTdbrx0qE/edit): estimate per iteration and per use case
- Official UML models in PlantUML (D-046): [use cases](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/use-cases), [analysis](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/analysis) and [approved design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/design)
- [Javadoc](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/) of all the modules, published from `develop` (D-034)
- [Course guidelines](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/guidelines.md): checklist of what the course lessons ask for
- [Maintenance plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/maintenance-plan.md): types of changes, process, regression and automatic report (#308)
- [[Quality and maintenance]]: quality checks and maintenance results
- [[Software configuration management]]: branches, versions, CI and approvals
- [User manual](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/user-manual.md): how to use the system, by role (#308)
- [Testing plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/testing-plan.md): strategy, levels, criteria, schedule, risks and status of the tests (IEEE 829 / 29119-3, #308)
- [Analysis decisions of Iteration 1](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-IT1-DECISIONS.md)
- [Issues](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues): one per use case and per task assigned in a meeting
- [Milestones](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/milestones): one per delivery date, covering one or more iterations (D-020)
- [Project board](https://github.com/users/igrt08-uclm/projects/1) · 13 December 2026 · 187 cards in Done, 0 in progress and 0 in Todo.
- Branches follow Git Flow: `main` only receives tagged releases, and the work is done on `develop` through feature branches and pull requests

## Team

| Member | Role | LinkedIn |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | [LinkedIn](https://www.linkedin.com/in/ignacio-romero-torres-51626232b/) |
| David Calzado Olmo | Requirements · Minutes | [LinkedIn](https://www.linkedin.com/in/davidcalzadoolmo/?locale=es-ES) |
| Rodrigo Muñoz Martín | Analysis | [LinkedIn](https://www.linkedin.com/in/rodrigo-mu%C3%B1oz-mart%C3%ADn-1aa78a339/) |
| Marcos Loro Carrasco | Design | [LinkedIn](https://www.linkedin.com/in/marcos-loro-carrasco-0b1b67335/) |
| Denis-Alexandru Ionescu Telibasa | Design | [LinkedIn](https://www.linkedin.com/in/denis-ionescu-594893404/?isSelfProfile=true) |
| Javier Villanueva Crespo | Implementation | [LinkedIn](https://www.linkedin.com/in/javier-villanuevacrespo/) |
| Adam Gouram El Bouhali | Testing | [LinkedIn](https://www.linkedin.com/in/adam-gouram-el-bouhali-a6015a339/) |
