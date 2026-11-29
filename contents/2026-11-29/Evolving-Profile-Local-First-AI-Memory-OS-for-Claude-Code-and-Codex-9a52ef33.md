---
source: "https://github.com/ccygod/evolving-profile"
hn_url: "https://news.ycombinator.com/item?id=50685191"
title: "Evolving Profile – Local-First AI Memory OS for Claude Code and Codex"
article_title: "GitHub - ccygod/evolving-profile: Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT). · GitHub"
image: "https://repository-images.githubusercontent.com/1383680853/c3d63004-4da5-48d9-93f4-e312f9c3de72"
author: "ccygod"
captured_at: "2026-11-29T05:54:50Z"
capture_tool: "hn-digest"
hn_id: 50685191
score: 2
comments: 0
posted_at: "2026-11-29T05:11:13Z"
tags:
  - hacker-news
---

# Evolving Profile – Local-First AI Memory OS for Claude Code and Codex

- HN: [50685191](https://news.ycombinator.com/item?id=50685191)
- Source: [github.com](https://github.com/ccygod/evolving-profile)
- Score: 2
- Comments: 0
- Posted: 2026-11-29T05:11:13Z

## Translation

Title: Evolving Profile – Local-First AI Memory OS for Claude Code and Codex
Article title: GitHub - ccygod/evolving-profile: Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT). · GitHub
Description: Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT). - ccygod/evolving-profile

