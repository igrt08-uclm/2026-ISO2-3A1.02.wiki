# Meeting 10 – date to be set

| | |
|---|---|
| **Date** | To be set (Javier cannot attend on Sunday 29 November) |
| **Time** | — |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | Milestone 3 (C4, C5) and Milestone 4 (C6, C7) |

*Agenda published before the meeting. The minutes will be written on this page after the meeting.*

## Agenda
1. **Agents and issue assignment** (proposed by Ignacio, instead of an orchestrator of agents). D-041 already asks the member to assign the sub-issue to themself and move it to *In progress* before starting. Proposal: the agent does it itself when it starts working on an issue, and removes the assignment when it finishes, so that two agents never work on the same issue. To decide: who stays as the owner of the issue once the assignment is removed, or whether a label such as `agent-working` is used instead.
2. **Pull request rules in the CI** ([#212](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/212)): check the branch name and `Closes #n`. To decide: also accept `Refs #n`, or do not require an issue for `docs/` and `ci/` branches, and add `docs/` and `ci/` to the branch table of AGENTS.md.
3. **A summary per component** (`doc/plans/Cx-context.md`) that agents read first, to spend fewer tokens.
4. **PlantUML instead of Visual Paradigm** (agreed in [[Meeting 9]]): the decision in DECISIONS.md, which replaces D-017, and the change in AGENTS.md.
5. **Milestones 3 and 4:** state of C4 and C5 (implementation, tests and release) and of the requirements of C6 and C7.
6. **T2, testing part:** state of the repositories of P1, P2 and P3 ([[Testing Part]]).
7. Any other business and next meeting.
