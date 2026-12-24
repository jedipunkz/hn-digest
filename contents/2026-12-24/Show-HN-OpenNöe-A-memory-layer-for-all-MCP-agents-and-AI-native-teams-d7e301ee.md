---
source: "https://opennoe.com/"
hn_url: "https://news.ycombinator.com/item?id=51036833"
title: "Show HN: OpenNöe – A memory layer for all MCP agents and AI-native teams"
article_title: "OpenNöe — Project memory that people and AI agents read together"
image: "https://opennoe.com/og.png"
author: "lhy0718"
captured_at: "2026-12-24T13:21:28Z"
capture_tool: "hn-digest"
hn_id: 51036833
score: 1
comments: 2
posted_at: "2026-12-24T12:40:07Z"
tags:
  - hacker-news
---

# Show HN: OpenNöe – A memory layer for all MCP agents and AI-native teams

- HN: [51036833](https://news.ycombinator.com/item?id=51036833)
- Source: [opennoe.com](https://opennoe.com/)
- Score: 1
- Comments: 2
- Posted: 2026-12-24T12:40:07Z

## Translation

Title: Show HN: OpenNöe – A memory layer for all MCP agents and AI-native teams
Article title: OpenNöe — Project memory that people and AI agents read together
Description: OpenNöe is a shared project memory for your AI apps. Keep standards, decisions, results and to-dos in one place, and ChatGPT, Claude, Claude Code, Codex and Cursor read the same records and pick up the work.
HN text: As a developer, I had a difficult time changing AI tools while continuing my project's context and records. So I decided to build a cloud service for continuous memory for my AI agents. OpenNöe lets AI record decisions, to-dos or results and reuse those records from other AI apps. And on my friend's advice, I made it an MCP server and decided to release it as a public service. You can use it right now at https://opennoe.com/?ref=hn and it is free! And it's also available for teams. I would like you to use it and give me feedback. Thank you!

Article text:
Skip to main content OpenNöe Menu How it works Connect Record kinds Your data English English
Project memory that people and AI agents read together
OpenNöe is an MCP server that keeps decisions, results, events, facts, to-dos and handoffs by kind. Built for individuals and small teams, it lets every app you use read and write the same records.
record_decision DB: PostgreSQL get_project_context mode=resume DB: PostgreSQL DB: PostgreSQL DB: SQLite get_project_context DB: PostgreSQL Example record_decision DB: PostgreSQL DB: PostgreSQL DB: SQLite Example FIG 1.2
Switch apps and you explain it all again
A changed decision gets written back as the old one. Why it was decided is lost too.
Records stay as cards with a kind, a new decision replaces the earlier one, and the next session picks up the thread with one resume call.
Every write carries a record kind; results and facts also carry an evidence level.
A changed decision is written as a new version; the earlier one stays, linked as replaced.
03 One resume call picks it up
A new session gets what it needs now in one call.
Connect apps that support MCP to the same memory
Connect OpenNöe from the app’s official directory, or add one address to its connectors, and log in; that app then reads and writes the records of the same projects.
If your AI app's official directory lists OpenNöe, search for it there and connect it; the connection guide says which apps list it. Apps without it connect with the address.
Add the address to your AI app’s connectors, sign in in the browser and approve what it may do.
Set it up once, and work carries on without being asked
After connecting, paste the instructions OpenNöe gives you into the app once. In a new conversation the AI finds the work in progress, picks it up and saves records without asking. To turn that off, just tell the AI.
Any AI app that can add an MCP server can connect.
Servers and CI that cannot open a browser use a connection key.
The tool depends on what is being kept. Because the kinds are fixed, you can later read only the decisions, or only the to-dos.
Your records download as files
A project’s records download as files with one record per line (.ndjson), its rules and context as Markdown files. The manifest that comes with them names the SHA-256 of every record file, so you can check that a file is unchanged.
Markdown files PROJECT.md · CONTEXT.md
Import from other tools In preparation
.ndjson PROJECT.md CONTEXT.md 9f2c 41ab c07e manifest AI training We don’t use your records to train AI. The AI apps you connect follow their own settings.
Storage Records are stored in a database in Seoul, South Korea. Where semantic search is on, a project’s record text also goes to an outside provider. The operator can technically access the database, but views record content only for support where you agreed to the viewing, for the minimum security investigation needed, or to meet a legal obligation.
Download and delete After you sign in and confirm your identity, you can download the records of projects you choose in your personal space as files. A deleted project stays in the trash for 30 days, then it is erased. To delete your account, email support from the address you signed up with.
Privacy policy: outside providers, backups, retention
MCP reference: tools and data handling
Connect a project memory your apps and your people share
When you sign up, you can use OpenNöe right away. When many people sign up at once, the operator reviews new accounts before approving them. OpenNöe is free for now.
A service for individuals and small teams. Invite people to a team space to share the same projects.
OpenNöe is a free pilot run by an individual. Uninterrupted service and full recovery of all data are not guaranteed. Download important records in advance and keep your own copies.
OpenNöe is a hosted service. We are preparing to publish the source code.

## Original Extract

OpenNöe is a shared project memory for your AI apps. Keep standards, decisions, results and to-dos in one place, and ChatGPT, Claude, Claude Code, Codex and Cursor read the same records and pick up the work.

As a developer, I had a difficult time changing AI tools while continuing my project's context and records. So I decided to build a cloud service for continuous memory for my AI agents. OpenNöe lets AI record decisions, to-dos or results and reuse those records from other AI apps. And on my friend's advice, I made it an MCP server and decided to release it as a public service. You can use it right now at https://opennoe.com/?ref=hn and it is free! And it's also available for teams. I would like you to use it and give me feedback. Thank you!

Skip to main content OpenNöe Menu How it works Connect Record kinds Your data English English
Project memory that people and AI agents read together
OpenNöe is an MCP server that keeps decisions, results, events, facts, to-dos and handoffs by kind. Built for individuals and small teams, it lets every app you use read and write the same records.
record_decision DB: PostgreSQL get_project_context mode=resume DB: PostgreSQL DB: PostgreSQL DB: SQLite get_project_context DB: PostgreSQL Example record_decision DB: PostgreSQL DB: PostgreSQL DB: SQLite Example FIG 1.2
Switch apps and you explain it all again
A changed decision gets written back as the old one. Why it was decided is lost too.
Records stay as cards with a kind, a new decision replaces the earlier one, and the next session picks up the thread with one resume call.
Every write carries a record kind; results and facts also carry an evidence level.
A changed decision is written as a new version; the earlier one stays, linked as replaced.
03 One resume call picks it up
A new session gets what it needs now in one call.
Connect apps that support MCP to the same memory
Connect OpenNöe from the app’s official directory, or add one address to its connectors, and log in; that app then reads and writes the records of the same projects.
If your AI app's official directory lists OpenNöe, search for it there and connect it; the connection guide says which apps list it. Apps without it connect with the address.
Add the address to your AI app’s connectors, sign in in the browser and approve what it may do.
Set it up once, and work carries on without being asked
After connecting, paste the instructions OpenNöe gives you into the app once. In a new conversation the AI finds the work in progress, picks it up and saves records without asking. To turn that off, just tell the AI.
Any AI app that can add an MCP server can connect.
Servers and CI that cannot open a browser use a connection key.
The tool depends on what is being kept. Because the kinds are fixed, you can later read only the decisions, or only the to-dos.
Your records download as files
A project’s records download as files with one record per line (.ndjson), its rules and context as Markdown files. The manifest that comes with them names the SHA-256 of every record file, so you can check that a file is unchanged.
Markdown files PROJECT.md · CONTEXT.md
Import from other tools In preparation
.ndjson PROJECT.md CONTEXT.md 9f2c 41ab c07e manifest AI training We don’t use your records to train AI. The AI apps you connect follow their own settings.
Storage Records are stored in a database in Seoul, South Korea. Where semantic search is on, a project’s record text also goes to an outside provider. The operator can technically access the database, but views record content only for support where you agreed to the viewing, for the minimum security investigation needed, or to meet a legal obligation.
Download and delete After you sign in and confirm your identity, you can download the records of projects you choose in your personal space as files. A deleted project stays in the trash for 30 days, then it is erased. To delete your account, email support from the address you signed up with.
Privacy policy: outside providers, backups, retention
MCP reference: tools and data handling
Connect a project memory your apps and your people share
When you sign up, you can use OpenNöe right away. When many people sign up at once, the operator reviews new accounts before approving them. OpenNöe is free for now.
A service for individuals and small teams. Invite people to a team space to share the same projects.
OpenNöe is a free pilot run by an individual. Uninterrupted service and full recovery of all data are not guaranteed. Download important records in advance and keep your own copies.
OpenNöe is a hosted service. We are preparing to publish the source code.
