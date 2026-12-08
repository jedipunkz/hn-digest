---
source: "https://github.com/Neuralflows/axon-terminal"
hn_url: "https://news.ycombinator.com/item?id=50809162"
title: "Show HN: Lichen, a Windows app to see which Claude Code agent is waiting on you"
article_title: "GitHub - Neuralflows/axon-terminal: Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations. · GitHub"
image: "https://opengraph.githubassets.com/71c1ea4aafaf108395cd382655a79056823ae0cc9b95cb510474fb026f89670c/Neuralflows/axon-terminal"
author: "jarkillo"
captured_at: "2026-12-08T15:23:36Z"
capture_tool: "hn-digest"
hn_id: 50809162
score: 1
comments: 0
posted_at: "2026-12-08T14:56:54Z"
tags:
  - hacker-news
---

# Show HN: Lichen, a Windows app to see which Claude Code agent is waiting on you

- HN: [50809162](https://news.ycombinator.com/item?id=50809162)
- Source: [github.com](https://github.com/Neuralflows/axon-terminal)
- Score: 1
- Comments: 0
- Posted: 2026-12-08T14:56:54Z

## Translation

Title: Show HN: Lichen, a Windows app to see which Claude Code agent is waiting on you
Article title: GitHub - Neuralflows/axon-terminal: Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations. · GitHub
Description: Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations. - Neuralflows/axon-terminal

Article text:
GitHub - Neuralflows/axon-terminal: Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations. · GitHub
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
Neuralflows
axon-terminal Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations.
uselichen.com/?utm_source=github Topics
Readme License Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
62 Commits 62 Commits Folders and files
.github/ ISSUE_TEMPLATE .github/ ISSUE_TEMPLATE assets assets notas notas screenshots/ 2.0/ en screenshots/ 2.0/ en CHANGELOG.md CHANGELOG.md LICENSE LICENSE README.md README.md View all files Repository files navigation
Your coding agents, managed and fast.
Built for speed first: in our lab benchmark (jsdom, not the live app), a 300-turn conversation re-renders in about 12-13 ms per tool event (median; p90 under 25 ms), down from 1.8 s in earlier versions. Run your Claude Code and Codex agents as a team, see at a glance what each one is doing, check the context and cost of the one in front of you, and talk to them by voice. Free for Windows.
Microsoft Store ·
Download from Releases ·
uselichen.com
With several coding agents running, the hard part isn't reading their code: it's knowing which one is stuck, how much context it has left, what it costs and what it already tried last week. Run three of them in terminals and you also become the messenger between them.
Lichen is a desktop app for directing coding agents, built for speed first. Everything in one place.
"Since I started using Lichen I don't open a terminal, VS Code or File Explorer anymore. My agents do all of it inside Lichen, and it stays open all day."
— Manu, who builds Lichen
Fast in long conversations. In our lab benchmark (jsdom, not the live app), a 300-turn conversation (6 tool calls per turn) re-renders in about 12-13 ms per tool event (median; p90 under 25 ms), down from 1.8 s in earlier versions. Find past conversations by name, project or the start of their first message, and pick them up again.
A team, not a pile of tabs. Agents can message each other and open new sessions to hand work over, and Lichen warns you when a conversation is getting expensive to keep going. Your assistant keeps track of all of them while you talk to one.
Every agent at a glance. Each tab shows whether its agent is working, done or waiting for you. For the tab in front of you, the bottom bar shows its context and its cost, next to how much of your Claude plan's 5-hour and weekly limits is gone (Codex limits are not shown). Lichen warns you before a long conversation's prompt cache runs out.
Talk to them. Voice in and out, and an avatar for your assistant.
The details, when you want them. Every tool call, process, hook and MCP server, the git diff and the project files, next to the conversation. Agents can propose a deletion instead of doing it: you approve it with a click and a confirmation, and it goes to a trash you can restore it from.
Remote machines too. Run Claude Code sessions on a server over SSH, with your SSH key, in the same window. The file, git, diff and terminal panels only work in local sessions for now.
Permission requests you can actually read. Allow once, for the session or always, with a plain explanation and the exact command one click away.
Private by default. No account needed. Without one, the only requests to Lichen's servers are the update check and the news (versions before 2.0 also fetch the list of revoked licenses once a day, an empty request apart from your IP); usage telemetry and crash reports stay off unless you turn them on (nothing is preselected). Details on the privacy page .
With a Lichen account (waitlist; not open yet): memory your agents share across sessions, an issue tracker they run themselves over MCP, and CI checks on each commit, tied to its issue. Join the waitlist →
Windows 10 (1903 or later) or Windows 11, 64-bit.
Claude Code (Claude account, Anthropic API key or OpenRouter key) and/or Codex (ChatGPT sign-in or OpenRouter key).
Get it from the Microsoft Store (it updates itself) or download the installer from Releases .
Open the app, pick a project folder and start a session.
Found a bug or missing something? Open an issue .
See Releases and CHANGELOG.md .
Free for personal and commercial use. Lichen isn't open source: the binaries and the changelog are public here. Full text: LICENSE and uselichen.com/license .
Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations.
uselichen.com/?utm_source=github Topics
Readme License Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations. - Neuralflows/axon-terminal

GitHub - Neuralflows/axon-terminal: Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations. · GitHub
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
Neuralflows
axon-terminal Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations.
uselichen.com/?utm_source=github Topics
Readme License Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
62 Commits 62 Commits Folders and files
.github/ ISSUE_TEMPLATE .github/ ISSUE_TEMPLATE assets assets notas notas screenshots/ 2.0/ en screenshots/ 2.0/ en CHANGELOG.md CHANGELOG.md LICENSE LICENSE README.md README.md View all files Repository files navigation
Your coding agents, managed and fast.
Built for speed first: in our lab benchmark (jsdom, not the live app), a 300-turn conversation re-renders in about 12-13 ms per tool event (median; p90 under 25 ms), down from 1.8 s in earlier versions. Run your Claude Code and Codex agents as a team, see at a glance what each one is doing, check the context and cost of the one in front of you, and talk to them by voice. Free for Windows.
Microsoft Store ·
Download from Releases ·
uselichen.com
With several coding agents running, the hard part isn't reading their code: it's knowing which one is stuck, how much context it has left, what it costs and what it already tried last week. Run three of them in terminals and you also become the messenger between them.
Lichen is a desktop app for directing coding agents, built for speed first. Everything in one place.
"Since I started using Lichen I don't open a terminal, VS Code or File Explorer anymore. My agents do all of it inside Lichen, and it stays open all day."
— Manu, who builds Lichen
Fast in long conversations. In our lab benchmark (jsdom, not the live app), a 300-turn conversation (6 tool calls per turn) re-renders in about 12-13 ms per tool event (median; p90 under 25 ms), down from 1.8 s in earlier versions. Find past conversations by name, project or the start of their first message, and pick them up again.
A team, not a pile of tabs. Agents can message each other and open new sessions to hand work over, and Lichen warns you when a conversation is getting expensive to keep going. Your assistant keeps track of all of them while you talk to one.
Every agent at a glance. Each tab shows whether its agent is working, done or waiting for you. For the tab in front of you, the bottom bar shows its context and its cost, next to how much of your Claude plan's 5-hour and weekly limits is gone (Codex limits are not shown). Lichen warns you before a long conversation's prompt cache runs out.
Talk to them. Voice in and out, and an avatar for your assistant.
The details, when you want them. Every tool call, process, hook and MCP server, the git diff and the project files, next to the conversation. Agents can propose a deletion instead of doing it: you approve it with a click and a confirmation, and it goes to a trash you can restore it from.
Remote machines too. Run Claude Code sessions on a server over SSH, with your SSH key, in the same window. The file, git, diff and terminal panels only work in local sessions for now.
Permission requests you can actually read. Allow once, for the session or always, with a plain explanation and the exact command one click away.
Private by default. No account needed. Without one, the only requests to Lichen's servers are the update check and the news (versions before 2.0 also fetch the list of revoked licenses once a day, an empty request apart from your IP); usage telemetry and crash reports stay off unless you turn them on (nothing is preselected). Details on the privacy page .
With a Lichen account (waitlist; not open yet): memory your agents share across sessions, an issue tracker they run themselves over MCP, and CI checks on each commit, tied to its issue. Join the waitlist →
Windows 10 (1903 or later) or Windows 11, 64-bit.
Claude Code (Claude account, Anthropic API key or OpenRouter key) and/or Codex (ChatGPT sign-in or OpenRouter key).
Get it from the Microsoft Store (it updates itself) or download the installer from Releases .
Open the app, pick a project folder and start a session.
Found a bug or missing something? Open an issue .
See Releases and CHANGELOG.md .
Free for personal and commercial use. Lichen isn't open source: the binaries and the changelog are public here. Full text: LICENSE and uselichen.com/license .
Lichen: manage and talk to your Claude Code and Codex agents, fast. Free Windows app built for speed first: it stays fast even with huge conversations.
uselichen.com/?utm_source=github Topics
Readme License Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
