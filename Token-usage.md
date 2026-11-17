# Token usage

## What each column means

| Column | Meaning |
|---|---|
| **Iteration** | The iteration, by the dates in the table below. The iterations that share dates (It2 and It3, It4 and It5) share one row. |
| **Models (% of output)** | The AI models used in that iteration, with the share of the output tokens written by each one. |
| **Calls** | How many answers the model gave: every time it replies or runs a tool counts as one call. |
| **New input** | What the model reads for the first time: our messages, the files it opens and the results of the commands it runs (input + cache creation). |
| **Cached input** | The conversation that the model reads again in every call (cache read). It is most of the volume and grows with long sessions, but in the Claude API it costs about a tenth of the new input. |
| **Output** | What the model writes: answers, code, documents and commands. It is the most expensive kind of token. |
| **Premium requests** | Only for GitHub Copilot, which keeps no local logs: the requests counted in the Copilot usage of each member's GitHub account. |

M = millions of tokens.

## About this page

The tokens that each member has used with AI agents, grouped by iteration ([D-043](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/blob/develop/DECISIONS.md)). They are compared with the estimate of D-026 (about 34.4 million input tokens and 1.6 million output tokens) in [[Planification]].

Each member adds their own section below, with the table made by their agent from the logs of their tool. The iterations that share dates (It2 and It3, It4 and It5) cannot be separated.

| Iteration | Dates |
|---|---|
| It0 Plan | 11/10/2026 – 25/10/2026 |
| It1 C1 | 26/10/2026 – 07/11/2026 |
| It2 + It3 C2, C3 | 08/11/2026 – 15/11/2026 |
| It4 + It5 C4, C5 | 16/11/2026 – 22/11/2026 |

## David

**Tool:** Claude Code (personal licence, 0 € for the project, assumption A3). Minutes, wiki, decisions, reviews, requirements and diagrams. Counted on 17/11/2026.

| Iteration | Models (% of output) | Calls | New input | Cached input | Output |
|---|---|---:|---:|---:|---:|
| Before It0 (09/10 – 10/10) | Opus 5.5 | 42 | 0.62 M | 8.91 M | 0.07 M |
| It0 Plan | Opus 5.5 (98 %), Sonnet 5.5 (2 %) | 511 | 9.70 M | 243.43 M | 0.63 M |
| It1 C1 | Opus 5.5 | 659 | 11.02 M | 302.02 M | 1.10 M |
| It2 + It3 C2, C3 | Opus 5.5 (84 %), Fable 5.2 (9 %), Fable 5.1 (7 %) | 762 | 8.51 M | 281.27 M | 0.74 M |
| It4 + It5 C4, C5 (until 17/11) | Opus 5.5 | 314 | 1.19 M | 104.43 M | 0.25 M |
| **Total** | | **2,288** | **31.04 M** | **940.06 M** | **2.80 M** |
