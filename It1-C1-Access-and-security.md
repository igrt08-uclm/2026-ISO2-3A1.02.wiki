# Iteration 1 · C1 Access and security

[[All iterations|Iterations]] · [[It2 C2 Configuration and integrations]] →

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

## Classes
The name of each class opens its page of the [Javadoc](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/) (D-034), published on GitHub Pages from `develop` ([#149](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/149)); the classes that are not public are not in it. The description is the first line of that Javadoc.

| Module | Package | Class | What it does (first line of its Javadoc) | Source |
|---|---|---|---|:---:|
| `client/c1-access` | client | [Main](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/Main.html) | Starts the application: the client calls the server directly, in one program (D-016) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c1-access/src/main/java/es/uclm/esi/iso2/client/Main.java) |
| `client/c1-access` | presentation | [IU_Audit](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/access/presentation/IU_Audit.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c1-access/src/main/java/es/uclm/esi/iso2/client/access/presentation/IU_Audit.java) |
| `client/c1-access` | presentation | [IU_Login](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/access/presentation/IU_Login.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c1-access/src/main/java/es/uclm/esi/iso2/client/access/presentation/IU_Login.java) |
| `client/c1-access` | presentation | [IU_ManageRoles](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/access/presentation/IU_ManageRoles.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c1-access/src/main/java/es/uclm/esi/iso2/client/access/presentation/IU_ManageRoles.java) |
| `client/c1-access` | presentation | [IU_Welcome](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/access/presentation/IU_Welcome.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c1-access/src/main/java/es/uclm/esi/iso2/client/access/presentation/IU_Welcome.java) |
| `common` | contracts | [AccessDeniedException](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/AccessDeniedException.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/AccessDeniedException.java) |
| `common` | contracts | [AuthenticationException](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/AuthenticationException.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/AuthenticationException.java) |
| `common` | contracts | [AuthenticationFailureReason](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/AuthenticationFailureReason.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/AuthenticationFailureReason.java) |
| `common` | contracts | [IAuditRecorder](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/IAuditRecorder.html) | Leaves a trace of an action in the audit log (UC19) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/IAuditRecorder.java) |
| `common` | contracts | [IAuditService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/IAuditService.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/IAuditService.java) |
| `common` | contracts | [IAuthenticationService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/IAuthenticationService.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/IAuthenticationService.java) |
| `common` | contracts | [IAuthenticatorSystem](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/IAuthenticatorSystem.html) | The corporate single sign-on (SSO) that checks the credentials | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/IAuthenticatorSystem.java) |
| `common` | contracts | [IRoleManagementService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/contracts/IRoleManagementService.html) | Consults and changes roles and permissions | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/contracts/IRoleManagementService.java) |
| `common` | domain | [AuditLog](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/domain/AuditLog.html) | One entry of the audit log | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/domain/AuditLog.java) |
| `common` | domain | [Permission](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/domain/Permission.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/domain/Permission.java) |
| `common` | domain | [Role](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/domain/Role.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/domain/Role.java) |
| `common` | domain | [UserAccount](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/access/domain/UserAccount.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/access/domain/UserAccount.java) |
| `server/c1-access` | integration | [AuthenticatorSystemSimulator](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/integration/AuthenticatorSystemSimulator.html) | Simulates the corporate SSO (D-016) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/integration/AuthenticatorSystemSimulator.java) |
| `server/c1-access` | persistence | [IAuditLogRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/IAuditLogRepository.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/IAuditLogRepository.java) |
| `server/c1-access` | persistence | [IPermissionRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/IPermissionRepository.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/IPermissionRepository.java) |
| `server/c1-access` | persistence | [IRoleRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/IRoleRepository.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/IRoleRepository.java) |
| `server/c1-access` | persistence | [IUserAccountRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/IUserAccountRepository.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/IUserAccountRepository.java) |
| `server/c1-access` | persistence | [InMemoryAuditLogRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/InMemoryAuditLogRepository.html) | Keeps the audit log in memory, like the users: the application does not need persistence for now | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/InMemoryAuditLogRepository.java) |
| `server/c1-access` | persistence | [InMemoryPermissionRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/InMemoryPermissionRepository.html) | Keeps the permissions in memory: each use case adds its own (MANAGE_ROLES of UC18, CONFIGURE_SYSTEM of UC17, CONFIGURE_INTEGRATIONS of UC20 and MANAGE_PATIENTS of UC12) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/InMemoryPermissionRepository.java) |
| `server/c1-access` | persistence | [InMemoryRoleRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/InMemoryRoleRepository.html) | Keeps the roles in memory, preloaded with the four roles of the system | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/InMemoryRoleRepository.java) |
| `server/c1-access` | persistence | [InMemoryUserAccountRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/persistence/InMemoryUserAccountRepository.html) | Keeps the accounts in memory, preloaded with the test users agreed in #13 | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/persistence/InMemoryUserAccountRepository.java) |
| `server/c1-access` | service | [AuditService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/service/AuditService.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/service/AuditService.java) |
| `server/c1-access` | service | [AuthenticationService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/service/AuthenticationService.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/service/AuthenticationService.java) |
| `server/c1-access` | service | [RoleManagementService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/access/service/RoleManagementService.html) | *no Javadoc yet* (#150) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c1-access/src/main/java/es/uclm/esi/iso2/server/access/service/RoleManagementService.java) |

⚠️ The classes of C1 were written before D-034 (11/11/2026), so most of them have no Javadoc yet.

## Testing
Measured with `mvn verify` on the tag **`v0.1.0`** (BUILD SUCCESS). JaCoCo was added after this release
([#90](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/90)), so the coverage was measured afterwards by attaching it to the same tag, without changing it.

| Module | Tests | Lines | Branches |
|---|---:|---:|---:|
| `server` (C1) | 144 | 100 % (204/204) | 99.0 % (97/98) |
| `client` (C1) | 73 | 90.6 % (455/502) | 80.8 % (63/78) |
| `common` | 16 | 92.6 % (50/54) | — (no branches) |
| **Total** | **233** | | |

The CI build of the release ([#86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) and of the tag is green. The findings of Testing on C1 are in
[defects-C1-C3.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/defects-C1-C3.md).

## Quality gates
| Gate | Result |
|---|:---:|
| CI build green on the release ([#86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) | ✅ |
| Coverage ≥ 80 % of lines and 70 % of branches in every module (D-033) | ✅ measured afterwards (the check did not exist yet) |
| Every pull request approved by a member who is not its author (D-001); the release by the coordinator (D-038) | ✅ |
| Javadoc in every class and public method (D-034) | ✅ added after the release, on 21/11, in [#171](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/171) ([#150](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/150)): C1 was written before the rule |
| Design diagrams aligned with the code ([#98](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/98), [#145](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/145)) | ✅ |

## Decisions and meetings
- **Decisions of the iteration:** [D-018](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) to [D-031](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md), among them records deactivated and never deleted (D-022),
  Spec-Driven Development with the agents (D-025) and one desktop client (D-027).
- **Meetings:** [[Meeting 5]] (28/10) and [[Meeting 6]] (08/11).
- **Errors:** E-10, the delay of the iteration ([[Errors and lessons learned]]).

[[All iterations|Iterations]] · [[It2 C2 Configuration and integrations]] →
