# Iteration 2 · C2 Configuration and integrations

← [[It1 C1 Access and security]] · [[All iterations|Iterations]] · [[It3 C3 Patients]] →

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

## Classes
The name of each class opens its page of the [Javadoc](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/) (D-034), published on GitHub Pages from `develop` ([#149](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/149)); the classes that are not public are not in it. The description is the first line of that Javadoc.

| Module | Package | Class | What it does (first line of its Javadoc) | Source |
|---|---|---|---|:---:|
| `client/c2-configuration` | presentation | [IU_ConfigureParameters](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/configuration/presentation/IU_ConfigureParameters.html) | Screen of UC17: the administrator lists, creates, changes and deactivates the parameters of the system, with one tab per group | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c2-configuration/src/main/java/es/uclm/esi/iso2/client/configuration/presentation/IU_ConfigureParameters.java) |
| `client/c2-configuration` | presentation | [IU_ManageIntegrations](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/client/configuration/presentation/IU_ManageIntegrations.html) | Screen of UC20: the administrator sees the four integrations with the external hospital systems (SSO, electronic health record, admissions and RIS/PACS), with their mode, whether they are enabled and their status, and edits the one that is selected in the form below the table | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c2-configuration/src/main/java/es/uclm/esi/iso2/client/configuration/presentation/IU_ManageIntegrations.java) |
| `client/c2-configuration` | presentation | ParameterGroupPanel | One tab of the configuration screen for a group whose entries have only an id, a name and a description: the protocols, the appointment policies and the priorities (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c2-configuration/src/main/java/es/uclm/esi/iso2/client/configuration/presentation/ParameterGroupPanel.java) |
| `client/c2-configuration` | presentation | SchedulePanel | The tab of the schedules of the configuration screen (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c2-configuration/src/main/java/es/uclm/esi/iso2/client/configuration/presentation/SchedulePanel.java) |
| `client/c2-configuration` | presentation | TestTypePanel | The tab of the test types (the examination catalogue) of the configuration screen (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/client/c2-configuration/src/main/java/es/uclm/esi/iso2/client/configuration/presentation/TestTypePanel.java) |
| `common` | contracts | [IIntegrationManagementService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/contracts/IIntegrationManagementService.html) | Manages the integrations with the external hospital systems (UC20): SSO, electronic health record, admissions and RIS/PACS. Every operation needs the permission `CONFIGURE_INTEGRATIONS` of the requester, and every change of a configuration is registered in the audit log | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/contracts/IIntegrationManagementService.java) |
| `common` | contracts | [ISystemParameterService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/contracts/ISystemParameterService.html) | Manages the examination catalogue and the other parameters of the system (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/contracts/ISystemParameterService.java) |
| `common` | domain | [AppointmentPolicy](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/AppointmentPolicy.html) | A rule applied to the appointments, for example the notice needed to cancel one (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/AppointmentPolicy.java) |
| `common` | domain | [ConnectionTestResult](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/ConnectionTestResult.html) | The result of a connection test with an external hospital system (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/ConnectionTestResult.java) |
| `common` | domain | [HospitalSystemType](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/HospitalSystemType.html) | The external hospital systems whose integration is configured in UC20, in the order in which they are listed | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/HospitalSystemType.java) |
| `common` | domain | [IntegrationConfiguration](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/IntegrationConfiguration.html) | The configuration of the integration with one external hospital system (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/IntegrationConfiguration.java) |
| `common` | domain | [IntegrationMode](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/IntegrationMode.html) | How an integration works: against a simulator (the default) or against the real external system (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/IntegrationMode.java) |
| `common` | domain | [IntegrationStatus](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/IntegrationStatus.html) | The state of an integration, which the server sets from the configuration (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/IntegrationStatus.java) |
| `common` | domain | [Priority](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/Priority.html) | A tier used by the orders and the waitlist: urgent, preferential or routine (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/Priority.java) |
| `common` | domain | [Protocol](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/Protocol.html) | How an examination is performed (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/Protocol.java) |
| `common` | domain | [Schedule](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/Schedule.html) | When a room or resource is available (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/Schedule.java) |
| `common` | domain | [TestType](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/configuration/domain/TestType.html) | A type of examination of the catalogue (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/configuration/domain/TestType.java) |
| `common` | shared | [ValidationException](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/common/shared/ValidationException.html) | The data of a request is not valid: it carries every error found, so that all of them are shown together | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/common/src/main/java/es/uclm/esi/iso2/common/shared/ValidationException.java) |
| `server/c2-configuration` | integration | [AdmissionsGatewaySimulator](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/integration/AdmissionsGatewaySimulator.html) | Simulates the admissions system (A5): there is no real system, so it always answers | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/integration/AdmissionsGatewaySimulator.java) |
| `server/c2-configuration` | integration | [EhrGatewaySimulator](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/integration/EhrGatewaySimulator.html) | Simulates the electronic health record (A5): there is no real system, so it always answers | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/integration/EhrGatewaySimulator.java) |
| `server/c2-configuration` | integration | [IAdmissionsGateway](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/integration/IAdmissionsGateway.html) | Gateway to the admissions system (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/integration/IAdmissionsGateway.java) |
| `server/c2-configuration` | integration | [IEhrGateway](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/integration/IEhrGateway.html) | Gateway to the electronic health record (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/integration/IEhrGateway.java) |
| `server/c2-configuration` | integration | [IRisPacsGateway](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/integration/IRisPacsGateway.html) | Gateway to the radiology information system and the image archive, RIS/PACS (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/integration/IRisPacsGateway.java) |
| `server/c2-configuration` | integration | [RisPacsGatewaySimulator](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/integration/RisPacsGatewaySimulator.html) | Simulates the RIS/PACS (A5): there is no real system, so it always answers | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/integration/RisPacsGatewaySimulator.java) |
| `server/c2-configuration` | persistence | [IConfigurationRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/persistence/IConfigurationRepository.html) | Keeps the entries of one kind of the configuration (test types, protocols, schedules, policies or priorities) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/persistence/IConfigurationRepository.java) |
| `server/c2-configuration` | persistence | [InMemoryConfigurationRepository](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/persistence/InMemoryConfigurationRepository.html) | Keeps the entries of one kind in memory (D-030), so they are lost when the program closes | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/persistence/InMemoryConfigurationRepository.java) |
| `server/c2-configuration` | service | ConfigurationSeedData | The data loaded when the system starts with no data (D-003) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/service/ConfigurationSeedData.java) |
| `server/c2-configuration` | service | [IntegrationManagementService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/service/IntegrationManagementService.html) | Manages the integrations with the external hospital systems (UC20) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/service/IntegrationManagementService.java) |
| `server/c2-configuration` | service | [SystemParameterService](https://igrt08-uclm.github.io/2026-ISO2-3A1.02/es/uclm/esi/iso2/server/configuration/service/SystemParameterService.html) | Manages the examination catalogue and the other parameters of the system (UC17) | [code](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/server/c2-configuration/src/main/java/es/uclm/esi/iso2/server/configuration/service/SystemParameterService.java) |

## Testing
Measured with `mvn verify` on the tag **`v0.2.0`** (BUILD SUCCESS, all the coverage checks met).

| Module | Tests | Lines | Branches |
|---|---:|---:|---:|
| `server-c2-configuration` 1.1.1 | 154 | 100 % (260/260) | 96.6 % (172/178) |
| `client-c2-configuration` 1.1.2 | 124 | 98.6 % (922/935) | 93.8 % (378/403) |
| `common` 1.4.0 | 47 | 98.8 % (170/172) | 100 % (14/14) |
| `server-c1-access` 1.2.2 | 154 | 100 % (210/210) | 99.0 % (97/98) |
| `client-c1-access` 1.2.2 | 85 | 88.5 % (469/530) | 82.6 % (71/86) |
| **Total** | **564** | | |

C2 adds **278 tests** (154 in the server, 124 in the client). The findings of the tests of UC17 and UC20 were written in
[#122](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/122) and fixed in the two patches and in [#126](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/126): see [defects-C1-C3.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/defects-C1-C3.md).

## Quality gates
| Gate | Result |
|---|:---:|
| CI build green on the release ([#141](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/141)) | ✅ |
| Coverage ≥ 80 % of lines and 70 % of branches in every module (D-033) | ✅ |
| Every pull request approved by a member who is not its author (D-001); the release by the coordinator (D-038) | ✅ |
| Javadoc in every class (D-034) | ✅ |
| Findings of Testing fixed or decided ([#122](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/122)) | ✅ |
| Design diagrams aligned with the code ([#127](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/127), [#145](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/145)) | ✅ |

## Decisions and meetings
- **Decisions of the iteration:** [D-032](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) to [D-036](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) and [D-038](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md), among them one Maven submodule per component
  (D-032), the coverage threshold of 80 % of lines and 70 % of branches (D-033) and the patches of C1 (D-036).
- **Meetings:** [[Meeting 7]] (11/11) and [[Meeting 8]] (15/11).

← [[It1 C1 Access and security]] · [[All iterations|Iterations]] · [[It3 C3 Patients]] →
