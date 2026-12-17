---
source: "https://github.com/Kram-Org/relay"
hn_url: "https://news.ycombinator.com/item?id=50930618"
title: "Show HN: Kram Relay – open-source AI agent harness in the browser tab"
article_title: "GitHub - Kram-Org/relay: A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes. · GitHub"
image: "https://opengraph.githubassets.com/b68b810abc0aa73585ee5d4cd26ad8f979d5dea799e383e30c5d0aaf79fd4c47/Kram-Org/relay"
author: "diouus"
captured_at: "2026-12-17T04:51:38Z"
capture_tool: "hn-digest"
hn_id: 50930618
score: 1
comments: 1
posted_at: "2026-12-17T04:14:56Z"
tags:
  - hacker-news
---

# Show HN: Kram Relay – open-source AI agent harness in the browser tab

- HN: [50930618](https://news.ycombinator.com/item?id=50930618)
- Source: [github.com](https://github.com/Kram-Org/relay)
- Score: 1
- Comments: 1
- Posted: 2026-12-17T04:14:56Z

## Translation

Title: Show HN: Kram Relay – open-source AI agent harness in the browser tab
Article title: GitHub - Kram-Org/relay: A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes. · GitHub
Description: A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes. - Kram-Org/relay

Article text:
GitHub - Kram-Org/relay: A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes. · GitHub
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
Kram-Org
relay Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes.
Readme Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
7 Commits 7 Commits Folders and files
.github/ workflows .github/ workflows docs docs e2e e2e public public scripts scripts server server src src tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md README.md README.md Start Relay.cmd Start Relay.cmd browser-types.ts browser-types.ts chat-transfer.ts chat-transfer.ts computer-types.ts computer-types.ts extensions-types.ts extensions-types.ts handoff.ts handoff.ts index.html index.html package-lock.json package-lock.json package.json package.json playwright.config.ts playwright.config.ts settings.example settings.example shared.ts shared.ts team-types.ts team-types.ts tsconfig.json tsconfig.json vite.config.ts vite.config.ts voice-types.ts voice-types.ts web-search.ts web-search.ts View all files Repository files navigation
Kram Relay is a local harness for working with AI agents in your browser.
Open a project, give an agent a task and follow its progress. Review proposed edits and commands before they run. You can switch models mid-chat or continue a conversation from ChatGPT, Claude, Claude Code or Codex.
Get started · Move chats · Models · Bots & plugins · Workspace commands · CLI · Release notes
Keep the conversation. Preview a batch, skip duplicates and continue each imported chat separately. Export one conversation or the whole project as portable JSON. Only visible dialogue transfers; old actions never run on import.
Switch models mid-chat. Give each provider connection a name and ID, fetch its models or enter them manually. Follow the reply as it streams and see which tool is running.
Answer the agent. Choose one option, select several or type your own answer. Ask for a live appearance preview or a reusable skill and decide what to save.
Give each bot a job. Start with a reviewer, a tester and a writer. Lead coordinates them. You decide which bots can request browser or computer actions.
Inspect the work. Compare diffs, approve edits, run tests, undo a file change or create a Git worktree. Save project skills, notes and schedules. Extend prompts and preferences with plugins , or connect MCP tools .
Use the optional tools. Search the web , install local speech or try supervised Windows controls . Desktop snapshots stay local. Review each proposed action before it reaches Windows.
Use Node.js 24.12 or newer with npm. Install Git for diffs, commits, worktrees and the test suite. The first installation needs network access to npm unless its cache already has all dependencies.
Windows — Extract the entire source ZIP into a writable local folder and double-click Start Relay.cmd . The launcher installs missing dependencies, builds the app if needed and opens your browser. A second launch reopens the same running instance when its port and history match.
From a terminal — In the folder containing package.json , run these commands. In PowerShell, use npm.cmd if script execution is restricted.
npm ci --include=dev
npm run build
npm start
Open http://127.0.0.1:4317 . Keep the server window open. Press Ctrl+C there to stop Relay. Closing a browser tab leaves the server, jobs and schedules running.
Relay is a single-user application for a trusted computer. Its Node server reads local projects and can execute commands as your OS user. Keep it on loopback. There is no account login, user isolation or OS sandbox. Do not expose the port through a tunnel, network proxy or public host. Static hosting alone cannot run the workspace services.
Click the project name at the top and choose Open project . Enter the full path of a trusted folder, preferably its Git root. By default Relay opens its own source folder. Check the project name before editing.
Choose Explore project and press Enter , or send /overview . This works immediately without a key. Try /search TODO and /changes next. Explicit workspace commands run locally even when you have selected a model.
Choose a provider below the prompt. Use Settings or Connect model for a new connection. Provider support for tools and images varies.
Local Chat uses Qwen2.5 Coder 0.5B. It is text-only, handles one request at a time and cannot call agent tools. Small models can produce plausible but wrong examples. Check generated code before using it. A fresh install without the optional package starts with Workspace tools. Relay never downloads a model during the normal build or silently falls back to a paid service.
Ask can read project files and answer questions. Plan can investigate and draw up a checklist. Both prevent commands and file writes by the agent. Chat disables model tools and uses conversation context and material you share. Shell gives the model only a command tool. With Workspace tools, Shell takes your command directly for review.
Agent can search, read, create and edit files, run tests and delegate read-only research. Try “Find where this setting is validated, add a regression test, fix the validation and run the focused tests.” Keep Review edits on to inspect each file proposal. Auto-edit files skips regular file review. Model requests for commands, project memory changes, recall of past sessions, skill creation and MCP calls still need approval.
Files opens a UTF-8 editor with search and manual save. With a model selected, highlight a range in a saved file and press Ctrl+I . Describe the change and choose Suggest edit . Relay sends just the selection and instruction as project content for this request, then shows a diff in a new session . The original file must still match when you apply it.
Save to file on a generated code block proposes a whole-file replacement at the path you enter. Check the diff before applying. This and selection edits always require your decision. Expand a completed file action for Undo edit or Redo edit . Undo needs the original session and matching disk contents. It cannot reverse terminal commands, manual saves, commits or external actions.
Changes shows staged and unstaged patches at a Git root. Add a line comment to your prompt, then send it when ready. Commit selected commits the current working copies of the selected files, including unstaged changes. It does not push. Relay's Git operations disable Git hooks. Use your usual Git client where hooks are required. New worktree creates a sibling checkout from HEAD on a new branch. Uncommitted changes remain in the original.
Terminal runs commands you enter immediately in fresh, noninteractive shells. Directory changes and shell variables do not persist between commands. Background jobs retain output while the server runs. Use the stop control in Terminal for an already started background job. Stopping a model reply does not undo work already performed.
The field starts at 60 CSS pixels and grows with your message. The left + adds files. The right arrow turns orange when the draft can be sent. Click or tab into the field for the orange focus outline . The narrow layout moves the sidebar behind the menu.
Use Command in place of Ctrl on macOS. You can drop, paste or pick files of any type, up to eight totaling 8 MiB. Relay keeps the originals locally. The composer labels what goes to the model: supported UTF-8 text up to 512 KiB each, supported images up to 4 MiB each, or a PDF you explicitly share on a supported endpoint. Other files stay local, but their names can reach the model. Project references send at most six paths and the first 14,000 characters per file. Models can impose smaller context limits.
Queue a follow-up while a session is busy. Up to five follow-ups keep their own settings. A stop, declined action, tool error or restart holds remaining items for explicit resumption.
Use the session menu to rename, pin, archive, Export Markdown or Continue with summary . Review the proposed summary before opening the next session. Fork from an individual message to branch the discussion. Forks share the same files. Use worktrees to isolate edits.
Save project conventions in Memory and reusable instructions in Skills . Outside Chat, Relay also reads the root AGENTS.md and CLAUDE.md when present. See the extensions guide for project skills and optional MCP servers.
In Automations , try Weekly TODOs with Workspace tools. You can disable the schedule and choose Run now before enabling it. Jobs create read-only Ask sessions on the server's clock. Missed occurrences coalesce into one run after restart. Local Chat is excluded from schedules. A remote provider may charge for each scheduled run.
For a single read-only request, try npm run --silent ask -- -p /overview --json . CLI options cover stdin and providers.
For a previous installation, see keeping existing history . History, project paths, attachments, saved file versions, notes, queues, skills and schedules use ~/.kram-relay/relay.sqlite by default. On Windows, ~ is your user profile. The database has no application-level encryption. Protect it like source code, keep it outside editable project folders and stop Relay before backing up the folder. Deleting a session removes its undo history and leaves files on disk. The browser remembers your provider preference and sidebar state.
Named connection details and model lists persist in SQLite. API keys entered in the UI and overrides for built-in providers last until the server restarts. Re-enter a key through Choose model → Manage providers → Edit . Built-in providers also accept OS environment variables. settings.example lists optional settings. Never paste keys into prompts or URLs. Remote providers receive relevant conversation history, attachments, instructions and tool results. Changing provider in an existing session may share earlier messages with the new provider. Use a fresh session to separate contexts. Scan project instructions and approve only commands and MCP tools you trust. File filters and review controls cannot contain a shell process.
Default limits are 18 model calls per turn, 8,192 output tokens per generation and 20 minutes per turn including review time. A turn supports up to two batches of three read-only researchers sharing the call limit. RELAY_MAX_USD checks recorded cost before further model calls. It is disabled at zero and cannot guarantee a billing cap. Pricing and usage vary by pr

[truncated]

## Original Extract

A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes. - Kram-Org/relay

GitHub - Kram-Org/relay: A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes. · GitHub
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
Kram-Org
relay Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A local harness for working with AI agents in your browser. Switch models mid-chat, follow agent activity and review code changes.
Readme Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
7 Commits 7 Commits Folders and files
.github/ workflows .github/ workflows docs docs e2e e2e public public scripts scripts server server src src tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md README.md README.md Start Relay.cmd Start Relay.cmd browser-types.ts browser-types.ts chat-transfer.ts chat-transfer.ts computer-types.ts computer-types.ts extensions-types.ts extensions-types.ts handoff.ts handoff.ts index.html index.html package-lock.json package-lock.json package.json package.json playwright.config.ts playwright.config.ts settings.example settings.example shared.ts shared.ts team-types.ts team-types.ts tsconfig.json tsconfig.json vite.config.ts vite.config.ts voice-types.ts voice-types.ts web-search.ts web-search.ts View all files Repository files navigation
Kram Relay is a local harness for working with AI agents in your browser.
Open a project, give an agent a task and follow its progress. Review proposed edits and commands before they run. You can switch models mid-chat or continue a conversation from ChatGPT, Claude, Claude Code or Codex.
Get started · Move chats · Models · Bots & plugins · Workspace commands · CLI · Release notes
Keep the conversation. Preview a batch, skip duplicates and continue each imported chat separately. Export one conversation or the whole project as portable JSON. Only visible dialogue transfers; old actions never run on import.
Switch models mid-chat. Give each provider connection a name and ID, fetch its models or enter them manually. Follow the reply as it streams and see which tool is running.
Answer the agent. Choose one option, select several or type your own answer. Ask for a live appearance preview or a reusable skill and decide what to save.
Give each bot a job. Start with a reviewer, a tester and a writer. Lead coordinates them. You decide which bots can request browser or computer actions.
Inspect the work. Compare diffs, approve edits, run tests, undo a file change or create a Git worktree. Save project skills, notes and schedules. Extend prompts and preferences with plugins , or connect MCP tools .
Use the optional tools. Search the web , install local speech or try supervised Windows controls . Desktop snapshots stay local. Review each proposed action before it reaches Windows.
Use Node.js 24.12 or newer with npm. Install Git for diffs, commits, worktrees and the test suite. The first installation needs network access to npm unless its cache already has all dependencies.
Windows — Extract the entire source ZIP into a writable local folder and double-click Start Relay.cmd . The launcher installs missing dependencies, builds the app if needed and opens your browser. A second launch reopens the same running instance when its port and history match.
From a terminal — In the folder containing package.json , run these commands. In PowerShell, use npm.cmd if script execution is restricted.
npm ci --include=dev
npm run build
npm start
Open http://127.0.0.1:4317 . Keep the server window open. Press Ctrl+C there to stop Relay. Closing a browser tab leaves the server, jobs and schedules running.
Relay is a single-user application for a trusted computer. Its Node server reads local projects and can execute commands as your OS user. Keep it on loopback. There is no account login, user isolation or OS sandbox. Do not expose the port through a tunnel, network proxy or public host. Static hosting alone cannot run the workspace services.
Click the project name at the top and choose Open project . Enter the full path of a trusted folder, preferably its Git root. By default Relay opens its own source folder. Check the project name before editing.
Choose Explore project and press Enter , or send /overview . This works immediately without a key. Try /search TODO and /changes next. Explicit workspace commands run locally even when you have selected a model.
Choose a provider below the prompt. Use Settings or Connect model for a new connection. Provider support for tools and images varies.
Local Chat uses Qwen2.5 Coder 0.5B. It is text-only, handles one request at a time and cannot call agent tools. Small models can produce plausible but wrong examples. Check generated code before using it. A fresh install without the optional package starts with Workspace tools. Relay never downloads a model during the normal build or silently falls back to a paid service.
Ask can read project files and answer questions. Plan can investigate and draw up a checklist. Both prevent commands and file writes by the agent. Chat disables model tools and uses conversation context and material you share. Shell gives the model only a command tool. With Workspace tools, Shell takes your command directly for review.
Agent can search, read, create and edit files, run tests and delegate read-only research. Try “Find where this setting is validated, add a regression test, fix the validation and run the focused tests.” Keep Review edits on to inspect each file proposal. Auto-edit files skips regular file review. Model requests for commands, project memory changes, recall of past sessions, skill creation and MCP calls still need approval.
Files opens a UTF-8 editor with search and manual save. With a model selected, highlight a range in a saved file and press Ctrl+I . Describe the change and choose Suggest edit . Relay sends just the selection and instruction as project content for this request, then shows a diff in a new session . The original file must still match when you apply it.
Save to file on a generated code block proposes a whole-file replacement at the path you enter. Check the diff before applying. This and selection edits always require your decision. Expand a completed file action for Undo edit or Redo edit . Undo needs the original session and matching disk contents. It cannot reverse terminal commands, manual saves, commits or external actions.
Changes shows staged and unstaged patches at a Git root. Add a line comment to your prompt, then send it when ready. Commit selected commits the current working copies of the selected files, including unstaged changes. It does not push. Relay's Git operations disable Git hooks. Use your usual Git client where hooks are required. New worktree creates a sibling checkout from HEAD on a new branch. Uncommitted changes remain in the original.
Terminal runs commands you enter immediately in fresh, noninteractive shells. Directory changes and shell variables do not persist between commands. Background jobs retain output while the server runs. Use the stop control in Terminal for an already started background job. Stopping a model reply does not undo work already performed.
The field starts at 60 CSS pixels and grows with your message. The left + adds files. The right arrow turns orange when the draft can be sent. Click or tab into the field for the orange focus outline . The narrow layout moves the sidebar behind the menu.
Use Command in place of Ctrl on macOS. You can drop, paste or pick files of any type, up to eight totaling 8 MiB. Relay keeps the originals locally. The composer labels what goes to the model: supported UTF-8 text up to 512 KiB each, supported images up to 4 MiB each, or a PDF you explicitly share on a supported endpoint. Other files stay local, but their names can reach the model. Project references send at most six paths and the first 14,000 characters per file. Models can impose smaller context limits.
Queue a follow-up while a session is busy. Up to five follow-ups keep their own settings. A stop, declined action, tool error or restart holds remaining items for explicit resumption.
Use the session menu to rename, pin, archive, Export Markdown or Continue with summary . Review the proposed summary before opening the next session. Fork from an individual message to branch the discussion. Forks share the same files. Use worktrees to isolate edits.
Save project conventions in Memory and reusable instructions in Skills . Outside Chat, Relay also reads the root AGENTS.md and CLAUDE.md when present. See the extensions guide for project skills and optional MCP servers.
In Automations , try Weekly TODOs with Workspace tools. You can disable the schedule and choose Run now before enabling it. Jobs create read-only Ask sessions on the server's clock. Missed occurrences coalesce into one run after restart. Local Chat is excluded from schedules. A remote provider may charge for each scheduled run.
For a single read-only request, try npm run --silent ask -- -p /overview --json . CLI options cover stdin and providers.
For a previous installation, see keeping existing history . History, project paths, attachments, saved file versions, notes, queues, skills and schedules use ~/.kram-relay/relay.sqlite by default. On Windows, ~ is your user profile. The database has no application-level encryption. Protect it like source code, keep it outside editable project folders and stop Relay before backing up the folder. Deleting a session removes its undo history and leaves files on disk. The browser remembers your provider preference and sidebar state.
Named connection details and model lists persist in SQLite. API keys entered in the UI and overrides for built-in providers last until the server restarts. Re-enter a key through Choose model → Manage providers → Edit . Built-in providers also accept OS environment variables. settings.example lists optional settings. Never paste keys into prompts or URLs. Remote providers receive relevant conversation history, attachments, instructions and tool results. Changing provider in an existing session may share earlier messages with the new provider. Use a fresh session to separate contexts. Scan project instructions and approve only commands and MCP tools you trust. File filters and review controls cannot contain a shell process.
Default limits are 18 model calls per turn, 8,192 output tokens per generation and 20 minutes per turn including review time. A turn supports up to two batches of three read-only researchers sharing the call limit. RELAY_MAX_USD checks recorded cost before further model calls. It is disabled at zero and cannot guarantee a billing cap. Pricing and usage vary by pr

[truncated]
