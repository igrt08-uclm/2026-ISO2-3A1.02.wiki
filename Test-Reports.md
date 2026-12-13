# Test Reports (S.04.02)

The [testing plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/testing-plan.md) sets the criteria. The [test designs](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/develop/doc/testing/test-cases) give the inputs and expected results. See the [[Requirements traceability matrix]] for the implementation and tests of each use case.

## Final results by module

On **13 December 2026** a fresh build of [`v1.0.0` at `ed55382`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/commit/ed553829c18d9bb17df5ab05ae39b4396d5e6975) ran in a clean directory on Windows with Maven 3.9.16 and JDK 25.0.5.1 targeting Java 21. The command `mvn -B -ntp -Pmaintenance clean verify` completed successfully. The 19 modules below contain code. The other three Maven projects are the parent and the two aggregators.

| Module | Tests | Failures | Errors | Skipped | Lines | Branches |
|---|---:|---:|---:|---:|---:|---:|
| `common` | 114 | 0 | 0 | 0 | 82.9% (672/811) | 83.3% (35/42) |
| `server/c1-access` | 220 | 0 | 0 | 0 | 100.0% (246/246) | 99.1% (115/116) |
| `server/c2-configuration` | 264 | 0 | 0 | 0 | 100.0% (348/348) | 97.5% (238/244) |
| `server/c3-patients` | 216 | 0 | 0 | 0 | 97.5% (195/200) | 97.3% (109/112) |
| `server/c4-orders` | 253 | 0 | 0 | 0 | 97.5% (356/365) | 98.3% (175/178) |
| `server/c5-appointments` | 300 | 0 | 0 | 0 | 98.9% (650/657) | 98.7% (369/374) |
| `server/c6-portal` | 137 | 0 | 0 | 0 | 100.0% (309/309) | 99.2% (121/122) |
| `server/c7-reports` | 175 | 0 | 0 | 0 | 98.9% (367/371) | 98.6% (205/208) |
| `server/c8-notifications` | 59 | 0 | 0 | 0 | 97.0% (130/134) | 100.0% (62/62) |
| `server/c9-statistics` | 84 | 0 | 0 | 0 | 99.1% (221/223) | 96.4% (81/84) |
| `client/c1-access` | 164 | 0 | 0 | 0 | 76.0% (580/763) | 92.5% (135/146) |
| `client/c2-configuration` | 140 | 0 | 0 | 0 | 98.6% (945/958) | 94.0% (392/417) |
| `client/c3-patients` | 135 | 0 | 0 | 0 | 97.4% (335/344) | 92.7% (127/137) |
| `client/c4-orders` | 131 | 0 | 0 | 0 | 98.0% (603/615) | 98.6% (141/143) |
| `client/c5-appointments` | 94 | 0 | 0 | 0 | 95.3% (776/814) | 86.0% (148/172) |
| `client/c6-portal` | 109 | 0 | 0 | 0 | 97.3% (551/566) | 81.1% (86/106) |
| `client/c7-reports` | 88 | 0 | 0 | 0 | 99.6% (540/542) | 95.2% (120/126) |
| `client/c8-notifications` | 12 | 0 | 0 | 0 | 100.0% (66/66) | 90.9% (10/11) |
| `client/c9-statistics` | 48 | 0 | 0 | 0 | 98.3% (339/345) | 93.3% (56/60) |
| **Total** | 2743 | 0 | 0 | 0 | 94.8% (8229/8677) | 95.3% (2725/2860) |

The test counts match both the Maven summaries and the individual `<testcase>` entries in the Surefire XML files. Some suite headers undercount nested tests. For example, the C3 client file lists 135 cases despite a header count of zero.

**Coverage.** Percentages use the total covered and available lines or branches from JaCoCo. Every module exceeds the lab target of 75% of lines (S.04.02, slides 8 and 11). The [C1 client](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/v1.0.0/client/c1-access/pom.xml) includes `Main` in the report but excludes it from the build check. Without the 181 startup lines and two branches in that class, the check measures 580/582 lines (99.7%) and 135/144 branches (93.8%). All 19 checks passed the project thresholds of 80% and 70%.

### Report screenshots

