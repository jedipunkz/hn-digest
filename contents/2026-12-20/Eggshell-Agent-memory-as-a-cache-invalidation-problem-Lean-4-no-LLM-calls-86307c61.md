---
source: "https://github.com/momonpya/eggshell"
hn_url: "https://news.ycombinator.com/item?id=50976506"
title: "Eggshell: Agent memory as a cache invalidation problem (Lean 4, no LLM calls)"
article_title: "GitHub - momonpya/eggshell: Agent memory as an incremental work cache, zero LLM calls (Lean 4) · GitHub"
image: "https://repository-images.githubusercontent.com/1350640067/91d6ed05-0fcb-4e9d-b892-101c10537052"
author: "momonpya"
captured_at: "2026-12-20T14:07:00Z"
capture_tool: "hn-digest"
hn_id: 50976506
score: 5
comments: 2
posted_at: "2026-12-20T13:08:24Z"
tags:
  - hacker-news
---

# Eggshell: Agent memory as a cache invalidation problem (Lean 4, no LLM calls)

- HN: [50976506](https://news.ycombinator.com/item?id=50976506)
- Source: [github.com](https://github.com/momonpya/eggshell)
- Score: 5
- Comments: 2
- Posted: 2026-12-20T13:08:24Z

## Translation

Title: Eggshell: Agent memory as a cache invalidation problem (Lean 4, no LLM calls)
Article title: GitHub - momonpya/eggshell: Agent memory as an incremental work cache, zero LLM calls (Lean 4) · GitHub
Description: Agent memory as an incremental work cache, zero LLM calls (Lean 4) - momonpya/eggshell

Article text:
GitHub - momonpya/eggshell: Agent memory as an incremental work cache, zero LLM calls (Lean 4) · GitHub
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
momonpya
eggshell Public Notifications You must be signed in to change notification settings
Star 33 ( 33 ) You must be signed in to star a repository
Agent memory as an incremental work cache, zero LLM calls (Lean 4)
Readme Apache-2.0 license Code of conduct
Code of conduct Security policy
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,452 Commits 1,452 Commits Folders and files
.github .github Eggshell Eggshell assets assets benchmarks benchmarks examples/ two-chats examples/ two-chats hosts hosts plugins/ eggshell plugins/ eggshell runtime runtime tests tests tools tools .gitignore .gitignore AGENTS.md AGENTS.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md Eggshell.lean Eggshell.lean LICENSE LICENSE Main.lean Main.lean README.md README.md SECURITY.md SECURITY.md install.sh install.sh lake-manifest.json lake-manifest.json lakefile.lean lakefile.lean lean-toolchain lean-toolchain View all files Repository files navigation
Start a new chat. Keep the evidence.
Agent memory is a cache invalidation problem, not a summarization problem.
Quickstart ·
The idea ·
Why Eggshell ·
Agents ·
Benchmarks ·
Commands ·
Privacy
Every new chat in a large codebase starts from amnesia: your agent re-reads the same files, re-runs the same searches, and burns tokens rediscovering what it already found ten minutes ago.
Eggshell is local memory for coding agents, built like an incremental work cache. It stores immutable originals — source excerpts, tool outputs, exact file locations, and dependency hashes — in a local .egg database using zero generative LLM calls (matching runs locally with Lean + CPU MiniLM). Start a new chat in the same agent or switch harnesses: Eggshell verifies source freshness, shortcuts already-done work, and delivers the verified originals.
Across 36 matched Codex pairs (12 questions across 7 large codebases × 3 independent chats per arm), Eggshell reduced total tokens by 70.1% (median 85.9% , e.g. KVM dirty log 490k → 40.7k , Android MessageQueue 900k → 86.2k ) while delivering 114/114 required originals. Benchmarks & honest caveats
Chat 1 (investigates retry_plan.py + runs unittest):
→ records immutable originals, file hashes & work DAG into .eggs/work.egg
Chat 2 (fresh chat — same agent or another supported agent):
→ checks file hashes (= unchanged), links prior work, injects exact lines & test results
→ answers directly without re-reading unchanged files
Edit retry_plan.py:
→ file hash changes (! changed)
→ downgraded to historical-only advice; completed reuse is rejected by exact-dependency checks
Quickstart
curl --proto ' =https ' --tlsv1.2 -fsSL \
https://raw.githubusercontent.com/momonpya/eggshell/main/install.sh | sh
export PATH= " ${EGGSHELL_PREFIX :- $HOME / .local} /bin: $PATH "
cd your-project
egg init
egg install claude # or: codex | opencode | pi | agy | gemini | cursor
(Requires macOS 14+ Apple Silicon or Linux ARM64/x86-64 with Python 3.12–3.14 for local CPU MiniLM; Intel Macs require macOS 13+ and Python 3.12–3.13. Set semantic_matcher = false for lexical-only mode. Codex users can also install the Codex plugin directly.)
Inspect the script before running, or verify a downloaded archive directly against its .sha256 file:
curl --proto ' =https ' --tlsv1.2 -fsSL \
https://raw.githubusercontent.com/momonpya/eggshell/main/install.sh -o install.sh
sh -n install.sh
sh install.sh # runtime only (recommended)
sh install.sh --host codex # runtime + Codex plugin
sh install.sh --host claude --project /absolute/path/to/project
To verify a release tarball manually before extraction:
curl --proto ' =https ' --tlsv1.2 -fsSLO https://github.com/momonpya/eggshell/releases/latest/download/eggshell-macos-aarch64.tar.gz
curl --proto ' =https ' --tlsv1.2 -fsSLO https://github.com/momonpya/eggshell/releases/latest/download/eggshell-macos-aarch64.tar.gz.sha256
printf ' %s %s\n ' " $( tr -d ' [:space:] ' < eggshell-macos-aarch64.tar.gz.sha256 ) " \
eggshell-macos-aarch64.tar.gz | shasum -a 256 -c -
To pass flags through a pipe, use sh -s -- --host codex .
The idea: DAG + E-graph + Synapses
Eggshell grew out of three observations about how real engineering investigations work:
Work is recorded as an immutable DAG.
Every investigation is stored as a directed acyclic graph of immutable values ( Value.lean ): tasks ( All ) decompose into file reads, searches, and commands ( Outcome ), each pinned to exact source locations and file hashes.
Similar work deserves a shortcut — so we quotient it in an e-graph.
Over that immutable DAG, Eggshell builds an e-graph via demand-driven congruence closure ( CongruenceSound.lean , Quotient.lean ) and cost-based extraction ( Extract.lean ) — selecting the valid plan that minimizes remaining open work ( openCount , then payload size). Every reference is tagged semantic (substitutable through equivalence) or exact (literal provenance and dependencies): similarity alone never authorizes reuse — only matching exact dependencies and unchanged files do.
Strict shortcuts alone lack association — so we added Synapses.
Equivalence alone is too narrow when a new question isn't identical to an old task, yet earlier reads and tool outputs hold the exact clue you need. Synapses connect work through recorded citations and tool-use links, pairing local CPU MiniLM + lexical entry points with associative traversal so related original evidence actually reaches the new chat.
flowchart LR
Q["New Chat Request"]
subgraph DAG["1. Immutable Work DAG"]
W1["Prior Task"] --> S1["Sub-work (read / test)"]
S1 --> O1["Original Outcome + File Hash"]
end
subgraph EG["2. E-graph (congruence & extraction)"]
E1["E-class shortcut (exact deps)"]
end
subgraph SYN["3. Synapses (association)"]
A1["Citation & tool-use links"]
end
Q --> E1
Q --> A1
E1 -.-> S1
A1 -.-> O1
S1 --> G{"Source fresh?"}
O1 --> G
G -- "= unchanged" --> R["Deliver verified originals & min remaining work"]
G -- "! changed" --> H["Historical only (no completed reuse)"]
Loading
Architecture & verification boundaries
Core storage, the work DAG, e-graph quotient authority, Synapses, extraction, and the native hook/CLI binary are written in Lean 4 (zero native_decide ). OpenCode and Pi connect via thin JS/TS host wrappers ( hosts/opencode/eggshell.mjs , hosts/pi/eggshell.ts ), and Python runs local CPU FastEmbed (MiniLM) inference and NumPy scoring.
Most agent memory tools either ask an LLM to rewrite chats into lossy prose summaries or stuff vector-similar chunks into the prompt. Summaries hallucinate and go stale; similarity search alone cannot tell whether cached work is still safe to reuse.
Eggshell ships as one unified native binary with integrations for seven coding agents sharing the same .eggs/work.egg format.
Project installers preserve unrelated settings, keep chmod 700 scoped to Eggshell's owned subdirectory (never tightening ~/.local ), use crash-safe write-ahead receipts, and remove only Eggshell-owned entries on egg uninstall <agent> while keeping .egg databases intact.
Antigravity ( agy ) capture : Antigravity's PostToolUse hook omits raw tool output from stdin. Eggshell recovers tool results from untruncated GENERIC entries within the bounded 2 MiB tail of transcript_full.jsonl once flushed (and observes modified/read files from disk with hash certificates once captured). Compact-only truncated entries ( truncated_fields ), outputs exceeding the 2 MiB tail window, or events without transcriptPath are omitted rather than sealed into immutable records.
In-chat controls : Codex ( ! shell, full CLI), Pi ( /egg ), and Antigravity ( !egg via PreInvocation with empty systemMessage + user_markdown + terminate ) support in-chat controls directly. Both Pi /egg and Antigravity inline !egg enforce the same allowlist of fast session/inspection verbs with a 5-second timeout ( install , uninstall , init , warm , union , split require a terminal). On Claude Code, OpenCode, Gemini CLI, and Cursor, !egg is not interpreted by prompt hooks; use egg control <agent> --session ID <cmd> from a terminal instead.
Across 36 matched Codex pairs (12 questions distributed across the 7 workloads below × 3 independent chats per arm, GPT-5.6 Luna / xhigh on Codex App Server 0.145.0):
70.1% fewer total tokens (median reduction 85.9% ; reduced in 34/36 pairs)
114/114 required originals delivered on frozen checklists
(Token totals include cached input, uncached input, model output, and reasoning tokens. Because cached input is priced lower than uncached input, dollar cost reduction depends on your provider's cache pricing. The published study covers Codex on commit 0f2ae760 ; per-agent token studies for the other six hosts have not yet been published separately.)
Answer quality (blinded review — including where it lost):
On the six source-investigation projects , Eggshell scored 84/90 fixed checks vs 81/90 fresh (1 material error vs 0).
On the ELF core-dump diagnostic , Eggshell scored 9/18 vs 11/18 (6 material errors vs 4). Neither arm identified the actual syscall correctly, even though both the debugger label and register bytes reached the memory arm.
Holdout delivery & concurrent shared DB:
35/36 required source ranges delivered within 2.253 s per hook on original and paraphrased queries across BitBake, pyelftools, Zephyr, Linux, Redis, and xv6 (one BitBake paraphrase missed a branch).
496/496 required originals delivered and 160/160 observations committed across a 2-hour two-client shared-DB soak test (slowest hook 0.885 s , zero cross-project leaks).
Including two rejected qualification trials gives 9,486,110 fresh vs 2,623,736 Eggshell tokens. Scripted seed collection used no model tokens.
Tested macOS ARM64 runtime: commit 0f2ae760 , build job , release archive , executable SHA-256 da783c0e512195dbf3530503d2951fc6eb0b369df53930061a87ea725b264203 .
Delivery holdout runtime: dc4f41c2 .
Shared-DB soak test ran on one host over loopback; network filesystems and multi-host setups are out of scope.
Build runners from benchmarks with lake build TARGET ( source_holdout , llvm_first_hook , or llvm_study with EGGSHELL_STUDY_CLI and EGGSHELL_STUDY_MODEL ). Exact replay of the published runs requires their original snapshots, questions, and receipts.
For fresh comparisons, pin the runtime, source, snapshot, questions, model, effort, and harness; run equal repetitions with memory enabled and disabled; check first use and accumulated history separately; keep holdout tasks separate from development; review answers blind; and count all input/output tokens including cached input and failed attempts.
In your project, ask your agent to investigate a questio

[truncated]

## Original Extract

Agent memory as an incremental work cache, zero LLM calls (Lean 4) - momonpya/eggshell

GitHub - momonpya/eggshell: Agent memory as an incremental work cache, zero LLM calls (Lean 4) · GitHub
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
momonpya
eggshell Public Notifications You must be signed in to change notification settings
Star 33 ( 33 ) You must be signed in to star a repository
Agent memory as an incremental work cache, zero LLM calls (Lean 4)
Readme Apache-2.0 license Code of conduct
Code of conduct Security policy
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,452 Commits 1,452 Commits Folders and files
.github .github Eggshell Eggshell assets assets benchmarks benchmarks examples/ two-chats examples/ two-chats hosts hosts plugins/ eggshell plugins/ eggshell runtime runtime tests tests tools tools .gitignore .gitignore AGENTS.md AGENTS.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md Eggshell.lean Eggshell.lean LICENSE LICENSE Main.lean Main.lean README.md README.md SECURITY.md SECURITY.md install.sh install.sh lake-manifest.json lake-manifest.json lakefile.lean lakefile.lean lean-toolchain lean-toolchain View all files Repository files navigation
Start a new chat. Keep the evidence.
Agent memory is a cache invalidation problem, not a summarization problem.
Quickstart ·
The idea ·
Why Eggshell ·
Agents ·
Benchmarks ·
Commands ·
Privacy
Every new chat in a large codebase starts from amnesia: your agent re-reads the same files, re-runs the same searches, and burns tokens rediscovering what it already found ten minutes ago.
Eggshell is local memory for coding agents, built like an incremental work cache. It stores immutable originals — source excerpts, tool outputs, exact file locations, and dependency hashes — in a local .egg database using zero generative LLM calls (matching runs locally with Lean + CPU MiniLM). Start a new chat in the same agent or switch harnesses: Eggshell verifies source freshness, shortcuts already-done work, and delivers the verified originals.
Across 36 matched Codex pairs (12 questions across 7 large codebases × 3 independent chats per arm), Eggshell reduced total tokens by 70.1% (median 85.9% , e.g. KVM dirty log 490k → 40.7k , Android MessageQueue 900k → 86.2k ) while delivering 114/114 required originals. Benchmarks & honest caveats
Chat 1 (investigates retry_plan.py + runs unittest):
→ records immutable originals, file hashes & work DAG into .eggs/work.egg
Chat 2 (fresh chat — same agent or another supported agent):
→ checks file hashes (= unchanged), links prior work, injects exact lines & test results
→ answers directly without re-reading unchanged files
Edit retry_plan.py:
→ file hash changes (! changed)
→ downgraded to historical-only advice; completed reuse is rejected by exact-dependency checks
Quickstart
curl --proto ' =https ' --tlsv1.2 -fsSL \
https://raw.githubusercontent.com/momonpya/eggshell/main/install.sh | sh
export PATH= " ${EGGSHELL_PREFIX :- $HOME / .local} /bin: $PATH "
cd your-project
egg init
egg install claude # or: codex | opencode | pi | agy | gemini | cursor
(Requires macOS 14+ Apple Silicon or Linux ARM64/x86-64 with Python 3.12–3.14 for local CPU MiniLM; Intel Macs require macOS 13+ and Python 3.12–3.13. Set semantic_matcher = false for lexical-only mode. Codex users can also install the Codex plugin directly.)
Inspect the script before running, or verify a downloaded archive directly against its .sha256 file:
curl --proto ' =https ' --tlsv1.2 -fsSL \
https://raw.githubusercontent.com/momonpya/eggshell/main/install.sh -o install.sh
sh -n install.sh
sh install.sh # runtime only (recommended)
sh install.sh --host codex # runtime + Codex plugin
sh install.sh --host claude --project /absolute/path/to/project
To verify a release tarball manually before extraction:
curl --proto ' =https ' --tlsv1.2 -fsSLO https://github.com/momonpya/eggshell/releases/latest/download/eggshell-macos-aarch64.tar.gz
curl --proto ' =https ' --tlsv1.2 -fsSLO https://github.com/momonpya/eggshell/releases/latest/download/eggshell-macos-aarch64.tar.gz.sha256
printf ' %s %s\n ' " $( tr -d ' [:space:] ' < eggshell-macos-aarch64.tar.gz.sha256 ) " \
eggshell-macos-aarch64.tar.gz | shasum -a 256 -c -
To pass flags through a pipe, use sh -s -- --host codex .
The idea: DAG + E-graph + Synapses
Eggshell grew out of three observations about how real engineering investigations work:
Work is recorded as an immutable DAG.
Every investigation is stored as a directed acyclic graph of immutable values ( Value.lean ): tasks ( All ) decompose into file reads, searches, and commands ( Outcome ), each pinned to exact source locations and file hashes.
Similar work deserves a shortcut — so we quotient it in an e-graph.
Over that immutable DAG, Eggshell builds an e-graph via demand-driven congruence closure ( CongruenceSound.lean , Quotient.lean ) and cost-based extraction ( Extract.lean ) — selecting the valid plan that minimizes remaining open work ( openCount , then payload size). Every reference is tagged semantic (substitutable through equivalence) or exact (literal provenance and dependencies): similarity alone never authorizes reuse — only matching exact dependencies and unchanged files do.
Strict shortcuts alone lack association — so we added Synapses.
Equivalence alone is too narrow when a new question isn't identical to an old task, yet earlier reads and tool outputs hold the exact clue you need. Synapses connect work through recorded citations and tool-use links, pairing local CPU MiniLM + lexical entry points with associative traversal so related original evidence actually reaches the new chat.
flowchart LR
Q["New Chat Request"]
subgraph DAG["1. Immutable Work DAG"]
W1["Prior Task"] --> S1["Sub-work (read / test)"]
S1 --> O1["Original Outcome + File Hash"]
end
subgraph EG["2. E-graph (congruence & extraction)"]
E1["E-class shortcut (exact deps)"]
end
subgraph SYN["3. Synapses (association)"]
A1["Citation & tool-use links"]
end
Q --> E1
Q --> A1
E1 -.-> S1
A1 -.-> O1
S1 --> G{"Source fresh?"}
O1 --> G
G -- "= unchanged" --> R["Deliver verified originals & min remaining work"]
G -- "! changed" --> H["Historical only (no completed reuse)"]
Loading
Architecture & verification boundaries
Core storage, the work DAG, e-graph quotient authority, Synapses, extraction, and the native hook/CLI binary are written in Lean 4 (zero native_decide ). OpenCode and Pi connect via thin JS/TS host wrappers ( hosts/opencode/eggshell.mjs , hosts/pi/eggshell.ts ), and Python runs local CPU FastEmbed (MiniLM) inference and NumPy scoring.
Most agent memory tools either ask an LLM to rewrite chats into lossy prose summaries or stuff vector-similar chunks into the prompt. Summaries hallucinate and go stale; similarity search alone cannot tell whether cached work is still safe to reuse.
Eggshell ships as one unified native binary with integrations for seven coding agents sharing the same .eggs/work.egg format.
Project installers preserve unrelated settings, keep chmod 700 scoped to Eggshell's owned subdirectory (never tightening ~/.local ), use crash-safe write-ahead receipts, and remove only Eggshell-owned entries on egg uninstall <agent> while keeping .egg databases intact.
Antigravity ( agy ) capture : Antigravity's PostToolUse hook omits raw tool output from stdin. Eggshell recovers tool results from untruncated GENERIC entries within the bounded 2 MiB tail of transcript_full.jsonl once flushed (and observes modified/read files from disk with hash certificates once captured). Compact-only truncated entries ( truncated_fields ), outputs exceeding the 2 MiB tail window, or events without transcriptPath are omitted rather than sealed into immutable records.
In-chat controls : Codex ( ! shell, full CLI), Pi ( /egg ), and Antigravity ( !egg via PreInvocation with empty systemMessage + user_markdown + terminate ) support in-chat controls directly. Both Pi /egg and Antigravity inline !egg enforce the same allowlist of fast session/inspection verbs with a 5-second timeout ( install , uninstall , init , warm , union , split require a terminal). On Claude Code, OpenCode, Gemini CLI, and Cursor, !egg is not interpreted by prompt hooks; use egg control <agent> --session ID <cmd> from a terminal instead.
Across 36 matched Codex pairs (12 questions distributed across the 7 workloads below × 3 independent chats per arm, GPT-5.6 Luna / xhigh on Codex App Server 0.145.0):
70.1% fewer total tokens (median reduction 85.9% ; reduced in 34/36 pairs)
114/114 required originals delivered on frozen checklists
(Token totals include cached input, uncached input, model output, and reasoning tokens. Because cached input is priced lower than uncached input, dollar cost reduction depends on your provider's cache pricing. The published study covers Codex on commit 0f2ae760 ; per-agent token studies for the other six hosts have not yet been published separately.)
Answer quality (blinded review — including where it lost):
On the six source-investigation projects , Eggshell scored 84/90 fixed checks vs 81/90 fresh (1 material error vs 0).
On the ELF core-dump diagnostic , Eggshell scored 9/18 vs 11/18 (6 material errors vs 4). Neither arm identified the actual syscall correctly, even though both the debugger label and register bytes reached the memory arm.
Holdout delivery & concurrent shared DB:
35/36 required source ranges delivered within 2.253 s per hook on original and paraphrased queries across BitBake, pyelftools, Zephyr, Linux, Redis, and xv6 (one BitBake paraphrase missed a branch).
496/496 required originals delivered and 160/160 observations committed across a 2-hour two-client shared-DB soak test (slowest hook 0.885 s , zero cross-project leaks).
Including two rejected qualification trials gives 9,486,110 fresh vs 2,623,736 Eggshell tokens. Scripted seed collection used no model tokens.
Tested macOS ARM64 runtime: commit 0f2ae760 , build job , release archive , executable SHA-256 da783c0e512195dbf3530503d2951fc6eb0b369df53930061a87ea725b264203 .
Delivery holdout runtime: dc4f41c2 .
Shared-DB soak test ran on one host over loopback; network filesystems and multi-host setups are out of scope.
Build runners from benchmarks with lake build TARGET ( source_holdout , llvm_first_hook , or llvm_study with EGGSHELL_STUDY_CLI and EGGSHELL_STUDY_MODEL ). Exact replay of the published runs requires their original snapshots, questions, and receipts.
For fresh comparisons, pin the runtime, source, snapshot, questions, model, effort, and harness; run equal repetitions with memory enabled and disabled; check first use and accumulated history separately; keep holdout tasks separate from development; review answers blind; and count all input/output tokens including cached input and failed attempts.
In your project, ask your agent to investigate a questio

[truncated]
