---
source: "https://github.com/cline/cline"
hn_url: "https://news.ycombinator.com/item?id=51000902"
title: "Cline: Open-source AI coding agent for VS Code"
article_title: "GitHub - cline/cline: Autonomous coding agent as an SDK, IDE extension, or CLI assistant. · GitHub"
image: "https://opengraph.githubassets.com/7458d6cb139b77b27678f394fd7ea1e01d41585450ea6d0b540a5818d344705f/cline/cline"
author: "elainaeeetinj"
captured_at: "2026-12-22T03:03:11Z"
capture_tool: "hn-digest"
hn_id: 51000902
score: 2
comments: 0
posted_at: "2026-12-22T02:25:42Z"
tags:
  - hacker-news
---

# Cline: Open-source AI coding agent for VS Code

- HN: [51000902](https://news.ycombinator.com/item?id=51000902)
- Source: [github.com](https://github.com/cline/cline)
- Score: 2
- Comments: 0
- Posted: 2026-12-22T02:25:42Z

## Translation

Title: Cline: Open-source AI coding agent for VS Code
Article title: GitHub - cline/cline: Autonomous coding agent as an SDK, IDE extension, or CLI assistant. · GitHub
Description: Autonomous coding agent as an SDK, IDE extension, or CLI assistant. - cline/cline

Article text:
GitHub - cline/cline: Autonomous coding agent as an SDK, IDE extension, or CLI assistant. · GitHub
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
cline
cline Public Notifications You must be signed in to change notification settings
Star 72.3k ( 72.3k ) You must be signed in to star a repository
Autonomous coding agent as an SDK, IDE extension, or CLI assistant.
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
8.2k forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
7,819 Commits 7,819 Commits Folders and files
.agents/ skills .agents/ skills .claude .claude .cline/ skills .cline/ skills .clinerules .clinerules .codex/ environments .codex/ environments .github .github .greptile .greptile .husky .husky .kanban .kanban .vscode .vscode apps apps assets assets docs docs evals evals patches patches scripts/ third-party-notices scripts/ third-party-notices sdk sdk .gitattributes .gitattributes .gitignore .gitignore .gitleaks.toml .gitleaks.toml .gitmodules .gitmodules .nvmrc .nvmrc .tool-versions .tool-versions .worktreeinclude .worktreeinclude AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md biome.json biome.json bun.lock bun.lock package.json package.json vitest.config.ts vitest.config.ts View all files Repository files navigation
The open source coding agent in your IDE, terminal, & desktop!
Run Cline in your terminal.
Interactive chat or fully headless
for CI/CD and scripting.
Cline as a native app for macOS and Windows.
Run agent sessions in any folder, schedule
routines, and manage models, plugins, and MCP servers.
Download for macOS and Windows
AI coding assistant in your editor.
Create files, run commands, browse the web,
and use tools with human-in-the-loop approval.
The same Cline experience in IntelliJ IDEA,
PyCharm, WebStorm, GoLand, and the rest of
the JetBrains family.
Install from JetBrains Marketplace
Build your own AI agents and integrations powered by the same engine that runs the CLI, desktop app, VS Code extension, and JetBrains plugin. Custom tools, multi-agent teams, connectors, scheduled automations, and more.
npm install @cline/sdk
Documentation
Product
Description
Location
CHANGELOG
SDK
Node.js programmatic agent API and extension exports.
sdk/
CHANGELOG.md
CLI
Terminal UI, headless mode, shell commands, and CLI-specific flows.
apps/cli/
CHANGELOG.md
VS Code Extension
The Marketplace extension and extension host integration.
apps/vscode/
CHANGELOG.md
Desktop App
Native macOS and Windows app (Tauri shell, Bun sidecar, Next.js UI).
apps/examples/desktop-app/
CHANGELOG.md
JetBrains Plugin
JetBrains-hosted client that talks to the shared agent core.
Currently we are not open-sourcing JetBrains plugins
-
Docs site
Public documentation pages.
docs/
-
Edits Code Across Your Project
Cline reads your project structure, understands the relationships between files, and makes coordinated changes across your codebase. It monitors linter and compiler errors as it works, fixing issues like missing imports, type mismatches, and syntax errors before you even see them. In VS Code and JetBrains, every edit shows up as a diff you can review, modify, or revert. All changes are tracked with checkpoints, so you can easily undo the agent's work.
Cline executes commands directly in your terminal and watches the output in real time. Install packages, run build scripts, execute tests, deploy applications, manage databases. For long-running processes like dev servers, Cline continues working in the background and reacts to new output as it appears, catching compile errors, test failures, and server crashes as they happen.
Toggle between Plan mode and Act mode. In Plan mode, Cline explores your codebase, asks clarifying questions, and lays out a strategy. Once you're aligned, switch to Act mode and Cline executes the plan. Every file edit and terminal command requires your approval, so you stay in control of what actually changes. Or toggle auto-approve and let Cline run autonomously.
Define project-specific rules in .clinerules files that guide how Cline works in your codebase: coding standards, architecture conventions, deployment procedures, testing requirements. Rules are picked up automatically by the CLI, VS Code extension, and JetBrains plugin. Use skills to let the model load specific rules when needed.
Cline is not locked to a single AI provider. Use whichever model fits your workflow:
Extend With Plugins or MCP Servers
Extend Cline's capabilities with plugins. Using the SDK, register tools and lifecycle hooks programmatically through the plugin system for logging, auditing, policy enforcement, or adding domain-specific capabilities. Simple plugin example below.
import { Agent , createTool } from "@cline/sdk"
const deployTool = createTool ( {
name : "deploy" ,
description : "Deploy the current branch to staging." ,
inputSchema : { type : "object" , properties : { env : { type : "string" } } , required : [ "env" ] } ,
execute : async ( input ) => {
// your deployment logic
} ,
} )
const agent = new Agent ( { tools : [ deployTool ] , /* ... */ } )
...or use MCPs to connect to databases, query APIs, manage cloud infrastructure, and interact with external systems. Use community-built servers or ask Cline to create custom tools on the fly. In the CLI, manage servers with cline mcp .
Coordinate multiple agents working together on complex tasks. A coordinator agent breaks the work into subtasks and delegates to specialist agents, each with their own tools and context. Team state persists across sessions so you can pick up where you left off.
cline --team-name auth-sprint " Plan and implement user authentication with tests "
Scheduled Agents
Run agents on cron schedules for recurring automations. Daily PR summaries, weekly dependency checks, codebase health reports. Schedules persist across restarts and run independently of any terminal session.
cline schedule create " PR summary " \
--cron " 0 9 * * MON-FRI " \
--prompt " List all open PRs and their review status " \
--workspace /path/to/repo
Connect to Slack, Telegram, Discord, and More
Chat with your agent from any messaging platform: Telegram, Slack, Discord, Google Chat, WhatsApp, and Linear. Each conversation thread maps to an agent session with full context. Set up access control to restrict who can interact with your agent.
# Connect to Telegram
cline connect telegram -k $BOT_TOKEN
# Connect to Slack through webhook
cline connect slack --bot-token $SLACK_TOKEN --signing-secret $SECRET --base-url $URL
# Connect to Slack using socket mode
cline connect slack --bot-token $SLACK_TOKEN --app-token $SLACK_APP_TOKEN
Headless CLI for CI/CD
Run Cline with zero interaction for scripting and automation. Pipe input, get JSON output, chain commands, integrate into CI/CD pipelines.
cline " Run tests and fix any failures "
git diff origin/main | cline " Review these changes for issues "
cline --json " List all TODO comments " | jq -r ' select(.type == "agent_event" and .event.text) | .event.text '
Contributing
Start with the Contributing Guide . Join our Discord and head to the #contributors channel to connect with other contributors. Check our careers page for full-time roles.
Apache 2.0 © 2026 Cline Bot Inc.
Autonomous coding agent as an SDK, IDE extension, or CLI assistant.
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
8.2k forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Autonomous coding agent as an SDK, IDE extension, or CLI assistant. - cline/cline

GitHub - cline/cline: Autonomous coding agent as an SDK, IDE extension, or CLI assistant. · GitHub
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
cline
cline Public Notifications You must be signed in to change notification settings
Star 72.3k ( 72.3k ) You must be signed in to star a repository
Autonomous coding agent as an SDK, IDE extension, or CLI assistant.
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
8.2k forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
7,819 Commits 7,819 Commits Folders and files
.agents/ skills .agents/ skills .claude .claude .cline/ skills .cline/ skills .clinerules .clinerules .codex/ environments .codex/ environments .github .github .greptile .greptile .husky .husky .kanban .kanban .vscode .vscode apps apps assets assets docs docs evals evals patches patches scripts/ third-party-notices scripts/ third-party-notices sdk sdk .gitattributes .gitattributes .gitignore .gitignore .gitleaks.toml .gitleaks.toml .gitmodules .gitmodules .nvmrc .nvmrc .tool-versions .tool-versions .worktreeinclude .worktreeinclude AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md biome.json biome.json bun.lock bun.lock package.json package.json vitest.config.ts vitest.config.ts View all files Repository files navigation
The open source coding agent in your IDE, terminal, & desktop!
Run Cline in your terminal.
Interactive chat or fully headless
for CI/CD and scripting.
Cline as a native app for macOS and Windows.
Run agent sessions in any folder, schedule
routines, and manage models, plugins, and MCP servers.
Download for macOS and Windows
AI coding assistant in your editor.
Create files, run commands, browse the web,
and use tools with human-in-the-loop approval.
The same Cline experience in IntelliJ IDEA,
PyCharm, WebStorm, GoLand, and the rest of
the JetBrains family.
Install from JetBrains Marketplace
Build your own AI agents and integrations powered by the same engine that runs the CLI, desktop app, VS Code extension, and JetBrains plugin. Custom tools, multi-agent teams, connectors, scheduled automations, and more.
npm install @cline/sdk
Documentation
Product
Description
Location
CHANGELOG
SDK
Node.js programmatic agent API and extension exports.
sdk/
CHANGELOG.md
CLI
Terminal UI, headless mode, shell commands, and CLI-specific flows.
apps/cli/
CHANGELOG.md
VS Code Extension
The Marketplace extension and extension host integration.
apps/vscode/
CHANGELOG.md
Desktop App
Native macOS and Windows app (Tauri shell, Bun sidecar, Next.js UI).
apps/examples/desktop-app/
CHANGELOG.md
JetBrains Plugin
JetBrains-hosted client that talks to the shared agent core.
Currently we are not open-sourcing JetBrains plugins
-
Docs site
Public documentation pages.
docs/
-
Edits Code Across Your Project
Cline reads your project structure, understands the relationships between files, and makes coordinated changes across your codebase. It monitors linter and compiler errors as it works, fixing issues like missing imports, type mismatches, and syntax errors before you even see them. In VS Code and JetBrains, every edit shows up as a diff you can review, modify, or revert. All changes are tracked with checkpoints, so you can easily undo the agent's work.
Cline executes commands directly in your terminal and watches the output in real time. Install packages, run build scripts, execute tests, deploy applications, manage databases. For long-running processes like dev servers, Cline continues working in the background and reacts to new output as it appears, catching compile errors, test failures, and server crashes as they happen.
Toggle between Plan mode and Act mode. In Plan mode, Cline explores your codebase, asks clarifying questions, and lays out a strategy. Once you're aligned, switch to Act mode and Cline executes the plan. Every file edit and terminal command requires your approval, so you stay in control of what actually changes. Or toggle auto-approve and let Cline run autonomously.
Define project-specific rules in .clinerules files that guide how Cline works in your codebase: coding standards, architecture conventions, deployment procedures, testing requirements. Rules are picked up automatically by the CLI, VS Code extension, and JetBrains plugin. Use skills to let the model load specific rules when needed.
Cline is not locked to a single AI provider. Use whichever model fits your workflow:
Extend With Plugins or MCP Servers
Extend Cline's capabilities with plugins. Using the SDK, register tools and lifecycle hooks programmatically through the plugin system for logging, auditing, policy enforcement, or adding domain-specific capabilities. Simple plugin example below.
import { Agent , createTool } from "@cline/sdk"
const deployTool = createTool ( {
name : "deploy" ,
description : "Deploy the current branch to staging." ,
inputSchema : { type : "object" , properties : { env : { type : "string" } } , required : [ "env" ] } ,
execute : async ( input ) => {
// your deployment logic
} ,
} )
const agent = new Agent ( { tools : [ deployTool ] , /* ... */ } )
...or use MCPs to connect to databases, query APIs, manage cloud infrastructure, and interact with external systems. Use community-built servers or ask Cline to create custom tools on the fly. In the CLI, manage servers with cline mcp .
Coordinate multiple agents working together on complex tasks. A coordinator agent breaks the work into subtasks and delegates to specialist agents, each with their own tools and context. Team state persists across sessions so you can pick up where you left off.
cline --team-name auth-sprint " Plan and implement user authentication with tests "
Scheduled Agents
Run agents on cron schedules for recurring automations. Daily PR summaries, weekly dependency checks, codebase health reports. Schedules persist across restarts and run independently of any terminal session.
cline schedule create " PR summary " \
--cron " 0 9 * * MON-FRI " \
--prompt " List all open PRs and their review status " \
--workspace /path/to/repo
Connect to Slack, Telegram, Discord, and More
Chat with your agent from any messaging platform: Telegram, Slack, Discord, Google Chat, WhatsApp, and Linear. Each conversation thread maps to an agent session with full context. Set up access control to restrict who can interact with your agent.
# Connect to Telegram
cline connect telegram -k $BOT_TOKEN
# Connect to Slack through webhook
cline connect slack --bot-token $SLACK_TOKEN --signing-secret $SECRET --base-url $URL
# Connect to Slack using socket mode
cline connect slack --bot-token $SLACK_TOKEN --app-token $SLACK_APP_TOKEN
Headless CLI for CI/CD
Run Cline with zero interaction for scripting and automation. Pipe input, get JSON output, chain commands, integrate into CI/CD pipelines.
cline " Run tests and fix any failures "
git diff origin/main | cline " Review these changes for issues "
cline --json " List all TODO comments " | jq -r ' select(.type == "agent_event" and .event.text) | .event.text '
Contributing
Start with the Contributing Guide . Join our Discord and head to the #contributors channel to connect with other contributors. Check our careers page for full-time roles.
Apache 2.0 © 2026 Cline Bot Inc.
Autonomous coding agent as an SDK, IDE extension, or CLI assistant.
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
8.2k forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
