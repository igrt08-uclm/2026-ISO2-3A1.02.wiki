# Meeting 9 – 22 November 2026

| | |
|---|---|
| **Date** | Sunday, 22 November 2026 |
| **Time** | 12:16 – 12:42 (26 min) |
| **Place** | Discord, *Meetings* voice channel (recorded with Craig) |
| **Chair** | Ignacio Romero Torres (coordinator) |
| **Minutes taken by** | David Calzado Olmo |
| **Iteration** | Milestone 3 (C4, C5), past its due date, and start of the next milestone in parallel · pages: [[It4 C4 Clinical orders]], [[It5 C5 Appointment planning]] |

*Times in brackets (h:mm:ss) point to the moment in the meeting recording where each topic was discussed.*

## 1. Attendance and conduct
| Member | Role | Attendance |
|---|---|---|
| Ignacio Romero Torres | Coordinator · Requirements | Present |
| David Calzado Olmo | Requirements · Minutes | Present |
| Marcos Loro Carrasco | Design | Present |
| Denis-Alexandru Ionescu Telibasa | Design | Joined late (0:15:18) |
| Rodrigo Muñoz Martín | Analysis | Absent |
| Adam Gouram El Bouhali | Testing | Present |
| Javier Villanueva Crespo | Implementation | Present |

**Conduct of the meeting:**
- The agenda was published on this page before the meeting. Ignacio shared his screen with it.
- The meeting was held mostly in Spanish, with some parts in English. The agenda was finished at 0:23:45, and the rest of the meeting was conversation.

## 2. Agenda
1. C4: who asked for a clinical order (proposed by Rodrigo)
2. Permissions for C4 and C5 (proposed by Javier)
3. Milestone 3
4. Rules after the class of 17/11 (D-041 to D-045)
5. T2, testing part
6. Test reports (lab session S.04.02)
7. Patch of C1 (audit)
8. PlantUML instead of Visual Paradigm
9. Any other business and next meeting

## 3. Review of previous action items (from [[Meeting 8]])
*Not discussed in the meeting; status taken from GitHub.*

