# Functional requirements - Radiodiagnostics and Medical Imaging Management System (SESCAM)

**22 requirements**: 21 extracted from the project specification, 1 added (FR22). Agreed in [[Meeting 1]] (D-002).

## Actors

| Actor | Type | Notes |
|---|---|---|
| User | Human | General actor that holds the login; the four roles inherit from it (D-004) |
| Patient | Human | |
| Physician | Human | Inherits from Patient (D-004) |
| Admissions staff | Human | |
| System administrator | Human | |
| Client and Server | System | Each part is an actor in the use case diagram of the other |
| Authenticator System (SSO) | External system | Simulated behind an interface (D-016) |
| Electronic health record, admissions, RIS/PACS | External system | Simulated behind interfaces (D-016) |
| Timer | System | Starts the notifications of FR02 |

## Use case diagrams

They are maintained as modular PlantUML (`.puml`) files in [`doc/use-cases/`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/use-cases) (D-046), and the diagrams of the next components are added in their iterations (D-011). Each use case is split into its client and server parts, joined through the actors *Client* and *Server* (D-015).

### All the use cases

<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-general.png"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-general.png" alt="General use case diagram" width="800"/></a>

<sub>Click an image to open it at full size.</sub>

### By component

| | |
|:---:|:---:|
| <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-1.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-1.jpg" alt="C1" width="420"/></a><br>**[[C1 Access and security\|It1 C1 Access and security]]** | <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-2.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-2.jpg" alt="C2" width="420"/></a><br>**[[C2 Configuration and integrations\|It2 C2 Configuration and integrations]]** |
| <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-3.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-3.jpg" alt="C3" width="420"/></a><br>**[[C3 Patients\|It3 C3 Patients]]** | <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-4.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-4.jpg" alt="C4" width="420"/></a><br>**[[C4 Clinical orders\|It4 C4 Clinical orders]]** |
| <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-5.jpg"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/uc-component-5.jpg" alt="C5" width="420"/></a><br>**[[C5 Appointment planning\|It5 C5 Appointment planning]]** |<a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C6-use-cases.png"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C6-use-cases.png" alt="C6" width="420"/></a><br>**[[C6 Patient portal\|It6 C6 Patient portal]]** |
| <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C7-use-cases.png"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C7-use-cases.png" alt="C7" width="420"/></a><br>**[[C7 Execution and reports\|It7 C7 Execution and reports]]** | <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C8-use-cases.png"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C8-use-cases.png" alt="C8" width="420"/></a><br>**[[It9 C8 Notifications and C4 Orders]]** |
| <a href="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C9-use-cases.png"><img src="https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/C9-use-cases.png" alt="C9" width="420"/></a><br>**[[It10 C9 Statistics]]** | |

## Use case specifications

Each specification is in its issue (description, alternative scenarios and acceptance criteria), with one sub-issue for the client and one for the server (D-015). The issues of the next components are created with their iterations.

