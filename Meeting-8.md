# Meeting 8 – 15 November 2026

| | |
|---|---|
| **Date** | Sunday, 15 November 2026 |
| **Time** | 11:07 – 11:28 (20 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | End of Milestone 2 (C2, C3) and start of Milestone 3 (C4, C5) · pages: [[It2 C2 Configuration and integrations]], [[It3 C3 Patients]], [[It4 C4 Clinical orders]], [[It5 C5 Appointment planning]] |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Present (did not take part in the discussion) |
| Rodrigo Muñoz Martín | Analysis | Present |
| Adam Gouram El Bouhali | Testing | Present |
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- The agenda was published on this page before the meeting. Ignacio shared his screen with it.
- The meeting was held mostly in English, with some parts in Spanish. The agenda was finished at 0:17:58, and the rest of the meeting was conversation.

## 2. Agenda
1. Milestone 2: what is left
2. Patch of C1
3. Milestone 3: C4 and C5
4. Splitting the team between implementation and testing
5. Any other business and next meeting

## 3. Review of previous decisions and action items (from [[Meeting 7]])
| Action item | Who | Status at this meeting |
|---|---|---|
| Wait for Ismael's answer, and tell the team ([#34](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/34)) | Ignacio | ✔ Answered on 12 November, and the last four questions answered later (see 4.5) |
| Write the audit log to an append-only file, if Ismael does not answer ([#94](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/94)) | Javier | ✔ Not needed: Ismael answered that the data can stay in memory |
| Move C1 to its two submodules (D-032) | Javier | ✔ Done ([#104](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/104), [#105](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/105)) |
| Pull request with D-032, D-033 and the changes to AGENTS.md | David | ✔ Merged ([#91](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/91)) |
| Final version of the theory report | David | ✔ Version 1.0 |
| Upload the theory report to Moodle ([#95](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/95)) | Ignacio | ✔ Done |
| Design of C2 and C3 | Marcos, Denis | ✔ Done ([#102](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/102), [#107](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/107)) |
| Implementation of C2 and C3 | Javier | ⏳ UC17 merged ([#110](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/110), [#111](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/111)); UC20 and UC12 in progress (see 4.1) |
| Tests of C2 and C3 | Adam | ⏳ Tests of UC17 merged with #110 and #111; UC20 and UC12 after their implementation |
| Record in the issues of C1 who wrote and who uploaded each test | Ignacio, Javier | ✔ Done |
| Fill in the self-assessment of Iteration 1 ([#97](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/97)) | Whole team | ✔ Done |
| Change the issue titles to one version per component ([#96](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/96)) | Ignacio | ✔ Done |

## 4. Discussion and decisions

### 4.1 Milestone 2: what is left
- Javier has implemented UC17. He is working on the server of UC20 and has not started UC12, which he can do in parallel once the patch of C1 is approved. Everything should be implemented by the end of this morning. When he finishes, he tells Marcos and Denis what changed, so that they update the diagrams. *(0:00:07–0:01:31)*
- Adam is waiting for the implementation to start the tests. *(0:02:56)*

### 4.2 Patch of C1
- Javier explained that C2 needs permissions and interfaces of C1, and depending on the module of C1 would break our rule that the components are independent. So some interfaces of C1 move to `common`, where C2 and C3 can use them. The other option was to copy the code of C1 into C2 and C3, which he does not think is a good idea. *(0:01:41–0:03:44)*
- Rodrigo, Denis and Adam agreed. David checked with his agent that it does not break any decision. *(0:02:49–0:03:51)*
- **Agreed:** the patch is approved. Ignacio approves it in the issue ([#112](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/112)), and David records it as D-036 ([#113](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/113)). *(0:02:59–0:04:53)*
- Ignacio asked why #112 had been reopened. David explained that it had been closed when the patch was approved, but before it was done: the issue is closed once the patch is merged, and anyone can close it then. *(0:08:20–0:10:32)*
  - *After the meeting:* patch 1.2.2 was done as one patch for what UC20 (C2) and UC12 (C3) need from C1, so it also gives the permission `MANAGE_PATIENTS` to the Admissions staff. Ignacio approved it and it was merged at 11:47 ([#116](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/116)); D-036 is updated with it ([#117](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/117)).
  - *After the meeting:* the patient identifier, pending since [[Meeting 5]], is recorded as D-037 ([#117](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/117)): `patientId` generated by the server, the health card number as the unique `identifier`, and an optional `nationalId`, as proposed in #47 and agreed in #46. It was not discussed in this meeting.

### 4.3 Milestone 3: C4 and C5
- Milestone 3 is C4 and C5. Ignacio prefers to keep the meetings on Sundays, because a meeting on Wednesday would leave too little time to do both components. *(0:04:53–0:05:44)*
- **Agreed:** the next meeting is next Sunday, at the end of Milestone 3. *(0:05:30, 0:11:28)*
- The issues of C4 already exist, so the team can start working on them. Ignacio creates the issues of C5 today or tomorrow and tells the team. *(0:05:51–0:06:20)*

### 4.4 Splitting the team between implementation and testing
- Ignacio explained what the professor said in class: in the lab sessions the group will be split into small groups, one implements, one designs the tests and one implements the tests that the designers have created. It is not clear yet what Ismael expects from the team. No decision was taken. *(0:06:20–0:07:31)*
### 4.5 Ismael's answers
- Ignacio had not seen that Ismael had answered the last four questions. Javier asked for the answers to be published where the team can find them. They are recorded in the status of D-027, D-030 and D-032 ([#113](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/113)), and the one about pull requests approved by their own author is noted in E-13. *(0:07:31–0:09:04)*

### 4.6 What changed since Meeting 7
- Ignacio went through the new rules of the agenda: one submodule and one version per component, the client branch created from the server branch, the JaCoCo coverage threshold, Javadoc written with the code, and Claude Code when the Copilot quota runs out. *(0:11:28–0:12:09)*
- **Fewer questions before planning:** Javier asked 25 questions in the sub-issues of C2 and C3. Ignacio said that implementation is a bottleneck: every iteration goes smoothly until implementation, and then many questions appear. Javier answered that implementation is the hardest part, and that some questions touch the design and need its approval; he had already marked some as optional and told the agent to ask only the important ones. *(0:12:09–0:14:44)*

### 4.7 Hours
- David reminded everyone that the hours of Iterations 2 and 3 are sent separately for the server and for the client (D-035). Ignacio explained Ismael's answer: they are two different systems, so the time of each phase is split between the client and the server. *(0:15:46–0:17:58)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Javier | Patch of C1 1.2.2, in its own pull request | Today | [#112](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/112) (done: [#116](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/116)) |
| Javier | Implementation of UC20 and UC12, and tell Marcos and Denis what changed | Today | [#43](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/43), [#42](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/42), [#46](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/46), [#45](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/45) |
| Marcos, Denis | Update the diagrams of C2 and C3 with the changes of the implementation | After the implementation | [#114](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/114) |
| Adam | Tests of UC20 and UC12 | After the implementation | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33), [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) |
| Ignacio | Review and approve D-036 | Today | [#113](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/113) (merged) |
| Ignacio | Create the issues of C5, and tell the team | Today or tomorrow | |
| Whole team | Start C4 and C5 | Sunday 22 November | [#65](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/65) |
| Whole team | Send the hours of Iterations 2 and 3, split between server and client | This week | [#115](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/115) |

## 6. Hours
- **Meeting:** 20 min × 7 attendees = **2.3 person-hours**.

## 7. Errors detected
- Ignacio had not seen Ismael's answers to the last four questions.
- Issue #112 was closed when the patch was approved, before it was done.
- Implementation is a bottleneck: 25 questions in the sub-issues of C2 and C3 before planning them, most of them about the screens (E-19).

**Next meeting:** Sunday 22 November (end of Milestone 3).
