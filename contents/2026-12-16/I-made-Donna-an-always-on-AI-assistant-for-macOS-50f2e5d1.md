---
source: "https://github.com/mihir-chauhan/Donna"
hn_url: "https://news.ycombinator.com/item?id=50922216"
title: "I made Donna: an always-on AI assistant for macOS"
article_title: "GitHub - mihir-chauhan/Donna: Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK) · GitHub"
image: "https://opengraph.githubassets.com/af74daa7b7a63ad3f87193d6a101b559d20ab8c3fd822958b72a02c5a9ce790f/mihir-chauhan/Donna"
author: "chauhanm"
captured_at: "2026-12-16T17:48:33Z"
capture_tool: "hn-digest"
hn_id: 50922216
score: 1
comments: 0
posted_at: "2026-12-16T16:51:41Z"
tags:
  - hacker-news
---

# I made Donna: an always-on AI assistant for macOS

- HN: [50922216](https://news.ycombinator.com/item?id=50922216)
- Source: [github.com](https://github.com/mihir-chauhan/Donna)
- Score: 1
- Comments: 0
- Posted: 2026-12-16T16:51:41Z

## Translation

Title: I made Donna: an always-on AI assistant for macOS
Article title: GitHub - mihir-chauhan/Donna: Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK) · GitHub
Description: Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK) - mihir-chauhan/Donna

