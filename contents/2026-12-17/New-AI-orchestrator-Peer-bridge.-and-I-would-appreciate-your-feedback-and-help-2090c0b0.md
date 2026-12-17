---
source: "https://github.com/hwanyong/peer-bridge"
hn_url: "https://news.ycombinator.com/item?id=50930519"
title: "New AI orchestrator:Peer-bridge. and I would appreciate your feedback and help"
article_title: "GitHub - hwanyong/peer-bridge: Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents · GitHub"
image: "https://opengraph.githubassets.com/0b36ab82452291beaf3ad8c42b70609b8c6fdc695f383c670ec2ae1faa266e6b/hwanyong/peer-bridge"
author: "uhd_kr"
captured_at: "2026-12-17T04:51:43Z"
capture_tool: "hn-digest"
hn_id: 50930519
score: 1
comments: 0
posted_at: "2026-12-17T04:01:58Z"
tags:
  - hacker-news
---

# New AI orchestrator:Peer-bridge. and I would appreciate your feedback and help

- HN: [50930519](https://news.ycombinator.com/item?id=50930519)
- Source: [github.com](https://github.com/hwanyong/peer-bridge)
- Score: 1
- Comments: 0
- Posted: 2026-12-17T04:01:58Z

## Translation

Title: New AI orchestrator:Peer-bridge. and I would appreciate your feedback and help
Article title: GitHub - hwanyong/peer-bridge: Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents · GitHub
Description: Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents - hwanyong/peer-bridge

Article text:
GitHub - hwanyong/peer-bridge: Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents · GitHub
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
hwanyong
peer-bridge Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents
www.npmjs.com/package/peer-bridge Topics
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
55 Commits 55 Commits Folders and files
.github/ workflows .github/ workflows adapters adapters bin bin docs docs examples examples scripts scripts skills/ peer-bridge skills/ peer-bridge src src test test .gitignore .gitignore LICENSE LICENSE README.ko.md README.ko.md README.md README.md package.json package.json View all files Repository files navigation
Keep Claude Code, Antigravity and Codex CLI as they are. Let them hand work to each other and review each other's code.
peer-bridge ( pbridge ) is an npm package with zero dependencies (0.11.3: 139 kB tarball): one local daemon ( pbridged ), a CLI, an optional MCP server and a terminal UI. It runs Claude Code , Google Antigravity and OpenAI Codex CLI headless under the logins you already have, on macOS, Linux, and Windows . There is no desktop app to install and no CLI config file to edit.
peer-bridge 0.11.1 on macOS, recorded in real time. One prompt to Claude Code: Antigravity wrote the code and tests, Codex CLI approved them in round 1, and node --test passed 3 of 3, 37 s after the prompt. How it was recorded: docs/promo/demo/ .
Install once ( npm install -g peer-bridge --allow-scripts=peer-bridge ), configure nothing. The universal peer-bridge AI skill is automatically installed into your coding CLIs without touching settings.json , hooks, or .mcp.json , so it burns 0 idle context tokens on MCP tool schemas. Simply mention peer-bridge in any prompt to break single-model blind spots ( model monoculture ) with multi-round cross-reviews, verified disk artifacts, and parallel fan-out audits.
Approach: Compose the Official Tools
peer-bridge is not an all-in-one agent app. The three vendors already ship remote access, mobile clients, worktrees and cloud runs for their own agents, and Cua Driver lets any agent operate desktop GUI apps. None of them hands a task from one vendor's agent to another vendor's agent. peer-bridge adds that one piece and leaves the rest to the official tools:
It runs in the terminal you already use. pbridge and pbridge tui work in a plain shell, in tmux, and in Windows Terminal or PowerShell. They also work in a Claude Code session that you drive from your phone through Remote Control, because that session runs on your own machine. The workers that peer-bridge starts are headless and need no window. What it adds is small: a 139 kB package (0.11.3) and one daemon process that used 18 MiB of memory at idle, or 42 MiB with pbridge tui open (0.11.1, physical footprint, Mac mini M1).
Quickstart (2 Steps, Zero Configuration)
Requires Node.js >= 22.13.0 (uses built-in node:sqlite , zero external npm dependencies).
npm install -g peer-bridge --allow-scripts=peer-bridge
That automatically installs both the pbridge CLI and the peer-bridge AI skill ( ~/.agents/skills , ~/.claude/skills , and ~/.codex/skills when present). There are zero config files to edit and zero hooks modified .
(npm 12 and later run a package's postinstall script only when --allow-scripts names the package, and pnpm and bun skip it. If the skill was not installed, run pbridge skills install once.)
(The install writes the skill only when its pbridge is the first pbridge on PATH , so npm install -g --prefix <dir> into a folder that is not on PATH leaves your skill copies as they are. npm 7 and later do not run uninstall scripts: to remove the skill, run pbridge skills uninstall before npm uninstall -g peer-bridge .)
Step 2 — Just Mention peer-bridge in Any AI Prompt
Open Claude Code , Antigravity , or Codex CLI in any project and ask in plain language:
"Use peer-bridge: implement src/widget.mjs with Antigravity and cross-review it with Claude Code."
"Start peer-bridge and fan out a security & performance audit across Codex and Antigravity, then summarize the findings."
Prefer starting the daemon yourself or watching live progress in a side terminal?
pbridge daemon start # optional: start the shared background broker yourself
pbridge tui # optional: watch all peers live (0 LLM tokens)
Visual Walkthrough: How peer-bridge Works in Action
1. Install → Prompt → Automated Multi-Agent Cross-Review (Zero Config)
You never need to memorize CLI flags or edit .mcp.json . Mention peer-bridge in your prompt and your agent activates the auto-installed skill to start pbridged , spawn project-scoped workers, verify disk artifacts ( verifyArtifacts ), run the cross-review loop, and archive ephemeral workers:
sequenceDiagram
autonumber
participant User as Developer Prompt
participant Agent as Primary AI (Skill: peer-bridge)
participant Broker as pbridged (SQLite WAL)
participant Author as agy:ui-author (Headless)
participant Reviewer as cc:code-reviewer (Headless)
participant TUI as pbridge tui (0 LLM Tokens)
User->>Agent: "Use peer-bridge: build src/widget.mjs & cross-review with Claude"
Agent->>Broker: pbridge daemon start & workflow cross-review
Broker->>TUI: monitor.push (Working)
Broker->>Author: <task-contract> Implement src/widget.mjs
Author-->>Broker: Writes src/widget.mjs + summary
Broker->>Broker: verifyArtifacts(["src/widget.mjs"]) ✔
Broker->>Reviewer: <task-contract> Review src/widget.mjs
Reviewer-->>Broker: VERDICT: APPROVED
Broker->>TUI: monitor.push (Done · approved=true)
Broker-->>Agent: { status: "completed", rounds: 1, approved: true }
Agent-->>User: Done! src/widget.mjs implemented & approved.
Loading
2. Monitor Every AI Agent Across All Projects ( pbridge tui --all )
pbridge tui (alias pbridge-tui ) merges broker-spawned workers ( [cc+] , [agy+] , [codex+] ), attached interactive sessions , and passively discovered host sessions across Claude Code ( ~/.claude ), Google Antigravity CLI ( ~/.gemini/antigravity-cli ), and Codex CLI ( ~/.codex ) into one CJK-aligned terminal dashboard. Monitoring uses 0 LLM tokens (local IPC + read-only filesystem metadata only) and displays only genuinely active sessions by default : it automatically prunes deleted transcripts, exited stale jobs, orphan Claude team-lead stubs, and removed workspaces.
TUI Interactive Shortcuts & Controls:
3. Single Central Daemon, Per-Project Isolation ( [p] Toggle)
Run one central pbridged daemon ( ~/.peer-bridge ) across your machine while keeping every repository isolated. Running pbridge tui inside a Git repository automatically scopes the view and peer names ( cc:reviewer ) to that project; press p inside the viewer (or pass --all ) to toggle between Current Project and All Projects .
4. Real-World Showcase Built End-to-End with peer-bridge
examples/ansi-snake/ is a playable, zero-dependency Truecolor terminal Snake game (5 themed stages, 5 item types, portals, moving hazards, combos, directional particle bursts, head-to-tail color waves, high-score persistence, and autopilot) built and cross-reviewed by peer-bridge agents.
node examples/ansi-snake/bin/ansi-snake.mjs --demo 400
npm --prefix examples/ansi-snake test
5. Terminal Topdown Shooter Built with claude-peer, peer-bridge and uhd-kanban ( examples/topdown-shooter )
examples/topdown-shooter/ is a top-down shooter drawn only with terminal text and colors. You move @ with the keyboard and aim with the mouse against endless enemy waves. It has 8 weapons with random pickups, a trajectory and blast-radius preview for grenades and rockets, blood, hit and particle effects, 17 sound effects, and 2 to 4 player co-op over TCP. It is zero-dependency Node.js ESM. A claude-peer main session finished the design first, then worked through 19 uhd-kanban cards with other claude-peer sessions that exchanged messages over peer-bridge (8 h 53 min, 86 commits). The evaluation of that run is in examples/topdown-shooter/docs/evaluation/ (Korean).
It needs Node.js 22 or later and a terminal with mouse reporting (SGR 1006) of at least 100 × 30 cells (140 × 45 recommended). The in-game text is Korean.
git clone https://github.com/hwanyong/peer-bridge.git
cd peer-bridge/examples/topdown-shooter
npm start # same as: node src/main.mjs
Press Enter or click on the title screen to start. W A S D move, the mouse aims and the left button fires. Hold the right button to preview a grenade throw and release it to throw. Space rolls, 1 to 9 or the wheel switch weapons, H shows help, and Ctrl+C quits. Options such as the effects playground ( --sandbox ) and co-op ( --connect ) are listed in examples/topdown-shooter/README.md .
Key releases: in a terminal that implements flags 1, 2 and 8 of the kitty keyboard protocol , the game receives the moment a key is released and movement is exact. In other terminals, and inside tmux, it estimates releases from key repeat. Key repeat applies only to the most recently pressed key, so holding two keys or pressing another key while moving can stop movement, and movement can continue briefly after a release. The 키 놓음 감지 line on the title screen shows which mode is active ( kitty 지원 or 근사 ).
flowchart LR
subgraph Clients["AI Coding Agents (Auto-Installed CLI Skill)"]
CC["Claude Code (cc)"]
AGY["Google Antigravity (agy)"]
CDX["OpenAI Codex CLI (codex)"]
end
subgraph Daemon["Single Central Daemon (pbridged)"]
IPC["Unix Domain Socket (macOS/Linux)<br/>Windows Named Pipe (win32)"]
ROUTER["Project-Scoped Resolver<br/>& Loop Guard (max_hops)"]
ORCH["Workflow Orchestrator<br/>cross-review · fanout-join"]
DB[("node:sqlite WAL<br/>peers · messages · tasks · workflows")]
end
TUI["Standalone Viewer (pbridge tui)<br/>0 LLM Tokens · Read-Only Host Discovery"]
CC <--> IPC
AGY <--> IPC
CDX <--> IPC
IPC <--> ROUTER
ROUTER <--> ORCH
ROUTER <--> DB
IPC -. "monitor.subscribe" .-> TUI
Loading
Why peer-bridge ? (Ecosystem Positioning & Comparison)
Multi-agent coding tools generally fall into four buckets — each with a trade-off. Native single-CLI teams suffer from model monoculture (one vendor reviewing its own blind spots). MCP-only CLI bridges require editing .mcp.json per host and inject tool schemas into every turn's context window. tmux session switchers keep humans manually juggling panes and rarely run natively on Windows. Full-stack desktop/web ADEs are powerful platforms, but heavy when you just want a fast terminal workflow.
peer-bridge fills the lightweight gap: a zero-dependency, zero-config UNIX message bus across AI CLIs.
When to Choose p

[truncated]

## Original Extract

Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents - hwanyong/peer-bridge

GitHub - hwanyong/peer-bridge: Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents · GitHub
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
hwanyong
peer-bridge Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Zero-dependency local message broker, multi-AI orchestrator, and standalone TUI viewer for AI coding agents
www.npmjs.com/package/peer-bridge Topics
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
55 Commits 55 Commits Folders and files
.github/ workflows .github/ workflows adapters adapters bin bin docs docs examples examples scripts scripts skills/ peer-bridge skills/ peer-bridge src src test test .gitignore .gitignore LICENSE LICENSE README.ko.md README.ko.md README.md README.md package.json package.json View all files Repository files navigation
Keep Claude Code, Antigravity and Codex CLI as they are. Let them hand work to each other and review each other's code.
peer-bridge ( pbridge ) is an npm package with zero dependencies (0.11.3: 139 kB tarball): one local daemon ( pbridged ), a CLI, an optional MCP server and a terminal UI. It runs Claude Code , Google Antigravity and OpenAI Codex CLI headless under the logins you already have, on macOS, Linux, and Windows . There is no desktop app to install and no CLI config file to edit.
peer-bridge 0.11.1 on macOS, recorded in real time. One prompt to Claude Code: Antigravity wrote the code and tests, Codex CLI approved them in round 1, and node --test passed 3 of 3, 37 s after the prompt. How it was recorded: docs/promo/demo/ .
Install once ( npm install -g peer-bridge --allow-scripts=peer-bridge ), configure nothing. The universal peer-bridge AI skill is automatically installed into your coding CLIs without touching settings.json , hooks, or .mcp.json , so it burns 0 idle context tokens on MCP tool schemas. Simply mention peer-bridge in any prompt to break single-model blind spots ( model monoculture ) with multi-round cross-reviews, verified disk artifacts, and parallel fan-out audits.
Approach: Compose the Official Tools
peer-bridge is not an all-in-one agent app. The three vendors already ship remote access, mobile clients, worktrees and cloud runs for their own agents, and Cua Driver lets any agent operate desktop GUI apps. None of them hands a task from one vendor's agent to another vendor's agent. peer-bridge adds that one piece and leaves the rest to the official tools:
It runs in the terminal you already use. pbridge and pbridge tui work in a plain shell, in tmux, and in Windows Terminal or PowerShell. They also work in a Claude Code session that you drive from your phone through Remote Control, because that session runs on your own machine. The workers that peer-bridge starts are headless and need no window. What it adds is small: a 139 kB package (0.11.3) and one daemon process that used 18 MiB of memory at idle, or 42 MiB with pbridge tui open (0.11.1, physical footprint, Mac mini M1).
Quickstart (2 Steps, Zero Configuration)
Requires Node.js >= 22.13.0 (uses built-in node:sqlite , zero external npm dependencies).
npm install -g peer-bridge --allow-scripts=peer-bridge
That automatically installs both the pbridge CLI and the peer-bridge AI skill ( ~/.agents/skills , ~/.claude/skills , and ~/.codex/skills when present). There are zero config files to edit and zero hooks modified .
(npm 12 and later run a package's postinstall script only when --allow-scripts names the package, and pnpm and bun skip it. If the skill was not installed, run pbridge skills install once.)
(The install writes the skill only when its pbridge is the first pbridge on PATH , so npm install -g --prefix <dir> into a folder that is not on PATH leaves your skill copies as they are. npm 7 and later do not run uninstall scripts: to remove the skill, run pbridge skills uninstall before npm uninstall -g peer-bridge .)
Step 2 — Just Mention peer-bridge in Any AI Prompt
Open Claude Code , Antigravity , or Codex CLI in any project and ask in plain language:
"Use peer-bridge: implement src/widget.mjs with Antigravity and cross-review it with Claude Code."
"Start peer-bridge and fan out a security & performance audit across Codex and Antigravity, then summarize the findings."
Prefer starting the daemon yourself or watching live progress in a side terminal?
pbridge daemon start # optional: start the shared background broker yourself
pbridge tui # optional: watch all peers live (0 LLM tokens)
Visual Walkthrough: How peer-bridge Works in Action
1. Install → Prompt → Automated Multi-Agent Cross-Review (Zero Config)
You never need to memorize CLI flags or edit .mcp.json . Mention peer-bridge in your prompt and your agent activates the auto-installed skill to start pbridged , spawn project-scoped workers, verify disk artifacts ( verifyArtifacts ), run the cross-review loop, and archive ephemeral workers:
sequenceDiagram
autonumber
participant User as Developer Prompt
participant Agent as Primary AI (Skill: peer-bridge)
participant Broker as pbridged (SQLite WAL)
participant Author as agy:ui-author (Headless)
participant Reviewer as cc:code-reviewer (Headless)
participant TUI as pbridge tui (0 LLM Tokens)
User->>Agent: "Use peer-bridge: build src/widget.mjs & cross-review with Claude"
Agent->>Broker: pbridge daemon start & workflow cross-review
Broker->>TUI: monitor.push (Working)
Broker->>Author: <task-contract> Implement src/widget.mjs
Author-->>Broker: Writes src/widget.mjs + summary
Broker->>Broker: verifyArtifacts(["src/widget.mjs"]) ✔
Broker->>Reviewer: <task-contract> Review src/widget.mjs
Reviewer-->>Broker: VERDICT: APPROVED
Broker->>TUI: monitor.push (Done · approved=true)
Broker-->>Agent: { status: "completed", rounds: 1, approved: true }
Agent-->>User: Done! src/widget.mjs implemented & approved.
Loading
2. Monitor Every AI Agent Across All Projects ( pbridge tui --all )
pbridge tui (alias pbridge-tui ) merges broker-spawned workers ( [cc+] , [agy+] , [codex+] ), attached interactive sessions , and passively discovered host sessions across Claude Code ( ~/.claude ), Google Antigravity CLI ( ~/.gemini/antigravity-cli ), and Codex CLI ( ~/.codex ) into one CJK-aligned terminal dashboard. Monitoring uses 0 LLM tokens (local IPC + read-only filesystem metadata only) and displays only genuinely active sessions by default : it automatically prunes deleted transcripts, exited stale jobs, orphan Claude team-lead stubs, and removed workspaces.
TUI Interactive Shortcuts & Controls:
3. Single Central Daemon, Per-Project Isolation ( [p] Toggle)
Run one central pbridged daemon ( ~/.peer-bridge ) across your machine while keeping every repository isolated. Running pbridge tui inside a Git repository automatically scopes the view and peer names ( cc:reviewer ) to that project; press p inside the viewer (or pass --all ) to toggle between Current Project and All Projects .
4. Real-World Showcase Built End-to-End with peer-bridge
examples/ansi-snake/ is a playable, zero-dependency Truecolor terminal Snake game (5 themed stages, 5 item types, portals, moving hazards, combos, directional particle bursts, head-to-tail color waves, high-score persistence, and autopilot) built and cross-reviewed by peer-bridge agents.
node examples/ansi-snake/bin/ansi-snake.mjs --demo 400
npm --prefix examples/ansi-snake test
5. Terminal Topdown Shooter Built with claude-peer, peer-bridge and uhd-kanban ( examples/topdown-shooter )
examples/topdown-shooter/ is a top-down shooter drawn only with terminal text and colors. You move @ with the keyboard and aim with the mouse against endless enemy waves. It has 8 weapons with random pickups, a trajectory and blast-radius preview for grenades and rockets, blood, hit and particle effects, 17 sound effects, and 2 to 4 player co-op over TCP. It is zero-dependency Node.js ESM. A claude-peer main session finished the design first, then worked through 19 uhd-kanban cards with other claude-peer sessions that exchanged messages over peer-bridge (8 h 53 min, 86 commits). The evaluation of that run is in examples/topdown-shooter/docs/evaluation/ (Korean).
It needs Node.js 22 or later and a terminal with mouse reporting (SGR 1006) of at least 100 × 30 cells (140 × 45 recommended). The in-game text is Korean.
git clone https://github.com/hwanyong/peer-bridge.git
cd peer-bridge/examples/topdown-shooter
npm start # same as: node src/main.mjs
Press Enter or click on the title screen to start. W A S D move, the mouse aims and the left button fires. Hold the right button to preview a grenade throw and release it to throw. Space rolls, 1 to 9 or the wheel switch weapons, H shows help, and Ctrl+C quits. Options such as the effects playground ( --sandbox ) and co-op ( --connect ) are listed in examples/topdown-shooter/README.md .
Key releases: in a terminal that implements flags 1, 2 and 8 of the kitty keyboard protocol , the game receives the moment a key is released and movement is exact. In other terminals, and inside tmux, it estimates releases from key repeat. Key repeat applies only to the most recently pressed key, so holding two keys or pressing another key while moving can stop movement, and movement can continue briefly after a release. The 키 놓음 감지 line on the title screen shows which mode is active ( kitty 지원 or 근사 ).
flowchart LR
subgraph Clients["AI Coding Agents (Auto-Installed CLI Skill)"]
CC["Claude Code (cc)"]
AGY["Google Antigravity (agy)"]
CDX["OpenAI Codex CLI (codex)"]
end
subgraph Daemon["Single Central Daemon (pbridged)"]
IPC["Unix Domain Socket (macOS/Linux)<br/>Windows Named Pipe (win32)"]
ROUTER["Project-Scoped Resolver<br/>& Loop Guard (max_hops)"]
ORCH["Workflow Orchestrator<br/>cross-review · fanout-join"]
DB[("node:sqlite WAL<br/>peers · messages · tasks · workflows")]
end
TUI["Standalone Viewer (pbridge tui)<br/>0 LLM Tokens · Read-Only Host Discovery"]
CC <--> IPC
AGY <--> IPC
CDX <--> IPC
IPC <--> ROUTER
ROUTER <--> ORCH
ROUTER <--> DB
IPC -. "monitor.subscribe" .-> TUI
Loading
Why peer-bridge ? (Ecosystem Positioning & Comparison)
Multi-agent coding tools generally fall into four buckets — each with a trade-off. Native single-CLI teams suffer from model monoculture (one vendor reviewing its own blind spots). MCP-only CLI bridges require editing .mcp.json per host and inject tool schemas into every turn's context window. tmux session switchers keep humans manually juggling panes and rarely run natively on Windows. Full-stack desktop/web ADEs are powerful platforms, but heavy when you just want a fast terminal workflow.
peer-bridge fills the lightweight gap: a zero-dependency, zero-config UNIX message bus across AI CLIs.
When to Choose p

[truncated]
