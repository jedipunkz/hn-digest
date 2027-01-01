---
source: "https://github.com/MaxonT/aisync"
hn_url: "https://news.ycombinator.com/item?id=51152350"
title: "Aisync: Multi-Agent Context Management, Coordination and Observability"
article_title: "GitHub - MaxonT/aisync: Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more. · GitHub"
image: "https://repository-images.githubusercontent.com/1427945033/65093308-b06e-4740-9360-344095bae5fe"
author: "Bluestein"
captured_at: "2027-01-01T21:59:07Z"
capture_tool: "hn-digest"
hn_id: 51152350
score: 2
comments: 0
posted_at: "2027-01-01T21:20:47Z"
tags:
  - hacker-news
---

# Aisync: Multi-Agent Context Management, Coordination and Observability

- HN: [51152350](https://news.ycombinator.com/item?id=51152350)
- Source: [github.com](https://github.com/MaxonT/aisync)
- Score: 2
- Comments: 0
- Posted: 2027-01-01T21:20:47Z

## Translation

Title: Aisync: Multi-Agent Context Management, Coordination and Observability
Article title: GitHub - MaxonT/aisync: Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more. · GitHub
Description: Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more. - MaxonT/aisync

Article text:
GitHub - MaxonT/aisync: Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more. · GitHub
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
MaxonT
aisync Public Notifications You must be signed in to change notification settings
Star 56 ( 56 ) You must be signed in to star a repository
Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more.
maxont.github.io/aisync/ Topics
Readme MIT license Code of conduct
7 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
123 Commits 123 Commits Folders and files
.github .github ai_sync ai_sync docs docs npm npm tests tests tools tools .DS_Store .DS_Store .gitignore .gitignore CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE README.de.md README.de.md README.es.md README.es.md README.fr.md README.fr.md README.ja.md README.ja.md README.ko.md README.ko.md README.md README.md README.pt.md README.pt.md README.ru.md README.ru.md README.zh-CN.md README.zh-CN.md glama.json glama.json pyproject.toml pyproject.toml server.json server.json View all files Repository files navigation
aisync: Multi-Agent Context Management, Coordination & Observability
One local hub for developers working with multiple AI coding agents: share the right context, coordinate concurrent work, and verify what happened.
aisync is agent-agnostic at its core . It provides native hooks for Claude Code, Codex and Cursor, and exposes its hub to other agents through a CLI, MCP server, or shared instruction files. These three native integrations are not a limit on which agents can use aisync.
English · 中文 · 日本語 · 한국어 · Español · Français · Deutsch · Português · Русский · Website · Demo status board
Multiple coding agents should not have to work with isolated rules, conflicting file ownership, and disconnected histories.
aisync is a local, verifiable hub ( ~/.ai-sync/ , a git repo) designed for multi-agent workflows:
Context management: share and 3-way-sync rules; load core context up front and inject relevant context on demand, including mid-session updates where hooks are available.
Multi-agent coordination: declare file claims, detect overlapping claims (exit code 3), release ownership, and surface blockers and other agents' activity.
Observability & verification: inspect agent activity, blockers, and health through the journal, status reports, and board; aisync verify checks the journal's hash chain for tampering.
File claims are cooperative , not OS-enforced locks: agents must use the claim protocol. Hash-chain verification detects an edited event or a deleted one that a later event points at; it does not detect deleting the last line(s) of the journal (tested on 0.2.10; keep the hub in git to catch that), and it does not prove every claimed action occurred.
Try it (needs uv ; runs aisync demo on a throwaway hub in your temp folder with synthetic data, and your own hub is not touched):
uvx --from aisync-cli aisync demo
Who it's for
Developers running two or more AI coding agents across one or multiple repositories—especially when agents work concurrently, hand tasks off, or need a shared record of decisions and blockers. aisync is not another coding agent or a task orchestrator: it is the shared context and coordination layer those agents can use.
aisync-agent-swarm-floor-40s.mp4
Integrations: native hooks are not the compatibility boundary
Integration
Who can use it
What to expect
Native hooks
Claude Code, Codex, Cursor
Automatic context and news delivery at supported hook events, plus access to aisync's coordination and journal commands
MCP server
MCP-compatible agents
Exposes rules, rule additions, logging, claims, releases, news, status and tidy; an agent must invoke the tools
CLI
Agents that can run shell commands
Direct access to hub operations such as aisync claim , aisync news , aisync log and aisync verify
Shared instruction files
Agents that read supported instruction files
Standing rules and context only; not automatic mid-session news or file-claim enforcement
Compatibility is not equivalent to automatic integration. For agents without native hooks, features depend on the agent's MCP/CLI usage and configuration. aisync does not automatically intercept all edits or guarantee every agent will honor file claims.
Give it to your AI. It reads the page, does a dry run first and asks before it changes anything:
Read https://maxont.github.io/aisync/install and install aisync for me.
Or in a terminal. It installs with uv, pipx or pip and never edits your shell config:
curl -fsSL https://maxont.github.io/aisync/install.sh | bash
Needs Python 3.11+ and git, on macOS or Linux. Nothing else: aisync uses only the standard library.
📦 Or from a package manager. The command is still aisync :
pipx install aisync-cli # 🐍 PyPI (or: uv tool install aisync-cli)
npx @mingyang2026/aisync-cli --version # npm 0.2.9
brew install maxont/tap/aisync # 🍺 Homebrew tap (Python 3.14 first)
docker run --rm ghcr.io/maxont/aisync --version # 🐳 GHCR image
Two agents, one file
A real terminal run: aisync demo (synthetic data), then two tools reach for the same file.
Step by step: how it works · the same demo hub as a
status board .
aisync also does the rules part: one rules block copied into every tool's own rule file, synced 3-way, conflicts never overwritten.
Dogfooded: 6,700+ journal events on the author's own hub.
Keep AGENTS.md for a repo's standing instructions. aisync sits beside it and covers what a single file cannot: the context that changes while agents work.
* Measured once on one author's own hub (2026-11-08), always-loaded rules before and after layered loading. One machine, not a benchmark: your numbers will differ. aisync tidy reports your own rule budget and uncited rules.
aisync demo # a throwaway hub with a synthetic two-week journal
aisync init # create ~/.ai-sync (or wherever AISYNC_HOME points)
aisync install-hooks # shows every tool config change as a diff, then asks
aisync watch & # event-driven sync loop (or run `aisync sync` by hand)
What an agent does during a session:
aisync claim -a codex -p api -f app/payments/ -m " SDK upgrade " # 3 = taken
aisync log -a codex -p api -m " SDK 5.0, retries kept "
aisync rule add -a codex --when " changing an API " --do " add a contract test "
aisync release -a codex -p api
Command
What it does
init
create the hub: shared rules, journal, config, local git repo
log
append one event ( dev_log , decision , blocked , unblocked , rule_change , note )
rule add / rule list
any agent adds a shared rule ( --when/--do/--not , --topic , --replaces R-012 ); every tool's copy gets it on the next sync
rule lint / rule rewrite / rule enforcement
rules not in the When/Do/Not shape / rewrite them by ID without losing a fact / which test or hook keeps each rule
rule enforce
say what keeps an existing rule: rule enforce R-012 --enforced-by tests/test_x.py , --judgment-only "<why>" , or --planned "<the check to write>" --size S|M|L for a check that is possible and not written yet. rule enforcement then lists every open one with its next step: an enforcer file that is gone, a plan past its due days (S 7, M 30, L 90), a rule with no plan. A plan's clock only runs: a later date, a larger size or a switch to judgment-only needs --reason and stays on record
tidy
rules clerk: likely duplicates, rules nobody cited lately, core layer over budget; proposals only, you tick them
rulecheck
prove a rules cleanup lost no hard fact (paths, numbers, commands, IDs)
instinct
optional habit list grown from past mistakes, injected into every session
gate
push-time test gate: gate check runs ./check.sh --fast on a commit; the git pre-push hook calls gate pre-push (opt-in, see below)
web-inbox
import web-Claude events from the web-inbox branch now ( --no-fetch uses the last fetched copy)
guard
Claude Code hook: one session per repo; denies an edit when another session holds the repo (opt-in, see below)
lease
who holds which repo ( lease status ), or free one by hand ( lease release --key )
wt
a session's own git worktree: wt start opens
[truncated]
A rules file grows until every session pays for it and nobody reads it. 0.2.0 treats a rule like an API:
When / Do / Not. Each rule is one line with a stable ID: [R-087] When: <trigger>. Do: <action>. Not: <forbidden>.
The why goes to the journal, not the rule. rule_spec = true refuses anything else; rule lint lists misfits;
rule rewrite reshapes old rules by ID and refuses a rewrite that drops a path, number or command.
Layers. Mark a tool copy layer = "core" : it carries core_topics in full and every other topic as one line.
When a prompt or tool call touches a topic's keywords ( [shelf] ), the hook injects that topic once per session.
On the author's own hub this cut the always-loaded rules from 20,673 to 7,876 tokens.
A stable prefix. progress_file moves the live progress table out of the shared page, so the page stays
byte-identical and prompt caches keep hitting.
A clerk, not a janitor. aisync tidy proposes (duplicates, uncited rules, budget overruns) and never edits;
a replaced rule moves to rules-archive.md with its ID, nothing is deleted.
Any agent. Three doors: the AGENTS.md page, the CLI, and aisync mcp (tools: rules, rule_add, log, claim,
release, news, status, tidy). The core stays standard-library only; the MCP SDK is the optional aisync-cli[mcp] extra.
Step through it at your own pace (play, pause, ← →)
A sync cycle is harvest (new git commits in watched repos become journal events, attributed by
their Agent: trailer) → rules (new entries in repos you list in rule_sources ) → distribute
(3-way sync of the rules block into each tool file) → render (progress page) → flush (commit the
hub, optional push). Each step is isolated: one failure never blocks the others.
The rules block is synced 3-way. If only the truth changed, copies are overwritten (with a backup).
If one copy was edited and nobody else changed anything, the edit is adopted everywhere. If both
sides changed, nothing is overwritten: it becomes a conflict for you to resolve.
Reliability and observability: timeouts and retries with backoff on every git call, failure
isolation per step and per project, auto-pause after fail_threshold failures in a row with an
ALERT.md and a desktop notification, a per-cycle run log ( state/runs.jsonl ), hook call stats and
aisync status for all of it.
~/.ai-sync/config.toml (set AISYNC_HOME to put the hub anywhere):
roster = [ " claude-code " , " codex " , " cursor " ] # tools `report` expects to hear from
scan_dirs = [ "

[truncated]

## Original Extract

Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more. - MaxonT/aisync

GitHub - MaxonT/aisync: Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more. · GitHub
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
MaxonT
aisync Public Notifications You must be signed in to change notification settings
Star 56 ( 56 ) You must be signed in to star a repository
Multi-Agent Context Management, Coordination & Observability for AI coding tools: shared rules, a hash-chained journal and file claims across Claude Code, Codex, Cursor and more.
maxont.github.io/aisync/ Topics
Readme MIT license Code of conduct
7 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
123 Commits 123 Commits Folders and files
.github .github ai_sync ai_sync docs docs npm npm tests tests tools tools .DS_Store .DS_Store .gitignore .gitignore CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE README.de.md README.de.md README.es.md README.es.md README.fr.md README.fr.md README.ja.md README.ja.md README.ko.md README.ko.md README.md README.md README.pt.md README.pt.md README.ru.md README.ru.md README.zh-CN.md README.zh-CN.md glama.json glama.json pyproject.toml pyproject.toml server.json server.json View all files Repository files navigation
aisync: Multi-Agent Context Management, Coordination & Observability
One local hub for developers working with multiple AI coding agents: share the right context, coordinate concurrent work, and verify what happened.
aisync is agent-agnostic at its core . It provides native hooks for Claude Code, Codex and Cursor, and exposes its hub to other agents through a CLI, MCP server, or shared instruction files. These three native integrations are not a limit on which agents can use aisync.
English · 中文 · 日本語 · 한국어 · Español · Français · Deutsch · Português · Русский · Website · Demo status board
Multiple coding agents should not have to work with isolated rules, conflicting file ownership, and disconnected histories.
aisync is a local, verifiable hub ( ~/.ai-sync/ , a git repo) designed for multi-agent workflows:
Context management: share and 3-way-sync rules; load core context up front and inject relevant context on demand, including mid-session updates where hooks are available.
Multi-agent coordination: declare file claims, detect overlapping claims (exit code 3), release ownership, and surface blockers and other agents' activity.
Observability & verification: inspect agent activity, blockers, and health through the journal, status reports, and board; aisync verify checks the journal's hash chain for tampering.
File claims are cooperative , not OS-enforced locks: agents must use the claim protocol. Hash-chain verification detects an edited event or a deleted one that a later event points at; it does not detect deleting the last line(s) of the journal (tested on 0.2.10; keep the hub in git to catch that), and it does not prove every claimed action occurred.
Try it (needs uv ; runs aisync demo on a throwaway hub in your temp folder with synthetic data, and your own hub is not touched):
uvx --from aisync-cli aisync demo
Who it's for
Developers running two or more AI coding agents across one or multiple repositories—especially when agents work concurrently, hand tasks off, or need a shared record of decisions and blockers. aisync is not another coding agent or a task orchestrator: it is the shared context and coordination layer those agents can use.
aisync-agent-swarm-floor-40s.mp4
Integrations: native hooks are not the compatibility boundary
Integration
Who can use it
What to expect
Native hooks
Claude Code, Codex, Cursor
Automatic context and news delivery at supported hook events, plus access to aisync's coordination and journal commands
MCP server
MCP-compatible agents
Exposes rules, rule additions, logging, claims, releases, news, status and tidy; an agent must invoke the tools
CLI
Agents that can run shell commands
Direct access to hub operations such as aisync claim , aisync news , aisync log and aisync verify
Shared instruction files
Agents that read supported instruction files
Standing rules and context only; not automatic mid-session news or file-claim enforcement
Compatibility is not equivalent to automatic integration. For agents without native hooks, features depend on the agent's MCP/CLI usage and configuration. aisync does not automatically intercept all edits or guarantee every agent will honor file claims.
Give it to your AI. It reads the page, does a dry run first and asks before it changes anything:
Read https://maxont.github.io/aisync/install and install aisync for me.
Or in a terminal. It installs with uv, pipx or pip and never edits your shell config:
curl -fsSL https://maxont.github.io/aisync/install.sh | bash
Needs Python 3.11+ and git, on macOS or Linux. Nothing else: aisync uses only the standard library.
📦 Or from a package manager. The command is still aisync :
pipx install aisync-cli # 🐍 PyPI (or: uv tool install aisync-cli)
npx @mingyang2026/aisync-cli --version # npm 0.2.9
brew install maxont/tap/aisync # 🍺 Homebrew tap (Python 3.14 first)
docker run --rm ghcr.io/maxont/aisync --version # 🐳 GHCR image
Two agents, one file
A real terminal run: aisync demo (synthetic data), then two tools reach for the same file.
Step by step: how it works · the same demo hub as a
status board .
aisync also does the rules part: one rules block copied into every tool's own rule file, synced 3-way, conflicts never overwritten.
Dogfooded: 6,700+ journal events on the author's own hub.
Keep AGENTS.md for a repo's standing instructions. aisync sits beside it and covers what a single file cannot: the context that changes while agents work.
* Measured once on one author's own hub (2026-11-08), always-loaded rules before and after layered loading. One machine, not a benchmark: your numbers will differ. aisync tidy reports your own rule budget and uncited rules.
aisync demo # a throwaway hub with a synthetic two-week journal
aisync init # create ~/.ai-sync (or wherever AISYNC_HOME points)
aisync install-hooks # shows every tool config change as a diff, then asks
aisync watch & # event-driven sync loop (or run `aisync sync` by hand)
What an agent does during a session:
aisync claim -a codex -p api -f app/payments/ -m " SDK upgrade " # 3 = taken
aisync log -a codex -p api -m " SDK 5.0, retries kept "
aisync rule add -a codex --when " changing an API " --do " add a contract test "
aisync release -a codex -p api
Command
What it does
init
create the hub: shared rules, journal, config, local git repo
log
append one event ( dev_log , decision , blocked , unblocked , rule_change , note )
rule add / rule list
any agent adds a shared rule ( --when/--do/--not , --topic , --replaces R-012 ); every tool's copy gets it on the next sync
rule lint / rule rewrite / rule enforcement
rules not in the When/Do/Not shape / rewrite them by ID without losing a fact / which test or hook keeps each rule
rule enforce
say what keeps an existing rule: rule enforce R-012 --enforced-by tests/test_x.py , --judgment-only "<why>" , or --planned "<the check to write>" --size S|M|L for a check that is possible and not written yet. rule enforcement then lists every open one with its next step: an enforcer file that is gone, a plan past its due days (S 7, M 30, L 90), a rule with no plan. A plan's clock only runs: a later date, a larger size or a switch to judgment-only needs --reason and stays on record
tidy
rules clerk: likely duplicates, rules nobody cited lately, core layer over budget; proposals only, you tick them
rulecheck
prove a rules cleanup lost no hard fact (paths, numbers, commands, IDs)
instinct
optional habit list grown from past mistakes, injected into every session
gate
push-time test gate: gate check runs ./check.sh --fast on a commit; the git pre-push hook calls gate pre-push (opt-in, see below)
web-inbox
import web-Claude events from the web-inbox branch now ( --no-fetch uses the last fetched copy)
guard
Claude Code hook: one session per repo; denies an edit when another session holds the repo (opt-in, see below)
lease
who holds which repo ( lease status ), or free one by hand ( lease release --key )
wt
a session's own git worktree: wt start opens
[truncated]
A rules file grows until every session pays for it and nobody reads it. 0.2.0 treats a rule like an API:
When / Do / Not. Each rule is one line with a stable ID: [R-087] When: <trigger>. Do: <action>. Not: <forbidden>.
The why goes to the journal, not the rule. rule_spec = true refuses anything else; rule lint lists misfits;
rule rewrite reshapes old rules by ID and refuses a rewrite that drops a path, number or command.
Layers. Mark a tool copy layer = "core" : it carries core_topics in full and every other topic as one line.
When a prompt or tool call touches a topic's keywords ( [shelf] ), the hook injects that topic once per session.
On the author's own hub this cut the always-loaded rules from 20,673 to 7,876 tokens.
A stable prefix. progress_file moves the live progress table out of the shared page, so the page stays
byte-identical and prompt caches keep hitting.
A clerk, not a janitor. aisync tidy proposes (duplicates, uncited rules, budget overruns) and never edits;
a replaced rule moves to rules-archive.md with its ID, nothing is deleted.
Any agent. Three doors: the AGENTS.md page, the CLI, and aisync mcp (tools: rules, rule_add, log, claim,
release, news, status, tidy). The core stays standard-library only; the MCP SDK is the optional aisync-cli[mcp] extra.
Step through it at your own pace (play, pause, ← →)
A sync cycle is harvest (new git commits in watched repos become journal events, attributed by
their Agent: trailer) → rules (new entries in repos you list in rule_sources ) → distribute
(3-way sync of the rules block into each tool file) → render (progress page) → flush (commit the
hub, optional push). Each step is isolated: one failure never blocks the others.
The rules block is synced 3-way. If only the truth changed, copies are overwritten (with a backup).
If one copy was edited and nobody else changed anything, the edit is adopted everywhere. If both
sides changed, nothing is overwritten: it becomes a conflict for you to resolve.
Reliability and observability: timeouts and retries with backoff on every git call, failure
isolation per step and per project, auto-pause after fail_threshold failures in a row with an
ALERT.md and a desktop notification, a per-cycle run log ( state/runs.jsonl ), hook call stats and
aisync status for all of it.
~/.ai-sync/config.toml (set AISYNC_HOME to put the hub anywhere):
roster = [ " claude-code " , " codex " , " cursor " ] # tools `report` expects to hear from
scan_dirs = [ "

[truncated]