The following reports are from `common 1.39.0` in the same run. Maven generated the HTML with `mvn -B -ntp -pl common site`. The JaCoCo *Cov.* column beside *Missed Instructions* measures instructions. For line coverage, subtract the 139 missed lines from 811.

![Surefire summary for common, 114 tests passed](https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/v1-common-surefire.png)

![JaCoCo summary for common, 672 lines and 35 branches covered](https://raw.githubusercontent.com/wiki/igrt08-uclm/2026-ISO2-3A1.02/images/v1-common-jacoco.png)

### Failures found before release

| Evidence | What went wrong | Check after the fix |
|---|---|---|
| [C1–C3 findings](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/defects-C1-C3.md), [#123](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/123) and [#124](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/124) | A malformed endpoint could pass validation. | Both sides validate the endpoint ([#125](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/125), [#139](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/139), [#126](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/126)). |
| Manual review E-27 | The history label, order columns and statistics button differed from the intended display. | [#399](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/399) and [#400](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/400) corrected the screens. See the manual review below. |
| [#407](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/407) | Discharging `P-0001` failed because of a missing scheduling need. | After [#408](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/408), discharge and the survey for `APT-0004` both worked. See the release checks below. |

## Development snapshot on 30 November 2026

First report for lab session S.04.02 ([#258](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/258), agreed in Meeting 10).

| | |
|---|---|
| **Date** | 30/11/2026 |
| **Branch** | `develop` |
| **Commit** | `a75e4e1` |
| **Command** | `mvn -B -ntp clean verify site` |
| **Result** | `BUILD SUCCESS` |

## Generated reports per module

This snapshot covers `common` and both sides of C1–C7. The final run above also includes C8 and C9.

- **Surefire test report:** `<module>/target/site/surefire-report.html` (generated from `<module>/target/surefire-reports/` via `maven-surefire-report-plugin:3.2.5:report-only`)
- **JaCoCo coverage report:** `<module>/target/site/jacoco/index.html` (generated via `jacoco-maven-plugin:0.8.14:report`)

> **Coverage gate (D-033):** The Maven build fails automatically if any module drops below **80 %** line coverage or **70 %** branch coverage.

## Results by module on 30 November

| Module | Tests | Failures | Errors | Skipped | Line coverage | Branch coverage |
|---|---:|---:|---:|---:|---:|---:|
| `common` | 88 | 0 | 0 | 0 | 90.9% (459/505) | 88.5% (23/26) |
| `server/c1-access` | 197 | 0 | 0 | 0 | 100.0% (222/222) | 99.0% (97/98) |
| `server/c2-configuration` | 208 | 0 | 0 | 0 | 100.0% (292/292) | 97.1% (200/206) |
| `server/c3-patients` | 165 | 0 | 0 | 0 | 100.0% (138/138) | 100.0% (90/90) |
| `server/c4-orders` | 167 | 0 | 0 | 0 | 98.4% (188/191) | 100.0% (90/90) |
| `server/c5-appointments` | 227 | 0 | 0 | 0 | 98.7% (532/539) | 98.9% (281/284) |
| `server/c6-portal` | 91 | 0 | 0 | 0 | 100.0% (237/237) | 100.0% (98/98) |
| `server/c7-reports` | 138 | 0 | 0 | 0 | 98.6% (291/295) | 98.7% (154/156) |
| `client/c1-access` | 134 | 0 | 0 | 0 | 81.3% (538/662) | 88.1% (111/126) |
| `client/c2-configuration` | 124 | 0 | 0 | 0 | 98.6% (922/935) | 93.8% (378/403) |
| `client/c3-patients` | 112 | 0 | 0 | 0 | 97.4% (302/310) | 95.0% (132/139) |
| `client/c4-orders` | 115 | 0 | 0 | 0 | 100.0% (629/629) | 98.8% (158/160) |
| `client/c5-appointments` | 94 | 0 | 0 | 0 | 95.5% (799/837) | 86.0% (148/172) |
| `client/c6-portal` | 62 | 0 | 0 | 0 | 96.1% (345/359) | 75.7% (53/70) |
| `client/c7-reports` | 74 | 0 | 0 | 0 | 99.6% (542/544) | 94.0% (94/100) |
| **Total** | **1996** | **0** | **0** | **0** | **96.1% (6436/6695)** | **95.0% (2107/2218)** |

## Release v0.7.0 (30/11/2026)

The sections above are the reports of the lab session. These are the results of the release, commit `19cdae8`, with `mvn -B -ntp clean verify`: `BUILD SUCCESS`.

| Module | Tests | Failures | Errors | Skipped | Line coverage | Branch coverage |
|---|---:|---:|---:|---:|---:|---:|
| `common` | 88 | 0 | 0 | 0 | 90.9% (459/505) | 88.5% (23/26) |
| `server/c1-access` | 197 | 0 | 0 | 0 | 100.0% (222/222) | 99.0% (97/98) |
| `server/c2-configuration` | 208 | 0 | 0 | 0 | 100.0% (292/292) | 97.1% (200/206) |
| `server/c3-patients` | 165 | 0 | 0 | 0 | 100.0% (138/138) | 100.0% (90/90) |
| `server/c4-orders` | 167 | 0 | 0 | 0 | 98.4% (188/191) | 100.0% (90/90) |
| `server/c5-appointments` | 227 | 0 | 0 | 0 | 98.7% (532/539) | 98.9% (281/284) |
| `server/c6-portal` | 91 | 0 | 0 | 0 | 100.0% (237/237) | 100.0% (98/98) |
| `server/c7-reports` | 138 | 0 | 0 | 0 | 98.6% (291/295) | 98.7% (154/156) |
| `client/c1-access` | 134 | 0 | 0 | 0 | 81.3% (538/662) | 88.1% (111/126) |
| `client/c2-configuration` | 124 | 0 | 0 | 0 | 98.6% (922/935) | 93.8% (378/403) |
| `client/c3-patients` | 112 | 0 | 0 | 0 | 97.4% (302/310) | 95.0% (132/139) |
| `client/c4-orders` | 115 | 0 | 0 | 0 | 100.0% (629/629) | 98.8% (158/160) |
| `client/c5-appointments` | 94 | 0 | 0 | 0 | 95.5% (799/837) | 86.0% (148/172) |
| `client/c6-portal` | 62 | 0 | 0 | 0 | 96.1% (345/359) | 75.7% (53/70) |
| `client/c7-reports` | 88 | 0 | 0 | 0 | 99.6% (563/565) | 95.2% (118/124) |
| **Total** | **2010** | **0** | **0** | **0** | **96.1% (6457/6716)** | **95.0% (2131/2242)** |

## Development after v0.7.0 (3/12/2026)

Results of `mvn -B -ntp clean verify` on `develop`, commit `1a4efbe` (after the discharge of UC12 and the patches C4 1.1.2 and 1.1.3, C5 1.2.2 and C2 1.1.4, all for Iteration 8): `BUILD SUCCESS`. It was not a release: the content went into `v0.10.0`. There are **2,185 tests** (175 more than in `v0.7.0`), no failures, no errors and none skipped.

| Module | Tests | Failures | Errors | Skipped | Line coverage | Branch coverage |
|---|---:|---:|---:|---:|---:|---:|
| `common` | 94 | 0 | 0 | 0 | 95.3% (507/532) | 82.4% (28/34) |
| `server/c1-access` | 197 | 0 | 0 | 0 | 100.0% (222/222) | 99.0% (97/98) |
| `server/c2-configuration` | 237 | 0 | 0 | 0 | 100.0% (323/323) | 97.3% (214/220) |
| `server/c3-patients` | 200 | 0 | 0 | 0 | 97.3% (183/188) | 97.1% (101/104) |
| `server/c4-orders` | 206 | 0 | 0 | 0 | 98.4% (246/250) | 100.0% (118/118) |
| `server/c5-appointments` | 254 | 0 | 0 | 0 | 98.8% (586/593) | 99.0% (311/314) |
| `server/c6-portal` | 91 | 0 | 0 | 0 | 100.0% (237/237) | 100.0% (98/98) |
| `server/c7-reports` | 138 | 0 | 0 | 0 | 98.6% (291/295) | 98.7% (154/156) |
| `client/c1-access` | 134 | 0 | 0 | 0 | 80.3% (534/665) | 88.1% (111/126) |
| `client/c2-configuration` | 140 | 0 | 0 | 0 | 98.6% (945/958) | 94.0% (392/417) |
| `client/c3-patients` | 135 | 0 | 0 | 0 | 97.4% (334/343) | 93.1% (148/159) |
| `client/c4-orders` | 115 | 0 | 0 | 0 | 98.4% (506/514) | 99.2% (121/122) |
| `client/c5-appointments` | 94 | 0 | 0 | 0 | 95.3% (773/811) | 86.0% (148/172) |
| `client/c6-portal` | 62 | 0 | 0 | 0 | 96.1% (345/359) | 75.7% (53/70) |
| `client/c7-reports` | 88 | 0 | 0 | 0 | 99.6% (540/542) | 95.2% (120/126) |
| **Total** | **2185** | **0** | **0** | **0** | **96.2% (6572/6832)** | **94.9% (2214/2334)** |

## Development before the release v0.10.0 (5/12/2026)

Results of `mvn -B -ntp -Pmaintenance clean verify` on `develop`, commit `e99c2e8` (UC02, UC03, UC08 and C9 merged): `BUILD SUCCESS`, with PMD, CPD and SpotBugs reports. The release `v0.10.0` was made from it ([PR #402](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/402)), see the v0.10.0 section below. There are **2,742 tests** in 22 modules (19 components plus the parent and the aggregators), 0 failures, 0 errors and 0 skipped. Testing (Adam) confirmed the same numbers with `mvn clean verify`.

| Module | Tests | Failures | Errors | Skipped | Line coverage | Branch coverage |
|---|---:|---:|---:|---:|---:|---:|
| `common` | 114 | 0 | 0 | 0 | 82.9% (672/811) | 83.3% (35/42) |
| `server/c1-access` | 220 | 0 | 0 | 0 | 100.0% (246/246) | 99.1% (115/116) |
| `server/c2-configuration` | 264 | 0 | 0 | 0 | 100.0% (342/342) | 97.6% (240/246) |
| `server/c3-patients` | 216 | 0 | 0 | 0 | 97.5% (195/200) | 97.3% (109/112) |
| `server/c4-orders` | 253 | 0 | 0 | 0 | 97.5% (356/365) | 98.3% (175/178) |
| `server/c5-appointments` | 300 | 0 | 0 | 0 | 98.9% (650/657) | 98.7% (369/374) |
| `server/c6-portal` | 137 | 0 | 0 | 0 | 99.4% (309/311) | 98.4% (124/126) |
| `server/c7-reports` | 175 | 0 | 0 | 0 | 98.9% (367/371) | 98.6% (205/208) |
| `server/c8-notifications` | 59 | 0 | 0 | 0 | 97.0% (131/135) | 100.0% (62/62) |
| `server/c9-statistics` | 84 | 0 | 0 | 0 | 99.1% (221/223) | 96.4% (81/84) |
| `client/c1-access` | 164 | 0 | 0 | 0 | 76.1% (584/767) | 92.5% (135/146) |
| `client/c2-configuration` | 140 | 0 | 0 | 0 | 98.7% (952/965) | 94.0% (392/417) |
| `client/c3-patients` | 135 | 0 | 0 | 0 | 97.4% (335/344) | 93.1% (148/159) |
| `client/c4-orders` | 130 | 0 | 0 | 0 | 98.0% (599/611) | 98.6% (139/141) |
| `client/c5-appointments` | 94 | 0 | 0 | 0 | 95.3% (773/811) | 86.0% (148/172) |
| `client/c6-portal` | 109 | 0 | 0 | 0 | 97.5% (589/604) | 80.7% (92/114) |
| `client/c7-reports` | 88 | 0 | 0 | 0 | 99.6% (541/543) | 95.2% (120/126) |
| `client/c8-notifications` | 12 | 0 | 0 | 0 | 100.0% (66/66) | 90.9% (10/11) |
| `client/c9-statistics` | 48 | 0 | 0 | 0 | 98.3% (341/347) | 93.3% (56/60) |
| **Total** | **2742** | **0** | **0** | **0** | **94.8% (8269/8719)** | **95.2% (2755/2894)** |

`client/c1-access` shows 76.1 % of lines here because `Main` is part of the report; the JaCoCo check of the module leaves `Main` out and passes.

### Test tables and manual GUI verification (E-27)

- The 12 tables of cases of Iterations 8 to 10 (UC03 three, UC08 one, UC02 two and C9 six) are confirmed by Testing.
- The manual GUI verification (E-27) is done with screenshots in the pull requests #380 (UC08), #386 (UC03), #387 (UC02), #388 (UC11), #389 (UC16) and #390 (UC21): shortcuts, roles, empty states, date validation and `Back` work.
- Three minor defects were found: (a) UC03: the welcome button and the window title said *Procedure history* instead of *My Procedure History* (fixed in [#399](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/399)); (b) UC08: some columns of the table cut names, states or dates; (c) UC21: the button says *Global statistics* and the screen *Global Statistics*. (b) and (c) are fixed in [#400](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/400).

## Release v0.10.0 (5/12/2026)

Build of `release/0.10.0` at commit `c56ceb2` (release versions without `-SNAPSHOT`). The tag `v0.10.0` points to the same tree as its merge `ec42bd4`. Result: `BUILD SUCCESS` with the maintenance profile (`-Pmaintenance`), with no PMD, CPD or SpotBugs findings in the log. There are **2,743 tests** in 22 modules, with no failures, no errors and none skipped. The only difference with the 2,742 of `develop` above is one more test in `client/c4-orders` (131 instead of 130).

## Release v1.0.0 (6/12/2026)

Build of `release/1.0.0` at commit `d73b5f4` (release versions without `-SNAPSHOT`), merged into `main` as `ed55382`, where the tag `v1.0.0` points ([PR #411](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/411)). The build of `main` after the merge reports **2,743 tests, 0 failures, 0 errors and 0 skipped**, the same count as in v0.10.0 (the fix of C5 [#408](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/408) changes the expected status of one seed appointment and adds no test). The maintenance report of the pull request (PMD, CPD and SpotBugs) passed. [PR #411](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/411) records that the final JAR started and passed an end-to-end check.

**Manual verification during packaging.** Javier verified the rebuilt JAR during [#408](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/408) and checked it against the manual in [#409](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/409). The UC12 discharge succeeded for the seed patient P-0001 and the UC04 satisfaction survey still worked for APT-0004. The manual was updated to cover UC09 role assignment and saving a draft when RIS/PACS is off.

**Manual verification by Testing (07/12/2026).** Adam downloaded `radiodiagnostics-1.0.0.jar` (562,961 bytes; SHA-256 matched the [v1.0.0 release](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/releases/tag/v1.0.0) digest) into a clean folder and ran it on Windows with Eclipse Temurin OpenJDK 21.0.13+9 LTS. Result: **passed, 0 defects found**, exit code 0, empty stdout/stderr (no uncaught exceptions). `Back` returned to the right role menu from every screen tested:

| Role / flow | Verified checks |
|---|---|
| Sign-in (UC22) | Login screen opened cleanly; wrong password and inactive account `pnavarro` rejected; all four active seed accounts signed in, showed role-specific menus and logged out. |
| System administrator (`admin`) | System configuration (UC17) rejected a blank duration; Role management (UC18) showed the assigned role; Global Statistics (UC21) generated results. |
| Physician & patient (`mgarcia`) | Order Procedure (UC06) loaded a seeded order and rejected missing required fields; Diagnostic Reports (UC09) showed both empty states; My Order Metrics (UC11) generated results. |
| Admissions staff (`lmartin`) | Manage Appointments (UC13) showed seeded appointments and rejected a slot search without selection; Operational Reports (UC16) generated room occupancy figures; Discharge (UC12) marked `P-0001` inactive and set `APT-0001` to `CANCELLED`. |
| Patient (`jfernandez`) | Procedure History (UC03) and My Follow-ups (UC05) showed empty states; Satisfaction Survey (UC04) rejected missing ratings and saved the completed survey for `APT-0004` as `SRV-0001`; My Notifications (UC02) showed a sent reminder. |