| Component | Use case | Issue | Client | Server |
|---|---|---|---|---|
| C1 | UC22 Log in | #9 | #12 | #13 |
| C1 | UC19 Audit system activity | #11 | #14 | #15 |
| C1 | UC18 Manage roles and permissions | #10 | #16 | #17 |
| C2 | UC17 Configure system parameters and exam catalogue | #38 | #39 | #40 |
| C2 | UC20 Configure integrations with other hospital systems | #41 | #42 | #43 |
| C3 | UC12 Manage patient demographic data (register and modify) | #44 | #45 | #46 |
| C3 | UC12 Manage patient demographic data (discharge) | #280 | #281 | #282 |
| C4 | UC06 Order a diagnostic procedure | #66 | #67 | #68 |
| C4 | UC07 Order periodic follow-up procedures | #69 | #70 | #71 |
| C4 | UC08 Track own orders and consult execution schedules | #72 | #73 | #74 |
| C5 | UC13 Manage the appointment schedule | #129 | #130 | #131 |
| C5 | UC15 Manage waitlists, triage priority tiers and calendar openings | #132 | #133 | #134 |
| C5 | UC14 Prepare the daily schedule and manage the worklists | #135 | #136 | #137 |
| C6 | UC01 View and manage own scheduled appointments | #187 | #188 | #189 |
| C6 | UC04 Submit incident reports and satisfaction surveys | #190 | #191 | #192 |
| C7 | UC10 Record procedure execution details and document incidents | #194 | #195 | #196 |
| C7 | UC09 Write, edit and review diagnostic reports | #197 | #198 | #199 |
| C6 | UC03 Consult the history of own completed diagnostic procedures | #274 | #275 | #276 |
| C6 | UC05 Consult clinical guidelines and scheduling information for follow-up examinations | #277 | #278 | #279 |
| C8 | UC02 Receive automatic notifications and reminders about appointments | #284 | #285 | #286 |
| C9 | UC11 Consult operational metrics about own orders | #288 | #289 | #290 |
| C9 | UC16 Generate operational reports on schedule occupancy rates | #291 | #292 | #293 |
| C9 | UC21 Generate global statistics and usage reports | #294 | #295 | #296 |

The analysis and design of Iteration 1 are in the [analysis decisions](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-IT1-DECISIONS.md) and the [approved design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/design).

## Traceability of the requirements

Where each requirement is built. The use case has the number of its requirement. The [[Requirements traceability matrix]] follows each released use case down to its analysis, design, code, tests and release. ✅ Released · 🔄 In progress · ⏳ Planned

| FR | Use case | Actor | Priority | Iteration | Component | |
|---|---|---|:---:|---|---|:---:|
| FR18 | UC18 Manage roles and permissions | System administrator | 1 | [[It1 C1 Access and security]] | C1 Access and security | ✅ |
| FR19 | UC19 Audit system activity and access to clinical data | System administrator | 1 | [[It1 C1 Access and security]] | C1 Access and security | ✅ |
| FR22 | UC22 Log in to the system through the corporate Single Sign-On | All users | 1 | [[It1 C1 Access and security]] | C1 Access and security | ✅ |
| FR17 | UC17 Configure system parameters | System administrator | 1 | [[It2 C2 Configuration and integrations]] | C2 Configuration and integrations | ✅ |
| FR20 | UC20 Configure and manage integration with other hospital systems | System administrator | 1 | [[It2 C2 Configuration and integrations]] | C2 Configuration and integrations | ✅ |
| FR12 | UC12 Manage patient demographic data | Admissions staff | 2 | [[It3 C3 Patients]] (register, modify) · [[It8 C6 Portal and C3 Patients]] (discharge, released in `v0.10.0`) | C3 Patients | ✅ |
| FR06 | UC06 Order a diagnostic procedure | Physician | 2 | [[It4 C4 Clinical orders]] | C4 Clinical orders | ✅ |
| FR07 | UC07 Order periodic follow-up procedures with a defined recurrence interval; the system generates the future scheduling needs automatically | Physician | 2 | [[It4 C4 Clinical orders]] | C4 Clinical orders | ✅ |
| FR13 | UC13 Manage the appointment schedule | Admissions staff | 2 | [[It5 C5 Appointment planning]] | C5 Appointment planning | ✅ |
| FR14 | UC14 Prepare the daily schedule and manage the worklists used by medical staff | Admissions staff | 2 | [[It5 C5 Appointment planning]] | C5 Appointment planning | ✅ |
| FR15 | UC15 Manage patient waitlists | Admissions staff | 2 | [[It5 C5 Appointment planning]] | C5 Appointment planning | ✅ |
| FR01 | UC01 View and manage own scheduled appointments | Patient | 2 | [[It6 C6 Patient portal]] | C6 Patient portal | ✅ |
| FR04 | UC04 Submit incident reports and satisfaction surveys | Patient | 2 | [[It6 C6 Patient portal]] | C6 Patient portal | ✅ |
| FR09 | UC09 Write, edit and review diagnostic reports, together with the associated medical images, for assigned patients | Physician | 3 | [[It7 C7 Execution and reports]] | C7 Execution and reports | ✅ |
| FR10 | UC10 Record procedure execution details and document clinical or operational incidents | Physician | 3 | [[It7 C7 Execution and reports]] | C7 Execution and reports | ✅ |
| FR03 | UC03 Consult the history of own completed diagnostic procedures | Patient | 3 | [[It8 C6 Portal and C3 Patients]] | C6 Patient portal | ✅ |
| FR05 | UC05 Consult clinical guidelines and scheduling information for follow-up examinations and periodic check-ups | Patient | 3 | [[It8 C6 Portal and C3 Patients]] | C6 Patient portal | ✅ |
| FR02 | UC02 Receive automatic notifications and reminders about appointments | Patient (receives) | 3 | [[It9 C8 Notifications and C4 Orders]] | C8 Notifications | ✅ |
| FR08 | UC08 Track the fulfillment status of own orders and consult the available execution schedules | Physician | 3 | [[It9 C8 Notifications and C4 Orders]] | C4 Clinical orders | ✅ |
| FR11 | UC11 Consult operational metrics about own orders | Physician | 4 | [[It10 C9 Statistics]] | C9 Statistics | ✅ |
| FR16 | UC16 Generate operational reports on schedule occupancy rates | Admissions staff | 4 | [[It10 C9 Statistics]] | C9 Statistics | ✅ |
| FR21 | UC21 Generate global statistics and usage reports | System administrator | 4 | [[It10 C9 Statistics]] | C9 Statistics | ✅ |

