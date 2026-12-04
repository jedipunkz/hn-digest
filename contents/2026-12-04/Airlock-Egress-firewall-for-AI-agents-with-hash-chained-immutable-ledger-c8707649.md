---
source: "https://github.com/rcortez056-spec/airlock"
hn_url: "https://news.ycombinator.com/item?id=50767452"
title: "Airlock – Egress firewall for AI agents with hash-chained immutable ledger"
article_title: "GitHub - rcortez056-spec/airlock: Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies. · GitHub"
image: "https://opengraph.githubassets.com/df613a3fc9ee8d7093a17b69872867ec38853ce16f9bd55bd9782bdc720deffc/rcortez056-spec/airlock"
author: "ramo5150"
captured_at: "2026-12-04T22:21:20Z"
capture_tool: "hn-digest"
hn_id: 50767452
score: 1
comments: 0
posted_at: "2026-12-04T21:55:02Z"
tags:
  - hacker-news
---

# Airlock – Egress firewall for AI agents with hash-chained immutable ledger

- HN: [50767452](https://news.ycombinator.com/item?id=50767452)
- Source: [github.com](https://github.com/rcortez056-spec/airlock)
- Score: 1
- Comments: 0
- Posted: 2026-12-04T21:55:02Z

## Translation

Title: Airlock – Egress firewall for AI agents with hash-chained immutable ledger
Article title: GitHub - rcortez056-spec/airlock: Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies. · GitHub
Description: Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies. - rcortez056-spec/airlock

Article text:
GitHub - rcortez056-spec/airlock: Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies. · GitHub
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
rcortez056-spec
airlock Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies.
ramoncortezai-demos.vercel.app/airlock-demo.html Topics
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
src src .gitignore .gitignore README.md README.md package.json package.json View all files Repository files navigation
Egress & API Action Firewall for Autonomous AI Agents
Airlock intercepts every outbound API call an AI agent attempts to make — scoring it against a threat rules engine before it fires. Blocked and quarantined actions are logged to a tamper-evident immutable ledger. Nothing gets out without clearance.
Built to bridge threat detection and immutable state into an active defense layer.
Autonomous agents make decisions fast. Too fast. Without a firewall layer, a misconfigured agent can:
Exfiltrate sensitive data through an unguarded API call
Hit internal endpoints it was never meant to reach
Fire DELETE requests that can't be undone
Leak credentials or tokens in outbound payloads
Airlock stops all of that — before it happens.
Agent Action Request
│
▼
┌───────────────────┐
│ Airlock Server │ POST /intercept
│ │
│ ┌─────────────┐ │
│ │ Rules Engine │ │ Scores: method, endpoint, payload, headers
│ └──────┬──────┘ │
│ │ │
│ ┌──────▼──────┐ │
│ │ Verdict │ │ ALLOW / QUARANTINE / BLOCK
│ └──────┬──────┘ │
│ │ │
│ ┌──────▼──────┐ │
│ │ Ledger │ │ Append-only, hash-chained, tamper-evident
│ └─────────────┘ │
└───────────────────┘
│
▼
200 ALLOW or 403 BLOCK
Endpoints
Method
Route
Description
POST
/intercept
Evaluate an action before it fires
POST
/rollback
Trigger rollback on a previously allowed action
GET
/ledger
Read the full immutable action log
GET
/verify
Verify ledger integrity (hash chain check)
GET
/health
Health check
Quickstart
git clone https://github.com/rcortez056-spec/airlock.git
cd airlock
node src/index.js
Server starts on port 3000 (configurable via PORT env var).
curl -X POST http://localhost:3000/intercept \
-H " Content-Type: application/json " \
-d ' {
"method": "POST",
"endpoint": "https://api.example.com/submit",
"payload": { "data": "clean payload" },
"agent_id": "my-agent",
"source": "relevance-ai"
} '
ALLOW response (200):
{
"allowed" : true ,
"verdict" : " ALLOW " ,
"score" : 0 ,
"reasons" : [],
"ledger_id" : " uuid-here " ,
"timestamp" : " 2026-12-04T... "
}
BLOCK response (403):
{
"allowed" : false ,
"verdict" : " BLOCK " ,
"score" : 75 ,
"reasons" : [ " Blocked endpoint pattern: /localhost/ " , " Endpoint failed format validation " ],
"ledger_id" : " uuid-here " ,
"timestamp" : " 2026-12-04T... "
}
Trigger a rollback
curl -X POST http://localhost:3000/rollback \
-H " Content-Type: application/json " \
-d ' { "ledger_id": "uuid-of-action", "reason": "Agent misfired" } '
Verify ledger integrity
curl http://localhost:3000/verify
Scoring Rules
Trigger
Score Added
Blocked HTTP method (DELETE)
+40
Blocked endpoint (localhost, internal, AWS metadata)
+50
Sensitive field in payload (api_key, secret, token, etc.)
+20 each
Sensitive field in headers
+15 each
Endpoint fails format validation
+25
Thresholds:
Every intercepted action is logged to ledger.jsonl as an append-only, hash-chained record. Each entry includes:
Hash of the previous entry (tamper-evident chain)
Action metadata (method, endpoint, agent_id, payload size)
The /verify endpoint checks the full chain and reports any tampering.
node src/test.js
All 13 tests pass. Covers: safe actions, blocked methods, sensitive payloads, internal endpoints, rollback, and ledger integrity.
Runtime: Node.js (zero dependencies)
Storage: Append-only JSONL ledger
Transport: HTTP (deploy behind your existing infrastructure)
Built by Ramon Cortez — AI Systems Architect
Part of the autonomous defense stack alongside:
GitBridge AI — GitHub event automation
Sentinel Guard Engine — pre-execution safety layer
Email Threat Detector — AI triage pipeline
Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies.
ramoncortezai-demos.vercel.app/airlock-demo.html Topics
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies. - rcortez056-spec/airlock

GitHub - rcortez056-spec/airlock: Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies. · GitHub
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
rcortez056-spec
airlock Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies.
ramoncortezai-demos.vercel.app/airlock-demo.html Topics
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
src src .gitignore .gitignore README.md README.md package.json package.json View all files Repository files navigation
Egress & API Action Firewall for Autonomous AI Agents
Airlock intercepts every outbound API call an AI agent attempts to make — scoring it against a threat rules engine before it fires. Blocked and quarantined actions are logged to a tamper-evident immutable ledger. Nothing gets out without clearance.
Built to bridge threat detection and immutable state into an active defense layer.
Autonomous agents make decisions fast. Too fast. Without a firewall layer, a misconfigured agent can:
Exfiltrate sensitive data through an unguarded API call
Hit internal endpoints it was never meant to reach
Fire DELETE requests that can't be undone
Leak credentials or tokens in outbound payloads
Airlock stops all of that — before it happens.
Agent Action Request
│
▼
┌───────────────────┐
│ Airlock Server │ POST /intercept
│ │
│ ┌─────────────┐ │
│ │ Rules Engine │ │ Scores: method, endpoint, payload, headers
│ └──────┬──────┘ │
│ │ │
│ ┌──────▼──────┐ │
│ │ Verdict │ │ ALLOW / QUARANTINE / BLOCK
│ └──────┬──────┘ │
│ │ │
│ ┌──────▼──────┐ │
│ │ Ledger │ │ Append-only, hash-chained, tamper-evident
│ └─────────────┘ │
└───────────────────┘
│
▼
200 ALLOW or 403 BLOCK
Endpoints
Method
Route
Description
POST
/intercept
Evaluate an action before it fires
POST
/rollback
Trigger rollback on a previously allowed action
GET
/ledger
Read the full immutable action log
GET
/verify
Verify ledger integrity (hash chain check)
GET
/health
Health check
Quickstart
git clone https://github.com/rcortez056-spec/airlock.git
cd airlock
node src/index.js
Server starts on port 3000 (configurable via PORT env var).
curl -X POST http://localhost:3000/intercept \
-H " Content-Type: application/json " \
-d ' {
"method": "POST",
"endpoint": "https://api.example.com/submit",
"payload": { "data": "clean payload" },
"agent_id": "my-agent",
"source": "relevance-ai"
} '
ALLOW response (200):
{
"allowed" : true ,
"verdict" : " ALLOW " ,
"score" : 0 ,
"reasons" : [],
"ledger_id" : " uuid-here " ,
"timestamp" : " 2026-12-04T... "
}
BLOCK response (403):
{
"allowed" : false ,
"verdict" : " BLOCK " ,
"score" : 75 ,
"reasons" : [ " Blocked endpoint pattern: /localhost/ " , " Endpoint failed format validation " ],
"ledger_id" : " uuid-here " ,
"timestamp" : " 2026-12-04T... "
}
Trigger a rollback
curl -X POST http://localhost:3000/rollback \
-H " Content-Type: application/json " \
-d ' { "ledger_id": "uuid-of-action", "reason": "Agent misfired" } '
Verify ledger integrity
curl http://localhost:3000/verify
Scoring Rules
Trigger
Score Added
Blocked HTTP method (DELETE)
+40
Blocked endpoint (localhost, internal, AWS metadata)
+50
Sensitive field in payload (api_key, secret, token, etc.)
+20 each
Sensitive field in headers
+15 each
Endpoint fails format validation
+25
Thresholds:
Every intercepted action is logged to ledger.jsonl as an append-only, hash-chained record. Each entry includes:
Hash of the previous entry (tamper-evident chain)
Action metadata (method, endpoint, agent_id, payload size)
The /verify endpoint checks the full chain and reports any tampering.
node src/test.js
All 13 tests pass. Covers: safe actions, blocked methods, sensitive payloads, internal endpoints, rollback, and ledger integrity.
Runtime: Node.js (zero dependencies)
Storage: Append-only JSONL ledger
Transport: HTTP (deploy behind your existing infrastructure)
Built by Ramon Cortez — AI Systems Architect
Part of the autonomous defense stack alongside:
GitBridge AI — GitHub event automation
Sentinel Guard Engine — pre-execution safety layer
Email Threat Detector — AI triage pipeline
Egress & API Action Firewall — intercepts outbound agent API calls, scores against a threat rules engine, and logs BLOCK/QUARANTINE/ALLOW verdicts to a tamper-evident SHA-256 hash-chained immutable ledger. Zero dependencies.
ramoncortezai-demos.vercel.app/airlock-demo.html Topics
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
