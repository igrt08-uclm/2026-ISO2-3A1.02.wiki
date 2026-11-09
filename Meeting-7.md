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

1. **Answers from Ismael (5 min).** What he answered to Ignacio's emails about the Maven modules, the clients and the data in memory.
2. **The professor's reference repository (15 min).** It is his own solution of the project. What it means for us:
   - **Maven modules (Javier):** he uses one Maven submodule per component (`iso2-common`, ten domain modules, `iso2-server-app` and `iso2-client-app`). Our report argues the opposite (section 5.3). Decide whether we move C1 to its own submodule before C2 starts, and rewrite section 5.3.
   - **Database, environments and rollback (Ignacio):** he stores the data in an H2 database, and his configuration plan defines environments and how to go back to a previous version. Version 0.6 adds section 19.9 for our case, with the data in memory (D-030). Decide whether we keep D-030 or add a database.
   - **Testing (Adam):** he sets a JaCoCo coverage threshold that rises with each release. Version 0.6 proposes 60 % of lines at alpha, 70 % at beta and 75 % at the release candidate and delivery. Adam measures the coverage of C1 first, to check that the thresholds are realistic.
   - **What we already have:** one desktop client (D-027), and two of his quality attributes match ours (Security with non-repudiation, and Usability with user error protection).
3. **Changes in version 0.6 of the report (10 min).** Approve or change them:
   - Section 13.5: we use pre-release identifiers (`-alpha`, `-beta`, `-rc`).
   - Section 19.8: alpha at the end of It5, beta at the end of It9, release candidate at the end of It10, and final version 1.0.0 on 15 December, each one with its criteria.
   - Section 19.9: environments and rollback.
   - Sections 23 and 27.1: coverage threshold per release.
   - Section 22.3: order of precedence when a use case is short of time.
4. **Corrections from each member (10 min).** The changes that each one brings after reading the report.
5. **Closing the report (5 min).** David applies the agreed changes on Thursday 12 and updates the table of contents. Before the upload, the open items (Annex D) and the editor's notes are removed. Ignacio uploads it on Friday 13 in the format that Ismael tells us.
6. **Status of C2 and C3 (5 min).** What is done and what is missing for Sunday 15.
7. **Any other business and next meeting.**

### Reminders, without discussion
- Send David your total hours of It0 and It1, if you have not done it yet (Ignacio, and Marcos for It0 and It1). They are written in the *Real hours* section of [[Planification]].
