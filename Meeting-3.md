# Meeting 3 – 21 October 2026

| | |
|---|---|
| **Date** | Wednesday, 21 October 2026 |
| **Time** | 11:05 – 12:42 (1 h 37 min) |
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
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- All seven members attended. David posted the agenda on Discord before the meeting.
- Ignacio chaired the meeting and shared the components spreadsheet on screen. The effort estimate was drafted live, in front of the whole team.
- Adam did not follow the discussion about client and server, and Javier explained it again. *(0:22:31–0:23:48)*
- Adam offered to help in other disciplines while testing has not started. Ignacio thanked the offer. *(0:38:19, 0:41:05–0:41:54)*

## 2. Agenda
*(posted on Discord before the meeting)*
1. Review of Meeting 2
2. Functional requirements → use cases (components table)
3. GitHub issues and versions (SemVer)
4. RADIT effort estimation (if there is time)
5. Hours worked and next meeting

## 3. Review of previous decisions and action items (from [[Meeting 2]])
| Action item | Who | Status at this meeting |
|---|---|---|
| Iteration 1 use case diagram and descriptions | Ignacio, David | ⏸ On hold until the planning is finished. The work already done is kept and will be reused. *(1:07:43–1:11:17, 1:27:25–1:28:16)* |
| Analysis of the Iteration 1 use cases | Rodrigo | ⏸ On hold, same reason. |
| Ask Ismael whether iterations must have a fixed length | Ignacio | ✔ Answered by exercise E.01.02 (page 4): they do not need the same length. |

D-007 (iteration N = priority N) is replaced by D-012. D-005 must be checked against the new component order (see 4.6).

## 4. Discussion and decisions

### 4.1 Components and iterations
- Ignacio presented the components spreadsheet. Use cases are grouped into 9 components by topic. Each component gets the highest priority among its use cases, and the development order follows the dependencies between use cases (**D-013**). Since 1 FR = 1 use case, the FR codes are the use case codes. *(0:00:39–0:04:30)*
- **Decision (D-012): one iteration = one component.** Once a component is finished and approved, the team moves on to the next one. This replaces D-007. *(0:04:00, 0:29:20, 0:57:37)*
- Javier suggested that components with more use cases (for example C6, with four) could take two iterations. Ignacio started splitting C6 in the estimate. *(0:58:11–1:05:23)*
- **Phases of the Unified Process (part of D-012):** It0 is Inception. C1 and C2 (priority 1, the base and the adapters) are Elaboration. The other components are Construction. ItN is Transition. *(0:55:10–0:57:00, 1:03:15)*

### 4.2 Client and server
- In Tuesday's class Ismael explained that, for each functional requirement, the client and the server work together, and that there are separate diagrams for the client and the server. *(0:01:32, 0:23:48)*
- Example discussed with the login (FR22): the client shows the screen and sends the credentials, and the server validates them against the external system. *(0:11:45, 0:15:43)*
- **Decision (D-015, with the issue structure in 4.3): client and server are developed in parallel**, a bit of each in every use case, so that each use case can be tested end to end. *(1:23:47–1:24:55)*

### 4.3 Issue structure
- Ignacio had prepared the C1 issue with one sub-issue per use case. David proposed that each use case has two sub-issues, one for the client and one for the server, so that the use case is complete only when both parts work. *(0:08:59–0:22:10)*
- **Decision (D-015), confirmed later by Ismael by email (see section 7):** one parent issue per component → one sub-issue per use case → a client sub-issue and a server sub-issue. If a use case only has a client part or only a server part, only that sub-issue is created. *(0:21:27, 0:26:38–0:27:16)*
- Issues are created one component at a time, after the previous component is approved, so that a correction does not have to be repeated in every component. *(0:11:45, 0:27:58)*

### 4.4 Versions (SemVer)
- **Decision (D-014): versioning rules for each component.** *(0:04:30–0:08:57)*
  - A component starts at **1.0.0** once it offers working functionality (a public API).
  - **PATCH** goes up with each fix during development.
  - **MINOR** goes up when a part that was postponed because of a dependency is completed. For example, C3 v1.0.0 covers registering and modifying patients, and C3 v1.1.0 adds discharge once FR13 exists.
  - The coordinator assigns MAJOR and MINOR in the planning.
- Client and server versions: David presented two options, the same version for both or separate versions with a compatibility table. Since both parts are developed at the same time, the team agreed that **the version belongs to the component and is shared by the client and the server**. This is pending confirmation by Ismael. *(1:18:51–1:23:47)*

