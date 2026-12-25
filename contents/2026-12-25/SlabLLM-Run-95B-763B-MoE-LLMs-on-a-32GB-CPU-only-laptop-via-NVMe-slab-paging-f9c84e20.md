---
source: "https://github.com/MlkBlk-IT/SlabLLM/releases/tag/v5.1.0-christmas"
hn_url: "https://news.ycombinator.com/item?id=51055152"
title: "SlabLLM – Run 95B–763B MoE LLMs on a 32GB CPU-only laptop via NVMe slab paging"
article_title: "Release SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs) · MlkBlk-IT/SlabLLM · GitHub"
image: "https://opengraph.githubassets.com/946f1e859c01e112353539ce9b4a463497cf9e811143fcd2882fed338e1252f9/MlkBlk-IT/SlabLLM/releases/tag/v5.1.0-christmas"
author: "MLKBLK-IT"
captured_at: "2026-12-25T23:43:13Z"
capture_tool: "hn-digest"
hn_id: 51055152
score: 1
comments: 0
posted_at: "2026-12-25T23:36:56Z"
tags:
  - hacker-news
---

# SlabLLM – Run 95B–763B MoE LLMs on a 32GB CPU-only laptop via NVMe slab paging

- HN: [51055152](https://news.ycombinator.com/item?id=51055152)
- Source: [github.com](https://github.com/MlkBlk-IT/SlabLLM/releases/tag/v5.1.0-christmas)
- Score: 1
- Comments: 0
- Posted: 2026-12-25T23:36:56Z

## Translation

Title: SlabLLM – Run 95B–763B MoE LLMs on a 32GB CPU-only laptop via NVMe slab paging
Article title: Release SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs) · MlkBlk-IT/SlabLLM · GitHub
Description: Run 95B–763B MoE LLMs on a 32GB CPU-only laptop ($0 GPU) via NVMe Direct-I/O slab paging & AVX-512 — 0 crash, 0 OOM, bounded RAM ceiling. - Release SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs) · MlkBlk-IT/SlabLLM

Article text:
Release SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs) · MlkBlk-IT/SlabLLM · GitHub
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
MlkBlk-IT
SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs)
Filter
Loading
Sorry, something went wrong.
There was an error while loading. Please reload this page .
SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs)
All-in-one 1-click Windows portable stack + 24-model CPU-only benchmark suite — 0 GPU, $0 budget.
1-Click Install (Windows 10/11 x64, English)
Download SlabStack-Christmas-2026-Windows-Portable.zip (111.94 MiB, 1,283 files).
Verify: Get-FileHash .\SlabStack-Christmas-2026-Windows-Portable.zip -Algorithm SHA256 → 7DA006EA276D1FD7A66376F000B75FDA39B5E6058B042536DB29A1B010074649
Extract, run SlabStack-QuickSetup.exe (writes config/mcp_config.json ; --check and --auto supported), then start any component from its folder ( START_*.bat ).
Inside the ZIP (6 components + setup):
24-Model Benchmark Suite — verified SSOT (2026-12-25)
Measured CPU-only on a Dell Latitude 5420 (i7-1185G7, 31.39 GiB RAM , 0 GPU ):
24 distinct models / 26 verified entries , sizes from 3.65 GiB to 311.80 GiB .
DeepSeek-763B (partial, 311.80 GiB): RAM cap 82 %, 0.578 t/s .
MiniMax-M3.1 428B (180.63 GiB): 3.096 TiB streamed from NVMe, 0 crash .
Qwen3.8-177B (103.69 GiB): 1.31–1.42 t/s .
NemoChonk-95B (49.72 GiB): 3.20–3.33 t/s — vs LM Studio OOM, Jan crash, Unsloth 98.23 % RAM.
Flint-40B : 8.88 t/s (short prompt; stock reference 4.36 t/s in the same protocol).
SlabLLM v5.1.0 A/B (Gemma-4-26B-A4B Q4_K_M): prefill 20.46 t/s (+30.6 %), decode 3.58 t/s (+10.5 %), hit rate 75.90 % , peak RAM 71.33 % , bit-exact.
Honest limits: the 428B and 763B runs are NVMe-streamed, partial-residency configurations — throughput is low by design and depends on SSD speed; they prove the engine does not crash or exhaust RAM, not that a laptop is fast on 400B+ models.
VirusTotal Code Insights (verbatim):
"Code analysis reveals no malicious logic, credential exfiltration, backdoor payloads, or unauthorized remote execution. Security features such as DPAPI secret storage, DLP prompt sanitization, SSRF validation for webhooks, and local process management are implemented as intended."
Full report in the assets: SECURITY_SCAN_REPORT.md · hashes: SHA256SUMS_CHRISTMAS_2026.txt .
SlabStack-Christmas-2026-Windows-Portable.zip — 111.94 MiB all-in-one portable stack
SlabLLM_Complete_Monograph_2026_EN.pdf — research monograph, English, 43 p.
SlabLLM_Monographie_Complete_2026_FR.pdf — monographie de recherche, français, 41 p.
SlabLLM_Executive_Brief_2026_Simple.pdf — executive brief, 11 p.
SlabStudio v6.4.1 — https://github.com/MlkBlk-IT/AVX512-Studio/releases/tag/v6.4.1
ACT-AI v3.3.1 Free Complete — https://github.com/MlkBlk-IT/ACT-AI/releases/tag/v3.3.1
SlabLLM v5.1.0 — https://github.com/MlkBlk-IT/SlabLLM/releases/tag/v5.1.0
There was an error while loading. Please reload this page .
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Run 95B–763B MoE LLMs on a 32GB CPU-only laptop ($0 GPU) via NVMe Direct-I/O slab paging & AVX-512 — 0 crash, 0 OOM, bounded RAM ceiling. - Release SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs) · MlkBlk-IT/SlabLLM

