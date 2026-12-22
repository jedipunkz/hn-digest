---
source: "https://github.com/Andy7yan/ai-copyleft-license"
hn_url: "https://news.ycombinator.com/item?id=51000867"
title: "AICL – Copyleft against closed AI: share weights or data"
article_title: "GitHub - Andy7yan/ai-copyleft-license · GitHub"
image: "https://opengraph.githubassets.com/7d44ee78ef885748749a71dac66b2fb8f76fd6065e60a75b2399703e5f95d15d/Andy7yan/ai-copyleft-license"
author: "andy6yan"
captured_at: "2026-12-22T03:03:14Z"
capture_tool: "hn-digest"
hn_id: 51000867
score: 1
comments: 0
posted_at: "2026-12-22T02:21:26Z"
tags:
  - hacker-news
---

# AICL – Copyleft against closed AI: share weights or data

- HN: [51000867](https://news.ycombinator.com/item?id=51000867)
- Source: [github.com](https://github.com/Andy7yan/ai-copyleft-license)
- Score: 1
- Comments: 0
- Posted: 2026-12-22T02:21:26Z

## Translation

Title: AICL – Copyleft against closed AI: share weights or data
Article title: GitHub - Andy7yan/ai-copyleft-license · GitHub
Description: Contribute to Andy7yan/ai-copyleft-license development by creating an account on GitHub.

Article text:
GitHub - Andy7yan/ai-copyleft-license · GitHub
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
Andy7yan
ai-copyleft-license Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
.github/ ISSUE_TEMPLATE .github/ ISSUE_TEMPLATE docs docs licenses licenses specifications specifications CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md README.zh-CN.md README.zh-CN.md View all files Repository files navigation
Share the weights or share the training data. Choose at each stage.
v0.1 Public Draft · 中文 · 13 test cases · Related work
A lab releases model weights. A company fine-tunes them on private data and sells API access. Can it keep both the update and the data private?
Under AICL, if the company relies on the license for that update, no . It can keep its data private by publishing a usable update. It can keep the update private by sharing the full fine-tuning data. It can charge for the API either way.
For each stage covered by the draft (§§4–5) , publish one side within 30 days of first deployment.
One full release can cover multiple stages. If only the final model goes live after pretraining, SFT and RL, publishing its complete usable checkpoint under §5A covers all three when it retains their updates. No intermediate checkpoints are required. A separately deployed base keeps its own deadline.
An independent lab's earlier corpus stays out of scope. Your own later updates count, even when you switch to private data. For example, you could share a pretrained checkpoint and the preference data for a later alignment stage. An adapter that requires a paid API fails the usability test.
The draft also covers distributed software modifications and source availability. Simply running a training library does not trigger a model release.
Submit a counterexample or review the open questions . Start with a real constraint. What could the next developer actually run?
This is an experimental proposal for review. A trainer may have independent rights or exclude the material entirely. Copyright in weights and the reach of downstream conditions remain uncertain. No OSI approval or guaranteed enforcement is claimed. Seek legal review before adoption.
Contributing · Machine-readable reservations · Text and docs under CC BY 4.0
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Contribute to Andy7yan/ai-copyleft-license development by creating an account on GitHub.

GitHub - Andy7yan/ai-copyleft-license · GitHub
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
Andy7yan
ai-copyleft-license Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
.github/ ISSUE_TEMPLATE .github/ ISSUE_TEMPLATE docs docs licenses licenses specifications specifications CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md README.zh-CN.md README.zh-CN.md View all files Repository files navigation
Share the weights or share the training data. Choose at each stage.
v0.1 Public Draft · 中文 · 13 test cases · Related work
A lab releases model weights. A company fine-tunes them on private data and sells API access. Can it keep both the update and the data private?
Under AICL, if the company relies on the license for that update, no . It can keep its data private by publishing a usable update. It can keep the update private by sharing the full fine-tuning data. It can charge for the API either way.
For each stage covered by the draft (§§4–5) , publish one side within 30 days of first deployment.
One full release can cover multiple stages. If only the final model goes live after pretraining, SFT and RL, publishing its complete usable checkpoint under §5A covers all three when it retains their updates. No intermediate checkpoints are required. A separately deployed base keeps its own deadline.
An independent lab's earlier corpus stays out of scope. Your own later updates count, even when you switch to private data. For example, you could share a pretrained checkpoint and the preference data for a later alignment stage. An adapter that requires a paid API fails the usability test.
The draft also covers distributed software modifications and source availability. Simply running a training library does not trigger a model release.
Submit a counterexample or review the open questions . Start with a real constraint. What could the next developer actually run?
This is an experimental proposal for review. A trainer may have independent rights or exclude the material entirely. Copyright in weights and the reach of downstream conditions remain uncertain. No OSI approval or guaranteed enforcement is claimed. Seek legal review before adoption.
Contributing · Machine-readable reservations · Text and docs under CC BY 4.0
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
