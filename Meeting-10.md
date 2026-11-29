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
   - **Patch of C2, merged today:** C2 1.1.3 ([#254](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/254), closes [#246](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/246)).
   - **In progress, UC10 (David):** the server is in pull request [#255](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/255) (closes [#196](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/196)), opened today: 49 tests of the server and 3 of `common` by Adam, checks in green. **It needs the approval of another member.** The client ([#195](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/195)) is written and pushed to [`feature/UC10-client`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/feature/UC10-client); its tests are still missing.
   - **In progress, UC01 (Javier and David):** server ([#189](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/189)) and client ([#188](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/188)) are on [`feature/UC01-server`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/feature/UC01-server) and [`feature/UC01-client`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/feature/UC01-client), with the code by Javier and the test design and tests of Adam pushed today. **No pull requests yet**, and both branches have conflicts with `develop`.
   - **Not started:** UC09 ([#197](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/197), it waits for UC10 to be merged) and UC04 ([#190](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/190), it waits for UC01). Both are David's, and Adam does the test design and the tests. Versions v0.6.0 and v0.7.0 are still pending.
   - **Conflict to solve:** UC01 and UC10 change the same files (the `pom.xml` files, `Main`, `IU_Welcome`) and both use `client-c1-access` 1.2.10-SNAPSHOT. The branch merged second has to join the changes.
   - **To decide:** who reviews each pull request, the version of `client-c1-access` for the second one, and the new dates. As in Milestone 3, the due date stays as it is, so that the delay can be seen.

4. **Open questions of the analysis of C6 and C7** (Rodrigo). When he analysed C6 and C7, he found 8 things they need from components that are already finished (C1, C3, C5), or that only Requirements can answer. Five are already solved by the patches; three are still open. The full list is in the section below.
   - **Point 3 – Which physician belongs to each patient?** C7 needs it (for example, so that a physician sees the worklist of their own patients), but a `Patient` has no assigned physician. **To decide:** who assigns it. Proposal: the admissions staff, when they register or modify the patient in UC12 (a patch of C3).
   - **Point 6 – Reschedule requests.** In UC01 (C6) the patient can ask to move an appointment, but in UC13 (C5) the admissions staff have no way to see those requests or to mark them as handled. The patch of C5 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) was merged without it. **To decide:** do it in a new patch of C5, or leave it out.
   - **Point 8 – Two questions for Requirements.** How many aspects the satisfaction survey of UC04 has and how they are rated, and whether a report needs a status *READY* between *DRAFT* and *VALIDATED* in UC09. The designs already chose four aspects rated from 1 to 5, and only *DRAFT → VALIDATED*. **To decide:** confirm them.

5. **PlantUML: the error paths of the sequence diagrams** ([#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)). When the diagrams moved from Visual Paradigm to PlantUML (D-046), the analysis sequence diagrams kept only the main flow; the alternative paths (for example, a user without permission, or invalid data) were lost. **Proposal:** draw them inside each diagram as `alt`/`else` boxes, numbered after the step where they start (`3a`, `3b`). **To decide:** whether we do it, and who completes the diagrams of C1 to C5.

6. **T2, testing part (deadline 15/12)** ([[Testing Part]]). Each problem goes through three steps (program → test design → JUnit tests), each one done by a different pair.

   | Problem | Step 1 – Program | Step 2 – Test design | Step 3 – JUnit tests | Next step |
   |---|---|---|---|---|
   | [P1 · Parking](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1) | ✔ Pair 1 | ✔ Pair 2 ([PDF](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/blob/develop/ISO2-2026-Grupo3A102-Testing-P1.pdf), 28/11) | ✔ Pair 3 ([PR #15](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/15), 29/11): 52 tests, 100 % lines, [Test reports](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/wiki/Test-reports) | Finished: `develop` merged into `main` ([PR #16](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/16)); a later change of the documents ([PR #17](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/17)) is only on `develop` |
   | [P2 · Scholarships](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2) | ✔ Pair 2 (24/11) | ✔ Pair 3 ([PDF](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/ISO2-2026-Grupo3A102-Testing-P2.pdf), 29/11, 115 cases) | ⏳ Pair 1, not started ([#161](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/161)) | **Pair 1** writes the tests on a `hotfix` branch from `develop`; then `develop` → `main` |
   | [P3 · Irrigation](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3) | ✔ Pair 3 | ✔ Pair 1 ([PDF](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/develop/ISO2-2026-Grupo3A102-Testing-P3.pdf), completed 29/11 in [PR #25](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/25)) | ✔ Pair 2 ([PR #23](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/23) and [PR #26](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/26), 29/11): 200 tests, 98 % lines, [Test reports](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/wiki/Test-reports) | Finished: CI added ([PR #27](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/27)) and `develop` merged into `main` ([PR #24](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/24)); last documentation update also on `main` ([PR #32](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/32)) |

   - Pair 3 (Denis, Rodrigo, David) has finished its two steps. The only step left is P2 step 3 (Pair 1), which can start now.
   - In the main repository, [#159](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/159) (P2 step 1) is closed, and the PDF of P2 is linked in [[Testing Part]].
   - **Test design of P3 completed (Pair 1):** [PR #25](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/25), merged on 29/11, has the 10 sections of TW.02.01, and [#163](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/163) is closed. Pair 2 has already added the tests of the new cases.
   - **To decide:** the dates of what is left, so that everything is done before 15/12. Proposal: P2 step 3 by Thursday 10/12; Ignacio uploads the ZIP with the three PDFs ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)) by Sunday 13/12.

7. **Any other business and next meeting.** Milestones 5 (It8) and 6 (It9) are due on 06/12.

## Dependencias de la Milestone 4 y cómo corregirlas

**Qué espera a qué:**

| Tarea | Espera a |
|---|---|
| Cliente de UC10 (#195) | Que se fusione el servidor de UC10 (PR #255) y que estén sus tests |
| UC09 (primero servidor, luego cliente) | Que UC10 esté fusionado |
| Cliente de UC01 (#188) | Que se fusione el servidor de UC01 (#189) |
| UC04 | Que UC01 esté fusionado |

**Qué hacer, en orden:**

1. **UC10 servidor:** otro miembro revisa y aprueba la PR #255, y se fusiona.
2. **UC10 cliente:** Adam sube los tests, se abre la PR y se fusiona.
3. **UC01 servidor:** avisar a Javier, hacer *merge* de `develop` en `feature/UC01-server` (sin *rebase*), arreglar los conflictos, comprobar con `mvn -B verify` y abrir la PR.
4. **UC01 cliente:** lo mismo en `feature/UC01-client`, después del servidor.
5. Después, **UC09** y **UC04**.

**Cómo arreglar los conflictos:**

- **Ahora, UC01 con `develop`:** solo choca `doc/plans/C6-context.md`. En las líneas de UC01 se deja el texto de la rama (quitando «tests of Adam pending», porque ya están) y en las de UC04 el de `develop`. En la rama del servidor, la línea de #188 se deja como en `develop`.
- **Cuando UC10 esté fusionado:** UC01 chocará además en los `pom.xml`, y en el cliente también en `Main` e `IU_Welcome`. Hay que **conservar las dos partes** (los módulos y botones de UC01 y de UC10).
- **Versiones:** UC01 y UC10 usan las dos `common` 1.14.0-SNAPSHOT y `client-c1-access` 1.2.10-SNAPSHOT.

**Propuesta para las versiones (a decidir):** la primera que se fusione se queda con el número actual y la segunda coge el siguiente. Como UC10 ya tiene la PR abierta:

| Módulo | UC10 (primera) | UC01 (segunda) |
|---|---|---|
| `common` | 1.14.0-SNAPSHOT | 1.15.0-SNAPSHOT |
| `client-c1-access` | 1.2.10-SNAPSHOT | 1.2.11-SNAPSHOT |

- Los módulos nuevos no cambian: C6 y C7 empiezan en 1.0.0.
- Quien fusione segundo cambia el número en los `pom.xml` (incluido el `pom.xml` padre), actualiza los documentos que lo citen y pasa `mvn -B verify`.
- Si el cliente de UC01 se fusionara antes que el de UC10, en `client-c1-access` se cambian los papeles.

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
