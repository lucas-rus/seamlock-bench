# Seamlock Teams `v0.3.27` (core `v0.4.52`): 18 agents, three people per project

**Date:** December 24, 2026
**Model:** `opencode-go/deepseek-v4.1-flash`, OpenCode CLI
**Status:** Seamlock runs complete (n = 3 per project). Integrator runs on the same machine and day are in progress: one Full-Stack run so far.

## Results

| Project | Run | Passed | Wall time | Total tokens | Uncached input | Steps |
|---|---:|---:|---:|---:|---:|---:|
| **CommonMark** (12 agents) | 1 | 652/652 | 9.3 min | 9.12M | 730k | 229 |
| | 2 | 652/652 | 10.4 min | 10.14M | 633k | 243 |
| | 3 | 652/652 | 12.1 min | 12.22M | 702k | 287 |
| | **Mean** | **652/652** | **10.6 min** | **10.49M** | **689k** | **253** |
| **Full-Stack** (6 agents) | 1 | 30/30 | 12.5 min | 4.26M | 348k | 156 |
| | 2 | 30/30 | 5.6 min | 3.31M | 197k | 129 |
| | 3 | 30/30 | 6.7 min | 3.71M | 243k | 122 |
| | **Mean** | **30/30** | **8.3 min** | **3.76M** | **262k** | **136** |

## Compared with `parallel-integrator` (same model)

| Project | Condition | Passed | Wall time | Total tokens |
|---|---|---:|---:|---:|
| **CommonMark** | Seamlock Teams (n = 3) | 652/652 | 10.6 min | 10.49M |
| | Integrator, [December 16](../v0441-multimodel/report.md) (n = 3) | 652/652 | 22.3 min | 14.19M |
| **Full-Stack** | Seamlock Teams (n = 3) | 30/30 in every run | 8.3 min | 3.76M |
| | Integrator, [December 16](../v0441-multimodel/report.md) (n = 3) | 28.3/30 | 13.5 min | 2.19M |
| | Integrator, same machine and day (n = 1 so far) | 27/30 | **5.3 min** | not yet counted |

What this does and does not show:

- Every Seamlock run passed every test.
- **The December 16 runs are not a controlled comparison.** They ran on another day and in a different setup, so part of the time difference may come from that or from how fast the model answered. The first integrator run made under today's conditions was much faster than the December 16 mean, and faster than every Seamlock run here, but failed 3 of 30 tests. Treat the speed difference as unsettled until the same-day runs are complete.
- **On Full-Stack, Seamlock Teams used more tokens** than the December 16 integrator mean, and more than core `v0.4.41` (1.54M).

## Setup

- Each project was built by a team of three: 3 people × 4 agents on CommonMark, 3 people × 2 agents on Full-Stack. Every person had their own clone, connected through one coordinator on the same machine.
- Both projects ran at the same time (18 agents) on one 16-core Windows PC, in Ubuntu 24.04 under WSL 2 with a 12 GB memory limit, with the working files in memory.
- In every Seamlock run, one person per project "closes the laptop" for 45 seconds: all their programs are suspended. This time is included. Integrator runs have no such pause.
- Wall time runs from the start to the integrated result. Token totals include cache reads.
- The tickets, scaffolds and evaluators are the ones in this repository.

## Differences between the three Seamlock runs

The runs did not all use the same build:

- **Run 1** used a build from shortly before the release. In Full-Stack, two agents had finished but had left a search of the whole disk running in the background. Seamlock waited five minutes for each, which is why the run took 12.5 minutes. It is kept in the mean.
- **Run 2** used a build with that fixed: a leftover command is stopped after 30 seconds. It differs from the release only in the wording of one Windows message.
- **Run 3** used the released `v0.3.27` client.

Data: [`seamlock-results.jsonl`](seamlock-results.jsonl), [`integrator-results.jsonl`](integrator-results.jsonl).
