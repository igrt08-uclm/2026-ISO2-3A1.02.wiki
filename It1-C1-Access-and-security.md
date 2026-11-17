# Iteration 1 · C1 Access and security

[[Iterations|All iterations]] · [[It2 C2 Configuration and integrations]] →

| | |
|---|---|
| **Phase** | Elaboration |
| **Component** | C1 Access and security: `server-c1-access` and `client-c1-access` (D-032) |
| **Use cases** | UC22 Log in (FR22) · UC18 Manage roles and permissions (FR18) · UC19 Audit system activity and access to clinical data (FR19) |
| **Versions** | C1 1.0.0 → 1.2.0 in the release; later patches: server 1.2.2, client 1.2.3 (D-036) |
| **Dates** | Planned 28/10/2026 · ended **07/11/2026** (E-10) · Milestone 1 |
| **Release** | [v0.1.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.1.0) ([#86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) |
| **Effort** | Estimate with AI 22 h · real 54.5 h ([[Planification]]) |
| **Component issue** | [#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8) |

| Requirements | Analysis | Design | Implementation | Testing |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

## Requirements
The system administrator manages the roles and permissions and consults the audit log; every user logs in
through the authenticator system (SSO), and *Recover password* extends *Log in*.

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-1.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-1.jpg" alt="Use case diagram of C1" width="800"/></a>

<sub>Click the image to open it at full size.</sub>

| Use case | Issue | Client | Server |
|---|---|---|---|
| UC22 Log in | [#9](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/9) | [#12](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/12) | [#13](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/13) |
| UC18 Manage roles and permissions | [#10](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/10) | [#16](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/16) | [#17](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/17) |
| UC19 Audit system activity and access to clinical data | [#11](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/11) | [#14](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/14) | [#15](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/15) |

## Analysis
The decisions of the analysis of this iteration are in [AN-IT1-DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-IT1-DECISIONS.md).

**UC22 Log in**

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc22-log-in.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc22-log-in.jpg" alt="Communication diagram of UC22" width="700"/></a>

<sub>Click the image to open it at full size.</sub>

**UC18 Manage roles and permissions**

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc18-roles-and-permissions.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc18-roles-and-permissions.jpg" alt="Communication diagram of UC18" width="700"/></a>

<sub>Click the image to open it at full size.</sub>

**UC19 Audit system activity and access to clinical data**

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc19-audit.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/an-uc19-audit.jpg" alt="Communication diagram of UC19" width="700"/></a>

<sub>Click the image to open it at full size.</sub>

## Design
Updated with the changes of the implementation in [#98](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/98) and aligned with the code in [#145](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/145).

**Client**

<a href="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C1-client-design.png"><img src="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C1-client-design.png" alt="Client design class diagram of C1" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

**Server**

<a href="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C1-server-design.png"><img src="https://raw.githubusercontent.com/igrt08-uclm/2026-ISO2-3A1.02/develop/doc/design/C1-server-design.png" alt="Server design class diagram of C1" width="900"/></a>

<sub>Click the image to open it at full size.</sub>

## Implementation
| Use case | Plans | Server | Client |
|---|---|---|---|
| UC22 Log in | [UC22-server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC22-server.md), [UC22-client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC22-client.md) | [#75](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/75) | [#76](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/76) |
| UC19 Audit | [UC19-server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC19-server.md), [UC19-client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC19-client.md) | [#82](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/82) | [#83](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/83) |
| UC18 Roles and permissions | [UC18-server](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC18-server.md), [UC18-client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/plans/UC18-client.md) | [#84](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/84) | [#85](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/85) |

After the release, C1 was moved to its own Maven submodules ([#104](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/104), [#105](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/105), D-032) and patched for C2 and
C3 ([#116](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/116), D-036).

## Testing
Tests written with each use case, in its pull request, and coverage checked by JaCoCo since [#90](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/90) (D-033). The
findings of the tests of C1 are in [defects-C1-C3.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/defects-C1-C3.md).

## Decisions and meetings
- **Decisions of the iteration:** [D-018](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) to [D-031](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md), among them records deactivated and never deleted (D-022),
  Spec-Driven Development with the agents (D-025) and one desktop client (D-027).
- **Meetings:** [[Meeting 5]] (28/10) and [[Meeting 6]] (08/11).
- **Errors:** E-10, the delay of the iteration ([[Errors and lessons learned]]).

[[Iterations|All iterations]] · [[It2 C2 Configuration and integrations]] →
