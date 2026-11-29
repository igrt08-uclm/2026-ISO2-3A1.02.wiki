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
   - The GitHub *Releases* of v0.4.0 and v0.5.0 were not created; only the tags exist. v0.1.0 to v0.3.0 have one.
   - Still open: the physician of the order, AN-C4 D31 ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178), Rodrigo).
   - **To decide:** who creates the two Releases, and who does the test reports of S.04.02.

3. **Milestone 4 (due today, 29/11).**
   - **Done:** requirements ([#179](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/179)), analysis ([#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217), [#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218)) and design ([#224](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/224), [#225](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/225)) of C6 and C7.
   - **Patches for C6 and C7, merged today:** C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)), C3 1.0.2 ([#250](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/250)) and C4 1.1.1 ([#251](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/251)).
   - **Patches still to do:** C5 1.2.1 ([#245](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/245)) and C2 1.1.3 ([#246](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/246)). They need the approval of the owners of C5 and C2.
   - **Not started:** the implementation of UC01, UC04, UC10 and UC09. There are no pull requests yet, and all their sub-issues ([#187](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/187) to [#199](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/199)) are still assigned to David.
   - **To decide:** who does each client and server sub-issue, and the new dates. As in Milestone 3, the due date stays as it is, so that the delay can be seen.

4. **Points of the analysis of C6 and C7** (table below). Points 1, 2, 4, 5 and 7 are already in the patches. **To decide:** points 3, 6 and 8.

5. **PlantUML: alternative scenarios** ([#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177), note below). **To decide:** whether they are drawn as `alt`/`else` fragments, and who completes the diagrams of C1–C5.

6. **T2, testing part (deadline 15/12)** ([[Testing Part]]).
   - **Done:** step 1 of P1 ([#156](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/156)) and P3 ([#162](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/162)), and step 2 of P1 ([#157](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/157)).
   - **Open:** step 1 of P2 ([#159](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/159)), the other test designs and all the JUnit tests ([#158](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/158), [#160](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/160), [#161](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/161), [#163](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/163), [#164](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/164)), and the ZIP ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)).
   - **To decide:** internal dates, so that everything is done before 15/12.

7. **Any other business and next meeting.** Milestones 5 (It8) and 6 (It9) are due on 06/12.

## Points of the analysis of C6 and C7

The analysis PRs are merged. The points below are still for the team to confirm before the corresponding design or contract changes.
Written by Rodrigo. They are changes outside C6 and C7 that the analysis needs. They are *To confirm* in AN-C6 ([#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217)) and AN-C7 ([#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218)); the diagrams of C1, C3 and C5 are **not** changed until the team approves them.

| # | Component (owner) | Point | Decision | State on 29/11 |
|---|---|---|---|---|
| 1 | C1 (Ignacio) | New permissions `USE_PATIENT_PORTAL` (Patient), `RECORD_EXECUTIONS` and `WRITE_REPORTS` (Physician). Patch of C1 (D-036). | AN-C6 D46, AN-C7 D57 | ✔ Patch of C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)) |
| 2 | C1 / C3 | Association `UserAccount` `0..1` — `0..1` `Patient`, so the server knows the logged-in patient. Who creates the link: C1 or C3? | AN-C6 D48 | ✔ Patch of C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)): `UserAccount` gets `patientId` |
| 3 | C3 | Every patient has an assigned physician (`Patient` `*` — `1` `UserAccount`). Who assigns it? Proposal: admissions staff in UC12. | AN-C7 D59 | ❓ To decide |
| 4 | C5 | UC14 worklist per physician (booked appointments of the day of their assigned patients) besides/instead of per room. Resolves AN-C5 D44. | AN-C7 D60 | ⏳ `getPhysicianWorklist` in the patch of C5 ([#245](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/245)) |
| 5 | C5 | `Appointment` gets `confirmedByPatient` and the status EXECUTED; C5 interfaces for C6/C7 (`getAppointmentsByPatient`, `confirmAppointment`, `cancelAppointment`, `markAppointmentExecuted`). Does UC13 reset the confirmation when it reschedules? | AN-C6 D49, D51; AN-C7 D62, D63 | ⏳ Patch of C5 ([#245](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/245)): the confirmation goes back to `false` when the appointment is rescheduled (D51) |
| 6 | C5 | UC13 has no message to read the reschedule requests of UC01 or to mark them HANDLED. | AN-C6 D52 | ❓ To decide |
| 7 | C5 | AN-C5 D41 (cancel → need back to PENDING) is still open; UC01 msg 34 depends on it. Same question when a procedure is not performed (UC10). | AN-C6 D53, AN-C7 D62 | ✔ Patch of C4 1.1.1 ([#251](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/251), D53); executed appointments in the patch of C5 ([#245](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/245)) |
| 8 | Requirements | Scale and aspects of the survey ratings; is a status READY needed for reports waiting for validation? | AN-C6 D54, AN-C7 D65 | ❓ To confirm: the plans already use four aspects rated 1–5 (UC04) and DRAFT → VALIDATED (UC09) |

**Alternative scenarios in the sequence diagrams** (note for Marcos, [#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)): when the communication diagrams were migrated to PlantUML sequence diagrams (D-046), the alternative scenarios were lost: the `.puml` files of `doc/analysis/` only show the main flow. For C6 and C7 it is proposed to draw them as `alt`/`else` fragments, with the messages of an alternative numbered as the step where it starts plus a letter (`3a`, `3b`). If the team agrees, the diagrams of C1–C5 could be completed the same way in a separate pull request.
