# Seamlock `v0.4.0` vs. Cork `0.1.0` Head-to-Head Report

**Model:** `opencode-go/deepseek-v4.1-flash` via OpenCode 2.x  
**Seamlock build:** `v0.4.0` (`b3f7062`, `--mode enforce --regions --trim-outputs`)  
**Cork build:** `cork 0.1.0` (`aa1061e`, `corkcli/cork`, local server on `127.0.0.1:47600`, `UserPromptSubmit` briefing + `PreToolUse` gate + `PostToolUse` report + integrator fallback for conflicted branches)

---

## 1. Polyglot Full-Stack Sprint (`projects/fullstack`, 6 Parallel Agents, 30 Live E2E Tests)

| Metric | Cork `0.1.0` (+ Integrator) | **Seamlock `v0.4.0`** | Delta |
|---|---:|---:|---|
| **Live E2E Tests Passed** | `27/30` *(3 cross-layer failures)* | **`30/30` (100%)** | **+3 tests** |
| **Raw Merge Conflicts** | `5 / 6` branches conflicted | **`0 / 6`** | **Eliminated** |
| **Wall Time** | `13.1 min` (`788.4s`) | **`10.9 min` (`651.4s`)** | **-17% faster (-2.2 min)** |
| **Total LLM Steps** | `234` (`169` team + `65` integrator) | **`167`** | **-29% fewer calls** |
| **Total Tokens** | `13.94M` (`10.52M` team + `3.42M` int) | **`6.18M`** | **-56% fewer tokens (2.25× less)** |
| **Billable Fresh Input** | `620K` (`533K` + `86K`) | **`334K`** | **-46% less billable input** |
| **RQ3 Serialisation** | — | **`1.0%`** (`27.3s` blocked) | — |
| **RQ4 Notice Precision** | — | **`100.0%` (`35/35`)** | — |

---

## 2. CommonMark (`projects/commonmark`, 12 Parallel Agents, 652 Official Spec Examples)

| Metric | Cork `0.1.0` (+ Integrator) | **Seamlock `v0.4.0`** | Delta |
|---|---:|---:|---|
| **Spec Examples Passed** | `652/652` *(after 44-step integrator)* | **`652/652` (0 integrator)** | Same (`100%`) |
| **Raw Merge Conflicts** | `8 / 12` branches conflicted | **`0 / 12`** | **Eliminated** |
| **Wall Time** | `23.1 min` (`1388.8s`) | `25.8 min` *(`v0.3.6` mean `23.1 min`)* | Tied (`~23–25 min`) |
| **Total Tokens** | `37.84M` (`34.95M` team + `2.89M` int) | **`37.17M`** | **-667K fewer tokens** |
| **Billable Fresh Input** | `1.257M` (`1.156M` + `0.102M`) | **`1.003M`** | **-20.2% less billable input** |
| **RQ3 Serialisation** | — | **`2.5%`** (`372.4s` blocked) | — |
| **RQ4 Notice Precision** | — | **`100.0%` (`113/113`)** | — |
| **Deliver Latency** | — | **`0.541s`** | — |
