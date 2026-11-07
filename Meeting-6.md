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
**Main goal:** close everything that Theory Assignment 1 needs (Friday 13 November).

**Before the meeting:** each member brings their hours per RADIT discipline since Iteration 1 started, and reads PR #81.

### Part 1: what the report needs
1. **Hours worked (10 min).** Each member who has worked says their hours per discipline, and they go in the *Real hours* table of [[Planification]]. Compare them with the estimate of C1 (22 hours with AI).
2. **Planning: we are behind (15 min).** C1 was released on 7 November instead of 28 October (v0.1.0, #8), and 3 of the 23 deliveries are done, when the calendar expected 8. Milestone 2 has 18 open issues and none of them has an owner. Review the post-mortem of #8 (the assignment asks for its causes and how the delay is recovered, p. 6, note 13), decide the new dates and assign one owner to each sub-issue. Proposal, keeping the end of development on 9 December:

   | Week | Deliveries | Hours with AI | Hours per member |
   |---|---|---|---|
   | 09/11 to 15/11 | C2 and C3 | 32.5 | 4.6 |
   | 16/11 to 22/11 | C4 and C5 | 52.8 | 7.5 |
   | 23/11 to 29/11 | First part of C6, and C7 | 45.1 | 6.4 |
   | 30/11 to 06/12 | It8 and It9 | 54.1 | 7.7 |
   | 07/12 to 09/12 | C9 | 36.7 | 5.2 |

3. **Three quality attributes (10 min).** Choose them (#54), as the professor asked, and justify them for a healthcare system. Proposal: Security, Functional suitability and Reliability (D-029). The non-functional requirements of [[Requirements and Use Cases]] come from them.
4. **Client architectures (15 min).**
   - **One or several clients:** the assignment describes desktop and mobile clients, and web access with DICOM viewers (p. 1), and the Kickoff speaks of one Maven module per type of client (p. 11). Decide whether we build one or several. Proposal: one desktop client (D-027).
   - **One Maven submodule per component:** the assignment asks for it (p. 7), which would be nine submodules. We have three modules and one Java package per component (D-016), and the Kickoff speaks of one module per application (p. 11). #34 has no answer yet: decide what we do and how to confirm it before Friday.
   - **To close quickly:** we keep Swing, and the data stays in memory unless Ismael says otherwise.
5. **Theory Assignment 1 (15 min).** Who reviews each part, who uploads it, and in which format.
   - Part I (plan), Part II (configuration) and Part III (quality): one reviewer each, by Wednesday 11. Final version on Thursday 12, and upload on Friday 13.
   - Approve or change PR #81 (D-026 to D-029) and confirm D-025.
   - Agree how we discount the optimism of AI (D-026), and which model we name in the report.
   - Correct the formula of It3 in the spreadsheet (E-15).

### Part 2: also to discuss
6. **Pull requests without approval.** PR #86 reached `main` without the approval of another member, the same as #7 and #51 (E-13). This cannot happen again: review the rule of the repository, which nobody should be able to bypass (Kickoff, pp. 12 and 13).
7. **Distribution of work.** The professor uses GitHub Insights to see who did what. Check that each member's work appears under their own name in the commits, assign one owner to each sub-issue, and share the reviews among the team.
8. **Changes in C1.** UC18 and UC19 changed the contracts and classes (#15, #16 and #17), so the diagrams, the `.vpp` and `doc/design/` have to be updated. Decide whether the audit log should check a permission instead of a role.
9. **Testing and maintenance plan.** Testing plan, test cases, test reports with Maven (Surefire and JaCoCo), maintenance plan and its reports, all delivered on 15 December. They are not in the plan yet. Proposal: inside It11. Decide who leads it and when it starts.
10. **Self-assessment.** Fill in Iteration 1 in [[Self-assessment and experience|Self‐assesment and experience]], and Iteration 0 if it is missing.
11. **Review of [[Meeting 5]]:** #34 and #54 are open; #57 is closed, and the date of Milestone 1 stays as it was, so that the delay can be seen.
12. **Any other business and next meeting.**