### 4.5 Effort estimate
- Javier pointed out that the first estimates are made blind and will be adjusted with the real hours of each component. Marcos added that the estimate should be per component version, not per use case. *(0:30:25–0:33:19)*
- **Decision (D-011): the effort estimate is agreed by the whole team in the meeting.** Each member can ask to change the hours of their discipline, and the estimate is corrected in the next meetings with the real data. *(0:41:54–0:43:22)*
- Ignacio proposed an issue with a table of estimated and real hours per component and RADIT discipline, which each member fills in. The calculations stay in a shared spreadsheet linked from the minutes. *(0:36:37–0:38:06, 0:53:14–0:54:10)*
- A draft of the estimate was made live: iteration, phase, component, hours per RADIT discipline, days and cost. *(0:55:30–1:07:43)*
  - It0 and ItN have no RADIT hours, only their fixed cost (1,000 € and 2,000 €), as in the Kickoff example (page 27). *(0:48:32–0:52:12)*
  - Days = hours ÷ (7 members × 8 h). *(1:01:31–1:02:15)*
  - The hours are only an example to fill in the table and must be reviewed by the team. The hourly rate of each role is not decided yet. *(1:05:56)*
  - Ignacio posted the draft on the *Meetings* channel. *(1:07:43)*

### 4.6 Priorities of the functional requirements
- David pointed out that in the components spreadsheet FR06, FR07 and FR14 (priority 3) are developed before some priority-2 use cases. The reason is correct, because FR13 books the procedures that FR06 and FR07 order. However, the priority table from [[Meeting 1]] (D-005) is no longer consistent and must be checked. *(1:11:26–1:18:47)*

### 4.7 Professor's feedback and minutes
- **Decision (D-010): every task assigned in a meeting becomes a GitHub issue**, as Ismael asked. This was not done in Meetings 1 and 2. *(0:33:51)*
- David presented the new structure of the minutes in the wiki (agenda, review of the previous meeting, hours, conduct and errors detected) and the links to the decisions. Ignacio agreed and asked to keep recording the errors detected, so that the corrections are visible. *(0:33:51–0:36:37)*
- Diagrams remain on hold until the planning is finished, as the professor said. The use case and analysis diagrams already made are kept. *(1:25:26–1:28:16)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Ignacio | Email Ismael: sub-issues for client and server inside each use case, and shared versions for client and server | Before Friday's meeting | [#27](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/27) |
| Ignacio | Create the C1 issue with its use case sub-issues and their client and server sub-issues, including contracts and interfaces | 22 October | [#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8) |
| Ignacio | Share the components spreadsheet and the effort estimate, and link them from the wiki | Before Friday's meeting | Part of [#20](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/20) |
| Ignacio, David | Check the FR priority table (D-005) against the components spreadsheet (FR06, FR07, FR14) | Before Friday's meeting | [#28](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/28) |
| David | Add D-010 to D-015 to DECISIONS.md | Before Friday's meeting | [#29](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/29) |
| Whole team | Review the effort estimate of their discipline | Friday's meeting | — |
| Whole team | Record the real hours worked per RADIT discipline | Ongoing | — |

*Issues created on 24/10/2026 (D-010). The tasks of the whole team are reviewed in [[Meeting 4]].*

## 6. Hours
- **Meeting:** 1 h 37 min × 7 attendees = **11.3 person-hours**.
- **Work since the previous meeting:** not reported in the meeting.

## 7. Open questions for Ismael
1. Can each use case have two sub-issues, one for the client and one for the server, under a parent issue per component? *(1:21:48, 1:30:28)* → *Answered by Ismael by email (21 October): a parent issue per component "could be a good idea". The number of sub-issues should match the complexity of the use case, with at least one issue per system (client and server). He also asked to keep the effort estimate both in the planning table and in each issue, for traceability.*
2. Can the client and the server share the same version number of the component? *(1:21:48)* → *Not included in the email. It is a design decision of the team.*

## 8. Errors detected
- The hours worked by each member since Meeting 2 were not reported.
- The action items of Meeting 2 were not reviewed at the start of the meeting.
- The FR priorities from Meeting 1 are not consistent with the new development order (see 4.6).

**Next meeting:** Friday 23 October, 12:00 (Discord), a short meeting to close the planning once Ismael answers. *It was later moved to Sunday 25 October, 12:00 ([[Meeting 4]]).* The meeting of the following week clashes with an event at the school, so its time will be agreed on WhatsApp. *(1:28:38–1:36:23)*
