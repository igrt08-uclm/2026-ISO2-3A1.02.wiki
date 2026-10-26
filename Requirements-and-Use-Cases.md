# Functional requirements - Radiodiagnostics and Medical Imaging Management System (SESCAM)

**22 requirements**: 21 extracted from the project specification, 1 added (FR22). Agreed in [[Meeting 1]] (D-002).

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