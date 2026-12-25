---
source: "https://github.com/Cod3XdecodE/agenttrail"
hn_url: "https://news.ycombinator.com/item?id=51052381"
title: "AgentTrail – See what Claude Code, Codex and Aider did on your machine"
article_title: "GitHub - Cod3XdecodE/agenttrail: See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry. · GitHub"
image: "https://opengraph.githubassets.com/143bbb816d797c5864183cc6e1200c57e45483ad8ea4a6aac5873f14c025f6b3/Cod3XdecodE/agenttrail"
author: "Cod3xDecodE"
captured_at: "2026-12-25T19:12:46Z"
capture_tool: "hn-digest"
hn_id: 51052381
score: 2
comments: 0
posted_at: "2026-12-25T18:34:09Z"
tags:
  - hacker-news
---

# AgentTrail – See what Claude Code, Codex and Aider did on your machine

- HN: [51052381](https://news.ycombinator.com/item?id=51052381)
- Source: [github.com](https://github.com/Cod3XdecodE/agenttrail)
- Score: 2
- Comments: 0
- Posted: 2026-12-25T18:34:09Z

## Translation

Title: AgentTrail – See what Claude Code, Codex and Aider did on your machine
Article title: GitHub - Cod3XdecodE/agenttrail: See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry. · GitHub
Description: See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry. - Cod3XdecodE/agenttrail

Article text:
GitHub - Cod3XdecodE/agenttrail: See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry. · GitHub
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
Cod3XdecodE
agenttrail Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry.
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
22 Commits 22 Commits Folders and files
.github/ workflows .github/ workflows client client docs/ captures docs/ captures drizzle drizzle server server shared shared tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.fr.md README.fr.md README.md README.md ROADMAP.md ROADMAP.md SECURITY.md SECURITY.md drizzle.config.ts drizzle.config.ts package-lock.json package-lock.json package.json package.json playwright.config.ts playwright.config.ts tsconfig.base.json tsconfig.base.json tsconfig.client.json tsconfig.client.json tsconfig.json tsconfig.json tsconfig.server.json tsconfig.server.json vite.config.ts vite.config.ts View all files Repository files navigation
See everything your AI coding agents did.
Browse, search and compare Claude Code, Codex CLI and Aider sessions.
100% local, open source, no telemetry.
AgentTrail reads the session logs your coding agents already write to disk and turns them into a searchable timeline: messages, tool calls, shell commands, file edits, errors and token usage. Everything runs on your machine : no account, no subscription, no paid API.
Section
What you get
Overview
Sessions, commands, files changed, errors, average duration, recent activity and charts
Timeline
Every event of a session, with category filters, search, keyboard navigation ( j / k ) and token usage as recorded by the agent
File activity
Files created, edited or deleted, with the diffs recorded by the agent
Commands
Every shell command with its result, exit code and duration. Commands are never run
Analytics
Most active sessions, most edited files, frequent commands and errors over 24 h, 7 d, 30 d or all time
Compare
Two sessions side by side, even from different agents. No score: recorded data only
Global search
Ctrl K across sessions, messages, commands and paths (SQLite FTS5)
Import
Drag and drop, detection of local sessions, or optional folder watching
Export
JSON, self-contained HTML report, Markdown and CSV, with secret redaction you can preview
Languages
English and French
Screenshots
These screenshots only use the built-in fictional demo data.
You need Node.js 20.19 or later .
git clone https://github.com/Cod3XdecodE/agenttrail.git
cd agenttrail
npm install
npm run build
npm start
Then open http://localhost:4317 and click Import sessions , or Load demo to look around first.
better-sqlite3 ships prebuilt binaries for common platforms. Elsewhere, you need a C++ compiler and Python ( build-essential on Debian or Ubuntu).
Agent
Where the history is read
Claude Code
~/.claude/projects/<project>/<session>.jsonl , subagents included
Codex CLI
~/.codex/sessions/YYYY/MM/DD/rollout-….jsonl , and archived .jsonl.zst sessions (Node.js 22.15 or later)
Aider
.aider.chat.history.md at the root of each project; choose the folder to scan in Settings
Importing a session again only adds its new events.
Variable
Default
Purpose
AGENTTRAIL_PORT
4317
HTTP port (the server only listens on 127.0.0.1 )
AGENTTRAIL_DB
data/agenttrail.sqlite
SQLite database location
CLAUDE_CONFIG_DIR
~/.claude
Claude Code configuration folder
CODEX_HOME
~/.codex
Codex CLI folder
AGENTTRAIL_WATCH_INTERVAL_MS
10000
Folder watching interval, in milliseconds
Privacy
The server listens on 127.0.0.1 only and checks the Host and Origin headers.
No telemetry and no outgoing requests.
Imported commands are historical data. They are never run.
Imported content is displayed as text, and HTML reports are fully escaped.
Exports are redacted: API keys, tokens, passwords, cloud credentials, private keys. Redaction relies on known patterns, so review an export before sharing it.
The local database holds your histories unredacted and is not encrypted. On Linux and macOS, only your user account can read it.
See SECURITY.md (in French) for the threat model.
AgentTrail never invents data. An exit code, duration or token count missing from the log stays empty, and costs are not estimated.
A command's duration is the time between the call and its result, so it can include time spent waiting for your approval.
File deletions are only detected for simple rm commands.
Aider only records when a session starts: its events have no time, and its commands have no recorded result.
Global search matches event summaries as stored, in French (for example "Modification de…"). Messages, commands and paths are searched as they are.
The French README describes the supported log formats and every limitation in detail.
npm run dev # API on :4317, interface on :5173
npm run typecheck
npm test # unit tests (Vitest)
npm run build
npm run test:python # end-to-end HTTP checks
npm run test:e2e # browser tests (Playwright)
Built with React, TypeScript, Vite, Tailwind CSS, Express and SQLite. Much of the code was written with Claude Code.
Bug reports, ideas and new agent adapters are welcome: see CONTRIBUTING.md and the roadmap (both mostly in French). Issues in English are fine.
Cod3XdecodE · GitHub · Cod3XdecodE@protonmail.com
See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry.
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry. - Cod3XdecodE/agenttrail

GitHub - Cod3XdecodE/agenttrail: See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry. · GitHub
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
Cod3XdecodE
agenttrail Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry.
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
22 Commits 22 Commits Folders and files
.github/ workflows .github/ workflows client client docs/ captures docs/ captures drizzle drizzle server server shared shared tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.fr.md README.fr.md README.md README.md ROADMAP.md ROADMAP.md SECURITY.md SECURITY.md drizzle.config.ts drizzle.config.ts package-lock.json package-lock.json package.json package.json playwright.config.ts playwright.config.ts tsconfig.base.json tsconfig.base.json tsconfig.client.json tsconfig.client.json tsconfig.json tsconfig.json tsconfig.server.json tsconfig.server.json vite.config.ts vite.config.ts View all files Repository files navigation
See everything your AI coding agents did.
Browse, search and compare Claude Code, Codex CLI and Aider sessions.
100% local, open source, no telemetry.
AgentTrail reads the session logs your coding agents already write to disk and turns them into a searchable timeline: messages, tool calls, shell commands, file edits, errors and token usage. Everything runs on your machine : no account, no subscription, no paid API.
Section
What you get
Overview
Sessions, commands, files changed, errors, average duration, recent activity and charts
Timeline
Every event of a session, with category filters, search, keyboard navigation ( j / k ) and token usage as recorded by the agent
File activity
Files created, edited or deleted, with the diffs recorded by the agent
Commands
Every shell command with its result, exit code and duration. Commands are never run
Analytics
Most active sessions, most edited files, frequent commands and errors over 24 h, 7 d, 30 d or all time
Compare
Two sessions side by side, even from different agents. No score: recorded data only
Global search
Ctrl K across sessions, messages, commands and paths (SQLite FTS5)
Import
Drag and drop, detection of local sessions, or optional folder watching
Export
JSON, self-contained HTML report, Markdown and CSV, with secret redaction you can preview
Languages
English and French
Screenshots
These screenshots only use the built-in fictional demo data.
You need Node.js 20.19 or later .
git clone https://github.com/Cod3XdecodE/agenttrail.git
cd agenttrail
npm install
npm run build
npm start
Then open http://localhost:4317 and click Import sessions , or Load demo to look around first.
better-sqlite3 ships prebuilt binaries for common platforms. Elsewhere, you need a C++ compiler and Python ( build-essential on Debian or Ubuntu).
Agent
Where the history is read
Claude Code
~/.claude/projects/<project>/<session>.jsonl , subagents included
Codex CLI
~/.codex/sessions/YYYY/MM/DD/rollout-….jsonl , and archived .jsonl.zst sessions (Node.js 22.15 or later)
Aider
.aider.chat.history.md at the root of each project; choose the folder to scan in Settings
Importing a session again only adds its new events.
Variable
Default
Purpose
AGENTTRAIL_PORT
4317
HTTP port (the server only listens on 127.0.0.1 )
AGENTTRAIL_DB
data/agenttrail.sqlite
SQLite database location
CLAUDE_CONFIG_DIR
~/.claude
Claude Code configuration folder
CODEX_HOME
~/.codex
Codex CLI folder
AGENTTRAIL_WATCH_INTERVAL_MS
10000
Folder watching interval, in milliseconds
Privacy
The server listens on 127.0.0.1 only and checks the Host and Origin headers.
No telemetry and no outgoing requests.
Imported commands are historical data. They are never run.
Imported content is displayed as text, and HTML reports are fully escaped.
Exports are redacted: API keys, tokens, passwords, cloud credentials, private keys. Redaction relies on known patterns, so review an export before sharing it.
The local database holds your histories unredacted and is not encrypted. On Linux and macOS, only your user account can read it.
See SECURITY.md (in French) for the threat model.
AgentTrail never invents data. An exit code, duration or token count missing from the log stays empty, and costs are not estimated.
A command's duration is the time between the call and its result, so it can include time spent waiting for your approval.
File deletions are only detected for simple rm commands.
Aider only records when a session starts: its events have no time, and its commands have no recorded result.
Global search matches event summaries as stored, in French (for example "Modification de…"). Messages, commands and paths are searched as they are.
The French README describes the supported log formats and every limitation in detail.
npm run dev # API on :4317, interface on :5173
npm run typecheck
npm test # unit tests (Vitest)
npm run build
npm run test:python # end-to-end HTTP checks
npm run test:e2e # browser tests (Playwright)
Built with React, TypeScript, Vite, Tailwind CSS, Express and SQLite. Much of the code was written with Claude Code.
Bug reports, ideas and new agent adapters are welcome: see CONTRIBUTING.md and the roadmap (both mostly in French). Issues in English are fine.
Cod3XdecodE · GitHub · Cod3XdecodE@protonmail.com
See everything your AI coding agents did. Local dashboard for Claude Code, Codex CLI and Aider sessions: timeline, diffs, commands, tokens. No telemetry.
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