Article text:
GitHub - ccygod/evolving-profile: Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT). · GitHub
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
ccygod
evolving-profile Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT).
ccygod.github.io/evolving-profile/ Topics
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
102 Commits 102 Commits Folders and files
.github .github api api benchmarks benchmarks claude-code claude-code config config console console controller controller docs docs evolving-client evolving-client guidance guidance ham-os ham-os host-adapter host-adapter scripts scripts status status v6 v6 .env.example .env.example .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG-3.0.md CHANGELOG-3.0.md CHANGELOG-4.0.md CHANGELOG-4.0.md CHANGELOG-5.0.md CHANGELOG-5.0.md CHANGELOG-5.1.md CHANGELOG-5.1.md CHANGELOG-6.0.md CHANGELOG-6.0.md CHANGELOG-6.1.md CHANGELOG-6.1.md CHANGELOG-6.2.md CHANGELOG-6.2.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE NOTICE.md NOTICE.md README-中文.md README-中文.md README.md README.md SECURITY.md SECURITY.md VERSION VERSION package-lock.json package-lock.json package.json package.json View all files Repository files navigation
Say Goodbye to Toy Memory That Only Stores Summaries — Give Every AI You Use a Real Local Brain, Built for Hard Battles
94.6% PersonaMem-32K · 164ms Recall · 75K-Scale Governance · Zero Bytes Uploaded to the Cloud
Put your agents into a real high-pressure workflow and flat summaries / vector RAG / endless MEMORY.md files hit four walls: incomplete recall , imprecise writing , token blowouts , and no lessons learned . Evolving Profile 6.2 breaks all four with 7 engineered combos — shared across Claude Code, Claude Desktop, OpenAI Codex, Antigravity, Trae, WorkBuddy & Doubao Work.
Why power users switch to EP on day one: 94.6% (35/37) strictly blind on PersonaMem-32K ( 100% across 4 core categories) · 91.7% (11/12) on LongMemEval-S · 164.5 ms median recall · 100% original-source attribution ( read_source ) · battle-tested on 75,000+ real production memories with -52.7% smaller HNSW indexes and 18.3% → 0% low-value noise. ( Reproduce every number → )
🌐 Official Site · ▶ YouTube (EN) · 📺 Bilibili (中文) · 简体中文 · Quick Start · 7 Combos · 75K Benchmarks
🎬 Official Launch Film (5 min · English — Plays Inline)
ep-promo-v9-en-web.mp4
🇨🇳 中文官方发布片（5 分钟完整版 · 点击展开在线播放） · Full 1080p HD downloads in v6.2.2 Release
ep-promo-v9-zh-web.mp4
Why Evolving Profile?
Most cross-agent memory tools squeeze conversations into flat summaries, dump keywords into a vector database, or keep growing one endless MEMORY.md . That works for simple Q&A—until real high-pressure work hits four shared dead ends :
Incomplete recall — Ask "List every client project I built in the last 3 months" and vector top-k misses half of them.
Imprecise, AI-sounding writing — A flat "user likes concise" tag can't combine your nuanced writing habits with the tangled web of you, your company, clients, and the current project.
Token blowouts — Traditional memory only has two settings: a thin summary or 10,000 words of raw transcript.
No lessons learned — When an agent spends two hours climbing out of a pit, the next session or next tool falls right back in.
Evolving Profile (EP 6.2) breaks all four walls with 7 engineered combos running 100% locally on your machine:
1. Five-Dimensional Conditional Preferences (Not a Flat "Likes" List)
Human preferences are conditional—how you want a quick bug fix explained is not how you want an executive report written. EP distills cross-session behavior and corrections into 5 structured dimensions :
Communication & Presentation — structure, tone, formatting, evidence style
Learning & Comprehension — explanation depth, analogies, causal-first breakdowns
Analysis & Decision-Making — ranked recommendations, explicit trade-offs, boundary-first framing
Execution & Collaboration — pre-task scoping, verification gates, skill/tool routing
Quality & Delivery — review checklists, layout rules, regression acceptance
Every preference unit carries explicit conditions , exceptions , scope_level ( global / project_scoped / task_local ), and enforcement ( hard_guardrail / default_policy / soft_style ), backed by SQLite triggers enforcing immutable active revisions .
2. Three Memory Planes + Bi-Temporal Entity State
EP never mixes unverified guesses with confirmed facts or agent debugging logs:
User Memory Plane : Long-term facts, experiences, observations, plus bi-temporal entity_state ( valid_from / valid_to / superseded_by ) so mutable project/service status never conflicts with immutable historical facts.
5D Preference Plane : Active, reviewed, conditional collaboration rules projected per prompt.
Reusable Agent Experience Plane : What the agent tried, why it failed, how it recovered, and whether recovery was verified.
Candidates are navigated first via a lightweight topic catalog and expanded on demand via read_source —cutting prompt token waste while keeping every claim traceable.
3. One Local Brain Across 6+ AI Hosts
One local Bank can be fed and queried simultaneously by Codex , Claude Code CLI , Claude Desktop (Cowork/local sessions) , Antigravity , Trae , WorkBuddy , and Doubao Work (plus Hermes and any standard MCP client). Host-adaptive bridges automatically tag origin_agent , strip noisy tool/thinking dumps, and keep only human-visible signal.
4. Production-Proven Storage & Retrieval Governance ( v6.2 )
Measured on a real macOS installation with ~75,000 memory units using the built-in reproducible benchmark ( v6/storage_bench.py , frozen prompts & known items before/after):
Run python -m v6.storage_bench on your own bank to reproduce before/after numbers. Full methodology in CHANGELOG-6.2.md . Reproducible PersonaMem-32K & LongMemEval-S isolated benchmarks ( ep_sota = cheap local ingestion + multi-facet recall + chronological read_source readback): 94.6% (35/37) strictly blind on PersonaMem-32K with a frontier host agent ( 100% on Preference Evolution 9/9, New Ideas 6/6, Preference Recs 5/5 & Generalizing 4/4 at 164.5 ms p50) and 91.7% (11/12) on LongMemEval-S ( 100% on 5/6 categories at 102.5 ms p50, 100% source attribution) — full runners & raw JSONs in benchmarks/ .
5. Interactive Web Console: Linear/Obsidian Dual-Theme Workspace, Constellations & 0.5s Prompt Journey
Independent Dual-Theme Workspace : Warm Alabaster light mode + Deep Obsidian dark mode, collapsible 3-plane grouped navigation ( Memory Planes · Retrieval & Sources · Observability & Ops ), segmented pill sub-tabs, and a dot-grid memory constellation canvas.
Data-Driven "Prompt Journey" Link Map : Inspect any prompt's exact path across the serial spine and parallel User Memory / Agent Memory / External RAG lanes, with per-node receipt counts (loads in 0.5–0.7s ).
Unified Memory & Preference Constellations : Explore facts, experiences, entities, hard_guardrail preferences, and dimmed warm/low-value nodes with full click-to-source traceability.
Live-Reloading MCP Server : Stdio MCP adapter fingerprints its own source and reloads in place via exec without dropping active host connections ( EP_MCP_LIVE_RELOAD=0 to disable), paired with JSON-RPC -32602 validation, failure audit, and mcp-schema-drift.jsonl .
Unified Local Model Router ( :12095 ) : OpenAI-compatible gateway across 6 scopes ( default , context , retain , consolidation , reflect , guidance ) with circuit breaking and provider failover.
Zero-Shell Pure-Python Scheduler ( :12096 ) : 13 unified background jobs + file-watcher wakeups across macOS, Windows, and Linux.
Hardware-Adaptive Postgres 18 / pgvector 0.8 Auto-Tuner ( v6/pg_autotune.py ): Computes RAM/CPU-safe settings and enables hnsw.iterative_scan = 'relaxed_order' .
flowchart LR
subgraph Hosts["AI Hosts (Shared Local Brain)"]
H1["Claude Code / Desktop"]
H2["OpenAI Codex"]
H3["Antigravity / Trae / MCP"]
end
subgraph ControlPlane["Evolving Profile 6.2 Control Plane (127.0.0.1)"]
MCP["Live-Reload MCP & Hook Bridge<br/>Prompt Binding · Schema/Failure Audit"]
CTRL["QueryController (:12079)<br/>Navigate-First · Budgeted Recall · Readback"]
PREF["5D Preference Engine (SQLite)<br/>Conditions · Guardrails · Immutable Revisions"]
ROUTER["Local Model Router (:12095)<br/>6 Scopes · Failover · Circuit Breaker"]
DAEMON["Pure-Python Daemon (:12096)<br/>13 Jobs · Tiering · Retention · Hygiene"]
end
subgraph Storage["EP Storage Engine (PostgreSQL 18 + pgvector 0.8 halfvec)"]
API["Memory API (:8888)<br/>Retain · Recall · Reflect"]
DB["PostgreSQL + halfvec HNSW<br/>User Facts · Entity State · Agent Experience · Warm Archive"]
end
UI["Web Console (:9999)<br/>Constellations · Prompt Journey · Config"]
Hosts <--> MCP
MCP <--> CTRL
CTRL <--> PREF
CTRL <--> API
DAEMON --> API
DAEMON --> DB
API <--> ROUTER
API <--> DB
UI <--> API
UI <--> CTRL
Loading
Python 3.11+ , uv , Node.js 20.9+ , npm , and git
PostgreSQL + pgvector (pgvector 0.8+ recommended for halfvec & iterative HNSW scan)
Your own Chat + Embedding API provider credentials (no hosted lock-in)
1. Clone & Install (macOS / Linux / Windows PowerShell)
git clone https://github.com/ccygod/evolving-profile.git
cd evolving-profile
uv run --python 3.11 scripts/install.py --mode local
On Windows PowerShell (no WSL required):
.\scripts\install.ps1
Pass --no-autostart / -NoAutostart for build-only installation. Use --dry-run to preview without writing files.
Fill your database and model provider settings in the generated .env (see api/README.md ). Use the same Bank ID across API, Controller, and host config.
# Terminal 1 — Memory API
uv run --project api --env-file .env evolving-profile-api --host 127.0.0.1 --port 8888 --workers 1
# Terminal 2 — Web Console
node --env-file=.env console/bin/cli.js --hostname 127.0.0.1 --port 9999 --api-url http://127.0.0.1:8888
Open http://127.0.0.1:9999 to create your Bank and explore the Console. For full Controller, Hook, Daemon, and Host MCP setup, follow docs/DEPLOYMENT.md and docs/HOST-SETUP.md .
Full per-host checklists: docs/AGENT-SETUP.md · Day-to-day agent rules: docs/AGENT-USAGE.md .
Scope, Privacy & Honest Boundaries
Single-user, local-first by design : Services

