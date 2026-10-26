# Meeting 1 – 11 October 2026

| | |
|---|---|
| **Date** | Sunday, 11 October 2026 |
| **Time** | 11:05 – 12:36 (1 h 31 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | 0 (Inception) |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Present |
| Rodrigo Muñoz Martín | Analysis | Present |
| Adam Gouram | Testing | Present |
| Javier Villanueva Crespo | Implementation | Absent |

**Conduct of the meeting:**
- The coordinator chaired the meeting and shared the requirements table on screen. The team reviewed it one requirement at a time and everyone took part in setting the priorities.
- The meeting was held in English, with a few short remarks in Spanish.
- Part of the repository work (first PR and ruleset changes) was done live during the meeting.

## 2. Agenda
1. Team organisation and roles
2. Repository set-up (Git Flow)
3. Functional requirements
4. Use case priorities
5. Planning and AI
6. Wiki and issues

## 3. Review of previous decisions
First meeting of the project: there were no previous decisions or action items to review.

## 4. Discussion and decisions

### 4.1 Team organisation
- Team meetings move from Teams to Discord. *(0:00:15)*
- Roles by RADIT discipline, proposed by Ignacio and accepted by everyone (also on the [[Team and roles]] page). *(0:00:15, 0:12:23)*
  - **Requirements:** Ignacio, David
  - **Analysis:** Rodrigo
  - **Design:** Marcos, Denis
  - **Implementation:** Javier
  - **Testing:** Adam
  - Ignacio supports every phase as coordinator.

### 4.2 Repository set-up (Git Flow)
- Ignacio created the `develop` branch, the wiki pages (still empty), the project board and the ruleset protecting `main` and `develop`. *(0:02:58)*
- Marcos opened the first pull request (the *Use case* issue template) during the meeting. *(0:03:40)*
- The PR could not be merged at first because the ruleset had extra rules enabled (require code scanning results, require signed commits, restrict updates). The rules were adjusted and the first PR was merged. *(0:15:07–0:20:44, 0:45:15–0:46:02)*
- **Decision (D-001):** a PR must be approved by someone other than its author. *(0:15:50–0:16:31)*

### 4.3 Functional requirements
- **Decision (D-002):** Denis's table (21 requirements from the specification made on his own before meeting + FR22 Login) is the base. Ignacio's earlier list of 14 was only a draft. *(0:06:11–0:08:28, 0:18:34–0:19:57)*
- Denis also proposed a pre-appointment form where patients describe their problem, to avoid fake appointments. It was not added to the table. *(0:07:28)*
- **Decision (D-004):** the physician can do everything a patient can → modelled as **actor inheritance** in the use case diagram. Patient use cases go before physician use cases. *(0:37:54–0:39:05)*
- **Decision (D-003):** the exam catalogue is not a separate functional requirement, because functional requirements are the bullet points under each user role. It is covered by "test types" in FR17 and will be preloaded in the system as seed data. *(1:19:16–1:21:12)*
- An accidental FR23 row was removed from the table. *(1:27:01–1:28:15)*

### 4.4 Use case priorities (lower number = higher priority)
**Decision (D-005).** Criterion: build the base first, then the functions that depend on it. *(0:23:18–1:11:09)*
- **Priority 1:** FR17 System parameters · FR18 Roles and permissions · FR19 Audit · FR20 Integrations with hospital systems · FR22 Login
- **Priority 2:** FR01 Patient appointments · FR04 Incidents and surveys · FR12 Patients · FR13 Appointment schedule · FR15 Waitlists and triage
- **Priority 3:** FR02 Notifications · FR03 Procedure history · FR05 Follow-up information · FR06 Order procedure · FR07 Periodic follow-ups · FR08 Order tracking · FR09 Diagnostic reports · FR10 Procedure execution · FR14 Daily schedule and worklists
- **Priority 4:** FR11 Physician metrics · FR16 Operational reports · FR21 Global statistics

Reasons discussed:
- Admissions staff allocate the slots (FR13). Patients book a free slot or request a reschedule (FR01), and admissions staff carry it out. *(0:29:05–0:34:25)*
- System administrator use cases go first, because they define how the rest of the system works. *(0:39:33–0:41:48)*
- Notifications (FR02) go to priority 3 because the system can work without them. *(0:49:12)*
- Patient management (FR12) is priority 2: there must be data in the system before admissions staff can manage it. *(0:53:13–0:56:20)*
- Triage (FR15) is priority 2 because it decides which patients go first when a slot opens. *(1:00:42–1:01:45)*
- FR20 is priority 1 because the SSO integration is needed for the login (FR22). *(1:01:45–1:03:45)*
- FR05 and FR07 have the same priority, because FR05 shows the follow-ups that FR07 creates. *(1:07:13–1:09:06)*
- Statistics and reports only read existing data, so they go last. *(0:51:06, 1:00:06)*

### 4.5 Planning and AI
- The planning table (effort, cost, duration) is part of the theory assignment (13 November). Each member will give hour estimates for their discipline. *(1:11:17–1:14:41)*
- **Decision (D-006):** the team uses **GitHub Copilot**. For analysis and design, Copilot drafts the diagrams in PlantUML, they are imported into Visual Paradigm, and the team reviews and approves them: *the agent suggests, we decide*. *(1:14:41)*
- Copilot will be asked to estimate the cost of each use case in tokens/€, to compare it with our own estimates. *(1:12:11–1:13:01)*

### 4.6 Wiki and issues
- The wiki pages exist but are empty. Ignacio will convert the requirements table to Markdown and add it to *Requirements and Use Cases*. *Team and roles* will include photos, like previous years' examples on Campus Virtual. *(1:16:57–1:17:05, 1:21:12)*
- Each use case will become an issue when its iteration starts. *(1:23:14)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Ignacio | Email Ismael with the open questions below | Before Tuesday's class | [#21](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/21) |
| Ignacio | Add the requirements table to the wiki | Before Tuesday's class | [#23](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/23) |
| Whole team | Work on the use cases (no work on them before this session) | Tuesday's class (3 hours) | — |

*(1:28:45)*

## 6. Hours
- **Meeting:** 1 h 31 min × 6 attendees = **9.1 person-hours**.
- **Work since the previous meeting:** not recorded.

## 7. Open questions for Ismael
1. Who prepares the planning table: the coordinator alone or the whole team? *(1:11:17)* → *Answered by Ismael by email: the planning **must be done by the whole team**, and it must answer three questions: how many working hours, how much the project will cost, and when it will be finished.*
2. What does "one issue per decision in the meeting minutes" mean? *(1:23:51–1:26:51)* → *Answered by Ismael by email: every time the meeting **assigns a piece of work to someone**, that assignment must become a GitHub issue. It is a managerial decision. Architectural and design decisions go in the wiki.*
3. Can use cases with the same priority be developed in the same iteration, or must it be strictly 1 use case = 1 iteration? *(0:11:01)* → *Answered in [[Meeting 2]]: Iteration N = priority N (D-007).*

## 8. Errors detected later
- No agenda was prepared before the meeting.
- The tasks agreed were not created as GitHub issues.
- The hours worked by each member were not recorded.

*These errors were pointed out by the professor and are corrected from [[Meeting 3]] onwards.*

**Next session:** Tuesday 13 October, during the class (work session). *(1:28:45)*
