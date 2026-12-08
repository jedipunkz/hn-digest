---
source: "https://github.com/EpicWise/session-atlas"
hn_url: "https://news.ycombinator.com/item?id=50809333"
title: "Session Atlas – see what your Claude Code sessions produced"
article_title: "GitHub - EpicWise/session-atlas: Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser. · GitHub"
image: "https://opengraph.githubassets.com/ee9541d1e0df8b24e65932ea7e09095212cc75de3739897c47ada5899851bc4b/EpicWise/session-atlas"
author: "ankitvermahq"
captured_at: "2026-12-08T15:23:23Z"
capture_tool: "hn-digest"
hn_id: 50809333
score: 1
comments: 0
posted_at: "2026-12-08T15:09:47Z"
tags:
  - hacker-news
---

# Session Atlas – see what your Claude Code sessions produced

- HN: [50809333](https://news.ycombinator.com/item?id=50809333)
- Source: [github.com](https://github.com/EpicWise/session-atlas)
- Score: 1
- Comments: 0
- Posted: 2026-12-08T15:09:47Z

## Translation

Title: Session Atlas – see what your Claude Code sessions produced
Article title: GitHub - EpicWise/session-atlas: Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser. · GitHub
Description: Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser. - EpicWise/session-atlas

Article text:
GitHub - EpicWise/session-atlas: Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser. · GitHub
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
EpicWise
session-atlas Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
20 Commits 20 Commits Folders and files
.github .github bin bin docs docs src src test test .gitignore .gitignore .releaserc.json .releaserc.json CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md package-lock.json package-lock.json package.json package.json tailwind.config.js tailwind.config.js View all files Repository files navigation
See what your AI coding sessions actually produced. Session Atlas reads your Claude Code transcripts, groups
hundreds of sessions into the ideas they were really about, shows which work returned the most for what it cost, and
lets you search, read and continue any session. Everything runs on your machine; nothing leaves it.
Demo data: 412 sessions grouped into 7 ideas, then coloured by token yield.
Requires Node 22.14+ and Claude Code. MIT licensed. Run the tests with npm test .
npm install
npm run build # Tailwind CSS + scan + graph → ./session-atlas.html
node bin/atlas.js --open # rebuild and open
node bin/atlas.js --archive # first copy transcripts to ~/.session-atlas/archive (kept past the 30-day cleanup)
node bin/atlas.js serve --open # local server: full transcripts, subagent conversations, live updates
With serve , each session page can also continue the session:
Open in Terminal runs claude --resume <id> in a new Terminal window (macOS; elsewhere it copies the command).
The message box continues the session through the Claude Agent SDK. Replies stream in, and every permission prompt
shows as an Allow once / Allow for this session / Deny card. Nothing skips the prompts.
Edit & retry (on hover over any earlier message of yours) rewrites that message and continues from there in a copy
of the session; the original stays as it is.
A session written to in the last 2 minutes may still be open in a terminal, so messages and Terminal resumes go to a
copy ( --fork-session ). Two processes never write the same transcript.
Each message re-sends the session's context, so it costs about what the same message would cost in the terminal.
serve binds to 127.0.0.1 only. API calls need a token that changes on every start and is embedded in the page,
requests whose Host header isn't local are refused, and POSTs from another origin are refused.
Options: --projects <dir> (default ~/.claude/projects ), --out <file> , --archive-dir <dir> .
src/scan.js reads transcripts, rolls subagents into their parent session, and maps worktree file paths back to <repo>:<path> .
It picks up *decisions*.tsv logs next to your projects.
src/graph.js builds a graphology graph of sessions ↔ tickets, branches, files, PRs and title words.
It weights each shared entity by rarity, projects the graph onto sessions, and runs Louvain to find idea clusters.
It also computes the resume queue, idea stages and token yield.
Token yield ( src/pricing.js , src/github.js ): each response's tokens are counted once and priced per model at
Anthropic API rates (override in ~/.session-atlas/pricing.json ). Useful work is files edited + commits + PRs, with
merges checked through your gh login (cached an hour; skip with --no-gh ). Yield = work ÷ cost, relative to your
median, or a real break-even if you set what one unit of work is worth.
Speed: parsed sessions are cached in ~/.session-atlas/cache/ and only changed transcripts are re-read, so a
warm start takes well under a second (the first run reads everything). The cache holds conversation text for search,
like the transcripts themselves, and never leaves your machine; delete the folder to rebuild it.
Links between sessions: a ticket links sessions only when you typed it or it's in a branch name. Tickets Claude
merely mentions are kept as mentions, used for matching decisions and for search.
src/render.js + src/client.js write one self-contained HTML file styled with Tailwind (palette: Crail, Cloudy, Pampas, White).
src/transcript.js + src/server.js read a conversation on demand (prompts, replies, tool calls with results,
subagents linked to the call that spawned them) and stream a "changed" event while a session is still being written.
src/chat.js runs a message through the Agent SDK ( resume , forkSession , resumeSessionAt , canUseTool ).
session-atlas.graph.json is the full graph export, for reuse elsewhere.
The page shows the running version next to the title ( * means local changes); it links to that release's notes.
Refresh (with serve ) restarts Session Atlas in place, in the same terminal, so new code, UI and styles load and
every session is re-scanned. It needs Node's process.execve (Node 23.11+); on older Node it re-scans without restarting.
When GitHub has a newer release, an Update notice shows its notes. On a clean checkout of main , Update & restart
runs git pull --ff-only (and npm ci if dependencies changed), then refreshes. The check only asks GitHub for this
repository's latest release; turn it off with --no-update-check .
Releases are automatic. Every merge to main runs semantic-release in GitHub
Actions ( .github/workflows/release.yml ). It reads the Conventional Commit
messages since the last tag (pull requests are squash-merged, so that's each PR's title) and:
It tags vX.Y.Z and publishes a GitHub Release with the notes. Nothing is pushed back to main and nothing is
published to npm; the Releases page is the changelog. The app reads
its version from the latest tag. Preview the next release locally with GITHUB_TOKEN=$(gh auth token) npm run release:dry .
Found a bug or have an idea? Open an issue .
main is protected: every change goes through a pull request, and the tests must pass before it can merge.
See CONTRIBUTING.md .
Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser. - EpicWise/session-atlas

GitHub - EpicWise/session-atlas: Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser. · GitHub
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
EpicWise
session-atlas Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
20 Commits 20 Commits Folders and files
.github .github bin bin docs docs src src test test .gitignore .gitignore .releaserc.json .releaserc.json CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md package-lock.json package-lock.json package.json package.json tailwind.config.js tailwind.config.js View all files Repository files navigation
See what your AI coding sessions actually produced. Session Atlas reads your Claude Code transcripts, groups
hundreds of sessions into the ideas they were really about, shows which work returned the most for what it cost, and
lets you search, read and continue any session. Everything runs on your machine; nothing leaves it.
Demo data: 412 sessions grouped into 7 ideas, then coloured by token yield.
Requires Node 22.14+ and Claude Code. MIT licensed. Run the tests with npm test .
npm install
npm run build # Tailwind CSS + scan + graph → ./session-atlas.html
node bin/atlas.js --open # rebuild and open
node bin/atlas.js --archive # first copy transcripts to ~/.session-atlas/archive (kept past the 30-day cleanup)
node bin/atlas.js serve --open # local server: full transcripts, subagent conversations, live updates
With serve , each session page can also continue the session:
Open in Terminal runs claude --resume <id> in a new Terminal window (macOS; elsewhere it copies the command).
The message box continues the session through the Claude Agent SDK. Replies stream in, and every permission prompt
shows as an Allow once / Allow for this session / Deny card. Nothing skips the prompts.
Edit & retry (on hover over any earlier message of yours) rewrites that message and continues from there in a copy
of the session; the original stays as it is.
A session written to in the last 2 minutes may still be open in a terminal, so messages and Terminal resumes go to a
copy ( --fork-session ). Two processes never write the same transcript.
Each message re-sends the session's context, so it costs about what the same message would cost in the terminal.
serve binds to 127.0.0.1 only. API calls need a token that changes on every start and is embedded in the page,
requests whose Host header isn't local are refused, and POSTs from another origin are refused.
Options: --projects <dir> (default ~/.claude/projects ), --out <file> , --archive-dir <dir> .
src/scan.js reads transcripts, rolls subagents into their parent session, and maps worktree file paths back to <repo>:<path> .
It picks up *decisions*.tsv logs next to your projects.
src/graph.js builds a graphology graph of sessions ↔ tickets, branches, files, PRs and title words.
It weights each shared entity by rarity, projects the graph onto sessions, and runs Louvain to find idea clusters.
It also computes the resume queue, idea stages and token yield.
Token yield ( src/pricing.js , src/github.js ): each response's tokens are counted once and priced per model at
Anthropic API rates (override in ~/.session-atlas/pricing.json ). Useful work is files edited + commits + PRs, with
merges checked through your gh login (cached an hour; skip with --no-gh ). Yield = work ÷ cost, relative to your
median, or a real break-even if you set what one unit of work is worth.
Speed: parsed sessions are cached in ~/.session-atlas/cache/ and only changed transcripts are re-read, so a
warm start takes well under a second (the first run reads everything). The cache holds conversation text for search,
like the transcripts themselves, and never leaves your machine; delete the folder to rebuild it.
Links between sessions: a ticket links sessions only when you typed it or it's in a branch name. Tickets Claude
merely mentions are kept as mentions, used for matching decisions and for search.
src/render.js + src/client.js write one self-contained HTML file styled with Tailwind (palette: Crail, Cloudy, Pampas, White).
src/transcript.js + src/server.js read a conversation on demand (prompts, replies, tool calls with results,
subagents linked to the call that spawned them) and stream a "changed" event while a session is still being written.
src/chat.js runs a message through the Agent SDK ( resume , forkSession , resumeSessionAt , canUseTool ).
session-atlas.graph.json is the full graph export, for reuse elsewhere.
The page shows the running version next to the title ( * means local changes); it links to that release's notes.
Refresh (with serve ) restarts Session Atlas in place, in the same terminal, so new code, UI and styles load and
every session is re-scanned. It needs Node's process.execve (Node 23.11+); on older Node it re-scans without restarting.
When GitHub has a newer release, an Update notice shows its notes. On a clean checkout of main , Update & restart
runs git pull --ff-only (and npm ci if dependencies changed), then refreshes. The check only asks GitHub for this
repository's latest release; turn it off with --no-update-check .
Releases are automatic. Every merge to main runs semantic-release in GitHub
Actions ( .github/workflows/release.yml ). It reads the Conventional Commit
messages since the last tag (pull requests are squash-merged, so that's each PR's title) and:
It tags vX.Y.Z and publishes a GitHub Release with the notes. Nothing is pushed back to main and nothing is
published to npm; the Releases page is the changelog. The app reads
its version from the latest tag. Preview the next release locally with GITHUB_TOKEN=$(gh auth token) npm run release:dry .
Found a bug or have an idea? Open an issue .
main is protected: every change goes through a pull request, and the tests must pass before it can merge.
See CONTRIBUTING.md .
Local-only dashboard and idea graph over your Claude Code sessions: resume queue, idea pipeline, transcripts, and continue sessions from the browser.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
