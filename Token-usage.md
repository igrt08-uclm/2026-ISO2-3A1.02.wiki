# Token usage

## What each column means

| Column | Meaning |
|---|---|
| **Iteration** | The iteration, by the dates in the table below. The iterations that share dates (It2 and It3, It4 and It5, It6 and It7) share one row. |
| **Models (% of output)** | The AI models used in that iteration, with the share of the output tokens written by each one. |
| **Calls** | How many answers the model gave: every time it replies or runs a tool counts as one call. |
| **New input** | What the model reads for the first time: our messages, the files it opens and the results of the commands it runs (input + cache creation). |
| **Cached input** | The conversation that the model reads again in every call (cache read). It is most of the volume and grows with long sessions, but in the Claude API it costs about a tenth of the new input. |
| **Output** | What the model writes: answers, code, documents and commands. It is the most expensive kind of token. |
| **Premium requests** | Only for GitHub Copilot, which keeps no local logs: the requests counted in the Copilot usage of each member's GitHub account. |

M = millions of tokens.

## About this page

The tokens that each member has used with AI agents, grouped by iteration ([D-043](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md)). They are compared with the estimate of D-026 (about 34.4 million input tokens and 1.6 million output tokens) in [[Planification]].

Each member adds their own section below, with the table made by their agent from the logs of their tool. The iterations that share dates (It2 and It3, It4 and It5, It6 and It7) cannot be separated.

| Iteration | Dates |
|---|---|
| It0 Plan | 11/10/2026 – 25/10/2026 |
| It1 C1 | 26/10/2026 – 07/11/2026 |
| It2 + It3 C2, C3 | 08/11/2026 – 15/11/2026 |
| It4 + It5 C4, C5 | 16/11/2026 – 22/11/2026 |
| It6 + It7 C6, C7 | 23/11/2026 – 29/11/2026 |
| It8 C3, C6 | 30/11/2026 – 06/12/2026 |

## How we reduced the tokens

- **We saw the problem.** When we counted the tokens from our logs (17/11/2026), each call re-read about 370,000 tokens of the conversation, and that re-reading was 97 % of all our tokens: we were burning them without noticing.
- **First rules.** One task per conversation and read only what is needed (D-045, [`agents/token-efficiency.md`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/agents/token-efficiency.md)).
- **Routing skill.** We then started to use a routing skill that chooses the model for each task: a strong model such as Opus orchestrates (plans, splits the work and checks the result) and a cheaper one such as Sonnet does the work.
- **Not measured yet.** We have not compared the tokens or the quality before and after the skill.

## 🏆 Hall of shame

> ### 🧮 Team counter: ≈ 4.95 billion tokens · ≈ $1,525 if it were the API · 0 € paid
> About 138 times the 36 M tokens estimated in D-026, using reported usage as of 8 December.

Ranked by total tokens (new input + cached input + output). Updated when someone joins the party.

*If it were the API*: what the same tokens would cost on the API of the company of each model, in US dollars per million tokens (standard rates of November 2026). We paid 0 €: Copilot comes with the UCLM licence and the other agents are personal licences (A3, D-034).

| Model | Input | Cache write (≈ 1.25 × input) | Cache read | Output |
|---|---:|---:|---:|---:|
| Opus 5.5 | $4 | $5 | $0.20 | $20 |
| Sonnet 5.5 | $2 | $2.50 | $0.10 | $10 |
| Fable 5.2 | $8 | $10 | $0.20 | $40 |
| Fable 5.1 | $10 | $12.50 | $0.25 | $50 |
| Sonnet 5 | $2 | $2.50 | $0.20 | $10 |
| Sonnet 4.6 | $3 | $3.75 | $0.30 | $15 |
| Haiku 5.5 | $0.10 | $0.125 | $0.01 | $0.50 |
| GPT-6.2 Astra | $8 | $10 | $0.40 | $40 |
| GPT-6.2 Sol | $2 | $2.50 | $0.10 | $10 |
| GPT-6 Luna | $0.10 | $0.125 | $0.01 | $0.50 |
| Gemini 4 Carbon | $2 | – | $0.10 | $10 |
| Gemini 4 Neon | $3 | – | $0.15 | $15 |
| Gemini 4 Hydrogen | $1.50 | – | $0.075 | $7.50 |
| Gemini 3.8 Flash | $0.75 | – | $0.075 | $3.75 |
| Gemini 3.5 Flash-Lite | $0.30 | – | $0.03 | $2.50 |

