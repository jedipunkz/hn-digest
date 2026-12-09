---
source: "https://github.com/zoeark-labs/scopelint"
hn_url: "https://news.ycombinator.com/item?id=50822678"
title: "Show HN: Scopelint is a Zero-dependency CLI to stop AI agents over-reading repos"
article_title: "GitHub - zoeark-labs/scopelint: Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents. · GitHub"
image: "https://opengraph.githubassets.com/4647b08cf3bafdeea71a8f08f21c459d6a5d7e1489e767c8d719ae00e6479d7a/zoeark-labs/scopelint"
author: "secworld"
captured_at: "2026-12-09T14:21:11Z"
capture_tool: "hn-digest"
hn_id: 50822678
score: 1
comments: 0
posted_at: "2026-12-09T14:01:45Z"
tags:
  - hacker-news
---

# Show HN: Scopelint is a Zero-dependency CLI to stop AI agents over-reading repos

- HN: [50822678](https://news.ycombinator.com/item?id=50822678)
- Source: [github.com](https://github.com/zoeark-labs/scopelint)
- Score: 1
- Comments: 0
- Posted: 2026-12-09T14:01:45Z

## Translation

Title: Show HN: Scopelint is a Zero-dependency CLI to stop AI agents over-reading repos
Article title: GitHub - zoeark-labs/scopelint: Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents. · GitHub
Description: Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents. - zoeark-labs/scopelint

Article text:
GitHub - zoeark-labs/scopelint: Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents. · GitHub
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
zoeark-labs
scopelint Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.cursor/ commands .cursor/ commands .github/ prompts .github/ prompts .windsurf/ workflows .windsurf/ workflows bin bin src src templates templates .gitignore .gitignore .scopelint.json .scopelint.json LICENSE LICENSE NOTICE NOTICE README.md README.md package.json package.json View all files Repository files navigation
scopelint is a zero-dependency Node.js CLI that helps you scope AI coding agent work before it burns context. It also records what actually happened after .
Works with Grok Build (Cursor) , Claude Code , and other agents (pre-flight everywhere; hooks + history on supported editors).
npx scopelint init
Before you prompt an agent, run scopelint “<prompt>”
npx scopelint " <prompt> "
# Examples:
scopelint " do a security audit "
scopelint " fix the login bug "
scopelint " refactor the checkout flow "
scopelint " explain how billing works "
In a TTY, pick 1 – 3 (or 4 Custom) to copy a scoped prompt.
Inspecting Sessions & Prompt History
Once scopelint init is set up, your editor records file reads and submitted prompts automatically in the background. Run these anytime:
npx scopelint report # view files read & token estimate from the last session
npx scopelint history # list recent submitted prompts
npx scopelint history api # search past prompts by keyword
npx scopelint history 1 # view full prompt #1 and optionally copy to clipboard
Command reference
Command
Purpose
scopelint "<prompt>"
Scan workspace, match intent, suggest narrowed @domain prompts
scopelint init
.scopelint.json , .gitignore , Cursor / Claude hooks & slash templates
scopelint history [query | #]
List, search by keyword, or inspect a past prompt (see .scopelint/history.md)
scopelint report
Last session reads & tokens (see .scopelint/last-run.md )
After init , hooked agents run scopelint hook submit | read | stop automatically (stdin JSON, fail-open).
npx scopelint "<prompt>" works with any AI coding assistant. scopelint init also configures automatic background recording and slash workflows where supported:
Language-agnostic workspace scanning
The scanner is built for real repos, not toy trees:
Live .gitignore merged with universal vendor/build ignores ( node_modules , venv , target , dist , Pods , …) and your .scopelint.json ignore list
Skips hidden directories ( .git , .cursor , .cache , …), binary/media extensions, and files > 500 KB
Monorepo drill-down : containers src , apps , packages , services , crates , cmd , internal , app expose immediate children as domains (e.g. @packages/auth )
Code-first ranking : docs/static folders ( docs , public , assets , …) are deprioritized so lib , api , hooks surface first
Domains need only 1 file to count; pre-flight always offers 3 narrowed suggestions when any code domain exists
Agents
Pre-flight
Recorder & history
Grok Build (Cursor), Claude Code
CLI + slash command
Hooks: submit on prompt, read on file access, stop on session end
Windsurf, Copilot, Cline, Aider, …
CLI + workflow templates from init
scopelint report filesystem fallback (last 10 min activity)
scopelint init writes .cursor/ , .claude/ , .github/prompts/ , .windsurf/workflows/ , and mirrors .grok-build/ or .grokbuild/ only if that folder exists in your home directory.
scopelint init copies defaults to .scopelint.json . Merge order: package template → ~/.scopelint.json → ./.scopelint.json .
npm install -g scopelint
# or
npx scopelint --help
About
Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents. - zoeark-labs/scopelint

GitHub - zoeark-labs/scopelint: Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents. · GitHub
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
zoeark-labs
scopelint Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.cursor/ commands .cursor/ commands .github/ prompts .github/ prompts .windsurf/ workflows .windsurf/ workflows bin bin src src templates templates .gitignore .gitignore .scopelint.json .scopelint.json LICENSE LICENSE NOTICE NOTICE README.md README.md package.json package.json View all files Repository files navigation
scopelint is a zero-dependency Node.js CLI that helps you scope AI coding agent work before it burns context. It also records what actually happened after .
Works with Grok Build (Cursor) , Claude Code , and other agents (pre-flight everywhere; hooks + history on supported editors).
npx scopelint init
Before you prompt an agent, run scopelint “<prompt>”
npx scopelint " <prompt> "
# Examples:
scopelint " do a security audit "
scopelint " fix the login bug "
scopelint " refactor the checkout flow "
scopelint " explain how billing works "
In a TTY, pick 1 – 3 (or 4 Custom) to copy a scoped prompt.
Inspecting Sessions & Prompt History
Once scopelint init is set up, your editor records file reads and submitted prompts automatically in the background. Run these anytime:
npx scopelint report # view files read & token estimate from the last session
npx scopelint history # list recent submitted prompts
npx scopelint history api # search past prompts by keyword
npx scopelint history 1 # view full prompt #1 and optionally copy to clipboard
Command reference
Command
Purpose
scopelint "<prompt>"
Scan workspace, match intent, suggest narrowed @domain prompts
scopelint init
.scopelint.json , .gitignore , Cursor / Claude hooks & slash templates
scopelint history [query | #]
List, search by keyword, or inspect a past prompt (see .scopelint/history.md)
scopelint report
Last session reads & tokens (see .scopelint/last-run.md )
After init , hooked agents run scopelint hook submit | read | stop automatically (stdin JSON, fail-open).
npx scopelint "<prompt>" works with any AI coding assistant. scopelint init also configures automatic background recording and slash workflows where supported:
Language-agnostic workspace scanning
The scanner is built for real repos, not toy trees:
Live .gitignore merged with universal vendor/build ignores ( node_modules , venv , target , dist , Pods , …) and your .scopelint.json ignore list
Skips hidden directories ( .git , .cursor , .cache , …), binary/media extensions, and files > 500 KB
Monorepo drill-down : containers src , apps , packages , services , crates , cmd , internal , app expose immediate children as domains (e.g. @packages/auth )
Code-first ranking : docs/static folders ( docs , public , assets , …) are deprioritized so lib , api , hooks surface first
Domains need only 1 file to count; pre-flight always offers 3 narrowed suggestions when any code domain exists
Agents
Pre-flight
Recorder & history
Grok Build (Cursor), Claude Code
CLI + slash command
Hooks: submit on prompt, read on file access, stop on session end
Windsurf, Copilot, Cline, Aider, …
CLI + workflow templates from init
scopelint report filesystem fallback (last 10 min activity)
scopelint init writes .cursor/ , .claude/ , .github/prompts/ , .windsurf/workflows/ , and mirrors .grok-build/ or .grokbuild/ only if that folder exists in your home directory.
scopelint init copies defaults to .scopelint.json . Merge order: package template → ~/.scopelint.json → ./.scopelint.json .
npm install -g scopelint
# or
npx scopelint --help
About
Zero-token pre-flight blast-radius scoping, Flight Recorder, and searchable prompt history for AI coding agents.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
