---
source: "https://github.com/ktataa/patchbay/tree/patchguard"
hn_url: "https://news.ycombinator.com/item?id=51041502"
title: "Show HN: A sandbox to run Claude Code locally with safeguards"
article_title: "GitHub - ktataa/patchbay at patchguard · GitHub"
image: "https://opengraph.githubassets.com/ae1e328e8521c4f0a742f5af1da325c66a47b002f15044c7e6cb44dcce734486/ktataa/patchbay"
author: "bazzouka"
captured_at: "2026-12-24T19:47:58Z"
capture_tool: "hn-digest"
hn_id: 51041502
score: 1
comments: 2
posted_at: "2026-12-24T19:11:19Z"
tags:
  - hacker-news
---

# Show HN: A sandbox to run Claude Code locally with safeguards

- HN: [51041502](https://news.ycombinator.com/item?id=51041502)
- Source: [github.com](https://github.com/ktataa/patchbay/tree/patchguard)
- Score: 1
- Comments: 2
- Posted: 2026-12-24T19:11:19Z

## Translation

Title: Show HN: A sandbox to run Claude Code locally with safeguards
Article title: GitHub - ktataa/patchbay at patchguard · GitHub
Description: Contribute to ktataa/patchbay development by creating an account on GitHub.

Article text:
GitHub - ktataa/patchbay at patchguard · GitHub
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
ktataa
patchbay Public Notifications You must be signed in to change notification settings
Star 171 ( 171 ) You must be signed in to star a repository
15 forks Report repository patchguard Branches Tags Go to file Code Open more actions menu Latest commit
23 Commits 23 Commits Folders and files
.github/ workflows .github/ workflows docs/ media docs/ media patchguard patchguard public public .gitignore .gitignore LICENSE LICENSE README.md README.md TODO.md TODO.md format.js format.js guard.js guard.js opencode.js opencode.js package.json package.json patterns.js patterns.js server.js server.js test.js test.js View all files Repository files navigation
See what your Claude Code, Codex and OpenCode agents are doing, live: every session, the helpers (subagents) it started, the tools and commands each one is running, and what it is waiting for. Replay any prompt you sent as an animation, and find the work your agents keep redoing from one session to the next.
Patchbay has no npm dependencies. It reads local Claude Code and Codex transcripts and uses the OpenCode CLI to read sessions from the local service. It never stops or changes an agent's work, and nothing leaves your machine. Beyond reading, it does three things, each only when you click: bring forward a Claude Code terminal on macOS, save the Patchguard profiles you compose, and ask Claude Code for its list of tools, MCP servers, skills and plugins.
All screenshots and recordings use made-up demo projects. Full-quality MP4s are in docs/media/videos .
You need Node.js 20 or later, and Claude Code, Codex or OpenCode sessions on the same computer.
git clone https://github.com/ktataa/patchbay.git
cd patchbay
npm start
Open http://localhost:4317 . There is nothing to install and no build step.
OpenCode V2: Have opencode on your PATH and open OpenCode as usual. opencode service status should show a local http://127.0.0.1:… address. Patchbay checks for the service every 15 seconds while disconnected. The CLI handles authentication. No plugin or credentials in Patchbay are needed.
Or run it straight from GitHub, without cloning:
npx github:ktataa/patchbay
What you see
Sessions, by project. The sidebar lists the sessions on this computer from the last 24 hours, grouped by project folder. A light shows each one's state: amber working, teal finished, violet needs you (a question, a plan to approve, or a permission prompt in its terminal), grey stopped or went quiet. Sessions waiting for you are pinned on top, and the tab title counts them, for example (2) Patchbay , so a tab in the background still tells you.
One session as a graph. Pick a session to see it left to right: your prompt, the lead agent, and the helpers it started (and theirs), each connection labelled with the task it handed over. Every card says, in plain words, what that agent is doing right now, how long it has been at it, and its last few actions.
Tools and processes. Under each agent hang the tools it used in its current turn, one node per kind: Terminal, Read files, Edit files, Search code, Web, To-do list, one per MCP server and one per skill. MCP nodes show how long their calls usually take, from the call to its answer. claude.ai connectors, which transcripts name by an id, are named after their tools (Zoho, Firecrawl…). A call in flight lights its line; the result flashes back green, or red if it failed. Background commands, watchers and shell commands that run 5 seconds or more get their own node beside the agent, with a line that reads waiting for it while the agent waits.
Live state, and a way back to the terminal. Claude Code keeps its own list of running sessions, and Patchbay reads it every 2 seconds. A session stuck at a permission prompt shows as needs you , with the step it wants to take. Wherever you are, a violet 2 need you button in the header takes you to them one after the other, the longest wait first; hover it to see how long each has waited, from the time Claude Code recorded the change. On a card, a call that is running shows how long it has run, counted from the moment Claude Code started it, so the wait for your OK is not in it. A call held at your prompt has a hollow violet dot instead. Older Claude Code versions don't record when a call starts: then no time is shown. A session whose Claude Code was closed mid-work says so, instead of looking busy forever. While a session runs, Go to its terminal (in the header, or on any of its agents) brings that terminal forward. On macOS, this opens the exact tab in Terminal and iTerm2, and the right window in VS Code, Cursor and Windsurf.
Every prompt is a run. The bar at the bottom lists one run per prompt you sent. Pick one to replay it: play, pause, scrub, speed from 1× to 256×. Helpers, tools and processes appear when they started and light up at every call. Live brings you back to now.
Lanes above the scrubber. A replayed run shows its length and tokens, the context of the response at the moment you are watching, and two rows aligned with the scrubber:
Activity: what the lead agent had open at each moment, from its timestamps: a tool call (from the call to its answer), a helper at work, a question waiting for your answer.
Events: the moments a dev looks for: ◆ compaction, ✕ blocked or refused call, ● you stepped in, ↻ network retry, ⚙ slow or failed hook, ◌ cache miss, ✦ skill loaded, ⚑ pull request, ✎ a file changed on disk, not by this agent.
A legend lists only what the run contains. Hover a marker for the details, click it to jump there. Copy summary puts the run in Markdown on your clipboard, for a PR or a ticket.
The numbers of a session. The Session report button in the header shows the cost Claude Code recorded for the session and the context of its last response. Click it, or press R , to open the report. It opens with a few plain sentences (what it cost and on which model, what was blocked, which server failed, how it compacted, how long its turns took). The details sit below, folded:
Cost and tokens: with the cache misses Claude Code reported and their cause.
Context: its first and largest size, and each compaction.
What loads at startup: skills listed, tools defined, tools loaded on demand, MCP servers with instructions, memory files.
Time: turns as Claude Code timed them, tool calls open, helpers at work, your answers, hooks.
Approvals: who approved each call, and what auto mode blocked.
Skills, MCP servers (calls, failures, latency), hooks and helpers.
Pull requests, and every run with its time and tokens.
The numbers of a run. While you replay a run, the button becomes Run report : the same sections, for that run and the helpers it started. Switching runs keeps it open. A run has no cost: Claude Code records one for the whole session, when it closes.
Each agent card shows the context of its last response, and each step in the panel says who let it run (auto mode, a permission rule, you) and how long it took from the call to its answer.
Step details. Click a card to see an agent's steps and conversation, a tool's calls, or how a process ended. Click a step for its command and output. Long commands and output are clipped with an ellipsis.
OpenCode live and replay. Live cards show the latest 16 messages plus the latest prompt, so they omit the session action count. Replay reads the full history, including helpers resumed across prompts.
Patterns. Press Patterns (or P ) to scan your sessions of the last 60 days for work that keeps coming back:
Re-learning the project : scans you keep asking for, files read again in session after session, and when project instructions ( CLAUDE.md , also AGENTS.md for OpenCode) last changed.
What you keep correcting : follow-ups that set the agent straight ("no…", "actually…", "instead…"), each with what the agent had just said.
Errors that keep coming back : the same error in several sessions, with the fact the agents are missing.
Prompts you keep sending : long requests typed again and again, worth turning into a skill or a slash command.
Your toolbox : what your sessions cost per project, the costliest ones, the skills and MCP servers you use (with each server's failures and usual time), the listed skills and connected servers not used in these sessions, and the time your hooks take.
Every line is evidence: click it to open that session and replay the moment it happened. The matching is deliberately simple, so read each line before acting on it.
Keys: P patterns, R session report, ↑ ↓ sessions, [ ] previous and next run, Space play or pause, F fit, + - zoom, Esc close or go back.
Patchguard: run an agent in a sandbox
Patchguard lets you choose what an agent may touch, then run it locked to exactly that. Create a profile in Patchbay ( Patchguard in the header, or G ) in three steps: its name, what it may touch on the computer, and what it gets from Claude Code. Then run it from a project's folder:
patchguard claude --profile docs-only
On a Mac with Apple silicon, the agent runs in its own small Linux virtual machine, where nothing of your Mac exists but what the profile shares (the VM engine, below). Until the VM engine is set up, patchguard refuses to start and says what is missing; it never falls back on its own. PATCHGUARD_ENGINE=native asks for the operating system's own sandbox on the Mac instead, with weaker walls (the native sandbox, further down). It works with any command too: patchguard bash --profile docs-only opens a guarded shell.
Setup, once , on a Mac with Apple silicon and macOS 13 or later, with Node:
cd patchguard && npm install && npm link # the patchguard command
engine/setup.sh # the VM engine: downloads this version's ready-made files (about 330 MB) and checks them
engine/tests/e2e.sh # optional: boots real VMs and checks every guarantee below (about two minutes)
setup.sh checks every file against the sums in engine/release.txt , which comes with the code, and installs nothing that doesn't match. After an update of the code, run it again: patchguard says so when the engine's files are from another version. engine/setup.sh --build builds them from source instead (Rust and Docker, a few minutes); engine/release.sh <tag> makes the ready-made files for a release, and says how to publish them.
What a profile opens. By default, what Claude Code has out of the box: every folder in your home, every site, every server on this computer, every program, and every MCP server, skill and plugin. Then you narrow what you want, each with Only the ones I choose :
Folders : Only this project (the folder you run patchguard in, nothing else), or that project plus the folders you add: read only, unless you make one read and write. Any folder can be read and write when you choose it so (a

[truncated]

## Original Extract

Contribute to ktataa/patchbay development by creating an account on GitHub.

GitHub - ktataa/patchbay at patchguard · GitHub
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
ktataa
patchbay Public Notifications You must be signed in to change notification settings
Star 171 ( 171 ) You must be signed in to star a repository
15 forks Report repository patchguard Branches Tags Go to file Code Open more actions menu Latest commit
23 Commits 23 Commits Folders and files
.github/ workflows .github/ workflows docs/ media docs/ media patchguard patchguard public public .gitignore .gitignore LICENSE LICENSE README.md README.md TODO.md TODO.md format.js format.js guard.js guard.js opencode.js opencode.js package.json package.json patterns.js patterns.js server.js server.js test.js test.js View all files Repository files navigation
See what your Claude Code, Codex and OpenCode agents are doing, live: every session, the helpers (subagents) it started, the tools and commands each one is running, and what it is waiting for. Replay any prompt you sent as an animation, and find the work your agents keep redoing from one session to the next.
Patchbay has no npm dependencies. It reads local Claude Code and Codex transcripts and uses the OpenCode CLI to read sessions from the local service. It never stops or changes an agent's work, and nothing leaves your machine. Beyond reading, it does three things, each only when you click: bring forward a Claude Code terminal on macOS, save the Patchguard profiles you compose, and ask Claude Code for its list of tools, MCP servers, skills and plugins.
All screenshots and recordings use made-up demo projects. Full-quality MP4s are in docs/media/videos .
You need Node.js 20 or later, and Claude Code, Codex or OpenCode sessions on the same computer.
git clone https://github.com/ktataa/patchbay.git
cd patchbay
npm start
Open http://localhost:4317 . There is nothing to install and no build step.
OpenCode V2: Have opencode on your PATH and open OpenCode as usual. opencode service status should show a local http://127.0.0.1:… address. Patchbay checks for the service every 15 seconds while disconnected. The CLI handles authentication. No plugin or credentials in Patchbay are needed.
Or run it straight from GitHub, without cloning:
npx github:ktataa/patchbay
What you see
Sessions, by project. The sidebar lists the sessions on this computer from the last 24 hours, grouped by project folder. A light shows each one's state: amber working, teal finished, violet needs you (a question, a plan to approve, or a permission prompt in its terminal), grey stopped or went quiet. Sessions waiting for you are pinned on top, and the tab title counts them, for example (2) Patchbay , so a tab in the background still tells you.
One session as a graph. Pick a session to see it left to right: your prompt, the lead agent, and the helpers it started (and theirs), each connection labelled with the task it handed over. Every card says, in plain words, what that agent is doing right now, how long it has been at it, and its last few actions.
Tools and processes. Under each agent hang the tools it used in its current turn, one node per kind: Terminal, Read files, Edit files, Search code, Web, To-do list, one per MCP server and one per skill. MCP nodes show how long their calls usually take, from the call to its answer. claude.ai connectors, which transcripts name by an id, are named after their tools (Zoho, Firecrawl…). A call in flight lights its line; the result flashes back green, or red if it failed. Background commands, watchers and shell commands that run 5 seconds or more get their own node beside the agent, with a line that reads waiting for it while the agent waits.
Live state, and a way back to the terminal. Claude Code keeps its own list of running sessions, and Patchbay reads it every 2 seconds. A session stuck at a permission prompt shows as needs you , with the step it wants to take. Wherever you are, a violet 2 need you button in the header takes you to them one after the other, the longest wait first; hover it to see how long each has waited, from the time Claude Code recorded the change. On a card, a call that is running shows how long it has run, counted from the moment Claude Code started it, so the wait for your OK is not in it. A call held at your prompt has a hollow violet dot instead. Older Claude Code versions don't record when a call starts: then no time is shown. A session whose Claude Code was closed mid-work says so, instead of looking busy forever. While a session runs, Go to its terminal (in the header, or on any of its agents) brings that terminal forward. On macOS, this opens the exact tab in Terminal and iTerm2, and the right window in VS Code, Cursor and Windsurf.
Every prompt is a run. The bar at the bottom lists one run per prompt you sent. Pick one to replay it: play, pause, scrub, speed from 1× to 256×. Helpers, tools and processes appear when they started and light up at every call. Live brings you back to now.
Lanes above the scrubber. A replayed run shows its length and tokens, the context of the response at the moment you are watching, and two rows aligned with the scrubber:
Activity: what the lead agent had open at each moment, from its timestamps: a tool call (from the call to its answer), a helper at work, a question waiting for your answer.
Events: the moments a dev looks for: ◆ compaction, ✕ blocked or refused call, ● you stepped in, ↻ network retry, ⚙ slow or failed hook, ◌ cache miss, ✦ skill loaded, ⚑ pull request, ✎ a file changed on disk, not by this agent.
A legend lists only what the run contains. Hover a marker for the details, click it to jump there. Copy summary puts the run in Markdown on your clipboard, for a PR or a ticket.
The numbers of a session. The Session report button in the header shows the cost Claude Code recorded for the session and the context of its last response. Click it, or press R , to open the report. It opens with a few plain sentences (what it cost and on which model, what was blocked, which server failed, how it compacted, how long its turns took). The details sit below, folded:
Cost and tokens: with the cache misses Claude Code reported and their cause.
Context: its first and largest size, and each compaction.
What loads at startup: skills listed, tools defined, tools loaded on demand, MCP servers with instructions, memory files.
Time: turns as Claude Code timed them, tool calls open, helpers at work, your answers, hooks.
Approvals: who approved each call, and what auto mode blocked.
Skills, MCP servers (calls, failures, latency), hooks and helpers.
Pull requests, and every run with its time and tokens.
The numbers of a run. While you replay a run, the button becomes Run report : the same sections, for that run and the helpers it started. Switching runs keeps it open. A run has no cost: Claude Code records one for the whole session, when it closes.
Each agent card shows the context of its last response, and each step in the panel says who let it run (auto mode, a permission rule, you) and how long it took from the call to its answer.
Step details. Click a card to see an agent's steps and conversation, a tool's calls, or how a process ended. Click a step for its command and output. Long commands and output are clipped with an ellipsis.
OpenCode live and replay. Live cards show the latest 16 messages plus the latest prompt, so they omit the session action count. Replay reads the full history, including helpers resumed across prompts.
Patterns. Press Patterns (or P ) to scan your sessions of the last 60 days for work that keeps coming back:
Re-learning the project : scans you keep asking for, files read again in session after session, and when project instructions ( CLAUDE.md , also AGENTS.md for OpenCode) last changed.
What you keep correcting : follow-ups that set the agent straight ("no…", "actually…", "instead…"), each with what the agent had just said.
Errors that keep coming back : the same error in several sessions, with the fact the agents are missing.
Prompts you keep sending : long requests typed again and again, worth turning into a skill or a slash command.
Your toolbox : what your sessions cost per project, the costliest ones, the skills and MCP servers you use (with each server's failures and usual time), the listed skills and connected servers not used in these sessions, and the time your hooks take.
Every line is evidence: click it to open that session and replay the moment it happened. The matching is deliberately simple, so read each line before acting on it.
Keys: P patterns, R session report, ↑ ↓ sessions, [ ] previous and next run, Space play or pause, F fit, + - zoom, Esc close or go back.
Patchguard: run an agent in a sandbox
Patchguard lets you choose what an agent may touch, then run it locked to exactly that. Create a profile in Patchbay ( Patchguard in the header, or G ) in three steps: its name, what it may touch on the computer, and what it gets from Claude Code. Then run it from a project's folder:
patchguard claude --profile docs-only
On a Mac with Apple silicon, the agent runs in its own small Linux virtual machine, where nothing of your Mac exists but what the profile shares (the VM engine, below). Until the VM engine is set up, patchguard refuses to start and says what is missing; it never falls back on its own. PATCHGUARD_ENGINE=native asks for the operating system's own sandbox on the Mac instead, with weaker walls (the native sandbox, further down). It works with any command too: patchguard bash --profile docs-only opens a guarded shell.
Setup, once , on a Mac with Apple silicon and macOS 13 or later, with Node:
cd patchguard && npm install && npm link # the patchguard command
engine/setup.sh # the VM engine: downloads this version's ready-made files (about 330 MB) and checks them
engine/tests/e2e.sh # optional: boots real VMs and checks every guarantee below (about two minutes)
setup.sh checks every file against the sums in engine/release.txt , which comes with the code, and installs nothing that doesn't match. After an update of the code, run it again: patchguard says so when the engine's files are from another version. engine/setup.sh --build builds them from source instead (Rust and Docker, a few minutes); engine/release.sh <tag> makes the ready-made files for a release, and says how to publish them.
What a profile opens. By default, what Claude Code has out of the box: every folder in your home, every site, every server on this computer, every program, and every MCP server, skill and plugin. Then you narrow what you want, each with Only the ones I choose :
Folders : Only this project (the folder you run patchguard in, nothing else), or that project plus the folders you add: read only, unless you make one read and write. Any folder can be read and write when you choose it so (a

[truncated]
