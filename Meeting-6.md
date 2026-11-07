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
**Main goal:** leave Theory Assignment 1 ready for Friday 13 November. The second part covers other matters that cannot wait.

**Before the meeting:** each member reads the latest version of the report (Word file sent to the WhatsApp group) and brings their changes, brings their hours per RADIT discipline since Iteration 1 started, and reads PR #81.

**Already approved, no need to discuss it:** the client uses Swing and the data stays in memory (D-030).

### Part 1: Theory Assignment 1
1. **Hours worked (10 min).** Each member who has worked says their hours per discipline, and they go in the *Real hours* table of [[Planification]]. Compare them with the estimate of C1 (22 hours with AI).
2. **Planning: we are behind (15 min).** C1 was released on 7 November instead of 28 October (v0.1.0, #8). Decide the new dates, one owner for each sub-issue and the owners of the components (section 14.3 of the report). Proposal (D-028), keeping the end of development on 9 December:

   | Week | Deliveries | Hours with AI | Hours per member |
   |---|---|---|---|
   | 09/11 to 15/11 | C2 and C3 | 32.5 | 4.6 |
   | 16/11 to 22/11 | C4 and C5 | 52.8 | 7.5 |
   | 23/11 to 29/11 | First part of C6, and C7 | 45.1 | 6.4 |
   | 30/11 to 06/12 | It8 and It9 | 54.1 | 7.7 |
   | 07/12 to 09/12 | C9 | 36.7 | 5.2 |

3. **Three quality attributes (15 min).** The professor asks for three characteristics with at least one subcharacteristic each, and then for their impact on the requirements, a change request and an updated schedule (P.01.03, slide 13). We have to fulfil whatever we choose, so this proposal takes what C1 already does and what does not change the architecture:

   | Attribute and subcharacteristic | Why it matters in a hospital | What it requires | What is left to do |
   |---|---|---|---|
   | **Security:** Non-repudiation | A clinical record has to prove who did what and when | Each critical operation records the user, date and time, and nobody can change it | Done in C1 (UC19). Each new component records its operations |
   | **Functional suitability:** Functional appropriateness | Each profile only reaches the functions it needs | Access by role, and a controlled error for unauthorised actions | Done in C1 (UC18). Each new component checks the role |
   | **Usability:** User error protection | A wrong date or health card number reaches the patient, and the staff work under time pressure | Validate formats and ranges in client and server, and confirm before deactivating or cancelling | Some validation is in C1. A small part of each new form |

   - **Who proposed them:** Ignacio has this action (#54), and he can bring his own proposal, because the issue has none yet. In his first version of the report, he gave the highest weights to Functional suitability (20), Security (20) and Reliability (15). David took those three for D-029 (PR #81), and after reading P.01.03 he changed the proposal to replace Reliability with Usability.
   - **Why not Reliability:** availability of 99 %, circuit breaker, rollback in a database and recovery after a shutdown (slide 10) clash with having the data in memory (D-030). Only Maturity would fit, and C1 has no logging yet.
   - **Why not the others:** Performance efficiency needs load tests, Compatibility needs real data exchange with systems that we simulate, and Portability adds little with one desktop client. Maintainability is the fallback: Testability with JaCoCo, which we need anyway for the test reports, but nobody has measured whether we reach its 75 % of branch coverage.
   - **To confirm with Ismael:** the slides are examples, and one of them keeps the audit log in persistent records (slide 11), while ours is in memory (D-030). See the questions below.
   - **To decide:** the three attributes, their weights and thresholds (sections 22 and 23 of the report), and who writes the impact, the change request and the updated schedule.
4. **One client or several (5 min).** The assignment describes desktop and mobile clients, and web access with DICOM viewers (p. 1), and the Kickoff speaks of one Maven module per type of client (p. 11). More clients are not in the hours of the plan. Proposal: one desktop client, justified in the report (D-027).
5. **Maven modules: one submodule per component? (15 min).**
   - **Module or package:** a *module* is a subproject with its own `pom.xml`: it is built, tested and versioned by itself, and it declares what it depends on. A *package* is only a folder of Java code inside a module.
   - **What we have (D-016):** three modules, `common`, `server` and `client`. C1 is the package `access` inside each of them, and the other components would be more packages.
   - **What the documents say:** the assignment says that each component must be an individual Maven submodule (p. 7). The Kickoff speaks of one module per application (p. 11). They do not say the same, and Ismael has not answered (#34).
   - **Options:**

     | Option | Example | For | Against |
     |---|---|---|---|
     | Keep one package per component | The packages `access` and `patients` inside `server` | Nothing has to be moved | It may not meet the assignment, and a component has no `pom.xml` or version of its own |
     | One submodule per component, inside each application | The submodules `server/access`, `server/patients` and `client/access` | It meets both documents, and each component has its own `pom.xml`, version and dependencies | C1 has to be moved and the `pom.xml` files rewritten, there are many more modules to maintain, and those hours are not in the plan |

   - **Why tomorrow:** only C1 is written, so moving it now costs the least. The modules also count in the rubric (configuration management, P.00.a, slide 11), and they go in the SCM plan of the report.
   - **To decide:** what we do until Ismael answers next week. Proposal: if there is no answer by Wednesday 11, we use submodules, because they meet both documents.
6. **Organising the report (10 min).**
   - Approve or change PR #81, and confirm D-025.
   - Agree how we discount the optimism of AI (D-026).
   - Unless someone objects, the report stays in English, names no model, and leaves the meetings and the report itself out of the cost, as the plan approved in Meeting 4 does.
   - Ignacio corrects the spreadsheet (E-15): the formula of It3, the estimate of C1 and the days.
   - Moodle has no activity for this delivery yet (checked on 7 November). Ismael will tell us next week where to upload it and in which format.
   - Everyone reviews the whole report by Wednesday 11, and the final version is ready on Thursday 12. Ignacio uploads it on Friday 13.

### Questions for Ismael
We agree them in the meeting, and we ask them next week:
- **Maven:** the assignment says that each component must be a Maven submodule (p. 7), and the Kickoff speaks of one module per application (p. 11). We have three modules (`common`, `server` and `client`) with one package per component. Is that valid, or do you want one submodule per component?
- **Clients:** the assignment describes desktop, mobile and web clients (p. 1). We only build a desktop client, and the contracts would allow others. Is that enough if we justify it in the report?
- **Data in memory:** we do not use a database, so all the data, including the audit log, is kept in memory while the program runs. Is that valid?

### Part 2: other matters
7. **Ignacio's pull requests (5 min).** Ignacio approves the pull requests of the rest of the team as coordinator, and that stays as it is. His own pull requests #7 and #51, and the release #86, were merged without any approval (E-13). The Kickoff asks for one approval and an empty bypass list, even for the coordinator (pp. 12 and 13). The rule of the repository already asks for one approval, so decide who approves Ignacio's pull requests, and Ignacio checks that the bypass list is empty.
8. **Changes in C1 (5 min).** UC18 and UC19 changed the contracts and classes (#15, #16 and #17), so Marcos and Denis have to update the diagrams, the `.vpp` and `doc/design/`. Decide whether the audit log should check a permission, as UC18 does, instead of a role.
9. **Testing and maintenance plan (10 min).** Adam leads the testing. The testing plan, the test cases, the test reports with Maven (Surefire and JaCoCo), the maintenance plan and its reports are delivered on 15 December and are 45 % of the lab rubric, and they are not in the plan yet. Proposal: inside It11. Decide when it starts, and who writes the maintenance plan.
10. **Any other business and next meeting.**

### Reminders, without discussion
- Each member uploads their own work with their own account, because the professor uses GitHub Insights to see who did what. Adam does not appear as the author of any commit yet.
- Fill in Iteration 1 in [[Self-assessment and experience|Self‐assesment and experience]], and Iteration 0 if it is missing.
