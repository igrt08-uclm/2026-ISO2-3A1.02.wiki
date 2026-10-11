# Functional requirements - Radiodiagnostics and Medical Imaging Management System (SESCAM)

Draft for the team meeting. **23 requirements**: 21 extracted from the project specification, 2 added (RF22, RF23).

## Patients

| RF | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| RF01 | View and manage own scheduled appointments: confirm, request rescheduling, cancel | Patient | Patients, bullet 1 | Split candidate (4): view, confirm, request rescheduling, cancel. The patient only requests a reschedule; the actual rebooking is done by admissions staff (RF13). | 2 |
| RF02 | Receive automatic notifications and reminders about appointments, preparation instructions and report availability | Patient (receives) | Patients, bullet 2 | No person triggers this. Reminders are started by time; "report available" is started by an event (a report being finished). Consider a Timer or System actor as the one that starts it. | 3 |
| RF03 | Consult the history of own completed diagnostic procedures | Patient | Patients, bullet 3 | Assumption needed: does the history include the report and images, or only the list of procedures? RF02 implies patients can see reports. My opinion: the history includes the report and images. | 3 |
| RF04 | Submit incident reports and satisfaction surveys | Patient | Patients, bullet 4 | Split candidate (2): two different purposes and different data. | 2 |
| RF05 | Consult clinical guidelines and scheduling information for follow-up examinations and periodic check-ups | Patient | Patients, bullet 5 | Linked to the physician's periodic follow-up orders (RF07), which generate these future examinations. | 3 |

## Physicians

| RF | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| RF06 | Order a diagnostic procedure, specifying clinical indication, justification and priority (urgent, preferential, routine) | Physician | Physicians, bullet 1 | Kept as one: the three details are fields of the same order. | 3 |
| RF07 | Order periodic follow-up procedures with a defined recurrence interval; the system generates the future scheduling needs automatically | Physician | Physicians, bullet 2 | The physician only orders. Booking the actual appointments is done by admissions staff (RF13). Part of this is automatic: who starts the generation of future needs? | 3 |
| RF08 | Track the fulfillment status of own orders and consult the available execution schedules | Physician | Physicians, bullet 3 | Split candidate (2): tracking orders and viewing schedules are two different views. Read-only; managing the schedule belongs to admissions staff (RF13, RF14). | 3 |
| RF09 | Write, edit and review diagnostic reports, together with the associated medical images, for assigned patients | Physician | Physicians, bullet 4 | Restriction: only for their assigned patients. Assumption needed: does "review" mean re-reading their own report or validating a colleague's? My opinion: another doctor reviews it (second medical opinion). | 3 |
| RF10 | Record procedure execution details and document clinical or operational incidents | Physician | Physicians, bullet 5 | Split candidate (2): recording a normal execution and documenting an incident are different situations. If RF23 is approved: the safety questionnaire and consent must be completed before execution. | 3 |
| RF11 | Consult operational metrics about own orders: waiting times, resource utilization, follow-up adherence | Physician | Physicians, bullet 6 | Read-only statistics, limited to their own orders. Compare with admissions reports (RF16) and global statistics (RF21). | 4 |

## Administrative / Admissions staff

| RF | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| RF12 | Manage patient demographic data: register, modify and discharge patients | Admissions staff | Admissions, bullet 1 | Split candidate (3): register, modify, discharge. Alternative: keep as one "Manage patients" requirement, which costs one iteration instead of three. Assumption needed: "discharge" means deactivating the patient's record, not a hospital discharge. After everything is proved to be alright, programmed schedules can be canceled because there is no need for more visits. | 2 |
| RF13 | Manage the appointment schedule: allocate slots, reschedule and cancel appointments, making the final booking for procedures ordered by physicians | Admissions staff | Admissions, bullet 2 | Split candidate (3): book, reschedule, cancel. Other side of the patient's reschedule/cancel requests (RF01) and physician's orders (RF06, RF07). | 2 |
| RF14 | Prepare the daily schedule and manage the worklists used by medical staff | Admissions staff | Admissions, bullet 3 | Split candidate (2): daily schedule, worklists. A worklist is the list of procedures to perform that day, per physician or room. Other side of physician consulting execution schedules (RF08). | 3 |
| RF15 | Manage patient waitlists, triage priority tiers and calendar openings | Admissions staff | Admissions, bullet 4 | Flow: patients on the waitlist are ordered by priority tier and placed into openings as slots become free, for example after a cancellation. | 2 |
| RF16 | Generate operational reports on schedule occupancy rates, patient waiting times and appointment cancellations | Admissions staff | Admissions, bullet 5 | Covers the whole service. Compare with physician's metrics on their own orders (RF11). | 4 |

## System administrators

| RF | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| RF17 | Configure system parameters: test types, protocols, schedules, appointment policies and priorities | System administrator | Administrators, bullet 1 | Split candidate: "test types" is the examination catalogue described in its own section (modality, room, duration, preparation, contrast and consent, safety, priority, follow-up eligibility). It may deserve its own requirement. | 1 |
| RF18 | Manage roles and permissions | System administrator | Administrators, bullet 2 | Assign roles to users and grant or revoke permissions. | 1 |
| RF19 | Audit system activity and access to clinical data | System administrator | Administrators, bullet 3 | Read-only review of who did what and who accessed which patient's data. Implies the system records every access automatically. | 1 |
| RF20 | Configure and manage integration with other hospital systems: SSO, electronic health record, admissions, RIS/PACS | System administrator | Administrators, bullet 4 | The administrator sets up the connections, but the external systems are actors too. The kickoff slides say these can be simulated behind interfaces. | 1 |
| RF21 | Generate global statistics and usage reports | System administrator | Administrators, bullet 5 | Whole-system scope. Compare with physician's own metrics (RF11) and admissions operational reports (RF16). | 4 |

## All users (shared)

| RF | Description | Actor | Source | Notes | Priority |
|---|---|---|---|---|---|
| RF22 | Log in to the system through the corporate Single Sign-On | All users | Added by team | Needed to identify the user and apply role permissions. Involves the external SSO system. In the diagram: a general "User" actor that the four roles inherit from. | 1 |
| RF23 | *(Not specified in provided table excerpt)* |  | Added by team (mentioned) | RF23 is referenced in the intro and in RF10 notes, but its row is not included in the provided source content. |  |