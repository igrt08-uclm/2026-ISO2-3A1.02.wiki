# Meeting 10 – 29 November 2026

| | |
|---|---|
| **Date** | Sunday, 29 November 2026 |
| **Time** | 19:00 |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | End of Milestone 4 (C6, C7) · pages: [[It6 C6 Patient portal]], [[It7 C7 Execution and reports]] |

*Agenda published before the meeting. The minutes will be written on this page after the meeting.*

## Agenda
1. **Agents and issue assignment (proposed by Ignacio).**
   - D-041 already asks the member to assign the sub-issue to themself and move it to *In progress* before starting.
   - **Proposal:** the agent does it itself when it starts working on an issue, and removes the assignment when it finishes, so that two agents never work on the same issue. It replaces the idea of an orchestrator of agents.
   - **To decide:** who stays as the owner of the issue once the assignment is removed, or whether a label such as `agent-working` is used instead.

2. **Milestone 3: closed.**
   - C4 and C5 are tagged on `main` as [v0.4.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/v0.4.0) (25/11, [#234](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/234)) and [v0.5.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/v0.5.0) (26/11, [#241](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/241)), three and four days after the due date (E-21).
   - **Releases:** only the tags exist. The GitHub *Releases* page (the one with the notes of each version, as v0.1.0 to v0.3.0 have) was not created for v0.4.0 and v0.5.0.
   - **Physician of the order ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178), Rodrigo):** in Meeting 9 we agreed that every clinical order records which physician asked for it. The code already does it (`ClinicalOrder` has `requester`, set by the server). Only the documents are missing: AN-C4 D31 still says *To confirm*, and the analysis diagram of C4 does not show it. When both are updated, #178 can be closed.
   - **Test reports (lab session S.04.02):** in that session the professor asked us to publish the test results: the Surefire report (which tests pass or fail) and the JaCoCo report (coverage), generated with `mvn site` and linked from a wiki page *Test Reports*. Today the parent `pom.xml` only runs JaCoCo to check the 80 % (D-033); it has no `<reporting>` section, and the wiki has no *Test Reports* page.
   - **To decide:** who creates the two Releases, and who adds the test reports.

