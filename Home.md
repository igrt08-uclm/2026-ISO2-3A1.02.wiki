<img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/esi-logo.jpg" alt="Logo of the ESI, School of Computer Science of Ciudad Real (UCLM)" width="110"/>


# Welcome to the 2026-ISO2-3A1.02 wiki!

Lab project of **Software Engineering II** (UCLM, academic year 2026/27). We plan and build the **Radiodiagnostics and Medical Imaging Management System** of SESCAM: a client–server application for patients, physicians, admissions staff and system administrators. The project follows the Unified Process, and we use AI agents (GitHub Copilot, and others when its quota runs out, D-034) to help in each iteration: *the agent suggests, we decide*.

This wiki is the reading guide of the project: every plan, record and decision is linked from here.

## Where we are
| | |
|---|---|
| **Current phase** | Iterations 1 to 7 released: v0.1.0 (C1 Access and security), v0.2.0 (C2 Configuration and integrations), v0.3.0 (C3 Patients), v0.4.0 (C4 Clinical orders), v0.5.0 (C5 Appointment planning), v0.6.0 (C6 Patient portal) and v0.7.0 (C7 Execution and reports, 30 November). Milestone 4 is complete: v0.7.0 includes UC10, UC09 and the C7 client patch 1.1.1 ([#265](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/265), [#306](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/306)). In progress: Milestone 5 (It8), due 6 December, for v0.8.0. Merged on `develop` by 5 December: the discharge of UC12 (C3 1.1.0, [#339](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/339) and [#340](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/340)), UC05 (server [#353](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/353) and client [#378](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/378)) and all the patches that It9 and It10 need: C4 1.1.4 ([#373](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/373)), C2 1.1.6 ([#372](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/372)), C5 1.2.3 ([#374](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/374)), C7 1.1.1 and 1.1.2 ([#375](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/375), [#376](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/376)) and C3 1.1.1 ([#377](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/377)). Open pull requests with green CI (Javier requested changes on [#379](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/379), [#380](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/380), [#382](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/382) and [#383](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/383); the fixes are pushed and the re-review is requested): the server of UC03 ([#379](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/379)), UC08 ([#380](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/380)), UC11 with the new module C9 ([#381](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/381)) and the server of UC02 with the new module C8 ([#382](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/382)). Stacked on them, opened on 5 December with the base in the branch below (the CI runs when GitHub moves each one to `develop` after the merge below it): the client of UC03 ([#386](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/386)), the client of UC02 ([#387](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/387)), the servers of UC16 ([#384](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/384)) and UC21 ([#385](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/385)) and the three screens of C9 with the three welcome buttons and the wiring in the client `Main` ([#388](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/388), [#389](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/389), [#390](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/390)). Per the decision of Javier, the services of C8 and C9 are wired in the client `Main`, with no server `Main`. The test tables and JUnit tests of UC03, UC08, C8 and C9 were written by Requirements and wait for the confirmation of Testing. The analysis and the design of It9 and It10 are merged ([#344](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/344)). The user manual ([#369](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/369)) and the triage of the open test questions ([#370](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/370)) are merged. The maintenance report (PMD, CPD and SpotBugs) runs on every pull request ([#363](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/363)) and the maintenance plan is updated ([#365](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/365)) |
| **Project plan** | 13 November 2026 (Theory Assignment 1) |
| **Final delivery** | 15 December 2026 |
| **Latest meeting** | [[Meeting 10]] – 29 November 2026 |
| **Next meeting** | [[Meeting 11]] – date to be confirmed (proposed: Sunday 6 December, 12:00) |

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
- [Project board](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/projects): progress of every issue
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
