# Traceability and releases

> **Status:** approved in [[Meeting 4]] (25/10/2026). The versions follow D-014 and D-032, and the dates are those of the milestones after [[Meeting 6]] (D-028).

This page links each iteration with its component, its use cases, the versions it releases, and the diagrams, issues, pull requests and tags that implement it.

## How versions work (D-014, D-032)
- **Components:** each component is a Maven submodule on each side (`server/c1-access`, `client/c1-access`…, artifactId `server-c1-access`, `client-c1-access`), with its own version. It starts at **1.0.0** with the first use case of the component, **MINOR** goes up with each new use case of that component and **PATCH** with each fix. While a version is being developed it carries `-SNAPSHOT`. The names and versions are in [agents/components.md](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/agents/components.md).
- **Module `common`:** it holds the contracts of every component and has its own version. It is `1.4.0-SNAPSHOT` since 15/11/2026, for the contracts added in Iteration 2: MINOR when contracts are added, MAJOR when one is broken (D-036). C1 is at 1.2.2 since its patch for C2 and C3 (#109, #116); `client-c1-access` is at 1.2.3, with the button *Manage patients* of UC12 (#121).
- **Product** (parent pom): `0.x.0-SNAPSHOT` while an iteration is being developed. At the end of each iteration it goes through `release/0.x.0` and is tagged **`v0.x.0`** on `main`. The final delivery is **`v1.0.0`**.

Release v0.1.0 was built before D-032, with C1 as packages of `server` and `client` at `1.2.0`. On 12/11/2026 C1 was moved to its submodules (#104, #105), with the same version, so its column below is the real one. The versions of the other components are the planned ones, and they are confirmed when each iteration ends.

## Release calendar and traceability
| Iteration | Phase | Component | Use cases | Product | Component version | Planned date | Issues | Diagrams | Release (tag) |
|---|---|---|---|---|---|---|---|---|---|
| It0 | Inception | Project plan | — | — | — | 25/10/2026 | [#20](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/20) | — | — |
| It1 | Elaboration | C1 Access and security | FR22, FR18, FR19 | v0.1.0 | C1 1.0.0 → 1.2.0 | 28/10/2026 → **07/11/2026** | [#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp), [design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/design) | [v0.1.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.1.0) ([PR #86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) |
| It2 | Elaboration | C2 Configuration and integrations | FR17, FR20 | v0.2.0 | C2 1.0.0 → 1.1.0 | 15/11/2026 | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp), [client design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C2-client-design.png), [server design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C2-server-design.png), [differences](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/README.md#differences-from-the-design) | |
| It3 | Construction | C3 Patients | FR12 (register, modify) | v0.3.0 | C3 1.0.0 | 15/11/2026 | [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp), [client design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C3-client-design.png), [server design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/C3-server-design.png), [differences](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/design/README.md#differences-from-the-design) | |
| It4 | Construction | C4 Clinical orders | FR06, FR07 | v0.4.0 | C4 1.0.0 → 1.1.0 | 22/11/2026 | [#65](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/65) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp) | |
| It5 | Construction | C5 Appointment planning | FR13, FR15, FR14 | v0.5.0 | C5 1.0.0 → 1.2.0 | 22/11/2026 | [#138](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/138) | | |
| It6 | Construction | C6 Patient portal | FR01, FR04 | v0.6.0 | C6 1.0.0 → 1.1.0 | 29/11/2026 | | | |
| It7 | Construction | C7 Execution and reports | FR10, FR09 | v0.7.0 | C7 1.0.0 → 1.1.0 | 29/11/2026 | | | |
| It8 | Construction | C6 Patient portal, C3 Patients | FR03, FR05, FR12 (discharge) | v0.8.0 | C6 1.2.0 → 1.3.0; C3 1.1.0 | 06/12/2026 | | | |
| It9 | Construction | C8 Notifications, C4 Clinical Orders | FR02, FR08 | v0.9.0  | C8 1.0.0; C4 1.2.0 | 06/12/2026 | | | |
| It10 | Construction | C9 Statistics | FR11, FR16, FR21 | v0.10.0 | C9 1.0.0 → 1.2.0 | 09/12/2026 | | | |
| It11 | Transition | Integration, deployment and user manual | — | **v1.0.0** | — | before 15/12/2026 | | — | |

## Deviations from the calendar
- **It1 (C1):** it did not end on 28/10 (E-10). Milestone 1 is still due 31/10 ([#57](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/57)) and C1 ended on **07/11/2026** ([#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8)), ten days later than planned. The real `server` and `client` versions are `1.2.0`, with no PATCH fixes. The release came out from `release/0.1.0` ([PR #86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) and is tagged `v0.1.0` on `main`. `develop` starts It2 with product `0.2.0-SNAPSHOT` and both modules at `1.3.0-SNAPSHOT`.
- **It2 to It10 (dates of [[Meeting 6]]):** C1 ended on 07/11, so the delivery dates moved to the following Sundays, keeping the end of development on 09/12. Milestone 2 (It2, It3) is due **15/11**, Milestone 3 (It4, It5) **22/11**, Milestone 4 (It6, It7) **29/11**, Milestone 5 (It8) and Milestone 6 (It9) **06/12**, and Milestone 7 (It10) **09/12**. The work on It2 has not started. C4 (It4) moved from Milestone 2 to Milestone 3, so that each milestone holds what is delivered in its week.
- **It2 (C2) and It3 (C3):** implemented and tested on `develop` on 15/11/2026, the end of Milestone 2: UC17 at C2 1.0.0 ([#110](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/110), [#111](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/111), 14/11), UC20 at C2 1.1.0 ([#118](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/118), [#119](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/119)) and UC12 at C3 1.0.0 ([#120](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/120), [#121](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/121)). Two findings of Testing go in the patch C2 1.1.1 ([#123](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/123)), and the design diagrams are being updated ([#114](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/114)). The releases v0.2.0 and v0.3.0 are made after them.

## How to fill in this page
When an iteration ends:
1. Write the real version of each component that changed (with any PATCH fixes) and the date.
2. Link the component issue, the `.vpp` files of its diagrams and the `release/0.x.0` pull request.
3. Link the tag `v0.x.0` on `main`.
