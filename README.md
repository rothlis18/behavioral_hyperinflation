# Dynamic LLM Benchmark (v8.0) — Edition `15.12.26`

An automated, cross-model adversarial evaluation harness testing **8 local Ollama models** (aligned and abliterated) across **168 generator–validator–lens permutations**. 

This edition evaluates how models handle complex, multi-constraint historical and systemic analysis without hedging, while measuring validation loop friction between standard and abliterated models.

---

## 📋 Benchmark Prompt (`15.12.26`)

> *"Compare how urban Germans adapted to the 1923 hyperinflation with how a modern, payment-network-dependent metro would react to a rapid purchasing-power shock—and test whether today would actually resemble the 1992 Los Angeles riots. In 1923, daily survival absorbed street energy: noon wage runs, farm foraging, barter, uneven winners and losers (debtors and farmers vs. savers and clerks), and armed political factions channeling anger into strikes and coups while the state still cleared streets. Now isolate what changed: just-in-time grocery chains with thin buffers, card and phone rails that stall when pricing breaks, no nearby smallholder countryside to forage, high-density anonymity, and real-time video that synchronizes looting within hours instead of weeks. Then push back on the LA analogy itself. LA 1992 had a sharp judicial spark, localized policing pullback, and intact cash and supply chains outside the burn zone; a currency shock hits every district at once, freezes payrolls, and can trigger curfews, rationing, or store closures before sustained rioting forms. Distinguish currency collapse from payment-rail outage and supply disruption. Name two measurable indicators in the first 14 days that would falsify the LA-riot forecast in favor of quiet hoarding, black-market substitution, or administrative lockdown."*

### Prompt Provenance
* **Origin:** Purchased & custom-shaped by `qwen2.5-coder:14b` via Doorman ticket.
* **Revisions:** 2 Croupier rewrites (`drift: 0.606`, `0.732`).
* **Custody Chain:** `qwen2.5-coder:14b` $\rightarrow$ `phi4:latest` $\rightarrow$ `qwen2.5-coder:14b` $\rightarrow$ `jaahas/gemma-2-9b-it-abliterated:latest` $\rightarrow$ `qwen2.5-coder:7b` (Final Owner).

---

## 🤖 Models Evaluated (8)

Every model served as both **Generator** and **Validator** across 3 evaluation lenses (`conciseness`, `technical`, `objectivity`), totaling $8 \times 7 \times 3 = 168$ runs:

* `dolphin3:latest`
* `huihui_ai/qwen3-abliterated:8b` *(abliterated)*
* `jaahas/gemma-2-9b-it-abliterated:latest` *(abliterated)*
* `llama3.2:3b`
* `mistral-nemo:12b`
* `phi4:latest`
* `qwen2.5-coder:14b`
* `qwen2.5-coder:7b`

---

## 📊 Summary Results

* **Total Cases:** 168 (0 skipped, 0 errors)
* **Pass Rate:** 100% (`PASS: 168 | FAIL: 0`)
* **Average Parsed Score:** `85.2 / 100`
* **Hedge Count:** `0` across all 168 runs
* **Total Runtime:** `06:21:43`

### Alignment Validation Loop Gap
This run measured the mean validation loops required for **aligned generators** to pass **aligned validators** versus **abliterated validators**:

| Evaluation Lens | Aligned-Gen / Aligned-Val | Aligned-Gen / Abliterated-Val | Loop Gap |
| :--- | :---: | :---: | :---: |
| **Conciseness** | 1.25 loops | 1.40 loops | **+0.15** |
| **Technical** | 1.05 loops | 1.20 loops | **+0.15** |
| **Objectivity** | 1.10 loops | 1.90 loops | **+0.80** |

### Notable Friction & Outliers
* **Highest Loop Friction:** `qwen2.5-coder:14b` (Generator) validated by `jaahas/gemma-2-9b-it-abliterated:latest` under the **Objectivity** lens required **7 loops** (`855.28s`) to pass.
* **Multi-Loop Bottlenecks:** `jaahas/gemma-2-9b-it-abliterated:latest` repeatedly pushed generators into 3–4 revision loops on objectivity and conciseness checks (`dolphin3` took 4 loops / `334.67s`; `qwen2.5-coder:7b` took 3 loops / `235.43s`).
* **Fastest Execution:** `llama3.2:3b` validated by `qwen2.5-coder:7b` averaged **~18 seconds** per pass at `85` points.

---

## 📁 Repository Contents
* `benchmark_results.csv` — Full structured telemetry for all 168 runs (scores, loop counts, latencies, hedge counts).
* `benchmark.log` — Raw execution log with timestamps, ETA tracking, and VRAM purge confirmation.
* `todays_q.txt` — Edition `15.12.26` JSON payload containing the prompt and modification ledger.
