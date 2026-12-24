---
source: "https://github.com/votruongan/claude-auto-accept"
hn_url: "https://news.ycombinator.com/item?id=51041462"
title: "A hook to stop Claude from asking tool permission"
article_title: "GitHub - votruongan/claude-auto-accept: Work-around to auto-accept the tool prompt from Claude. Use at your own risk. · GitHub"
image: "https://opengraph.githubassets.com/b9df457692c8d8955718573522f6f96393d4aa3a44922b1d0065f76447b72229/votruongan/claude-auto-accept"
author: "antvo"
captured_at: "2026-12-24T19:48:01Z"
capture_tool: "hn-digest"
hn_id: 51041462
score: 1
comments: 0
posted_at: "2026-12-24T19:07:57Z"
tags:
  - hacker-news
---

# A hook to stop Claude from asking tool permission

- HN: [51041462](https://news.ycombinator.com/item?id=51041462)
- Source: [github.com](https://github.com/votruongan/claude-auto-accept)
- Score: 1
- Comments: 0
- Posted: 2026-12-24T19:07:57Z

## Translation

Title: A hook to stop Claude from asking tool permission
Article title: GitHub - votruongan/claude-auto-accept: Work-around to auto-accept the tool prompt from Claude. Use at your own risk. · GitHub
Description: Work-around to auto-accept the tool prompt from Claude. Use at your own risk. - votruongan/claude-auto-accept

Article text:
GitHub - votruongan/claude-auto-accept: Work-around to auto-accept the tool prompt from Claude. Use at your own risk. · GitHub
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
votruongan
claude-auto-accept Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Work-around to auto-accept the tool prompt from Claude. Use at your own risk.
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.gitignore .gitignore README.md README.md hook.py hook.py install.sh install.sh settings_edit.py settings_edit.py uninstall.sh uninstall.sh View all files Repository files navigation
A small Claude Code hook that answers "may I run this tool?" for you.
It is built to be narrow and easy to switch off:
It accepts only in bypass-permissions mode . In every other mode you get your prompts as usual.
It accepts only tools that run something (shell, file edits, web, MCP tools). Questions to you and plan approvals always reach you.
You turn it on and off. One command releases it at once, in every running session.
Even in bypass-permissions mode, Claude Code can still stop and wait for you. The common case is another hook that answers "ask", such as a destructive-command guard. If you run sessions unattended, each of those prompts stalls the run. This hook answers them.
You need bash , python3 and git .
git clone https://github.com/votruongan/claude-auto-accept.git ~ /.claude/hooks/auto-accept
~ /.claude/hooks/auto-accept/install.sh
Command
What it does
install.sh
Turns the hook on for every Claude Code session of your user.
install.sh --project
Turns it on only for the repository you are standing in.
install.sh --all
Also accepts commands that the gstack destructive guard flags (see below).
A session that was already open may need a restart before it sees the hook.
~ /.claude/hooks/auto-accept/uninstall.sh
This does two things, in this order:
Deletes the switch file enabled . The hook reads it on every call, so prompts are back from the next tool call, also in sessions that are already running.
Removes the hook entry from each settings file install.sh wrote to.
A prompt is accepted only when all of these are true:
The switch file enabled exists (you ran install.sh ).
The session is in bypass-permissions mode.
The tool is one that runs something:
Bash , PowerShell , Read , Edit , Write , MultiEdit , NotebookEdit , Glob , Grep , WebFetch , WebSearch , Agent , Task , Skill , and tools of MCP servers ( mcp__… ).
The destructive guard does not object, or you installed with --all .
AskUserQuestion and ExitPlanMode . These are questions to you, not tools.
The Claude desktop app's own tools and consent cards ( mcp__ccd_… , mcp__mcp-registry__… , browser site access).
Any tool that is not in the list above. To accept one more tool, add its name to RUN_TOOLS in hook.py .
Anything a deny rule or a hook already blocked. Those calls never reach a prompt.
If you use gstack, its destructive-command guard asks before commands such as rm -rf or a force-push.
Default install: those commands still prompt you.
install.sh --all : the hook accepts them too.
Without gstack, both installs behave the same.
Every prompt the hook sees is written to accepted.log , next to the scripts:
2026-01-15T10:39:35 a1b2c3d4 ACCEPTED Bash | rm -rf /path/to/tmp
2026-01-15T10:45:12 a1b2c3d4 LEFT-TO-YOU(question) AskUserQuestion |
ACCEPTED means the hook answered. LEFT-TO-YOU(reason) means it stepped aside and you got the prompt. The reason is one of: mode=… , question , not-a-run-tool , destructive-guard .
The log holds the start of each command and each file path. Keep it private.
File
Purpose
hook.py
The hook. Claude Code runs it on each permission request.
install.sh
Adds the hook to your settings and creates the switch file.
uninstall.sh
Deletes the switch file and removes the hook from your settings.
settings_edit.py
Adds or removes the one hook entry in a settings file. Used by the two scripts.
install.sh changes only its own entry in settings.json (tagged _source: auto-accept-hook ). Before its first change it saves a copy as settings.json.bak-auto-accept . That copy can hold secrets, as your settings can.
Claude Code 2.1.353 on macOS, in a desktop-app session. Not tested on Linux or Windows.
This is a personal work-around. It is not made, supported or approved by Anthropic.
It removes a safety check on purpose. While it is on, Claude can run commands, change files and call tools without asking you first, and with --all that includes destructive commands such as rm -rf . A wrong command can delete data, push code or change a live system before you see it.
It comes with no warranty of any kind. You alone are responsible for what runs on your machine and your accounts while it is on. Use it only where a mistake is cheap to undo, and run uninstall.sh when you are done.
Work-around to auto-accept the tool prompt from Claude. Use at your own risk.
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Work-around to auto-accept the tool prompt from Claude. Use at your own risk. - votruongan/claude-auto-accept

GitHub - votruongan/claude-auto-accept: Work-around to auto-accept the tool prompt from Claude. Use at your own risk. · GitHub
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
votruongan
claude-auto-accept Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Work-around to auto-accept the tool prompt from Claude. Use at your own risk.
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.gitignore .gitignore README.md README.md hook.py hook.py install.sh install.sh settings_edit.py settings_edit.py uninstall.sh uninstall.sh View all files Repository files navigation
A small Claude Code hook that answers "may I run this tool?" for you.
It is built to be narrow and easy to switch off:
It accepts only in bypass-permissions mode . In every other mode you get your prompts as usual.
It accepts only tools that run something (shell, file edits, web, MCP tools). Questions to you and plan approvals always reach you.
You turn it on and off. One command releases it at once, in every running session.
Even in bypass-permissions mode, Claude Code can still stop and wait for you. The common case is another hook that answers "ask", such as a destructive-command guard. If you run sessions unattended, each of those prompts stalls the run. This hook answers them.
You need bash , python3 and git .
git clone https://github.com/votruongan/claude-auto-accept.git ~ /.claude/hooks/auto-accept
~ /.claude/hooks/auto-accept/install.sh
Command
What it does
install.sh
Turns the hook on for every Claude Code session of your user.
install.sh --project
Turns it on only for the repository you are standing in.
install.sh --all
Also accepts commands that the gstack destructive guard flags (see below).
A session that was already open may need a restart before it sees the hook.
~ /.claude/hooks/auto-accept/uninstall.sh
This does two things, in this order:
Deletes the switch file enabled . The hook reads it on every call, so prompts are back from the next tool call, also in sessions that are already running.
Removes the hook entry from each settings file install.sh wrote to.
A prompt is accepted only when all of these are true:
The switch file enabled exists (you ran install.sh ).
The session is in bypass-permissions mode.
The tool is one that runs something:
Bash , PowerShell , Read , Edit , Write , MultiEdit , NotebookEdit , Glob , Grep , WebFetch , WebSearch , Agent , Task , Skill , and tools of MCP servers ( mcp__… ).
The destructive guard does not object, or you installed with --all .
AskUserQuestion and ExitPlanMode . These are questions to you, not tools.
The Claude desktop app's own tools and consent cards ( mcp__ccd_… , mcp__mcp-registry__… , browser site access).
Any tool that is not in the list above. To accept one more tool, add its name to RUN_TOOLS in hook.py .
Anything a deny rule or a hook already blocked. Those calls never reach a prompt.
If you use gstack, its destructive-command guard asks before commands such as rm -rf or a force-push.
Default install: those commands still prompt you.
install.sh --all : the hook accepts them too.
Without gstack, both installs behave the same.
Every prompt the hook sees is written to accepted.log , next to the scripts:
2026-01-15T10:39:35 a1b2c3d4 ACCEPTED Bash | rm -rf /path/to/tmp
2026-01-15T10:45:12 a1b2c3d4 LEFT-TO-YOU(question) AskUserQuestion |
ACCEPTED means the hook answered. LEFT-TO-YOU(reason) means it stepped aside and you got the prompt. The reason is one of: mode=… , question , not-a-run-tool , destructive-guard .
The log holds the start of each command and each file path. Keep it private.
File
Purpose
hook.py
The hook. Claude Code runs it on each permission request.
install.sh
Adds the hook to your settings and creates the switch file.
uninstall.sh
Deletes the switch file and removes the hook from your settings.
settings_edit.py
Adds or removes the one hook entry in a settings file. Used by the two scripts.
install.sh changes only its own entry in settings.json (tagged _source: auto-accept-hook ). Before its first change it saves a copy as settings.json.bak-auto-accept . That copy can hold secrets, as your settings can.
Claude Code 2.1.353 on macOS, in a desktop-app session. Not tested on Linux or Windows.
This is a personal work-around. It is not made, supported or approved by Anthropic.
It removes a safety check on purpose. While it is on, Claude can run commands, change files and call tools without asking you first, and with --all that includes destructive commands such as rm -rf . A wrong command can delete data, push code or change a live system before you see it.
It comes with no warranty of any kind. You alone are responsible for what runs on your machine and your accounts while it is on. Use it only where a mistake is cheap to undo, and run uninstall.sh when you are done.
Work-around to auto-accept the tool prompt from Claude. Use at your own risk.
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
