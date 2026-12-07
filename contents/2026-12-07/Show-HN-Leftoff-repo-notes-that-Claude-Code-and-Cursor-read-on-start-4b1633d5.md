---
source: "https://github.com/Leftoff/leftoff"
hn_url: "https://news.ycombinator.com/item?id=50795517"
title: "Show HN: Leftoff, repo notes that Claude Code and Cursor read on start"
article_title: "GitHub - Leftoff/leftoff: Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init · GitHub"
image: "https://opengraph.githubassets.com/e73f8335a22eebfdd39156401a3ed4ab55c4e239fc8673d5444ed486a3d11c92/Leftoff/leftoff"
author: "Leftoff"
captured_at: "2026-12-07T14:45:04Z"
capture_tool: "hn-digest"
hn_id: 50795517
score: 1
comments: 0
posted_at: "2026-12-07T14:18:06Z"
tags:
  - hacker-news
---

# Show HN: Leftoff, repo notes that Claude Code and Cursor read on start

- HN: [50795517](https://news.ycombinator.com/item?id=50795517)
- Source: [github.com](https://github.com/Leftoff/leftoff)
- Score: 1
- Comments: 0
- Posted: 2026-12-07T14:18:06Z

## Translation

Title: Show HN: Leftoff, repo notes that Claude Code and Cursor read on start
Article title: GitHub - Leftoff/leftoff: Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init · GitHub
Description: Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init - Leftoff/leftoff

Article text:
GitHub - Leftoff/leftoff: Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init · GitHub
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
Leftoff
leftoff Public Notifications You must be signed in to change notification settings
Star 2 ( 2 ) You must be signed in to star a repository
Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
26 Commits 26 Commits Folders and files
.claude-plugin .claude-plugin bin bin github github netlify/ functions netlify/ functions plugins/ leftoff plugins/ leftoff scripts scripts site site src src test-support test-support test test .gitignore .gitignore CHANGELOG.md CHANGELOG.md DEPLOY.md DEPLOY.md LICENSE LICENSE README.md README.md netlify.toml netlify.toml package-lock.json package-lock.json package.json package.json vite.config.js vite.config.js View all files Repository files navigation
Shared project memory in the repo — where we left off, for the whole team. Works with Claude Code, Cursor / Grok Build, Codex, and any agent tool that reads AGENTS.md .
Website · GitHub · npm · FAQ · MIT licensed
npx leftoff-ai init
Leftoff is shared project memory that lives in the repo. You commit the handoff with the code, so the whole team has the same notes. The same files work in Claude Code, Cursor / Grok Build, Codex, and other tools that read AGENTS.md . It is a clear record of where you left off.
Claude Code's auto memory is private to your machine and to Claude. Leftoff's handoff lives in the repo, is shared through git, and works across tools. They can be used together. Grok Build is Cursor's new name after the SpaceX merger. Leftoff's Cursor rules, hooks, and /leftoff command work the same as in Cursor.
No account. No API key. No network. After init , it works offline on macOS, Linux, and Windows.
The npm package is leftoff-ai . The command is still leftoff . From a checkout of this repo, node bin/leftoff.js runs the same CLI.
npx leftoff-ai init
npx leftoff-ai with no arguments shows the one next step. In a new repo that is init . In a repo that is already set up, it prints status and a save example. Run it from a subfolder and it uses the git root. npx leftoff-ai doctor says what is wrong, including hooks, MCP config, and Codex trust, and doctor --fix updates the installed scripts. A mistyped command or flag gets a guess. save --help and the other commands show one or two examples. init --digest prints the gh secret set commands, and on a terminal it can store the Slack webhook and send a test message without printing the webhook. Color is only used on a terminal. NO_COLOR turns it off.
From a checkout, before or instead of the registry copy:
node bin/leftoff.js init
Commit the .handoff markdown. Open the repo in Claude Code or Cursor / Grok Build. The next session reads NEXT.md first.
When you are done, either tell the agent to hand off, run /leftoff , or save it yourself:
npx leftoff-ai save --did " Auth middleware " --next " Add refresh tokens "
npx leftoff-ai status
Demo flow
This is the whole product, short enough to record.
$ npx leftoff-ai init
created .handoff/BRIEF.md
created .handoff/DECISIONS.md
created .handoff/SESSIONS.md
created .handoff/NEXT.md
wired CLAUDE.md, SessionStart, Stop, PreCompact, and /leftoff
wired Cursor / Grok Build rule, hooks, and /leftoff
$ npx leftoff-ai save --did "Auth middleware" --next "Add refresh tokens"
saved .handoff/SESSIONS.md
updated .handoff/NEXT.md
$ npx leftoff-ai status
NEXT.md 12 lines fresh · just now
BRIEF.md 18 lines untouched
SESSIONS.md 1 entry fresh · just now
Overall fresh
Open the repo in Claude Code, Cursor / Grok Build, or another agent. It should know the next step is refresh tokens, from the notes in the repo.
.handoff/
BRIEF.md what this repo is
DECISIONS.md choices already made
SESSIONS.md the last few sessions
NEXT.md start here next time
config.json caps and nudge switches
leftoff.mjs offline status, save, and tidy
hooks/ node scripts the agents run
archive/ older notes, not loaded into context
state/ gitignored hook bookkeeping
.cursor/rules/leftoff.mdc
.cursor/hooks.json
.cursor/commands/leftoff.md
.cursor/rules/leftoff-snapshot.mdc generated at session start, gitignored
.claude/settings.json
.claude/commands/leftoff.md
CLAUDE.md a marked section, appended
AGENTS.md a marked section for Codex and similar tools
.gitignore two generated paths, appended
init is safe to re-run.
Memory files are created only if they are missing. A brief you already edited is never replaced.
CLAUDE.md , AGENTS.md , .gitignore , and the JSON settings files are merged. Your text and your other hooks stay.
The blocks between leftoff markers are ours. Init rewrites those blocks so the instructions can improve. Everything outside them is kept.
If a file we would have created is already yours and has no leftoff marker, init leaves it alone and says so.
Invalid JSON is left untouched. JSON with comments is rewritten, and the original is copied once to *.leftoff-backup .
CLAUDE.md holds the standing instructions. The facts themselves are injected by hooks in .claude/settings.json , because they change every session:
SessionStart (startup, resume, clear, compact, and fork) puts a capped copy of the memory into context, including after compaction. If the notes have drifted from the repo, it adds one line telling the agent to refresh them. It does not block.
Stop blocks the turn once per session when the worktree changed and .handoff did not. Claude keeps going long enough to write the notes, then stops.
PreCompact does the same once before context is summarized. If the notes are already current, the hook instead tells the summary to keep them.
/leftoff lives at .claude/commands/leftoff.md .
The hook scripts are .mjs files under .handoff/hooks , so they run with node even when the repo itself is CommonJS. They do not import the package and do not need a network.
Cursor / Grok Build can also load .claude/settings.json when third-party config import is on. The hooks claim a per-session lock, so a double fire does not inject the memory twice or nag twice.
How Cursor / Grok Build picks it up
Grok Build is Cursor's new name after the SpaceX merger. Leftoff's Cursor rules, hooks, and /leftoff command work the same as in Cursor.
.cursor/rules/leftoff.mdc is alwaysApply: true , so every chat is told to read the four memory files before exploring the repo, and to update them when a task finishes or you say to hand off.
.cursor/hooks.json adds three hooks:
sessionStart refreshes a gitignored snapshot rule, .cursor/rules/leftoff-snapshot.mdc . Some Cursor builds drop additional_context from sessionStart . The snapshot is the copy that still lands in the prompt. If it disagrees with .handoff , the files win.
stop sends one follow-up per conversation, and only after git shows real edits that were not written back to .handoff . loop_limit is 1.
preCompact tells you when memory is stale. Cursor cannot block compaction from this hook.
/leftoff is a project command in .cursor/commands/leftoff.md .
Cloud agents do not run sessionStart . They still get the always-on rule, which tells them to read the files.
How Codex and other AGENTS.md tools pick it up
Codex, and other tools that read AGENTS.md , get a marked section in that file. init creates AGENTS.md when it is missing. If the file is already yours, init appends the section, or replaces the block between <!-- leftoff:start --> and <!-- leftoff:end --> . Text outside those markers stays put.
The section tells the agent to read .handoff/NEXT.md first, then the other memory files, before exploring the repo, and to update them when a task finishes or you say to hand off. That is the same instruction Claude Code and Cursor get.
init also writes .codex/hooks.json . Codex currently supports the same three events Leftoff uses: SessionStart , PreCompact , and Stop . The command resolves the hook from the git root, so it still runs if Codex was started in a subdirectory. Codex runs project hooks only after you trust the project, and it asks you to review new hooks with /hooks before they run. Leftoff does not edit ~/.codex/hooks.json or ~/.codex/config.toml .
SessionStart loads the notes and, when they look stale, adds one line telling the agent to refresh them. It does not block. Stop and PreCompact can ask for a note the same way Claude Code does. PreCompact on Codex does not accept a plain-text fact dump, so when the notes are already current the hook stays quiet. The next SessionStart after compaction loads the notes again.
status lists .codex/hooks.json with the Claude Code and Cursor wiring.
npx leftoff-ai mcp speaks MCP on stdin and stdout. It uses the repo you launch it from, or the git root of that directory. The tools are leftoff_read , leftoff_save , leftoff_decision , leftoff_status , and leftoff_brief . Descriptions are one line each. leftoff_brief prints the same short handoff as leftoff brief .
The server is a small JSON-RPC loop in this package. It does not depend on @modelcontextprotocol/sdk , so npm install stays the same size. It accepts both Content-Length frames and one JSON object per line, and it answers in the same framing.
If a Pro or Team key is logged in and auto-sync is on, leftoff_read pulls first and leftoff_save pushes after the write. The same 1.5 second timeout applies. A failure is ignored and the tool uses the files on disk. With no key, the tools stay local. leftoff_status then adds one line: Pro syncs these notes across machines.
leftoff save was already the flag form ( --did , --next , --decision ). It also accepts one JSON object on stdin when you pass no save flags:
printf ' %s\n ' ' {"did":"Auth middleware","next":["Add refresh tokens"]} ' | npx leftoff-ai save
Plain init does not add an MCP client config. It mentions init --mcp once. To add the configs:
npx leftoff-ai init --mcp
npx leftoff-ai mcp install
Claude Code, project .mcp.json :
{
"mcpServers" : {
"leftoff" : {
"command" : " node " ,
"args" : [ " .handoff/leftoff.mjs " , " mcp " ]
}
}
}
Cursor, .cursor/mcp.json . Cursor's docs require type for a stdio server:
{
"mcpServers" : {
"leftoff" : {
"type" : " stdio " ,
"command" : " node " ,
"args" : [ " .handoff/leftoff.mjs " , " mcp " ]
}
}
}
Codex reads a project .codex/config.toml only after you trust that project. Leftoff writes the project file an

[truncated]

## Original Extract

Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init - Leftoff/leftoff

GitHub - Leftoff/leftoff: Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init · GitHub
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
Leftoff
leftoff Public Notifications You must be signed in to change notification settings
Star 2 ( 2 ) You must be signed in to star a repository
Your AI coding agent forgets where you left off. Leftoff saves it as plain markdown in your repo, so your next session, other laptop, or teammate picks up right away. Works with Claude Code, Cursor, and any agent. Free: npx leftoff-ai init
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
26 Commits 26 Commits Folders and files
.claude-plugin .claude-plugin bin bin github github netlify/ functions netlify/ functions plugins/ leftoff plugins/ leftoff scripts scripts site site src src test-support test-support test test .gitignore .gitignore CHANGELOG.md CHANGELOG.md DEPLOY.md DEPLOY.md LICENSE LICENSE README.md README.md netlify.toml netlify.toml package-lock.json package-lock.json package.json package.json vite.config.js vite.config.js View all files Repository files navigation
Shared project memory in the repo — where we left off, for the whole team. Works with Claude Code, Cursor / Grok Build, Codex, and any agent tool that reads AGENTS.md .
Website · GitHub · npm · FAQ · MIT licensed
npx leftoff-ai init
Leftoff is shared project memory that lives in the repo. You commit the handoff with the code, so the whole team has the same notes. The same files work in Claude Code, Cursor / Grok Build, Codex, and other tools that read AGENTS.md . It is a clear record of where you left off.
Claude Code's auto memory is private to your machine and to Claude. Leftoff's handoff lives in the repo, is shared through git, and works across tools. They can be used together. Grok Build is Cursor's new name after the SpaceX merger. Leftoff's Cursor rules, hooks, and /leftoff command work the same as in Cursor.
No account. No API key. No network. After init , it works offline on macOS, Linux, and Windows.
The npm package is leftoff-ai . The command is still leftoff . From a checkout of this repo, node bin/leftoff.js runs the same CLI.
npx leftoff-ai init
npx leftoff-ai with no arguments shows the one next step. In a new repo that is init . In a repo that is already set up, it prints status and a save example. Run it from a subfolder and it uses the git root. npx leftoff-ai doctor says what is wrong, including hooks, MCP config, and Codex trust, and doctor --fix updates the installed scripts. A mistyped command or flag gets a guess. save --help and the other commands show one or two examples. init --digest prints the gh secret set commands, and on a terminal it can store the Slack webhook and send a test message without printing the webhook. Color is only used on a terminal. NO_COLOR turns it off.
From a checkout, before or instead of the registry copy:
node bin/leftoff.js init
Commit the .handoff markdown. Open the repo in Claude Code or Cursor / Grok Build. The next session reads NEXT.md first.
When you are done, either tell the agent to hand off, run /leftoff , or save it yourself:
npx leftoff-ai save --did " Auth middleware " --next " Add refresh tokens "
npx leftoff-ai status
Demo flow
This is the whole product, short enough to record.
$ npx leftoff-ai init
created .handoff/BRIEF.md
created .handoff/DECISIONS.md
created .handoff/SESSIONS.md
created .handoff/NEXT.md
wired CLAUDE.md, SessionStart, Stop, PreCompact, and /leftoff
wired Cursor / Grok Build rule, hooks, and /leftoff
$ npx leftoff-ai save --did "Auth middleware" --next "Add refresh tokens"
saved .handoff/SESSIONS.md
updated .handoff/NEXT.md
$ npx leftoff-ai status
NEXT.md 12 lines fresh · just now
BRIEF.md 18 lines untouched
SESSIONS.md 1 entry fresh · just now
Overall fresh
Open the repo in Claude Code, Cursor / Grok Build, or another agent. It should know the next step is refresh tokens, from the notes in the repo.
.handoff/
BRIEF.md what this repo is
DECISIONS.md choices already made
SESSIONS.md the last few sessions
NEXT.md start here next time
config.json caps and nudge switches
leftoff.mjs offline status, save, and tidy
hooks/ node scripts the agents run
archive/ older notes, not loaded into context
state/ gitignored hook bookkeeping
.cursor/rules/leftoff.mdc
.cursor/hooks.json
.cursor/commands/leftoff.md
.cursor/rules/leftoff-snapshot.mdc generated at session start, gitignored
.claude/settings.json
.claude/commands/leftoff.md
CLAUDE.md a marked section, appended
AGENTS.md a marked section for Codex and similar tools
.gitignore two generated paths, appended
init is safe to re-run.
Memory files are created only if they are missing. A brief you already edited is never replaced.
CLAUDE.md , AGENTS.md , .gitignore , and the JSON settings files are merged. Your text and your other hooks stay.
The blocks between leftoff markers are ours. Init rewrites those blocks so the instructions can improve. Everything outside them is kept.
If a file we would have created is already yours and has no leftoff marker, init leaves it alone and says so.
Invalid JSON is left untouched. JSON with comments is rewritten, and the original is copied once to *.leftoff-backup .
CLAUDE.md holds the standing instructions. The facts themselves are injected by hooks in .claude/settings.json , because they change every session:
SessionStart (startup, resume, clear, compact, and fork) puts a capped copy of the memory into context, including after compaction. If the notes have drifted from the repo, it adds one line telling the agent to refresh them. It does not block.
Stop blocks the turn once per session when the worktree changed and .handoff did not. Claude keeps going long enough to write the notes, then stops.
PreCompact does the same once before context is summarized. If the notes are already current, the hook instead tells the summary to keep them.
/leftoff lives at .claude/commands/leftoff.md .
The hook scripts are .mjs files under .handoff/hooks , so they run with node even when the repo itself is CommonJS. They do not import the package and do not need a network.
Cursor / Grok Build can also load .claude/settings.json when third-party config import is on. The hooks claim a per-session lock, so a double fire does not inject the memory twice or nag twice.
How Cursor / Grok Build picks it up
Grok Build is Cursor's new name after the SpaceX merger. Leftoff's Cursor rules, hooks, and /leftoff command work the same as in Cursor.
.cursor/rules/leftoff.mdc is alwaysApply: true , so every chat is told to read the four memory files before exploring the repo, and to update them when a task finishes or you say to hand off.
.cursor/hooks.json adds three hooks:
sessionStart refreshes a gitignored snapshot rule, .cursor/rules/leftoff-snapshot.mdc . Some Cursor builds drop additional_context from sessionStart . The snapshot is the copy that still lands in the prompt. If it disagrees with .handoff , the files win.
stop sends one follow-up per conversation, and only after git shows real edits that were not written back to .handoff . loop_limit is 1.
preCompact tells you when memory is stale. Cursor cannot block compaction from this hook.
/leftoff is a project command in .cursor/commands/leftoff.md .
Cloud agents do not run sessionStart . They still get the always-on rule, which tells them to read the files.
How Codex and other AGENTS.md tools pick it up
Codex, and other tools that read AGENTS.md , get a marked section in that file. init creates AGENTS.md when it is missing. If the file is already yours, init appends the section, or replaces the block between <!-- leftoff:start --> and <!-- leftoff:end --> . Text outside those markers stays put.
The section tells the agent to read .handoff/NEXT.md first, then the other memory files, before exploring the repo, and to update them when a task finishes or you say to hand off. That is the same instruction Claude Code and Cursor get.
init also writes .codex/hooks.json . Codex currently supports the same three events Leftoff uses: SessionStart , PreCompact , and Stop . The command resolves the hook from the git root, so it still runs if Codex was started in a subdirectory. Codex runs project hooks only after you trust the project, and it asks you to review new hooks with /hooks before they run. Leftoff does not edit ~/.codex/hooks.json or ~/.codex/config.toml .
SessionStart loads the notes and, when they look stale, adds one line telling the agent to refresh them. It does not block. Stop and PreCompact can ask for a note the same way Claude Code does. PreCompact on Codex does not accept a plain-text fact dump, so when the notes are already current the hook stays quiet. The next SessionStart after compaction loads the notes again.
status lists .codex/hooks.json with the Claude Code and Cursor wiring.
npx leftoff-ai mcp speaks MCP on stdin and stdout. It uses the repo you launch it from, or the git root of that directory. The tools are leftoff_read , leftoff_save , leftoff_decision , leftoff_status , and leftoff_brief . Descriptions are one line each. leftoff_brief prints the same short handoff as leftoff brief .
The server is a small JSON-RPC loop in this package. It does not depend on @modelcontextprotocol/sdk , so npm install stays the same size. It accepts both Content-Length frames and one JSON object per line, and it answers in the same framing.
If a Pro or Team key is logged in and auto-sync is on, leftoff_read pulls first and leftoff_save pushes after the write. The same 1.5 second timeout applies. A failure is ignored and the tool uses the files on disk. With no key, the tools stay local. leftoff_status then adds one line: Pro syncs these notes across machines.
leftoff save was already the flag form ( --did , --next , --decision ). It also accepts one JSON object on stdin when you pass no save flags:
printf ' %s\n ' ' {"did":"Auth middleware","next":["Add refresh tokens"]} ' | npx leftoff-ai save
Plain init does not add an MCP client config. It mentions init --mcp once. To add the configs:
npx leftoff-ai init --mcp
npx leftoff-ai mcp install
Claude Code, project .mcp.json :
{
"mcpServers" : {
"leftoff" : {
"command" : " node " ,
"args" : [ " .handoff/leftoff.mjs " , " mcp " ]
}
}
}
Cursor, .cursor/mcp.json . Cursor's docs require type for a stdio server:
{
"mcpServers" : {
"leftoff" : {
"type" : " stdio " ,
"command" : " node " ,
"args" : [ " .handoff/leftoff.mjs " , " mcp " ]
}
}
}
Codex reads a project .codex/config.toml only after you trust that project. Leftoff writes the project file an

[truncated]
