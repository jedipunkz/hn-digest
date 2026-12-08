---
source: "https://github.com/dominikbraun/openlune"
hn_url: "https://news.ycombinator.com/item?id=50808996"
title: "Show HN: AI Development Environments as Code"
article_title: "GitHub - dominikbraun/openlune: AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients. · GitHub"
image: "https://repository-images.githubusercontent.com/1431972756/47b67624-1ca9-4518-b0a7-f9fe8f3b579f"
author: "EspressoGPT"
captured_at: "2026-12-08T15:23:42Z"
capture_tool: "hn-digest"
hn_id: 50808996
score: 1
comments: 0
posted_at: "2026-12-08T14:43:31Z"
tags:
  - hacker-news
---

# Show HN: AI Development Environments as Code

- HN: [50808996](https://news.ycombinator.com/item?id=50808996)
- Source: [github.com](https://github.com/dominikbraun/openlune)
- Score: 1
- Comments: 0
- Posted: 2026-12-08T14:43:31Z

## Translation

Title: Show HN: AI Development Environments as Code
Article title: GitHub - dominikbraun/openlune: AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients. · GitHub
Description: AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients. - dominikbraun/openlune

Article text:
GitHub - dominikbraun/openlune: AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients. · GitHub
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
dominikbraun
openlune Public Notifications You must be signed in to change notification settings
Star 71 ( 71 ) You must be signed in to star a repository
AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients.
Readme Apache-2.0 license Activity Stars
4 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
122 Commits 122 Commits Folders and files
.github/ workflows .github/ workflows assets assets cmd/ openlune cmd/ openlune internal internal openlune openlune website website .gitignore .gitignore LICENSE LICENSE PROJECT_BRIEF.md PROJECT_BRIEF.md QUALIFICATION.md QUALIFICATION.md README.md README.md go.mod go.mod go.sum go.sum View all files Repository files navigation
AI development environments as code.
Declare your instructions, agents, skills, and MCP servers in one manifest. OpenLune sets them up in the AI client of your choice. It replaces duplicated definitions for each client, custom setup scripts, and manual onboarding steps.
Shared manifest: One declarative file defines your AI setup, and developers apply it to their preferred client.
MCP provisioning: OpenLune installs MCP servers and their runtimes, and configures your client to use them.
Secrets management: Credentials stay in your OS credential store, never in the manifest or generated config.
Portable agents: Declare capabilities once, with client-specific models and reasoning effort where needed.
Reviewable changes: See what will be installed and configured. None of it happens without your approval.
Define your setup in openlune/manifest.yaml inside your project.
version : " 0.1 "
instructions :
project :
source : instructions.md
agents :
reviewer :
description : Review changes for correctness and maintainability.
instructions : agents/reviewer.md
capabilities : [files.read, files.find, files.search]
skills :
release-notes :
source : skills/release-notes
mcp :
codegraph :
transport : stdio
command : codegraph
args : [serve, --mcp]
install :
tools :
- tool : node
version : " 24.22.3 "
- tool : npm:@colbymchenry/codegraph
version : " 1.6.0 "
initialize :
command : codegraph
args : [init, --yes]
Choose your AI client and preview the development environment:
openlune plan --client copilot
Review the plan, then apply it.
openlune apply
Once you confirm, OpenLune will
generate vendor-specific instructions like CLAUDE.md or copilot-instructions.md ,
create agent definitions with vendor-specific tool permissions,
download and install the MCP servers and their runtimes,
and configure your AI client to use these MCP servers.
curl -fsSL https://openlune.io/install.sh | bash
On Windows , run:
irm https: // openlune.io / install.ps1 | iex
Alternatively, download a binary from GitHub and install it yourself.
Find the full OpenLune documentation at openlune.io/docs .
AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients.
Readme Apache-2.0 license Activity Stars
4 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients. - dominikbraun/openlune

GitHub - dominikbraun/openlune: AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients. · GitHub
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
dominikbraun
openlune Public Notifications You must be signed in to change notification settings
Star 71 ( 71 ) You must be signed in to star a repository
AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients.
Readme Apache-2.0 license Activity Stars
4 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
122 Commits 122 Commits Folders and files
.github/ workflows .github/ workflows assets assets cmd/ openlune cmd/ openlune internal internal openlune openlune website website .gitignore .gitignore LICENSE LICENSE PROJECT_BRIEF.md PROJECT_BRIEF.md QUALIFICATION.md QUALIFICATION.md README.md README.md go.mod go.mod go.sum go.sum View all files Repository files navigation
AI development environments as code.
Declare your instructions, agents, skills, and MCP servers in one manifest. OpenLune sets them up in the AI client of your choice. It replaces duplicated definitions for each client, custom setup scripts, and manual onboarding steps.
Shared manifest: One declarative file defines your AI setup, and developers apply it to their preferred client.
MCP provisioning: OpenLune installs MCP servers and their runtimes, and configures your client to use them.
Secrets management: Credentials stay in your OS credential store, never in the manifest or generated config.
Portable agents: Declare capabilities once, with client-specific models and reasoning effort where needed.
Reviewable changes: See what will be installed and configured. None of it happens without your approval.
Define your setup in openlune/manifest.yaml inside your project.
version : " 0.1 "
instructions :
project :
source : instructions.md
agents :
reviewer :
description : Review changes for correctness and maintainability.
instructions : agents/reviewer.md
capabilities : [files.read, files.find, files.search]
skills :
release-notes :
source : skills/release-notes
mcp :
codegraph :
transport : stdio
command : codegraph
args : [serve, --mcp]
install :
tools :
- tool : node
version : " 24.22.3 "
- tool : npm:@colbymchenry/codegraph
version : " 1.6.0 "
initialize :
command : codegraph
args : [init, --yes]
Choose your AI client and preview the development environment:
openlune plan --client copilot
Review the plan, then apply it.
openlune apply
Once you confirm, OpenLune will
generate vendor-specific instructions like CLAUDE.md or copilot-instructions.md ,
create agent definitions with vendor-specific tool permissions,
download and install the MCP servers and their runtimes,
and configure your AI client to use these MCP servers.
curl -fsSL https://openlune.io/install.sh | bash
On Windows , run:
irm https: // openlune.io / install.ps1 | iex
Alternatively, download a binary from GitHub and install it yourself.
Find the full OpenLune documentation at openlune.io/docs .
AI development environments as code. Declare instructions, agents, skills, and MCP servers once and provision them across your AI clients.
Readme Apache-2.0 license Activity Stars
4 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
