---
source: "https://github.com/inSeas0n/SphereLUT"
hn_url: "https://news.ycombinator.com/item?id=50930806"
title: "SphereLUT – Zero-multiply K(4) LUT LLM runtime in zero-dep C++20"
article_title: "GitHub - inSeas0n/SphereLUT: SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs). · GitHub"
image: "https://repository-images.githubusercontent.com/1495583390/7be9a788-77cb-4348-a8c2-7d44ed40feb7"
author: "Seas0n"
captured_at: "2026-12-17T04:51:28Z"
capture_tool: "hn-digest"
hn_id: 50930806
score: 1
comments: 0
posted_at: "2026-12-17T04:43:08Z"
tags:
  - hacker-news
---

# SphereLUT – Zero-multiply K(4) LUT LLM runtime in zero-dep C++20

- HN: [50930806](https://news.ycombinator.com/item?id=50930806)
- Source: [github.com](https://github.com/inSeas0n/SphereLUT)
- Score: 1
- Comments: 0
- Posted: 2026-12-17T04:43:08Z

## Translation

Title: SphereLUT – Zero-multiply K(4) LUT LLM runtime in zero-dep C++20
Article title: GitHub - inSeas0n/SphereLUT: SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs). · GitHub
Description: SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs). - inSeas0n/SphereLUT

