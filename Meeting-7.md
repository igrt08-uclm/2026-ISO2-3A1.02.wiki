# Meeting 7 – 11 November 2026

| | |
|---|---|
| **Date** | Wednesday, 11 November 2026 |
| **Time** | *To be agreed (short meeting)* |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | Iterations 2 and 3 (C2, C3) |

*Agenda: the minutes will be added after the meeting.*

## Agenda
**Main goal:** close Theory Assignment 1. Ignacio uploads it on Friday 13 November, and David prepares the final version on Thursday 12, so everything that changes the report has to be decided in this meeting.

**Before the meeting:** each member reads **version 0.7** of the report (Word file sent to the WhatsApp group; the changes since 0.5 are marked) and brings their corrections. Read also the professor's own solution of the project: [IsmaelCaballero/PrISO2-25-26](https://github.com/IsmaelCaballero/PrISO2-25-26). It is a reference for what he expects, not something to copy.

1. **Answers from Ismael (5 min).** What he answered to Ignacio's emails about the clients and the data in memory, and where and how the report is uploaded.

2. **The professor's reference repository (15 min).** What it means for us:
   - **Maven modules (Javier) – proposal D-032, to approve: one submodule per component.** He uses one Maven submodule per component, as the assignment asks (p. 7). Proposal: `server` and `client` become aggregators with one submodule per component (for example `server/c1-access` and `client/c1-access`), and `common` keeps the contracts. Javier moves C1 to its two submodules before implementing C2, in a feature branch with a pull request, and each component gets its own version (C1 1.0.0 → 1.2.0, C2 1.0.0 → 1.1.0…). Version 0.7 of the report is already written this way. To decide: approve D-032, when the move is done and how long it takes.
   - **Database (Ignacio).** He stores the data in an H2 database because **Reliability** is one of his critical characteristics, and recovering the data (recoverability) is part of it. Reliability is not one of ours (D-029), so a database is not needed for our quality plan: the data stays in memory (D-030), unless Ismael says that the assignment requires it. What our three characteristics do ask of us, and what his repository shows for each one:
     - *Security, non-repudiation:* his audit log cannot be modified and survives a restart. Ours is in memory and disappears when the program closes; the report says so (section 22.2). To decide whether that is acceptable, or whether the audit log alone is written to a file (an append-only text file behind the same interface, a small change).
     - *Functional suitability, functional appropriateness:* he has one test per operation for a user without the role (deny by default). Our Annex A (item S) and NFR02 ask the same. From C2 on, every use case has a test where a user without the permission gets a controlled error.
     - *Usability, user error protection:* he validates each form in the view before calling the server, and asks for confirmation before destructive actions. NFR03 asks the same, and the forms of UC17 (parameters and catalogue) are the first ones where it applies.
   - **Environments and rollback (Ignacio): do we need it?** His configuration plan defines five environments (dev, test, alpha, beta, demo), each one running a tagged version with its own copy of the database, a deployment profile, a `DEPLOY-<version>.md` file with the exact list of components of each release, and a rollback procedure (check out the tag, build, deploy that server/client pair, restore the database copy). The theory asks the configuration plan to include its procedures (T.2.01, slide 13) and the Kickoff asks for a release management plan. Our system runs locally and is not deployed, so most of his plan does not apply to us. Proposal in version 0.7 (section 19.9): describe the three environments we really have (each member's machine with a `-SNAPSHOT` version, the CI build, and the build of a tag on `main`), and a rollback of three steps (check out the last good tag, `mvn clean verify`, start server and client), with no database step because the data is created again at start-up. It costs nothing now and it is true. What we would **not** do: deployment profiles, installers, backups. To decide: keep section 19.9 as it is, or remove it. Ignacio also checks section 19.8 (alpha at the end of It5, beta at the end of It9, release candidate at the end of It10, final 1.0.0 on 15 December), because the release plan is his.
   - **Testing (Adam): done.** He sets a JaCoCo coverage threshold per release. Adam has already added JaCoCo to the parent pom ([PR #90](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/90), approved, CI green): the coverage of C1 is **93 % of lines and 91 % of branches** (client 90.6 % / 80.8 %, common 92.6 %, server 100 % / 99 %), and the build fails below 80 % of lines and 70 % of branches. To decide: approve that floor as **D-033** and merge #90. He also writes the test cases by hand before coding (for each requirement: one normal case, at least two error cases and one permissions case); it is a good model for the tests of C2 and C3 and for the testing plan of 15 December.
   - **What we already have:** one desktop client (D-027), and two of his quality characteristics match ours (Security with non-repudiation, and Usability with user error protection).

3. **Theory Assignment 1, version 0.7 (20 min).** The assignment (p. 8) asks for three things, and the report has them: the plan with its trade-offs justified (Part I), the configuration management plan with the nine elements of the theory (Part II, table 11.6), and the quality plan with the characteristics justified for a hospital and the procedures to inspect, control and improve them (Part III). There is no page limit. What still needs a decision of the team:
   - The **weights** of the quality model (section 22.1) and the **thresholds** of section 23: the three critical characteristics were approved in Meeting 6 (D-029), but not the numbers.
   - The **component owners** (section 14.3): a proposal by discipline affinity; one owner signs off each component.
   - The **real hours of C1** (section 10.3): 51 hours reported against 22 estimated (Ignacio's are an estimate to confirm), and Implementation took more than twice its estimate. Most of the difference (31 hours) is work outside the estimate: coordination, agendas and minutes, agents and this report. The analysis hours of C1 are still missing.
   - The **component tag** of the component issue template (`<component>-v<version>`): the report (section 19) only defines product tags (`v0.x.0`). Either the line is removed from the template, or the tag is added to the report.
   - D-032 and D-033, if they were not closed in point 2.

4. **Closing the report (5 min).** David applies the agreed changes on Thursday 12: accept the tracked changes, remove Annex D, the editor's note and the comments, update the table of contents and set version 1.0. Ignacio uploads it on Friday 13 in the format Ismael tells us. If Ismael has not said where, Ignacio asks him on Thursday.

5. **Status of C2 and C3 (5 min).** What is done and what is missing for Sunday 15: the analysis was merged on 8 November (#87); design (Marcos, Denis), implementation after the move of C1 (Javier) and tests (Adam).

6. **Any other business and next meeting.**

### Reminders, without discussion
- Hours: Rodrigo sends the analysis hours of C1 (It1), and Ignacio confirms the estimate of his own hours (31 h). They go in the *Real hours* section of [[Planification]].
- [PR #88](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/88) (README) needs one approval.
- If D-032 is approved, the [[Traceability and releases]] page and the issue titles change to one version per component.
