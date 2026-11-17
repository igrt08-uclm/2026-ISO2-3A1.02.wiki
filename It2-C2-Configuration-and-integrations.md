# Iteration 2 · C2 Configuration and integrations

← [[It1 C1 Access and security]] · [[Iterations|All iterations]] · [[It3 C3 Patients]] →

| | |
|---|---|
| **Phase** | Elaboration |
| **Component** | C2 Configuration and integrations: `server-c2-configuration` and `client-c2-configuration` |
| **Use cases** | UC17 Configure system parameters and exam catalogue (FR17) · UC20 Configure integrations with other hospital systems (FR20) |
| **Versions** | UC17 → C2 1.0.0, UC20 → 1.1.0; patches: server 1.1.1 ([#125](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/125)), client 1.1.2 ([#139](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/139)) |
| **Dates** | 15/11/2026 · Milestone 2 |
| **Release** | [v0.2.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.2.0) ([#141](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/141)) |
| **Effort** | Estimate with AI 20.5 h · real 24.41 h ([[Planification]]) |
| **Component issue** | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

## Requirements
The system administrator configures the system parameters and the exam catalogue, and the integrations with the
other hospital systems (electronic health record, admissions, RIS/PACS), which are simulated (D-016).

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-2.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-2.jpg" alt="Use case diagram of C2" width="750"/></a>

<sub>Click the image to open it at full size.</sub>

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC17 Configure system parameters and exam catalogue | [#38](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/38) | [#39](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/39) | [#40](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/40) |
| UC20 Configure integrations with other hospital systems | [#41](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/41) | [#42](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/42) | [#43](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/43) |

## Analysis
The decisions of the analysis of C2 and C3 are in [AN-C2-C3-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C2-C3-DECISIONS.md).

**UC17 Configure system parameters and exam catalogue**

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc17-system-parameters.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc17-system-parameters.jpg" alt="Communication diagram of UC17" width="800"/></a>

<sub>Click the image to open it at full size.</sub>

**UC20 Configure integrations with other hospital systems**

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc20-integrations.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc20-integrations.jpg" alt="Communication diagram of UC20" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

## Design
Drawn in [#102](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/102), updated with the implemented contracts in [#127](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/127) and aligned with the code in [#145](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/145). What the
diagrams leave out on purpose is in the [design README](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/README.md).

**Client**

<a href="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C2-client-design.png"><img src="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C2-client-design.png" alt="Client design class diagram of C2" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

**Server**

<a href="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C2-server-design.png"><img src="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C2-server-design.png" alt="Server design class diagram of C2" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

## Implementation
| Use case | Plans | Server | Client |
|---|---|---|---|
| UC17 System parameters and exam catalogue | [UC17-server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC17-server.md), [UC17-client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC17-client.md) | [#110](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/110) | [#111](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/111) |
| UC20 Integrations | [UC20-server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC20-server.md), [UC20-client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC20-client.md) | [#118](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/118) | [#119](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/119) |
| Patch 1.1.1 (server) | [C2-patch-1.1.1](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C2-patch-1.1.1.md) | [#125](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/125) | — |
| Patch 1.1.2 (client) | [C2-patch-1.1.2](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/C2-patch-1.1.2.md) | — | [#139](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/139) |

## Testing
The findings of the tests of UC17 and UC20 were written in [#122](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/122) and fixed in the two patches and in [#126](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/126):
see [defects-C1-C3.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/defects-C1-C3.md).

## Decisions and meetings
- **Decisions of the iteration:** [D-032](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) to [D-036](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) and [D-038](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md), among them one Maven submodule per component
  (D-032), the coverage threshold of 80 % of lines and 70 % of branches (D-033) and the patches of C1 (D-036).
- **Meetings:** [[Meeting 7]] (11/11) and [[Meeting 8]] (15/11).

← [[It1 C1 Access and security]] · [[Iterations|All iterations]] · [[It3 C3 Patients]] →
