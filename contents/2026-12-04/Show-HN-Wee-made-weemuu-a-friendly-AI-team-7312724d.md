---
source: "https://github.com/tmlunde/weemuu"
hn_url: "https://news.ycombinator.com/item?id=50760450"
title: "Show HN: Wee made weemuu, a friendly AI team"
article_title: "GitHub - tmlunde/weemuu: A software team of your own. A few AI colleagues on your own server. · GitHub"
image: "https://repository-images.githubusercontent.com/1478520779/8f2c703b-b014-46ab-958a-7af3216e88c1"
author: "tmlunde"
captured_at: "2026-12-04T14:24:54Z"
capture_tool: "hn-digest"
hn_id: 50760450
score: 2
comments: 1
posted_at: "2026-12-04T13:28:54Z"
tags:
  - hacker-news
---

# Show HN: Wee made weemuu, a friendly AI team

- HN: [50760450](https://news.ycombinator.com/item?id=50760450)
- Source: [github.com](https://github.com/tmlunde/weemuu)
- Score: 2
- Comments: 1
- Posted: 2026-12-04T13:28:54Z

## Translation

Title: Show HN: Wee made weemuu, a friendly AI team
Article title: GitHub - tmlunde/weemuu: A software team of your own. A few AI colleagues on your own server. · GitHub
Description: A software team of your own. A few AI colleagues on your own server. - tmlunde/weemuu

Article text:
GitHub - tmlunde/weemuu: A software team of your own. A few AI colleagues on your own server. · GitHub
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
tmlunde
weemuu Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
A software team of your own. A few AI colleagues on your own server.
Readme MIT license Contributing
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
79 Commits 79 Commits Folders and files
.github .github apps apps deploy deploy docs docs packages packages scripts scripts tests tests .env.example .env.example .gitignore .gitignore .ignore .ignore .nvmrc .nvmrc BRAND-NOTICE.md BRAND-NOTICE.md CLAUDE.md CLAUDE.md CONTRIBUTING.md CONTRIBUTING.md LICENSE.md LICENSE.md README.md README.md SECURITY.md SECURITY.md TRADEMARKS.md TRADEMARKS.md eslint.config.js eslint.config.js package.json package.json pnpm-lock.yaml pnpm-lock.yaml pnpm-workspace.yaml pnpm-workspace.yaml tsconfig.base.json tsconfig.base.json tsconfig.json tsconfig.json vitest.config.ts vitest.config.ts View all files Repository files navigation
weemuu-wide.mp4
A software team of your own.
weemuu gives you a few AI colleagues on your own server. Each one has a face, a role and a way of thinking: a Tech Lead, a Designer, a Tester, Ops and more. You talk to them from your desktop or phone; they plan, build and check the work, and nothing ships without your yes. They run Claude Code on your own plan, and your keys never reach a weemuu: the server holds them and acts for them.
Website · Docs · Install · MIT licensed
A site gives 502. Olli, the Ops weemuu, reads the server's logs and finds the cause, then asks Duuni, the Tech Lead, about a setting that was renamed. Olli won't change the server on its own: it asks you to allow two exact commands, on your desktop or phone.
Every task goes the same way: brief, design, plan, build, verify, ship . Each step has a weemuu who owns it, and you see where everything is on one board. You say yes where it matters: a design to pick, a plan to approve, a change to ship, a command to run on a server.
Meet some of the team: Weemuu (the yellow one, who holds the keys and acts for the others), Duuni the Tech Lead, Feeni the Designer, Formi the Industrial designer and Kooti the Tester.
You hire weemuus for the team you need. Each one has a role and a way of thinking: an Explorer, a Maker, a Finisher, a Skeptic. weemuu suggests who to hire next, for the gaps the team still has.
More in the docs: your first hour , what it never does and why the weemuus aren't in a box .
On a Linux server or a Mac, as an ordinary user (no sudo):
curl -fsSL https://weemuu.com/install | sh
With your own address: curl -fsSL https://weemuu.com/install | sh -s -- --domain team.example.com . It ends with one link; open it to finish setup in the browser.
You can read it first: the script served at weemuu.com/install is scripts/install-bootstrap.sh , and it hands over to scripts/install.sh .
It never uses sudo, and refuses to run as root. When something needs root (a Postgres role, a package, https), it prints the exact line for an admin to run and stops. Nothing runs as root behind your back.
It checks what it downloads. It fetches the release from weemuu.com/releases over https and checks its sha256 before unpacking. If the sums differ, it stops and installs nothing. Node comes from nodejs.org and must match the sha256 written into the script itself.
It stays in your home folder: the app in ~/crew/app , data and Node in ~/.local/share/crew . The services are your user's own: systemd user units on Linux, launchd agents on a Mac.
It listens only on 127.0.0.1. You reach it through an ssh tunnel, or through https that an admin turns on with one command (the installer prints that script's sha256 too).
It's easy to remove. bash ~/crew/app/scripts/install.sh --uninstall stops the services and removes the app. Add --drop-databases to drop weemuu's database too.
The long version is in docs/running.md .
Linux (Ubuntu 24.04 tested) or macOS, x64 or arm64
Node 24 (the installer brings its own if yours is another version)
Claude Code, signed in with your own Claude plan
You need Node 24 with corepack ( corepack enable pnpm ), PostgreSQL 16 and git. pnpm prereqs lists what's missing.
pnpm install
pnpm bootstrap # .env with fresh secrets, the databases, the sandbox repo clone
pnpm dev # crew-server on :3200, the web app on http://127.0.0.1:5173
pnpm setup-link --base-url http://127.0.0.1:5173 # the one-time link that claims your install
pnpm check # typecheck, lint, tests, audit, secret scan, accessibility
The code still says crew in places ( @workforce/* packages, CREW_* settings, crew-server): weemuu was code-named Crew. docs/running.md has the long version: the installer, the agent sandbox, sign-in, the checks. CLAUDE.md and docs/map/ are the code map. The user docs live in apps/docs ( pnpm docs serves them on :4321).
The code is open source under the MIT License , © 2025–2026 Unheardheard AS.
The name weemuu, the logo and the characters (the creatures, their names and their looks) are not part of that licence: they are trademarks and © Unheardheard AS. If you fork weemuu, give it your own name and characters. See TRADEMARKS.md and BRAND-NOTICE.md .
Security: SECURITY.md . Contributing: CONTRIBUTING.md .
A software team of your own. A few AI colleagues on your own server.
Readme MIT license Contributing
Security policy Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

A software team of your own. A few AI colleagues on your own server. - tmlunde/weemuu

GitHub - tmlunde/weemuu: A software team of your own. A few AI colleagues on your own server. · GitHub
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
tmlunde
weemuu Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
A software team of your own. A few AI colleagues on your own server.
Readme MIT license Contributing
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
79 Commits 79 Commits Folders and files
.github .github apps apps deploy deploy docs docs packages packages scripts scripts tests tests .env.example .env.example .gitignore .gitignore .ignore .ignore .nvmrc .nvmrc BRAND-NOTICE.md BRAND-NOTICE.md CLAUDE.md CLAUDE.md CONTRIBUTING.md CONTRIBUTING.md LICENSE.md LICENSE.md README.md README.md SECURITY.md SECURITY.md TRADEMARKS.md TRADEMARKS.md eslint.config.js eslint.config.js package.json package.json pnpm-lock.yaml pnpm-lock.yaml pnpm-workspace.yaml pnpm-workspace.yaml tsconfig.base.json tsconfig.base.json tsconfig.json tsconfig.json vitest.config.ts vitest.config.ts View all files Repository files navigation
weemuu-wide.mp4
A software team of your own.
weemuu gives you a few AI colleagues on your own server. Each one has a face, a role and a way of thinking: a Tech Lead, a Designer, a Tester, Ops and more. You talk to them from your desktop or phone; they plan, build and check the work, and nothing ships without your yes. They run Claude Code on your own plan, and your keys never reach a weemuu: the server holds them and acts for them.
Website · Docs · Install · MIT licensed
A site gives 502. Olli, the Ops weemuu, reads the server's logs and finds the cause, then asks Duuni, the Tech Lead, about a setting that was renamed. Olli won't change the server on its own: it asks you to allow two exact commands, on your desktop or phone.
Every task goes the same way: brief, design, plan, build, verify, ship . Each step has a weemuu who owns it, and you see where everything is on one board. You say yes where it matters: a design to pick, a plan to approve, a change to ship, a command to run on a server.
Meet some of the team: Weemuu (the yellow one, who holds the keys and acts for the others), Duuni the Tech Lead, Feeni the Designer, Formi the Industrial designer and Kooti the Tester.
You hire weemuus for the team you need. Each one has a role and a way of thinking: an Explorer, a Maker, a Finisher, a Skeptic. weemuu suggests who to hire next, for the gaps the team still has.
More in the docs: your first hour , what it never does and why the weemuus aren't in a box .
On a Linux server or a Mac, as an ordinary user (no sudo):
curl -fsSL https://weemuu.com/install | sh
With your own address: curl -fsSL https://weemuu.com/install | sh -s -- --domain team.example.com . It ends with one link; open it to finish setup in the browser.
You can read it first: the script served at weemuu.com/install is scripts/install-bootstrap.sh , and it hands over to scripts/install.sh .
It never uses sudo, and refuses to run as root. When something needs root (a Postgres role, a package, https), it prints the exact line for an admin to run and stops. Nothing runs as root behind your back.
It checks what it downloads. It fetches the release from weemuu.com/releases over https and checks its sha256 before unpacking. If the sums differ, it stops and installs nothing. Node comes from nodejs.org and must match the sha256 written into the script itself.
It stays in your home folder: the app in ~/crew/app , data and Node in ~/.local/share/crew . The services are your user's own: systemd user units on Linux, launchd agents on a Mac.
It listens only on 127.0.0.1. You reach it through an ssh tunnel, or through https that an admin turns on with one command (the installer prints that script's sha256 too).
It's easy to remove. bash ~/crew/app/scripts/install.sh --uninstall stops the services and removes the app. Add --drop-databases to drop weemuu's database too.
The long version is in docs/running.md .
Linux (Ubuntu 24.04 tested) or macOS, x64 or arm64
Node 24 (the installer brings its own if yours is another version)
Claude Code, signed in with your own Claude plan
You need Node 24 with corepack ( corepack enable pnpm ), PostgreSQL 16 and git. pnpm prereqs lists what's missing.
pnpm install
pnpm bootstrap # .env with fresh secrets, the databases, the sandbox repo clone
pnpm dev # crew-server on :3200, the web app on http://127.0.0.1:5173
pnpm setup-link --base-url http://127.0.0.1:5173 # the one-time link that claims your install
pnpm check # typecheck, lint, tests, audit, secret scan, accessibility
The code still says crew in places ( @workforce/* packages, CREW_* settings, crew-server): weemuu was code-named Crew. docs/running.md has the long version: the installer, the agent sandbox, sign-in, the checks. CLAUDE.md and docs/map/ are the code map. The user docs live in apps/docs ( pnpm docs serves them on :4321).
The code is open source under the MIT License , © 2025–2026 Unheardheard AS.
The name weemuu, the logo and the characters (the creatures, their names and their looks) are not part of that licence: they are trademarks and © Unheardheard AS. If you fork weemuu, give it your own name and characters. See TRADEMARKS.md and BRAND-NOTICE.md .
Security: SECURITY.md . Contributing: CONTRIBUTING.md .
A software team of your own. A few AI colleagues on your own server.
Readme MIT license Contributing
Security policy Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
