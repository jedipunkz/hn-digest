---
source: "https://github.com/michael-sumner/remove-googsrc-ai-uk-chrome-extension"
hn_url: "https://news.ycombinator.com/item?id=50942968"
title: "Open-Source: Remove ?googsrc=AI-UK from URL Chrome extension"
article_title: "GitHub - michael-sumner/remove-googsrc-ai-uk-chrome-extension: Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e. · GitHub"
image: "https://opengraph.githubassets.com/440e12423d281cd1b7f525f13bab345a386144e1bf6eb6b586c9575426f0a1d1/michael-sumner/remove-googsrc-ai-uk-chrome-extension"
author: "michael-sumner"
captured_at: "2026-12-17T21:50:32Z"
capture_tool: "hn-digest"
hn_id: 50942968
score: 1
comments: 1
posted_at: "2026-12-17T21:24:18Z"
tags:
  - hacker-news
---

# Open-Source: Remove ?googsrc=AI-UK from URL Chrome extension

- HN: [50942968](https://news.ycombinator.com/item?id=50942968)
- Source: [github.com](https://github.com/michael-sumner/remove-googsrc-ai-uk-chrome-extension)
- Score: 1
- Comments: 1
- Posted: 2026-12-17T21:24:18Z

## Translation

Title: Open-Source: Remove ?googsrc=AI-UK from URL Chrome extension
Article title: GitHub - michael-sumner/remove-googsrc-ai-uk-chrome-extension: Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e. · GitHub
Description: Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e. - michael-sumner/remove-googsrc-ai-uk-chrome-extension

Article text:
GitHub - michael-sumner/remove-googsrc-ai-uk-chrome-extension: Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e. · GitHub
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
michael-sumner
remove-googsrc-ai-uk-chrome-extension
remove-googsrc-ai-uk-chrome-extension Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e.
github.com/michael-sumner/remove-googsrc-ai-uk-chrome-extension#readme Topics
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
5 Commits 5 Commits Folders and files
.github/ workflows .github/ workflows docs docs icons icons qa qa scripts scripts src src store store tests tests .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md LICENSE LICENSE PRIVACY.md PRIVACY.md README.md README.md manifest.json manifest.json package-lock.json package-lock.json package.json package.json View all files Repository files navigation
Chrome extension (Manifest V3). Links on Google results open with ?googsrc=ai-uk . This removes that one parameter from the address bar after the page loads, so the URL you copy is clean.
A content script runs on every top-level http(s) page, at document_idle .
If the URL has exactly googsrc=ai-uk , it calls history.replaceState with the URL minus that pair.
The page still loads with the parameter (the server and the page's own scripts see it). Only the address bar changes.
No reload, no redirect, no extra history entry, so Back works normally.
Other parameters, their encoding, order and the #fragment are untouched. googsrc=other and xgoogsrc=ai-uk stay.
Iframes are left alone. The extension asks for no permissions beyond the content script match.
The demo GIF is built from URLs measured in real Chromium with the extension loaded: node scripts/make-demo.mjs (needs ffmpeg).
Code: manifest.json , src/strip-googsrc.js (pure URL logic), src/content.js .
Get the zip from the latest release and unzip it, or clone this repo.
Open chrome://extensions in Chrome, Aside or any Chromium browser.
Load unpacked , choose the unzipped folder (or the repo folder).
After you edit code, press the reload icon on the extension card.
npm install
npm run browsers # one time: downloads Playwright's Chromium
npm test # unit + QA lint + e2e, about 15 seconds
Command
What it proves
npm run test:unit
stripGoogsrc() on 16 URL shapes, and it is idempotent.
npm run test:qa
Every scenario in qa/features/*.feature is well formed, has a matching test with the same steps, and the manifest asks for no permissions. Also tests the Aside runner.
npm run test:e2e
14 Given/When/Then scenarios in a real Chromium with the extension loaded, against a local fixture site ( tests/fixtures/server.mjs ). Includes a control run without the extension.
npm run qa:aside
Same cases in the Aside browser. Needs the extension loaded in Aside.
Behaviour first: write the scenario in qa/features/ , then the test in tests/behaviours/ using the same step text. The lint fails if they drift. Gherkin conventions: ( @auto run by tests, @agent run by an agent with a browser, rubric in qa/RUBRIC.md ).
Load the extension in Aside (steps in Install above).
Fixture check by hand:
npm run fixture
Open http://127.0.0.1:4173/google .
Click each link. Expect the new tab address bar to show http://localhost:4173/landing with no googsrc , except the "different value" and "look-alike name" links, which keep theirs.
On the landing tab, the line under "Landing" shows ?googsrc=ai-uk . That is the server's view: the page loaded with the parameter.
Real Google check: search at https://www.google.com , open a result in a new tab (click, middle click or Cmd/Ctrl+click). Expect no googsrc=ai-uk in the address bar. Reload that tab with the extension off to see the difference.
Turn the extension off on chrome://extensions and repeat step 2 to confirm the parameter comes back.
Agent check: npm run qa:aside should print 6/6 passed .
See AGENTS.md . Run npm test . For the Aside browser run npm run qa:aside and, for the @agent scenarios, follow qa/README.md and report with qa/REPORT-TEMPLATE.md .
Changelog · Privacy policy · Web Store listing text · License: MIT
Release: bump version in manifest.json and package.json , add a CHANGELOG.md entry, run npm test && npm run package , tag vX.Y.Z , attach the zip from dist/ .
Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e.
github.com/michael-sumner/remove-googsrc-ai-uk-chrome-extension#readme Topics
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e. - michael-sumner/remove-googsrc-ai-uk-chrome-extension

GitHub - michael-sumner/remove-googsrc-ai-uk-chrome-extension: Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e. · GitHub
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
michael-sumner
remove-googsrc-ai-uk-chrome-extension
remove-googsrc-ai-uk-chrome-extension Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e.
github.com/michael-sumner/remove-googsrc-ai-uk-chrome-extension#readme Topics
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
5 Commits 5 Commits Folders and files
.github/ workflows .github/ workflows docs docs icons icons qa qa scripts scripts src src store store tests tests .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md LICENSE LICENSE PRIVACY.md PRIVACY.md README.md README.md manifest.json manifest.json package-lock.json package-lock.json package.json package.json View all files Repository files navigation
Chrome extension (Manifest V3). Links on Google results open with ?googsrc=ai-uk . This removes that one parameter from the address bar after the page loads, so the URL you copy is clean.
A content script runs on every top-level http(s) page, at document_idle .
If the URL has exactly googsrc=ai-uk , it calls history.replaceState with the URL minus that pair.
The page still loads with the parameter (the server and the page's own scripts see it). Only the address bar changes.
No reload, no redirect, no extra history entry, so Back works normally.
Other parameters, their encoding, order and the #fragment are untouched. googsrc=other and xgoogsrc=ai-uk stay.
Iframes are left alone. The extension asks for no permissions beyond the content script match.
The demo GIF is built from URLs measured in real Chromium with the extension loaded: node scripts/make-demo.mjs (needs ffmpeg).
Code: manifest.json , src/strip-googsrc.js (pure URL logic), src/content.js .
Get the zip from the latest release and unzip it, or clone this repo.
Open chrome://extensions in Chrome, Aside or any Chromium browser.
Load unpacked , choose the unzipped folder (or the repo folder).
After you edit code, press the reload icon on the extension card.
npm install
npm run browsers # one time: downloads Playwright's Chromium
npm test # unit + QA lint + e2e, about 15 seconds
Command
What it proves
npm run test:unit
stripGoogsrc() on 16 URL shapes, and it is idempotent.
npm run test:qa
Every scenario in qa/features/*.feature is well formed, has a matching test with the same steps, and the manifest asks for no permissions. Also tests the Aside runner.
npm run test:e2e
14 Given/When/Then scenarios in a real Chromium with the extension loaded, against a local fixture site ( tests/fixtures/server.mjs ). Includes a control run without the extension.
npm run qa:aside
Same cases in the Aside browser. Needs the extension loaded in Aside.
Behaviour first: write the scenario in qa/features/ , then the test in tests/behaviours/ using the same step text. The lint fails if they drift. Gherkin conventions: ( @auto run by tests, @agent run by an agent with a browser, rubric in qa/RUBRIC.md ).
Load the extension in Aside (steps in Install above).
Fixture check by hand:
npm run fixture
Open http://127.0.0.1:4173/google .
Click each link. Expect the new tab address bar to show http://localhost:4173/landing with no googsrc , except the "different value" and "look-alike name" links, which keep theirs.
On the landing tab, the line under "Landing" shows ?googsrc=ai-uk . That is the server's view: the page loaded with the parameter.
Real Google check: search at https://www.google.com , open a result in a new tab (click, middle click or Cmd/Ctrl+click). Expect no googsrc=ai-uk in the address bar. Reload that tab with the extension off to see the difference.
Turn the extension off on chrome://extensions and repeat step 2 to confirm the parameter comes back.
Agent check: npm run qa:aside should print 6/6 passed .
See AGENTS.md . Run npm test . For the Aside browser run npm run qa:aside and, for the @agent scenarios, follow qa/README.md and report with qa/REPORT-TEMPLATE.md .
Changelog · Privacy policy · Web Store listing text · License: MIT
Release: bump version in manifest.json and package.json , add a CHANGELOG.md entry, run npm test && npm run package , tag vX.Y.Z , attach the zip from dist/ .
Chrome extension that removes ?googsrc=ai-uk from the address bar after a link opens. The page still loads with it. No permissions, tested with BDD + e2e.
github.com/michael-sumner/remove-googsrc-ai-uk-chrome-extension#readme Topics
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
