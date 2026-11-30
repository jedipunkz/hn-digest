---
source: "https://github.com/anguoyang/rk-bench"
hn_url: "https://news.ycombinator.com/item?id=50700534"
title: "Show HN: Vendors won't publish LLM speeds for edge chips – I measured 5 models"
article_title: "GitHub - anguoyang/rk-bench: Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware · GitHub"
image: "https://opengraph.githubassets.com/a9fa8f72c819c98b7cd6d82aeeb975beb6371b7bad85ccd76abfdbfdbb1eecaa/anguoyang/rk-bench"
author: "anguoyang"
captured_at: "2026-11-30T15:10:01Z"
capture_tool: "hn-digest"
hn_id: 50700534
score: 1
comments: 0
posted_at: "2026-11-30T14:49:11Z"
tags:
  - hacker-news
---

# Show HN: Vendors won't publish LLM speeds for edge chips – I measured 5 models

- HN: [50700534](https://news.ycombinator.com/item?id=50700534)
- Source: [github.com](https://github.com/anguoyang/rk-bench)
- Score: 1
- Comments: 0
- Posted: 2026-11-30T14:49:11Z

## Translation

Title: Show HN: Vendors won't publish LLM speeds for edge chips – I measured 5 models
Article title: GitHub - anguoyang/rk-bench: Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware · GitHub
Description: Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware - anguoyang/rk-bench

Article text:
GitHub - anguoyang/rk-bench: Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
anguoyang
rk-bench Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware
Readme Apache-2.0 license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
16 Commits 16 Commits Folders and files
.github .github data data docs docs examples examples src/ rkbench src/ rkbench tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE NOTICE NOTICE README.md README.md README.zh-CN.md README.zh-CN.md pyproject.toml pyproject.toml View all files Repository files navigation
Which model should you run on RK3588 — and how fast will it actually go?
rk-bench is a measured leaderboard of public models on edge NPUs —
Rockchip RK3588 and Qualcomm QCS6490. Every number is produced on real
hardware under one frozen protocol, by a zero-dependency tool you can
re-run yourself: no copied vendor tables, no wall-clock timing, no guessed
figures. Latency comes from the NPU runtime's own PERF_RUN hardware
counters, and every model also gets a CPU-fallback verdict, so a "fast"
model that secretly runs half its layers on the CPU cannot hide. Failed
conversions are recorded in the tables, not quietly dropped.
PYTHONPATH=src python3 -m rkbench run yolov8n.rknn --name YOLOv8n --task detect \
--soc rk3588 --json report.json
GenAI leaderboard — RK3588 + QCS6490
LLM/VLM numbers for two edge NPUs that vendors don't publish tok/s for.
QCS6490 figures are derived from per-graph profiles on a real RB3 Gen 2
(not a Genie end-to-end run — same method for every row, so rows are
comparable). RK3588 figures are end-to-end on real hardware via RKLLM.
Model cards with full protocols:
Qwen3-0.6B · QCS6490 ·
Llama 3.2 1B · QCS6490 ·
InternVL3.5-2B · QCS6490 ·
Qwen3-0.6B · RK3588
Full QCS6490 dataset (30+ models, all tasks):
qcs-bench ·
Index of every card: qcs-model-zoo
Board: rk3588 (Rockchip RK3588) · runtime 2.3.2 · driver 0.9.8
Full table with method notes: docs/LEADERBOARD.md .
Raw data (the single source of truth): data/leaderboard.json .
Board: RK3588 (Ubuntu 22.04, kernel 6.1.118), rknpu driver 0.9.8, librknnrt 2.3.2.
The board is busy (load ≈ 16); that is exactly why latency uses the
runtime's hardware counters instead of wall-clock time.
Protocol: a priming cycle first (one sacrificial load + 5 runs in a
separate process), then 3 independent sessions (separate processes),
each warmup 10 + 50 measured runs; the published p50/p95 are the medians
across sessions and the verdict is the worst session's. Zero inputs
shaped by the model's own input attributes, default NPU core assignment
(every report records its core-mask setting in its protocol block;
--core-mask can pin cores explicitly — see
docs/CORE_MASK_STUDY.md for what that does
and does not buy on RK3588).
Single sessions on a busy board can sit ~15% off the sustained state —
one YOLOv5s session measured 43.2 ms against 37.8–38.5 ms in three
repeat processes — which is why no leaderboard number here ever comes
from a single session.
The priming step exists because of a measured quirk: on RK3588 with the
rknpu_ondemand governor, the first RKNN process after an idle gap is
~15% slower across all runs (YOLO11n: 51.4 ms vs 44.0 ms primed), and
warmup inside that process does not cure it. rkbench primes by default,
so the numbers here are the sustained state and a single rkbench run
reproduces them; --no-prime skips it and says so in the report.
CPU fallback: PERF_DETAIL per-layer accounting. InputOperator /
OutputOperator staging is structural and never counted as fallback.
Fallback share < 1% and no single fallback op ≥ 100 µs → NPU_ONLY ;
1–20% → MIXED ; > 20% → CPU_HEAVY ; unmeasurable → UNKNOWN .
These thresholds match RK Edge Doctor ,
the sister project that diagnoses a single model in depth; rk-bench is the
cross-model leaderboard, and this repository is now the single source of
truth for the model health data both projects publish.
Memory: model file size; process RSS increase for load + one run (median
of 3 fresh probe processes); PERF_DETAIL per-layer RW total per frame.
Privacy: reports record the model file name and SHA-256 only, never paths,
and no board serial numbers.
# benchmark one model (run this on the Rockchip board)
PYTHONPATH=src python3 -m rkbench run model.rknn --name YOLOv8n --task detect \
--soc rk3588 --source-name " RKNN Model Zoo " --json report.json
# add the report to the leaderboard (rejects mismatched runtime/driver/SoC)
PYTHONPATH=src python3 -m rkbench add report.json --into data/leaderboard.json
# regenerate the published tables from the data
PYTHONPATH=src python3 -m rkbench table --from data/leaderboard.json \
--out docs/LEADERBOARD.md --readme README.md --readme-zh README.zh-CN.md
PYTHONPATH=src python3 -m rkbench --version
An optional installation exposes the rkbench console command:
python3 -m pip install . — running from source above needs no packages.
Exit codes: usage errors 2; a generated report (including an UNKNOWN one)
0; add environment-validation failures 1.
Run rkbench run on your board and open a bench-report issue with the
JSON attached. Entries are only merged into a board table when SoC, runtime
and driver match that table — other boards get their own table instead of a
mixed one. See CONTRIBUTING.md .
No accuracy/mAP evaluation (consult the model's own paper or the official
model zoo), no power measurement, no model conversion, no proprietary
models. Only public models, measured in the open.
Maintained alongside RK Edge Doctor
— if rk-bench saved you a day of guessing, a star helps other Rockchip
developers find it.
Ecosystem list: awesome-rockchip — a curated, actively maintained list of Rockchip boards, tools and projects.
rk-edge-doctor — board, model and RTSP diagnostics for Rockchip hardware (the Doctor checks the board before you bench on it)
rk-deploy — packaging and fleet deployment for RKNN apps
awesome-rockchip — a curated list of Rockchip boards, tools and projects
Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware
Readme Apache-2.0 license Contributing
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware - anguoyang/rk-bench

GitHub - anguoyang/rk-bench: Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
anguoyang
rk-bench Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware
Readme Apache-2.0 license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
16 Commits 16 Commits Folders and files
.github .github data data docs docs examples examples src/ rkbench src/ rkbench tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE NOTICE NOTICE README.md README.md README.zh-CN.md README.zh-CN.md pyproject.toml pyproject.toml View all files Repository files navigation
Which model should you run on RK3588 — and how fast will it actually go?
rk-bench is a measured leaderboard of public models on edge NPUs —
Rockchip RK3588 and Qualcomm QCS6490. Every number is produced on real
hardware under one frozen protocol, by a zero-dependency tool you can
re-run yourself: no copied vendor tables, no wall-clock timing, no guessed
figures. Latency comes from the NPU runtime's own PERF_RUN hardware
counters, and every model also gets a CPU-fallback verdict, so a "fast"
model that secretly runs half its layers on the CPU cannot hide. Failed
conversions are recorded in the tables, not quietly dropped.
PYTHONPATH=src python3 -m rkbench run yolov8n.rknn --name YOLOv8n --task detect \
--soc rk3588 --json report.json
GenAI leaderboard — RK3588 + QCS6490
LLM/VLM numbers for two edge NPUs that vendors don't publish tok/s for.
QCS6490 figures are derived from per-graph profiles on a real RB3 Gen 2
(not a Genie end-to-end run — same method for every row, so rows are
comparable). RK3588 figures are end-to-end on real hardware via RKLLM.
Model cards with full protocols:
Qwen3-0.6B · QCS6490 ·
Llama 3.2 1B · QCS6490 ·
InternVL3.5-2B · QCS6490 ·
Qwen3-0.6B · RK3588
Full QCS6490 dataset (30+ models, all tasks):
qcs-bench ·
Index of every card: qcs-model-zoo
Board: rk3588 (Rockchip RK3588) · runtime 2.3.2 · driver 0.9.8
Full table with method notes: docs/LEADERBOARD.md .
Raw data (the single source of truth): data/leaderboard.json .
Board: RK3588 (Ubuntu 22.04, kernel 6.1.118), rknpu driver 0.9.8, librknnrt 2.3.2.
The board is busy (load ≈ 16); that is exactly why latency uses the
runtime's hardware counters instead of wall-clock time.
Protocol: a priming cycle first (one sacrificial load + 5 runs in a
separate process), then 3 independent sessions (separate processes),
each warmup 10 + 50 measured runs; the published p50/p95 are the medians
across sessions and the verdict is the worst session's. Zero inputs
shaped by the model's own input attributes, default NPU core assignment
(every report records its core-mask setting in its protocol block;
--core-mask can pin cores explicitly — see
docs/CORE_MASK_STUDY.md for what that does
and does not buy on RK3588).
Single sessions on a busy board can sit ~15% off the sustained state —
one YOLOv5s session measured 43.2 ms against 37.8–38.5 ms in three
repeat processes — which is why no leaderboard number here ever comes
from a single session.
The priming step exists because of a measured quirk: on RK3588 with the
rknpu_ondemand governor, the first RKNN process after an idle gap is
~15% slower across all runs (YOLO11n: 51.4 ms vs 44.0 ms primed), and
warmup inside that process does not cure it. rkbench primes by default,
so the numbers here are the sustained state and a single rkbench run
reproduces them; --no-prime skips it and says so in the report.
CPU fallback: PERF_DETAIL per-layer accounting. InputOperator /
OutputOperator staging is structural and never counted as fallback.
Fallback share < 1% and no single fallback op ≥ 100 µs → NPU_ONLY ;
1–20% → MIXED ; > 20% → CPU_HEAVY ; unmeasurable → UNKNOWN .
These thresholds match RK Edge Doctor ,
the sister project that diagnoses a single model in depth; rk-bench is the
cross-model leaderboard, and this repository is now the single source of
truth for the model health data both projects publish.
Memory: model file size; process RSS increase for load + one run (median
of 3 fresh probe processes); PERF_DETAIL per-layer RW total per frame.
Privacy: reports record the model file name and SHA-256 only, never paths,
and no board serial numbers.
# benchmark one model (run this on the Rockchip board)
PYTHONPATH=src python3 -m rkbench run model.rknn --name YOLOv8n --task detect \
--soc rk3588 --source-name " RKNN Model Zoo " --json report.json
# add the report to the leaderboard (rejects mismatched runtime/driver/SoC)
PYTHONPATH=src python3 -m rkbench add report.json --into data/leaderboard.json
# regenerate the published tables from the data
PYTHONPATH=src python3 -m rkbench table --from data/leaderboard.json \
--out docs/LEADERBOARD.md --readme README.md --readme-zh README.zh-CN.md
PYTHONPATH=src python3 -m rkbench --version
An optional installation exposes the rkbench console command:
python3 -m pip install . — running from source above needs no packages.
Exit codes: usage errors 2; a generated report (including an UNKNOWN one)
0; add environment-validation failures 1.
Run rkbench run on your board and open a bench-report issue with the
JSON attached. Entries are only merged into a board table when SoC, runtime
and driver match that table — other boards get their own table instead of a
mixed one. See CONTRIBUTING.md .
No accuracy/mAP evaluation (consult the model's own paper or the official
model zoo), no power measurement, no model conversion, no proprietary
models. Only public models, measured in the open.
Maintained alongside RK Edge Doctor
— if rk-bench saved you a day of guessing, a star helps other Rockchip
developers find it.
Ecosystem list: awesome-rockchip — a curated, actively maintained list of Rockchip boards, tools and projects.
rk-edge-doctor — board, model and RTSP diagnostics for Rockchip hardware (the Doctor checks the board before you bench on it)
rk-deploy — packaging and fleet deployment for RKNN apps
awesome-rockchip — a curated list of Rockchip boards, tools and projects
Measured RKNN model leaderboard for Rockchip boards (RK3588): latency p50/p95, CPU-fallback verdicts, memory — one frozen protocol, real hardware
Readme Apache-2.0 license Contributing
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
