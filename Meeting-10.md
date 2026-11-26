# Meeting 10 – date to be set

| | |
|---|---|
| **Date** | To be set (Javier cannot attend on Sunday 29 November) |
| **Time** | — |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | Milestone 3 (C4, C5) and Milestone 4 (C6, C7) |

*Agenda published before the meeting. The minutes will be written on this page after the meeting.*

## Agenda
1. **Agents and issue assignment** (proposed by Ignacio, instead of an orchestrator of agents). D-041 already asks the member to assign the sub-issue to themself and move it to *In progress* before starting. Proposal: the agent does it itself when it starts working on an issue, and removes the assignment when it finishes, so that two agents never work on the same issue. To decide: who stays as the owner of the issue once the assignment is removed, or whether a label such as `agent-working` is used instead.
2. **PlantUML migration follow-up.** D-046 is merged. Review the remaining alternative scenarios in older sequence diagrams and agree on their scope and owner.
3. **Milestone 3 closeout.** Milestone 3 closed on 26 November with 30 issues closed. C4 and C5 are tagged on main as [v0.4.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/v0.4.0) and [v0.5.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/v0.5.0). Assign an owner for the S.04.02 test reports.
4. **C6 and C7 implementation handoff.** The designs are merged ([#224](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/224), [#225](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/225)). Assign owners for the client and server sub-issues and sequence the cross-component patches. The merged plans specify four survey aspects rated from 1 to 5 in UC04 and a DRAFT-to-VALIDATED flow in UC09. Review the analysis points below against those plans.
5. **T2, testing part:** state of the repositories of P1, P2 and P3 ([[Testing Part]]).
6. Any other business and next meeting.

## Points of the analysis of C6 and C7

The analysis PRs are merged. The points below are still for the team to confirm before the corresponding design or contract changes.
Written by Rodrigo. They are changes outside C6 and C7 that the analysis needs. They are *To confirm* in AN-C6 ([#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217)) and AN-C7 ([#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218)); the diagrams of C1, C3 and C5 are **not** changed until the team approves them.

| # | Component (owner) | Point | Decision |
|---|---|---|---|
| 1 | C1 (Ignacio) | New permissions `USE_PATIENT_PORTAL` (Patient), `RECORD_EXECUTIONS` and `WRITE_REPORTS` (Physician). Patch of C1 (D-036). | AN-C6 D46, AN-C7 D57 |
| 2 | C1 / C3 | Association `UserAccount` `0..1` — `0..1` `Patient`, so the server knows the logged-in patient. Who creates the link: C1 or C3? | AN-C6 D48 |
| 3 | C3 | Every patient has an assigned physician (`Patient` `*` — `1` `UserAccount`). Who assigns it? Proposal: admissions staff in UC12. | AN-C7 D59 |
| 4 | C5 | UC14 worklist per physician (booked appointments of the day of their assigned patients) besides/instead of per room. Resolves AN-C5 D44. | AN-C7 D60 |
| 5 | C5 | `Appointment` gets `confirmedByPatient` and the status EXECUTED; C5 interfaces for C6/C7 (`getAppointmentsByPatient`, `confirmAppointment`, `cancelAppointment`, `markAppointmentExecuted`). Does UC13 reset the confirmation when it reschedules? | AN-C6 D49, D51; AN-C7 D62, D63 |
| 6 | C5 | UC13 has no message to read the reschedule requests of UC01 or to mark them HANDLED. | AN-C6 D52 |
| 7 | C5 | AN-C5 D41 (cancel → need back to PENDING) is still open; UC01 msg 34 depends on it. Same question when a procedure is not performed (UC10). | AN-C6 D53, AN-C7 D62 |
| 8 | Requirements | Scale and aspects of the survey ratings; is a status READY needed for reports waiting for validation? | AN-C6 D54, AN-C7 D65 |

**Alternative scenarios in the sequence diagrams** (note for Marcos, [#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)): when the communication diagrams were migrated to PlantUML sequence diagrams (D-046), the alternative scenarios were lost: the `.puml` files of `doc/analysis/` only show the main flow. For C6 and C7 it is proposed to draw them as `alt`/`else` fragments, with the messages of an alternative numbered as the step where it starts plus a letter (`3a`, `3b`). If the team agrees, the diagrams of C1–C5 could be completed the same way in a separate pull request.
