---
source: "https://www.qurren.com/reports/ai-companies-ship-retired-models"
hn_url: "https://news.ycombinator.com/item?id=50760937"
title: "We scanned 47 AI coding companies; 1 in 5 ships a retired AI model"
article_title: "We scanned 47 AI coding companies: 1 in 5 ships an AI model that's already retired · Qurren"
image: "https://www.qurren.com/og-report-retired-models.png"
author: "danlboross"
captured_at: "2026-12-04T14:24:30Z"
capture_tool: "hn-digest"
hn_id: 50760937
score: 1
comments: 0
posted_at: "2026-12-04T14:05:46Z"
tags:
  - hacker-news
---

# We scanned 47 AI coding companies; 1 in 5 ships a retired AI model

- HN: [50760937](https://news.ycombinator.com/item?id=50760937)
- Source: [www.qurren.com](https://www.qurren.com/reports/ai-companies-ship-retired-models)
- Score: 1
- Comments: 0
- Posted: 2026-12-04T14:05:46Z

## Translation

Title: We scanned 47 AI coding companies; 1 in 5 ships a retired AI model
Article title: We scanned 47 AI coding companies: 1 in 5 ships an AI model that's already retired · Qurren
Description: A scan of 77 public repos from 47 companies that build AI coding products: 10 call a model the provider has already switched off, 36 run a dependency a major version behind, 27 use outdated GitHub Actions. Method and limits on the page.

Article text:
Qurren
Open source
API
Integrations
Docs
Trust
Contact sales
Get an API key
Open source CLI, MCP, Action
API Pay per call
Integrations
Docs
Trust
Changelog
Status
Contact sales
Sign in
Report
We scanned 47 AI coding companies. 1 in 5 ships an AI model that's already retired.
In 10 of 47 companies that build AI coding products, the product code still calls a model the provider has switched off. Those requests fail today. We also looked at dependencies, runtimes and CI. Here is what we found, how we counted, and what to do about it.
Published 4 Dec 2026 77 public repos, scanned 3 Dec 2026 3-minute read
10 call an already-retired model 2 more call one that retires soon One square per company, product code only
What we found
Share of the 47 companies with at least one finding of each kind. Product code means everything except tests, benchmarks and fixtures, so CI workflows, Dockerfiles and config count.
With tests included, 19 of 47 have a retired or retiring model somewhere.
A model name that was right when the code was written can be switched off a year later, and nothing in CI notices until requests fail. Nine companies use a model that OpenAI retires on 11 December 2026: gpt-5 , gpt-5-mini or gpt-5-nano . These are the retired or retiring names we found outside tests, with the number of companies:
36 of 47 companies have at least one dependency a full major version behind: 1,172 in total, a median of 11 per company and 130 at most. Even the starter templates some app builders generate every new app from are behind: React 18, Tailwind 3, Zod 3 and Expo 54, where React 19, Tailwind 4, Zod 4 and Expo 58 are current.
In CI, 29 companies run Node below the current LTS somewhere, and 8 still run an end-of-life runtime. actions/checkout@v4 alone shows up at 20 companies; v7 is current.
None of this is carelessness. These are fast teams, and more and more of their code is written by agents. Agents write versions and model names from memory, and that memory is months or years old.
A hand-picked sample of 50 companies that build AI coding products: 20 app builders, 15 code review, PR and test tools, 8 coding agents and IDE extensions, 5 upgrade and security tools, 2 agencies. 3 have no public code, so we scanned 47 companies and 77 public repos.
Scanned on 3 December 2026 with qurren 0.6.0 ( qurren check ), against facts dated that day. It reads manifests, CI files, Dockerfiles and source text. No code was run.
Findings in tests, benchmarks and fixtures are counted separately. A model name counts wherever it appears as text, so a few hits are in comments or price tables.
This is a field note, not a survey. The sample is small and picked by hand, public repos may differ from what runs in production, and repos change after the scan date.
We name no companies and quote no code. Only totals are published.
Give your agents today's facts
Free and open source. One command sets up Claude Code, Codex and Cursor on your machine, so the agent looks up current model names, package versions, Actions and runtimes before it writes them.
Copy
Run it for the whole team
The Team API gives every agent, CI job and product the same current facts with one key. 1,000 calls free every month, then €0.005 per call. Hosted in the EU.
To scan a repo yourself: npx -y qurren@latest check in its folder.
Qurren
Today's model names, package versions, GitHub Actions and runtimes for AI coding agents. Free and open source for developers, a pay-per-call API for companies. Built and hosted in the EU.

## Original Extract

A scan of 77 public repos from 47 companies that build AI coding products: 10 call a model the provider has already switched off, 36 run a dependency a major version behind, 27 use outdated GitHub Actions. Method and limits on the page.

Qurren
Open source
API
Integrations
Docs
Trust
Contact sales
Get an API key
Open source CLI, MCP, Action
API Pay per call
Integrations
Docs
Trust
Changelog
Status
Contact sales
Sign in
Report
We scanned 47 AI coding companies. 1 in 5 ships an AI model that's already retired.
In 10 of 47 companies that build AI coding products, the product code still calls a model the provider has switched off. Those requests fail today. We also looked at dependencies, runtimes and CI. Here is what we found, how we counted, and what to do about it.
Published 4 Dec 2026 77 public repos, scanned 3 Dec 2026 3-minute read
10 call an already-retired model 2 more call one that retires soon One square per company, product code only
What we found
Share of the 47 companies with at least one finding of each kind. Product code means everything except tests, benchmarks and fixtures, so CI workflows, Dockerfiles and config count.
With tests included, 19 of 47 have a retired or retiring model somewhere.
A model name that was right when the code was written can be switched off a year later, and nothing in CI notices until requests fail. Nine companies use a model that OpenAI retires on 11 December 2026: gpt-5 , gpt-5-mini or gpt-5-nano . These are the retired or retiring names we found outside tests, with the number of companies:
36 of 47 companies have at least one dependency a full major version behind: 1,172 in total, a median of 11 per company and 130 at most. Even the starter templates some app builders generate every new app from are behind: React 18, Tailwind 3, Zod 3 and Expo 54, where React 19, Tailwind 4, Zod 4 and Expo 58 are current.
In CI, 29 companies run Node below the current LTS somewhere, and 8 still run an end-of-life runtime. actions/checkout@v4 alone shows up at 20 companies; v7 is current.
None of this is carelessness. These are fast teams, and more and more of their code is written by agents. Agents write versions and model names from memory, and that memory is months or years old.
A hand-picked sample of 50 companies that build AI coding products: 20 app builders, 15 code review, PR and test tools, 8 coding agents and IDE extensions, 5 upgrade and security tools, 2 agencies. 3 have no public code, so we scanned 47 companies and 77 public repos.
Scanned on 3 December 2026 with qurren 0.6.0 ( qurren check ), against facts dated that day. It reads manifests, CI files, Dockerfiles and source text. No code was run.
Findings in tests, benchmarks and fixtures are counted separately. A model name counts wherever it appears as text, so a few hits are in comments or price tables.
This is a field note, not a survey. The sample is small and picked by hand, public repos may differ from what runs in production, and repos change after the scan date.
We name no companies and quote no code. Only totals are published.
Give your agents today's facts
Free and open source. One command sets up Claude Code, Codex and Cursor on your machine, so the agent looks up current model names, package versions, Actions and runtimes before it writes them.
Copy
Run it for the whole team
The Team API gives every agent, CI job and product the same current facts with one key. 1,000 calls free every month, then €0.005 per call. Hosted in the EU.
To scan a repo yourself: npx -y qurren@latest check in its folder.
Qurren
Today's model names, package versions, GitHub Actions and runtimes for AI coding agents. Free and open source for developers, a pay-per-call API for companies. Built and hosted in the EU.
