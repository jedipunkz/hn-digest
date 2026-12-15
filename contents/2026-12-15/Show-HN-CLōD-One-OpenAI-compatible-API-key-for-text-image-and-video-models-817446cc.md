---
source: "https://github.com/clod-io/clod-examples"
hn_url: "https://news.ycombinator.com/item?id=50904300"
title: "Show HN: CLōD – One OpenAI-compatible API key for text, image and video models"
article_title: "GitHub - clod-io/clod-examples: Examples of how to integrate CLōD models into your apps and workflows. · GitHub"
image: "https://repository-images.githubusercontent.com/1495775078/47a48c71-ab4e-42df-b203-6f7a6110587c"
author: "medi_naseri"
captured_at: "2026-12-15T13:11:49Z"
capture_tool: "hn-digest"
hn_id: 50904300
score: 1
comments: 0
posted_at: "2026-12-15T13:02:22Z"
tags:
  - hacker-news
---

# Show HN: CLōD – One OpenAI-compatible API key for text, image and video models

- HN: [50904300](https://news.ycombinator.com/item?id=50904300)
- Source: [github.com](https://github.com/clod-io/clod-examples)
- Score: 1
- Comments: 0
- Posted: 2026-12-15T13:02:22Z

## Translation

Title: Show HN: CLōD – One OpenAI-compatible API key for text, image and video models
Article title: GitHub - clod-io/clod-examples: Examples of how to integrate CLōD models into your apps and workflows. · GitHub
Description: Examples of how to integrate CLōD models into your apps and workflows. - clod-io/clod-examples

Article text:
GitHub - clod-io/clod-examples: Examples of how to integrate CLōD models into your apps and workflows. · GitHub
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
clod-io
clod-examples Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Examples of how to integrate CLōD models into your apps and workflows.
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
.cursor .cursor curl curl js js mcp mcp python python .env.example .env.example .gitignore .gitignore AGENTS.md AGENTS.md LICENSE LICENSE README.md README.md mcp.json mcp.json View all files Repository files navigation
Quickstarts for CLōD : one OpenAI-compatible API key for text, vision, image, video, speech, transcription and embeddings, plus a remote MCP server for agents.
API base URL: https://api.clod.io/v1 (auth: Authorization: Bearer $CLOD_API_KEY )
Models: https://app.clod.io/models (free models are marked), or GET https://api.clod.io/v1/models (no key needed). Use the model's id wherever these examples say YOUR_MODEL_ID .
Agent guide: https://api.clod.io/llms.txt · OpenAPI: https://api.clod.io/openapi.json · MCP: https://api.clod.io/mcp · Docs: https://clod.io/docs
No payment or card required to start.
Free text models: 50 requests and 200K tokens per day.
Free video: 3 free videos per user per day.
Free images: 5 free images per user per day, plus 5 free premium images per user lifetime.
Which models are free: https://app.clod.io/models (free ones are marked)
Beyond that: pay-as-you-go credit top-ups on the same key.
Sign up at https://app.clod.io . It's free and needs no card.
Create a key under API keys . You can give each key its own budget.
cp .env.example .env and paste your key, or export CLOD_API_KEY=...
Folder
What
curl/
Raw HTTP: list models, chat
python/
OpenAI Python SDK: chat, streaming, image, embeddings
js/
OpenAI Node SDK: chat, streaming
mcp/
Connect Claude, Claude Code, Codex and Cursor to the CLōD MCP server
AGENTS.md
A snippet to drop into your repo so coding agents set CLōD up correctly
# Python
cd python && pip install -r requirements.txt && python quickstart.py
# Node
cd js && npm install && node quickstart.mjs
MCP in one line
claude mcp add --transport http clod https://api.clod.io/mcp # then /mcp > Authenticate
codex mcp add clod --url https://api.clod.io/mcp && codex mcp login clod
See mcp/README.md for Claude Desktop, Cursor and API-key setups.
mcp.json at the root works with Cursor (OAuth sign-in, no key needed; see mcp/README.md for the API key variant).
OpenAI shape: {"error":{"message","type","code","param"}} . 401 bad key · 402 no balance ( insufficient_quota ) or $0 sandbox key ( budget_exceeded ) · 403 key budget used up or missing permission · 429 rate limit (see Retry-After ).
Report security issues to support@clod.io (see https://clod.io/.well-known/security.txt ).
Examples of how to integrate CLōD models into your apps and workflows.
Readme MIT license Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Examples of how to integrate CLōD models into your apps and workflows. - clod-io/clod-examples

GitHub - clod-io/clod-examples: Examples of how to integrate CLōD models into your apps and workflows. · GitHub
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
clod-io
clod-examples Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Examples of how to integrate CLōD models into your apps and workflows.
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
.cursor .cursor curl curl js js mcp mcp python python .env.example .env.example .gitignore .gitignore AGENTS.md AGENTS.md LICENSE LICENSE README.md README.md mcp.json mcp.json View all files Repository files navigation
Quickstarts for CLōD : one OpenAI-compatible API key for text, vision, image, video, speech, transcription and embeddings, plus a remote MCP server for agents.
API base URL: https://api.clod.io/v1 (auth: Authorization: Bearer $CLOD_API_KEY )
Models: https://app.clod.io/models (free models are marked), or GET https://api.clod.io/v1/models (no key needed). Use the model's id wherever these examples say YOUR_MODEL_ID .
Agent guide: https://api.clod.io/llms.txt · OpenAPI: https://api.clod.io/openapi.json · MCP: https://api.clod.io/mcp · Docs: https://clod.io/docs
No payment or card required to start.
Free text models: 50 requests and 200K tokens per day.
Free video: 3 free videos per user per day.
Free images: 5 free images per user per day, plus 5 free premium images per user lifetime.
Which models are free: https://app.clod.io/models (free ones are marked)
Beyond that: pay-as-you-go credit top-ups on the same key.
Sign up at https://app.clod.io . It's free and needs no card.
Create a key under API keys . You can give each key its own budget.
cp .env.example .env and paste your key, or export CLOD_API_KEY=...
Folder
What
curl/
Raw HTTP: list models, chat
python/
OpenAI Python SDK: chat, streaming, image, embeddings
js/
OpenAI Node SDK: chat, streaming
mcp/
Connect Claude, Claude Code, Codex and Cursor to the CLōD MCP server
AGENTS.md
A snippet to drop into your repo so coding agents set CLōD up correctly
# Python
cd python && pip install -r requirements.txt && python quickstart.py
# Node
cd js && npm install && node quickstart.mjs
MCP in one line
claude mcp add --transport http clod https://api.clod.io/mcp # then /mcp > Authenticate
codex mcp add clod --url https://api.clod.io/mcp && codex mcp login clod
See mcp/README.md for Claude Desktop, Cursor and API-key setups.
mcp.json at the root works with Cursor (OAuth sign-in, no key needed; see mcp/README.md for the API key variant).
OpenAI shape: {"error":{"message","type","code","param"}} . 401 bad key · 402 no balance ( insufficient_quota ) or $0 sandbox key ( budget_exceeded ) · 403 key budget used up or missing permission · 429 rate limit (see Retry-After ).
Report security issues to support@clod.io (see https://clod.io/.well-known/security.txt ).
Examples of how to integrate CLōD models into your apps and workflows.
Readme MIT license Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
