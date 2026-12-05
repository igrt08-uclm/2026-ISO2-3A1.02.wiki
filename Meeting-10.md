# Meeting 10 – 29 November 2026

| | |
|---|---|
| **Date** | Sunday, 29 November 2026 |
| **Time** | 19:28 – 19:48 (20 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | End of Milestone 4 (C6, C7) · pages: [[It6 C6 Patient portal]], [[It7 C7 Execution and reports]] |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Absent |
| Rodrigo Muñoz Martín | Analysis | Absent |
| Adam Gouram El Bouhali | Testing | Present |
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- The agenda was published on this page before the meeting, temporarily in Spanish.
- The meeting was held in Spanish.

## 2. Agenda
1. Agents and issue assignment (proposed by Ignacio)
2. Milestone 3: closed
3. Milestone 4 (due 29 November)
4. Open questions of the analysis of C6 and C7
5. PlantUML: error paths of the sequence diagrams
6. T2, testing part
7. Any other business and next meeting

## 3. Review of previous action items (from [[Meeting 9]])
*Not reviewed one by one in the meeting; status taken from GitHub.*

| Action item | Who | Status at this meeting |
|---|---|---|
| Patch of C1 1.2.4 | Javier | ✔ Done ([#173](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/173)) |
| Patches of C2 and C3 to relax the reads | Javier | ✔ Done ([#174](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/174), [#175](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/175)) |
| Physician of a clinical order (AN-C4 D31) | Rodrigo | ⏳ Done in the code, documents pending ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178), see 4.2) |
| Requirements of the next milestone | Ignacio | ✔ Done; the issue is still open ([#179](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/179)) |
| T2 – P1, Step 1: program | Ignacio, Marcos | ✔ Done ([#156](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/156)) |
| Repository of P1 | Marcos | ✔ Done ([#165](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/165)) |
| Meeting of pair 3 and pull request of P3 | David, Rodrigo, Denis | ✔ Done ([#162](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/162)) |
| Migration to PlantUML | Marcos | ✔ Done ([#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177), follow-up in 4.5) |

## 4. Discussion and decisions

### 4.1 Agents and issue assignment
- Ignacio read his proposal (the agent assigns itself the sub-issue before starting) and agreed with it. David added that the agent should also move the issue to *In progress* by itself, so that it is not done by hand, and create the branch. *(0:00:20–0:00:55)*
- On the branches, Ignacio said that the agent should not create them, because the rules say so. *(0:00:58–0:01:55)*
- **Agreed:** the proposal that the agent takes care of the assignment of the issue; nobody objected.
- Who stays responsible when the assignment is removed, or whether a label is used instead, was not decided.

### 4.2 Milestone 3
- **Releases:** Ignacio said that the GitHub Releases of v0.4.0 and v0.5.0 have to be there, that he had not remembered them, and that it could be done after the meeting. *(0:02:05–0:02:26)*
- **UC10 and UC01:** Adam said that he had uploaded the two branches of UC10, server and client, and that the testing of UC10 was finished. David asked not to merge yet, because UC01 and UC10 would conflict. Javier said that both only touch `common` and that they have to be merged in order. *(0:02:37–0:03:12)*
- **Physician of a clinical order ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178)):** only the documents are missing (AN-C4 D31 and the analysis diagram of C4). **Agreed:** Rodrigo does it. *(0:03:50–0:04:46)*
- **Test reports (S.04.02):** the professor asked to publish the Surefire and JaCoCo reports, generated with `mvn site` and linked from the wiki. **Agreed:** Adam does it ([#258](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/258)). *(0:04:51–0:05:41)*

### 4.3 Milestone 4
- Ignacio said that Milestone 4 was due that day, that requirements and design were done and the patches merged. *(0:06:23–0:06:46)*
- **Manual test of the UC10 client:** **Agreed:** Adam does it. *(0:06:46–0:07:31)*
- David told Marcos that each pull request of UC10 has questions that Design has to confirm. *(0:08:17–0:09:14)*
- David proposed doing UC09, as he had done UC10, and Javier doing UC04, to try to finish that day. No explicit answer was given. *(0:09:45)*
- **Dependencies:** the team talked about implementation and testing waiting for each other, both for writing the tests and for merging them. *(0:09:50–0:11:16)*
- **Reviews:** Ignacio said that he would be awake during the night and could review and approve the pull requests. **Agreed:** Ignacio reviews them. *(0:11:37)*
- No new dates for the milestone were set.

### 4.4 Open questions of the analysis of C6 and C7
- **Point 8 (Requirements):** the two requirements questions were confirmed as the designs had chosen: the survey of UC04 has four aspects scored from 1 to 5, and a report of UC09 goes from *DRAFT* to *VALIDATED*, without *READY*. *(0:11:58–0:12:19)*
- **Points 3 and 6:** the team did not take an explicit decision. At the end of the meeting David said that these questions were left to what the AI agent proposes. *(0:19:05–0:19:50)*

### 4.5 PlantUML: error paths of the sequence diagrams
- Ignacio read the proposal (draw the alternative paths as `alt`/`else` boxes in each diagram) and agreed with it; Marcos acknowledged it. *(0:12:20–0:13:05)*
- **Agreed:** the alternative paths are added. Who completes the diagrams was not said.

### 4.6 T2, testing part
- David said that P1 and P3 were finished. Only step 3 of P2 (pair 1) was left. *(0:13:02–0:13:30)*
- Ignacio said that he would do it right away and leave a pull request. Marcos said that he would review it. *(0:13:20–0:13:40)*
- **Dates:** Ignacio read the proposal (step 3 of P2 by 10 December, possibly that same day, and the ZIP by 13 December) and said that he would upload it. *(0:13:44–0:14:10)*

### 4.7 Any other business
- Javier asked what is left of the project. David said that the last milestone has only one component. *(0:14:04–0:14:50)*
- **Order of the merges:** first the UC10 server ([#255](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/255)) and then the UC10 client ([#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256)). *(0:16:23–0:16:32)*
- **Records:** David reminded the team that some self-assessments, tokens and hours were missing. Javier said that he would do it then. *(0:17:40–0:18:08)*
- **Conflicts of UC01:** David explained to Javier that, before opening the pull requests of UC01, `develop` has to be merged into both branches (without rebase) and the conflicts solved. *(0:18:10–0:18:55)*
- **Versions:** UC01 and UC10 use the same snapshot versions. David proposed that UC10, merged first, keeps them (`common` 1.14.0-SNAPSHOT, `client-c1-access` 1.2.10-SNAPSHOT) and UC01 takes the next ones (1.15.0 and 1.2.11); nobody objected. *(0:18:55–0:19:26)*

*After the meeting (from GitHub): Ignacio approved and merged [#255](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/255) and [#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256) (the manual test of the client was still pending in the pull request) and approved [#257](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/257) (UC01 server); Marcos opened [#259](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/259) with the alternative paths.*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Ignacio | Create the GitHub Releases of v0.4.0 and v0.5.0 | After the meeting | [#261](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/261) |
| Rodrigo | AN-C4 D31 to *Agreed* and analysis diagram of C4 | Not set | [#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178) |
| Adam | Test reports (Surefire and JaCoCo) and wiki page | Not set | [#258](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/258) |
| Adam | Manual test of the UC10 client | Not set | [#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256) (merged) |
| Ignacio | Review and approve the open pull requests | That night | — |
| Javier | Merge `develop` into the UC01 branches, solve the conflicts and take the next versions | Before the pull requests | [#188](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/188), [#189](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/189) |
| Marcos | Alternative paths in the sequence diagrams (pull request opened after the meeting) | Not set | [#259](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/259) |
| Ignacio (Marcos reviews) | T2 – P2, Step 3: JUnit tests | 10 December at the latest | [#161](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/161) |
| Ignacio | Upload the ZIP with the three PDFs | 13 December | [#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166) |
| Members with missing records | Self-assessment, tokens and hours | Not set | — |

## 6. Hours
- **Meeting:** 20 min × 5 attendees = **1.7 person-hours**.

## 7. Errors detected
- The GitHub Releases of v0.4.0 and v0.5.0 were not created when the versions were tagged (0:02:05).
- Milestone 4 was due on the day of the meeting with UC01 not merged and UC09 and UC04 not started (0:06:23).
- Implementation and testing wait for each other, which delays the use cases (0:09:50).
- The pull request of the UC10 client was merged with its manual test pending.

**Next meeting:** no further meeting was held; the pending work of Iteration 11 was coordinated by chat and in GitHub (see issue #405).
