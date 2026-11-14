# Meeting 8 – 15 November 2026

| | |
|---|---|
| **Date** | Sunday, 15 November 2026 |
| **Time** | 11:00 (moved from 12:00; short meeting) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | End of Milestone 2 (C2, C3) and start of Milestone 3 (C4, C5) |

*Agenda: the minutes will be added after the meeting.*

## Agenda
**Main goal:** close Milestone 2 and start Milestone 3 (C4 and C5, due 22 November). The milestone dates stay as they are.

**Before the meeting:** read the section *What changed since Meeting 7* below. It is not discussed in the meeting, but from now on everyone works this way.

1. **Milestone 2: what is left (10 min).** Milestone 2 ends today, and we plan to meet it. C2 and C3 have Requirements, Analysis and Design done (#87, #102, #107), and Javier is implementing them now. In the meeting:
   - **Implementation (Javier):** what is done and what is left of UC17, UC20 and UC12, including the patch of C1 (point 2).
   - **Tests (Adam):** the table of cases of each use case (D-034), so that the tests are written as soon as the code is ready.
   - **Release v0.2.0 / v0.3.0 (Ignacio):** when it is made, once the pull requests are merged with the build green.

2. **Patch of C1, version 1.2.1 (5 min).** C2 and C3 need these changes in C1:
   - The permissions `CONFIGURE_SYSTEM` (approved by Ignacio in #40), `CONFIGURE_INTEGRATIONS` and `MANAGE_PATIENTS` (Ignacio agrees in #46).
   - `IAuditRecorder` moves to `common` (approved by Ignacio in #40).
   - `ping()` is added to `IAuthenticatorSystem` (#43).

   To decide: approve the patch. It goes to DECISIONS.md as D-036, because it changes a finished component.

3. **Milestone 3: C4 and C5 (10 min).**
   - **C4:** UC06 and UC07 ([#66](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/66) to [#71](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/71)).
   - **C5:** UC13, UC15 and UC14. Ignacio creates their issues today.

   The analysis and the design of C4 and C5 can start now, while C2 and C3 are implemented. To decide: who does what in each discipline, and the dates within the week.

4. **Splitting the team between implementation and testing (5 min).** The professor said in class that, after the first delivery, the team should be split between implementation and testing. Today Javier implements and Adam tests, while the other five members work on requirements, analysis and design. Ignacio, as coordinator, proposes how the members are split from Milestone 3 on.

5. **Any other business and next meeting.**

## What changed since Meeting 7
New rules and changes since 11 November. Everyone applies them from C2 on.

### Components and versions
- **One Maven submodule per component (D-032).** Each component has a submodule on each side. The folder is `server/cN-<name>` and `client/cN-<name>`, and the artifactId is `server-cN-<name>` and `client-cN-<name>`. For example, C2 goes in `server/c2-configuration` and `client/c2-configuration`. C1 was moved on 12 November (#104, #105). The names are in [agents/components.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/agents/components.md).
- **One version per component.** Each component starts at 1.0.0, raises MINOR with each use case and PATCH with each fix.
  - The issue titles end in `(Cn vX.Y.Z)`, and their header says `Component: Cn vX.Y.Z` (#96, #108).
  - The pull request template asks for the component version (item V).
  - `common` keeps its own version, `1.3.0-SNAPSHOT`.

### Branches
- **The client branch is created from the server branch.** `feature/UCxx-server` comes from `develop`, and `feature/UCxx-client` from the server branch, because the client uses its contract. Each one is merged into `develop` with its own pull request.

### Tests
- **Coverage (D-033).** JaCoCo makes the build fail below 80 % of lines or 70 % of branches in any module, so a pull request with less coverage cannot be merged. C1 has 233 tests, with 93 % of lines and 91 % of branches covered.
- **Tests as in S.04.01 (D-034).** The team designs the cases in a table (equivalence classes, boundary values and error guessing), and each expected result comes from a requirement. The agent writes them with JUnit 6, one method per case, with `@DisplayName` and arrange, act, assert.
- **Permission test.** Every use case that needs a permission has a test in which a user without it gets a controlled error.

### Agents
- **The professor's repository is only an inspiration (D-034).** The agent may read it to explain how he solved something, but nothing is copied, and our decisions win.
- **Javadoc with the code (D-034).** Every class and public method has its Javadoc when it is written, not at the end.
- **Claude Code.** The members who run out of their Copilot quota use Claude Code, with the same rules: `CLAUDE.md` only imports AGENTS.md.
- **Fewer questions before planning.** Javier asked 25 questions in the sub-issues of C2 and C3 before planning them, and most of them were about the screens. As Marcos answered, the implementer decides the screens (layout, buttons, messages), as long as they do not contradict the design. Only questions about contracts (Design), about what the system must do (Requirements) or about changes to a finished component (its owner) need to be asked.

### Hours
- **Server and client (D-035).** The estimate is split between the server and the client. When you send your hours, say whether they were for the server, the client or both.

### Reminders, without discussion
- **Theory Assignment 1:** Ignacio confirms that it was uploaded and closes [#95](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/95).
- **Self-assessment of Iteration 1:** only Rodrigo is missing ([#97](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/97)).
- **Hours:** everyone sends the hours of Iterations 2 and 3.
- **Audit log:** Ismael has not answered yet about the data in memory ([#94](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/94)).
