# Iteration 7 · C7 Execution and reports

← [[It6 C6 Patient portal]] · [[All iterations|Iterations]] · [[It8 C6 Portal and C3 Patients]] →

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C7 Execution and reports |
| **Use cases** | UC10 Record procedure execution details and document incidents (FR10) · UC09 Write, edit and review diagnostic reports (FR09) |
| **Versions** | C7 1.1.0 (server) / 1.1.1 (client), from 1.0.0 (UC10), 1.1.0 (UC09) and the #265 client patch |
| **Dates** | Due 29/11/2026 · Milestone 4 |
| **Release** | [v0.7.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.7.0) (30/11/2026); issue [#193](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/193) closed |
| **Effort** | Estimate with AI 22.1 h · real 18.3 h so far ([[Planification]]) |
| **Component issue** | [#193](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/193) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

## Requirements
The physician records the execution of each procedure of their worklist, with the safety and consent checks and any
incident (UC10), and then writes its diagnostic report with links to the medical images of RIS/PACS (UC09). Another
physician validates the report as a second opinion; a validated report is only completed with addenda.

The C7 use-case diagram was merged in [#211](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/211). The [PlantUML source](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/use-cases/C7-use-cases.puml) is available on `develop`, with a rendered PNG below.

![C7 use-case diagram](C7-use-cases.png)

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC10 Record procedure execution details and document incidents | [#194](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/194) | [#195](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/195) | [#196](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/196) |
| UC09 Write, edit and review diagnostic reports | [#197](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/197) | [#198](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/198) | [#199](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/199) |

They are developed in this order, because UC09 needs an executed procedure (UC10). The assumptions of Requirements
are in section 9 of [#193](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/193), and the questions left for Analysis and Design in its section 10.

## Analysis

Analysis of UC10 and UC09 was merged in [#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218). See [AN-C7-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/analysis/AN-C7-DECISIONS.md) for the analysis decisions and their background.

## Design
Design of UC10 and UC09 was merged in [#225](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/225). See the [design plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C7-design.md), [component context](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C7-context.md), [client diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C7-client-design.puml) and [server diagram](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C7-server-design.puml). The design plan lists the cross-component code patches needed for implementation.

## Implementation
UC10 was merged on 29/11: server ([#196](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/196)) in [#255](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/255) and client ([#195](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/195)) in [#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256). UC09: server ([#199](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/199)) merged on 29/11 in [#266](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/266), and client ([#198](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/198)) merged on 30/11 in [#273](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/273). The patch C7 1.1.1 of the UC10 client ([#265](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/265)) is merged in [#306](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/306): the tests are in 7390fd8 and the code in d574650. `v0.6.0` published C7 server 1.1.0 / client 1.0.0; `v0.7.0` published C7 server 1.1.0 / client 1.1.1 and was tagged on 30/11 ([PR #311](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/311)).

Patches of finished components (D-036), all merged on 29/11: C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)), C2 1.1.3 ([#254](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/254)), C3 1.0.2 ([#250](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/250)) and C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)).


## Testing
UC10: tests merged in [#255](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/255) and [#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256), completed in [#268](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/268); the manual check of the client passed (comment in [#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256)). UC09: tests of the server merged in [#266](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/266) and completed in [#268](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/268), and tests of the client merged in [#273](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/273), whose manual check passed (comment of Testing). With `v0.7.0`, `server-c7-reports` has 138 tests (98.6 % of lines, 98.7 % of branches) and `client-c7-reports` 88 tests (99.6 % of lines, 95.2 % of branches). They include the cases TC7P-01 to 14 of the patch 1.1.1 ([test design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/test-cases/C7-patch-1.1.1-test-design.md)), merged in [#306](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/306), whose manual check passed (comment of Testing).


## Decisions and meetings
- **Meetings:** [[Meeting 9]] (Sunday 22/11, the requirements of Milestone 4 start in parallel) · [[Meeting 10]] (Sunday 29/11, state of Milestone 4 and manual test of UC10).

← [[It6 C6 Patient portal]] · [[All iterations|Iterations]] · [[It8 C6 Portal and C3 Patients]] →
