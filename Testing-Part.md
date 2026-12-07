# Testing Part

Second theoretical exercise (T2) and second part of the lab project. Each subgroup implements one program, designs the test cases of another one and implements in JUnit the tests of a third one, so nobody tests their own code. Deadline: **15 December 2026** (#155).

## Problems and repositories

| Problem | Repository | Step 1 – Program | Step 2 – Test design | Step 3 – JUnit tests | Test design PDF |
|---|---|---|---|---|---|
| P1 · Parking | [ISO2-2026-Grupo3A102-Testing-P1](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1) · [wiki](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/wiki) | Pair 1 (#156) | Pair 2 (#157) | Pair 3 (#158) | [ISO2-2026-Grupo3A102-Testing-P1.pdf](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/blob/develop/ISO2-2026-Grupo3A102-Testing-P1.pdf) |
| P2 · Scholarships | [ISO2-2026-Grupo3A102-Testing-P2](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2) · [wiki](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/wiki) | Pair 2 (#159) | Pair 3 (#160) | Pair 1 (#161) | [ISO2-2026-Grupo3A102-Testing-P2.pdf](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/ISO2-2026-Grupo3A102-Testing-P2.pdf) |
| P3 · Irrigation | [ISO2-2026-Grupo3A102-Testing-P3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3) · [wiki](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/wiki) | Pair 3 (#162) | Pair 1 (#163) | Pair 2 (#164) | [ISO2-2026-Grupo3A102-Testing-P3.pdf](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/develop/ISO2-2026-Grupo3A102-Testing-P3.pdf) |

## Subgroups

| Subgroup | Members |
|---|---|
| Pair 1 | Marcos Loro Carrasco, Ignacio Romero Torres |
| Pair 2 | Adam Gouram El Bouhali, Javier Villanueva Crespo |
| Pair 3 | Denis-Alexandru Ionescu Telibasa, Rodrigo Muñoz Martín, David Calzado Olmo |

## How we work

- For each problem: program (Step 1) → test design (Step 2) → JUnit tests (Step 3). Each step starts when the previous one is finished.
- The program is on the `develop` branch of its repository; the tests of Step 3 go on a `hotfix` branch created from `develop`.
- Coverage of at least 80 % with JaCoCo, including the business logic methods; the Surefire and JaCoCo reports go in the wiki of each repository.
- The coordinator submitted one ZIP with the three regenerated PDFs to the Virtual Campus ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166#issuecomment-7463605914)). Repository copies are updated through their own pull requests, including [P1 #20](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/20) and [P3 #34](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/34).

## Maintenance

The second part of the lab project also covers maintenance (#308).

- [Maintenance plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/maintenance-plan.md) (merged in [#322](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/322) on 1 December).
- [Testing plan](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/doc/testing/testing-plan.md) (merged in [#333](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/333) on 1 December).
- Maintenance report with PMD and SpotBugs (#323): `mvn -Pmaintenance clean verify`.
- Preventive maintenance ([#325](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/325), 1 December 2026): SpotBugs findings from 50 to 0, PMD from 4 to 2 and duplicated blocks from 11 to 1 (the one of C6 was removed on 5 December, see [[Quality and maintenance]]).
