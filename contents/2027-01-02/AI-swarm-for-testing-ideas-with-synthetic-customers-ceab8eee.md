---
source: "https://github.com/alexisvalentino/CrucibleFishSwarm"
hn_url: "https://news.ycombinator.com/item?id=51158254"
title: "AI swarm for testing ideas with synthetic customers"
article_title: "GitHub - alexisvalentino/CrucibleFishSwarm: Multi-agent AI swarm for testing ideas with synthetic customers. · GitHub"
image: "https://opengraph.githubassets.com/ff5e19e08c35dbda7419438395987bf0130fbd29b3b3311c82d9b079e3d3f1d1/alexisvalentino/CrucibleFishSwarm"
author: "alexisvalentino"
captured_at: "2027-01-02T09:57:06Z"
capture_tool: "hn-digest"
hn_id: 51158254
score: 1
comments: 0
posted_at: "2027-01-02T09:46:36Z"
tags:
  - hacker-news
---

# AI swarm for testing ideas with synthetic customers

- HN: [51158254](https://news.ycombinator.com/item?id=51158254)
- Source: [github.com](https://github.com/alexisvalentino/CrucibleFishSwarm)
- Score: 1
- Comments: 0
- Posted: 2027-01-02T09:46:36Z

## Translation

Title: AI swarm for testing ideas with synthetic customers
Article title: GitHub - alexisvalentino/CrucibleFishSwarm: Multi-agent AI swarm for testing ideas with synthetic customers. · GitHub
Description: Multi-agent AI swarm for testing ideas with synthetic customers. - alexisvalentino/CrucibleFishSwarm

Article text:
GitHub - alexisvalentino/CrucibleFishSwarm: Multi-agent AI swarm for testing ideas with synthetic customers. · GitHub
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
alexisvalentino
CrucibleFishSwarm Public Notifications You must be signed in to change notification settings
Star 2 ( 2 ) You must be signed in to star a repository
Multi-agent AI swarm for testing ideas with synthetic customers.
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
archive/ history archive/ history desktop desktop docs docs public public scripts scripts server server src src tests tests .copilotignore .copilotignore .cursorignore .cursorignore .env.example .env.example .gitattributes .gitattributes .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md index.html index.html package-lock.json package-lock.json package.json package.json requirements.txt requirements.txt tsconfig.json tsconfig.json tsconfig.server.json tsconfig.server.json vite.config.ts vite.config.ts View all files Repository files navigation
CrucibleFishSwarm is an open-source app for exploring product and startup ideas before you commit time or money. Think of it as a flight simulator for product decisions.
Who it’s for: Founders exploring a startup idea, small business owners weighing a change, and teams inside larger organizations deciding whether to pilot a new product or service.
For example, a grocery store considering same-day delivery can compare what happens if customers place small orders versus doing their full weekly shop. That helps the owner decide what minimum order to test in one neighborhood before offering delivery storewide.
The goal is to find the assumption to test next with real customers, not to predict whether your launch will succeed.
Quick start · How a run works · Try the Windows installer
The studio is where you brief Tin, consult specialists, and revisit saved runs.
The full 11-agent roster: Tin, nine core specialists, and optional sales specialist Maya. See Agents and Waves for their roles.
flowchart LR
A[Define the idea] --> B[Review assumptions]
B -->|Revise| A
B -->|Approve| C[Compare scenarios]
C --> D[Check and review findings]
D --> E[Test with real customers]
Loading
Define the idea. Give Tin, the lead assistant, an idea or a public website. Tin asks for missing details about the offer, customers, pricing, and barriers to adoption. You review the assumptions before approving the run.
Compare scenarios. AI helps research the market and explain the results. A separate Python engine calculates how simulated customers might discover, try, pay for, or stop using the product as assumptions change. Past launches provide context, not odds of success.
Review the findings. A run that passes its checks gives you a nine-tab Results Workbench, a PDF brief, and a full PDF report. If required checks fail, you can still inspect the draft, but it isn’t marked ready.
Test with real customers. The report proposes a pilot with criteria for proceeding, revising, or stopping. You can use actual pilot counts to update selected estimates.
View a sample full simulation report (PDF, 28 pages) . This example models a home-care concierge service in Metro Manila; the figures are simulated, not observed customer results.
On Windows, try the portable app or installer . No installation is needed for the portable app. This unsigned demo may trigger a Windows SmartScreen warning.
To run from source, you’ll need Node.js 20+ and Python 3.10+:
cp .env.example .env
# Add GEMINI_API_KEY to .env
pip install -r requirements.txt
npm install
npm run dev
Open http://127.0.0.1:5173 . Gemini is recommended for online research; configure your primary and fast/utility model IDs. Without a model key, use Offline mode for simulations, charts, PDFs, and saved runs.
Enter your base URL , API key , primary model , and fast / utility model . You can use the same ID for both models. A fallback model is optional.
Use provider web search is on by default for new profiles. Automatic uses built-in search on recognized OpenAI, Anthropic, and OpenRouter endpoints. For custom gateways, open Advanced search options and choose a native tool only if the gateway supports it. Otherwise, use Brave Search (separate key) or try the experimental Chromium-based browser harness.
Test connection checks model access. Test web search checks for usable citations. If a run cannot use web evidence, it finishes with local research instead. Gemini uses Google grounding independently of these settings.
The deterministic engine in server/engine/ runs:
seeded 7-state rules simulations;
adaptive customer journey cohorts;
pricing, supply, friction, and lever sweeps;
L2-Ridge historical scoring on 158 blind-coded launches;
analog search across 711 curated launches;
audit reconciliation, charts, Bayesian pilot updates, and dual PDFs.
The model provider never supplies chart numbers or simulation probabilities directly.
Synthetic customers are fictional profiles under stated assumptions.
Historical scoring is directional and is not a launch-success probability.
Live web evidence is source-linked but still requires primary-source review.
Runs are saved locally. Online modes send relevant prompts and context to the selected service.
npm run typecheck
npm test
npm run test:providers:e2e
npm run build
npm run test:providers:e2e covers OpenAI-compatible and Anthropic-compatible fixture runs from intake through approval, waves, both PDFs, and follow-ups. Real-provider smoke tests are still required before shipping a provider integration.
The desktop/ folder contains the Electron and PyInstaller packaging pipeline. To run the desktop source without rebuilding an EXE:
cd desktop
node .\node_modules\electron\dist\ electron.exe .
To build the Windows installer and portable EXE, follow Contributing .
MIT License — Copyright (c) 2026 Alexis Valentino.
Multi-agent AI swarm for testing ideas with synthetic customers.
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository Releases
© 2027 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Multi-agent AI swarm for testing ideas with synthetic customers. - alexisvalentino/CrucibleFishSwarm

GitHub - alexisvalentino/CrucibleFishSwarm: Multi-agent AI swarm for testing ideas with synthetic customers. · GitHub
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
alexisvalentino
CrucibleFishSwarm Public Notifications You must be signed in to change notification settings
Star 2 ( 2 ) You must be signed in to star a repository
Multi-agent AI swarm for testing ideas with synthetic customers.
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
archive/ history archive/ history desktop desktop docs docs public public scripts scripts server server src src tests tests .copilotignore .copilotignore .cursorignore .cursorignore .env.example .env.example .gitattributes .gitattributes .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md index.html index.html package-lock.json package-lock.json package.json package.json requirements.txt requirements.txt tsconfig.json tsconfig.json tsconfig.server.json tsconfig.server.json vite.config.ts vite.config.ts View all files Repository files navigation
CrucibleFishSwarm is an open-source app for exploring product and startup ideas before you commit time or money. Think of it as a flight simulator for product decisions.
Who it’s for: Founders exploring a startup idea, small business owners weighing a change, and teams inside larger organizations deciding whether to pilot a new product or service.
For example, a grocery store considering same-day delivery can compare what happens if customers place small orders versus doing their full weekly shop. That helps the owner decide what minimum order to test in one neighborhood before offering delivery storewide.
The goal is to find the assumption to test next with real customers, not to predict whether your launch will succeed.
Quick start · How a run works · Try the Windows installer
The studio is where you brief Tin, consult specialists, and revisit saved runs.
The full 11-agent roster: Tin, nine core specialists, and optional sales specialist Maya. See Agents and Waves for their roles.
flowchart LR
A[Define the idea] --> B[Review assumptions]
B -->|Revise| A
B -->|Approve| C[Compare scenarios]
C --> D[Check and review findings]
D --> E[Test with real customers]
Loading
Define the idea. Give Tin, the lead assistant, an idea or a public website. Tin asks for missing details about the offer, customers, pricing, and barriers to adoption. You review the assumptions before approving the run.
Compare scenarios. AI helps research the market and explain the results. A separate Python engine calculates how simulated customers might discover, try, pay for, or stop using the product as assumptions change. Past launches provide context, not odds of success.
Review the findings. A run that passes its checks gives you a nine-tab Results Workbench, a PDF brief, and a full PDF report. If required checks fail, you can still inspect the draft, but it isn’t marked ready.
Test with real customers. The report proposes a pilot with criteria for proceeding, revising, or stopping. You can use actual pilot counts to update selected estimates.
View a sample full simulation report (PDF, 28 pages) . This example models a home-care concierge service in Metro Manila; the figures are simulated, not observed customer results.
On Windows, try the portable app or installer . No installation is needed for the portable app. This unsigned demo may trigger a Windows SmartScreen warning.
To run from source, you’ll need Node.js 20+ and Python 3.10+:
cp .env.example .env
# Add GEMINI_API_KEY to .env
pip install -r requirements.txt
npm install
npm run dev
Open http://127.0.0.1:5173 . Gemini is recommended for online research; configure your primary and fast/utility model IDs. Without a model key, use Offline mode for simulations, charts, PDFs, and saved runs.
Enter your base URL , API key , primary model , and fast / utility model . You can use the same ID for both models. A fallback model is optional.
Use provider web search is on by default for new profiles. Automatic uses built-in search on recognized OpenAI, Anthropic, and OpenRouter endpoints. For custom gateways, open Advanced search options and choose a native tool only if the gateway supports it. Otherwise, use Brave Search (separate key) or try the experimental Chromium-based browser harness.
Test connection checks model access. Test web search checks for usable citations. If a run cannot use web evidence, it finishes with local research instead. Gemini uses Google grounding independently of these settings.
The deterministic engine in server/engine/ runs:
seeded 7-state rules simulations;
adaptive customer journey cohorts;
pricing, supply, friction, and lever sweeps;
L2-Ridge historical scoring on 158 blind-coded launches;
analog search across 711 curated launches;
audit reconciliation, charts, Bayesian pilot updates, and dual PDFs.
The model provider never supplies chart numbers or simulation probabilities directly.
Synthetic customers are fictional profiles under stated assumptions.
Historical scoring is directional and is not a launch-success probability.
Live web evidence is source-linked but still requires primary-source review.
Runs are saved locally. Online modes send relevant prompts and context to the selected service.
npm run typecheck
npm test
npm run test:providers:e2e
npm run build
npm run test:providers:e2e covers OpenAI-compatible and Anthropic-compatible fixture runs from intake through approval, waves, both PDFs, and follow-ups. Real-provider smoke tests are still required before shipping a provider integration.
The desktop/ folder contains the Electron and PyInstaller packaging pipeline. To run the desktop source without rebuilding an EXE:
cd desktop
node .\node_modules\electron\dist\ electron.exe .
To build the Windows installer and portable EXE, follow Contributing .
MIT License — Copyright (c) 2026 Alexis Valentino.
Multi-agent AI swarm for testing ideas with synthetic customers.
Readme MIT license Contributing
Security policy Activity Stars
0 forks Report repository Releases
© 2027 GitHub, Inc.
Footer navigation
Do not share my personal information
