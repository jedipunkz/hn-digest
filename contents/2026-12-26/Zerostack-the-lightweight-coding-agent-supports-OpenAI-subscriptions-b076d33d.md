---
source: "https://github.com/gi-dellav/zerostack/releases/tag/v1.8.8"
hn_url: "https://news.ycombinator.com/item?id=51063590"
title: "Zerostack, the lightweight coding agent supports OpenAI subscriptions"
article_title: "Release v1.8.8 · gi-dellav/zerostack · GitHub"
image: "https://opengraph.githubassets.com/ea155102e8bd14052780e08e1ad89f8593eff8090eb9b00bdc6a52c1ac3a0585/gi-dellav/zerostack/releases/tag/v1.8.8"
author: "gidellav"
captured_at: "2026-12-26T17:24:43Z"
capture_tool: "hn-digest"
hn_id: 51063590
score: 1
comments: 0
posted_at: "2026-12-26T17:06:04Z"
tags:
  - hacker-news
---

# Zerostack, the lightweight coding agent supports OpenAI subscriptions

- HN: [51063590](https://news.ycombinator.com/item?id=51063590)
- Source: [github.com](https://github.com/gi-dellav/zerostack/releases/tag/v1.8.8)
- Score: 1
- Comments: 0
- Posted: 2026-12-26T17:06:04Z

## Translation

Title: Zerostack, the lightweight coding agent supports OpenAI subscriptions
Article title: Release v1.8.8 · gi-dellav/zerostack · GitHub
Description: Lightweight coding agent written in Rust, optimized for memory footprint and performance - Release v1.8.8 · gi-dellav/zerostack

Article text:
Release v1.8.8 · gi-dellav/zerostack · GitHub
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
gi-dellav
Filter
Loading
Sorry, something went wrong.
There was an error while loading. Please reload this page .
tuned default Bash permissions in order to be less strict
edited system prompt in order to prioritize native tools over bash commands (ex. grep/find)
set max output tokens for compaction to 8k
fixed tool call references in sessions (fixes #392 )
added failback for the edit tool (fixes #383 )
chore: refresh model catalog from models.dev by @xavierforge in #376
feat(reasoning): send the reasoning level to the provider by @xavierforge in #375
chore: refresh model catalog from models.dev by @xavierforge in #393
feat(acp): compact context, report live usage, break repeated tool-call loops by @YucelPeynirci in #391
feat(acp): persist ACP sessions so they survive a restart by @YucelPeynirci in #390
fix(permission): do not auto-allow path tools outside the project by @YucelPeynirci in #389
fix(edit): reject malformed SEARCH/REPLACE delimiters by @josejuan in #384
ci: bump the actions group across 1 directory with 4 updates by @dependabot [bot] in #394
build: bump the cargo group across 1 directory with 9 updates by @dependabot [bot] in #395
docs: fix leftover UberLLM name in provider index by @nhocqn in #388
fix(acp): make the unused finish_turn wrapper test-only by @xavierforge in #397
feat(chatgpt): sign in with ChatGPT to use a Plus or Pro plan by @xavierforge in #396
feat(edit): add opt-in exact edit_patch mode by @josejuan in #399
docs: name the MartLLM provider recipe after the product by @al-global-tech in #401
feat(sandbox): add native macOS sandbox-exec backend by @YucelPeynirci in #402
fix(acp): improve compaction speed, cut selection, and multi-compaction recall by @YucelPeynirci in #404
fix(agent,acp): recover invalid tool calls, empty replies, and errored turns by @YucelPeynirci in #403
@YucelPeynirci made their first contribution in #391
@josejuan made their first contribution in #384
@nhocqn made their first contribution in #388
Full Changelog : v1.8.7...v1.8.8
There was an error while loading. Please reload this page .
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Lightweight coding agent written in Rust, optimized for memory footprint and performance - Release v1.8.8 · gi-dellav/zerostack

Release v1.8.8 · gi-dellav/zerostack · GitHub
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
gi-dellav
Filter
Loading
Sorry, something went wrong.
There was an error while loading. Please reload this page .
tuned default Bash permissions in order to be less strict
edited system prompt in order to prioritize native tools over bash commands (ex. grep/find)
set max output tokens for compaction to 8k
fixed tool call references in sessions (fixes #392 )
added failback for the edit tool (fixes #383 )
chore: refresh model catalog from models.dev by @xavierforge in #376
feat(reasoning): send the reasoning level to the provider by @xavierforge in #375
chore: refresh model catalog from models.dev by @xavierforge in #393
feat(acp): compact context, report live usage, break repeated tool-call loops by @YucelPeynirci in #391
feat(acp): persist ACP sessions so they survive a restart by @YucelPeynirci in #390
fix(permission): do not auto-allow path tools outside the project by @YucelPeynirci in #389
fix(edit): reject malformed SEARCH/REPLACE delimiters by @josejuan in #384
ci: bump the actions group across 1 directory with 4 updates by @dependabot [bot] in #394
build: bump the cargo group across 1 directory with 9 updates by @dependabot [bot] in #395
docs: fix leftover UberLLM name in provider index by @nhocqn in #388
fix(acp): make the unused finish_turn wrapper test-only by @xavierforge in #397
feat(chatgpt): sign in with ChatGPT to use a Plus or Pro plan by @xavierforge in #396
feat(edit): add opt-in exact edit_patch mode by @josejuan in #399
docs: name the MartLLM provider recipe after the product by @al-global-tech in #401
feat(sandbox): add native macOS sandbox-exec backend by @YucelPeynirci in #402
fix(acp): improve compaction speed, cut selection, and multi-compaction recall by @YucelPeynirci in #404
fix(agent,acp): recover invalid tool calls, empty replies, and errored turns by @YucelPeynirci in #403
@YucelPeynirci made their first contribution in #391
@josejuan made their first contribution in #384
@nhocqn made their first contribution in #388
Full Changelog : v1.8.7...v1.8.8
There was an error while loading. Please reload this page .
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