| Action item | Who | Status at this meeting |
|---|---|---|
| Patch of C1 1.2.2, in its own pull request | Javier | ✔ Merged ([#116](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/116)) |
| Implementation of UC20 and UC12 | Javier | ✔ Done ([#43](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/43), [#42](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/42), [#46](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/46), [#45](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/45) closed on 15 November) |
| Update the diagrams of C2 and C3 | Marcos, Denis | ✔ Done ([#114](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/114)) |
| Tests of UC20 and UC12 | Adam | ✔ C2 and C3 closed ([#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33), [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47)) |
| Review and approve D-036 | Ignacio | ✔ Merged ([#113](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/113)) |
| Create the issues of C5 | Ignacio | ✔ Done ([#129](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/129) to [#138](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/138)) |
| Start C4 and C5 | Whole team | ⏳ Requirements, analysis and design done; implementation, tests and release not started (see 4.3) |
| Send the hours of Iterations 2 and 3, split between server and client | Whole team | ✔ Done ([#115](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/115)) |

## 4. Discussion and decisions

### 4.1 C4: who asked for a clinical order
- Rodrigo, who proposed it, was not at the meeting. David said that the proposal was Rodrigo's and that he thought the team could simply accept it. Javier said that Rodrigo has to fix it. *(0:00:07–0:00:26)*
- **Agreed:** the proposal is approved. [AN-C4 D31](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/AN-C4-DECISIONS.md) goes to *Agreed* and Rodrigo changes the analysis diagram ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178)). *(0:01:38)*

### 4.2 Permissions for C4 and C5
- Javier did a patch of C1 yesterday ([#172](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/172), pull request [#176](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/176)), and still has to do the other patch of C1 that Ignacio had created ([#173](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/173)). He also needs two patches, of C2 and C3, because without reading them he cannot do C4 and C5. There were two options: a new permission, or relaxing the reads of the permissions of C2 and C3. David had told him that relaxing the reads was better than a new role. Since C2 and C3 are not his components, he asked the team first. *(0:06:43–0:08:19)*
- Ignacio agreed with the patches and with relaxing the reads. David said to choose the option that needs the fewest changes. *(0:10:25–0:10:53)*
- **Agreed:** the reads of C2 and C3 are relaxed with a patch of C2 ([#174](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/174)) and a patch of C3 ([#175](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/175)), and the patch of C1 1.2.4 is done ([#173](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/173)). *(0:10:48–0:11:11)*
- **Version:** Javier said that `Components.md` in the agents' folder says 1.4.0-SNAPSHOT, but the POM says 1.5.0-SNAPSHOT. Ignacio explained that he changed it to 1.5.0 because the content changed, and keeping the same number with a different content breaks traceability; a change in the component has to be seen in semantic versioning. **Agreed:** the version is 1.5.0. *(0:07:02–0:10:25)*

### 4.3 Milestone 3
- Javier asked whether to extend the due date of the milestone or mark it as delayed. **Agreed:** the due date stays as it is, so that it can be seen that the team is late. *(0:02:59–0:03:56)*
- Marcos asked whether the team can start the next milestone while this one is finished, since Javier would not work on the next one until this one is done. Ignacio said yes: requirements and analysis are independent of the implementation, so they can be done in parallel; maybe for next Sunday, and if not, the date can be moved a little. *(0:04:11–0:05:05)*
- David said that the next milestone is C6 and C7, with four use cases, two each. *(0:04:03)*
- **Agreed:** the team starts with the requirements of the next milestone. Ignacio does a requirement tomorrow. *(0:05:17)*
- No new dates for C4 and C5 were set.

### 4.4 Rules after the class of 17/11 (D-041 to D-045)
- Ignacio went through issues *In progress*, one agent per use case, tokens per iteration and the traceability matrix. David said that the traceability matrix is on the wiki: he put it up on Tuesday and updated it yesterday. Ignacio had not seen it, and agreed with it. *(0:00:26–0:01:46)*
- Javier said that the rule is to put it in the decisions so that people generate it every time they do something. *(0:01:53)*
- Ignacio asked if an issue can be moved to *In progress* with a command. Javier answered that, from what he tried, the `gh` command cannot move it in the Project: it has to be moved by hand. *(0:02:02–0:02:27)*
- Marcos's table of tokens and the ruleset of D-042 were not discussed.

### 4.5 T2, testing part
- Adam said that the subgroups are already made, and that the team has to start working. *(0:05:50–0:06:12)*
- Adam has some prompts for the testing that have worked well for him, and offered to change them if the team wants. *(0:11:18)*
- David asked whether the tests have to be done by hand, as in class. Ignacio answered that they can be done completely with AI, because the professor said so. David mentioned the first steps of topic 4 (equivalence classes and error guessing). *(0:11:48–0:12:41)*
- Ignacio reminded the team that the professor said in class that functions have to be short, because the shorter they are, the easier the testing is. *(0:12:59–0:13:16)*
- Ignacio and Marcos (pair 1) do the program of problem 1. The three repositories have to be linked and open to the whole group. *(0:13:16–0:13:56)*
- David (pair 3) has created his repository and the planning, and gave access to everyone; it is linked in the wiki section *Testing Part*. Marcos had not created the repository of problem 1 yet, and created it during the meeting. *(0:14:07–0:15:15, 0:24:14)*
- **Repository names:** Marcos asked for the format of the name. Ignacio explained it: `3A1` is the lab group and `02` is our testing group, with two digits. **Agreed:** the names stay as `ISO2-2026-Grupo3A102-Testing-P1`, `-P2` and `-P3`. *(0:15:18–0:17:03)*
- David made a pull request in his repository that someone else has to approve, Rodrigo or Denis. As Rodrigo was not there, pair 3 meets another day. *(0:18:36)*
- Javier proposed using in the T2 repositories the same AGENTS.md and DECISIONS.md as in the main project, adapted to each problem, to save time. David said it can be done, but many decisions are about the use cases of the project. *(0:19:27–0:20:26)*
- The internal dates for each step and the ZIP were not discussed.

### 4.6 Test reports (S.04.02)
- Ignacio asked what this point was. David explained that each repository needs its own POM with Surefire and those plugins; in his repository he also added continuous integration. Ignacio concluded that each of these repositories needs the plugins. *(0:17:03–0:18:00)*
- The wiki page *Test Reports* and who does it were not discussed.

### 4.7 Patch of C1 (audit)
- Ignacio said that the patch had already been discussed (see 4.2: Javier did it yesterday, [#172](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/172), pull request [#176](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/176)). *(0:19:10)*

### 4.8 PlantUML instead of Visual Paradigm
- David raised the last point: whether to migrate from Visual Paradigm to PlantUML. Ignacio was in favour. **Agreed:** the migration is approved ([#143](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/143)). Marcos takes charge of it ([#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)). *(0:21:02–0:23:15)*

### 4.9 Any other business and next meeting
- No other business. *(0:23:44)*
- Marcos asked whether the meetings are now officially on Sundays. **Agreed:** Sundays at 12:00. *(0:23:46–0:24:06)*
- Javier said that next Sunday it is impossible for him to have the meeting, because he has to vote. No other date was set. *(0:25:05–0:25:19)*

## 5. Action items
| Who | What | When | Issue |
|---|---|---|---|
| Javier | Patch of C1 1.2.4: `ORDER_PROCEDURES` and `MANAGE_APPOINTMENTS` | Not set | [#173](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/173) |
| Javier | Patch of C2 and patch of C3: relax the reads | Not set | [#174](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/174), [#175](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/175) |
| Rodrigo | D31 to *Agreed* and the analysis diagram of C4 with the physician of the order | Not set | [#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178) |
| Ignacio | Start the requirements of the next milestone | Tomorrow (23 November) | [#179](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/179) |
| Ignacio, Marcos | T2 – P1, Step 1: program | Not set | [#156](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/156) |
| Marcos | Create the repository of P1 and give access to everyone | During the meeting (done) | [#165](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/165) |
| David, Rodrigo, Denis | Meet as pair 3 and approve the pull request of P3 | Another day (not set) | [#162](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/162) |
| Marcos | Migrate the diagrams from Visual Paradigm to PlantUML | Not set | [#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177) |

## 6. Hours
- **Meeting:** 26 min × 6 attendees = **2.6 person-hours**.

## 7. Errors detected
- Milestone 3 is past its due date: implementation, tests and release of C4 and C5 not started (0:02:59).
- A file was uploaded through the GitHub web page to the root of the project instead of `doc/`, with the default commit message *Add files via upload* (0:02:55–0:03:20).

**Next meeting:** Sundays at 12:00; the date of the next one was not set (Javier cannot on Sunday 29 November).