Article text:
GitHub - mihir-chauhan/Donna: Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK) · GitHub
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
mihir-chauhan
Donna Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK)
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
54 Commits 54 Commits Folders and files
.githooks .githooks .github .github JobFinder JobFinder ajap ajap asset asset bakeoff bakeoff claude claude config config docs docs donna donna evals evals extension extension launchd launchd scripts scripts tests tests .env.example .env.example .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md bootstrap.sh bootstrap.sh install.sh install.sh main.py main.py requirements.txt requirements.txt View all files Repository files navigation
A co-founder that lives in your iMessage.
Donna runs on a Mac that stays on. She keeps your calendar, inbox and
deadlines moving, runs a crew of Claude Code agents in the background,
and texts you first when something needs you.
Quick start ·
Features ·
Architecture ·
Configuration ·
Docs ·
Roadmap
A lot of people have been obsessing over having a Jarvis that does things
for you 24/7 without you even asking. I kept trying different tools, and
none of them did what they claimed. So I built Donna.
She lives in the iMessage thread you already use all day, remembers what
you told her last month, and handles the small stuff before you think of
it. Every 20 minutes she checks your mail, calendar, school and running
work, and every few hours she does the prep that's due: reply drafts,
meeting notes, a review plan before an exam. Anything bigger than a text
becomes a Claude Code agent that works in the background and reports back
when it's done. She asks before she spends money or messages anyone other
than you. The rest she just handles.
You don't configure her, you tell her. Say "stop asking me to confirm
calendar holds" once and it's saved to her preferences as a standing
rule, pinned to her replies. She picks up how you text, who the
people in your life are and how you like things done, so the more you use
her, the better she understands you.
Under the hood, every incoming text (or burst of texts) is one Claude
Agent SDK turn on your own Claude Code login, with your profile, long-term
memory, a texting style learned from you, and tools for calendar, mail,
school, location and files. She can work for one person or a few, each
with their own 1:1 chat, memory and workspace. Nothing about any
particular person is in the code: who she works for is configuration that
a setup wizard writes on your machine.
🌅 Handles things before you ask
A 20-minute loop checks your mail, calendar, deadlines and her own running
agents, nudges a stalled one and restarts it if it stays stuck. Every few hours (sooner when
important mail lands) she does the prep that's due: reply drafts for
important emails, a one-page brief for tomorrow's meetings, a review plan
for exams in the next week, a checklist for deadlines in 48 hours. At 8:00 she sends a short briefing plus a detailed PDF, and quiet
hours hold everything that can wait.
📅 Calendar and mail
Outlook / Microsoft 365 (Microsoft Graph) or Google Calendar (OAuth, or a
read-only ICS link). Reads mail, writes drafts and replies, creates and
moves events. Sending mail and spending money always wait for your "yes".
🎓 School
Brightspace (D2L) through SSO and a headless browser: courses, due dates,
announcements, grades, syllabi and course files. The loop watches the
next week's deadlines for you.
📞 Calls when it matters
Reminders you mark important ring as FaceTime Audio calls, and she keeps
calling until you pick up or text "got it" (for up to 3 hours by default).
She also calls when you say "call me" and answers when you call her. Local
voice (Kokoro) and a small Swift helper for listening.
🛠️ A first mate for a crew of agents
"Build me…", "research…", "make slides…" each become a Claude Code agent
in its own folder, up to five at once, and work on an existing repo gets
its own git worktree (isolation ideas borrowed from the open-source
Firstmate project). They report progress, ask when blocked and text the
result with files attached. Stalled tasks get restarted and failed ones
retried. Donna's own code deploys only after an independent QA agent and
a reviewer pass it (an emergency skip exists, and its reason goes into the
PR); tasks on other repos are told to use the same gate.
🔁 Picks up new tools on her own
Reels you send her land in an insights file for the project they help,
and the next agent on that project reads it first. Once a day an agent
tests the queued finds against something real and builds what holds up,
her own code included. If her Instagram is on, she also browses her own
feed, and a new ability worth adding starts a self-upgrade task (at most
one a day). Her code ships through donna deploy , which refuses a change
without a passed QA and review gate (except a logged emergency skip).
📲 Send her reels
Give her her own (private) Instagram account and DM her reels, posts and
ideas. She watches them (two still frames plus a local transcript), files
each find under the project it helps and answers in the DM with the same
brain and tools as on iMessage. Off by default.
💬 Texts like a person
Reads your 1:1 iMessage chat ( chat.db ) and replies through Messages, from
her own Apple ID. Batches bursts of texts into one turn and learns how you
write (length, emoji, punctuation, slang) from your own messages, refining
that style guide every 20 texts so her replies sound like your thread.
🧠 Tell her once
"Remember that…" or "stop doing X" is saved to long-term memory right
away, and when a chat goes quiet a reflection pass folds the rest in:
facts merged, outdated ones replaced. Preferences and never/always rules
are pinned to every reply (newest first, up to 3,500 characters), tasks
you start from chat get the recent chat and the start of each notes file, and she's shown
her recent offers so she doesn't repeat them. Memory is SQLite plus
Markdown notes you can read and edit, per person.
📍 Live local info
Weather (National Weather Service, Open-Meteo), places, opening hours and
directions (Google Maps), and Apple Find My for "near me".
💸 Budget-aware
Tracks the day's Claude usage, sends bulk text work to free hosted models,
and can fail over to Codex when Claude hits a plan limit, with the same
tools and approval hooks.
📦 Moves with you
Text her "package yourself" and everything (memory, chats, tasks, settings,
credentials) goes into one encrypted .donna file you import on a new Mac.
Optional extra: AJAP , a bundled job-application helper
( docs/AJAP.md ).
✱ runs anywhere Claude Code runs; the scheduling uses launchd on macOS.
Donna doesn't wait to be asked. These run on their own (launchd on macOS):
flowchart TB
IM["iMessage<br/>chat.db + Messages"] --> D
FT["FaceTime Audio"] --> D
IG["Instagram DMs<br/>(optional)"] --> D
PR["proactive.py<br/>20-min loop, 8am briefing"] --> D
D["daemon.py<br/>one process, per-person workers"] --> B
P["profile.md"] --> B
S["style guide"] --> B
KB["kb.py<br/>memory: SQLite + notes"] --> B
B["brain.py<br/>one Claude Agent SDK turn<br/>per message burst"] --> CAP
B --> T
CAP["capabilities.py<br/>calendar, mail, Brightspace,<br/>weather, places, Find My"]
T["tools.py<br/>memory, tasks, approvals,<br/>calls, sign-in"] --> TK
TK["tasks.py<br/>background Claude Code sessions,<br/>own folder + ship gate"] --> OUT
B --> OUT
OUT(["texts, files and calls back to you"])
Loading
Around the core: quiet.py (quiet hours), budget.py + freellm.py
(Claude budget, free models), engine.py + codex_engine.py (Codex
failover), escalate.py + calls.py (reminder escalation, FaceTime),
deploy.py + hotreload.py + shipgate.py (shipping changes to the running
daemon without a restart), and onboard.py + doctor.py (setup). The full
tour, including why the ajap package is bundled, is in
docs/ARCHITECTURE.md .
You need: macOS 13+, Homebrew, Python 3.11+ (3.12 recommended), git, and
Claude Code signed in to
your Claude plan. A spare Apple ID for Donna to text from. Optional:
BlackHole and the Xcode command line tools (calls), ffmpeg, gh, node,
Playwright's Chromium.
git clone < your fork > ~ /src/Donna # anywhere except ~/Donna (that's the workspace root)
cd ~ /src/Donna
./install.sh --dry-run # optional: check deps and walk the wizard, writes nothing
./install.sh # deps, .venv, setup wizard, launch agents
The wizard asks for each person's first name, Contacts name, iMessage handle
and calendar account (Outlook / Microsoft 365, Google or none), timezone and
quiet hours, Brightspace, a default "near me" place, which integrations to
turn on, and API keys (written to .env , never echoed). Then it walks you
through the macOS permissions:
Then connect accounts and start her:
.venv/bin/python -m donna login outlook --person < id > # or: login google / login brightspace
.venv/bin/python -m donna agents install # daemon, proactive loop + briefing, task watcher, supervisor
.venv/bin/python -m donna status # what's running, last turn, connections
Text her from your phone. That's it.
./install.sh is the same as ./bootstrap.sh .
Launch agents come from launchd/*.plist.template with the label prefix
com.donna ( agent_prefix in config.json or DONNA_AGENT_PREFIX ; pick a
different one if another Donna already runs on the Mac).
Everything personal lives in git-ignored files the wizard writes:
{ "version" : 1 , "owner" : " alex " , "people" : [
{ "id" : " alex " , "name" : " Alex " , "contact" : " Alex Rivera " , "calendar" : " outlook " ,
"handles" : [ " +15555550100 " ], "findmy_name" : " Alex Rivera " },
{ "id" : " sam " , "name" : " Sam " , "contact" : " Sam Lee " , "calendar" : " google " }]}
owner is the person the proactive loop, calls, Find My and Instagram
serve. Each person's files live in data/donna/<id>/ and their workspace in
~/Donna/<Name>/ . Every integration can be switched on or off in
config.json ; docs/INTEGRATIONS.md lists what each
one needs and walks through adding a new one.
.
├── donna/ the assistant: daemon, brain, memory, tools, tasks, calls, proactive loop
│ ├── ears/ Swift helper that listens on FaceTime calls
│ ├── watch/ zero-token background-task watcher
│ └── bin/ small helper executables (Codex MCP proxy)
├── ajap/ AJAP job helper; also Donna's iMessage send path and chat.db reader
├── claude/ Claude Code skill (ship-gate) and agents (qa-tester, ship-review

[truncated]

## Original Extract

Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK) - mihir-chauhan/Donna

GitHub - mihir-chauhan/Donna: Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK) · GitHub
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
mihir-chauhan
Donna Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Donna: an always-on personal AI assistant for macOS you text over iMessage (Claude Agent SDK)
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
54 Commits 54 Commits Folders and files
.githooks .githooks .github .github JobFinder JobFinder ajap ajap asset asset bakeoff bakeoff claude claude config config docs docs donna donna evals evals extension extension launchd launchd scripts scripts tests tests .env.example .env.example .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md bootstrap.sh bootstrap.sh install.sh install.sh main.py main.py requirements.txt requirements.txt View all files Repository files navigation
A co-founder that lives in your iMessage.
Donna runs on a Mac that stays on. She keeps your calendar, inbox and
deadlines moving, runs a crew of Claude Code agents in the background,
and texts you first when something needs you.
Quick start ·
Features ·
Architecture ·
Configuration ·
Docs ·
Roadmap
A lot of people have been obsessing over having a Jarvis that does things
for you 24/7 without you even asking. I kept trying different tools, and
none of them did what they claimed. So I built Donna.
She lives in the iMessage thread you already use all day, remembers what
you told her last month, and handles the small stuff before you think of
it. Every 20 minutes she checks your mail, calendar, school and running
work, and every few hours she does the prep that's due: reply drafts,
meeting notes, a review plan before an exam. Anything bigger than a text
becomes a Claude Code agent that works in the background and reports back
when it's done. She asks before she spends money or messages anyone other
than you. The rest she just handles.
You don't configure her, you tell her. Say "stop asking me to confirm
calendar holds" once and it's saved to her preferences as a standing
rule, pinned to her replies. She picks up how you text, who the
people in your life are and how you like things done, so the more you use
her, the better she understands you.
Under the hood, every incoming text (or burst of texts) is one Claude
Agent SDK turn on your own Claude Code login, with your profile, long-term
memory, a texting style learned from you, and tools for calendar, mail,
school, location and files. She can work for one person or a few, each
with their own 1:1 chat, memory and workspace. Nothing about any
particular person is in the code: who she works for is configuration that
a setup wizard writes on your machine.
🌅 Handles things before you ask
A 20-minute loop checks your mail, calendar, deadlines and her own running
agents, nudges a stalled one and restarts it if it stays stuck. Every few hours (sooner when
important mail lands) she does the prep that's due: reply drafts for
important emails, a one-page brief for tomorrow's meetings, a review plan
for exams in the next week, a checklist for deadlines in 48 hours. At 8:00 she sends a short briefing plus a detailed PDF, and quiet
hours hold everything that can wait.
📅 Calendar and mail
Outlook / Microsoft 365 (Microsoft Graph) or Google Calendar (OAuth, or a
read-only ICS link). Reads mail, writes drafts and replies, creates and
moves events. Sending mail and spending money always wait for your "yes".
🎓 School
Brightspace (D2L) through SSO and a headless browser: courses, due dates,
announcements, grades, syllabi and course files. The loop watches the
next week's deadlines for you.
📞 Calls when it matters
Reminders you mark important ring as FaceTime Audio calls, and she keeps
calling until you pick up or text "got it" (for up to 3 hours by default).
She also calls when you say "call me" and answers when you call her. Local
voice (Kokoro) and a small Swift helper for listening.
🛠️ A first mate for a crew of agents
"Build me…", "research…", "make slides…" each become a Claude Code agent
in its own folder, up to five at once, and work on an existing repo gets
its own git worktree (isolation ideas borrowed from the open-source
Firstmate project). They report progress, ask when blocked and text the
result with files attached. Stalled tasks get restarted and failed ones
retried. Donna's own code deploys only after an independent QA agent and
a reviewer pass it (an emergency skip exists, and its reason goes into the
PR); tasks on other repos are told to use the same gate.
🔁 Picks up new tools on her own
Reels you send her land in an insights file for the project they help,
and the next agent on that project reads it first. Once a day an agent
tests the queued finds against something real and builds what holds up,
her own code included. If her Instagram is on, she also browses her own
feed, and a new ability worth adding starts a self-upgrade task (at most
one a day). Her code ships through donna deploy , which refuses a change
without a passed QA and review gate (except a logged emergency skip).
📲 Send her reels
Give her her own (private) Instagram account and DM her reels, posts and
ideas. She watches them (two still frames plus a local transcript), files
each find under the project it helps and answers in the DM with the same
brain and tools as on iMessage. Off by default.
💬 Texts like a person
Reads your 1:1 iMessage chat ( chat.db ) and replies through Messages, from
her own Apple ID. Batches bursts of texts into one turn and learns how you
write (length, emoji, punctuation, slang) from your own messages, refining
that style guide every 20 texts so her replies sound like your thread.
🧠 Tell her once
"Remember that…" or "stop doing X" is saved to long-term memory right
away, and when a chat goes quiet a reflection pass folds the rest in:
facts merged, outdated ones replaced. Preferences and never/always rules
are pinned to every reply (newest first, up to 3,500 characters), tasks
you start from chat get the recent chat and the start of each notes file, and she's shown
her recent offers so she doesn't repeat them. Memory is SQLite plus
Markdown notes you can read and edit, per person.
📍 Live local info
Weather (National Weather Service, Open-Meteo), places, opening hours and
directions (Google Maps), and Apple Find My for "near me".
💸 Budget-aware
Tracks the day's Claude usage, sends bulk text work to free hosted models,
and can fail over to Codex when Claude hits a plan limit, with the same
tools and approval hooks.
📦 Moves with you
Text her "package yourself" and everything (memory, chats, tasks, settings,
credentials) goes into one encrypted .donna file you import on a new Mac.
Optional extra: AJAP , a bundled job-application helper
( docs/AJAP.md ).
✱ runs anywhere Claude Code runs; the scheduling uses launchd on macOS.
Donna doesn't wait to be asked. These run on their own (launchd on macOS):
flowchart TB
IM["iMessage<br/>chat.db + Messages"] --> D
FT["FaceTime Audio"] --> D
IG["Instagram DMs<br/>(optional)"] --> D
PR["proactive.py<br/>20-min loop, 8am briefing"] --> D
D["daemon.py<br/>one process, per-person workers"] --> B
P["profile.md"] --> B
S["style guide"] --> B
KB["kb.py<br/>memory: SQLite + notes"] --> B
B["brain.py<br/>one Claude Agent SDK turn<br/>per message burst"] --> CAP
B --> T
CAP["capabilities.py<br/>calendar, mail, Brightspace,<br/>weather, places, Find My"]
T["tools.py<br/>memory, tasks, approvals,<br/>calls, sign-in"] --> TK
TK["tasks.py<br/>background Claude Code sessions,<br/>own folder + ship gate"] --> OUT
B --> OUT
OUT(["texts, files and calls back to you"])
Loading
Around the core: quiet.py (quiet hours), budget.py + freellm.py
(Claude budget, free models), engine.py + codex_engine.py (Codex
failover), escalate.py + calls.py (reminder escalation, FaceTime),
deploy.py + hotreload.py + shipgate.py (shipping changes to the running
daemon without a restart), and onboard.py + doctor.py (setup). The full
tour, including why the ajap package is bundled, is in
docs/ARCHITECTURE.md .
You need: macOS 13+, Homebrew, Python 3.11+ (3.12 recommended), git, and
Claude Code signed in to
your Claude plan. A spare Apple ID for Donna to text from. Optional:
BlackHole and the Xcode command line tools (calls), ffmpeg, gh, node,
Playwright's Chromium.
git clone < your fork > ~ /src/Donna # anywhere except ~/Donna (that's the workspace root)
cd ~ /src/Donna
./install.sh --dry-run # optional: check deps and walk the wizard, writes nothing
./install.sh # deps, .venv, setup wizard, launch agents
The wizard asks for each person's first name, Contacts name, iMessage handle
and calendar account (Outlook / Microsoft 365, Google or none), timezone and
quiet hours, Brightspace, a default "near me" place, which integrations to
turn on, and API keys (written to .env , never echoed). Then it walks you
through the macOS permissions:
Then connect accounts and start her:
.venv/bin/python -m donna login outlook --person < id > # or: login google / login brightspace
.venv/bin/python -m donna agents install # daemon, proactive loop + briefing, task watcher, supervisor
.venv/bin/python -m donna status # what's running, last turn, connections
Text her from your phone. That's it.
./install.sh is the same as ./bootstrap.sh .
Launch agents come from launchd/*.plist.template with the label prefix
com.donna ( agent_prefix in config.json or DONNA_AGENT_PREFIX ; pick a
different one if another Donna already runs on the Mac).
Everything personal lives in git-ignored files the wizard writes:
{ "version" : 1 , "owner" : " alex " , "people" : [
{ "id" : " alex " , "name" : " Alex " , "contact" : " Alex Rivera " , "calendar" : " outlook " ,
"handles" : [ " +15555550100 " ], "findmy_name" : " Alex Rivera " },
{ "id" : " sam " , "name" : " Sam " , "contact" : " Sam Lee " , "calendar" : " google " }]}
owner is the person the proactive loop, calls, Find My and Instagram
serve. Each person's files live in data/donna/<id>/ and their workspace in
~/Donna/<Name>/ . Every integration can be switched on or off in
config.json ; docs/INTEGRATIONS.md lists what each
one needs and walks through adding a new one.
.
├── donna/ the assistant: daemon, brain, memory, tools, tasks, calls, proactive loop
│ ├── ears/ Swift helper that listens on FaceTime calls
│ ├── watch/ zero-token background-task watcher
│ └── bin/ small helper executables (Codex MCP proxy)
├── ajap/ AJAP job helper; also Donna's iMessage send path and chat.db reader
├── claude/ Claude Code skill (ship-gate) and agents (qa-tester, ship-review

[truncated]
