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

     | Our quality | 🧑‍🏫 What Ismael has | 📦 What we have now | 🛠️ What we have to do |
     |---|---|---|---|
     | 🔒 **Security** · non-repudiation | An audit log that nobody can modify and that survives a restart (database + chained hash) | ⚠️ The audit log of C1 (UC19): the system cannot change it, but it is in memory and is lost when the program closes (the report says so, section 22.2) | **Decide:** accept it as it is, or save only the audit log to a file that is only appended to, behind the same interface (small change) |
     | ✅ **Functional suitability** · functional appropriateness | One test per operation for a user without the role: everything is denied unless allowed | ✅ C1 checks the role (UC18); Annex A (item S) and NFR02 ask for it | **From C2 on:** every use case has a test where a user without the permission gets a controlled error |
     | 🧾 **Usability** · user error protection | Each form is validated in the view before calling the server, and destructive actions ask for confirmation | ⚠️ Part of the validation in the forms of C1; NFR03 asks for it in the client and the server | **From UC17 on:** validate formats and ranges in the client and the server, and ask for confirmation before deactivating or cancelling |

     **What we have to do**

     - [ ] Decide on the audit log: in memory, as now, or also in a file (this meeting)
     - [ ] C2 and C3: one test per use case with a user without the permission (Adam)
     - [ ] Forms of UC17 and UC12: validation in the client and the server, and confirmation before deactivating (Javier; Adam checks it)

   - **Environments and rollback (Ignacio): nothing new to build.** The configuration plan has to say how versions are released (assignment, p. 8; T.2.01, slide 13), and a release plan that does not say what to do when a version fails is incomplete. Ismael's plan has a lot of it because he has a real server and a database. Ours only describes what we already have and already use, so it costs no hours. It is written in section 19.9 of version 0.7:

     | | Ismael's repository | Our proposal (section 19.9) |
     |---|---|---|
     | **Environments** | Five: dev, test, alpha, beta and demo, each one with a tagged version and its own copy of the H2 database | Three that we already have: each member's laptop (feature branch, `-SNAPSHOT` version), the CI build of GitHub (every pull request), and the build of a tag on `main` (what the professor sees) |
     | **What identifies each release** | A `cfg-iterNN` tag per iteration, a `vX.Y.Z` tag per release and a `DEPLOY-<version>.md` file with the exact list of components | The `v0.x.0` tag per iteration, its release notes and the traceability page, which already list the versions of every component |
     | **Deployment** | Server JAR with a production profile, client installer (`jpackage`), H2 database in a file | None: the program runs on each laptop with `mvn` |
     | **Rollback** | Check out the tag, build, deploy that server/client pair and restore the database copy of that version | Three steps: check out the last good tag, `mvn clean verify`, start server and client. No database step, because the data is created again at start-up (D-030) |
     | **Faulty version** | Fixed with a hotfix branch, `0.4.x` or `1.0.x` | The same: the faulty tag is never deleted, and the fix is a new PATCH version (sections 17.5 and 19.6) |
     | **Backups** | Daily copy of the database from the alpha on | Not needed: there is no stored data |


     **Environments**

     - 🧑‍🏫 **Ismael:** 💻 dev → 🧪 test → 🅰️ alpha → 🅱️ beta → 🎬 demo, and each one has its own 🗄️ database
     - 👥 **Us:** 💻 each laptop (`-SNAPSHOT`) → ⚙️ CI on GitHub (`mvn -B verify`) → 🏷️ tag on `main` (`v0.x.0`)

     **Rollback when a new version fails**

     - 🧑‍🏫 **Ismael:** ❌ new version fails → ⏪ check out the last good tag → 🔨 build → 🚀 deploy server and client → 🗄️ restore the database copy
     - 👥 **Us:** ❌ new version fails → ⏪ check out the last good tag → 🔨 `mvn clean verify` → ▶️ run server and client
     - 🩹 **Both:** the faulty tag is never deleted; the fix is a new PATCH version in a hotfix branch

     **What we have to do**

     - [x] Each laptop, the CI and the tags on `main`: they already exist
     - [x] Section 19.9 is written in version 0.7 of the report
     - [ ] Ignacio confirms section 19.9 and the release labels of section 19.8 in this meeting
     - Nothing to build, install or configure: no deployment profiles, no installer, no database copies

     To decide: keep section 19.9 as it is. Ignacio also checks section 19.8 (alpha at the end of It5, beta at the end of It9, release candidate at the end of It10, final 1.0.0 on 15 December), because the release plan is his.
   - **Testing (Adam): done.** He sets a JaCoCo coverage threshold per release. Adam has already added JaCoCo to the parent pom ([PR #90](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/90), approved, CI green): the coverage of C1 is **93 % of lines and 91 % of branches** (client 90.6 % / 80.8 %, common 92.6 %, server 100 % / 99 %), and the build fails below 80 % of lines and 70 % of branches. To decide: approve that floor as **D-033** and merge #90. He also writes the test cases by hand before coding (for each requirement: one normal case, at least two error cases and one permissions case); it is a good model for the tests of C2 and C3 and for the testing plan of 15 December.
   - **What we already have:** one desktop client (D-027), and two of his quality characteristics match ours (Security with non-repudiation, and Usability with user error protection).

3. **Review of AGENTS.md with what we saw in class (10 min).** Proposed by Javier. Today AGENTS.md only says that the team designs the tests and the agent writes and runs them (`agents/architecture.md`). What the class adds:
   - **Tests the way they were explained in class** (lab session S.04.01 *JUnit 6*, topic T.4):

     | Who | What | Source |
     |---|---|---|
     | 👥 We | Design the cases in a table: equivalence classes, boundary values and error guessing, combined with *each use* or *pairwise*. Each expected result comes from a requirement, not from what the code does today | S.04.01, slides 19 and 21; T.4 (T.04.04, T.04.05) |
     | 🤖 Agent | Writes the JUnit 6 code from our table: `org.junit.jupiter` (never JUnit 4), one method per case, `@DisplayName` in English, arrange – act – assert, without touching the production code | S.04.01, slide 22 |
     | 🤖 Agent | Runs `mvn verify` and explains each failure: is the error in the test or in the code? | S.04.01, slides 22 and 23 |
     | 👥 We | A bug in the code gets an issue and a `bugfix/…` branch. The expected value is **never** changed just to make a test pass | S.04.01, slide 23 |

     In the assessment, the design of the cases counts for more than the coverage percentage or the JUnit code (S.04.01, slide 19). The testing deliverable of 15 December asks for at least 75 % coverage (slide 25); our floor is 80 % of lines and 70 % of branches (D-033), checked by the build.
   - **The professor's repository as a reference.** When the agent has a doubt, it may read [IsmaelCaballero/PrISO2-25-26](https://github.com/IsmaelCaballero/PrISO2-25-26), explain how he solved it, and wait for the team to decide. Only as inspiration: never copy code or text. His stack is different (Spring Boot, JavaFX, H2, documents in Spanish), so rule 6 of AGENTS.md (no new dependencies or tools) still applies.
   - **Also outdated in AGENTS.md if D-032 is approved:** the *Versions* row (one version per component instead of one for server and client) and the code structure in `agents/architecture.md`.
   - **Branch for the tests:** the slides use `feature/pruebas-<uc>`. Our rule (D-015) puts the tests of a use case in its own branch, `feature/UCxx-server` or `feature/UCxx-client`. Keep ours?
   - **To decide:** the new rules, and who writes them. Changing AGENTS.md needs the approval of the team (rule 9), in a pull request reviewed by another member.

4. **Theory Assignment 1, version 0.7 (20 min).** The assignment (p. 8) asks for three things, and the report has them: the plan with its trade-offs justified (Part I), the configuration management plan with the nine elements of the theory (Part II, table 11.6), and the quality plan with the characteristics justified for a hospital and the procedures to inspect, control and improve them (Part III). There is no page limit. What still needs a decision of the team:
   - The **weights** of the quality model (section 22.1) and the **thresholds** of section 23: the three critical characteristics were approved in Meeting 6 (D-029), but not the numbers.
   - The **component owners** (section 14.3): a proposal by discipline affinity; one owner signs off each component.
   - The **real hours of C1** (section 10.3): 54.5 hours reported against 22 estimated, from the seven members (Ignacio's are an estimate to confirm), and Implementation took more than twice its estimate. Most of the difference (31 hours) is work outside the estimate: coordination, agendas and minutes, agents and this report.
   - The **component tag** of the component issue template (`<component>-v<version>`): the report (section 19) only defines product tags (`v0.x.0`). Either the line is removed from the template, or the tag is added to the report.
   - D-032 and D-033, if they were not closed in point 2.

5. **Closing the report (5 min).** David applies the agreed changes on Thursday 12: accept the tracked changes, remove Annex D, the editor's note and the comments, update the table of contents and set version 1.0. Ignacio uploads it on Friday 13 in the format Ismael tells us. If Ismael has not said where, Ignacio asks him on Thursday.

6. **Status of C2 and C3 (5 min).** What is done and what is missing for Sunday 15: the analysis was merged on 8 November (#87); design (Marcos, Denis), implementation after the move of C1 (Javier) and tests (Adam).

7. **Any other business and next meeting.**

### Reminders, without discussion

- Fill self-assesment please ;(

- [PR #88](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/88) (README) needs one approval.
- If D-032 is approved, the [[Traceability and releases]] page and the issue titles change to one version per component.
