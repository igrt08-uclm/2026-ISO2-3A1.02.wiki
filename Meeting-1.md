# Meeting 1 – 11 October 2026

**Date:** 11 October 2026, 11:05–12:36 · **Place:** Discord, *Meetings* voice channel (recorded with Craig)
**Iteration:** 0 (Inception) · **Minutes taken by:** David
**Attendees:** Ignacio (coordinator), David, Marcos, Denis, Rodrigo, Adam
**Absent:** Javier

## 1. Team organisation
- Team meetings move from Teams to Discord (D-001).
- Roles by RADIT discipline, proposed by Ignacio and accepted by everyone (D-002):
  - **Requirements:** Ignacio, David
  - **Analysis:** Rodrigo
  - **Design:** Marcos, Denis
  - **Implementation:** Javier
  - **Testing:** Adam
  - Ignacio supports every phase as coordinator.

## 2. Repository set-up (Git Flow)
- Ignacio created the `develop` branch, the wiki pages (still empty), the project board and the ruleset protecting `main` and `develop`.
- Marcos opened the first pull request (the *Use case* issue template) during the meeting.
- The PR could not be merged at first because the ruleset had extra rules enabled (require code scanning results, require signed commits, restrict updates). The rules were adjusted and the first PR was merged.
- Agreed rule: a PR must be approved by someone other than its author (D-003).

## 3. Functional requirements
- Denis's table (21 requirements from the specification made on his own before meeting + RF22 Login) is the base. Ignacio's earlier list of 14 was only a draft (D-004).
- Denis also proposed a pre-appointment form where patients describe their problem, to avoid fake appointments. It was not added to the table.
- The physician can do everything a patient can → modelled as **actor inheritance** in the use case diagram. Patient use cases go before physician use cases (D-006).
- **Exam catalogue:** it is not a separate functional requirement, because functional requirements are the bullet points under each user role. It is covered by "test types" in RF17 and will be preloaded in the system as seed data (D-005).
- An accidental RF23 row was removed from the table.

## 4. Use case priorities (lower number = higher priority)
Criterion: build the base first, then the functions that depend on it (D-007).
- **Priority 1:** RF17 System parameters · RF18 Roles and permissions · RF19 Audit · RF20 Integrations with hospital systems · RF22 Login
- **Priority 2:** RF01 Patient appointments · RF04 Incidents and surveys · RF12 Patients · RF13 Appointment schedule · RF15 Waitlists and triage
- **Priority 3:** RF02 Notifications · RF03 Procedure history · RF05 Follow-up information · RF06 Order procedure · RF07 Periodic follow-ups · RF08 Order tracking · RF09 Diagnostic reports · RF10 Procedure execution · RF14 Daily schedule and worklists
- **Priority 4:** RF11 Physician metrics · RF16 Operational reports · RF21 Global statistics

Reasons discussed:
- Admissions staff allocate the slots (RF13). Patients book a free slot or request a reschedule (RF01), and admissions staff carry it out.
- RF05 and RF07 have the same priority, because RF05 shows the follow-ups that RF07 creates.
- Notifications (RF02) go to priority 3 because the system can work without them.
- Triage (RF15) is priority 2 because it decides which patients go first when a slot opens.
- RF20 is priority 1 because the SSO integration is needed for the login (RF22).
- Statistics and reports only read existing data, so they go last.

## 5. Planning and AI
- The planning table (effort, cost, duration) is part of the theory assignment (13 November). Each member will give hour estimates for their discipline.
- The team uses **GitHub Copilot** (D-008). For analysis and design, Copilot drafts the diagrams in PlantUML, they are imported into Visual Paradigm, and the team reviews and approves them: *the agent suggests, we decide*.
- Copilot will be asked to estimate the cost of each use case in tokens/€, to compare it with our own estimates.

## 6. Wiki and issues
- The wiki pages exist but are empty. Ignacio will convert the requirements table to Markdown and add it to *Requirements and Use Cases*. *Team and roles* will include photos, like previous years' examples on Campus Virtual.
- Each use case will become an issue when its iteration starts.

## Action items
| Who | What | When |
|---|---|---|
| Ignacio | Email Ismael with the open questions below | Before Tuesday's class |
| Ignacio | Add the requirements table to the wiki | Before Tuesday's class |
| Whole team | Work on the use cases (no work on them before this session) | Tuesday's class (3 hours) |

## Open questions for Ismael
1. Who prepares the planning table: the coordinator alone or the whole team? → *Answered in [[Meeting 2]]: it is the coordinator's decision.*
2. What does "one issue per decision in the meeting minutes" mean?
3. Can use cases with the same priority be developed in the same iteration, or must it be strictly 1 use case = 1 iteration? → *Answered in [[Meeting 2]]: Iteration N = priority N (D-009).*

**Next session:** Tuesday 13 October, during the class (work session).
