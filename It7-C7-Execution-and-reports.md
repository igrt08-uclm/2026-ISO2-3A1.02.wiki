# Iteration 7 · C7 Execution and reports

← [[It6 C6 Patient portal]] · [[All iterations|Iterations]]

| | |
|---|---|
| **Phase** | Construction |
| **Component** | C7 Execution and reports |
| **Use cases** | UC10 Record procedure execution details and document incidents (FR10) · UC09 Write, edit and review diagnostic reports (FR09) |
| **Versions** | Planned: C7 1.0.0 (UC10) → 1.1.0 (UC09) |
| **Dates** | Due 29/11/2026 · Milestone 4 |
| **Release** | v0.7.0 (pending) |
| **Effort** | Estimate with AI 22.1 h ([[Planification]]) |
| **Component issue** | [#193](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/193) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| 🔄 | ⏳ | ⏳ | ⏳ | ⏳ |

## Requirements
The physician records the execution of each procedure of their worklist, with the safety and consent checks and any
incident (UC10), and then writes its diagnostic report with links to the medical images of RIS/PACS (UC09). Another
physician validates the report as a second opinion; a validated report is only completed with addenda.

Use case diagram: `C7-use-cases.puml`, in pull request [#211](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/211) ([files](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/211/files)), not merged yet. Its image is generated in [#146](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/146).

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC10 Record procedure execution details and document incidents | [#194](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/194) | [#195](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/195) | [#196](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/196) |
| UC09 Write, edit and review diagnostic reports | [#197](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/197) | [#198](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/198) | [#199](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/199) |

They are developed in this order, because UC09 needs an executed procedure (UC10). The assumptions of Requirements
are in section 9 of [#193](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/193), and the questions left for Analysis and Design in its section 10.

## Analysis
*Pending.*

## Design
*Pending.*

## Implementation
*Pending.*

## Testing
*Pending.*

## Decisions and meetings
- **Meetings:** [[Meeting 9]] (Sunday 22/11, the requirements of Milestone 4 start in parallel).

← [[It6 C6 Patient portal]] · [[All iterations|Iterations]]
