# Decisions

All the project's decisions are logged in **[DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md)**, in the root of the repository.

It records requirements, analysis, design and architecture decisions, assumptions, changes to the plan, and the AI tools and models we use. There is one entry per decision, written when the decision is taken and linked to the meeting minutes where it was agreed. It is also the context we give to the AI agent, so that it does not make architectural decisions for us.

## Index
| # | Decision | In short |
|---|---|---|
| D-001 | Branch protection and pull request rules | `main` and `develop` are protected; every pull request needs the approval of someone other than its author. |
| D-002 | Functional requirements | 21 requirements from the specification, plus login (FR22). |
| D-003 | Exam catalogue | It is not a separate requirement: it is part of FR17 and is loaded as seed data. |
| D-004 | Actor inheritance | *Physician* inherits from *Patient*, and a general *User* actor holds the login. |
| D-005 | Use case priorities | Priorities 1 to 4 for the use cases (updated by D-013). |
| D-006 | AI tool | We use GitHub Copilot. |
| D-007 | Iteration N = priority N | Replaced by D-012. |
| D-008 | AI-generated diagrams | They are only proposals: the team reviews and decides. |
| D-009 | Login scope | The login checks the credentials against the external SSO; *Recover password* is an extension; no sign-up. |
| D-010 | Tasks as issues | Every task assigned in a meeting is a GitHub issue. |
| D-011 | Planning rules | The whole team plans, and nothing is modelled before the plan. |
| D-012 | Iterations | As a rule, one component per iteration (9 components). |
| D-013 | Development order | The order follows the dependencies, not only the priority. |
| D-014 | Versioning | Product version in the parent pom (tag `vx.y.z` on `main`); independent `server` and `client` versions. |
| D-015 | Client and server | One sub-issue, branch and pull request each; the server part first. |
| D-016 | Maven structure | Parent pom, `server`, `client` and `common` modules; simulated communication and hospital systems. |
| D-017 | Visual Paradigm | Everybody uses version 18.1 (replaced by D-046). |
| D-018 | Issues in advance | The issues of a component can be created before the previous one is finished (updates D-015). |
| D-019 | Effort estimate | Kept in the plan and linked from the component issue (updates D-011). |
| D-020 | Milestones | One milestone per delivery date; a milestone can cover several iterations. |
| D-021 | Version order | Within an iteration, a use case that depends on another takes the higher version (updates D-014). |
| D-022 | No deletion | Records are deactivated or cancelled, never deleted. |
| D-023 | Data ownership | Each component owns its data; interfaces of later components are simulated (extends D-016). |
| D-024 | Patient discharge | Discharging a patient deactivates the record and cancels their appointments. |
| D-025 | Working with AI | Spec-Driven Development: the agent reads, asks, plans and waits for a yes before coding (in force since PR #61; extended by D-034 in Meeting 7). |
| D-026 | Effect of AI on the plan | Disciplines that AI reduces, estimate in tokens and how the optimism bias is discounted (approved in Meeting 6, PR #81). |
| D-027 | Client scope | One desktop client; mobile, web and DICOM viewers out of scope (approved in Meeting 6, PR #81; confirmed by Ismael). |
| D-028 | Plan totals and recovery | 243.2 h and 9,080 € with AI, and the hours left in five weeks (approved in Meeting 6, PR #81). |
| D-029 | Critical quality characteristics | Security (non-repudiation), Functional suitability (functional appropriateness) and Usability (user error protection) (approved in Meeting 6, PR #81). |
| D-030 | Swing and data in memory | The client uses Swing and the data stays in memory, with no database, also the audit log (approved, recorded in PR #81; confirmed by Ismael, PR #113). |
| D-031 | Operational assumptions | The ten assumptions of the plan, also on the page Planification (approved in Meeting 6, PR #81). |
| D-032 | One Maven submodule per component | `server` and `client` become aggregators with one submodule per component, each with its own version (approved in Meeting 7, PR #91; confirmed by Ismael). |
| D-033 | Test coverage threshold | At least 80 % of lines and 70 % of branches per module, checked by JaCoCo in `mvn verify` (approved in Meeting 7, PR #91). |
| D-034 | Rules for the agents | The professor's repository only as an inspiration, tests as in S.04.01, Javadoc with the code, other agents when the Copilot quota runs out (approved in Meeting 7, PR #91). |
| D-035 | Server and client hours | The estimate of each discipline is split between the server and the client with one rule per discipline, after Ismael's answer (PR #106). |
| D-036 | Patches of a finished component | C1 1.2.2, one patch for UC20 and UC12 (with `MANAGE_PATIENTS` for Admissions staff); a finished component raises PATCH in its own pull request approved by its owner, and `common` raises MINOR when contracts are added (approved in Meeting 8, PR #113; updated in PR #117). |
| D-037 | Patient identifier | `patientId` is generated by the server (P-0001…); `identifier` is the health card number, required and unique, used to detect duplicates; `nationalId` is optional (agreed in #46, PR #117). |
| D-038 | The coordinator may approve his own pull requests | With the build green, and saying so in the pull request; every other member still needs another approval (D-001), after Ismael's answer (E-13, PR #117). |
| D-039 | Orders cannot be edited or cancelled in C4 | FR06 and FR07 do not ask for it; if it is needed later it is a change of status, never a deletion (agreed in #65, PR #148). |
| D-040 | Scheduling needs of a follow-up order | A follow-up order generates the needs of the next 12 months when it is created, without a timer, and UC13 books them (agreed in #65, PR #148). |
| D-041 | Issues in progress, and one agent per use case | Before starting a sub-issue, the member assigns it to themself and moves it to *In progress*; only one agent works on each sub-issue at a time (lab session of 17/11, PR #151). |
| D-042 | Write access and protected feature branches | Every member keeps the *write* role; a second ruleset, created by the coordinator, stops anyone deleting or force-pushing the work branches (lab session of 17/11, PR #151). |
| D-043 | Tokens used by the agents | Each member records the tokens of every iteration on [[Token usage]] (rule 19 of AGENTS.md), and the totals are compared with the estimate of D-026 (lab session of 17/11, PR #151). |
| D-044 | Requirements traceability matrix | The page [[Requirements traceability matrix]] follows each requirement down to its analysis, design, code, tests and release, and the agent updates it when a sub-issue is merged (rule 20 of AGENTS.md, PR #151). |
| D-045 | Spending tokens without losing quality | Rule 21 of AGENTS.md: one task per conversation, read only what is needed, and filter long output without hiding failures; practices in `agents/token-efficiency.md` (PR #153). |
| D-046 | Migration of UML diagrams to PlantUML | All official UML models live as modular `.puml` files under `doc/` (`doc/use-cases/`, `doc/analysis/`, `doc/design/`) with `!includesub` shared definitions and native Sequence diagrams for analysis; `doc/ISO-Project.vpp` is retired (approved in Meeting 9, #143, #177, PR #181; replaces D-017, updates D-008, retires A4 of D-031). |
| D-047 | One context file per component | Each component has a short summary, `doc/plans/Cn-context.md`, that the agent reads first in step 1; the sources win if they disagree (proposed on 23/11 outside a meeting, PR [#213](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/213)). |
| D-048 | Links to issues, shared documents and handoff | `Refs #n` unless the pull request completes the issue; shared documents change only in `docs/` branches; Implementation and Testing hand over the work in writing (proposed on 24/11 outside a meeting, PR [#223](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/223)). |
