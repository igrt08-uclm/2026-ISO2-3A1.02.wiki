# Traceability and releases

> **Status:** approved in [[Meeting 4]] (25/10/2026). The versions follow D-014 and D-032, and the dates are those of the milestones after [[Meeting 6]] (D-028).

This page links each iteration with its component, its use cases, the versions it releases, and the diagrams, issues, pull requests and tags that implement it.

## How versions work (D-014)
> **Updated by D-032 ([[Meeting 7]], 11/11/2026):** each component is a Maven submodule with its own version, which starts at 1.0.0 and goes up one MINOR per use case of that component. The column *Component version (D-032)* of the table shows it. The columns `server` and `client` keep the module numbers of D-014, which are the real ones of release v0.1.0; they will be removed when C1 is moved to its submodules.

- **Modules `server` and `client`:** each one has its own version in its `pom.xml`. It starts at **1.0.0** with its first use case, **MINOR** goes up with each new use case and **PATCH** with each fix. While a version is being developed it carries `-SNAPSHOT`.
- **Module `common`:** D-014 does not give it a version of its own, so it carries the same number as
  `server` and `client`, and the release build has no `-SNAPSHOT` dependency.
- **Product** (parent pom): `0.x.0-SNAPSHOT` while an iteration is being developed. At the end of each iteration it goes through `release/0.x.0` and is tagged **`v0.x.0`** on `main`. The final delivery is **`v1.0.0`**.

The `server` and `client` versions are independent (D-014): if a use case only changes one of them, only that module goes up. The module versions below are the planned ones, and the real ones are written when each iteration ends.

## Release calendar and traceability
| Iteration | Phase | Component | Use cases | Product | server | client | Component version (D-032) | Planned date | Issues | Diagrams | Release (tag) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| It0 | Inception | Project plan | — | — | — | — | — | 25/10/2026 | [#20](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/20) | — | — |
| It1 | Elaboration | C1 Access and security | FR22, FR18, FR19 | v0.1.0 | 1.0.0 → 1.2.0 | 1.0.0 → 1.2.0 | C1 1.0.0 → 1.2.0 | 28/10/2026 → **07/11/2026** | [#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp), [design](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/design) | [v0.1.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v0.1.0) ([PR #86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) |
| It2 | Elaboration | C2 Configuration and integrations | FR17, FR20 | v0.2.0 | 1.3.0 → 1.4.0 | 1.3.0 → 1.4.0 | C2 1.0.0 → 1.1.0 | 15/11/2026 | [#33](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/33) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp) | |
| It3 | Construction | C3 Patients | FR12 (register, modify) | v0.3.0 | 1.5.0 | 1.5.0 | C3 1.0.0 | 15/11/2026 | [#47](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/47) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp) | |
| It4 | Construction | C4 Clinical orders | FR06, FR07 | v0.4.0 | 1.6.0 → 1.7.0 | 1.6.0 → 1.7.0 | C4 1.0.0 → 1.1.0 | 22/11/2026 | [#65](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/65) | [Project](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/ISO-Project.vpp) | |
| It5 | Construction | C5 Appointment planning | FR13, FR15, FR14 | v0.5.0 | 1.8.0 → 1.10.0 | 1.8.0 → 1.10.0 | C5 1.0.0 → 1.2.0 | 22/11/2026 | | | |
| It6 | Construction | C6 Patient portal | FR01, FR04 | v0.6.0 | 1.11.0 → 1.12.0 | 1.11.0 → 1.12.0 | C6 1.0.0 → 1.1.0 | 29/11/2026 | | | |
| It7 | Construction | C7 Execution and reports | FR10, FR09 | v0.7.0 | 1.13.0 → 1.14.0 | 1.13.0 → 1.14.0 | C7 1.0.0 → 1.1.0 | 29/11/2026 | | | |
| It8 | Construction | C6 Patient portal, C3 Patients | FR03, FR05, FR12 (discharge) | v0.8.0 | 1.15.0 → 1.17.0 | 1.15.0 → 1.17.0 | C6 1.2.0 → 1.3.0; C3 1.1.0 | 06/12/2026 | | | |
| It9 | Construction | C8 Notifications, C4 Clinical Orders | FR02, FR08 | v0.9.0  | 1.18.0 → 1.19.0 | 1.18.0 → 1.19.0 | C8 1.0.0; C4 1.2.0 | 06/12/2026 | | | |
| It10 | Construction | C9 Statistics | FR11, FR16, FR21 | v0.10.0 | 1.20.0 → 1.22.0 | 1.20.0 → 1.22.0 | C9 1.0.0 → 1.2.0 | 09/12/2026 | | | |
| It11 | Transition | Integration, deployment and user manual | — | **v1.0.0** | — | — | — | before 15/12/2026 | | — | |

## Deviations from the calendar
- **It1 (C1):** it did not end on 28/10 (E-10). Milestone 1 is still due 31/10 ([#57](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/57)) and C1 ended on **07/11/2026** ([#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8)), ten days later than planned. The real `server` and `client` versions are `1.2.0`, with no PATCH fixes. The release came out from `release/0.1.0` ([PR #86](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/86)) and is tagged `v0.1.0` on `main`. `develop` starts It2 with product `0.2.0-SNAPSHOT` and both modules at `1.3.0-SNAPSHOT`.
- **It2 to It10 (dates of [[Meeting 6]]):** C1 ended on 07/11, so the delivery dates moved to the following Sundays, keeping the end of development on 09/12. Milestone 2 (It2, It3) is due **15/11**, Milestone 3 (It4, It5) **22/11**, Milestone 4 (It6, It7) **29/11**, Milestone 5 (It8) and Milestone 6 (It9) **06/12**, and Milestone 7 (It10) **09/12**. The work on It2 has not started. C4 (It4) moved from Milestone 2 to Milestone 3, so that each milestone holds what is delivered in its week.

## How to fill in this page
When an iteration ends:
1. Write the real versions of `server` and `client` (with any PATCH fixes) and the date.
2. Link the component issue, the `.vpp` files of its diagrams and the `release/0.x.0` pull request.
3. Link the tag `v0.x.0` on `main`.
