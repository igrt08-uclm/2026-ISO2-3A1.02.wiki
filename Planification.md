# Effort Estimation

This page is the effort estimation of the project plan (Iteration 0). The first table shows, for each iteration, its phase, its component, the hours estimated for each RADIT discipline (Requirements, Analysis, Design, Implementation, Testing) with AI, the total hours with and without AI, the days and the cost. The tables below show the estimate of each use case of each component, with and without AI. Iteration 0 and the final iteration (Transition) have the fixed costs of the assignment (1,000 € and 2,000 €). The dates and versions of each iteration are on the [[Traceability and releases]] page.

The estimate is kept in the [effort spreadsheet](https://docs.google.com/spreadsheets/d/1bkVS8IKEQhBJjI7nlQjtzXkywqMT65zWisyTdbrx0qE/edit) (D-019). The cost assumed is 25 €/h, as in the example of the Kickoff (p. 27). The days are hours ÷ (7 members × 8 h), rounded up, as in the Kickoff. This assumes seven full-time consultants. [[Meeting 5]] explains the limits of that assumption and [[Meeting 6]] records the revised calendar.

## Whole_project
| It | Phase | Component | R | A | D | I | T | Hours with AI | Hours without AI | Days | Cost with AI (€) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | Inception | - | - | - | - | - | - | - | - | 5 | 1000.0 |
| 1 | Elaboration | 1 | 5 | 5 | 6 | 4.5 | 1.5 | 22 | 28.5 | 1 | 550.0 |
| 2 | Elaboration | 2 | 5.5 | 4.5 | 5 | 2.5 | 3 | 20.5 | 29.5 | 1 | 512.5 |
| 3 | Construction | 3 | 3.4 | 2.3 | 2.7 | 1.2 | 2.4 | 12 | 15 | 1 | 300.0 |
| 4 | Construction | 4 | 4.6 | 4.2 | 5.4 | 4 | 2 | 20.2 | 25 | 1 | 505.0 |
| 5 | Construction | 5 | 8.1 | 6.8 | 6.8 | 4.7 | 6.2 | 32.6 | 44.2 | 1 | 815.0 |
| 6 | Construction | 6 | 6.5 | 5.1 | 4.4 | 3.2 | 3.8 | 23 | 32 | 1 | 575.0 |
| 7 | Construction | 7 | 5.6 | 4.1 | 4.4 | 4.8 | 3.2 | 22.1 | 29.3 | 1 | 552.5 |
| 8 | Construction | 3 & 6 | 6.6 | 5.9 | 7.1 | 4.9 | 5.8 | 30.3 | 41.4 | 1 | 757.5 |
| 9 | Construction | 4 & 8 | 4.9 | 5.5 | 5.2 | 4.4 | 3.8 | 23.8 | 29.1 | 1 | 595.0 |
| 10 | Construction | 9 | 8.5 | 6.8 | 7.1 | 6.9 | 7.4 | 36.7 | 45.3 | 1 | 917.5 |
| 11 | Transition | - | - | - | - | - | - | - | - | 14 | 2000.0 |
| | **Total** | | 58.7 | 50.2 | 54.1 | 41.1 | 39.1 | **243.2** | **319.3** | 29 | **9080.0** |

**Total without AI:** 319.3 hours, that is, 7,982.50 € plus the fixed 3,000 € of Iterations 0 and 11 (10,982.50 € in total, compared with 9,080 € with AI). The two estimates differ by 76.1 hours (23.8%) and €1,902.50. Only the AI-assisted project was carried out, so the saving is a forecast.

**Correction:** the plan approved in [[Meeting 4]] gave 250.4 hours and 9,260 €, because the discharge of FR12 was counted in It3 and in It8 (E-15). It is only delivered in It8. The totals above use the correction in D-028. Meeting 4 preserves the original estimate. The spreadsheet was corrected on 9 November and gives the same totals (243.2 h, 29 days and 9,080 €).

| Discipline | With AI | Without AI | Saving |
|---|---|---|---|
| Requirements | 58.7 | 74.0 | 20.7 % |
| Analysis | 50.2 | 63.2 | 20.6 % |
| Design | 54.1 | 61.6 | 12.2 % |
| Implementation | 41.1 | 59.4 | 30.8 % |
| Testing | 39.1 | 61.1 | 36.0 % |

## Server and client (D-035)
Ismael asked for the hours of each RADIT discipline to be separated between the client and the server, because they are two different systems (#34). The estimate was made per use case, so its hours are split with one rule per discipline. The totals do not change. From C2 on, each client and server sub-issue records its real hours, and the rule is corrected with them.

| Discipline | Server | Client | Reason |
|---|---|---|---|
| Requirements | 50 % | 50 % | One specification per use case, which both sides implement |
| Analysis | 60 % | 40 % | Control and entity classes belong to the server; boundary classes to the client |
| Design | 50 % | 50 % | One design class diagram for each side, as in C1 and C2 |
| Implementation | 40 % | 60 % | In C1 the client has about 500 lines of code, and the server and common about 260 (JaCoCo, 9 November) |
| Testing | 50 % | 50 % | Each side has its own tests |

| It | Component | Server (h) | Client (h) | Total with AI (h) |
|---|---|---|---|---|
| It1 | C1 | 11.05 | 10.95 | 22.0 |
| It2 | C2 | 10.45 | 10.05 | 20.5 |
| It3 | C3 | 6.11 | 5.89 | 12.0 |
| It4 | C4 | 10.12 | 10.08 | 20.2 |
| It5 | C5 | 16.51 | 16.09 | 32.6 |
| It6 | C6 | 11.69 | 11.31 | 23.0 |
| It7 | C7 | 10.98 | 11.12 | 22.1 |
| It8 | C6 + C3 | 15.25 | 15.05 | 30.3 |
| It9 | C8 + C4 | 12.01 | 11.79 | 23.8 |
| It10 | C9 | 18.34 | 18.36 | 36.7 |
| **Total** | | **122.51** | **120.69** | **243.2** |

Without AI: 160.03 hours for the server and 159.27 for the client (319.3 in total).

## Real hours

Each member sends the hours worked until each milestone (E-03), and they are written here to compare them with the estimate. The estimate is not overwritten.

The detail is kept in the [Real hours workbook](https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/Real_hours.xlsx): one row per task with member, iteration, component, RADIT discipline, side (server, client or both, D-035) and hours, and a summary by iteration, discipline and member. *Other* covers work outside RADIT, such as planning or preparing the AI agents. Meetings are not counted there, because their hours are in each minutes page. Figures given as a range are counted at the midpoint.

| It | Component | Estimate with AI | Recorded hours | Members with entries in the workbook |
|---|---|---|---|---|
| 0 | Inception | Fixed cost | 33.25 (R 8.25, A 6, Other 19) | Ignacio, David, Rodrigo, Adam |
| 1 | C1 | 22 | 54.5 (R 4, A 3.5, D 5, I 9.75, T 1.25, Other 31) | All seven members |
| 2 | C2 | 20.5 | 24.41 (R 1.5, A 4, D 2, I 3.91, T 4, Other 9) | Ignacio, David, Rodrigo, Marcos, Javier, Adam |
| 3 | C3 (register, modify) | 12 | 15.5 (R 1, A 2, D 2, I 1.25, T 2.75, Other 6.5) | Ignacio, David, Rodrigo, Denis, Javier, Adam |
| 4 | C4 | 20.2 | 22.08 (R 0.5, A 0.5, D 3, I 7.08, T 3.5, Other 7.5) | All seven members |
| 5 | C5 | 32.6 | 24 (R 1.5, A 3, D 3, I 6, T 2.5, Other 8) | Ignacio, David, Rodrigo, Marcos, Javier, Adam |
| 6 | C6 | 23.0 | 18.2 (R 3, A 1.7, D 2, I 3.5, T 2, Other 6) | Ignacio, David, Rodrigo, Marcos, Javier, Adam |
| 7 | C7 | 22.1 | 16.3 (R 3, A 1.3, D 2, I 3, T 2.5, Other 4.5) | Ignacio, David, Rodrigo, Denis, Adam |
| 8 | C6 + C3 | 30.3 | 31 (R 1, A 1.5, D 3, I 14.5, T 1.5, Other 9.5) | All seven members |
| 9 | C8 + C4 | 23.8 | 30.5 (R 2.5, A 2, D 3.5, I 11.5, T 3, Other 8) | All seven members |
| 10 | C9 | 36.7 | 37 (R 3, A 3, D 3, I 10.5, T 3.5, Other 14) | All seven members |
| 11 | Transition | Fixed cost | 13 estimated (D 1.25, I 2, T 3.5, Other 6.25) | Estimated from recorded work; confirmed by all seven members on 07/12 |

The hours of It4 to It7 added on 29/11 were estimated from the merged pull requests and then confirmed by each member. The hours of It8 to It10 were added on 05/12 from the merged pull requests. They were estimated from the pull requests of each member (the coordination of Ignacio from his reviews and merges) and confirmed by each member on 05/12.

For It11 the team agreed to estimate hours from the work recorded in pull requests, reviews, the wiki and the submission. Member totals: Ignacio 1.5 h, David 3.5 h, Marcos 1.75 h, Denis 0.5 h, Rodrigo 0.25 h, Adam 0.5 h and Javier 5 h. All seven members confirmed these estimates on 7 December. The workbook records them as confirmed.

### Estimate and recorded effort at closure

| Scope | Planned with AI | Recorded |
|---|---:|---:|
| It1–It10, RADIT only | 243.20 h | 169.49 h |
| It1–It10, tasks logged as *Other* | No separate estimate | 104.00 h |
| It1–It10, all logged tasks | 243.20 h | 273.49 h |
| It0 and It11 | €3,000 fixed | 46.25 h |
| All iterations | €9,080 budget | 319.74 h |

Including *Other*, the ten development iterations took 30.29 h more than the RADIT budget. It1 alone accounts for 31 h of setup outside RADIT. Implementation took 70.99 h against 41.10 h planned. The extra 29.89 h on implementation are already part of the RADIT total.

The workbook contains 143 confirmed entries, including estimates the team confirmed. Meeting time is recorded separately. A future estimate should budget for setup separately and check implementation and review time at each milestone. [[Traceability and releases]] shows how the team recovered the initial delay.

### Estimates by component

D-019 keeps the estimates in one place. Each table below compares the same use cases by RADIT discipline, with and without AI. For UC12, add registration and modification in It3 to discharge in It8 only once.

[C1](#component_1) · [C2](#component_2) · [C3](#component_3) · [C4](#component_4) · [C5](#component_5) · [C6](#component_6) · [C7](#component_7) · [C8](#component_8) · [C9](#component_9)

## Component_1
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 22 | 1 | 1.5 | 2 | 1.5 | 0.5 | 22 | 1 | 1.5 | 2 | 2.5 | 1.5 |
| 18 | 2 | 2 | 2 | 1.5 | 0.5 | 18 | 2 | 2 | 2 | 2.5 | 1.5 |
| 19 | 2 | 1.5 | 2 | 1.5 | 0.5 | 19 | 2 | 1.5 | 2 | 3 | 1.5 |

## Component_2
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | 2.5 | 2 | 3 | 1.5 | 2 | 17 | 3 | 4 | 3.5 | 2 | 2 |
| 20 | 3 | 2.5 | 2 | 1 | 1 | 20 | 4 | 3 | 3 | 3 | 2 |

## Component_3
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12 (register, modify) | 3.4 | 2.3 | 2.7 | 1.2 | 2.4 | 12 (register, modify) | 4 | 3 | 3 | 2 | 3 |
| 12 (discharge) | 1.2 | 1.6 | 2.4 | 1 | 1 | 12 (discharge) | 2 | 2 | 2.5 | 2 | 2 |

## Component_4
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 6 | 2.6 | 2.5 | 3 | 2 | 1 | 6 | 2 | 3 | 3 | 2 | 3 |
| 7 | 2 | 1.7 | 2.4 | 2 | 1 | 7 | 3 | 2 | 2.5 | 2.5 | 2 |
| 8 | 2.6 | 2.3 | 3.2 | 2.8 | 2.3 | 8 | 3 | 3 | 3.7 | 3 | 3.4 |

## Component_5
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 13 | 3 | 2 | 1.5 | 1 | 1.5 | 13 | 4 | 3 | 2 | 2 | 3 |
| 14 | 2.5 | 2.3 | 2.6 | 2 | 2.4 | 14 | 3.2 | 2.4 | 2.9 | 3.4 | 3 |
| 15 | 2.6 | 2.5 | 2.7 | 1.7 | 2.3 | 15 | 4 | 3 | 2.6 | 2.3 | 3.4 |

## Component_6
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3.4 | 2.4 | 1.5 | 1.6 | 1.5 | 1 | 4.3 | 3.2 | 2.1 | 2.6 | 3 |
| 3 | 2.7 | 2.6 | 2.1 | 1.3 | 2.5 | 3 | 3.6 | 2.6 | 2.4 | 2.8 | 2.8 |
| 4 | 3.1 | 2.7 | 2.9 | 1.6 | 2.3 | 4 | 3.9 | 3.6 | 3 | 2.9 | 3.4 |
| 5 | 2.7 | 1.7 | 2.6 | 2.6 | 2.3 | 5 | 3.4 | 3 | 3 | 3.6 | 3.7 |

## Component_7
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 9 | 2.4 | 1.7 | 1.9 | 2.3 | 1.5 | 9 | 3 | 2.6 | 2.7 | 2.6 | 3 |
| 10 | 3.2 | 2.4 | 2.5 | 2.5 | 1.7 | 10 | 4 | 2.8 | 3 | 2.8 | 2.8 |

## Component_8
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 2.3 | 3.2 | 2 | 1.6 | 1.5 | 2 | 4 | 3 | 2 | 2 | 2 |

## Component_9
| UC (with AI) | R | A | D | I | T | UC (without AI) | R | A | D | I | T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 11 | 3.5 | 2.4 | 2.8 | 1.7 | 2 | 11 | 4 | 3.4 | 2.7 | 2 | 3 |
| 16 | 2.7 | 2.7 | 1.6 | 2.6 | 2.8 | 16 | 2.9 | 2.6 | 3.4 | 3.6 | 2.7 |
| 21 | 2.3 | 1.7 | 2.7 | 2.6 | 2.6 | 21 | 3.7 | 3 | 2.6 | 2.3 | 3.4 |

## Operational assumptions

The plan relies on these assumptions (D-031), as the assignment asks (p. 3). They are the same as in section 2 of the theory report.

| # | Assumption | Consequence if it is false |
|---|---|---|
| A1 | Each consultant is available 40 hours per week, and the team has seven members, but not all of them work on every discipline: R and D have two owners; A, I and T have one each. Ismael confirmed that 8 hours per day can be assumed for simplicity, although an organisation works 43 hours per week (9 hours from Monday to Thursday and 7 on Friday) (#34). | The critical path of It5 and It10 (the two heaviest iterations) lengthens; the calendar of section 6 of the report is no longer feasible and the end date moves. |
| A2 | AI assistance is available 24 hours a day, but every AI output needs human review before it is merged; the schedule therefore books the review, not the generation. | A higher AI ratio does not shorten anything: the bottleneck is reviewer availability, not token throughput (E-12, E-13). |
| A3 | The cost of AI tooling is zero for the team: GitHub Copilot is covered by the university licence. As most members ran out of their monthly Copilot quota, the professor allowed us to use Claude Code, which most of us already had, so the members without quota left use Claude Code under the same rules (AGENTS.md). It is a personal licence of each member and is not charged to the project. | The budget of section 8 of the report must add a licensing line. The 9,080 € figure assumes no tooling cost. |
| A4 | *(Retired by D-046)* Visual Paradigm 18.1 is available to all seven members with an academic licence (D-017). Replaced by plain-text PlantUML (`.puml`) models in `doc/` after Meeting 9 (#177). | No longer applies after migrating to PlantUML (D-046). |
| A5 | The external systems are simulated behind interfaces, and no integration test uses a real endpoint. | FR20 grows from a configuration use case to an integration project; C2 and C1 both change. |
| A6 | The examination catalogue is seed data, not a separate requirement (D-003). | FR17 would not cover the catalogue: a new requirement would be needed, and FR06 and FR13 would depend on it. |
| A7 | Iteration 0 and Iteration 11 have fixed costs of 1,000 € and 2,000 € given by the assignment, not estimated by us. | The total of 9,080 € and the comparison with 10,982.50 € both become invalid. |
| A8 | Human work costs 25 € per hour in every discipline. The specification itself gives no rate. | Every cost of section 8 of the report changes. Exercise E.01.02 also considers a different rate for each profile. |
| A9 | We build one client, a Java desktop application. Mobile and web clients and DICOM image viewers are out of scope (D-027). The Kickoff (p. 11) speaks of one Maven module per type of client. | Each new type of client is a new Maven module that uses the same contracts, and FR09 needs a viewer for the images. |
| A10 | The client uses Swing, and the data is kept in memory while the program runs: no database is implemented (D-030). | The repositories get a new implementation behind the same interfaces, for example IUserAccountRepository. |
