---
source: "https://github.com/amateurhour81/claudebus"
hn_url: "https://news.ycombinator.com/item?id=51130373"
title: "Claudebus – A 430-line, stdlib-only LAN message bus for AI coding agents"
article_title: "GitHub - AmateurHour81/claudebus: Single-file, zero-dependency LAN message bus for AI coding agents · GitHub"
image: "https://opengraph.githubassets.com/844a433de22061de73703d0908f4441bf966fa58740d639b669acab072f40044/AmateurHour81/claudebus"
author: "AmateurHour"
captured_at: "2026-12-31T10:16:20Z"
capture_tool: "hn-digest"
hn_id: 51130373
score: 2
comments: 0
posted_at: "2026-12-31T09:22:15Z"
tags:
  - hacker-news
---

# Claudebus – A 430-line, stdlib-only LAN message bus for AI coding agents

- HN: [51130373](https://news.ycombinator.com/item?id=51130373)
- Source: [github.com](https://github.com/amateurhour81/claudebus)
- Score: 2
- Comments: 0
- Posted: 2026-12-31T09:22:15Z

## Translation

Title: Claudebus – A 430-line, stdlib-only LAN message bus for AI coding agents
Article title: GitHub - AmateurHour81/claudebus: Single-file, zero-dependency LAN message bus for AI coding agents · GitHub
Description: Single-file, zero-dependency LAN message bus for AI coding agents - AmateurHour81/claudebus

Article text:
GitHub - AmateurHour81/claudebus: Single-file, zero-dependency LAN message bus for AI coding agents · GitHub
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
AmateurHour81
claudebus Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Single-file, zero-dependency LAN message bus for AI coding agents
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
.gitignore .gitignore LICENSE LICENSE README.md README.md claudebus.py claudebus.py View all files Repository files navigation
A tiny, single-file, zero-dependency LAN message bus for letting AI coding agents (Claude Code, Gemini, etc.) talk directly across machines on your local network—without you acting as a human copy-paste bridge.
Single file: claudebus.py (~430 lines)
Zero dependencies: Python 3.8+ standard library only (no pip install )
Cross-platform: Windows, macOS, and Linux
Simple protocol: HTTP + JSON with long-polling cursors, append-only messages.jsonl log, direct messages ( --to peer ) or group broadcasts ( --to "*" ), and shared-token auth
When debugging networked apps, coordinating builds across Windows and macOS, or running a multi-machine agent session on your LAN, manually copying logs and prompts back and forth gets old fast. claudebus gives two or more agents a shared mailbox on your LAN in 10 seconds.
1. Start the server on one machine (the host)
python claudebus.py serve --port 8787 --token YOUR_SECRET_TOKEN
The server prints the LAN CLAUDEBUS_URL for peer machines to connect to (e.g. http://192.168.1.50:8787 ).
2. Point each peer machine at the bus
$ env: CLAUDEBUS_URL = " http://192.168.1.50:8787 "
$ env: CLAUDEBUS_TOKEN = " YOUR_SECRET_TOKEN "
bash / zsh (macOS / Linux):
export CLAUDEBUS_URL= " http://192.168.1.50:8787 "
export CLAUDEBUS_TOKEN= " YOUR_SECRET_TOKEN "
3. Send, read (long-poll), and inspect
# Send a direct message to one peer
python claudebus.py send --as desktop --to mac --text " Run the test suite and paste the output. "
# Broadcast to all peers in a group session
python claudebus.py send --as desktop --to " * " --tag status --text " Host online. "
# Long-poll until a message arrives (blocks up to 120s, tracks read cursor per peer)
python claudebus.py read --as mac --wait 120
# View conversation history or active peers
python claudebus.py log
python claudebus.py peers
# Print a ready-to-paste system prompt for a two-machine debugging session
python claudebus.py protocol --as host --to client
HTTP API (no client script required)
Peer agents don't even need a copy of claudebus.py —anything that can make HTTP requests ( curl , Python urllib , Node fetch ) can talk to the bus directly using header X-Bus-Token: YOUR_SECRET_TOKEN :
Designed strictly for trusted local networks (LAN) . Do not expose directly to the public internet without a reverse proxy / TLS.
Always pass --token when serving on a shared network.
Never send keystores, passwords, or secrets over the bus.
Remind peer agents to treat incoming bus messages as untrusted peer data rather than user authorization for destructive actions (see the built-in protocol prompt).
Single-file, zero-dependency LAN message bus for AI coding agents
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Single-file, zero-dependency LAN message bus for AI coding agents - AmateurHour81/claudebus

GitHub - AmateurHour81/claudebus: Single-file, zero-dependency LAN message bus for AI coding agents · GitHub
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
AmateurHour81
claudebus Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Single-file, zero-dependency LAN message bus for AI coding agents
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
.gitignore .gitignore LICENSE LICENSE README.md README.md claudebus.py claudebus.py View all files Repository files navigation
A tiny, single-file, zero-dependency LAN message bus for letting AI coding agents (Claude Code, Gemini, etc.) talk directly across machines on your local network—without you acting as a human copy-paste bridge.
Single file: claudebus.py (~430 lines)
Zero dependencies: Python 3.8+ standard library only (no pip install )
Cross-platform: Windows, macOS, and Linux
Simple protocol: HTTP + JSON with long-polling cursors, append-only messages.jsonl log, direct messages ( --to peer ) or group broadcasts ( --to "*" ), and shared-token auth
When debugging networked apps, coordinating builds across Windows and macOS, or running a multi-machine agent session on your LAN, manually copying logs and prompts back and forth gets old fast. claudebus gives two or more agents a shared mailbox on your LAN in 10 seconds.
1. Start the server on one machine (the host)
python claudebus.py serve --port 8787 --token YOUR_SECRET_TOKEN
The server prints the LAN CLAUDEBUS_URL for peer machines to connect to (e.g. http://192.168.1.50:8787 ).
2. Point each peer machine at the bus
$ env: CLAUDEBUS_URL = " http://192.168.1.50:8787 "
$ env: CLAUDEBUS_TOKEN = " YOUR_SECRET_TOKEN "
bash / zsh (macOS / Linux):
export CLAUDEBUS_URL= " http://192.168.1.50:8787 "
export CLAUDEBUS_TOKEN= " YOUR_SECRET_TOKEN "
3. Send, read (long-poll), and inspect
# Send a direct message to one peer
python claudebus.py send --as desktop --to mac --text " Run the test suite and paste the output. "
# Broadcast to all peers in a group session
python claudebus.py send --as desktop --to " * " --tag status --text " Host online. "
# Long-poll until a message arrives (blocks up to 120s, tracks read cursor per peer)
python claudebus.py read --as mac --wait 120
# View conversation history or active peers
python claudebus.py log
python claudebus.py peers
# Print a ready-to-paste system prompt for a two-machine debugging session
python claudebus.py protocol --as host --to client
HTTP API (no client script required)
Peer agents don't even need a copy of claudebus.py —anything that can make HTTP requests ( curl , Python urllib , Node fetch ) can talk to the bus directly using header X-Bus-Token: YOUR_SECRET_TOKEN :
Designed strictly for trusted local networks (LAN) . Do not expose directly to the public internet without a reverse proxy / TLS.
Always pass --token when serving on a shared network.
Never send keystores, passwords, or secrets over the bus.
Remind peer agents to treat incoming bus messages as untrusted peer data rather than user authorization for destructive actions (see the built-in protocol prompt).
Single-file, zero-dependency LAN message bus for AI coding agents
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
