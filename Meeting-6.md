# Meeting 6 – 8 November 2026

| | |
|---|---|
| **Date** | Sunday, 8 November 2026 |
| **Time** | 12:08 – 13:04 (56 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | End of Iteration 1 (C1 released); Iterations 2 and 3 (C2, C3) · pages: [[It1 C1 Access and security]], [[It2 C2 Configuration and integrations]], [[It3 C3 Patients]] |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Present (did not speak) |
| Rodrigo Muñoz Martín | Analysis | Present |
| Adam Gouram El Bouhali | Testing | Present |
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- The agenda and the latest version of the theory report were sent to the team before the meeting.
- The meeting was held mostly in English, with some parts in Spanish.
- Ignacio shared his screen with the agenda, the traceability page and PR #81.

## 2. Agenda
1. Hours worked
2. Planning: we are behind schedule
3. Three quality attributes
4. One client or several
5. Maven modules: one submodule per component?
6. Organising the report (PR #81, discount of the optimism of AI, review and upload)
7. Ignacio's pull requests
8. Changes in C1
9. Testing and maintenance plan
10. Any other business and next meeting

## 3. Review of previous decisions and action items (from [[Meeting 5]])
| Action item | Who | Status at this meeting |
|---|---|---|
| Implementation of the C1 use cases | Javier | ✔ Done (PRs [#82](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/82) to [#85](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/85)) |
| Testing of the C1 use cases | Adam | ✔ Done; C1 released as v0.1.0 with 233 tests ([#86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) |
| Change the date of Milestone 1 and record it ([#57](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/57)) | Ignacio | ✔ Done: the real end date of C1 (7 November) is on the traceability page |
| Create the C4 issues | Ignacio | ✔ Done |
| Add the Meeting 5 decisions to DECISIONS.md ([#52](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/52)) | Ignacio, David | ✔ Done |
| Ask Ismael about the estimate and the `common` module ([#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34)) | Ignacio | ⏳ No answer yet (see 4.5) |
| Rename the `release` and `hotfix` branches ([#53](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/53)) | Ignacio | ✔ Done |
| Propose three quality attributes ([#54](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/54)) | Ignacio | ✔ Approved in this meeting (see 4.3) |
| Turn the project context file into `AGENTS.md` ([#55](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/55)) | David | ✔ Done |
| Requirements of C2 ([#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33)) | Whole team | ✔ Done; the analysis of C2 and C3 is in progress (Rodrigo) |
| Tell Ignacio the hours worked and fill in the self-assessment | Whole team | ⏳ Partly done (see 4.1) |

## 4. Discussion and decisions

### 4.1 Hours worked
- Javier has already sent his hours. Rodrigo will send his when he finishes his part of the iteration, and Adam explained which tests he has already done. *(0:00:00–0:02:11)*
- Everyone sends their hours to David or Ignacio, by WhatsApp or Discord, so that they are recorded in the wiki and the report is coherent. *(0:02:05–0:03:04)*

### 4.2 Planning: we are behind schedule
- Ignacio changed the planned date of C1 from 28 October to 7 November, when it was finished, and made the first release (tag v0.1.0). The dates of the next iterations have to be changed. *(0:03:18–0:05:25)*
- The proposal of the agenda delivers C2 and C3 in the week from 9 to 15 November. Javier and Rodrigo have exams next week: C2 could be ready by Wednesday, but C3 needs more time, so both are planned for the end of the week. *(0:06:14–0:08:35)*
- Adam has no laptop this week; he can work in the mornings with another computer. If he cannot do the tests, Javier will have to do the implementation and the tests. *(0:12:14–0:14:32)*
- **Decided:** C2 and C3 are due next Sunday, 15 November. On Wednesday there is a short meeting to review the final draft of the theory report. Ignacio changes the milestones and the dates after the meeting. *(0:09:57–0:11:15, 0:54:46)*

### 4.3 Three quality attributes
- **Approved:** Security (non-repudiation), Functional suitability (functional appropriateness) and Usability (user error protection), as proposed in D-029. They were chosen because they do not force the team to change the plan. *(0:14:40–0:17:23)*

### 4.4 One client or several
- The specification says that the system must support desktop, mobile and web clients. Ignacio proposed keeping one desktop client, because developing more clients would take time that the team does not have. *(0:17:23–0:18:25)*
- Marcos pointed out that the communication between client and server is simulated with local calls, so several clients would make no sense without a real server. Javier thinks that Ismael may mean that the connection with each type of client should be an interchangeable piece, and that it should be asked. *(0:18:25–0:20:20)*
- **Decided:** one desktop client (D-027). The question is included in the email to Ismael (see 4.5). *(0:20:34–0:21:20)*

### 4.5 Maven modules
- The specification asks for one Maven submodule per component, and the Kickoff speaks of one module per application. Ismael has not answered #34. *(0:21:28–0:22:53)*
- Javier needs to know it before starting the implementation of C2: one package per component is easier for him, but changing it later would mean rewriting C1 and the next components. Ignacio thinks that one submodule per component is better, because it meets both documents and only C1 has to be moved now. *(0:22:53–0:24:22, 0:28:14)*
- **Decided:** Ignacio sends Ismael an email on Monday 9 November with all the questions of the agenda (Maven modules, clients and data in memory), and asks him in class if there is no answer. Javier waits for the answer before changing the structure of the modules. *(0:25:01–0:27:55)*

### 4.6 Organising the report
- **PR #81 approved:** D-026 to D-031 (effect of AI on the plan, one desktop client, plan totals and recovery, critical quality characteristics, Swing and data in memory, operational assumptions). Nobody objected. *(0:29:24–0:31:44)*
- **Optimism of AI:** David explained the three ways in which the report discounts it: the hours are estimated by the owner of each discipline and include reviewing what the AI produces, the estimate is corrected with the real hours, and a pessimistic scenario is tested in which AI only gives half of the expected saving. Nobody objected, so it stays as proposed (D-026). *(0:31:48–0:36:12)*
- The report is long (about 50 pages). David will see whether it can be shortened. Everyone reviews it by Wednesday 11 November, and Ignacio uploads it on Friday 13 November. *(0:36:12–0:37:50, 0:55:19)*

### 4.7 Ignacio's pull requests
- David pointed out that some pull requests of Ignacio were merged without the approval of another member, such as the last change to the component template. Ignacio explained that they were small changes made late at night, and that he cannot ask someone to approve them at that time. *(0:37:50–0:41:58)*
- David and Adam agreed that Ignacio can merge small changes himself. Javier proposed changing the rule in the guidelines if that is what the team does. Nothing was changed yet: D-001 still asks for the approval of a member who is not the author. *(0:40:08–0:41:05)*

### 4.8 Changes in C1
- The design of C1 has to be updated with the changes made during the implementation of UC18 and UC19. Marcos asked where to get the latest Visual Paradigm project: it is the one in the `doc` folder of `develop`, which is the single source of truth. *(0:43:57–0:46:30)*
- Marcos will add the changes of C1 when he does his part of the design of C2. *(0:46:31–0:46:39)*

### 4.9 Review comments on the diagrams
- Marcos said that the review comments that Javier writes with the help of his AI agent ask for many small corrections, and that fixing each one with its own pull request slows the team down. *(0:46:39–0:48:14)*
- **Agreed:** minor inaccuracies are written down and fixed together later; only important problems are fixed at once. Rodrigo uploads his analysis first, and then Marcos makes the small corrections. *(0:48:14–0:51:02)*

### 4.10 Rodrigo cannot access GitHub
- Rodrigo cannot log in to GitHub because of the two-factor verification, so he cannot upload his analysis of C2 and C3. The team helps him after the meeting. *(0:42:57–0:43:54, 0:45:16–0:46:30, 0:51:02–0:51:49)*

### 4.11 Testing and maintenance plan
- The testing plan, the test cases, the Maven test reports and the maintenance plan are delivered on 15 December, inside Iteration 11. Adam leads this work, and the rest of the team helps him when they finish their own tasks. *(0:51:49–0:53:22)*
- David pointed out that it is part of the planning, so it should be planned from the beginning. Adam starts it as soon as he has his laptop, this week or next weekend. *(0:53:22–0:54:40)*

### 4.12 Self-assessment and closing
- David reminded everyone to send their hours, to fill in Iteration 1 in [[Self-assessment and experience]], and to read the report before Friday. *(0:37:04, 0:42:27, 0:55:19–0:55:47)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Ignacio | Change the dates of the milestones and the traceability page | After this meeting | |
| Ignacio | Email Ismael the questions about Maven modules, clients and data in memory, and ask him in class if there is no answer | Monday 9 November | [#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34) |
| Ignacio | Correct the effort spreadsheet: formula of It3, estimate of C1 and days | Before 13 November | |
| Ignacio | Merge PR #81 | After this meeting | [#80](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/80) |
| Ignacio | Upload the theory report to Moodle | Friday 13 November | |
| Whole team | Review the theory report | Wednesday 11 November | |
| David | See whether the report can be shortened, and apply the team's corrections | Thursday 12 November | |
| Rodrigo | Upload the analysis of C2 and C3 with a pull request, once he has access to GitHub | As soon as possible | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33) |
| Marcos, Denis | Design of C2 and C3, including the changes of C1 | Sunday 15 November | |
| Javier | Implementation of C2 and C3, after the answer about the Maven modules | Sunday 15 November | |
| Adam | Testing of C2 and C3, and start of the testing and maintenance plan | Sunday 15 November | |
| Whole team | Send the hours worked and fill in the self-assessment | Before Wednesday 11 November | |

## 6. Hours
- **Meeting:** 56 min × 7 attendees = **6.5 person-hours**.

## 7. Errors detected
- The dates of Milestone 2 and the next milestones no longer match the plan, because C1 ended ten days late.
- Some pull requests were still merged by their author without the approval of another member (E-13).
- An outdated Visual Paradigm project was shared outside the repository; the valid one is always in `doc/` on `develop`.
- Rodrigo has lost access to GitHub because of the two-factor verification.

**Next meeting:** Wednesday, 11 November 2026 (short meeting to review the final draft of the theory report).
