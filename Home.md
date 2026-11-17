![alt](https://imgs.search.brave.com/28WSU7MrvzY3z6YCBUL_TyVHAEjdJnJa2hdDwCVrAdc/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly91Z2Mu/cHJvZHVjdGlvbi5s/aW5rdHIuZWUvNERY/T0RpU1E4U2hyTktm/MU54UTBfYzBaTWJR/WDdFWTVTMXZYVz9p/bz10cnVlJnNpemU9/YXZhdGFyLXYzXzA)


# Welcome to the 2026-ISO2-3A1.02 wiki!

Lab project of **Software Engineering II** (UCLM, academic year 2026/27). We plan and build the **Radiodiagnostics and Medical Imaging Management System** of SESCAM: a client–server application for patients, physicians, admissions staff and system administrators. The project follows the Unified Process, and we use AI agents (GitHub Copilot, and others when its quota runs out, D-034) to help in each iteration: *the agent suggests, we decide*.

This wiki is the reading guide of the project: every plan, record and decision is linked from here.

## Where we are
| | |
|---|---|
| **Current phase** | Iteration 1 released as v0.1.0 (C1 Access and security). Iterations 2 and 3 (C2 Configuration and integrations, C3 Patients) implemented and tested on `develop` on 15 November; left: design diagrams (#114), patch C2 1.1.1 (#123) and the releases. In progress: Milestone 3 (C4 Clinical orders, C5 Appointment planning), due 22 November |
| **Project plan** | 13 November 2026 (Theory Assignment 1) |
| **Final delivery** | 15 December 2026 |
| **Latest meeting** | [[Meeting 8]] – 15 November 2026 |
| **Next meeting** | Meeting 9 – Sunday 22 November (end of Milestone 3) |

## Reading guide
| Page | What you will find |
|---|---|
| [[Team and roles]] | Who's who and who is in charge of each RADIT discipline |
| [[Minutes of meetings]] | One page per meeting: agenda, decisions, action items, hours and conduct |
| [[Requirements and Use Cases]] | Functional requirements, actors, use cases and diagrams |
| [[Planification]] | Phases, iterations, effort, costs, dates and versions |
| [[Traceability and releases]] | Release calendar: versions of each iteration, with their issues, diagrams and tags |
| [[Decisions]] | Link to DECISIONS.md: why the project is the way it is |
| [[Working with AI]] | How we use the AI agents: Spec-Driven Development, step by step |
| [[Errors and lessons learned]] | Every mistake we made, how we found it and how we corrected it |
| [[Self-assessment and experience\|Self‐assesment and experience]] | How each member feels at each stage, and their final self-assessment |

**New here?** Start with *Requirements and Use Cases*, then *Planification*, and then the latest meeting.

## In the repository
- [DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md): log of the project decisions
- [AGENTS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/AGENTS.md): rules for the AI agents, and [plans of each sub-issue](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/plans)
- [Effort spreadsheet](https://docs.google.com/spreadsheets/d/1bkVS8IKEQhBJjI7nlQjtzXkywqMT65zWisyTdbrx0qE/edit): estimate per iteration and per use case
- Diagrams: PlantUML files in [doc/](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc) since D-039, the [Visual Paradigm project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp) (version 18.1) with the diagrams made before, and the [approved design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/design)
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
