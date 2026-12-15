---
source: "https://github.com/dropshelf/dropshelf"
hn_url: "https://news.ycombinator.com/item?id=50904331"
title: "Show HN: Dropshelf – Open-source alternative to Claude Artifacts, for any agents"
article_title: "GitHub - dropshelf/dropshelf: dropshelf - one shelf for your agents' artifacts · GitHub"
image: "https://repository-images.githubusercontent.com/1468126110/24c9ff6f-95ab-4a95-826c-2f27eb2d2b2a"
author: "arman08"
captured_at: "2026-12-15T13:11:43Z"
capture_tool: "hn-digest"
hn_id: 50904331
score: 3
comments: 1
posted_at: "2026-12-15T13:04:55Z"
tags:
  - hacker-news
---

# Show HN: Dropshelf – Open-source alternative to Claude Artifacts, for any agents

- HN: [50904331](https://news.ycombinator.com/item?id=50904331)
- Source: [github.com](https://github.com/dropshelf/dropshelf)
- Score: 3
- Comments: 1
- Posted: 2026-12-15T13:04:55Z

## Translation

Title: Show HN: Dropshelf – Open-source alternative to Claude Artifacts, for any agents
Article title: GitHub - dropshelf/dropshelf: dropshelf - one shelf for your agents' artifacts · GitHub
Description: dropshelf - one shelf for your agents' artifacts. Contribute to dropshelf/dropshelf development by creating an account on GitHub.

Article text:
GitHub - dropshelf/dropshelf: dropshelf - one shelf for your agents' artifacts · GitHub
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
dropshelf
dropshelf Public Notifications You must be signed in to change notification settings
Star 42 ( 42 ) You must be signed in to star a repository
dropshelf - one shelf for your agents' artifacts
Readme Apache-2.0 license Contributing
Security policy Activity Custom properties Stars
5 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
572 Commits 572 Commits Folders and files
.github .github api api charts charts cmd cmd contributing contributing demos demos deploy deploy docs docs internal internal scripts scripts skills/ dropshelf skills/ dropshelf test test web web .dockerignore .dockerignore .gitignore .gitignore .gitleaks.toml .gitleaks.toml .golangci.yml .golangci.yml AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE Makefile Makefile README.md README.md SECURITY.md SECURITY.md go.mod go.mod go.sum go.sum server.json server.json View all files Repository files navigation
One shelf for your agents' artifacts. Your data, your infrastructure, any agent, any model.
Website ·
Docs ·
llms.txt ·
Releases
Your agents make dashboards, reports and prototypes all day. dropshelf is where that work lives, on
your terms: your infrastructure, your login, your data. Any agent and any model can publish to it, so
the work stays yours when the tools change.
Bring your own agent
Claude Code Codex Cursor OpenCode any MCP client
No vendor lock-in. Open source, and open to any agent and any model. Switch tools tomorrow
and your drops stay where they are.
Your data stays yours. It runs on your servers, with your database and your bucket. Nothing
leaves the company.
Your company's data, live. A drop can query Postgres or Snowflake, or call the tools of your
MCP servers, through connectors an admin sets up. The credentials never leave the server.
Behind your login. Colleagues sign in with their company account. You choose who can open
each drop.
Feedback your agent can act on. A colleague pins a comment on the exact spot. Your agent
reads it and publishes the fix.
More than static pages. A drop knows who is visiting, saves data that syncs live and takes
uploads. You write no backend.
dropshelf works with the agents you already use and the infrastructure you already run:
Publish from anywhere. Drop a folder on the dashboard, or publish from the CLI, MCP or the
REST API.
Every publish is a version. Upload a draft, preview it at its own address, publish it, and go
back to an earlier version when you need to.
Comments on the exact spot. Pin a comment to a part of the page and mark it as a change
request. Resolve it when a new version fixes it.
Sharing you control. Open a drop to every member, or only to the people you add as viewers or
editors.
Live data, no backend. dropshelf.js gives a page its visitor's name, shared data that syncs
live, and file uploads.
Company data. A drop can query Postgres or Snowflake, or call the tools of an MCP server,
through connectors an admin sets up. The credentials stay on the server.
Nothing gets lost. Like and bookmark drops, and get a notification when someone comments or
asks for a change.
A full CLI. push , publish and pull with change detection, plus comments, sharing and
data from the terminal. Signed releases for macOS, Linux and Windows.
For admins. Members, every drop, limits, retention presets and connectors in one panel.
You need Docker and make . Two commands bring up a whole instance on your laptop, with sign-in and
every demo drop:
git clone https://github.com/dropshelf/dropshelf && cd dropshelf
make compose-dex
The first run builds the image and installs the demo drops.
Sign in. Go to http://drop.localhost:8080 and sign in as admin@example.com with the
password 123 .
Explore the demos. Open the demo gallery
to try 12 drops from Bayview, a fictional streaming company. Vote in a live Q&A, trace a TV
pairing request or play a team quiz. Select Build your own to download a starter or copy a
prompt for your agent.
Publish a drop. Drag the folder test/fixtures/site onto the dashboard and select
Publish . A few seconds later it is live at its own address.
Hand it to your agent. Select Connect in the dashboard for the commands, then ask your
agent to publish something. Connect your agent shows how.
To read more, continue with the Quickstart .
Self-host covers the identity provider, the bucket, a
single-host setup without Kubernetes, upgrades and backups. Every configuration key and chart value
is in the reference .
Paste one line into Claude Code, Codex or any agent with a terminal:
Set me up on dropshelf: curl https://drop.example.com/start.md and follow it.
Your agent installs the dropshelf CLI and signs you in. You approve in your browser, so no token
passes through the chat. Connect in the dashboard shows the line with your instance's address.
"Build a dashboard of last week's deploys and put it on dropshelf for 30 days."
"Fix the comments on deploys."
Any MCP client can connect to the instance's server at /mcp instead. For Claude Code:
claude mcp add --transport http -s user dropshelf https://drop.example.com/mcp
claude mcp login dropshelf
Documentation
Everything is at dropshelf.ai/docs . The pages are written in this
repository, under docs/ , so a change and the page that describes it land together.
Issues and pull requests are welcome. For anything larger than a small fix, open an issue first.
CONTRIBUTING.md explains the toolchain, the Make targets and how to run the
tests.
If dropshelf is useful to you, a star helps other teams find it.
Paste the output of dropshelf-server doctor , or dropshelf doctor for a CLI or agent problem,
into the issue. Make a support bundle only when a maintainer asks for one, and never attach it to a
public issue. Report a problem
explains both.
dropshelf - one shelf for your agents' artifacts
Readme Apache-2.0 license Contributing
Security policy Activity Custom properties Stars
5 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

dropshelf - one shelf for your agents' artifacts. Contribute to dropshelf/dropshelf development by creating an account on GitHub.

GitHub - dropshelf/dropshelf: dropshelf - one shelf for your agents' artifacts · GitHub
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
dropshelf
dropshelf Public Notifications You must be signed in to change notification settings
Star 42 ( 42 ) You must be signed in to star a repository
dropshelf - one shelf for your agents' artifacts
Readme Apache-2.0 license Contributing
Security policy Activity Custom properties Stars
5 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
572 Commits 572 Commits Folders and files
.github .github api api charts charts cmd cmd contributing contributing demos demos deploy deploy docs docs internal internal scripts scripts skills/ dropshelf skills/ dropshelf test test web web .dockerignore .dockerignore .gitignore .gitignore .gitleaks.toml .gitleaks.toml .golangci.yml .golangci.yml AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE Makefile Makefile README.md README.md SECURITY.md SECURITY.md go.mod go.mod go.sum go.sum server.json server.json View all files Repository files navigation
One shelf for your agents' artifacts. Your data, your infrastructure, any agent, any model.
Website ·
Docs ·
llms.txt ·
Releases
Your agents make dashboards, reports and prototypes all day. dropshelf is where that work lives, on
your terms: your infrastructure, your login, your data. Any agent and any model can publish to it, so
the work stays yours when the tools change.
Bring your own agent
Claude Code Codex Cursor OpenCode any MCP client
No vendor lock-in. Open source, and open to any agent and any model. Switch tools tomorrow
and your drops stay where they are.
Your data stays yours. It runs on your servers, with your database and your bucket. Nothing
leaves the company.
Your company's data, live. A drop can query Postgres or Snowflake, or call the tools of your
MCP servers, through connectors an admin sets up. The credentials never leave the server.
Behind your login. Colleagues sign in with their company account. You choose who can open
each drop.
Feedback your agent can act on. A colleague pins a comment on the exact spot. Your agent
reads it and publishes the fix.
More than static pages. A drop knows who is visiting, saves data that syncs live and takes
uploads. You write no backend.
dropshelf works with the agents you already use and the infrastructure you already run:
Publish from anywhere. Drop a folder on the dashboard, or publish from the CLI, MCP or the
REST API.
Every publish is a version. Upload a draft, preview it at its own address, publish it, and go
back to an earlier version when you need to.
Comments on the exact spot. Pin a comment to a part of the page and mark it as a change
request. Resolve it when a new version fixes it.
Sharing you control. Open a drop to every member, or only to the people you add as viewers or
editors.
Live data, no backend. dropshelf.js gives a page its visitor's name, shared data that syncs
live, and file uploads.
Company data. A drop can query Postgres or Snowflake, or call the tools of an MCP server,
through connectors an admin sets up. The credentials stay on the server.
Nothing gets lost. Like and bookmark drops, and get a notification when someone comments or
asks for a change.
A full CLI. push , publish and pull with change detection, plus comments, sharing and
data from the terminal. Signed releases for macOS, Linux and Windows.
For admins. Members, every drop, limits, retention presets and connectors in one panel.
You need Docker and make . Two commands bring up a whole instance on your laptop, with sign-in and
every demo drop:
git clone https://github.com/dropshelf/dropshelf && cd dropshelf
make compose-dex
The first run builds the image and installs the demo drops.
Sign in. Go to http://drop.localhost:8080 and sign in as admin@example.com with the
password 123 .
Explore the demos. Open the demo gallery
to try 12 drops from Bayview, a fictional streaming company. Vote in a live Q&A, trace a TV
pairing request or play a team quiz. Select Build your own to download a starter or copy a
prompt for your agent.
Publish a drop. Drag the folder test/fixtures/site onto the dashboard and select
Publish . A few seconds later it is live at its own address.
Hand it to your agent. Select Connect in the dashboard for the commands, then ask your
agent to publish something. Connect your agent shows how.
To read more, continue with the Quickstart .
Self-host covers the identity provider, the bucket, a
single-host setup without Kubernetes, upgrades and backups. Every configuration key and chart value
is in the reference .
Paste one line into Claude Code, Codex or any agent with a terminal:
Set me up on dropshelf: curl https://drop.example.com/start.md and follow it.
Your agent installs the dropshelf CLI and signs you in. You approve in your browser, so no token
passes through the chat. Connect in the dashboard shows the line with your instance's address.
"Build a dashboard of last week's deploys and put it on dropshelf for 30 days."
"Fix the comments on deploys."
Any MCP client can connect to the instance's server at /mcp instead. For Claude Code:
claude mcp add --transport http -s user dropshelf https://drop.example.com/mcp
claude mcp login dropshelf
Documentation
Everything is at dropshelf.ai/docs . The pages are written in this
repository, under docs/ , so a change and the page that describes it land together.
Issues and pull requests are welcome. For anything larger than a small fix, open an issue first.
CONTRIBUTING.md explains the toolchain, the Make targets and how to run the
tests.
If dropshelf is useful to you, a star helps other teams find it.
Paste the output of dropshelf-server doctor , or dropshelf doctor for a CLI or agent problem,
into the issue. Make a support bundle only when a maintainer asks for one, and never attach it to a
public issue. Report a problem
explains both.
dropshelf - one shelf for your agents' artifacts
Readme Apache-2.0 license Contributing
Security policy Activity Custom properties Stars
5 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