Article text:
GitHub - inSeas0n/SphereLUT: SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs). · GitHub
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
inSeas0n
SphereLUT Public Notifications You must be signed in to change notification settings
Star 4 ( 4 ) You must be signed in to star a repository
SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs).
jordanendres.com/spherelut Topics
Readme Apache-2.0 and 3 other licenses found Cite this repository Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
23 Commits 23 Commits Folders and files
.github/ workflows .github/ workflows assets assets cpu cpu cuda cuda docs docs hf hf hf_instruct hf_instruct lean lean paper paper results results runtime runtime scripts scripts src/ lattice_llm src/ lattice_llm tests tests .gitattributes .gitattributes .gitignore .gitignore .zenodo.json .zenodo.json AGENTS.md AGENTS.md CITATION.cff CITATION.cff CMakeLists.txt CMakeLists.txt LICENSE-APACHE LICENSE-APACHE LICENSE-DATA-CC0 LICENSE-DATA-CC0 LICENSE-MIT LICENSE-MIT LICENSE-PAPER-CCBY4 LICENSE-PAPER-CCBY4 README.md README.md SHA256SUMS.txt SHA256SUMS.txt codemeta.json codemeta.json llms.txt llms.txt pyproject.toml pyproject.toml View all files Repository files navigation
@inSeas0n Research Constellation · Pillar II · Silicon & ML · Related: lattice-simd · Cone-RaBitQ · relu-cone-packing · Agent Index · All 16 Repos
SphereLUT & SpecGrammarLUT ( v2.1.0 )
SphereLUT is a zero-Python C++20 lattice-native LLM runtime ( CUDA sm_89 NVRTC + Zen 5 AVX-512 + scalar) evaluating Kerdock K(4) weights via lookup tables with zero floating-point weight multiplications ( Preprint PDF ). In v2.1.0 , pairing Qwen2.5-7B-Instruct 5x K(4) ( 2.56 bpd ) with a 0.70 GiB distilled 0.5B-Instruct 8x K(4) draft, OpenAI tools / tool_choice , opt-in --prefix-cache , Canonical-BPE Byte-DFA + Jump-Forward F+D , and Natural-EOS CRANE reaches 384.7 tok/s tool-calling ( 2.05×–3.13× llama.cpp ), 28.78× lower TTFT, and 93.75% exact tool accuracy with 26 Lean 4.36.0 proofs.
Key Verified Results (RTX 4070 Ti SUPER & Ryzen 7 9800X3D)
Benchmark / Gate
Baseline ( llama.cpp b12987 / Plain 7B)
SphereLUT v2.1.0
Verdict
7B-Instruct Tools ( 64 )
BF16 : 96.9% / 92.2% · llama.cpp : 81–91%
64/64 ( 100% ) sch · 60/64 ( 93.75% ) exact
Beats BF16 & llama.cpp · 0 bad BPE
7B-Instruct Speed ( B=1 )
Plain: 150.1 / llama.cpp : 123.0–187.5
384.7 tools · 249.0 JSON+CRANE · 213.2 chat
2.56× plain ( 2.05–3.13× llama.cpp )
4-Turn --prefix-cache
Cache OFF: 1,907.8 ms ( 2,771 tok)
66.3 ms prefill ( 0 B extra VRAM)
28.78× TTFT ( p=0.0002 ) · Lean T5a
7B-Instruct Reasoning
IQ2_XS : 76.6% GSM8K · 64.0% IFEval · 71.9% CRANE
83.93% GSM8K · 65.06% IFEval · 96.88% CRANE
+7.36 pp GSM8K · +96.9 pp · 50/50 JSON
Base 7B 3x/4x/5x K(4)
IQ2_XXS / XS / Q2_K : 164–188 GPU / 16–20 CPU
304.9 / 249.2 / 215.2 GPU · 39.7–25.9 CPU
1.31–1.62× GPU · 260.8 base JSON ( 3.64× )
Base 3B 8D-MS-128
IQ2_XS : 257.0 GPU / 40.1 CPU
374.49 GPU / 72.59 CPU tok/s ( 0.785 GiB )
1.46× GPU · 1.81× CPU · 10.66 WT2
Parity, Z3 & Proofs
FP32 PyTorch & MicroOre v2 Z3
16/16 128-tok · 4/4 Z3 · 26 Lean + 5 neg
100% greedy parity · 0 sorryAx
60-Second Quickstart & Verification
# 1. Build zero-Python C++20 runtime (or download v2.1.0 Release binaries)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSPHERELUT_NATIVE=ON && cmake --build build -j 4
# 2. Speculative OpenAI agentic server (checkpoints: jdendres93/SphereLUT-Qwen2.5-Instruct)
./build/spherelut-cli --model qwen25_7b_instruct_k4_5st_2.56b_qat.slm \
--draft-model qwen25_0p5b_instruct_k4_8st_distill7b.slm --draft-k 2 \
--backend cuda --head-mode fp16 --draft-head-mode mips10 --prefix-cache --serve --port 8080
# 3. Verify 26 Lean 4.36.0 theorems + 5 neg controls + pytest
cd lean && lake env lean -D warningAsError=true -D warn.sorry=true SpecGrammarProof.lean && cd ..
pytest tests/ -q
Deep-Dive Documentation
Benchmarks & 5-Engine Scorecard: docs/BENCHMARKS.md · CLI & Architecture: docs/ARCHITECTURE.md
Releases: v2.1.0 · v2.0.0 · v1.1.0 · Paper: paper/main.tex ( PDF )
Checkpoints & Index: HF Instruct · HF Base · llms.txt · AGENTS.md · SHA256SUMS.txt · Concept DOI 10.5281/zenodo.25168960
@software { endres2026spherelut ,
author = { Jordan D. Endres } ,
title = { SphereLUT and SpecGrammarLUT: Zero-Mul K(4) Instruct LLM Runtime, Speculative Tool-Calling, Prefix-Cache & Lean 4.36.0 Proofs } ,
year = { 2026 } ,
month = dec,
version = { 2.1.0 } ,
publisher = { Zenodo } ,
doi = { 10.5281/zenodo.25315005 } ,
url = { https://doi.org/10.5281/zenodo.25315005 }
}
Licensing & Attribution
Code & Lean 4: MIT OR Apache-2.0 ( MIT , Apache-2.0 ) · Data: CC0-1.0 ( CC0 ) · Paper: CC-BY-4.0 ( CC-BY ) · .slm Checkpoints: Apache-2.0 .
Author: Jordan D. Endres — Independent Researcher ( jordanendres.com · ORCID 0009-0007-1081-324X · jdendres93@gmail.com ).
AI Assistance: Developed with Gemini 4 Neon xHigh; all math, Lean 4 / Z3 proofs, and benchmarks are independently machine-verified and human-reviewed.
Affiliation Disclaimer: Independent research by Jordan D. Endres; not affiliated with, endorsed by, sponsored by, or officially connected to Google LLC, Google DeepMind, Alphabet Inc., or Springer Nature / Nature Portfolio. Preprints are self-published independent technical reports; any references to Gemini or Google products denote third-party tools used or evaluated, and all trademarks belong to their respective owners.
SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs).
jordanendres.com/spherelut Topics
Readme Apache-2.0 and 3 other licenses found Cite this repository Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs). - inSeas0n/SphereLUT

