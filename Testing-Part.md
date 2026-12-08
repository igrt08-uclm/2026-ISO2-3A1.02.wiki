# Testing Part

Second theoretical exercise (T2) and second part of the lab project. Each subgroup implements one program, designs the test cases of another one and implements in JUnit the tests of a third one, so nobody tests their own code. Deadline: **15 December 2026** (#155).

## Problems and repositories

| Problem | Repository | Step 1 – Program | Step 2 – Test design | Step 3 – JUnit tests | Test design PDF |
|---|---|---|---|---|---|
| P1 · Parking | [ISO2-2026-Grupo3A102-Testing-P1](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1) · [wiki](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/wiki) | Pair 1 (#156) | Pair 2 (#157) | Pair 3 (#158) | [ISO2-2026-Grupo3A102-Testing-P1.pdf](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/blob/develop/ISO2-2026-Grupo3A102-Testing-P1.pdf) |
| P2 · Scholarships | [ISO2-2026-Grupo3A102-Testing-P2](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2) · [wiki](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/wiki) | Pair 2 (#159) | Pair 3 (#160) | Pair 1 (#161) | [ISO2-2026-Grupo3A102-Testing-P2.pdf](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/ISO2-2026-Grupo3A102-Testing-P2.pdf) |
| P3 · Irrigation | [ISO2-2026-Grupo3A102-Testing-P3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3) · [wiki](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/wiki) | Pair 3 (#162) | Pair 1 (#163) | Pair 2 (#164) | [ISO2-2026-Grupo3A102-Testing-P3.pdf](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/develop/ISO2-2026-Grupo3A102-Testing-P3.pdf) |

## Subgroups

| Subgroup | Members (GitHub username) |
|---|---|
| Pair 1 | Marcos Loro Carrasco (`MarcosLorCar`), Ignacio Romero Torres (`igrt08-uclm`) |
| Pair 2 | Adam Gouram El Bouhali (`AdamGouram`), Javier Villanueva Crespo (`JavierVilla5`) |
| Pair 3 | Denis-Alexandru Ionescu Telibasa (`DenisIonescu`), Rodrigo Muñoz Martín (`RodrigoMunozMartin`), David Calzado Olmo (`DavidCOAlmagro`) |

## Task division by problem

| Problem | Step 1 – Program | Step 2 – Test design | Step 3 – JUnit tests |
|---|---|---|---|
| P1 · Parking | **Pair 1:** Marcos Loro Carrasco (`MarcosLorCar`), Ignacio Romero Torres (`igrt08-uclm`) | **Pair 2:** Adam Gouram El Bouhali (`AdamGouram`), Javier Villanueva Crespo (`JavierVilla5`) | **Pair 3:** Denis-Alexandru Ionescu Telibasa (`DenisIonescu`), Rodrigo Muñoz Martín (`RodrigoMunozMartin`), David Calzado Olmo (`DavidCOAlmagro`) |
| P2 · Scholarships | **Pair 2:** Adam Gouram El Bouhali (`AdamGouram`), Javier Villanueva Crespo (`JavierVilla5`) | **Pair 3:** Denis-Alexandru Ionescu Telibasa (`DenisIonescu`), Rodrigo Muñoz Martín (`RodrigoMunozMartin`), David Calzado Olmo (`DavidCOAlmagro`) | **Pair 1:** Marcos Loro Carrasco (`MarcosLorCar`), Ignacio Romero Torres (`igrt08-uclm`) |
| P3 · Irrigation | **Pair 3:** Denis-Alexandru Ionescu Telibasa (`DenisIonescu`), Rodrigo Muñoz Martín (`RodrigoMunozMartin`), David Calzado Olmo (`DavidCOAlmagro`) | **Pair 1:** Marcos Loro Carrasco (`MarcosLorCar`), Ignacio Romero Torres (`igrt08-uclm`) | **Pair 2:** Adam Gouram El Bouhali (`AdamGouram`), Javier Villanueva Crespo (`JavierVilla5`) |

## AI usage in the Testing Part

All AI tools used in the testing repositories are cloud-hosted services, so their quantization is **not disclosed** by the providers. Every generated artifact (code, test tables, and JUnit tests) was reviewed and verified manually with Maven, Surefire, and JaCoCo before merging.

| Member | Tool | Model(s) | Quantization | Where used | Purpose |
|---|---|---|---|---|---|
| Marcos Loro Carrasco (`MarcosLorCar`) | Antigravity, Codex | Cloud Gemini models (Gemini 4 Neon / Hydrogen); GPT-6.2 Astra (Codex) | Not disclosed | P1 (Step 1), P3 (Step 2), P2 (Step 3) | Drafting the P1 Parking program structure, CLI, and release reviews; completing the P3 test design (TW.02.01); reviewing Step 3 JUnit test pull requests (`#30`, `#31`) for P2 |
| Ignacio Romero Torres (`igrt08-uclm`) | Mainly manual; DeepSeek via `freellmapi` when assisted | DeepSeek (free API via `freellmapi`) | Not disclosed | P1 (Step 1), P3 (Step 2), P2 (Step 3) | Manual implementation and test design, using `freellmapi` occasionally to draft and check test cases and PRs |
| Adam Gouram El Bouhali (`AdamGouram`) | Claude Code, Codex, Antigravity | Cloud Claude models (Opus 5.5 / Sonnet 5.5); GPT-6.2-sol (Codex); Gemini 4 Neon (Antigravity) | Not disclosed | P2 (Step 1), P1 (Step 2), P3 (Step 3) | Implementing P2 Scholarships, designing P1 test tables and PDF, and writing JUnit tests for P3 |
| Javier Villanueva Crespo (`JavierVilla5`) | Claude Code | Cloud Claude models (Opus 5.5 / Sonnet 5.5 / Haiku 5.5) | Not disclosed | P2 (Step 1), P1 (Step 2), P3 (Step 3) | Implementing P2 Scholarships, designing P1 test cases, and writing JUnit tests for P3 |
| Denis-Alexandru Ionescu Telibasa (`DenisIonescu`) | Claude (claude.ai chat with Claude Code) | Claude Opus 5.5 (cloud) | Not disclosed | P3 (Step 1) | Implementing the console of P3 Irrigation (T3): reading the conditions, showing the recommendation, rejecting 24:00 and making the JAR runnable with `java -jar` |
| Rodrigo Muñoz Martín (`RodrigoMunozMartin`) | Claude Code | Cloud Claude models (Opus 5.5) | Not disclosed | P3 (Step 1, PDF reviews); P2 and P1 (follow-up only) | Writing the P3 irrigation rules and reviewing the P3 test design PDF; only follow-up of the Pair 3 work in P2 and P1 |
| David Calzado Olmo (`DavidCOAlmagro`) | Claude Code, Codex | Cloud Claude models (Opus 5.5 / Sonnet 5.5 / Haiku 5.5); GPT-6.2-sol (Codex) | Not disclosed | P3 (Step 1), P2 (Step 2), P1 (Step 3) | Implementing P3 Irrigation, designing P2 test tables and PDF, writing P1 JUnit tests, and building the T2 PDFs; Codex for supporting tasks and review of the T2 documents |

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