## Patients

| FR | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| FR01 | View and manage own scheduled appointments: confirm, request rescheduling, cancel | Patient | Patients, bullet 1 | Kept as one use case (D-002): view, confirm, request rescheduling and cancel. The patient only requests a reschedule; the actual rebooking is done by admissions staff (FR13). | 2 |
| FR02 | Receive automatic notifications and reminders about appointments, preparation instructions and report availability | Patient (receives) | Patients, bullet 2 | No person triggers this: reminders are started by time and "report available" by an event (a report being finished). It is started by a Timer actor in the server use case diagram. | 3 |
| FR03 | Consult the history of own completed diagnostic procedures | Patient | Patients, bullet 3 | Assumption: the history includes the reports and the images, since FR02 already tells patients when a report is available. | 3 |
| FR04 | Submit incident reports and satisfaction surveys | Patient | Patients, bullet 4 | Kept as one use case (D-002) with two forms: incident report and satisfaction survey. | 2 |
| FR05 | Consult clinical guidelines and scheduling information for follow-up examinations and periodic check-ups | Patient | Patients, bullet 5 | Linked to the physician's periodic follow-up orders (FR07), which generate these future examinations. | 3 |

## Physicians

| FR | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| FR06 | Order a diagnostic procedure, specifying clinical indication, justification and priority (urgent, preferential, routine) | Physician | Physicians, bullet 1 | Kept as one: the three details are fields of the same order. | 2 |
| FR07 | Order periodic follow-up procedures with a defined recurrence interval; the system generates the future scheduling needs automatically | Physician | Physicians, bullet 2 | The physician only orders. The system generates the future scheduling needs automatically, and admissions staff book the appointments (FR13). | 2 |
| FR08 | Track the fulfillment status of own orders and consult the available execution schedules | Physician | Physicians, bullet 3 | Kept as one use case (D-002): tracking own orders and viewing the execution schedules. Read-only; managing the schedule belongs to admissions staff (FR13, FR14). | 3 |
| FR09 | Write, edit and review diagnostic reports, together with the associated medical images, for assigned patients | Physician | Physicians, bullet 4 | Restriction: only for their assigned patients. Assumption: "review" means that another physician validates the report, as a second opinion. | 3 |
| FR10 | Record procedure execution details and document clinical or operational incidents | Physician | Physicians, bullet 5 | Kept as one use case (D-002): documenting an incident is an alternative flow of recording the execution. The consent and safety requirements of each test come from the examination catalogue (FR17). | 3 |
| FR11 | Consult operational metrics about own orders: waiting times, resource utilization, follow-up adherence | Physician | Physicians, bullet 6 | Read-only statistics, limited to their own orders. Compare with admissions reports (FR16) and global statistics (FR21). | 4 |