GitHub - inSeas0n/SphereLUT: SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs). · GitHub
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
inSeas0n
SphereLUT Public Notifications You must be signed in to change notification settings
Star 4 ( 4 ) You must be signed in to star a repository
SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs).
jordanendres.com/spherelut Topics
Readme Apache-2.0 and 3 other licenses found Cite this repository Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
23 Commits 23 Commits Folders and files
.github/ workflows .github/ workflows assets assets cpu cpu cuda cuda docs docs hf hf hf_instruct hf_instruct lean lean paper paper results results runtime runtime scripts scripts src/ lattice_llm src/ lattice_llm tests tests .gitattributes .gitattributes .gitignore .gitignore .zenodo.json .zenodo.json AGENTS.md AGENTS.md CITATION.cff CITATION.cff CMakeLists.txt CMakeLists.txt LICENSE-APACHE LICENSE-APACHE LICENSE-DATA-CC0 LICENSE-DATA-CC0 LICENSE-MIT LICENSE-MIT LICENSE-PAPER-CCBY4 LICENSE-PAPER-CCBY4 README.md README.md SHA256SUMS.txt SHA256SUMS.txt codemeta.json codemeta.json llms.txt llms.txt pyproject.toml pyproject.toml View all files Repository files navigation
@inSeas0n Research Constellation · Pillar II · Silicon & ML · Related: lattice-simd · Cone-RaBitQ · relu-cone-packing · Agent Index · All 16 Repos
SphereLUT & SpecGrammarLUT ( v2.1.0 )
SphereLUT is a zero-Python C++20 lattice-native LLM runtime ( CUDA sm_89 NVRTC + Zen 5 AVX-512 + scalar) evaluating Kerdock K(4) weights via lookup tables with zero floating-point weight multiplications ( Preprint PDF ). In v2.1.0 , pairing Qwen2.5-7B-Instruct 5x K(4) ( 2.56 bpd ) with a 0.70 GiB distilled 0.5B-Instruct 8x K(4) draft, OpenAI tools / tool_choice , opt-in --prefix-cache , Canonical-BPE Byte-DFA + Jump-Forward F+D , and Natural-EOS CRANE reaches 384.7 tok/s tool-calling ( 2.05×–3.13× llama.cpp ), 28.78× lower TTFT, and 93.75% exact tool accuracy with 26 Lean 4.36.0 proofs.
Key Verified Results (RTX 4070 Ti SUPER & Ryzen 7 9800X3D)
Benchmark / Gate
Baseline ( llama.cpp b12987 / Plain 7B)
SphereLUT v2.1.0
Verdict
7B-Instruct Tools ( 64 )
BF16 : 96.9% / 92.2% · llama.cpp : 81–91%
64/64 ( 100% ) sch · 60/64 ( 93.75% ) exact
Beats BF16 & llama.cpp · 0 bad BPE
7B-Instruct Speed ( B=1 )
Plain: 150.1 / llama.cpp : 123.0–187.5
384.7 tools · 249.0 JSON+CRANE · 213.2 chat
2.56× plain ( 2.05–3.13× llama.cpp )
4-Turn --prefix-cache
Cache OFF: 1,907.8 ms ( 2,771 tok)
66.3 ms prefill ( 0 B extra VRAM)
28.78× TTFT ( p=0.0002 ) · Lean T5a
7B-Instruct Reasoning
IQ2_XS : 76.6% GSM8K · 64.0% IFEval · 71.9% CRANE
83.93% GSM8K · 65.06% IFEval · 96.88% CRANE
+7.36 pp GSM8K · +96.9 pp · 50/50 JSON
Base 7B 3x/4x/5x K(4)
IQ2_XXS / XS / Q2_K : 164–188 GPU / 16–20 CPU
304.9 / 249.2 / 215.2 GPU · 39.7–25.9 CPU
1.31–1.62× GPU · 260.8 base JSON ( 3.64× )
Base 3B 8D-MS-128
IQ2_XS : 257.0 GPU / 40.1 CPU
374.49 GPU / 72.59 CPU tok/s ( 0.785 GiB )
1.46× GPU · 1.81× CPU · 10.66 WT2
Parity, Z3 & Proofs
FP32 PyTorch & MicroOre v2 Z3
16/16 128-tok · 4/4 Z3 · 26 Lean + 5 neg
100% greedy parity · 0 sorryAx
60-Second Quickstart & Verification
# 1. Build zero-Python C++20 runtime (or download v2.1.0 Release binaries)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSPHERELUT_NATIVE=ON && cmake --build build -j 4
# 2. Speculative OpenAI agentic server (checkpoints: jdendres93/SphereLUT-Qwen2.5-Instruct)
./build/spherelut-cli --model qwen25_7b_instruct_k4_5st_2.56b_qat.slm \
--draft-model qwen25_0p5b_instruct_k4_8st_distill7b.slm --draft-k 2 \
--backend cuda --head-mode fp16 --draft-head-mode mips10 --prefix-cache --serve --port 8080
# 3. Verify 26 Lean 4.36.0 theorems + 5 neg controls + pytest
cd lean && lake env lean -D warningAsError=true -D warn.sorry=true SpecGrammarProof.lean && cd ..
pytest tests/ -q
Deep-Dive Documentation
Benchmarks & 5-Engine Scorecard: docs/BENCHMARKS.md · CLI & Architecture: docs/ARCHITECTURE.md
Releases: v2.1.0 · v2.0.0 · v1.1.0 · Paper: paper/main.tex ( PDF )
Checkpoints & Index: HF Instruct · HF Base · llms.txt · AGENTS.md · SHA256SUMS.txt · Concept DOI 10.5281/zenodo.25168960
@software { endres2026spherelut ,
author = { Jordan D. Endres } ,
title = { SphereLUT and SpecGrammarLUT: Zero-Mul K(4) Instruct LLM Runtime, Speculative Tool-Calling, Prefix-Cache & Lean 4.36.0 Proofs } ,
year = { 2026 } ,
month = dec,
version = { 2.1.0 } ,
publisher = { Zenodo } ,
doi = { 10.5281/zenodo.25315005 } ,
url = { https://doi.org/10.5281/zenodo.25315005 }
}
Licensing & Attribution
Code & Lean 4: MIT OR Apache-2.0 ( MIT , Apache-2.0 ) · Data: CC0-1.0 ( CC0 ) · Paper: CC-BY-4.0 ( CC-BY ) · .slm Checkpoints: Apache-2.0 .
Author: Jordan D. Endres — Independent Researcher ( jordanendres.com · ORCID 0009-0007-1081-324X · jdendres93@gmail.com ).
AI Assistance: Developed with Gemini 4 Neon xHigh; all math, Lean 4 / Z3 proofs, and benchmarks are independently machine-verified and human-reviewed.
Affiliation Disclaimer: Independent research by Jordan D. Endres; not affiliated with, endorsed by, sponsored by, or officially connected to Google LLC, Google DeepMind, Alphabet Inc., or Springer Nature / Nature Portfolio. Preprints are self-published independent technical reports; any references to Gemini or Google products denote third-party tools used or evaluated, and all trademarks belong to their respective owners.
SphereLUT v2: zero-multiply K(4) C++20 LLM runtime (304.9 tok/s 7B, 260.8 tok/s JSON = 3.64x llama.cpp, +90.6pp CRANE, 20 Lean 4 proofs).
jordanendres.com/spherelut Topics
Readme Apache-2.0 and 3 other licenses found Cite this repository Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