Sources, checked on 01/12/2026: [Claude](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing) and [Gemini](https://ai.google.dev/gemini-api/docs/pricing) price pages. OpenAI prices are for short contexts and Haiku 5.5 prices for prompts up to 100,000 tokens. From 01/12/2026 Gemini 4 Carbon costs $4, $0.20 and $20; the price of Gemini 3.8 Flash is introductory until 31/12/2026. Gemini has no cache write price in this table.

Each cost is calculated from the tables below, iteration by iteration, with the new input at the cache write price (the input price for Gemini); when an iteration mixes models, by their share of the output. `codex-auto-review` and the models that were not logged are not priced. Recalculated on 07/12/2026 using the rates above and the published tables, which are rounded.

| # | Member | Total | If it were the API | Title | Why |
|:---:|---|---:|---:|---|---|
| 🥇 | David | 1,699.77 M | ≈ $565 | 🔥 **The Token Furnace** | One conversation for more than a month, and then many more. The model re-reads about 300,000 tokens at a time, more than 4,600 times. The cached input alone is 15 times everything Rodrigo used. The planet thanks you. |
| 🥈 | Javier | 1,333.50 M | ≈ $301 | 🛒 **The Sonnet Discount Shopper** | Wrote most of the code of C1, C2 and C3 with 1,749 calls, then saw the bill coming and switched 90 % to Sonnet to save a few coins. 7 calls in It4: already on holiday mode. |
| 🥉 | Adam | 948.21 M | ≈ $308 | 🍿 **The Week Binger** | Quiet for a month, then 591 calls in the week of C2 and C3 (81 % of all the calls). Treats the AI like a Netflix series: all episodes in one go. |
| 4 | Denis | ≈ 377.38 M | ≈ $200 | 🧠 **The Amnesiac** | The cloud reset the chat so many times that the logs stop on 12/11 and the later rows are calculated from the work done. Officially fourth; in reality, nobody knows. Not even Denis. |
| 5 | Marcos | 285.41 M | ≈ $105 | 🐝 **The Swarm Commander** | Emerged from the shadows with 2,259 calls across Antigravity, Codex and T3 Code swarms to tame Visual Paradigm XML, migrate to PlantUML, design C5/C6/C4/C9 and review PRs. |
| 6 | Rodrigo | 106.46 M | ≈ $46 | 🦥 **Lazy Person / The Energy Saver Mode** | 528 calls in seven weeks. Either the code is written by hand like it is 1999, or someone is just asleep. Copilot has filed a missing person report. |
| 7 | Ignacio | ≈ 200 M (estimated) | $0 | 🆓 **The Freeloader** | The coordinator runs the project on free models and pays nothing. |
| **Σ** | **Team** | **≈ 4,950.73 M** | **≈ $1,525** | 🧮 **The Bill** | 4,750.73 M from the six usage tables, plus Ignacio's estimate of 200 M (not priced). |

## David

**Tool:** Claude Code and, since 24/11, Codex (personal licences, 0 € for the project, assumption A3). Minutes, wiki, decisions, reviews, requirements, diagrams and the testing repositories. Exact counts from the local session logs, up to 01/12/2026.

| Iteration | Models (% of output) | Calls | New input | Cached input | Output |
|---|---|---:|---:|---:|---:|
| Before It0 (09/10 – 10/10) | Opus 5.5 | 42 | 0.62 M | 8.91 M | 0.07 M |
| It0 Plan | Opus 5.5 (98 %), Sonnet 5.5 (2 %) | 511 | 9.70 M | 243.43 M | 0.63 M |
| It1 C1 | Opus 5.5 | 659 | 11.02 M | 302.02 M | 1.10 M |
| It2 + It3 C2, C3 | Opus 5.5 (84 %), Fable 5.2 (9 %), Fable 5.1 (7 %) | 762 | 8.51 M | 281.27 M | 0.74 M |
| It4 + It5 C4, C5 | Opus 5.5 | 742 | 3.91 M | 178.14 M | 0.59 M |
| It6 + It7 C6, C7 (until 29/11, Claude Code) | Sonnet 5.5 (65 %), Opus 5.5 (32 %), Sonnet 5 (3 %) | 1,234 | 5.54 M | 237.05 M | 1.14 M |
| It6 + It7 C6, C7 (24–29/11, Codex) | gpt-6.2-sol (90 %), codex-auto-review (10 %) | 272 | 1.39 M | 36.27 M | 0.07 M |
| It8 C3, C6 (30/11 – 01/12) | Sonnet 5.5 | 407 | 2.46 M | 119.33 M | 0.37 M |
| It8 C3, C6 (02/12 – 05/12, Claude Code; includes the work of It9 and It10) | Sonnet 5.5 (49 %), Haiku 5.5 (51 %) | 1,207 | 3.52 M | 231.32 M | 1.19 M |
| It8 C3, C6 (05/12, Codex) | gpt-6.2-sol | 143 | 0.39 M | 9.01 M | 0.05 M |
| **Total** | | **5,979** | **47.06 M** | **1,646.75 M** | **5.96 M** |

Counted on 05/12/2026 from the local logs of Claude Code (subagents and the sessions started that evening included). The Codex logs only record token counters from 05/12, so the Codex runs of 30/11 to 04/12 (mostly mechanical tasks) are not counted.

## Adam

**Tool:** Claude Code (personal licence, 0 € for the project, assumption A3) for test designs, reviews and prompts; Codex (ChatGPT) from 24/11 and Antigravity (Gemini Pro licence) from 29/11 for test designs, JUnit tests, merges, visual E-27 checks and wiki pages. Updated on 05/12/2026.

| Iteration | Models (% of output) | Calls | New input | Cached input | Output |
|---|---|---:|---:|---:|---:|
| It0 Plan | Opus 5.5 | 11 | 0.05 M | 0.87 M | 0.01 M |
| It1 C1 | Opus 5.5 | 81 | 0.71 M | 9.84 M | 0.10 M |
| It2 + It3 C2, C3 | Opus 5.5 | 591 | 6.75 M | 233.82 M | 0.52 M |
| It4 + It5 C4, C5 (until 17/11) | Opus 5.5 | 45 | 0.76 M | 18.52 M | 0.04 M |
| It4 + It5 C4, C5 (cloud, 23–25/11) | Opus 5.5 95.6 %, Haiku 5.5 4.4 % | 429 | 3.03 M | 161.79 M | 0.33 M |
| It4 + It5 C4, C5 (Codex, 24–25/11) | GPT-6.2 Astra 100 % | 182 | 0.13 M | 20.61 M | 0.04 M |
| It6 + It7 C6, C7 (cloud, 26–29/11) | Opus 5.5 99.5 %, Haiku 5.5 0.5 % | 451 | 1.84 M | 166.73 M | 0.24 M |
| It6 + It7 C6, C7 (Codex, 26–29/11) | GPT-6.2 Sol 67.8 %, GPT-6 Luna 18.6 %, GPT-6.2 Astra 13.6 % | 816 | 1.94 M | 66.52 M | 0.25 M |
| It6 + It7 C6, C7 (Antigravity, 29/11) | Gemini 4 Neon 54 %, Gemini 4 Hydrogen 39 %, Claude Sonnet 4.6 7 % | 222 | 1.16 M | 16.77 M | 0.16 M |
| It8 – It10 (Claude Code, 30/11 – 05/12, exact) | Opus 5.5 100 % | 166 | 0.71 M | 20.22 M | 0.13 M |
| It8 – It10 (Codex, 30/11 – 05/12, exact) | GPT-6.2 Sol 76.7 %, GPT-6.2 Astra 16.5 %, GPT-6 Luna 6.8 % | 1,314 | 3.54 M | 167.24 M | 0.36 M |
| It8 – It10 (Antigravity, 30/11 – 05/12, estimated chars/4) | Gemini 4 Neon 100 % | 831 | 0.72 M | 41.39 M | 0.37 M |
| **Total** | | **5,139** | **21.34 M** | **924.32 M** | **2.55 M** |

**Note:** the local logs of my laptop were lost when it was formatted during its repair, so the sessions run on it are not counted. During It1 most of the tests of UC22 were written by Javier with his agent (E-16), so those tokens are in his section. The cloud session of Milestone 3 only kept its logs from 23/11 to 25/11 (the container was restarted), so the work of 18–22/11 is not counted. The usage of Codex and Antigravity was counted by each tool from its own records.
## Rodrigo

**Tool:** not stated. Table counted by their agent and sent to David on 18/11/2026, the row of It6 + It7 on 23/11/2026 and the row of It8 on 30/11/2026 and the second row of It8 on 04/12/2026; added by David because Rodrigo could not push to the wiki.

| Iteration | Models (% of output) | Calls | New input | Cached input | Output |
|---|---|---:|---:|---:|---:|
| It0 Plan | Opus 5.5 | 13 | 0.04 M | 0.96 M | 0.01 M |
| It1 C1 | Opus 5.5 | 82 | 0.21 M | 12.50 M | 0.07 M |
| It2 + It3 C2, C3 | Opus 5.5 | 27 | 0.33 M | 5.86 M | 0.03 M |
| It4 + It5 C4, C5 (until 18/11) | Opus 5.5 | 98 | 1.67 M | 39.30 M | 0.10 M |
| It6 + It7 C6, C7 (until 23/11) | Opus 5.5 | 87 | 0.68 M | 19.68 M | 0.10 M |
| It8 C3, C6 (30/11) | Opus 5.5 | 142 | 0.28 M | 13.93 M | 0.08 M |
| Report through 04/12 (It8–It10 close) | Opus 5.5 (100 %) | 79 | 0.15 M | 10.42 M | 0.06 M |
| **Total** | | **528** | **3.36 M** | **102.65 M** | **0.45 M** |

The 4 December report contains 79 calls, 153,178 new input tokens, 10,420,329 cached input tokens and 62,995 output tokens. The row is included once. The report does not break the counts down by iteration.

## Javier

**Tool:** Claude Code. Implementation of the use cases and patches of C1, C2 and C3 (server and client), plans, issues and wiki. Counted on 29/11/2026 from the logs of Claude Code (subagents included).

| Iteration | Models (% of output) | Calls | New input | Cached input | Output |
|---|---|---:|---:|---:|---:|
| It0 Plan | Opus 5.5 | 68 | 0.21 M | 7.88 M | 0.04 M |
| It1 C1 | Opus 5.5 | 750 | 2.88 M | 256.09 M | 0.79 M |
| It2 + It3 C2, C3 | Sonnet 5.5 (90 %), Opus 5.5 (10 %) | 924 | 6.74 M | 327.92 M | 1.03 M |
| It4 + It5 C4, C5 | Sonnet 5.5 (61 %), Opus 5.5 (26 %), Haiku 5.5 (12 %) | 829 | 5.14 M | 196.31 M | 0.79 M |
| It6 + It7 C6, C7 | Sonnet 5.5 (63 %), Haiku 5.5 (35 %), Opus 5.5 (2 %) | 1,547 | 11.31 M | 303.03 M | 1.58 M |
| It8 C3, C6 | Sonnet 5.5 (61 %), Opus 5.5 (27 %), Haiku 5.5 (12 %) | 852 | 7.45 M | 203.66 M | 0.65 M |
| **Total** | | **4,970** | **33.73 M** | **1,294.90 M** | **4.87 M** |

It8 counted on 05/12/2026 (Claude Code 2.1.330); it includes the reviews of the It9 and It10 pull requests.

## Denis

**Tool:** Claude (claude.ai chat with Claude Code, personal account, 0 € for the project, assumption A3). Requirements table, Design estimate, design class diagrams of C1, C3 and C4, the whole C7 design (PR #225), the C3 discharge (PR #318), the whole C8 design (PR #367) and UC21 of C9 (PR #368), reviews, answers to the implementation questions and Git, Visual Paradigm and PlantUML help. Updated on 06/12/2026.

| Iteration | Models (% of output) | Calls | New input | Cached input | Output |
|---|---|---:|---:|---:|---:|
| Before It0 (07/10 – 10/10) | Opus 5.5 | 10 | 0.10 M | 1.02 M | 0.00 M |
| It0 Plan | Opus 5.5 | 26 | 0.47 M | 5.54 M | 0.03 M |
| It1 C1 | Opus 5.5 | 119 | 1.20 M | 42.40 M | 0.10 M |
| It2 + It3 C2, C3 | Opus 5.5 | 40 | 1.88 M | 15.81 M | 0.04 M |
| It4 + It5 C4, C5 | Opus 5.5 | ≈ 130 | ≈ 2.60 M | ≈ 46.00 M | ≈ 0.15 M |
| It6 + It7 C6, C7 | Opus 5.5 | ≈ 260 | ≈ 5.20 M | ≈ 91.00 M | ≈ 0.40 M |
| It8 – It11 C3, C8, C9 (30/11 – 06/12) | Opus 5.5 | ≈ 440 | ≈ 8.80 M | ≈ 154.00 M | ≈ 0.66 M |
| **Total** | | **≈ 1,025** | **≈ 20.25 M** | **≈ 355.76 M** | **≈ 1.37 M** |

**Note:** the cloud workspace of the chat was reset several times and its log stops on 12/11; the rows from 13/11 are calculated from the work done (C4, C7, C3 discharge, C8 and UC21 designs, PRs #225, #318, #336, #367 and #368) with my averages per call.

## Ignacio

**Tool:** DeepSeek (free API via `freellmapi`), 0 € for the project. Help with the theory assignment and some pull requests. Added by David on 17/11/2026.

These tools keep no logs that can be counted, so there is no table per iteration. His estimate is **about 200 M tokens** in total, not measured: about 1,270 calls — the 22 use case specifications and the requirements of each milestone, the 144 pull requests he reviewed or merged, the seven releases with their back-merges, `DECISIONS.md`, the board and the wiki, the Theory Assignment 1 and the T2 steps — at about 160,000 tokens per call, between the 126,000 of Marcos and the 185,000 of Adam. It is not priced because DeepSeek through `freellmapi` costs 0 €.

## Marcos

**Tool:** Antigravity and Codex (personal licences, 0 € for the project, assumption A3). Exact counts from local session logs. Task planning, Visual Paradigm cleanup, PlantUML migration, design class diagrams (C2, C4, C5, C6, C9), PR reviews and coordination. Updated on 08/12/2026.

| Iteration | Models (% of output) | Calls | New input | Cached input | Output |
|---|---|---:|---:|---:|---:|
| It0 Plan | – | 0 | 0.00 M | 0.00 M | 0.00 M |
| It1 C1 | – | 0 | 0.00 M | 0.00 M | 0.00 M |
| It2 + It3 C2, C3 | unknown (51 %), Gemini 4 Hydrogen (49 %) | 341 | 2.38 M | 38.47 M | 0.40 M |
| It4 + It5 C4, C5 | Gemini 4 Neon (55 %), Gemini 4 Hydrogen (41 %), Gemini 3.8 Flash (3 %), unknown (1 %) | 421 | 7.03 M | 65.43 M | 0.74 M |
| It6 + It7 C6, C7 | Gemini 4 Neon (72 %), Gemini 4 Hydrogen (18 %), Gemini 4 Carbon (6 %), GPT-6.2 Sol (2 %), Gemini 3.5 Flash-Lite (2 %) | 878 | 7.18 M | 90.26 M | 0.86 M |
| It8 – It10 C3, C4, C6, C8, C9 | Gemini 4 Neon (84 %), GPT-6.2 Sol (15 %), GPT-6.2 Astra (1 %) | 473 | 2.58 M | 55.75 M | 0.32 M |
| It11 Transition | Gemini 4 Neon (89 %), Gemini 4 Hydrogen (8 %), GPT-6.2 Astra (3 %) | 146 | 0.83 M | 13.06 M | 0.12 M |
| **Total** | | **2,259** | **20.00 M** | **262.97 M** | **2.44 M** |
