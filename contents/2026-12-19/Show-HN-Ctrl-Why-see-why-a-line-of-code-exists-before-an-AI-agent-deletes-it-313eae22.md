---
source: "https://ctrlwhy.web.app"
hn_url: "https://news.ycombinator.com/item?id=50963479"
title: "Show HN: Ctrl+Why – see why a line of code exists before an AI agent deletes it"
article_title: "Ctrl+Why: why is this code here?"
image: "https://ctrlwhy.web.app/img/og.jpg"
author: "DhanushSRK"
captured_at: "2026-12-19T10:29:06Z"
capture_tool: "hn-digest"
hn_id: 50963479
score: 1
comments: 0
posted_at: "2026-12-19T09:54:56Z"
tags:
  - hacker-news
---

# Show HN: Ctrl+Why – see why a line of code exists before an AI agent deletes it

- HN: [50963479](https://news.ycombinator.com/item?id=50963479)
- Source: [ctrlwhy.web.app](https://ctrlwhy.web.app)
- Score: 1
- Comments: 0
- Posted: 2026-12-19T09:54:56Z

## Translation

Title: Show HN: Ctrl+Why – see why a line of code exists before an AI agent deletes it
Article title: Ctrl+Why: why is this code here?
Description: Ctrl+Z undoes. Ctrl+Y redoes. Ctrl+Why tells you why. The decision behind every line of code, in your team

Article text:
Ctrl + Why
Install for VS Code
Ctrl+Z undoes. Ctrl+Y redoes. Ctrl+Why tells you why.
Put the cursor on any line and see the decision behind it: the reason in your team's exact words from commits, pull requests and reviews, what was rejected, and who decided. Before you or your coding agent undo it.
Local and free. No account, no API key, no telemetry.
The decision behind any line, in the words of whoever made it.
The decision shows at the end of the line you are on. Hover for the reasons, what was rejected and what it asks of later changes. Formatting and move commits are skipped, so you see the change that mattered.
Undo a decision by accident? Caught on the exact line.
Bring back code or a dependency that a decision removed on purpose, or break a team rule, and the Problems panel says so, with the reason. In CI, ctrlwhy ci checks every pull request, and ctrlwhy guard install checks every commit.
"Why did we drop Redis?" Answered with the real reason.
Ask in plain words. You get the decisions with the quotes that explain them, not a guess.
Your agent gets the same memory.
Copilot gets it automatically in VS Code. One command connects Cursor, Codex, Windsurf, or any agent through AGENTS.md. Before it edits a file, the agent asks why the file is the way it is, and where the agent allows it, an edit that would undo a decision is stopped until you say so.
$ ctrlwhy connect cursor
✓ Cursor MCP server
~/.cursor/mcp.json
✓ Cursor rule
.cursor/rules/ctrlwhy.mdc
# the agent, before it edits src/db.ts:
→ context("src/db.ts")
Use a single database connection per worker instead of a pool
Decided by Marco (author).
Why:
> "With 12 workers that is 240 connections, which
exhausted Postgres's max_connections of 200 during
the Black Friday load test."
Private by design
Local. Free. Nothing leaves your machine.
Everything is stored on your machine, in ~/.ctrlwhy .
No account, no API key, no telemetry.
GitHub is read only, with your own sign-in. The token is never written to disk.
Your agent is the model, so there is no extra bill.
The same tool in your terminal.

## Original Extract

Ctrl+Z undoes. Ctrl+Y redoes. Ctrl+Why tells you why. The decision behind every line of code, in your team

Ctrl + Why
Install for VS Code
Ctrl+Z undoes. Ctrl+Y redoes. Ctrl+Why tells you why.
Put the cursor on any line and see the decision behind it: the reason in your team's exact words from commits, pull requests and reviews, what was rejected, and who decided. Before you or your coding agent undo it.
Local and free. No account, no API key, no telemetry.
The decision behind any line, in the words of whoever made it.
The decision shows at the end of the line you are on. Hover for the reasons, what was rejected and what it asks of later changes. Formatting and move commits are skipped, so you see the change that mattered.
Undo a decision by accident? Caught on the exact line.
Bring back code or a dependency that a decision removed on purpose, or break a team rule, and the Problems panel says so, with the reason. In CI, ctrlwhy ci checks every pull request, and ctrlwhy guard install checks every commit.
"Why did we drop Redis?" Answered with the real reason.
Ask in plain words. You get the decisions with the quotes that explain them, not a guess.
Your agent gets the same memory.
Copilot gets it automatically in VS Code. One command connects Cursor, Codex, Windsurf, or any agent through AGENTS.md. Before it edits a file, the agent asks why the file is the way it is, and where the agent allows it, an edit that would undo a decision is stopped until you say so.
$ ctrlwhy connect cursor
✓ Cursor MCP server
~/.cursor/mcp.json
✓ Cursor rule
.cursor/rules/ctrlwhy.mdc
# the agent, before it edits src/db.ts:
→ context("src/db.ts")
Use a single database connection per worker instead of a pool
Decided by Marco (author).
Why:
> "With 12 workers that is 240 connections, which
exhausted Postgres's max_connections of 200 during
the Black Friday load test."
Private by design
Local. Free. Nothing leaves your machine.
Everything is stored on your machine, in ~/.ctrlwhy .
No account, no API key, no telemetry.
GitHub is read only, with your own sign-in. The token is never written to disk.
Your agent is the model, so there is no extra bill.
The same tool in your terminal.
