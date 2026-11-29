# Test Reports (S.04.02)

Published for lab session S.04.02 (issue #258, agreed in Meeting 10).

| | |
|---|---|
| **Date** | 29/11/2026 |
| **Branch** | `feature/test-reports` |
| **Commit** | `c630a0f` |
| **Command** | `mvn -B -ntp clean verify site` |
| **Result** | `BUILD SUCCESS` |

## Generated reports per module

For every module (`common`, `server/c1-access`..`c5-appointments`, `client/c1-access`..`c5-appointments`):

- **Surefire test report:** `<module>/target/site/surefire-report.html` (generated from `<module>/target/surefire-reports/` via `maven-surefire-report-plugin:3.2.5:report-only`)
- **JaCoCo coverage report:** `<module>/target/site/jacoco/index.html` (generated via `jacoco-maven-plugin:0.8.14:report`)

> **Coverage gate (D-033):** The Maven build fails automatically if any module drops below **80 %** line coverage or **70 %** branch coverage.

## Results by module

| Module | Tests | Failures | Errors | Skipped | Line coverage | Branch coverage |
|---|---:|---:|---:|---:|---:|---:|
| `common` | 65 | 0 | 0 | 0 | 86.7% (301/347) | 83.3% (15/18) |
| `server/c1-access` | 197 | 0 | 0 | 0 | 100.0% (222/222) | 99.0% (97/98) |
| `server/c2-configuration` | 208 | 0 | 0 | 0 | 100.0% (292/292) | 97.1% (200/206) |
| `server/c3-patients` | 165 | 0 | 0 | 0 | 100.0% (138/138) | 100.0% (90/90) |
| `server/c4-orders` | 167 | 0 | 0 | 0 | 98.4% (188/191) | 100.0% (90/90) |
| `server/c5-appointments` | 227 | 0 | 0 | 0 | 98.7% (532/539) | 98.9% (281/284) |
| `client/c1-access` | 122 | 0 | 0 | 0 | 83.6% (510/610) | 86.4% (95/110) |
| `client/c2-configuration` | 124 | 0 | 0 | 0 | 98.6% (922/935) | 93.8% (378/403) |
| `client/c3-patients` | 112 | 0 | 0 | 0 | 97.4% (302/310) | 95.0% (132/139) |
| `client/c4-orders` | 115 | 0 | 0 | 0 | 100.0% (629/629) | 98.8% (158/160) |
| `client/c5-appointments` | 94 | 0 | 0 | 0 | 95.5% (799/837) | 86.0% (148/172) |
| **Total** | **1596** | **0** | **0** | **0** | **95.7% (4835/5050)** | **95.1% (1684/1770)** |
