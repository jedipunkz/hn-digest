---
source: "https://github.com/vkuprin/grep-vs-serena-vs-semble"
hn_url: "https://news.ycombinator.com/item?id=50822887"
title: "Show HN: I Benchmarked Grep vs. Serena vs. Semble for Claude Code"
article_title: "GitHub - vkuprin/grep-vs-serena-vs-semble: Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex. · GitHub"
image: "https://opengraph.githubassets.com/e985a4b8f359d964a8bd949c2a7a390c2de50c476b615284ea783b3ab618e5d1/vkuprin/grep-vs-serena-vs-semble"
author: "vkuprin"
captured_at: "2026-12-09T14:20:57Z"
capture_tool: "hn-digest"
hn_id: 50822887
score: 1
comments: 0
posted_at: "2026-12-09T14:19:14Z"
tags:
  - hacker-news
---

# Show HN: I Benchmarked Grep vs. Serena vs. Semble for Claude Code

- HN: [50822887](https://news.ycombinator.com/item?id=50822887)
- Source: [github.com](https://github.com/vkuprin/grep-vs-serena-vs-semble)
- Score: 1
- Comments: 0
- Posted: 2026-12-09T14:19:14Z

## Translation

Title: Show HN: I Benchmarked Grep vs. Serena vs. Semble for Claude Code
Article title: GitHub - vkuprin/grep-vs-serena-vs-semble: Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex. · GitHub
Description: Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex. - vkuprin/grep-vs-serena-vs-semble
HN text: I benchmarked grep vs. Serena vs. Semble vs. Serena + Semble (so 4 different cases). And simple grep is just as good or better, with no extra overengineerred solution. I was very surprised by that; I even redid my benchmarks multiple times to be sure. Wow, but yeah, these tools might be useful for some, but plain grep seems better on the graphs. I might try with, like, a vector database connection. What's your take? Do you prefer any code search apps, or do you just do direct Claude Code or Codex etc and are happy?

Article text:
GitHub - vkuprin/grep-vs-serena-vs-semble: Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex. · GitHub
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
vkuprin
grep-vs-serena-vs-semble Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex.
Readme MIT license Security policy
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
48 Commits 48 Commits Folders and files
.agents/ plugins .agents/ plugins .claude-plugin .claude-plugin .github .github bench bench docs docs evals evals plugins/ local-code-navigator plugins/ local-code-navigator tests tests .gitignore .gitignore BENCHMARKS.md BENCHMARKS.md CHANGELOG.md CHANGELOG.md COMPATIBILITY.md COMPATIBILITY.md LICENSE LICENSE README.md README.md ROADMAP.md ROADMAP.md SECURITY.md SECURITY.md View all files Repository files navigation
Does a coding agent find the right code better with plain grep, with
Serena (symbols and references), with
Semble (search by meaning), or with both? This repo
measures it, and ships the plugin that started the question: Local Code Navigator , which
adds both servers to Claude Code and Codex with a short rule for when to use them.
The plugin is mine. The question I care about: does it help an agent find the right code in a
big project, and is the pair better than each tool alone? I measured it on two codebases,
and the short answer is no. With grep alone the agent found the right code almost every
time. Serena found as much, but gave every line number one too low. Semble found less. And
when the agent could choose, it almost never picked them.
A hard TypeScript set. 15 questions about Outline
(2,494 TypeScript files), built so a careful grep is likely to get them wrong: calls of one
method among many methods with the same name, uses through renamed imports and re-exports,
indirect subclasses, overrides. The answers come from the TypeScript compiler itself.
An easier Python set. 18 questions about Saleor
(4,378 Python files): code described in words that are not in it, every real caller, call
chains, and what must change when a function changes.
3 runs per question. In the "no grep" setups the agent has no Bash, Grep or Glob, so it has
to find code through the MCP tools.
"Found" counts a site when its line number is off by 1. "Exact" needs every line exact. A
script checks every answer against a verified answer and look-alike decoys. Questions the
model could answer with no tools were dropped first.
Serena finds the right code, with the wrong line numbers. It counts lines from 0, and
the agent copies the numbers. All 35 runs of Serena with symbol tools that missed the exact
line (12 Python, 23 TypeScript) named the right sites, each one line early. Serena with its
own search also missed one site once. If you use it, add 1.
Semble finds similar code, not every use. It missed real call sites, uses through
renamed imports, and overriding methods. On TypeScript it took 26 s and about 256,000
input tokens per run, against 8 s and 54,000 for grep.
Grep missed once. One TypeScript run left out one call site, out of 45.
The agent does not choose them. With the tools next to grep it called them in 1 of 45
TypeScript runs and 0 of 216 Python runs. With every tool schema loaded up front instead
of on demand: 4 of 45 and 7 of 216, at about 2.2 to 2.4x the input tokens.
The benchmark found the problem, so I used it to fix it. The plugin's guidance already said
"Serena locations are 0-based, add 1", but the agent mostly ignored it. A hook that repeats
that sentence right after every Serena call fixed it:
The held-out set was 8 new questions written before the fix and not looked at while tuning
it. Version 2.1.0 of the plugin ships the reminder.
The same TypeScript set with claude-haiku-5-5 instead of claude-sonnet-5-5 , to see whether
the tools help when the model is weaker. Right code found, of 45: grep only 44, Serena without
grep (with the fix) 43, Semble without grep 22, my plugin with free choice 44. Grep was still
at the ceiling. The one difference: with free choice, haiku called the tools in 17 of 45 runs,
where sonnet called them in 1, and its Serena answers had exact lines in 13 of 13.
The questions were written with the help of AI agents, checked against the compiler, the
corpus and with scripts, and reviewed by me, with every expected answer and 15 transcripts read. Full transcripts of every run on the public codebases:
navigation-traces-2026-12.tar.gz .
Full protocol, results, intervals and limits: BENCHMARKS.md .
Not to find more code: grep found almost everything. If you do use Serena, the plugin now
makes the agent report its line numbers correctly. Measure it on your own code first, the
harness is below.
You need uv on your PATH .
The first start downloads the pinned packages and a 32 MB embedding model.
claude plugin marketplace add vkuprin/grep-vs-serena-vs-semble
claude plugin install local-code-navigator@vkuprin-tools --scope user
Then run /reload-plugins , and check it with /mcp .
codex plugin marketplace add vkuprin/grep-vs-serena-vs-semble
codex plugin add local-code-navigator@vkuprin-tools
Then start a new thread.
If you already added Serena or Semble by hand, remove them first, so the tools are not
loaded twice: claude mcp remove serena , claude mcp remove semble , or the same with
codex mcp remove .
claude plugin marketplace update vkuprin-tools
claude plugin update local-code-navigator@vkuprin-tools --scope user
codex plugin marketplace upgrade vkuprin-tools
codex plugin add local-code-navigator@vkuprin-tools
Uninstall:
claude plugin uninstall local-code-navigator@vkuprin-tools --scope user
codex plugin remove local-code-navigator@vkuprin-tools
Claude Code deletes the plugin's data folder on uninstall, unless you pass --keep-data .
Codex and Semble can leave package, model and index caches in the usual cache folders.
Version 1.1.0 renamed the plugin from serena-semble . Remove the old one first:
claude plugin uninstall serena-semble@vkuprin-tools --scope user
claude plugin marketplace update vkuprin-tools
claude plugin install local-code-navigator@vkuprin-tools --scope user
What it adds
Question
First tool to use
Where is behaviour like this implemented?
Semble
What is this symbol, and who calls it?
Serena
Where does this exact string occur?
built-in search
What does this file do?
built-in file reading
A hook reminds the agent of this table once per session. It never blocks by default. Set
LCN_ROUTING_HOOK=off to silence it, or LCN_ROUTING_HOOK=block to enforce it. In block
mode, put MCP_FALLBACK=1 in front of a shell command to let it through.
The benchmark is the more useful part of this repo. It runs the same questions 3 ways:
with your MCP setup, with the tool's own defaults, and with no MCP. Then it compares input
tokens, correct answers, tool calls and cost.
The middle setup is the one people skip, and the one that matters. Beating "no tools" is
easy. Beating the tool's own defaults is the real claim.
bench/ : the current version. It runs on
Harbor , one Docker container per run, and
scores every answer with a script. The navigation run is make_tasks.py --set nav ;
commands are in BENCHMARKS.md .
tests/routing_eval.py : the August version, with
claude -p --bare . How it works, and the mistakes it made: evals/README.md .
Server
Pinned
Reports itself as
Serena
serena-agent==2.1.0 , started with --agent-interface tools
2.1.0
Semble
semble[mcp]==0.9.0
0.9.0
Both servers run locally on Python 3.12. No credentials are bundled.
Claude Code keeps the model and the index in the plugin's data folder. Codex uses the
usual cache folders.
Each session starts its own Serena process and language server. On a large TypeScript
repo that once took about 856 MB.
The Semble launcher locks index writes through a private Semble API. That API has
changed twice, so the pin matters, and CI checks it every week.
What is tested, and what is only expected to work: COMPATIBILITY.md .
None of these need credentials.
uv run --python 3.12 --script tests/parse_config.py
uv run --python 3.12 --script tests/semble_api_contract.py
python3 tests/mcp_contract.py # add --skip-search to skip the index build
python3 tests/hook_contract.py
python3 tests/concurrent_index.py --procs 4 --trials 1
claude plugin validate plugins/local-code-navigator --strict
claude plugin validate . --strict
CI runs them on Ubuntu and macOS, and once a week, because upstream releases are what
break the pins.
MIT . Serena and Semble have their own licenses.
Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex.
Readme MIT license Security policy
Security policy Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex. - vkuprin/grep-vs-serena-vs-semble

I benchmarked grep vs. Serena vs. Semble vs. Serena + Semble (so 4 different cases). And simple grep is just as good or better, with no extra overengineerred solution. I was very surprised by that; I even redid my benchmarks multiple times to be sure. Wow, but yeah, these tools might be useful for some, but plain grep seems better on the graphs. I might try with, like, a vector database connection. What's your take? Do you prefer any code search apps, or do you just do direct Claude Code or Codex etc and are happy?

GitHub - vkuprin/grep-vs-serena-vs-semble: Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex. · GitHub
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
vkuprin
grep-vs-serena-vs-semble Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex.
Readme MIT license Security policy
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
48 Commits 48 Commits Folders and files
.agents/ plugins .agents/ plugins .claude-plugin .claude-plugin .github .github bench bench docs docs evals evals plugins/ local-code-navigator plugins/ local-code-navigator tests tests .gitignore .gitignore BENCHMARKS.md BENCHMARKS.md CHANGELOG.md CHANGELOG.md COMPATIBILITY.md COMPATIBILITY.md LICENSE LICENSE README.md README.md ROADMAP.md ROADMAP.md SECURITY.md SECURITY.md View all files Repository files navigation
Does a coding agent find the right code better with plain grep, with
Serena (symbols and references), with
Semble (search by meaning), or with both? This repo
measures it, and ships the plugin that started the question: Local Code Navigator , which
adds both servers to Claude Code and Codex with a short rule for when to use them.
The plugin is mine. The question I care about: does it help an agent find the right code in a
big project, and is the pair better than each tool alone? I measured it on two codebases,
and the short answer is no. With grep alone the agent found the right code almost every
time. Serena found as much, but gave every line number one too low. Semble found less. And
when the agent could choose, it almost never picked them.
A hard TypeScript set. 15 questions about Outline
(2,494 TypeScript files), built so a careful grep is likely to get them wrong: calls of one
method among many methods with the same name, uses through renamed imports and re-exports,
indirect subclasses, overrides. The answers come from the TypeScript compiler itself.
An easier Python set. 18 questions about Saleor
(4,378 Python files): code described in words that are not in it, every real caller, call
chains, and what must change when a function changes.
3 runs per question. In the "no grep" setups the agent has no Bash, Grep or Glob, so it has
to find code through the MCP tools.
"Found" counts a site when its line number is off by 1. "Exact" needs every line exact. A
script checks every answer against a verified answer and look-alike decoys. Questions the
model could answer with no tools were dropped first.
Serena finds the right code, with the wrong line numbers. It counts lines from 0, and
the agent copies the numbers. All 35 runs of Serena with symbol tools that missed the exact
line (12 Python, 23 TypeScript) named the right sites, each one line early. Serena with its
own search also missed one site once. If you use it, add 1.
Semble finds similar code, not every use. It missed real call sites, uses through
renamed imports, and overriding methods. On TypeScript it took 26 s and about 256,000
input tokens per run, against 8 s and 54,000 for grep.
Grep missed once. One TypeScript run left out one call site, out of 45.
The agent does not choose them. With the tools next to grep it called them in 1 of 45
TypeScript runs and 0 of 216 Python runs. With every tool schema loaded up front instead
of on demand: 4 of 45 and 7 of 216, at about 2.2 to 2.4x the input tokens.
The benchmark found the problem, so I used it to fix it. The plugin's guidance already said
"Serena locations are 0-based, add 1", but the agent mostly ignored it. A hook that repeats
that sentence right after every Serena call fixed it:
The held-out set was 8 new questions written before the fix and not looked at while tuning
it. Version 2.1.0 of the plugin ships the reminder.
The same TypeScript set with claude-haiku-5-5 instead of claude-sonnet-5-5 , to see whether
the tools help when the model is weaker. Right code found, of 45: grep only 44, Serena without
grep (with the fix) 43, Semble without grep 22, my plugin with free choice 44. Grep was still
at the ceiling. The one difference: with free choice, haiku called the tools in 17 of 45 runs,
where sonnet called them in 1, and its Serena answers had exact lines in 13 of 13.
The questions were written with the help of AI agents, checked against the compiler, the
corpus and with scripts, and reviewed by me, with every expected answer and 15 transcripts read. Full transcripts of every run on the public codebases:
navigation-traces-2026-12.tar.gz .
Full protocol, results, intervals and limits: BENCHMARKS.md .
Not to find more code: grep found almost everything. If you do use Serena, the plugin now
makes the agent report its line numbers correctly. Measure it on your own code first, the
harness is below.
You need uv on your PATH .
The first start downloads the pinned packages and a 32 MB embedding model.
claude plugin marketplace add vkuprin/grep-vs-serena-vs-semble
claude plugin install local-code-navigator@vkuprin-tools --scope user
Then run /reload-plugins , and check it with /mcp .
codex plugin marketplace add vkuprin/grep-vs-serena-vs-semble
codex plugin add local-code-navigator@vkuprin-tools
Then start a new thread.
If you already added Serena or Semble by hand, remove them first, so the tools are not
loaded twice: claude mcp remove serena , claude mcp remove semble , or the same with
codex mcp remove .
claude plugin marketplace update vkuprin-tools
claude plugin update local-code-navigator@vkuprin-tools --scope user
codex plugin marketplace upgrade vkuprin-tools
codex plugin add local-code-navigator@vkuprin-tools
Uninstall:
claude plugin uninstall local-code-navigator@vkuprin-tools --scope user
codex plugin remove local-code-navigator@vkuprin-tools
Claude Code deletes the plugin's data folder on uninstall, unless you pass --keep-data .
Codex and Semble can leave package, model and index caches in the usual cache folders.
Version 1.1.0 renamed the plugin from serena-semble . Remove the old one first:
claude plugin uninstall serena-semble@vkuprin-tools --scope user
claude plugin marketplace update vkuprin-tools
claude plugin install local-code-navigator@vkuprin-tools --scope user
What it adds
Question
First tool to use
Where is behaviour like this implemented?
Semble
What is this symbol, and who calls it?
Serena
Where does this exact string occur?
built-in search
What does this file do?
built-in file reading
A hook reminds the agent of this table once per session. It never blocks by default. Set
LCN_ROUTING_HOOK=off to silence it, or LCN_ROUTING_HOOK=block to enforce it. In block
mode, put MCP_FALLBACK=1 in front of a shell command to let it through.
The benchmark is the more useful part of this repo. It runs the same questions 3 ways:
with your MCP setup, with the tool's own defaults, and with no MCP. Then it compares input
tokens, correct answers, tool calls and cost.
The middle setup is the one people skip, and the one that matters. Beating "no tools" is
easy. Beating the tool's own defaults is the real claim.
bench/ : the current version. It runs on
Harbor , one Docker container per run, and
scores every answer with a script. The navigation run is make_tasks.py --set nav ;
commands are in BENCHMARKS.md .
tests/routing_eval.py : the August version, with
claude -p --bare . How it works, and the mistakes it made: evals/README.md .
Server
Pinned
Reports itself as
Serena
serena-agent==2.1.0 , started with --agent-interface tools
2.1.0
Semble
semble[mcp]==0.9.0
0.9.0
Both servers run locally on Python 3.12. No credentials are bundled.
Claude Code keeps the model and the index in the plugin's data folder. Codex uses the
usual cache folders.
Each session starts its own Serena process and language server. On a large TypeScript
repo that once took about 856 MB.
The Semble launcher locks index writes through a private Semble API. That API has
changed twice, so the pin matters, and CI checks it every week.
What is tested, and what is only expected to work: COMPATIBILITY.md .
None of these need credentials.
uv run --python 3.12 --script tests/parse_config.py
uv run --python 3.12 --script tests/semble_api_contract.py
python3 tests/mcp_contract.py # add --skip-search to skip the index build
python3 tests/hook_contract.py
python3 tests/concurrent_index.py --procs 4 --trials 1
claude plugin validate plugins/local-code-navigator --strict
claude plugin validate . --strict
CI runs them on Ubuntu and macOS, and once a week, because upstream releases are what
break the pins.
MIT . Serena and Semble have their own licenses.
Does a coding agent find code better with grep, Serena, Semble, or both? Benchmarks on Saleor and Outline, plus the Local Code Navigator plugin for Claude Code and Codex.
Readme MIT license Security policy
Security policy Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
