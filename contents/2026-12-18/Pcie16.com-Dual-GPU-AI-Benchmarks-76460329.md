---
source: "https://pcie16.com/"
hn_url: "https://news.ycombinator.com/item?id=50947967"
title: "Pcie16.com – Dual GPU AI Benchmarks"
article_title: "Dual GPU AI Benchmarks · pcie16.com"
image: ""
author: "jcborro"
captured_at: "2026-12-18T07:49:14Z"
capture_tool: "hn-digest"
hn_id: 50947967
score: 1
comments: 1
posted_at: "2026-12-18T07:11:59Z"
tags:
  - hacker-news
---

# Pcie16.com – Dual GPU AI Benchmarks

- HN: [50947967](https://news.ycombinator.com/item?id=50947967)
- Source: [pcie16.com](https://pcie16.com/)
- Score: 1
- Comments: 1
- Posted: 2026-12-18T07:11:59Z

## Translation

Title: Pcie16.com – Dual GPU AI Benchmarks
Article title: Dual GPU AI Benchmarks · pcie16.com

Article text:
Long-context local LLM benchmarks run on affordable multi-GPU builds (GPU pairs swapped across PCIe 3.0 and PCIe 4.0 boards). Suites are timed replays of coding-agent turns (edits and writing, checked with exact matches and executed unit tests) at 16k, 32k, 64k, 128k, and 196k context, weighted toward deeper context and ranked by context-adjusted Score . Follow updates on X (@pcie_16) .
Specdev — Dense 27B Software Dev (16k–196k)
Software development turns (code edits + fresh code) on dense 27B. One living non-NVLink pick per active dual-GPU build, ranked by unified context-adjusted Score ( Speed × min(1, verified ctx / 256k) , agent-session depth weights 1,2,4,8,6 ). NVLink and speed alternates print as ↳ follow rows so the primary board compares PCIe setups on equal footing — see NVLink: Delta & Value . Click any build for its full breakdown.
Path key: pcie3 / pcie4 = PCIe generation; fi-ipc = vLLM tensor parallel; nccl / host-ar = llama.cpp tensor parallel; layer = pipeline layer-split.
Flashdev — 125B MoE Software Dev on Strata (16k–196k)
Same software development turns on Flash-Next 125B MoE (10 active experts, RAM + VRAM) running Strata across the 5-depth coding-agent ladder (16k–196k, weights 1,2,4,8,6 ).
Path key: pcie3 / pcie4 = PCIe generation; decimal (e.g. 0.35 ) = calibrated --pcie-frac expert offload; mmap = memory-mapped experts.
Flashdev Extras — experimental engines
Single-vendor or experimental engines (such as Radiance) kept separate from the cross-vendor Strata board.
What is the best value graphics card for running local AI on dual GPUs?
Every active dual-GPU card tested on standard Specdev and Flashdev, sorted by GPU $/Score (estimated price of 2 cards from site/prices.yml divided by its mean living non-NVLink Score across active builds — lower is cheaper per unit of speed). Averaging across boards softens PCIe 3.0 vs 4.0 differences; the range and tested platforms are shown beside each mean. Build $/Score adds the average CPU, board, and RAM cost.
Mainline Qwen3.8-27B / Qwopus3.8-27B on vLLM / llama.cpp (16k–196k, non-NVLink living picks)
Standard Flashdev — MoE 125B (Strata)
Mainline Qwen3.8-Flash-Next on Strata (16k–196k, living picks)
Prices are used/eBay market estimates. Limited to standard cross-vendor llama.cpp, vLLM, and Strata living non-NVLink picks on active builds.
Questions answered from the data
Which platform should I build on?
Same GPUs tested across X99, X299, TRX40, and Xeon PCIe 4.0 (8 multi-board pairs): X99 → TRX40 adds +8.5% median on dense 27B, but +19.2% median on 125B MoE with 48 GB VRAM or less (nearly flat at 64 GB).
All 11 dual-GPU SKUs side by side (board-averaged) plus same-board TRX40/X299/X99 showdowns. Fastest: RTX 3090 Ti 24GB (158); best GPU $/Score: RTX 3080 20GB ($18.99 Specdev) and RTX 3060 12GB ($13.31 Flashdev).
Which inference engine is fastest?
Living non-NVLink head-to-head: vLLM (DFlash2) vs. llama.cpp (MTP/layer) on Dense 27B and Strata on 125B MoE across every build.
Does speculative decoding hurt quality?
Every speculative Specdev score must pass paired token-replay drift ( mean_excess_R ≤ 0.500 nats) and a 16k quality floor. Live fleet median: 0.0130 nats across 28 gated picks.
Measured dual-GPU power draw (W), energy per coding turn (kJ), and Score / 100W across every active build on Specdev and Flashdev.
Same-day PCIe vs. NV4 NVLink tests across 5 dual-3090 builds: +5.3% on PCIe 3.0 vLLM, +1.2–2.2% on PCIe 4.0, and ~0% on Strata MoE.
How much does your CPU matter? (Specdev vs. Flashdev)
Dense 27B (Specdev) cares about single-thread clocks and CUDA graphs (extra lower-clocked cores regressed -1.0%); 125B MoE (Flashdev) uses all available cores (22–31 workers) up to your RAM/PCIe bandwidth ceiling.
How far ahead llama.cpp should draft (K=6 daily driver, K=7 coding), the --spec-draft-p-min graph-reuse trap, and why Strata MoE wants K=4.
How this site is built: Explanatory text on pcie16.com is agent-generated, while every benchmark number is programmatically derived from raw probe JSON. Pages are zero-JavaScript static HTML tables structured for clean AI agent ingestion as well as human reading.

## Original Extract

Long-context local LLM benchmarks run on affordable multi-GPU builds (GPU pairs swapped across PCIe 3.0 and PCIe 4.0 boards). Suites are timed replays of coding-agent turns (edits and writing, checked with exact matches and executed unit tests) at 16k, 32k, 64k, 128k, and 196k context, weighted toward deeper context and ranked by context-adjusted Score . Follow updates on X (@pcie_16) .
Specdev — Dense 27B Software Dev (16k–196k)
Software development turns (code edits + fresh code) on dense 27B. One living non-NVLink pick per active dual-GPU build, ranked by unified context-adjusted Score ( Speed × min(1, verified ctx / 256k) , agent-session depth weights 1,2,4,8,6 ). NVLink and speed alternates print as ↳ follow rows so the primary board compares PCIe setups on equal footing — see NVLink: Delta & Value . Click any build for its full breakdown.
Path key: pcie3 / pcie4 = PCIe generation; fi-ipc = vLLM tensor parallel; nccl / host-ar = llama.cpp tensor parallel; layer = pipeline layer-split.
Flashdev — 125B MoE Software Dev on Strata (16k–196k)
Same software development turns on Flash-Next 125B MoE (10 active experts, RAM + VRAM) running Strata across the 5-depth coding-agent ladder (16k–196k, weights 1,2,4,8,6 ).
Path key: pcie3 / pcie4 = PCIe generation; decimal (e.g. 0.35 ) = calibrated --pcie-frac expert offload; mmap = memory-mapped experts.
Flashdev Extras — experimental engines
Single-vendor or experimental engines (such as Radiance) kept separate from the cross-vendor Strata board.
What is the best value graphics card for running local AI on dual GPUs?
Every active dual-GPU card tested on standard Specdev and Flashdev, sorted by GPU $/Score (estimated price of 2 cards from site/prices.yml divided by its mean living non-NVLink Score across active builds — lower is cheaper per unit of speed). Averaging across boards softens PCIe 3.0 vs 4.0 differences; the range and tested platforms are shown beside each mean. Build $/Score adds the average CPU, board, and RAM cost.
Mainline Qwen3.8-27B / Qwopus3.8-27B on vLLM / llama.cpp (16k–196k, non-NVLink living picks)
Standard Flashdev — MoE 125B (Strata)
Mainline Qwen3.8-Flash-Next on Strata (16k–196k, living picks)
Prices are used/eBay market estimates. Limited to standard cross-vendor llama.cpp, vLLM, and Strata living non-NVLink picks on active builds.
Questions answered from the data
Which platform should I build on?
Same GPUs tested across X99, X299, TRX40, and Xeon PCIe 4.0 (8 multi-board pairs): X99 → TRX40 adds +8.5% median on dense 27B, but +19.2% median on 125B MoE with 48 GB VRAM or less (nearly flat at 64 GB).
All 11 dual-GPU SKUs side by side (board-averaged) plus same-board TRX40/X299/X99 showdowns. Fastest: RTX 3090 Ti 24GB (158); best GPU $/Score: RTX 3080 20GB ($18.99 Specdev) and RTX 3060 12GB ($13.31 Flashdev).
Which inference engine is fastest?
Living non-NVLink head-to-head: vLLM (DFlash2) vs. llama.cpp (MTP/layer) on Dense 27B and Strata on 125B MoE across every build.
Does speculative decoding hurt quality?
Every speculative Specdev score must pass paired token-replay drift ( mean_excess_R ≤ 0.500 nats) and a 16k quality floor. Live fleet median: 0.0130 nats across 28 gated picks.
Measured dual-GPU power draw (W), energy per coding turn (kJ), and Score / 100W across every active build on Specdev and Flashdev.
Same-day PCIe vs. NV4 NVLink tests across 5 dual-3090 builds: +5.3% on PCIe 3.0 vLLM, +1.2–2.2% on PCIe 4.0, and ~0% on Strata MoE.
How much does your CPU matter? (Specdev vs. Flashdev)
Dense 27B (Specdev) cares about single-thread clocks and CUDA graphs (extra lower-clocked cores regressed -1.0%); 125B MoE (Flashdev) uses all available cores (22–31 workers) up to your RAM/PCIe bandwidth ceiling.
How far ahead llama.cpp should draft (K=6 daily driver, K=7 coding), the --spec-draft-p-min graph-reuse trap, and why Strata MoE wants K=4.
How this site is built: Explanatory text on pcie16.com is agent-generated, while every benchmark number is programmatically derived from raw probe JSON. Pages are zero-JavaScript static HTML tables structured for clean AI agent ingestion as well as human reading.
