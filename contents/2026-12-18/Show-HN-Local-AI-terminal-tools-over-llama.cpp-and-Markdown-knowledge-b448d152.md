---
source: "https://github.com/Dmytroportianka/local-ai-toolkit"
hn_url: "https://news.ycombinator.com/item?id=50958671"
title: "Show HN: Local AI terminal tools over llama.cpp and Markdown knowledge"
article_title: "GitHub - Dmytroportianka/local-ai-toolkit · GitHub"
image: "https://opengraph.githubassets.com/767125b85da379579a8741ca6f97f178c9d99768e996f486f86eb0e15ce6092d/Dmytroportianka/local-ai-toolkit"
author: "DmytroPortianka"
captured_at: "2026-12-18T23:23:12Z"
capture_tool: "hn-digest"
hn_id: 50958671
score: 1
comments: 0
posted_at: "2026-12-18T23:04:12Z"
tags:
  - hacker-news
---

# Show HN: Local AI terminal tools over llama.cpp and Markdown knowledge

- HN: [50958671](https://news.ycombinator.com/item?id=50958671)
- Source: [github.com](https://github.com/Dmytroportianka/local-ai-toolkit)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T23:04:12Z

## Translation

Title: Show HN: Local AI terminal tools over llama.cpp and Markdown knowledge
Article title: GitHub - Dmytroportianka/local-ai-toolkit · GitHub
Description: Contribute to Dmytroportianka/local-ai-toolkit development by creating an account on GitHub.

Article text:
GitHub - Dmytroportianka/local-ai-toolkit · GitHub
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
Dmytroportianka
local-ai-toolkit Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
6 Commits 6 Commits Folders and files
.github/ workflows .github/ workflows bin bin docs docs lib lib templates templates tests tests .gitignore .gitignore AGENTS.md AGENTS.md LICENSE LICENSE README.md README.md SETUP.md SETUP.md View all files Repository files navigation
Food for your coding agent (Codex, Claude Code, Antigravity / AGY, OpenCode) — feed this repo to your agent and it will interactively set up and tune your own small terminal AI toolkit backed by local llama.cpp models for your exact hardware, OS, and shell.
🌐 GitHub Page: https://dmytroportianka.github.io/local-ai-toolkit/
Built for local-model, loopback-only inference ( 127.0.0.1 / ::1 / localhost over plain http:// , with HTTP proxies and redirects disabled by default; non-loopback hosts are refused unless LOCAL_AI_ALLOW_REMOTE=1 ), offline locations (flights, trains, zero Wi-Fi), and everyday terminal speed — with no cloud inference APIs, no subscriptions, and no hardcoded machine flags.
Command
Model
Purpose
ai
Local text LLM
Quick terminal Q&A, piped diffs/logs, or Q&A from tagged files ( --tag [tag] , --auto-tag , --group )
aicmd
Local text LLM
Natural language → runnable shell command with [r]un/[c]opy/[e]dit/[?]explain/[a]refine/[N]o
aitag
Local decision model ( Laya )
Single-pass document grouping & multi-tagging into SQLite + user.xdg.tags xattrs
aisearch
Local text LLM + cache
Agentic search across PDFs/docs/notes + instant --tag / --group filters
ailearn
Local text LLM
Reads man , package info, and script headers (passive by default; --exec-help opt-in for named tools only) into Markdown tool cards
ainote
Local decision model ( Laya )
Capture thoughts into Obsidian/notes with topic splitting, tags, [[wikilinks]] , and expiry detection
aihelp
(instant, no LLM)
Cheat sheet, reindex maintenance table, and live llama.cpp + folder status
opencode-local
Local text LLM
Launch OpenCode strictly against your local llama.cpp server ( --standalone )
Install with Your Coding Agent (Recommended)
Clone this repository:
git clone https://github.com/Dmytroportianka/local-ai-toolkit.git local-ai-toolkit
cd local-ai-toolkit
Open your coding agent (OpenCode, Claude Code, Codex, Antigravity, etc.) in this directory and ask:
"Follow SETUP.md to install and tune local-ai-toolkit for my machine."
Probe your OS, shell ( fish / zsh / bash ), CPU, RAM, and GPU.
Benchmark CPU vs. GPU ( llama bench ) to choose fast, stable llama service flags.
Pick models sized for your hardware and write ~/.config/ai-knowledge/server.json .
Install lib/ + bin/ into ~/.local/ and seed ~/.config/ai-knowledge/ from your own shell history and tools.
Run an end-to-end verification suite before finishing.
local-ai-toolkit/
├── .github/workflows/ci.yml # Python compile, unit tests, and CLI --help smoke checks
├── README.md # Overview & agent-first install instructions
├── AGENTS.md # Entry point for coding agents
├── SETUP.md # Interactive setup & tuning wizard for coding agents
├── bin/ # Portable Python 3 CLI tools (stdlib-only)
├── lib/ # Shared cross-platform config, KB, SQLite, and llama.cpp client helpers
├── templates/ # Clean starter templates for ~/.config/ai-knowledge/
└── tests/ # Unit tests (no LLM server or network required)
Security, Privacy & Testing
What the code enforces—and what it does not:
Loopback-only local model calls : lib/local_ai_kb.py validates host in ~/.config/llama.cpp/service.json , --host in ~/.config/ai-knowledge/server.json , LLAMA_ARG_HOST , and every request URL in urlopen_local() against loopback addresses ( 127.0.0.1 , ::1 , localhost ) over http:// , with HTTP_PROXY / ALL_PROXY ignored and HTTP redirects disabled. Non-loopback endpoints are refused unless LOCAL_AI_ALLOW_REMOTE=1 is explicitly set.
Not "private by magic" : Inference runs against a local llama.cpp server rather than a cloud API, but notes, tool cards, and ~/.cache/aisearch/index.sqlite are stored in plaintext on your local disk (respecting your OS file permissions). Initial model downloads ( llama download ) and any cloud coding agent you use to run SETUP.md still use the network; opencode-local only locks OpenCode's provider config to llama-cpp and does not sandbox OpenCode itself.
Passive tool inspection : ailearn only reads script headers, package metadata, and man pages by default. Running <tool> --help requires explicit --exec-help on named tools only (cannot be combined with --sync or --from-history , runs in an empty temp dir with a 3s timeout, no -h fallback, not a sandbox).
Confirmation before execution : aicmd never auto-executes (prints only with -p / --print or non-TTY stdin/stdout), rejects control/escape characters, requires [r]un before executing, and requires typing RUN for commands matching heuristic destructive-command patterns (not a security boundary).
Local storage : Personal notes, folder maps, tool cards, and tag taxonomies live in ~/.config/ai-knowledge/ ; extraction cache and tags live in ~/.cache/aisearch/index.sqlite (WAL mode) and optional Linux user.xdg.tags extended attributes.
python3 -m unittest discover -s tests -v
About
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Contribute to Dmytroportianka/local-ai-toolkit development by creating an account on GitHub.

GitHub - Dmytroportianka/local-ai-toolkit · GitHub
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
Dmytroportianka
local-ai-toolkit Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
6 Commits 6 Commits Folders and files
.github/ workflows .github/ workflows bin bin docs docs lib lib templates templates tests tests .gitignore .gitignore AGENTS.md AGENTS.md LICENSE LICENSE README.md README.md SETUP.md SETUP.md View all files Repository files navigation
Food for your coding agent (Codex, Claude Code, Antigravity / AGY, OpenCode) — feed this repo to your agent and it will interactively set up and tune your own small terminal AI toolkit backed by local llama.cpp models for your exact hardware, OS, and shell.
🌐 GitHub Page: https://dmytroportianka.github.io/local-ai-toolkit/
Built for local-model, loopback-only inference ( 127.0.0.1 / ::1 / localhost over plain http:// , with HTTP proxies and redirects disabled by default; non-loopback hosts are refused unless LOCAL_AI_ALLOW_REMOTE=1 ), offline locations (flights, trains, zero Wi-Fi), and everyday terminal speed — with no cloud inference APIs, no subscriptions, and no hardcoded machine flags.
Command
Model
Purpose
ai
Local text LLM
Quick terminal Q&A, piped diffs/logs, or Q&A from tagged files ( --tag [tag] , --auto-tag , --group )
aicmd
Local text LLM
Natural language → runnable shell command with [r]un/[c]opy/[e]dit/[?]explain/[a]refine/[N]o
aitag
Local decision model ( Laya )
Single-pass document grouping & multi-tagging into SQLite + user.xdg.tags xattrs
aisearch
Local text LLM + cache
Agentic search across PDFs/docs/notes + instant --tag / --group filters
ailearn
Local text LLM
Reads man , package info, and script headers (passive by default; --exec-help opt-in for named tools only) into Markdown tool cards
ainote
Local decision model ( Laya )
Capture thoughts into Obsidian/notes with topic splitting, tags, [[wikilinks]] , and expiry detection
aihelp
(instant, no LLM)
Cheat sheet, reindex maintenance table, and live llama.cpp + folder status
opencode-local
Local text LLM
Launch OpenCode strictly against your local llama.cpp server ( --standalone )
Install with Your Coding Agent (Recommended)
Clone this repository:
git clone https://github.com/Dmytroportianka/local-ai-toolkit.git local-ai-toolkit
cd local-ai-toolkit
Open your coding agent (OpenCode, Claude Code, Codex, Antigravity, etc.) in this directory and ask:
"Follow SETUP.md to install and tune local-ai-toolkit for my machine."
Probe your OS, shell ( fish / zsh / bash ), CPU, RAM, and GPU.
Benchmark CPU vs. GPU ( llama bench ) to choose fast, stable llama service flags.
Pick models sized for your hardware and write ~/.config/ai-knowledge/server.json .
Install lib/ + bin/ into ~/.local/ and seed ~/.config/ai-knowledge/ from your own shell history and tools.
Run an end-to-end verification suite before finishing.
local-ai-toolkit/
├── .github/workflows/ci.yml # Python compile, unit tests, and CLI --help smoke checks
├── README.md # Overview & agent-first install instructions
├── AGENTS.md # Entry point for coding agents
├── SETUP.md # Interactive setup & tuning wizard for coding agents
├── bin/ # Portable Python 3 CLI tools (stdlib-only)
├── lib/ # Shared cross-platform config, KB, SQLite, and llama.cpp client helpers
├── templates/ # Clean starter templates for ~/.config/ai-knowledge/
└── tests/ # Unit tests (no LLM server or network required)
Security, Privacy & Testing
What the code enforces—and what it does not:
Loopback-only local model calls : lib/local_ai_kb.py validates host in ~/.config/llama.cpp/service.json , --host in ~/.config/ai-knowledge/server.json , LLAMA_ARG_HOST , and every request URL in urlopen_local() against loopback addresses ( 127.0.0.1 , ::1 , localhost ) over http:// , with HTTP_PROXY / ALL_PROXY ignored and HTTP redirects disabled. Non-loopback endpoints are refused unless LOCAL_AI_ALLOW_REMOTE=1 is explicitly set.
Not "private by magic" : Inference runs against a local llama.cpp server rather than a cloud API, but notes, tool cards, and ~/.cache/aisearch/index.sqlite are stored in plaintext on your local disk (respecting your OS file permissions). Initial model downloads ( llama download ) and any cloud coding agent you use to run SETUP.md still use the network; opencode-local only locks OpenCode's provider config to llama-cpp and does not sandbox OpenCode itself.
Passive tool inspection : ailearn only reads script headers, package metadata, and man pages by default. Running <tool> --help requires explicit --exec-help on named tools only (cannot be combined with --sync or --from-history , runs in an empty temp dir with a 3s timeout, no -h fallback, not a sandbox).
Confirmation before execution : aicmd never auto-executes (prints only with -p / --print or non-TTY stdin/stdout), rejects control/escape characters, requires [r]un before executing, and requires typing RUN for commands matching heuristic destructive-command patterns (not a security boundary).
Local storage : Personal notes, folder maps, tool cards, and tag taxonomies live in ~/.config/ai-knowledge/ ; extraction cache and tags live in ~/.cache/aisearch/index.sqlite (WAL mode) and optional Linux user.xdg.tags extended attributes.
python3 -m unittest discover -s tests -v
About
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
