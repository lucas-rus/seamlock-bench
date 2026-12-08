# Sequential baseline on `hy4-flash` (`hy4-seq`)

One agent implements the 12 CommonMark tickets one after another, each starting from the previous result (`bench/run.py --condition sequential`), on `opencode-go/hy4-flash`: the same model as the Seamlock runs in [`hy4-ablations`](../hy4-ablations/report.md). Run on 2026-12-08. Three rounds were planned; the third was stopped early by the authors after two runs agreed, and is not counted.

| Run | Passed | Integration loss | Time (min) | Tokens (M) | List cost |
|---|---|---|---|---|---|
| 11 | 652/652 | 0 | 65.6 | 38.4 | $0.31 |
| 12 | 652/652 | 0 | 60.6 | 30.1 | $0.28 |
| **Mean** | **652/652** | **0** | **63.1** | **34.2** | **$0.29** |

Cost uses Hy4 Flash list rates ($0.070/1M fresh input, $0.003/1M cache read, $0.281/1M output + reasoning), from `tokens.jsonl` (`bench/tokens.py`).

**Comparison:** full Seamlock (`parallel-regions`) on the same model took 16.3 min on average (n = 3, [`hy4-ablations`](../hy4-ablations/report.md)), so the sequential agent was **3.9× slower** for the same 652/652 result. The two studies ran at different times, and n is small (2 and 3), so treat the ratio as descriptive. The earlier `hy4m` study (`hy4-flash-free`, n = 5 each, interleaved) measured 65.1 min sequential against 20.8 min for the Seamlock version of that time (3.1×).
