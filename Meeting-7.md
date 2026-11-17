# Meeting 7 – 11 November 2026

| | |
|---|---|
| **Date** | Wednesday, 11 November 2026 |
| **Time** | 11:04 – 11:53 (49 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | Iterations 2 and 3 (C2, C3); closing of Theory Assignment 1 · pages: [[It2 C2 Configuration and integrations]], [[It3 C3 Patients]] |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Present (did not take part in the discussion) |
| Rodrigo Muñoz Martín | Analysis | Present |
| Adam Gouram El Bouhali | Testing | Joined at the end (0:48:29): he overslept with his phone switched off |
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- The agenda and version 0.7 of the theory report were sent to the team before the meeting.
- Ignacio shared his screen with the agenda, the report and the GitHub Insights of the repository.
- The meeting was held mostly in English, with some parts in Spanish. It lost focus for a few minutes (0:38:00–0:41:00) and went back to the agenda.

## 2. Agenda
1. Answers from Ismael
2. The professor's reference repository: Maven modules, database, environments and rollback, testing
3. Review of AGENTS.md with what we saw in class
4. Theory Assignment 1, version 0.7
5. Closing the report
6. Status of C2 and C3
7. Any other business and next meeting

## 3. Review of previous decisions and action items (from [[Meeting 6]])
| Action item | Who | Status at this meeting |
|---|---|---|
| Change the dates of the milestones and the traceability page | Ignacio | ✔ Done (milestones on 15/11, 22/11, 29/11, 06/12 and 09/12) |
| Email Ismael about Maven modules, clients and data in memory ([#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34)) | Ignacio | ⏳ Sent again on 10 November; no answer yet (see 4.1) |
| Correct the effort spreadsheet: formula of It3, estimate of C1 and days | Ignacio | ✔ Done: 243.2 h, 29 days and 9,080 € (E-15 closed) |
| Merge PR #81 | Ignacio | ✔ Done (8 November) |
| Review the theory report | Whole team | ✔ Version 0.7 reviewed in this meeting (see 4.5) |
| Send the hours worked and fill in the self-assessment | Whole team | ✔ Hours of the seven members recorded; ⏳ self-assessment of Iteration 1 still missing for some members |
| Upload the analysis of C2 and C3 ([#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33)) | Rodrigo | ✔ Done ([#87](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/87)) |
| JaCoCo coverage in the build ([#89](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/89)) | Adam | ✔ Done and merged ([#90](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/90)): C1 covers 93 % of lines and 91 % of branches |
| README of the repository | David | ✔ Done and merged ([#88](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/88)) |

## 4. Discussion and decisions

### 4.1 Answers from Ismael
- Ismael has not answered yet. He told Ignacio on 10 November that he would answer that night or the next morning. Javier suggested writing to him again; Ignacio prefers not to insist. *(0:00:29–0:02:26)*
- **Agreed:** we wait until this afternoon. If there is no answer, the team decides on its own on the points that were asked (see 4.3). *(0:01:36, 0:14:28)*

### 4.2 Maven modules (D-032)
- David explained that the professor's repository has one Maven submodule per component, as we discussed in Meeting 6, and that the agenda already explains it. *(0:02:26–0:04:07)*
- **Agreed:** we follow the same structure even if Ismael does not answer. Javier moves the components to their own submodules (D-032). *(0:03:33, 0:43:07)*

### 4.3 Quality characteristics
- **Security (non-repudiation):** our audit log is in memory and is lost when the program closes. Ignacio thinks that writing it to a file that is only appended to is a small change. **Agreed:** if Ismael has not answered by this afternoon, the audit log is also written to a file. *(0:13:11–0:14:39)*
- **Functional suitability:** a test with a user without the permission for each use case is kept for the next components. *(0:14:39–0:15:47)*
- **Usability (user error protection):** Javier explained that C1 already asks for confirmation before assigning or revoking a role, and that its forms are tested by hand and with tests. David explained that from now on every form has to be validated in the client and again in the server, because the server cannot trust what it receives. Javier takes it into account for the next components. *(0:15:47–0:18:29)*

### 4.4 Environments and rollback
- Ignacio asked whether we need the five environments of the professor's repository (dev, test, alpha, beta and demo). Marcos said that five stages make no sense for this project: even big real projects usually have development, staging and production, and the professor needs more because he has a separate server and a database. Javier said that it was not explained in class. *(0:18:35–0:22:54)*
- **Agreed:** we keep the proposal of section 19.9 of the report: the three environments that we already have (each laptop, the CI build and the tags on `main`) and a rollback by checking out the last good tag. We do not add a deployment with a server JAR, because the communication between client and server is simulated through interfaces. *(0:21:38–0:23:58)*

### 4.5 Review of AGENTS.md
- **The professor's repository as a reference (Javier's proposal):** when the agent has a doubt, it may check the professor's repository, explain to us how he solved it, and the team decides. It is only an inspiration and nothing is copied literally. David pointed out that several of his decisions are different from ours (an H2 database because Reliability is one of his characteristics, Spring Boot). **Agreed:** a short text is added to AGENTS.md saying this. *(0:04:07–0:07:48)*
- **Tests:** Ignacio asked whether the way of testing explained in class is test-driven development. David explained that it is not: the team designs the test cases and the agent writes and runs them; in test-driven development the tests are written before the code. *(0:24:36–0:25:46)*
- **Javadoc:** Javier asked whether we have to document the classes as the professor does. Marcos explained that the agent can write the Javadoc in the code and that one Maven command generates the HTML pages. **Agreed:** the agent writes the Javadoc every time it implements something, and this is added to AGENTS.md. *(0:31:57–0:33:45)*

### 4.6 What was said in class
- **Group work in class:** after this deliverable, the professor will split each team into small groups in the lab: one implements, one designs the test cases and one implements the tests, and he assesses it in class. Ignacio thinks it will be next Tuesday, so the whole team should attend. *(0:25:46–0:27:00)*
- **Branches:** the agent of the professor's repository deleted its branches after each pull request, and he was not happy about it. The branches of the pull requests are kept, as the Kickoff says. *(0:27:00–0:29:09)*
- **GitHub Insights:** Javier explained that the professor will compare the plan and the report with the commits and the network graph of the repository, and that it is better to recognise our mistakes than to say something that is not true. Adam appears with only one commit because his laptop was being repaired during Iteration 1. **Agreed:** this is written in the issues and in the report. *(0:08:28–0:11:46, 0:44:15–0:47:08)*
  - *Checked in the history after the meeting:* Adam designed the tests of UC22 and wrote them with an AI agent, Ignacio uploaded them (`7c990b3`) and Javier moved them to the right branches (`a7286a9`, `13593b3`). The tests of UC19 and UC18 were written by Javier with the agent.

### 4.7 Theory Assignment 1, version 0.7
- **Weights of the quality model (section 22.1) and thresholds (section 23):** approved. Ignacio had already added the weights to the report. *(0:29:09–0:30:28)*
- **Real hours of C1:** 54.5 hours against 22 estimated. Most of the difference is work outside the estimate. Ignacio asked whether to change the estimate of the next components: no, the estimate stays and a comment explains the difference. *(0:41:20–0:42:02)*
- **Rodrigo's suggestions:**
  - Count the time of the meetings, because without it the project looks cheaper than it is. The meetings are recorded on the wiki, and the report will link to them. *(0:30:42–0:31:04)*
  - The report only names GitHub Copilot. The professor said that another AI tool can be used when the Copilot quota runs out, so the report will say "GitHub Copilot and other agents". *(0:31:04–0:31:57)*
  - The report says that AI saves the most time in implementation, and implementation is what took longest. Ignacio and David explained that implementation is the heaviest discipline and that the person who uses the agent still has to write the prompts and review every change. The report will explain it better. *(0:34:29–0:36:33)*
  - The report says one component per iteration, but in Iteration 2 Rodrigo analysed C2 and C3. This is corrected in the report. *(0:43:15–0:44:05)*
- **Component owners (section 14.3):** each component is signed off by one owner. No objections. *(0:34:29)*
- **Component tag:** the professor puts a version per component; our template asks for a component tag that the report does not define. It is not a problem; it is changed with the move to submodules. *(0:41:05–0:41:22)*

### 4.8 Pull requests and decisions
- David asked for the approval of his pull request with the new decisions (D-032 and D-033) and the changes to AGENTS.md. The README pull request (#88) was approved and merged on 10 November. *(0:42:16–0:42:48)*

### 4.9 Status of C2 and C3
- Marcos and Denis do the design of C2 and C3 today. Javier continues the implementation after his exam. If C2 and C3 are not ready on Sunday 15, the milestones would have to move again. *(0:42:48–0:45:20)*

### 4.10 Self-assessment and closing
- Rodrigo found text in his self-assessment that he had not written; it was a joke by Ignacio, who has already changed it. Everyone fills in Iteration 1 in [[Self-assessment and experience]]. *(0:36:48–0:38:04, 0:48:14–0:48:49)*
- Adam joined at the end of the meeting. *(0:48:29)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Ignacio | Wait for Ismael's answer, and tell the team | This afternoon | [#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34) |
| Javier | Write the audit log to an append-only file, if Ismael does not answer | After the answer | [#94](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/94) |
| Javier | Move C1 to its two submodules (D-032), before implementing C2 | Before C2 | [#93](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/93) |
| David | Pull request with D-032, D-033 and the changes to AGENTS.md (professor's repository as inspiration, tests designed by the team, Javadoc) | 12 November | [#91](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/91) (merged) |
| David | Final version of the report: approved weights and thresholds, AI tools, meeting hours, AI saving in implementation, several components per iteration, tests written by other members | 12 November | Done (version 1.0) |
| Ignacio | Upload the theory report to Moodle | Friday 13 November | [#95](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/95) |
| Marcos, Denis | Design of C2 and C3 | Today | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33), [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) |
| Javier | Implementation of C2 and C3 | Sunday 15 November | [#40](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/40), [#39](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/39), [#43](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/43), [#42](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/42), [#46](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/46), [#45](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/45) |
| Adam | Tests of C2 and C3 | Sunday 15 November | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33), [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) |
| Ignacio, Javier | Record in the issues of C1 who wrote and who uploaded each test (UC22: Adam, uploaded by Ignacio and Javier; UC19 and UC18: Javier) | Before the report is uploaded | Done: [#12](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/12) to [#17](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/17), [#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8) |
| Whole team | Fill in the self-assessment of Iteration 1, and attend the lab class next week | Next week | [#97](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/97) |
| Ignacio | Change the issue titles to one version per component (D-032) | When C1 is moved | [#96](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/96) |

## 6. Hours
- **Meeting:** 49 min × 6 attendees (Adam only joined at the end) = **4.9 person-hours**.

## 7. Errors detected
- The tests of C1 do not appear in the name of the testing owner: those of UC22 were designed by Adam and written by him with an AI agent, but uploaded by Ignacio and Javier, and those of UC19 and UC18 were written by Javier. It was not recorded in the issues (E-16).
- The report said one component per iteration, while Iteration 2 includes the analysis of C2 and C3.
- A member edited the self-assessment of another member.
- A member missed the meeting because he overslept.

**Next meeting:** to be agreed (end of Milestone 2, Sunday 15 November).
