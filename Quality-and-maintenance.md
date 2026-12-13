# Quality and maintenance

## Product quality in v1.0.0

The [requirements](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/wiki/Requirements-and-Use-Cases#non-functional-requirements) translate the three ISO/IEC 25010 characteristics in D-029 into checks. The [[Requirements traceability matrix]] links each use case to its tests.

| Requirement | What to check | Evidence and limits |
|---|---|---|
| NFR01 · Security | Can a reviewer identify the user, operation and time? | UC19 exposes the audit log for reading. The application stores the log in memory and clears it on restart (D-030). |
| NFR02 · Functional suitability | Does each role see only the functions it can use? | UC18 assigns permissions. The [JAR checks](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/wiki/Test-Reports) covered the four active accounts and the inactive account. |
| NFR03 · Usability | Does the application reject incomplete or invalid input? | Testing tried a blank duration in UC17, an incomplete order in UC06 and missing ratings in UC04. |

The 13 December check of `ed55382` found **0 PMD violations, 0 CPD blocks and 0 SpotBugs findings** in the 19 code modules with the [configured exclusions](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/v1.0.0/spotbugs-exclude.xml). [[Test Reports]] contains the test counts, coverage and examples of failures fixed before release.

## What we measure

| Check | What it measures | Report |
|---|---|---|
| PMD | Rule violations in the source code | `target/pmd.xml` |
| CPD | Duplicated blocks of code | `target/cpd.xml` |
| SpotBugs | Possible bugs in compiled code | `target/spotbugsXml.xml` |
| JaCoCo | Test coverage. The build checks 80 % of lines and 70 % of branches (D-033). See [[Test Reports]] for the C1 startup exclusion. | Maven build |
| Cyclomatic complexity | Decision points in each method | Approximate text script |
| Method size | Lines in each method | Approximate text script |

## Run the checks

```bash
mvn -B -Pmaintenance clean verify
```

The workflow `.github/workflows/maintenance.yml` runs the maintenance report on every pull request. It lists the findings in the run summary and uploads the reports as an artifact. PMD, CPD and SpotBugs findings are advisory. JaCoCo fails the build if coverage falls below the minimum.

Rule 24 of `AGENTS.md` requires reading `doc/guidelines.md` before writing code and running the maintenance command before opening a pull request with code. Keep changed modules free of new PMD, CPD and SpotBugs findings. Explain any exception in the pull request. A new entry in `spotbugs-exclude.xml` needs the member's approval.

## Results on 5 December 2026

The full build of `develop` passed and met the coverage minimum. The last column shows the results after the maintenance pull requests (all merged) [#394](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/394), [#395](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/395), [#396](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/396), [#398](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/398), [#399](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/399), [#400](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/400) and [#401](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/401)

| Module | Check | Before | After |
|---|---|---|---|
| C9 client | CPD | 2 duplicated blocks | 0 |
| `common` | SpotBugs | 3 false positives (`EI_EXPOSE_REP` in `GlobalStatisticsReport`) | 0 |
| C6 server | PMD | 2 empty `catch` blocks | 0 |
| C6 client | CPD | 1 duplicated block of 54 lines | 0 (shared `AppointmentListScreen`, [#398](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/398)) |
| C6 client | SpotBugs | 2 findings in the Swing getters of `IU_PatientFollowUps`, 1 in `IU_PatientProcedureHistory` | 0 ([#396](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/396), [#399](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/399)) |
| C6 server | CPD | 1 duplicated block of 36 lines (UC03) | 0 after [#401](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/401) |
| C8 server | PMD | 1 useless `return` in `NotificationTimer` | 0 after [#401](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/401) |
| C8 client | SpotBugs | 1 finding in `IU_Notifications.getNotificationsTable()` | 0 after [#401](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/401) |

[#401](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/401) is merged, so PMD, CPD and SpotBugs report 0 findings in the 19 code modules of the 22-project build.

The approximate script counted 1,128 methods. Eight had a complexity over 10, including two over 15. The highest was 18 in `IU_ManagePatients.isDirty`; [#404](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/404) simplifies it, together with the other long methods of C2, C5 and C4. Eight methods exceeded 50 lines. [Maintenance plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/maintenance-plan.md)

## Course criteria

- **DRY** keeps repeated logic in one place.
- **KISS** keeps code and methods simple.
- **YAGNI** limits changes to what is needed now.
- **Single responsibility** gives each class or method one clear purpose.
- **Boy scout rule** calls for small cleanups in the code being changed.