[truncated]

## Original Extract

Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT). - ccygod/evolving-profile

GitHub - ccygod/evolving-profile: Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT). · GitHub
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
ccygod
evolving-profile Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
Local-First AI Memory OS built for hard battles — 7 combos: Master Router, 5D Conditional Preferences, 3-Layer Scenario Summaries, Entity Graph, Tiered Recall/Research, Agent Process Memory & Live Trace Graph (94.6% PersonaMem-32K, 0 bytes to cloud, MIT).
ccygod.github.io/evolving-profile/ Topics
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
102 Commits 102 Commits Folders and files
.github .github api api benchmarks benchmarks claude-code claude-code config config console console controller controller docs docs evolving-client evolving-client guidance guidance ham-os ham-os host-adapter host-adapter scripts scripts status status v6 v6 .env.example .env.example .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG-3.0.md CHANGELOG-3.0.md CHANGELOG-4.0.md CHANGELOG-4.0.md CHANGELOG-5.0.md CHANGELOG-5.0.md CHANGELOG-5.1.md CHANGELOG-5.1.md CHANGELOG-6.0.md CHANGELOG-6.0.md CHANGELOG-6.1.md CHANGELOG-6.1.md CHANGELOG-6.2.md CHANGELOG-6.2.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE NOTICE.md NOTICE.md README-中文.md README-中文.md README.md README.md SECURITY.md SECURITY.md VERSION VERSION package-lock.json package-lock.json package.json package.json View all files Repository files navigation
Say Goodbye to Toy Memory That Only Stores Summaries — Give Every AI You Use a Real Local Brain, Built for Hard Battles
94.6% PersonaMem-32K · 164ms Recall · 75K-Scale Governance · Zero Bytes Uploaded to the Cloud
Put your agents into a real high-pressure workflow and flat summaries / vector RAG / endless MEMORY.md files hit four walls: incomplete recall , imprecise writing , token blowouts , and no lessons learned . Evolving Profile 6.2 breaks all four with 7 engineered combos — shared across Claude Code, Claude Desktop, OpenAI Codex, Antigravity, Trae, WorkBuddy & Doubao Work.
Why power users switch to EP on day one: 94.6% (35/37) strictly blind on PersonaMem-32K ( 100% across 4 core categories) · 91.7% (11/12) on LongMemEval-S · 164.5 ms median recall · 100% original-source attribution ( read_source ) · battle-tested on 75,000+ real production memories with -52.7% smaller HNSW indexes and 18.3% → 0% low-value noise. ( Reproduce every number → )
🌐 Official Site · ▶ YouTube (EN) · 📺 Bilibili (中文) · 简体中文 · Quick Start · 7 Combos · 75K Benchmarks
🎬 Official Launch Film (5 min · English — Plays Inline)
ep-promo-v9-en-web.mp4
🇨🇳 中文官方发布片（5 分钟完整版 · 点击展开在线播放） · Full 1080p HD downloads in v6.2.2 Release
ep-promo-v9-zh-web.mp4
Why Evolving Profile?
Most cross-agent memory tools squeeze conversations into flat summaries, dump keywords into a vector database, or keep growing one endless MEMORY.md . That works for simple Q&A—until real high-pressure work hits four shared dead ends :
Incomplete recall — Ask "List every client project I built in the last 3 months" and vector top-k misses half of them.
Imprecise, AI-sounding writing — A flat "user likes concise" tag can't combine your nuanced writing habits with the tangled web of you, your company, clients, and the current project.
Token blowouts — Traditional memory only has two settings: a thin summary or 10,000 words of raw transcript.
No lessons learned — When an agent spends two hours climbing out of a pit, the next session or next tool falls right back in.
Evolving Profile (EP 6.2) breaks all four walls with 7 engineered combos running 100% locally on your machine:
1. Five-Dimensional Conditional Preferences (Not a Flat "Likes" List)
Human preferences are conditional—how you want a quick bug fix explained is not how you want an executive report written. EP distills cross-session behavior and corrections into 5 structured dimensions :
Communication & Presentation — structure, tone, formatting, evidence style
Learning & Comprehension — explanation depth, analogies, causal-first breakdowns
Analysis & Decision-Making — ranked recommendations, explicit trade-offs, boundary-first framing
Execution & Collaboration — pre-task scoping, verification gates, skill/tool routing
Quality & Delivery — review checklists, layout rules, regression acceptance
Every preference unit carries explicit conditions , exceptions , scope_level ( global / project_scoped / task_local ), and enforcement ( hard_guardrail / default_policy / soft_style ), backed by SQLite triggers enforcing immutable active revisions .
2. Three Memory Planes + Bi-Temporal Entity State
EP never mixes unverified guesses with confirmed facts or agent debugging logs:
User Memory Plane : Long-term facts, experiences, observations, plus bi-temporal entity_state ( valid_from / valid_to / superseded_by ) so mutable project/service status never conflicts with immutable historical facts.
5D Preference Plane : Active, reviewed, conditional collaboration rules projected per prompt.
Reusable Agent Experience Plane : What the agent tried, why it failed, how it recovered, and whether recovery was verified.
Candidates are navigated first via a lightweight topic catalog and expanded on demand via read_source —cutting prompt token waste while keeping every claim traceable.
3. One Local Brain Across 6+ AI Hosts
One local Bank can be fed and queried simultaneously by Codex , Claude Code CLI , Claude Desktop (Cowork/local sessions) , Antigravity , Trae , WorkBuddy , and Doubao Work (plus Hermes and any standard MCP client). Host-adaptive bridges automatically tag origin_agent , strip noisy tool/thinking dumps, and keep only human-visible signal.
4. Production-Proven Storage & Retrieval Governance ( v6.2 )
Measured on a real macOS installation with ~75,000 memory units using the built-in reproducible benchmark ( v6/storage_bench.py , frozen prompts & known items before/after):
Run python -m v6.storage_bench on your own bank to reproduce before/after numbers. Full methodology in CHANGELOG-6.2.md . Reproducible PersonaMem-32K & LongMemEval-S isolated benchmarks ( ep_sota = cheap local ingestion + multi-facet recall + chronological read_source readback): 94.6% (35/37) strictly blind on PersonaMem-32K with a frontier host agent ( 100% on Preference Evolution 9/9, New Ideas 6/6, Preference Recs 5/5 & Generalizing 4/4 at 164.5 ms p50) and 91.7% (11/12) on LongMemEval-S ( 100% on 5/6 categories at 102.5 ms p50, 100% source attribution) — full runners & raw JSONs in benchmarks/ .
5. Interactive Web Console: Linear/Obsidian Dual-Theme Workspace, Constellations & 0.5s Prompt Journey
Independent Dual-Theme Workspace : Warm Alabaster light mode + Deep Obsidian dark mode, collapsible 3-plane grouped navigation ( Memory Planes · Retrieval & Sources · Observability & Ops ), segmented pill sub-tabs, and a dot-grid memory constellation canvas.
Data-Driven "Prompt Journey" Link Map : Inspect any prompt's exact path across the serial spine and parallel User Memory / Agent Memory / External RAG lanes, with per-node receipt counts (loads in 0.5–0.7s ).
Unified Memory & Preference Constellations : Explore facts, experiences, entities, hard_guardrail preferences, and dimmed warm/low-value nodes with full click-to-source traceability.
Live-Reloading MCP Server : Stdio MCP adapter fingerprints its own source and reloads in place via exec without dropping active host connections ( EP_MCP_LIVE_RELOAD=0 to disable), paired with JSON-RPC -32602 validation, failure audit, and mcp-schema-drift.jsonl .
Unified Local Model Router ( :12095 ) : OpenAI-compatible gateway across 6 scopes ( default , context , retain , consolidation , reflect , guidance ) with circuit breaking and provider failover.
Zero-Shell Pure-Python Scheduler ( :12096 ) : 13 unified background jobs + file-watcher wakeups across macOS, Windows, and Linux.
Hardware-Adaptive Postgres 18 / pgvector 0.8 Auto-Tuner ( v6/pg_autotune.py ): Computes RAM/CPU-safe settings and enables hnsw.iterative_scan = 'relaxed_order' .
flowchart LR
subgraph Hosts["AI Hosts (Shared Local Brain)"]
H1["Claude Code / Desktop"]
H2["OpenAI Codex"]
H3["Antigravity / Trae / MCP"]
end
subgraph ControlPlane["Evolving Profile 6.2 Control Plane (127.0.0.1)"]
MCP["Live-Reload MCP & Hook Bridge<br/>Prompt Binding · Schema/Failure Audit"]
CTRL["QueryController (:12079)<br/>Navigate-First · Budgeted Recall · Readback"]
PREF["5D Preference Engine (SQLite)<br/>Conditions · Guardrails · Immutable Revisions"]
ROUTER["Local Model Router (:12095)<br/>6 Scopes · Failover · Circuit Breaker"]
DAEMON["Pure-Python Daemon (:12096)<br/>13 Jobs · Tiering · Retention · Hygiene"]
end
subgraph Storage["EP Storage Engine (PostgreSQL 18 + pgvector 0.8 halfvec)"]
API["Memory API (:8888)<br/>Retain · Recall · Reflect"]
DB["PostgreSQL + halfvec HNSW<br/>User Facts · Entity State · Agent Experience · Warm Archive"]
end
UI["Web Console (:9999)<br/>Constellations · Prompt Journey · Config"]
Hosts <--> MCP
MCP <--> CTRL
CTRL <--> PREF
CTRL <--> API
DAEMON --> API
DAEMON --> DB
API <--> ROUTER
API <--> DB
UI <--> API
UI <--> CTRL
Loading
Python 3.11+ , uv , Node.js 20.9+ , npm , and git
PostgreSQL + pgvector (pgvector 0.8+ recommended for halfvec & iterative HNSW scan)
Your own Chat + Embedding API provider credentials (no hosted lock-in)
1. Clone & Install (macOS / Linux / Windows PowerShell)
git clone https://github.com/ccygod/evolving-profile.git
cd evolving-profile
uv run --python 3.11 scripts/install.py --mode local
On Windows PowerShell (no WSL required):
.\scripts\install.ps1
Pass --no-autostart / -NoAutostart for build-only installation. Use --dry-run to preview without writing files.
Fill your database and model provider settings in the generated .env (see api/README.md ). Use the same Bank ID across API, Controller, and host config.
# Terminal 1 — Memory API
uv run --project api --env-file .env evolving-profile-api --host 127.0.0.1 --port 8888 --workers 1
# Terminal 2 — Web Console
node --env-file=.env console/bin/cli.js --hostname 127.0.0.1 --port 9999 --api-url http://127.0.0.1:8888
Open http://127.0.0.1:9999 to create your Bank and explore the Console. For full Controller, Hook, Daemon, and Host MCP setup, follow docs/DEPLOYMENT.md and docs/HOST-SETUP.md .
Full per-host checklists: docs/AGENT-SETUP.md · Day-to-day agent rules: docs/AGENT-USAGE.md .
Scope, Privacy & Honest Boundaries
Single-user, local-first by design : Services

[truncated]