Release SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs) · MlkBlk-IT/SlabLLM · GitHub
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
MlkBlk-IT
SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs)
Filter
Loading
Sorry, something went wrong.
There was an error while loading. Please reload this page .
SlabLLM v5.1.0 — Christmas Mega Release 2026 (All-in-One Portable + 3 Monographs)
All-in-one 1-click Windows portable stack + 24-model CPU-only benchmark suite — 0 GPU, $0 budget.
1-Click Install (Windows 10/11 x64, English)
Download SlabStack-Christmas-2026-Windows-Portable.zip (111.94 MiB, 1,283 files).
Verify: Get-FileHash .\SlabStack-Christmas-2026-Windows-Portable.zip -Algorithm SHA256 → 7DA006EA276D1FD7A66376F000B75FDA39B5E6058B042536DB29A1B010074649
Extract, run SlabStack-QuickSetup.exe (writes config/mcp_config.json ; --check and --auto supported), then start any component from its folder ( START_*.bat ).
Inside the ZIP (6 components + setup):
24-Model Benchmark Suite — verified SSOT (2026-12-25)
Measured CPU-only on a Dell Latitude 5420 (i7-1185G7, 31.39 GiB RAM , 0 GPU ):
24 distinct models / 26 verified entries , sizes from 3.65 GiB to 311.80 GiB .
DeepSeek-763B (partial, 311.80 GiB): RAM cap 82 %, 0.578 t/s .
MiniMax-M3.1 428B (180.63 GiB): 3.096 TiB streamed from NVMe, 0 crash .
Qwen3.8-177B (103.69 GiB): 1.31–1.42 t/s .
NemoChonk-95B (49.72 GiB): 3.20–3.33 t/s — vs LM Studio OOM, Jan crash, Unsloth 98.23 % RAM.
Flint-40B : 8.88 t/s (short prompt; stock reference 4.36 t/s in the same protocol).
SlabLLM v5.1.0 A/B (Gemma-4-26B-A4B Q4_K_M): prefill 20.46 t/s (+30.6 %), decode 3.58 t/s (+10.5 %), hit rate 75.90 % , peak RAM 71.33 % , bit-exact.
Honest limits: the 428B and 763B runs are NVMe-streamed, partial-residency configurations — throughput is low by design and depends on SSD speed; they prove the engine does not crash or exhaust RAM, not that a laptop is fast on 400B+ models.
VirusTotal Code Insights (verbatim):
"Code analysis reveals no malicious logic, credential exfiltration, backdoor payloads, or unauthorized remote execution. Security features such as DPAPI secret storage, DLP prompt sanitization, SSRF validation for webhooks, and local process management are implemented as intended."
Full report in the assets: SECURITY_SCAN_REPORT.md · hashes: SHA256SUMS_CHRISTMAS_2026.txt .
SlabStack-Christmas-2026-Windows-Portable.zip — 111.94 MiB all-in-one portable stack
SlabLLM_Complete_Monograph_2026_EN.pdf — research monograph, English, 43 p.
SlabLLM_Monographie_Complete_2026_FR.pdf — monographie de recherche, français, 41 p.
SlabLLM_Executive_Brief_2026_Simple.pdf — executive brief, 11 p.
SlabStudio v6.4.1 — https://github.com/MlkBlk-IT/AVX512-Studio/releases/tag/v6.4.1
ACT-AI v3.3.1 Free Complete — https://github.com/MlkBlk-IT/ACT-AI/releases/tag/v3.3.1
SlabLLM v5.1.0 — https://github.com/MlkBlk-IT/SlabLLM/releases/tag/v5.1.0
There was an error while loading. Please reload this page .
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
