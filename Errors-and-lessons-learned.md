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

## Lessons learned
- **Plan first, model later.** Diagrams and analysis come after the planning is approved, one iteration at a time.
- **Every agreement becomes an issue.** If a task is not an issue, it cannot be followed or measured.
- **Publish the agenda before the meeting** and review the previous action items at the start.
- **Record the hours from the first day.** Without real hours we cannot compare them with the estimate.
