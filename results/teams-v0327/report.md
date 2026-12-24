# Seamlock Teams `v0.3.27` (core `v0.4.52`): 18 agents, three people per project

**Date:** December 24, 2026
**Model:** `opencode-go/deepseek-v4.1-flash`, OpenCode CLI
**Runs:** 3 per project and condition (one Full-Stack run is left out of the mean, see below), all on the same machine, day and model.

## Summary

| Project | Condition | Passed | Mean time | Mean total tokens |
|---|---|---:|---:|---:|
| **CommonMark** (12 agents) | **Seamlock Teams** | 652/652 in every run | **10.6 min** | **10.5M** |
| | `parallel-integrator` | 652/652 in every run | 15.4 min | 15.0M |
| **Full-Stack** (6 agents) | **Seamlock Teams** (n = 2, without run 1) | **30/30 in every run** | 6.2 min | 3.5M |
| | `parallel-integrator` | 27, 30 and 30 of 30 | **5.2 min** | **2.4M** |

- **CommonMark, 12 agents:** Seamlock Teams took 31% less time and used 30% fewer tokens, with the same test result.
- **Full-Stack, 6 agents:** the integrator was faster and used fewer tokens. Seamlock's mean leaves out run 1 (12.5 min), which hit a waiting bug that was fixed before the release; with it, the mean is 8.3 min and 3.8M tokens. One of its three runs failed 3 tests; no Seamlock run failed any.
- With three runs per condition these are indications, not statistically firm results. On CommonMark the ranges overlap: Seamlock 9.3 to 12.1 min, integrator 11.1 to 18.9 min.
- The integrator was much faster here than in the [December 16 study](../v0441-multimodel/report.md) (22.3 and 13.5 min), so times from different days should not be compared.

## Seamlock Teams, each run

| Project | Run | Passed | Wall time | Total tokens | Uncached input | Steps |
|---|---:|---:|---:|---:|---:|---:|
| **CommonMark** (12 agents) | 1 | 652/652 | 9.3 min | 9.12M | 730k | 229 |
| | 2 | 652/652 | 10.4 min | 10.14M | 633k | 243 |
| | 3 | 652/652 | 12.1 min | 12.22M | 702k | 287 |
| | **Mean** | **652/652** | **10.6 min** | **10.49M** | **689k** | **253** |
| **Full-Stack** (6 agents) | 1 (before the fix, not in the mean) | 30/30 | 12.5 min | 4.26M | 348k | 156 |
| | 2 | 30/30 | 5.6 min | 3.31M | 197k | 129 |
| | 3 | 30/30 | 6.7 min | 3.71M | 243k | 122 |
| | **Mean of runs 2 and 3** | **30/30** | **6.2 min** | **3.51M** | **220k** | **126** |

## `parallel-integrator`, each run

| Project | Run | Passed | Wall time | Total tokens | Uncached input | Steps | Conflicts to resolve |
|---|---:|---:|---:|---:|---:|---:|---:|
| **CommonMark** (12 agents) | 1 | 652/652 | 11.1 min | 14.49M | 683k | 300 | 10 |
| | 2 | 652/652 | 18.9 min | 14.78M | 1022k | 265 | 9 |
| | 3 | 652/652 | 16.1 min | 15.58M | 934k | 263 | 9 |
| | **Mean** | **652/652** | **15.4 min** | **14.95M** | **880k** | **276** | **9.3** |
| **Full-Stack** (6 agents) | 1 | 27/30 | 5.3 min | 2.62M | 169k | 79 | 5 |
| | 2 | 30/30 | 5.8 min | 2.47M | 149k | 78 | 5 |
| | 3 | 30/30 | 4.3 min | 2.20M | 185k | 84 | 5 |
| | **Mean** | **29/30** | **5.2 min** | **2.43M** | **168k** | **80** | **5.0** |

## Setup

- Each project was built by a team of three: 3 people × 4 agents on CommonMark, 3 people × 2 agents on Full-Stack. Every person had their own clone, connected through one coordinator on the same machine.
- Both projects ran at the same time (18 agents) on one 16-core Windows PC, in Ubuntu 24.04 under WSL 2 with a 12 GB memory limit, with the working files in memory.
- In every Seamlock run, one person per project "closes the laptop" for 45 seconds: all their programs are suspended. This time is included. Integrator runs have no such pause. They used `bench/run.py` and `bench/run_fullstack.py`, also with both projects at the same time, after the Seamlock runs.
- Wall time runs from the start to the integrated result. Token totals include cache reads.
- The tickets, scaffolds and evaluators are the ones in this repository.

## Differences between the three Seamlock runs

The runs did not all use the same build:

- **Run 1** used a build from shortly before the release. In Full-Stack, two agents had finished but had left a search of the whole disk running in the background. Seamlock waited five minutes for each, which is why the run took 12.5 minutes. It is listed above but not in the mean.
- **Run 2** used a build with that fixed: a leftover command is stopped after 30 seconds. It differs from the release only in the wording of one Windows message.
- **Run 3** used the released `v0.3.27` client.

Data: [`seamlock-results.jsonl`](seamlock-results.jsonl), [`integrator-results.jsonl`](integrator-results.jsonl), [`integrator-tokens.jsonl`](integrator-tokens.jsonl).
