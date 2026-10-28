# Errors and lessons learned

We record here the main mistakes we make in the project: when they happened, how we found them, and how we correct them. Each meeting also lists its own errors in its minutes ([[Minutes of meetings]]).

**Status:** ✔ Corrected · ⏳ In progress · ❌ Pending

| # | Error | When | Detected by | Correction | Status |
|---|---|---|---|---|---|
| E-01 | Meetings without an agenda, and minutes without the review of the previous decisions, the hours or the conduct of the meeting. | [[Meeting 1]], [[Meeting 2]] | Professor (20 Oct) | The agenda is published before every meeting, and all the minutes follow a new structure, applied to the previous meetings too. | ✔ Since [[Meeting 3]] |
| E-02 | The tasks assigned in the meetings were not created as GitHub issues. | [[Meeting 1]], [[Meeting 2]] | Ismael's email and the professor (20 Oct) | Every task assigned in a meeting becomes an issue (D-010). The issues of the past tasks were created on 24 Oct (#21 to #29; the finished ones were created and closed) and linked from the minutes. | ✔ 24 Oct |
| E-03 | The hours worked by each member were not recorded. | [[Meeting 1]] to [[Meeting 3]] | Professor (20 Oct) | Each member records the real hours per RADIT discipline, compared with the estimate in every meeting. Agreed in [[Meeting 4]]: each member sends the hours worked until each milestone. | ⏳ Since [[Meeting 4]] |
| E-04 | We started Iteration 1 before finishing the planning: use case diagrams, analysis (PR #5), issue #4 and the use case branches. | 13–18 Oct | Professor (20 Oct) | Iteration 1 work is on hold until the planning is approved. The work already done is kept and will be reused. The plan was approved in [[Meeting 4]], and Iteration 1 started again on 25 Oct. | ✔ 25 Oct |
| E-05 | We thought the planning was the coordinator's job. | [[Meeting 2]] | Ismael's email | The planning is done by the whole team, and the effort estimate is agreed in the meeting. | ✔ [[Meeting 3]] |
| E-06 | The FR priorities did not match their dependencies: FR13 (priority 2) depends on FR06 and FR07 (priority 3). | [[Meeting 1]] | Team, with the components spreadsheet ([[Meeting 3]]) | FR06, FR07 and FR14 raised to priority 2 in the requirements table and spreadsheet (D-013), approved in [[Meeting 4]]. | ✔ 22 Oct |
| E-07 | Work was committed directly on `main` (PRs #2 and #3), against Git Flow. | 18 Oct | Team | Nothing is committed on `main`: only tagged releases are merged into it. | ❌ |
| E-08 | A branch was created with the default name of the GitHub website (`RodrigoMunozMartin-patch-1`), without an issue, and merged with that name (#32). | 25 Oct | Team, during [[Meeting 4]] | Before editing, create the issue and a branch with the agreed name (D-015) from it; ask the team when in doubt. Branches are not deleted. | ✔ [[Meeting 4]] |
| E-09 | A Visual Paradigm file was saved with a newer version (18.1), so other members could not open it. | 25 Oct | Team, during [[Meeting 4]] | Everybody uses Visual Paradigm 18.1, without automatic updates, and the version is written in the commit message (D-017). | ⏳ |
| E-10 | C1 did not end on the date of Milestone 1 (28 Oct): the implementation and testing were still pending. | 28 Oct | Team, during [[Meeting 5]] | The milestones are orientative: the date of Milestone 1 is moved when C1 ends and the change is recorded [#57](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/57). Meanwhile, the requirements and analysis of the next components start in parallel. | ⏳ |
| E-11 | Branches named only `release` and `hotfix` block the Git Flow branches `release/x.y.z` and `hotfix/x.y.z`, because Git cannot have a branch with the same name as a folder of branches. | 28 Oct | David, during [[Meeting 5]] | The two branches were removed before the first release [#53](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/53). | ✔ 28 Oct |
| E-12 | GitHub Copilot created milestones 3–7 and a pull request (#51) without being asked to, and the project context file made with it contained wrong information (for example, a `common` module that does not exist yet). | 28 Oct | Ignacio and David, during [[Meeting 5]] | The milestones and the PR were reviewed and kept. Everything GitHub Copilot produces is reviewed before it is used (D-008), and the context file is corrected [#55](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/55). | ⏳ |
| E-13 | Pull request [#51](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/51) was merged without the approval of another member, against D-001 (the same happened with #7). | 28 Oct | David, reviewing the repository | Every pull request waits for the approval of a member who is not its author, also when the author can bypass the rule. | ❌ |

## Lessons learned
- **Plan first, model later.** Diagrams and analysis come after the planning is approved, one iteration at a time.
- **Every agreement becomes an issue.** If a task is not an issue, it cannot be followed or measured.
- **Publish the agenda before the meeting** and review the previous action items at the start.
- **Record the hours from the first day.** Without real hours we cannot compare them with the estimate.
- **Review what the AI produces before using it.** GitHub Copilot can act on the repository and make mistakes: the agent suggests, the team decides.
