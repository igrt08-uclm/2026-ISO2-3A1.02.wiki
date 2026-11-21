# Meeting 9 – 22 November 2026

| | |
|---|---|
| **Date** | Sunday, 22 November 2026 |
| **Time** | To be confirmed |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | End of Milestone 3 (C4, C5) · pages: [[It4 C4 Clinical orders]], [[It5 C5 Appointment planning]] |

*Agenda: the minutes will be added after the meeting.*

## Agenda
1. **C4: who asked for a clinical order (proposed by Rodrigo, 5 min).**
   - **Problem:** `ClinicalOrder` records which patient the order is for, but not which physician asked for it. Today that is only in the `AuditLog`. It will be needed in UC08 *Track own orders* (Iteration 9) and in the worklists per physician of UC14 ([AN-C5 D44](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C5-DECISIONS.md)).
   - **Proposal:** add the association `ClinicalOrder` `*` — `1` `UserAccount` (the physician who asks for the order), saved by UC06 and UC07 when the order is created. If it is not saved now, it cannot be recovered later.
   - **To decide:** approve it or not. If it is approved, [AN-C4 D31](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C4-DECISIONS.md) goes from *To confirm* to *Agreed*, and the analysis diagram is changed.

2. **Permissions for C4 and C5 (proposed by Javier).**
   - **Problem 1:** the physician cannot read patients (`MANAGE_PATIENTS`) nor the catalogue (`CONFIGURE_SYSTEM`), so UC06 and UC07 do not work.
   - **To decide:** relax the reads of C2 and C3 for `ORDER_PROCEDURES` and `MANAGE_APPOINTMENTS`, as proposed in [doc/plans/C5-design.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C5-design.md#L58) (line 58), with patches of C2 and C3; or create a read-only permission.
   - **Problem 2:** the permissions of C4 and C5 do not exist yet.
   - **To decide:** one patch of C1 (server 1.2.4, after [#172](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/172)) that adds `ORDER_PROCEDURES` ([AN-C4 D29](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C4-DECISIONS.md)) and `MANAGE_APPOINTMENTS` ([AN-C5 D37](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C5-DECISIONS.md)). Confirm both decisions.

3. **Milestone 3 (due 22/11).**
   - **Done:** requirements, analysis ([PR #154](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/154)) and design of C4 ([PR #168](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/168)) and C5 ([PR #169](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/169), waiting for approval).
   - **Not started on GitHub:** implementation, tests and the release v0.4.0.
   - **To decide:** the new dates for C4 and C5. As in [[Errors and lessons learned]] (E-10), the due date of Milestone 3 stays as it is, so that the delay can be seen, and the real date is recorded in [[Traceability and releases]].

4. **Rules after the class of 17/11 (D-041 to D-045, already merged).**
   - Issues *In progress*, and one agent per use case.
   - Tokens per iteration: Marcos's table is missing.
   - The traceability matrix.
   - Rule 21 on tokens.
   - The ruleset of D-042, to be created by Ignacio.

5. **T2, testing part (deadline 15/12).**
   - **To confirm:** the subgroups, the repository names `ISO2-2026-Grupo3A102-Testing-P1`, `-P2` and `-P3`, and the issues [#155](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/155) to [#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166).
   - Internal dates for each step.
   - The ZIP, uploaded by Ignacio.

6. **Test reports (lab session S.04.02).**
   - Surefire, site and reporting plugins in the parent pom, and the wiki page *Test Reports*.
   - **To decide:** who does it.

7. **Patch of C1.**
   - **Problem:** the audit still checks the role by its name, and there is no audit permission (found by Javier in [#150](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/150)).
   - **To decide:** whether it is done now, and who does it.

8. **PlantUML instead of Visual Paradigm ([#143](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/143)).**
   - **To decide:** approve it or not.

9. **Any other business and next meeting.**
