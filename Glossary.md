# Glossary

Words of the hospital, of the method and of the tools that appear in this wiki, in alphabetical order.

| Term | Meaning |
|---|---|
| **Admissions staff** | The administrative staff of the service: they register patients and book, reschedule and cancel appointments (C3, C5). |
| **Agent (AI agent)** | The AI tool that drafts plans, code and tests from our specifications: GitHub Copilot, or another one when its quota runs out (D-006, D-034). *The agent suggests, we decide.* |
| **Analysis class / BCE** | The classes of the analysis model, of three kinds: *boundary* (the screen or the interface with an external system), *control* (the logic of one use case) and *entity* (the data). |
| **Audit log** | The record of who did what and when, built in C1 (UC19). Every critical operation writes in it. |
| **Calendar opening** | A free slot that appears in the schedule, for example after a cancellation; it is filled from the waitlist (UC15). |
| **Client / Server** | The two programs of the system. In the use case diagrams each one is an actor of the other (D-015). |
| **Component (C1…C9)** | A part of the system with its own use cases, built in its own iteration (D-012) as one Maven submodule on each side (D-032). |
| **D-xxx** | A decision of the team, written in [DECISIONS.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md) ([[Decisions]]). |
| **E-xx** | A mistake we made and how we corrected it ([[Errors and lessons learned]]). |
| **EHR** | Electronic health record: the hospital system with the clinical history of the patient. Simulated (D-016). |
| **FR / NFR** | Functional / non-functional requirement ([[Requirements and Use Cases]]). |
| **Git Flow** | The branching model: `main` only receives releases, the work is done on `develop` through feature branches and pull requests. |
| **Health card number** | The identifier of a patient in the system (D-037). |
| **JaCoCo** | The tool that measures the test coverage; the build fails below 80 % of lines and 70 % of branches (D-033). |
| **Milestone** | A delivery date that closes one or more iterations (D-020). |
| **Patch** | A fix of a finished component; it raises the PATCH number of its version (D-036). |
| **RADIT** | The five disciplines of each iteration: Requirements, Analysis, Design, Implementation and Testing. |
| **Release / tag** | The version of the product at the end of an iteration, `v0.x.0` on `main` ([[Traceability and releases]]). |
| **RIS/PACS** | Radiology information system and picture archiving system: where the procedures and the medical images are kept. Simulated (D-016). |
| **Scheduling need** | A procedure ordered by a physician (C4) that is waiting to be booked as an appointment (C5). |
| **SDD (Spec-Driven Development)** | Our way of working with the agents: a plan for each sub-issue, approved before any code (D-025). |
| **SemVer** | Versions with three numbers, MAJOR.MINOR.PATCH (D-014); `-SNAPSHOT` while a version is being developed. |
| **SSO** | Single Sign-On: the corporate login of the hospital, used by UC22. Simulated (D-016). |
| **Triage priority tier** | The urgency level of a patient in the waitlist (urgent, preferential, routine), configured in UC17. |
| **Unified Process** | The method of the course: phases (Inception, Elaboration, Construction, Transition) made of iterations. |
| **Use case (UC)** | Something an actor does with the system; one per functional requirement (UC12 ↔ FR12). |
| **Waitlist** | The patients waiting for a slot, ordered by priority tier and date (UC15). |
| **Worklist** | The list of procedures that a room or a physician has to perform in one day (UC14). |
