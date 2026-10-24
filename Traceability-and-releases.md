# Traceability and releases

> **Status:** draft. The planned versions follow the versioning rules proposed in D-014 and will be confirmed with the release calendar in [[Meeting 4]]. Dates are filled in when the plan is approved.

This page links each iteration with its component, its use cases, the versions it releases, and the diagrams, issues, pull requests and tags that implement it.

## How versions work (D-014)
- **Modules `server` and `client`:** each one has its own version in its `pom.xml`. It starts at **1.0.0** with its first use case, **MINOR** goes up with each new use case and **PATCH** with each fix. While a version is being developed it carries `-SNAPSHOT`.
- **Product** (parent pom): `0.x.0-SNAPSHOT` while an iteration is being developed. At the end of each iteration it goes through `release/0.x.0` and is tagged **`v0.x.0`** on `main`. The final delivery is **`v1.0.0`**.

The module versions below assume that every use case changes both the server and the client. If a use case only changes one of them, only that module goes up.

## Release calendar and traceability
| Iteration | Phase | Component | Use cases | Product | server | client | Planned date | Issues | Diagrams | Release (tag) |
|---|---|---|---|---|---|---|---|---|---|---|
| It0 | Inception | Project plan | — | — | — | — | 13/11/2026 | [#20](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/20) | — | — |
| It1 | Elaboration | C1 Access and security | FR22, FR18, FR19 | v0.1.0 | 1.0.0 → 1.2.0 | 1.0.0 → 1.2.0 | 28/10/2026 | [#8](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/8) | | |
| It2 | Elaboration | C2 Configuration and integrations | FR17, FR20 | v0.2.0 | 1.3.0 → 1.4.0 | 1.3.0 → 1.4.0 | 04/11/2026 | | | |
| It3 | Construction | C3 Patients | FR12 (register, modify) | v0.3.0 | 1.5.0 | 1.5.0 | 04/11/2026 | | | |
| It4 | Construction | C4 Clinical orders | FR06, FR07 | v0.4.0 | 1.6.0 → 1.7.0 | 1.6.0 → 1.7.0 | 04/11/2026 | | | |
| It5 | Construction | C5 Appointment planning | FR13, FR15, FR14 | v0.5.0 | 1.8.0 → 1.10.0 | 1.8.0 → 1.10.0 | 11/11/2026 | | | |
| It6 | Construction | C6 Patient portal | FR01, FR04 | v0.6.0 | 1.11.0 → 1.12.0 | 1.11.0 → 1.12.0 | 18/11/2026 | | | |
| It7 | Construction | C7 Execution and reports | FR10, FR09 | v0.7.0 | 1.13.0 → 1.14.0 | 1.13.0 → 1.14.0 | 25/11/2026 | | | |
| It8 | Construction | C8 Notifications | FR02 | v0.8.0 | 1.15.0 | 1.15.0 | 2/12/2026 | | | |
| It9 | Construction | C9 Statistics | FR11, FR16, FR21 | v0.9.0 | 1.16.0 → 1.18.0 | 1.16.0 → 1.18.0 | 09/12/2026 | | | |
| ItN | Transition | Integration, deployment and user manual | — | **v1.0.0** | — | — | before 15/12/2026 | | — | |

**Deferred parts (D-013):** FR12 discharge (needs C5), FR08 (needs C5), and FR03 and FR05 (need C7). The iteration where they are developed is still to be decided; each one adds a MINOR version to the modules it changes.

## How to fill in this page
When an iteration ends:
1. Write the real versions of `server` and `client` (with any PATCH fixes) and the date.
2. Link the component issue, the `.vpp` files of its diagrams and the `release/0.x.0` pull request.
3. Link the tag `v0.x.0` on `main`.
