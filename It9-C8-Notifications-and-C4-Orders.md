# Iteration 9 · C8 Notifications and C4 Clinical orders (UC08)

← [[It8 C6 Portal and C3 Patients]] · [[All iterations|Iterations]] · [[It10 C9 Statistics]] →

| | |
|---|---|
| **Phase** | Construction |
| **Components** | C8 Notifications · C4 Clinical orders (tracking of orders) |
| **Use cases** | ✅ UC02 Receive automatic notifications and reminders about appointments (FR02) · ✅ UC08 Track own orders and consult execution schedules (FR08) |
| **Versions in `v0.10.0`** | C8 `1.0.0` (server and client) and C4 `1.2.0` (server and client). |
| **Dates** | Due 06/12/2026 · Milestone 6 |
| **Release** | [v0.10.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.10.0), published on 05/12/2026 ([PR #402](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/402)). |
| **Effort** | Estimate with AI 23.8 h · confirmed 30.5 h ([[Planification]]) |
| **Component issues** | C8 [#283](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/283) · C4 [#65](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/65) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

## Requirements
The requirements of both use cases were agreed on 03/12 by Requirements and the Coordinator, from the drafts and answers in each issue. The agreed scenarios and rules are in the description of each issue.

| Use case | Issue | Client | Server |
|---|---|---|---|
| ✅ UC02 Notifications and reminders | [#284](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/284) | [#285](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/285) | [#286](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/286) |
| ✅ UC08 Track own orders and execution schedules | [#72](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/72) | [#73](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/73) | [#74](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/74) |

**UC02.** The Timer checks every hour; the patient gets a reminder 24 hours before each appointment, with the preparation instructions of the test type, and a notice when a report is available. The patient reads the notifications in a list in the client. The channel (e-mail or SMS) is simulated (D-016), and the interval and the reminder period are fixed values of C8, not parameters.

**UC08.** The physician lists their own orders with patient, test type, status and date of the appointment (pending scheduling, booked, executed, report validated or cancelled), and consults the free slots of the test type for the next 30 days. It changes nothing: managing the schedule belongs to the admissions staff (UC13, UC14).

The use case diagrams are on `develop`, merged in [#345](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/345): [C8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/use-cases/C8-use-cases.puml) and [C4, with UC08](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/use-cases/C4-use-cases.puml).

Patches of finished components that these use cases need (D-036). They say what must be readable and by whom; Design proposes the contracts:

| Patch | Needed by | Issue |
|---|---|---|
| C5 1.2.3: appointments in a time window for the Timer; free slots and appointment state for the physician | UC02, UC08 | [#350](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/350) |
| C7 1.1.2: reports that became validated; execution and report state of each order | UC02, UC08 | [#351](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/351) |
| C2 1.1.6: preparation instructions of a test type for the Timer | UC02 | [#347](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/347) |
| C3 1.1.1: contact data and active state of a patient for the Timer | UC02 | [#348](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/348) |

The release versions are recorded in [[Traceability and releases]] (D-036).

## Analysis
Merged in `develop` (decisions D83 to D95 and the class diagram of C1 to C9, [#360](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/360)).

## Design
The team merged the C8 design in [#367](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/367) and the UC08 changes to C4 in [#362](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/362).

## Implementation
The four patches above merged in [#374](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/374) (C5), [#376](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/376) (C7), [#372](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/372) (C2) and [#377](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/377) (C3).

- **UC02 server (C8 1.0.0):** pull request [#382](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/382) merged into `develop` on 5 December 2026. New module `c8-notifications` with the hourly timer, the reminders 24 hours before each appointment, the report notices and the list of notifications of the patient. It is wired in the client `Main` (decision of Javier).
- **UC02 client (C8 1.0.0):** pull request [#387](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/387) merged into `develop` on 5 December 2026. It adds `IU_Notifications` and the *My notifications* button.
- **UC08 (C4 1.2.0):** pull request [#380](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/380) merged into `develop` on 5 December 2026. It adds own orders and execution schedules, with the button *My Orders & Schedules* and the wiring in `Main`.

The team addressed the review comments on [#380](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/380) and [#382](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/382). After manual testing, [#400](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/400) corrected the width of the order columns.

## Testing

The team released these changes in [v0.10.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.10.0). The final regression run passed all 2,743 tests across the project. [[Test Reports]] gives the results by module. The [[Requirements traceability matrix]] links the tests for each use case.

The test tables were written by Requirements and confirmed by Testing: [UC02 server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/UC02-server-test-design.md) (60 cases, TC02S), the UC02 client table (16 cases, TC02C) and the UC08 table. The JUnit tests are written from the tables before the code (rule 17) and the build with the maintenance report has 0 new findings.

← [[It8 C6 Portal and C3 Patients]] · [[All iterations|Iterations]] · [[It10 C9 Statistics]] →
