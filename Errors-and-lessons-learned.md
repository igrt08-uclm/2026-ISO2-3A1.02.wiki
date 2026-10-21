# Errors and lessons learned

We record here every mistake we make in the project: when it happened, how we found it, and how we correct it. Each meeting also lists its own errors in its minutes ([[Minutes of meetings]]).

**Status:** ✔ Corrected · ⏳ In progress · ❌ Pending

## Meetings and minutes
| # | Error | When | Detected by | Correction | Status |
|---|---|---|---|---|---|
| E-01 | No agenda was prepared before the meetings. | [[Meeting 1]], [[Meeting 2]] | Professor (20 Oct) | The agenda is published on the meeting page and on Discord before every meeting. | ✔ Since [[Meeting 3]] |
| E-02 | The minutes did not include the review of the previous decisions, the hours or the conduct of the meeting. | [[Meeting 1]], [[Meeting 2]] | Professor (20 Oct) | New structure for all the minutes, applied to the previous meetings too. | ✔ |
| E-03 | The tasks assigned in the meetings were not created as GitHub issues. | [[Meeting 1]], [[Meeting 2]] | Ismael's email and the professor (20 Oct) | Every task assigned in a meeting becomes an issue. The issues of the past tasks are created now (the finished ones are created and closed). | ⏳ |
| E-04 | The hours worked by each member were not recorded. | [[Meeting 1]] to [[Meeting 3]] | Professor (20 Oct) | Each member records the real hours per RADIT discipline, compared with the estimate in every meeting. | ❌ |
| E-05 | Part of a meeting was held in Spanish, with some inappropriate language. | [[Meeting 3]] | Team, during the meeting | Reminder that meetings are held in English and that conduct is recorded. | ✔ |

## Planning
| # | Error | When | Detected by | Correction | Status |
|---|---|---|---|---|---|
| E-06 | We started Iteration 1 before finishing the planning: use case diagram prototype, Iteration 1 use case diagram, analysis (PR #5), issue #4 and the use case branches. | 13–18 Oct | Professor (20 Oct) | Iteration 1 work is on hold until the planning is approved. The work already done is kept and will be reused. | ⏳ |
| E-07 | We thought the planning was the coordinator's job. | [[Meeting 2]] | Ismael's email | The planning is done by the whole team, and the effort estimate is agreed in the meeting. | ✔ [[Meeting 3]] |
| E-08 | The FR priorities did not match their dependencies: FR13 (priority 2) depends on FR06 and FR07 (priority 3). | [[Meeting 1]] | Team, with the components spreadsheet ([[Meeting 3]]) | Review the priorities so that they match the development order. | ⏳ |
| E-09 | The Iteration 0 issue was not created on the project board, as the Kickoff asked. | Since 11 Oct | Team (21 Oct) | Create the It0 issue with the use case template, link it to the minutes and add it to the board. | ❌ |
| E-10 | The issue template does not include the effort in hours with and without AI, which the assignment requires. | Since 11 Oct | Team (20 Oct) | Update the template. | ❌ |

## GitHub and Git Flow
| # | Error | When | Detected by | Correction | Status |
|---|---|---|---|---|---|
| E-11 | The first ruleset had extra rules (signed commits, code scanning) that blocked the first pull request. | [[Meeting 1]] | Team, during the meeting | Rules adjusted: pull request with one approval from someone other than the author (D-001). | ✔ |
| E-12 | The Visual Paradigm file was committed directly on `main` (PRs #2 and #3). | 18 Oct | Team (October) | Nothing is committed on `main`: only tagged releases are merged into it. | ❌ |
| E-13 | Generic branches named `feature`, `hotfix` and `release` blocked the creation of `feature/...` branches. | October | Team (October) | `feature` deleted. `hotfix` and `release` still to be deleted. | ⏳ |
| E-14 | Branch names are not consistent (`feature/CU-17-…`, `RodrigoMunozMartin-upload-1`). | October | Team (October) | One name format for every branch, by use case and module. | ❌ |
| E-15 | Commits and pull requests are not linked to their issue. | Since 11 Oct | Team (October) | Every commit and PR references its issue (`Closes #n`). | ❌ |
| E-16 | A member committed from two different GitHub accounts. | October | Team (October) | Each member always uses the same account. | ❌ |

## Lessons learned
- **Plan first, model later.** Diagrams and analysis come after the planning is approved, one iteration at a time.
- **Every agreement becomes an issue.** If a task is not an issue, it cannot be followed or measured.
- **Publish the agenda before the meeting** and review the previous action items at the start.
- **Record the hours from the first day.** Without real hours we cannot compare them with the estimate.
- **Check dependencies before setting priorities.** A use case cannot have a higher priority than the use cases it needs.