## Administrative / Admissions staff

| FR | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| FR12 | Manage patient demographic data: register, modify and discharge patients | Admissions staff | Admissions, bullet 1 | Kept as one use case (D-002): register, modify and discharge. Assumption: discharge deactivates the patient's record and cancels their scheduled appointments, so it is developed once FR13 exists, after C5 (D-013). | 2 |
| FR13 | Manage the appointment schedule: allocate slots, reschedule and cancel appointments, making the final booking for procedures ordered by physicians | Admissions staff | Admissions, bullet 2 | Kept as one use case (D-002): book, reschedule and cancel. Other side of the patient's reschedule and cancel requests (FR01) and the physician's orders (FR06, FR07). | 2 |
| FR14 | Prepare the daily schedule and manage the worklists used by medical staff | Admissions staff | Admissions, bullet 3 | Kept as one use case (D-002): daily schedule and worklists. A worklist is the list of procedures to perform that day, per physician or room. Other side of the physician consulting execution schedules (FR08). | 2 |
| FR15 | Manage patient waitlists, triage priority tiers and calendar openings | Admissions staff | Admissions, bullet 4 | Flow: patients on the waitlist are ordered by priority tier and placed into openings as slots become free, for example after a cancellation. | 2 |
| FR16 | Generate operational reports on schedule occupancy rates, patient waiting times and appointment cancellations | Admissions staff | Admissions, bullet 5 | Covers the whole service. Compare with physician's metrics on their own orders (FR11). | 4 |

## System administrators

| FR | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| FR17 | Configure system parameters: test types, protocols, schedules, appointment policies and priorities | System administrator | Administrators, bullet 1 | Includes the examination catalogue ("test types": modality, room, duration, preparation, contrast and consent, safety, priority, follow-up eligibility), preloaded as seed data. It is not a separate requirement (D-003). | 1 |
| FR18 | Manage roles and permissions | System administrator | Administrators, bullet 2 | Assign roles to users and grant or revoke permissions. | 1 |
| FR19 | Audit system activity and access to clinical data | System administrator | Administrators, bullet 3 | Read-only review of who did what and who accessed which patient's data. Implies the system records every access automatically. | 1 |
| FR20 | Configure and manage integration with other hospital systems: SSO, electronic health record, admissions, RIS/PACS | System administrator | Administrators, bullet 4 | The administrator sets up the connections, but the external systems are actors too. The kickoff slides say these can be simulated behind interfaces. | 1 |
| FR21 | Generate global statistics and usage reports | System administrator | Administrators, bullet 5 | Whole-system scope. Compare with physician's own metrics (FR11) and admissions operational reports (FR16). | 4 |

## All users (shared)

| FR | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| FR22 | Log in to the system through the corporate Single Sign-On | All users | Added by team | Needed to identify the user and apply role permissions. Involves the external SSO system. In the diagram: a general "User" actor that the four roles inherit from. | 1 |

## Non-functional requirements

They come from the three quality attributes that the team chooses (#54), following ISO/IEC 25010. *Approved in [[Meeting 6]] (D-029).*

| NFR | Characteristic | Subcharacteristic | Requirement | Where it is |
|---|---|---|---|---|
| NFR01 | Security | Non-repudiation | Each critical operation records the user, the date and the time, and no operation of the system can change that record. | UC19, and every component that has critical operations |
| NFR02 | Functional suitability | Functional appropriateness | Each user profile reaches only the functions it needs, and any other action gets a controlled error. | UC18, and the role check of each use case |
| NFR03 | Usability | User error protection | Each form validates formats and ranges in the client and the server, with a readable message, and deactivating or cancelling asks for confirmation. | Every form |
