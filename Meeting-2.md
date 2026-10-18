# Meeting 2 – 13 October 2026

**Date:** 13 October 2026, 19:22–20:00 · **Place:** Discord, *Meetings* voice channel (recorded with Craig)
**Iteration:** 0 (Inception), preparing Iteration 1 · **Minutes taken by:** David
**Attendees:** Ignacio (coordinator), David, Marcos, Denis, Rodrigo, Adam, Javier

*Times in brackets (h:mm:ss) point to the moment in the meeting recording (38 min) where each topic was discussed.*

## 1. Use case diagram prototype
- Javier presented a use case diagram covering all the functional requirements agreed on 11 October. He made it in PlantUML with an AI agent. It includes `<<include>>` relations and extension points. *(0:01:07–0:03:46)*
- Ignacio pointed out that this work belonged to this session and to the requirements team, and that work should not be done ahead of the plan. Javier agreed that it will not happen again. *(0:15:29–0:15:52)*
- **Decision (D-011):** the diagram is only a **prototype**, used as a reference to get an overview of the system. The official diagrams are made by the requirements team in Visual Paradigm. *(0:13:44–0:15:03)*

## 2. PlantUML and Visual Paradigm
- PlantUML files can be rendered with a VS Code extension. *(0:09:10)*
- Javier could not generate a Visual Paradigm file from the PlantUML code, so for now the diagram is copied into Visual Paradigm by hand, while being reviewed by the whole team during the meeting. *(0:09:40, 0:11:55)*

## 3. Scope of Iteration 1
- **Decision (D-009): Iteration N = use cases with priority N.** Iteration 1 covers only the priority-1 use cases: *(0:05:42, 0:17:40–0:20:25, 0:28:21)*
  - **System administrator:** RF17 Configure system parameters · RF18 Manage roles and permissions · RF19 Audit system activity · RF20 Integration with hospital systems
  - **All users** (general *User* actor): RF22 Log in through the corporate SSO
- Ignacio started the Iteration 1 use case diagram in Visual Paradigm during the meeting. *(0:12:58)*
- Use case descriptions start from the notes in the requirements table, and then the alternative scenarios are added. *(0:21:20–0:22:11)*
- Alternative scenarios discussed:
  - **Login (D-012):** the user forgets the password → *recover password*, as an extension point. The login must check the credentials against an external system (SSO). Sign-up was discussed but left out, as it is not required. *(0:17:34, 0:23:20–0:24:19, 0:27:23)*
  - The other priority-1 use cases have no clear alternative scenarios for now. *(0:25:11–0:26:57)*

## 4. Way of working (D-010)
*(0:28:35–0:33:31)*
- Each member works on their own discipline. Flow for each iteration: requirements (Ignacio, David) → analysis (Rodrigo) → design (Marcos, Denis) → implementation (Javier) → testing (Adam).
- Rodrigo will do the analysis based only on the Iteration 1 use case diagram.
- Each member waits until the previous discipline has finished. At first, nobody helps in other disciplines.
- Iteration 2 does not start until every discipline of Iteration 1 is finished. Iteration 2 use cases will not be prepared in advance.
- From now on, each meeting reviews the work done, the decisions taken and any changes to the plan.

## 5. Planning
*(0:31:22–0:36:09)*
- There is one iteration per priority level.
- The length of each iteration is not decided yet. The time plan goes in the theory assignment report (13 November).
- We understood that organising the planning was the coordinator's decision. *Correction: this was our mistake. Ismael later answered by email that the planning must be done by the whole team (see the open questions in [[Meeting 1]]).*

## Action items
| Who | What | When |
|---|---|---|
| Ignacio, David | Finish the Iteration 1 use case diagram in Visual Paradigm and the use case descriptions with alternative scenarios | Before the next meeting |
| Rodrigo | Analysis of the Iteration 1 use cases | When the diagram is finished |
| Ignacio | Ask Ismael whether each iteration must have a fixed length | Before the next meeting |

## Open questions for Ismael
1. Must each iteration have a fixed length (for example, one or two weeks)? *(0:35:30)*

**Next meeting:** Wednesday 21 October, 11:00 (Discord). *(0:37:21–0:37:31)*
