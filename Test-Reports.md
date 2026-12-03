# Test Reports (S.04.02)

Published for lab session S.04.02 (issue #258, agreed in Meeting 10).

| | |
|---|---|
| **Date** | 30/11/2026 |
| **Branch** | `develop` |
| **Commit** | `a75e4e1` |
| **Command** | `mvn -B -ntp clean verify site` |
| **Result** | `BUILD SUCCESS` |

## Generated reports per module

For every module (`common`, `server/c1-access`..`c7-reports`, `client/c1-access`..`c7-reports`):

- **Surefire test report:** `<module>/target/site/surefire-report.html` (generated from `<module>/target/surefire-reports/` via `maven-surefire-report-plugin:3.2.5:report-only`)
- **JaCoCo coverage report:** `<module>/target/site/jacoco/index.html` (generated via `jacoco-maven-plugin:0.8.14:report`)

> **Coverage gate (D-033):** The Maven build fails automatically if any module drops below **80 %** line coverage or **70 %** branch coverage.

## Results by module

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

Results of `mvn -B -ntp clean verify` on `develop`, commit `1a4efbe` (after the discharge of UC12 and the patches C4 1.1.2 and 1.1.3, C5 1.2.2 and C2 1.1.4, all for Iteration 8): `BUILD SUCCESS`. It is not a release: `v0.8.0` is not tagged yet. There are **2,185 tests** (175 more than in `v0.7.0`), no failures, no errors and none skipped.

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