3. **Milestone 4 (due today, 29/11).**
   - **Done:** requirements ([#179](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/179)), analysis ([#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217), [#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218)) and design ([#224](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/224), [#225](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/225)) of C6 and C7.
   - **Patches for C6 and C7, merged today:** C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)), C3 1.0.2 ([#250](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/250)) C4 1.1.1 ([#251](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/251)) and C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)).
   - **Patch still to do:** C2 1.1.3 ([#246](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/246), Javier). It needs the approval of the owner of C2.
   - **Not started:** the implementation of UC01, UC04, UC10 and UC09. There are no pull requests yet, and all their sub-issues ([#187](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/187) to [#199](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/199)) are still assigned to David.
   - **To decide:** who does each client and server sub-issue, and the new dates. As in Milestone 3, the due date stays as it is, so that the delay can be seen.

4. **Open questions of the analysis of C6 and C7** (Rodrigo). When he analysed C6 and C7, he found 8 things they need from components that are already finished (C1, C3, C5), or that only Requirements can answer. Five are already solved by the patches; three are still open. The full list is in the section below.
   - **Point 3 – Which physician belongs to each patient?** C7 needs it (for example, so that a physician sees the worklist of their own patients), but a `Patient` has no assigned physician. **To decide:** who assigns it. Proposal: the admissions staff, when they register or modify the patient in UC12 (a patch of C3).
   - **Point 6 – Reschedule requests.** In UC01 (C6) the patient can ask to move an appointment, but in UC13 (C5) the admissions staff have no way to see those requests or to mark them as handled. The patch of C5 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) was merged without it. **To decide:** do it in a new patch of C5, or leave it out.
   - **Point 8 – Two questions for Requirements.** How many aspects the satisfaction survey of UC04 has and how they are rated, and whether a report needs a status *READY* between *DRAFT* and *VALIDATED* in UC09. The designs already chose four aspects rated from 1 to 5, and only *DRAFT → VALIDATED*. **To decide:** confirm them.

5. **PlantUML: the error paths of the sequence diagrams** ([#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)). When the diagrams moved from Visual Paradigm to PlantUML (D-046), the analysis sequence diagrams kept only the main flow; the alternative paths (for example, a user without permission, or invalid data) were lost. **Proposal:** draw them inside each diagram as `alt`/`else` boxes, numbered after the step where they start (`3a`, `3b`). **To decide:** whether we do it, and who completes the diagrams of C1 to C5.

6. **T2, testing part (deadline 15/12)** ([[Testing Part]]). Each problem goes through three steps (program → test design → JUnit tests), each one done by a different pair.

   | Problem | Step 1 – Program | Step 2 – Test design | Step 3 – JUnit tests | Next step |
   |---|---|---|---|---|
   | [P1 · Parking](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1) | ✔ Pair 1 | ✔ Pair 2 ([PDF](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/blob/develop/ISO2-2026-Grupo3A102-Testing-P1.pdf), 28/11) | ✔ Pair 3 ([PR #15](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/15), 29/11): 52 tests, 100 % lines, [Test reports](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/wiki/Test-reports) | Finished: `develop` merged into `main` ([PR #16](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/16)) |
   | [P2 · Scholarships](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2) | ✔ Pair 2 (24/11) | ✔ Pair 3 ([PDF](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/ISO2-2026-Grupo3A102-Testing-P2.pdf), 29/11, 115 cases) | ⏳ Pair 1, not started ([#161](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/161)) | **Pair 1** writes the tests on a `hotfix` branch from `develop`; then `develop` → `main` |
   | [P3 · Irrigation](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3) | ✔ Pair 3 | ✔ Pair 1 ([PDF](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/develop/ISO2-2026-Grupo3A102-Testing-P3.pdf), 28/11), ⚠ some sections missing (see below) | ✔ Pair 2 ([PR #23](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/23), 29/11): 94 tests, 98 % lines, [Test reports](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/wiki/Test-reports) | Close the issues of Step 3 ([#17](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/17)–[#19](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/issues/19)) and approve and merge `develop` into `main` ([PR #24](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/24)) |

   - Pair 3 (Denis, Rodrigo, David) has finished its two steps. P2 step 3 (Pair 1) can start now, and the test design of P3 has to be completed (next point).
   - In the main repository, [#159](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/159) (P2 step 1) and [#163](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/163) (P3 step 2) are still open, although both steps are done. The link to the PDF of P2 is still *pending* in [[Testing Part]].
   - **Test design of P3 (Pair 1: Marcos and Ignacio):** the statement asks for the 10 sections of TW.02.01, and in the current document and PDF we did not find the maximum number of test cases, each use, pairwise, decision coverage and the final comments. Pair 3 has prepared a draft of those sections for Pair 1 to review; as Pair 3 wrote this program, it counts only if Pair 1 checks it and takes it as theirs. **To decide:** whether Pair 1 uses the draft or writes the sections, by when, and whether Pair 2 adds tests for the new cases.
   - **To decide:** the dates of what is left, so that everything is done before 15/12. Proposal: P2 step 3 by Thursday 10/12; Ignacio uploads the ZIP with the three PDFs ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)) by Sunday 13/12.

7. **Any other business and next meeting.** Milestones 5 (It8) and 6 (It9) are due on 06/12.

## Records still missing by milestone
State on 29/11. Please send or add what is missing ([[Self-assessment and experience]], [[Token usage]] and the real hours of [[Planification]]).

| Milestone | Self-assessment | Tokens | Real hours |
|---|---|---|---|
| 1 (It1) | ✔ All | ✔ All (Ignacio only a global estimate) | ✔ All |
| 2 (It2, It3) | Ignacio, Rodrigo, Denis, Javier, Adam | ✔ All (Ignacio only a global estimate) | ✔ All |
| 3 (It4, It5) | Ignacio, Rodrigo, Denis, Javier, Adam | Incomplete: Rodrigo (until 18/11), Marcos (until 20/11), Javier (until 17/11), Denis (nothing after 12/11) | Ignacio, Rodrigo, Denis, Adam |
| 4 (It6, It7) | Ignacio, Rodrigo, Marcos, Denis, Javier, Adam | Ignacio, Denis, Javier, Adam. Incomplete: Rodrigo (until 23/11), Marcos (until 26/11) | Ignacio, Denis, Javier, Adam |

## Open questions of the analysis of C6 and C7 (full list)

Written by Rodrigo in the analysis of C6 ([#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217), AN-C6) and C7 ([#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218), AN-C7). Each point is something that C6 or C7 needs from another component, or a question for Requirements.

| # | What is needed, in short | Where | State on 29/11 |
|---|---|---|---|
| 1 | New permissions: the patient uses the portal (`USE_PATIENT_PORTAL`), and the physician records executions and writes reports (`RECORD_EXECUTIONS`, `WRITE_REPORTS`). | C1 · AN-C6 D46, AN-C7 D57 | ✔ Done in the patch of C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)) |
| 2 | When a patient logs in, the server must know which patient they are: a user account is linked to a patient. | C1/C3 · AN-C6 D48 | ✔ Done in the patch of C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)) |
| 3 | Every patient has an assigned physician. Who assigns it? | C3 · AN-C7 D59 | ❓ To decide (agenda point 4) |
| 4 | Worklist per physician in UC14, not only per room (it also answers AN-C5 D44). | C5 · AN-C7 D60 | ✔ Done in the patch of C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) |
| 5 | Appointments: the patient can confirm them (the confirmation is reset if the appointment is moved), and they can be marked as executed; C5 offers these operations to C6 and C7. | C5 · AN-C6 D49, D51; AN-C7 D62, D63 | ✔ Done in the patch of C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) |
| 6 | The admissions staff cannot see the reschedule requests of the patients in UC13, nor mark them as handled. | C5 · AN-C6 D52 | ❓ To decide (agenda point 4) |
| 7 | When an appointment is cancelled, its need goes back to *pending*, so that it can be booked again. | C4/C5 · AN-C6 D53, AN-C7 D62 | ✔ Done in the patch of C4 1.1.1 ([#251](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/251)); executed appointments in the patch of C5 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) |
| 8 | Survey of UC04: how many aspects and which scale; reports of UC09: is a status *READY* needed? | Requirements · AN-C6 D54, AN-C7 D65 | ❓ To confirm what the designs chose (agenda point 4) |

**Alternative scenarios in the sequence diagrams** (note for Marcos, [#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)): when the communication diagrams were migrated to PlantUML sequence diagrams (D-046), the alternative scenarios were lost: the `.puml` files of `doc/analysis/` only show the main flow. For C6 and C7 it is proposed to draw them as `alt`/`else` fragments, with the messages of an alternative numbered as the step where it starts plus a letter (`3a`, `3b`). If the team agrees, the diagrams of C1–C5 could be completed the same way in a separate pull request.
