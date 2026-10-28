# Meeting 5 – 28 October 2026

| | |
|---|---|
| **Date** | Wednesday, 28 October 2026 |
| **Time** | 11:10 – 12:05 (55 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | End of Iteration 1 (C1) – Milestone 1; start of Iteration 2 (C2) |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Present from 0:14:44 (late, ill) |
| Rodrigo Muñoz Martín | Analysis | Present |
| Adam Gouram | Testing | Present |
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- The agenda was posted before the meeting.
- The meeting started in Spanish and continued in English when Denis joined. *(0:14:44)*
- Ignacio had microphone problems for a few minutes. *(0:13:46–0:14:38)*
- David presented the review of the proposed decisions, and Ignacio shared his screen with the plan and the decisions.

## 2. Agenda
1. Review of Meeting 4: action items, #34 (questions to Ismael) and #35 (`common` module)
2. End of Iteration 1 (C1): design done, implementation and testing pending; Milestone 1 is due today
3. Release v0.1.0 when C1 ends
4. Hours worked until Milestone 1
5. Plan: total without AI and introduction added to the Planification page
6. Decisions to confirm: D-018 and the new proposals
7. PR #51 (issue templates)
8. Proposal: group the small tasks of a meeting as checkboxes inside one issue (change to D-010)
9. Branches that do not follow D-015
10. Start of Iteration 2 (C2)
11. Self-assessment
12. Any other business and next meeting

## 3. Review of previous decisions and action items (from [[Meeting 4]])
| Action item | Who | Status at this meeting |
|---|---|---|
| Link the estimate spreadsheet from the Planification page | Ignacio | ✔ Done |
| Ask Ismael about the level of detail of the estimate and the `common` module ([#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34)) | Ignacio | ⏳ Email sent; waiting for the answer (see 4.7) |
| Assign the C1 issues to the team | Ignacio | ✔ Done |
| Design of the C1 use cases | Marcos, Denis | ✔ Client ([#48](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/48), Marcos) and server ([#49](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/49), Denis) merged |
| Implementation of the C1 use cases | Javier | ⏳ Started |
| Testing of the C1 use cases | Adam | ⏳ Waiting for the implementation |
| Update DECISIONS.md with D-010 to D-017 ([#29](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/29)) | David | ✔ Merged in PR [#37](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/37) |
| Add a table to the Self-assessment page ([#36](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/36)) | David | ✔ Done |
| Add the `common` module to the Maven structure ([#35](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/35)) | To be assigned | ⏳ Waiting for Ismael's answer |
| Write down the hours worked until the next milestone | Whole team | ⏳ Partly reported in this meeting (see 4.1) |

## 4. Discussion and decisions

### 4.1 Hours of Iteration 1 and realism of the estimate
- Hours reported for C1: requirements, done together by the team, about 1 hour; analysis (Rodrigo), about 1.5–2 hours for the three use cases; design of the server (Denis), about 2 hours; design of the client (Marcos), about the same. *(0:00:00–0:01:31, 0:14:44, 0:15:51–0:17:16)*
- Javier estimates between 40 minutes and 1.5 hours per use case for the implementation, depending on its size. *(0:01:53, 0:06:21)*
- Rodrigo and Ignacio agreed that the plan is not realistic in days: it assumes 8 hours of work per day, so each phase would end in one day. They proposed assuming fewer hours per day (2 to 4) and asking Ismael if needed. Rodrigo also suggested lowering the hours with AI and raising the hours without AI. *(0:02:12–0:07:45)*
- Adam asked whether all his testing hours count as hours with AI. Javier explained that the hours without AI are an estimate, obtained by applying how much time the AI saves. *(0:06:46–0:07:26)*
- Only the hours of this iteration are counted. Each member tells Ignacio their hours when they finish their phase, and Ignacio updates the spreadsheet and the wiki. *(0:07:52, 0:20:45)*

### 4.2 End of Iteration 1 (C1)
- C1 is not finished on the date of Milestone 1: the implementation (Javier) has started and the testing (Adam) is pending. Javier expects to finish today or tomorrow, and Adam can do the testing this week. *(0:08:32–0:10:47)*
- Ignacio reminded the team that the milestones are orientative: the final deadline is 15 December. If an iteration does not end on time, its milestone date is changed and the change is recorded. The first iteration was slower because the team was still learning to work with GitHub and the agents. *(0:08:42–0:09:31, 0:09:31–0:10:11)*
- Meanwhile, the rest of the team starts the requirements and analysis of the next components, in a chain. The issues of C2 and C3 are already created, and Ignacio creates those of C4 after the meeting. *(0:07:52–0:08:32)*

### 4.3 Design of C1
- Marcos and Denis made the design class diagrams of the three use cases (client and server), which are in the `doc` folder of `develop`. Rodrigo's analysis has a communication diagram per use case, merged into one analysis class diagram. *(0:10:56–0:12:31)*
- Marcos asked how the client interfaces communicate with the server. Ignacio answered that the interfaces between the client presentation and the server go in the `common` module (D-016). *(0:12:32–0:13:46)*
- In the client diagram, one class is too small to show its name; it is corrected with a pull request. *(0:13:52–0:14:32)*

### 4.4 GitHub CLI
- Ignacio showed the GitHub CLI (`gh`), which the team uses, together with GitHub Copilot, to manage the issues, the pull requests and the wiki from the command line. *(0:17:16–0:20:03)*

### 4.5 Plan, templates, milestones and branches
- The total without AI and the introduction are on the Planification page. *(0:20:45–0:21:35)*
- PR #51 (issue templates): David reviewed it; it only has small changes and can be approved. *(0:21:35–0:22:49)*
- Milestones 3 to 7 and PR #51 were created by GitHub Copilot from the dates Ignacio gave it, without Ignacio having asked it to change the repository. They are correct and are kept. *(0:22:49–0:23:16)*
- Branches: the branches named only `release` and `hotfix` prevent creating `release/x.y.z` and `hotfix/x.y.z` branches, because Git cannot have a branch with the same name as a folder of branches (the same happened with `feature`). Ignacio will solve it. *(0:23:16–0:24:54)*

### 4.6 Decisions
- **D-018** (issues of a component created in advance) is approved: it is how the issues of C2 and C3 were created. *(0:25:45–0:26:55)*
- The decisions proposed with GitHub Copilot were reviewed one by one, following David's review. Approved, to be added to DECISIONS.md: *(0:26:55–0:27:53, 0:45:28–0:46:05)*
  - The effort estimate is kept only in the component issue (and in the plan), not in the use case issues.
  - One milestone per delivery date (a milestone can cover several iterations).
  - Order of the module versions within an iteration: a use case that depends on another one of the same iteration takes the higher version; otherwise the order is free.
  - Records are deactivated, never deleted.
  - Each component owns its data, and the interfaces of components not delivered yet are declared and simulated.
  - Discharging a patient deactivates their record, and inactive patients cannot receive new orders or appointments (assumption of #47).
- **Patient identifier:** Marcos pointed out that the national ID and the health card number are not the same. The team has to choose one of them, or accept both, with the requirements of C3. *(0:38:07–0:40:30)*
- **Editing and cancelling orders (C4):** Ignacio proposed adding them to FR06. Marcos warned that adding functionality that is not in the requirements goes against planning everything from the beginning. It is decided with the requirements of C4. *(0:41:38–0:43:28)*
- The other proposals (integration modes, configuration changes not retroactive, details of the orders) are decided when their iteration starts, and the ones that are only conventions or tool settings are not added. *(0:45:28–0:46:05)*

### 4.7 Questions to Ismael and the `common` module
- David reminded the team of #34 and #35. Agreed: Ignacio asks Ismael anyway; if the answer is that it is the team's decision, the team decides. Ignacio has already emailed him, and the answer is pending. *(0:47:26–0:49:21)*

### 4.8 Context file for the AI agents (AGENTS.md)
- Ignacio showed the project context file he made with GitHub Copilot. Marcos proposed calling it `AGENTS.md` and placing it in the root of the repository, because agents read it automatically, and it also shows Ismael how the team uses AI. Javier and Rodrigo agreed, and Javier proposed adding instructions for GitHub Copilot, such as reading the context first and asking for permission. *(0:28:02–0:31:59)*
- David pointed out that the file has errors (for example, the `common` module does not exist yet) and that it is better to split it into a short file with the rules and another one with the context, so that GitHub Copilot does not get lost. Javier proposed looking at how professional projects organise these files. Ignacio passes the file to David to review it. *(0:32:06–0:33:40)*

### 4.9 Quality attributes
- The professor asked the team to choose three quality attributes. Ignacio will read the slides and propose them. *(0:43:28–0:44:21)*

### 4.10 Self-assessment and work assignment
- Everybody fills in the [[Self-assessment and experience|Self‐assesment and experience]] page: the table with how they feel at each stage, and a dated comment. *(0:17:16, 0:34:51–0:36:47)*
- Next steps: Javier and Adam finish the implementation and testing of C1, everybody reports their hours, and the team starts the requirements of C2. *(0:50:56–0:51:45)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Javier | Implementation of the C1 use cases | As soon as possible | [#12](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/12)–[#17](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/17) |
| Adam | Testing of the C1 use cases | This week | [#12](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/12)–[#17](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/17) |
| Ignacio | Change the date of Milestone 1 and record it | When C1 ends | [#57](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/57) |
| Ignacio | Create the C4 issues | After this meeting | (the C4 issues themselves) |
| Ignacio, David | Add the approved decisions to DECISIONS.md | Before Meeting 6 | [#52](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/52) |
| Ignacio | Ask Ismael about the estimate and the `common` module (email sent, waiting for the answer) | Next class | [#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34) |
| Ignacio | Solve the `release` and `hotfix` branches | Before the first release | [#53](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/53) |
| Ignacio | Propose three quality attributes | Before Meeting 6 | [#54](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/54) |
| David | Review the project context file for GitHub Copilot and turn it into `AGENTS.md` | Before Meeting 6 | [#55](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/55) |
| Marcos | Correct the class that is too small in the client design diagram | Before the C1 implementation ends | [#56](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/56) |
| Whole team | Requirements of C2 | Iteration 2 | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33) |
| Whole team | Tell Ignacio the hours worked when finishing each phase, and fill in the self-assessment | Ongoing | |

## 6. Hours
- **Meeting:** 55 min × 6 attendees + 40 min (Denis) = **6.2 person-hours**.
- **Work in Iteration 1 reported in the meeting:** requirements about 1 h (team), analysis 1.5–2 h (Rodrigo), server design about 2 h (Denis), client design about 2 h (Marcos). The rest is sent to Ignacio when each phase ends (see 4.1).

## 7. Errors detected
- C1 did not end on the date of Milestone 1: the implementation and testing are still pending.
- The branches `release` and `hotfix`, without a version, block the Git Flow branches `release/x.y.z` and `hotfix/x.y.z`.
- GitHub Copilot created milestones and a pull request in the repository without being asked to, and the context file made with it contained wrong information. Lesson: the agent suggests, the team decides (D-008), and its output is reviewed before using it.

**Next meeting:** Sunday, 8 November 2026, 12:00 (Ignacio cannot meet on Wednesday 4 November).
