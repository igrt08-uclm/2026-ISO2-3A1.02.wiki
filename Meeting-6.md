# Meeting 6 – 8 November 2026

| | |
|---|---|
| **Date** | Sunday, 8 November 2026 |
| **Time** | 12:00 |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | Milestone 2 (It2, It3, It4) |

*Draft agenda: it will be completed before the meeting, and the minutes will be added after it.*

## Agenda
1. **Review of [[Meeting 5]]:** action items, #34 (questions to Ismael), #35 (`common` module), #54 (quality attributes) and #57 (date of Milestone 1).
2. **End of Iteration 1 (C1):** Milestone 1 is overdue again (31 October); pull requests and tests of UC22, UC19 and UC18, new date (#57), release v0.1.0 and real versions in [[Traceability and releases]].
3. **Milestone 2 (planned for 4 November, now 8 November on GitHub):** status of C2, C3 and C4 (18 open issues, none closed and none assigned; C4 issues #65 to #74, created on 1 November), and who is assigned to each issue.
4. **Hours worked** in Iterations 1 to 4, with and without AI.
5. **Theory Assignment 1 (13 November):** planning report, Software Configuration Management Plan and Software Quality Assurance Plan; who does each part. Review the draft and its list of open items, correct the double count of the FR12 discharge in the plan (E-15), and answer the five questions of the Kickoff (p. 29) in `DECISIONS.md`.
6. **Working with AI agents:** confirm D-025 (Spec-Driven Development) and the rules of `AGENTS.md` (PR #61).
7. **Pending decisions:** patient identifier (C3), editing and cancelling orders (C4), GUI technology: Swing for now (no new dependencies), or another one such as JavaFX, and persistence: the audit log of UC19 and the users are kept in memory, so they are lost when the application closes. Marcos recalls Ismael saying in class that persistence is not needed; the team confirms it and decides whether anything has to be stored.
8. **Use case diagrams:** General_UC and the diagrams of C1 to C4 are in the `.vpp` of `develop` (PR #79). Check them, and put the approved diagrams in `doc/design/` (D-025).
9. **Self-assessment:** Iteration 1 in [[Self-assessment and experience|Self‐assesment and experience]].
10. **New calendar:** C1 is late and C2, C3 and C4 have not started. Decide the new dates of the milestones, record the change, and write the post-mortem of the delay and how it is recovered (assignment, p. 6, note 13).
11. **Scope of the client:** the assignment asks for desktop, mobile and web clients with DICOM viewers, and our client is only for desktop. Decide it and record the assumption (Kickoff, p. 11).
12. **Maven modules:** the assignment says that each component is a Maven submodule (p. 7), and we use packages (D-016). #34 has no answer from Ismael yet: decide how to confirm it before 13 November.
13. **Testing and maintenance:** testing plan, test cases, test reports with Maven (Surefire and JaCoCo), maintenance plan and its reports. They are delivered on 15 December and they are not in the plan yet.
14. **Distribution of work:** the C1 issues are assigned to all seven members, and the issues of C2 to C4 to nobody. Assign one owner to each sub-issue, and check that each member's work appears under their own name in the commits.
15. **Quality requirements:** the three attributes of #54 and the non-functional requirements that come from them, in [[Requirements and Use Cases]].
16. **Decisions D-026 to D-029:** approve or change PR #81 (effect of AI, scope of the client and persistence, recovery of the delay, critical quality characteristics).
17. **Any other business and next meeting.**
