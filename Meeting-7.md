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
**Main goal:** close the final version of Theory Assignment 1, which Ignacio uploads on Friday 13 November.

**Before the meeting:** each member reads version 0.6 of the report (Word file sent to the WhatsApp group) and brings their corrections. Read also the professor's reference repository: [IsmaelCaballero/PrISO2-25-26](https://github.com/IsmaelCaballero/PrISO2-25-26).

1. **Answers from Ismael (5 min).** What he answered to Ignacio's emails about the clients and the data in memory.
2. **The professor's reference repository (10 min).** It is his own solution of the project. What it means for us:
   - **Maven modules (Javier) – proposal D-032, to approve: one submodule per component.** He uses one Maven submodule per component, as the specification asks (p. 7). Proposal: `server` and `client` become aggregators with one submodule per component (for example `server/c1-access` and `client/c1-access`), and `common` keeps the contracts. Javier moves C1 to its two submodules before implementing C2, in a feature branch with a pull request. Each component submodule has its own version (C1 1.0.0 → 1.2.0, C2 1.0.0 → 1.1.0…). To decide: approve D-032, and when the move is done and how long it takes. The traceability page has to show the version per component instead of one version for the whole server.
   - **Database (Ignacio):** he stores the data in an H2 database because Reliability is one of his quality characteristics, and recovering the data is part of it. Reliability is not one of ours (D-029). Proposal: the data stays in memory (D-030), and we only change it if Ismael says that the specification requires stored data.
   - **Environments and rollback (Ignacio):** version 0.6 adds section 19.9: three environments (each member's machine, the CI build and the tag on `main`), and rollback by checking out the last good tag and building it again.
   - **Testing (Adam):** he sets a JaCoCo coverage threshold for each release. We measured C1 on 9 November by running JaCoCo from the command line on `develop`: **93 % of lines and 91 % of branches**, with every test passing. Proposal in version 0.6: a floor of 80 % of lines and 70 % of branches for every release, and Adam adds the `jacoco-maven-plugin` to the parent pom so CI measures it on every build.
   - **What we already have:** one desktop client (D-027), and two of his quality characteristics match ours (Security with non-repudiation, and Usability with user error protection).
3. **Changes in version 0.6 of the report (10 min).** They are proposals: approve or change them. If D-032 is not approved, the changes about submodules are rejected in the Word.
   - Section 5.3 and the sections that depend on it (13.2, 15.1, 15.3, 18.1, 19.2): one Maven submodule per component, with its own version (proposal D-032).
   - Sections 6, 8.3 and 19.5: dates of the milestones after Meeting 6 (C2 and C3 on 15/11, C4 and C5 on 22/11, C6 and C7 on 29/11, It8 and It9 on 06/12, C9 on 09/12). The table of 8.3 keeps the dates of the original plan, marked as such.
   - Section 13.5: pre-release identifiers (`-alpha`, `-beta`, `-rc`) from the alpha onwards.
   - Section 19.8: alpha at the end of It5, beta at the end of It9, release candidate at the end of It10, and final version 1.0.0 on 15 December, each one with its criteria.
   - Section 19.9: environments and rollback.
   - Sections 23 and 27.1: the coverage measured in C1 and the floor of 80 % of lines and 70 % of branches.
   - Section 22.3: order of precedence when a use case is short of time.
4. **Corrections from each member (10 min).** The changes that each one brings after reading the report.
5. **Closing the report (5 min).** David applies the agreed changes on Thursday 12 and updates the table of contents. Before the upload, the open items (Annex D) and the editor's notes are removed. Ignacio uploads it on Friday 13 in the format that Ismael tells us.
6. **Status of C2 and C3 (5 min).** What is done and what is missing for Sunday 15.
7. **Any other business and next meeting.**

### Reminders, without discussion
- Send David your total hours of It0 and It1, if you have not done it yet (Ignacio, and Marcos for It0 and It1). They are written in the *Real hours* section of [[Planification]].
