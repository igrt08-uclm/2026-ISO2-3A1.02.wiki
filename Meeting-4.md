# Meeting 4 – 25 October 2026

| | |
|---|---|
| **Date** | Sunday, 25 October 2026 |
| **Time** | 12:07 – 13:05 (58 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | 0 (Inception), closing the plan |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Present |
| Rodrigo Muñoz Martín | Analysis | Present |
| Adam Gouram | Testing | Present |
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- All seven members attended. The agenda was posted before the meeting.
- Ignacio presented the plan on screen, and David presented the decisions and the Maven structure.
- When Rodrigo had problems with a branch, Marcos and Ignacio guided him step by step until the pull request was created. *(0:42:56–0:54:02)*
- Adam told the team that his laptop will be unavailable from 30 October, and Ignacio offered to cover his testing tasks meanwhile. *(0:37:22–0:38:26)*

## 2. Agenda
1. Review of Meeting 3
2. Decisions D-010 to D-016
3. Scope of the plan
4. Effort
5. Cost
6. Schedule and releases
7. AI comparison
8. Maven (PR #19)
9. Way of working with issues
10. General use case diagram
11. Repository
12. Hours worked by each member
13. Any other business and next meeting

## 3. Review of previous decisions and action items (from [[Meeting 3]])
| Action item | Who | Status at this meeting |
|---|---|---|
| Email Ismael about client and server sub-issues ([#27](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/27)) | Ignacio | ✔ Answered on 21 October |
| Create the C1 issue with its use case and client/server sub-issues ([#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8)) | Ignacio | ✔ Done |
| Share and link the spreadsheets (part of [#20](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/20)) | Ignacio | ✔ Done: the estimate is on the wiki and the spreadsheet link was shared *(0:00:01)* |
| Check the FR priorities ([#28](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/28)) | Ignacio, David | ✔ Done on 22 October |
| Add D-010 to D-015 to DECISIONS.md ([#29](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/29)) | David | ⏳ Draft reviewed in this meeting |

The issues of the action items of Meetings 1 to 3 were created on 24 October (#21 to #29), and the Maven structure ([#19](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/19)) and the issue templates ([#31](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/31)) were merged.

## 4. Discussion and decisions

### 4.1 The plan (Iteration 0)
- Ignacio presented the finished plan: RADIT estimate for the whole project, and the estimate of C1 with and without AI, on the [[Planification]] page. The spreadsheet still has to be linked. *(0:00:01–0:00:35)*
- The [[Traceability and releases]] page shows the date of each iteration. The components are planned to be finished by 9 December, which leaves a margin until the final delivery on 15 December. *(0:00:35)*
- Three iterations end on 4 November because that week has no classes. Ignacio will move one of them to a later date. *(0:00:35–0:04:11)*
- Some iterations mix use cases of different components because of their dependencies: C6 is split into two iterations of two use cases each, as Javier suggested in Meeting 3; Iteration 8 includes the second part of C6 and the discharge of C3 (FR12); Iteration 9 combines FR02 (C8) with FR08 (C4). *(0:07:26–0:10:05)*
- The cost of the final iteration (ItN) is the fixed 2,000 € of the assignment. *(0:11:28)*
- The issues are created; a "blocked" issue should not be worked on until the issues that block it are closed, and the milestones match the dates of the plan. *(0:04:11–0:07:26)*
- With this, the Inception phase is considered finished. Ignacio will ask Ismael about the level of detail of the estimate. *(0:00:35, 0:56:08)*

### 4.2 Maven structure and continuous integration
- David explained the Maven structure merged in #19: a parent pom with the `server` and `client` modules, and a workflow that runs `mvn verify` on every pull request, so code that does not compile or pass the tests cannot be merged (continuous integration). *(0:00:03, 0:10:57–0:11:19, 0:13:35)*

### 4.3 Maven: code organisation and client–server communication (D-016)
- **One Java package per component**, inside `server` and `client`. *(0:14:58–0:15:23)*
- **Shared code (contracts) in a third module, `common`**, outside `server` and `client`, so that the same code is not duplicated in both. Javier added that it keeps the code clean and traceable. The team will check with Ismael that it is accepted. *(0:15:23–0:19:03)*
- **Simulated client–server communication**: client and server stay as separate modules, but they communicate with direct calls inside one program instead of a network connection, as the Kickoff allows (page 11). Real communication is out of the scope of the subject. *(0:19:14–0:24:18)*
- The external hospital systems, such as the SSO, are also simulated. *(0:24:43)*
- Ignacio proposed developing each use case step by step, with the server part first, because the client calls the server. *(0:20:25)*

### 4.4 Decisions D-010 to D-016
- David went through the decisions in DECISIONS.md. Nobody objected, and two changes were agreed: *(0:25:13–0:32:42)*
  - **D-012:** not every iteration is exactly one component. Some components are split (C6) or combined with parts of other components because of dependencies (see 4.1). *(0:27:01–0:27:47)*
  - **D-014:** the server and client versions are independent: if a use case only changes one of them, only that module goes up. The traceability table will be adjusted when that happens. *(0:28:00–0:32:42)*
- Rodrigo will rename his analysis file so that it is not confused with the project's DECISIONS.md. *(0:13:04–0:13:35)*

### 4.5 Hours worked
- Each member writes down the hours worked until the next milestone and sends them to David or Ignacio. The estimate tables, in the spreadsheet and on GitHub, are updated with the real hours, and the next estimates are adjusted with them. *(0:32:42–0:34:36)*

### 4.6 Visual Paradigm version
- Marcos could not open the Visual Paradigm file of the repository because it was saved with a newer version (18.1). Agreed: everybody uses the same version, automatic updates are avoided, and the version is written in the commit message when a `.vpp` file is uploaded. *(0:34:47–0:37:16)*

### 4.7 Wiki: self-assessment
- Each member writes in the [[Self-assessment and experience|Self‐assesment and experience]] page how the project is going for them, with dated entries, keeping it short and easy to read for Ismael. *(0:38:45–0:42:56)*

### 4.8 Rodrigo's branch
- When renaming his analysis file from the GitHub website, Rodrigo created a new branch with the default name (`RodrigoMunozMartin-patch-1`) instead of a branch with the agreed format. The team decided to open the pull request from that branch, record the mistake in the error log, and, next time, create the branch with the correct name first and ask the team when in doubt. Branches are not deleted. *(0:42:56–0:54:02)*

### 4.9 Work assignment
- Ignacio assigns the C1 issues to the team. Since the requirements and the analysis were already done, Marcos and Denis start the design; then Javier does the implementation and Adam the testing, in a chain for each use case. *(0:20:25, 0:54:33–0:55:47)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Ignacio | Link the estimate spreadsheet from the Planification page | Before the 13 November delivery | ✔ Done |
| Ignacio | Move one of the three iterations ending on 4 November to a later date | Next update of the plan | |
| Ignacio | Ask Ismael about the level of detail of the estimate and whether the `common` module is accepted | Next class | [#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34) |
| Ignacio | Assign the C1 issues to the team | 25 October | |
| Marcos, Denis | Design of the C1 use cases | Milestone 1 | |
| Javier | Implementation of the C1 use cases, after the design | Milestone 1 | |
| Adam (Ignacio while Adam has no laptop) | Testing of the C1 use cases, after the implementation | Milestone 1 | |
| David | Update DECISIONS.md with D-010 to D-017 and the changes of this meeting | After this meeting | [#29](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/29) ✔ (PR [#37](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/37)) |
| David | Add a table to the Self-assessment page | After this meeting | [#36](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/36) ✔ |
| To be assigned | Add the `common` module to the Maven structure (D-016) | After Ismael's answer | [#35](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/35) |
| Whole team | Write down the hours worked until the next milestone and send them to David | Ongoing | |

## 6. Hours
- **Meeting:** 58 min × 7 attendees = **6.8 person-hours**.
- **Work since the previous meeting:** not reported in the meeting. From now on, each member sends the hours worked (see 4.5).

## 7. Errors detected
- A branch was created with the default name of the GitHub website (`RodrigoMunozMartin-patch-1`), without an issue.
- A Visual Paradigm file was saved with a newer version, so other members could not open it.
- The traceability table assumed that the server and client versions always go up together.

**Next meeting:** Wednesday, 28 October 2026
