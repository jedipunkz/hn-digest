---
source: "https://github.com/NoyceDev/noyce"
hn_url: "https://news.ycombinator.com/item?id=50989640"
title: "Show HN: Noyce; local first app to switch from Claude Code to Codex in same chat"
article_title: "GitHub - NoyceDev/noyce: Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote. · GitHub"
image: "https://repository-images.githubusercontent.com/1434156050/5e691fa5-a6a0-4e84-9131-adaaa65683e2"
author: "mwahaj36"
captured_at: "2026-12-21T12:39:17Z"
capture_tool: "hn-digest"
hn_id: 50989640
score: 2
comments: 0
posted_at: "2026-12-21T12:26:22Z"
tags:
  - hacker-news
---

# Show HN: Noyce; local first app to switch from Claude Code to Codex in same chat

- HN: [50989640](https://news.ycombinator.com/item?id=50989640)
- Source: [github.com](https://github.com/NoyceDev/noyce)
- Score: 2
- Comments: 0
- Posted: 2026-12-21T12:26:22Z

## Translation

Title: Show HN: Noyce; local first app to switch from Claude Code to Codex in same chat
Article title: GitHub - NoyceDev/noyce: Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote. · GitHub
Description: Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote. - NoyceDev/noyce
HN text: Hi HN, Noyce is an open-source Apache-2.0 app for Windows, macOS and Linux that allows you to consolidate your multiple agents under one roof so they can continue each other's chat, including automatic switch once a limit is reached and the best part is that it needs no account to start. Built it by directing coding agents because once I got my hands on 3 different providers all I wanted was one app to use them with all their features like browser control and remote sessions, especially since Antigravity lacked it. So you can imagine me learning they have added it a month into the build. This caused Noyce to go beyond and add more features like spawning workers to work on different features from different providers as well as a proper remote control via phone and integrations on Linear, Jira and other platforms. What I really like about this app is that there is no telemetry and like completely local first if you want it, of course to give some features I had to implement some account system but even with that Noyce keeps minimal info and never your chats! It's a Rust app with Electron for desktop and React for web, the Android app is a Capacitor wrapped PWA with native part for widgets. I built it in 8 weeks and a lot of it was dogfooded, developed on itself or at least a version of it. There are still some kinks including the fact the installers aren't signed, macOS builds aren't notarized so it gives a scary warning and iOS doesn't have a native app but I think it's really useful for people who develop using multiple providers and it's a good way to keep everything in one place. If you try it I'd like to know whether this helped your flow or if you have felt need for something like this Site and downloads: https://noyce.dev

Article text:
GitHub - NoyceDev/noyce: Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote. · GitHub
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
NoyceDev
noyce Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote.
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,649 Commits 1,649 Commits Folders and files
.agents/ skills .agents/ skills .cargo .cargo .claude .claude .codex .codex .github .github apps/ desktop apps/ desktop crates crates deploy deploy docs docs examples/ plugins examples/ plugins fixtures fixtures mobile mobile npm npm pkg pkg scripts scripts supabase supabase web web workers/ remote-relay workers/ remote-relay .editorconfig .editorconfig .env.example .env.example .gitattributes .gitattributes .gitignore .gitignore .mcp.json .mcp.json .vercelignore .vercelignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml DESIGN.md DESIGN.md Install-Noyce.bat Install-Noyce.bat LICENSE LICENSE NOTICE NOTICE PRODUCT.md PRODUCT.md README.md README.md SECURITY.md SECURITY.md TRADEMARKS.md TRADEMARKS.md about.hbs about.hbs about.toml about.toml clippy.toml clippy.toml deny.toml deny.toml rust-toolchain.toml rust-toolchain.toml rustfmt.toml rustfmt.toml skills-lock.json skills-lock.json View all files Repository files navigation
Run Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side.
Download · Website · Docs · Changelog · Discord
English | 简体中文 | 日本語 | Español | Português (Brasil) | 한국어
Noyce, the open-source Agentic Development Environment, is a desktop app that runs the AI coding agents you already use: Claude Code, Codex, Antigravity, OpenCode and any other CLI agent. Each agent gets its own Git worktree, branch and terminal. You review the diffs, open the pull request and carry on from your phone. It runs on your own computer, and agents can also run on your own machines over SSH. It needs no account to start and has no telemetry. The agent and its provider do the coding with your own vendor sign-in; Noyce stores or replaces it only if you save a long-lived Claude token or turn on sign-in sync.
Status: Noyce is new and changing quickly. If something breaks, open an issue or tell us on Discord .
One worktree per agent. Agents work in parallel without editing the same checkout.
Your machines. Run agents on this computer, in WSL or on an SSH machine, with a full terminal on each.
One place to review. Diffs with line comments, the Git pane and pull request review sit next to the chat.
Limits and handoff. Usage and limits for every agent, and a short briefing that lets another agent pick up the task when one runs out.
Test on a real device. The agent drives an Android phone or an iOS Simulator in the Device pane beside the chat, and you watch every tap.
A phone remote. Follow chats, answer approvals and agent questions, and use terminals from your phone or a browser over an end-to-end encrypted connection.
Local, with no telemetry. Servers bind to 127.0.0.1 , and noyce doctor --network lists every connection Noyce can make.
Last verified: 2026-12-18 (main after v2.3.2)
Every file is listed with its SHA-256 checksum on noyce.dev/downloads .
The desktop installers are not signed with Apple or Microsoft certificates. Every release is built in public CI from tagged source with published checksums, and the install script and npm never show a warning. The first time you open a downloaded installer, macOS or Windows asks you to confirm once; Open Noyce the first time shows how, and how to check the file first.
# Windows (PowerShell)
irm https: // noyce.dev / downloads / install.ps1 | iex
# Silent install (Noyce-Setup-arm64.exe on Windows on ARM takes the same switches)
Noyce-Setup.exe / VERYSILENT / TASKS = " desktopicon,addtopath "
Windows installers are not Authenticode-signed, so SmartScreen may warn. If it warns, choose More info, then Run anyway. macOS apps are not notarized, so macOS may say Noyce is damaged or cannot be verified: allow it in System Settings > Privacy & Security, or run xattr -dr com.apple.quarantine /Applications/Noyce.app . Open Noyce the first time has every step. Windows (x64 and ARM64) is the only platform whose desktop app installs updates itself. The Windows on ARM desktop app (Noyce-Setup-arm64.exe) is built natively for ARM64, so it runs without x64 emulation. On Windows, Noyce reads running WSL distros and launches agents inside them. Your data stays in ~/.noyce when you update or reinstall.
Install and sign in to at least one agent CLI yourself, for example claude , codex , agy or opencode .
Start Noyce from the desktop app, or run noyce console to open it in your browser. The local daemon binds to 127.0.0.1 only.
Choose a project folder or a repository and an agent, finish any first-run prompt in the workspace terminal and start chatting.
Run noyce doctor to check detected CLIs, log folders and every outbound connection.
Every clip below is the real app running on made-up demo data.
Claude Code is close to its limit. One press moves the chat to Codex with a short briefing of the goal and the changed files.
Your agent tests on a real phone. Connect an Android phone over USB or Wi-Fi, an emulator, or an iOS Simulator on a Mac, and its screen shows live beside the chat. Through the noyce_device tool the agent reads the screen layout, taps, types, and checks logs and crashes. It installs and launches only the app you bound, and you can stop it at any time.
Add a machine you reach over SSH and Noyce checks which agents are installed and signed in there. Open a full terminal on it, or run the install or sign-in command there with one button. Its chats are named after it, like "Codex on build-box".
Pick a repository from GitHub, GitLab or Bitbucket, or paste a clone address. Noyce clones it, makes the chat's worktree and asks how far to trust the project before the agent starts. It works on an SSH machine too: the clone goes to that machine, and your sign-in here is used for that clone only, never saved there.
Hand parts of a job to other agents. Each worker runs in its own worktree, and Noyce starts the next ones as earlier ones finish.
Open a changed file, comment on a line and send the review to the agent. Comments stay anchored to their lines.
See the state of a pull request, its checks and review threads, and send failing checks to the agent without leaving Noyce. Works with GitHub, GitLab and Bitbucket.
Open the same workspace from a phone or any browser through an end-to-end encrypted relay while your computer is online. Chats, approvals and terminals all work there.
Workspace, editor and terminals
Dock panes in a grid, jump to any file with Quick Open, edit in Monaco and run commands in a workspace terminal next to the chat.
Stage changes, write a commit message and commit without leaving Noyce. Branches, stashes and recent commits sit in the same pane.
See turns, tool calls and subagents as a graph, and spot the request that is waiting for you.
Tokens, API-price estimates and limit windows for every agent. Each number carries a trust label, so an estimate is never shown as exact.
Run a prompt on a schedule or when something happens on GitHub, and review what each run changed.
Add a bot that takes requests from Slack, Discord, GitHub or Linear. People you list run right away, or every request waits for your approval.
Add plugins for colour themes, prompts, terminal agent presets and panels. Noyce shows what each one adds and may access before it turns on.
Keep one list of MCP servers and Noyce adds it to every chat, whichever agent runs it. Each chat shows which servers its agent got and why any were left out.
Choose Ask, Trust edits, Trust fully or Skip all permissions for each project. The last two show a warning before you save them.
Send a bug report or feedback from the status bar. Logs are attached only if you tick them, and you can preview the redacted text first.
On first run Noyce checks each agent CLI and shows the command that fixes a missing step.
Tasks. GitHub issues, Linear and Jira on one page. Filter to what is assigned to you, then start a chat or a worktree for an issue, on this computer or an SSH machine, or send it to a chat already working.
Worktrees. Every agent can run in its own worktree, with its branch shown in the chat header.
Compare. Send one request to two agents, each in its own worktree, and keep the answer you prefer.
Side chat. Select text in a reply and ask a question in a side chat without disturbing the main one.
Activity feed. One feed of what agents did, across worktrees, with the items that need you at the top.
Browser pane and Annotate. In the desktop app, pin notes on a page and send them with a screenshot and the element code to the agent.
Remote hosts. Sign a headless host in with noyce account login and enroll it with noyce host , or add SSH machines under Settings > Machines.
The noyce CLI. Script worktrees, sessions, workers, schedules and the browser.
Question cards and plan mode. Answer a Claude Code or Codex question on a card, on the desktop or your phone. A Plan mode toggle appears for agents that have one.
Every slash command. Type / to list the agent's own commands. Commands that need the agent's own screen open in its terminal, with an Open in terminal button.
Thinking effort and compact. Pick Claude Code's thinking effort per chat, and compact a long context with one button.
Long-chat handoff. Choose a free Noyce summary or an AI summary when a long chat moves to another agent, and edit it before it is sent.
Agents in the Browser pane. Agents can click, type and scroll in their own chat's Browser pane while you watch, with a Stop button. They can fill a password field, but Noyce shows only its length and never returns the value, and they cannot type into card, bank or one-time-code fields.
Running. See the background tasks, processes and ports each chat's agent left running, plus Docker containers and Kubernetes pods on this computer and your SSH machines. Stop also ends the background terminals Codex started.
Integration tools. Sign in to GitHub, GitLab, Bitbucket, Jira and Linear. Agents use typed tools for them, and each write asks you first unless you allow it under Agent tools. On Linear, agents can

[truncated]

## Original Extract

Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote. - NoyceDev/noyce

Hi HN, Noyce is an open-source Apache-2.0 app for Windows, macOS and Linux that allows you to consolidate your multiple agents under one roof so they can continue each other's chat, including automatic switch once a limit is reached and the best part is that it needs no account to start. Built it by directing coding agents because once I got my hands on 3 different providers all I wanted was one app to use them with all their features like browser control and remote sessions, especially since Antigravity lacked it. So you can imagine me learning they have added it a month into the build. This caused Noyce to go beyond and add more features like spawning workers to work on different features from different providers as well as a proper remote control via phone and integrations on Linear, Jira and other platforms. What I really like about this app is that there is no telemetry and like completely local first if you want it, of course to give some features I had to implement some account system but even with that Noyce keeps minimal info and never your chats! It's a Rust app with Electron for desktop and React for web, the Android app is a Capacitor wrapped PWA with native part for widgets. I built it in 8 weeks and a lot of it was dogfooded, developed on itself or at least a version of it. There are still some kinks including the fact the installers aren't signed, macOS builds aren't notarized so it gives a scary warning and iOS doesn't have a native app but I think it's really useful for people who develop using multiple providers and it's a good way to keep everything in one place. If you try it I'd like to know whether this helped your flow or if you have felt need for something like this Site and downloads: https://noyce.dev

GitHub - NoyceDev/noyce: Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote. · GitHub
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
NoyceDev
noyce Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Open-source desktop app that runs Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side in isolated Git worktrees, with diff review, pull requests and a phone remote.
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,649 Commits 1,649 Commits Folders and files
.agents/ skills .agents/ skills .cargo .cargo .claude .claude .codex .codex .github .github apps/ desktop apps/ desktop crates crates deploy deploy docs docs examples/ plugins examples/ plugins fixtures fixtures mobile mobile npm npm pkg pkg scripts scripts supabase supabase web web workers/ remote-relay workers/ remote-relay .editorconfig .editorconfig .env.example .env.example .gitattributes .gitattributes .gitignore .gitignore .mcp.json .mcp.json .vercelignore .vercelignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml DESIGN.md DESIGN.md Install-Noyce.bat Install-Noyce.bat LICENSE LICENSE NOTICE NOTICE PRODUCT.md PRODUCT.md README.md README.md SECURITY.md SECURITY.md TRADEMARKS.md TRADEMARKS.md about.hbs about.hbs about.toml about.toml clippy.toml clippy.toml deny.toml deny.toml rust-toolchain.toml rust-toolchain.toml rustfmt.toml rustfmt.toml skills-lock.json skills-lock.json View all files Repository files navigation
Run Claude Code, Codex, Antigravity, OpenCode and any CLI agent side by side.
Download · Website · Docs · Changelog · Discord
English | 简体中文 | 日本語 | Español | Português (Brasil) | 한국어
Noyce, the open-source Agentic Development Environment, is a desktop app that runs the AI coding agents you already use: Claude Code, Codex, Antigravity, OpenCode and any other CLI agent. Each agent gets its own Git worktree, branch and terminal. You review the diffs, open the pull request and carry on from your phone. It runs on your own computer, and agents can also run on your own machines over SSH. It needs no account to start and has no telemetry. The agent and its provider do the coding with your own vendor sign-in; Noyce stores or replaces it only if you save a long-lived Claude token or turn on sign-in sync.
Status: Noyce is new and changing quickly. If something breaks, open an issue or tell us on Discord .
One worktree per agent. Agents work in parallel without editing the same checkout.
Your machines. Run agents on this computer, in WSL or on an SSH machine, with a full terminal on each.
One place to review. Diffs with line comments, the Git pane and pull request review sit next to the chat.
Limits and handoff. Usage and limits for every agent, and a short briefing that lets another agent pick up the task when one runs out.
Test on a real device. The agent drives an Android phone or an iOS Simulator in the Device pane beside the chat, and you watch every tap.
A phone remote. Follow chats, answer approvals and agent questions, and use terminals from your phone or a browser over an end-to-end encrypted connection.
Local, with no telemetry. Servers bind to 127.0.0.1 , and noyce doctor --network lists every connection Noyce can make.
Last verified: 2026-12-18 (main after v2.3.2)
Every file is listed with its SHA-256 checksum on noyce.dev/downloads .
The desktop installers are not signed with Apple or Microsoft certificates. Every release is built in public CI from tagged source with published checksums, and the install script and npm never show a warning. The first time you open a downloaded installer, macOS or Windows asks you to confirm once; Open Noyce the first time shows how, and how to check the file first.
# Windows (PowerShell)
irm https: // noyce.dev / downloads / install.ps1 | iex
# Silent install (Noyce-Setup-arm64.exe on Windows on ARM takes the same switches)
Noyce-Setup.exe / VERYSILENT / TASKS = " desktopicon,addtopath "
Windows installers are not Authenticode-signed, so SmartScreen may warn. If it warns, choose More info, then Run anyway. macOS apps are not notarized, so macOS may say Noyce is damaged or cannot be verified: allow it in System Settings > Privacy & Security, or run xattr -dr com.apple.quarantine /Applications/Noyce.app . Open Noyce the first time has every step. Windows (x64 and ARM64) is the only platform whose desktop app installs updates itself. The Windows on ARM desktop app (Noyce-Setup-arm64.exe) is built natively for ARM64, so it runs without x64 emulation. On Windows, Noyce reads running WSL distros and launches agents inside them. Your data stays in ~/.noyce when you update or reinstall.
Install and sign in to at least one agent CLI yourself, for example claude , codex , agy or opencode .
Start Noyce from the desktop app, or run noyce console to open it in your browser. The local daemon binds to 127.0.0.1 only.
Choose a project folder or a repository and an agent, finish any first-run prompt in the workspace terminal and start chatting.
Run noyce doctor to check detected CLIs, log folders and every outbound connection.
Every clip below is the real app running on made-up demo data.
Claude Code is close to its limit. One press moves the chat to Codex with a short briefing of the goal and the changed files.
Your agent tests on a real phone. Connect an Android phone over USB or Wi-Fi, an emulator, or an iOS Simulator on a Mac, and its screen shows live beside the chat. Through the noyce_device tool the agent reads the screen layout, taps, types, and checks logs and crashes. It installs and launches only the app you bound, and you can stop it at any time.
Add a machine you reach over SSH and Noyce checks which agents are installed and signed in there. Open a full terminal on it, or run the install or sign-in command there with one button. Its chats are named after it, like "Codex on build-box".
Pick a repository from GitHub, GitLab or Bitbucket, or paste a clone address. Noyce clones it, makes the chat's worktree and asks how far to trust the project before the agent starts. It works on an SSH machine too: the clone goes to that machine, and your sign-in here is used for that clone only, never saved there.
Hand parts of a job to other agents. Each worker runs in its own worktree, and Noyce starts the next ones as earlier ones finish.
Open a changed file, comment on a line and send the review to the agent. Comments stay anchored to their lines.
See the state of a pull request, its checks and review threads, and send failing checks to the agent without leaving Noyce. Works with GitHub, GitLab and Bitbucket.
Open the same workspace from a phone or any browser through an end-to-end encrypted relay while your computer is online. Chats, approvals and terminals all work there.
Workspace, editor and terminals
Dock panes in a grid, jump to any file with Quick Open, edit in Monaco and run commands in a workspace terminal next to the chat.
Stage changes, write a commit message and commit without leaving Noyce. Branches, stashes and recent commits sit in the same pane.
See turns, tool calls and subagents as a graph, and spot the request that is waiting for you.
Tokens, API-price estimates and limit windows for every agent. Each number carries a trust label, so an estimate is never shown as exact.
Run a prompt on a schedule or when something happens on GitHub, and review what each run changed.
Add a bot that takes requests from Slack, Discord, GitHub or Linear. People you list run right away, or every request waits for your approval.
Add plugins for colour themes, prompts, terminal agent presets and panels. Noyce shows what each one adds and may access before it turns on.
Keep one list of MCP servers and Noyce adds it to every chat, whichever agent runs it. Each chat shows which servers its agent got and why any were left out.
Choose Ask, Trust edits, Trust fully or Skip all permissions for each project. The last two show a warning before you save them.
Send a bug report or feedback from the status bar. Logs are attached only if you tick them, and you can preview the redacted text first.
On first run Noyce checks each agent CLI and shows the command that fixes a missing step.
Tasks. GitHub issues, Linear and Jira on one page. Filter to what is assigned to you, then start a chat or a worktree for an issue, on this computer or an SSH machine, or send it to a chat already working.
Worktrees. Every agent can run in its own worktree, with its branch shown in the chat header.
Compare. Send one request to two agents, each in its own worktree, and keep the answer you prefer.
Side chat. Select text in a reply and ask a question in a side chat without disturbing the main one.
Activity feed. One feed of what agents did, across worktrees, with the items that need you at the top.
Browser pane and Annotate. In the desktop app, pin notes on a page and send them with a screenshot and the element code to the agent.
Remote hosts. Sign a headless host in with noyce account login and enroll it with noyce host , or add SSH machines under Settings > Machines.
The noyce CLI. Script worktrees, sessions, workers, schedules and the browser.
Question cards and plan mode. Answer a Claude Code or Codex question on a card, on the desktop or your phone. A Plan mode toggle appears for agents that have one.
Every slash command. Type / to list the agent's own commands. Commands that need the agent's own screen open in its terminal, with an Open in terminal button.
Thinking effort and compact. Pick Claude Code's thinking effort per chat, and compact a long context with one button.
Long-chat handoff. Choose a free Noyce summary or an AI summary when a long chat moves to another agent, and edit it before it is sent.
Agents in the Browser pane. Agents can click, type and scroll in their own chat's Browser pane while you watch, with a Stop button. They can fill a password field, but Noyce shows only its length and never returns the value, and they cannot type into card, bank or one-time-code fields.
Running. See the background tasks, processes and ports each chat's agent left running, plus Docker containers and Kubernetes pods on this computer and your SSH machines. Stop also ends the background terminals Codex started.
Integration tools. Sign in to GitHub, GitLab, Bitbucket, Jira and Linear. Agents use typed tools for them, and each write asks you first unless you allow it under Agent tools. On Linear, agents can

[truncated]
