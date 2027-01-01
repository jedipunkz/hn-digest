---
source: "https://www.nerfcheck.com"
hn_url: "https://news.ycombinator.com/item?id=51143400"
title: "Gemini Neon Nerfed"
article_title: "NerfCheck | Community-Based AI Nerf Tracker"
image: "https://www.nerfcheck.com/api/og?tool=opus-5-6"
author: "frostbyte64"
captured_at: "2027-01-01T06:33:46Z"
capture_tool: "hn-digest"
hn_id: 51143400
score: 3
comments: 0
posted_at: "2027-01-01T05:53:23Z"
tags:
  - hacker-news
---

# Gemini Neon Nerfed

- HN: [51143400](https://news.ycombinator.com/item?id=51143400)
- Source: [www.nerfcheck.com](https://www.nerfcheck.com)
- Score: 3
- Comments: 0
- Posted: 2027-01-01T05:53:23Z

## Translation

Title: Gemini Neon Nerfed
Article title: NerfCheck | Community-Based AI Nerf Tracker
Description: Community-based live AI nerf tracker. Check if Claude, ChatGPT, or Gemini is nerfed right now using real-time crowd consensus, false refusals, usage limit drain, dumbed down outputs, and GitHub/forum/HN signals across Claude Opus 5.6, Sonnet 5.6, Opus 5.5, Fable 5.2, GPT-6.3 Astra, Gemini 4 Neon, Ge
[truncated]

Article text:
NerfCheck | Community-Based AI Nerf Tracker NerfCheck Live Reliability Incidents MCP & API Methodology Report Report nerf R Community-based AI nerf tracker · 296 live signals (24h) · Updated 06:26 UTC
Gemini 4 Neon is in a sustained nerf .
Claude Sonnet 5.6 2 in 24h Normal Claude Opus 5.5 19 in 24h Normal Claude Fable 5.2 6 in 24h Normal GPT-6.3 Astra 22 in 24h Normal Gemini 4 Neon 64 in 24h Spike Gemini 4 Carbon 6 in 24h Normal Gemini 4 Neon
Copy chart PNG Details Sustained nerf: 29 distinct user reports over 24h (19.3× crowd baseline · 37% Dumbed Down)
NerfCheck 0.0× 1.0× 2.0× 3.3× 4.0× 3.3× normal band 24h ago 18h 12h 6h Now Normal Band (0-3.3×) Elevated ( 3.3 - 5.3 ×) Nerf Spike (> 5.3 ×) Release Incident Top issue: Dumbed Down Direct crowd anomaly crowd p(24h) = <0.001 BH q= <0.001 φ= 2.2 RRR= 7.5× v 4.0 spec -> How is Gemini 4 Neon feeling?
Working normally Feels sharp Feels nerfed Pick symptom 24h consensus: 48 % Nerfed · 52 % Normal (n= 61 ) Top reported issues
Spike & recovery email alerts 1 selected Opus 5.6 GPT-6.3 Claude Code Gemini 4 Neon Gemini 4 Carbon + 8 more Notify me Live community notes
Anonymous developer notes, GitHub bug issues, official dev forums, Hacker News, and X signals. Submit a note and see it live instantly.
Add your note All live 123 Dev notes 21 GitHub, Forums, HN & X 102 HN Opus 5.6 / Refusals 11m ago Tell HN: Opus 5.5 is aggressively checking licenses
HN Claude Web / Refusals 15m ago Claude Fable refused deep research on Peptides, Cell engineering and mRNA
HN Gemini / Dumbed Down 32m ago Gemini Neon Nerfed
GitHub GPT-6.3 Astra / Dumbed Down 34m ago Repeated cybersecurity flags interrupting scientific software development in Codex
Forum ChatGPT / Codex / Usage Drain 43m ago Six holiday resets prove the Plus quota merge is not working — please answer
GitHub GPT-6.3 Astra / Dumbed Down 47m ago Possible False Positive in Codex Cybersecurity Safety Screening for an Insurance Calculation Project
GitHub GPT-6.3 Astra / Dumbed Down 1h ago constant false alarms about cybersecurity prevent getting anything done.
Forum Gemini / Usage Drain 1h ago [Bug] Gemini Team multi-seat orgs deadlock 429 QUOTA_EXHAUSTED (0s) at 1x Standard combined 7d quota
GitHub GPT-6.3 Astra / Dumbed Down 1h ago [Pro] Severe GPT-6.3 Astra regression and abnormal allowance consumption on a paid account (case #24636739)
Forum Gemini / Usage Drain 2h ago Claude/GPT quota dropped to 0% (5h) & 50% (Weekly) while only using Gemini models
GitHub Claude Code / Refusals 2h ago [BUG] Easel drops rate units and ranks $15/h above $1/min
GitHub Claude Code / Usage Drain 2h ago [BUG] Windows: Claude Code crashes with "panic: mid > len" whenever a tool call or API request fails
GitHub ChatGPT / Codex / Refusals 2h ago Codex Desktop: cybersecurity warning blocks 12 of 14 turns in one QA thread, including a request to report the bug
GitHub Fable 5.2 / Refusals 2h ago [Bug] Safeguard false positive flags legitimate coding message ("Fable 5.2 safeguards")
Follow live via Discord/Slack webhooks, RSS (/feed.xml), and @nerfcheck on X, or join the Email Alerts (Early Access) waitlist. Zero login.
All tools Opus 5.6 Sonnet 5.6 Opus 5.5 Fable 5.2 GPT-6.3 Astra Gemini 4 Neon Gemini 4 Carbon Claude Code Claude Web ChatGPT / Codex Cursor Gemini Antigravity Connect live webhook Live now: fires on verified NERF SPIKE events (6h cooldown). Zero account required. Disconnect existing webhook Prefer X? Follow @nerfcheck for live spike charts /feed.xml Event timeline
Official status incidents and npm CLI releases
Some purchases in the Claude iOS app failed or were delayed
Sign-in failing for Paid Users across X, grok.com, and the Grok Build command-line tool
Elevated errors for Voice and Grok Build
Degraded agent performance requests on Default and Grok models
Some Claude Code on the web and Claude Cowork sessions unresponsive
Why rely on live developer telemetry instead of synthetic benchmarks
Synthetic eval suites run on fixed schedules and small prompt sets, so they lag silent model regressions by hours or days and rarely catch usage-limit drain, ignored context, refusals, or tone shifts. NerfCheck status and evidence grading rely strictly on distinct-voter Working Normally and Nerf crowd votes (with 95% Wilson CIs), filtered GitHub/HN/X signals, and official provider incidents; external benchmarks are excluded from status scoring.
How spikes & confidence are calculated (Methodology v4.0)
Every model and coding tool is bucketed in 15-minute intervals, compared against a 28-day UTC spike-trimmed mean baseline (with weekday/diurnal adjustment, excluding the last 24h), and evaluated using exact Negative-Binomial p-values, Benjamini-Hochberg FDR, sequential NB-LLR CUSUM, and a FAERS site-traffic surge guard. Direct crowd consensus always displays exact distinct-voter sample size (n) and 95% Wilson confidence intervals, labeling n < 10 as low sample.
What models, symptoms & free API are included
NerfCheck monitors Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Fable 5.2, GPT-6.3 Astra, Gemini 4 Neon, and Gemini 4 Carbon alongside Claude Code, Claude Web, ChatGPT / Codex, Cursor, Gemini, and Antigravity. Users can anonymously vote Working Normally or log 7 nerf symptoms, compare models live head-to-head, and query the 100% free public JSON API, /llms.txt feed, and live SVG README badges with zero API key.
7-Day AI Reliability Leaderboard
Free AI Status MCP Server (/mcp)
Claude Code Statusline, tmux & Badges
GPT-6.3 Astra vs Gemini 4 Neon
GPT-6.3 Astra vs Gemini 4 Carbon
Best AI coding model right now
Cursor vs Claude Code reliability
Opus 5.5 vs GPT-6.3 reliability
Claude Code ignoring CLAUDE.md

## Original Extract

Community-based live AI nerf tracker. Check if Claude, ChatGPT, or Gemini is nerfed right now using real-time crowd consensus, false refusals, usage limit drain, dumbed down outputs, and GitHub/forum/HN signals across Claude Opus 5.6, Sonnet 5.6, Opus 5.5, Fable 5.2, GPT-6.3 Astra, Gemini 4 Neon, Ge
[truncated]

NerfCheck | Community-Based AI Nerf Tracker NerfCheck Live Reliability Incidents MCP & API Methodology Report Report nerf R Community-based AI nerf tracker · 296 live signals (24h) · Updated 06:26 UTC
Gemini 4 Neon is in a sustained nerf .
Claude Sonnet 5.6 2 in 24h Normal Claude Opus 5.5 19 in 24h Normal Claude Fable 5.2 6 in 24h Normal GPT-6.3 Astra 22 in 24h Normal Gemini 4 Neon 64 in 24h Spike Gemini 4 Carbon 6 in 24h Normal Gemini 4 Neon
Copy chart PNG Details Sustained nerf: 29 distinct user reports over 24h (19.3× crowd baseline · 37% Dumbed Down)
NerfCheck 0.0× 1.0× 2.0× 3.3× 4.0× 3.3× normal band 24h ago 18h 12h 6h Now Normal Band (0-3.3×) Elevated ( 3.3 - 5.3 ×) Nerf Spike (> 5.3 ×) Release Incident Top issue: Dumbed Down Direct crowd anomaly crowd p(24h) = <0.001 BH q= <0.001 φ= 2.2 RRR= 7.5× v 4.0 spec -> How is Gemini 4 Neon feeling?
Working normally Feels sharp Feels nerfed Pick symptom 24h consensus: 48 % Nerfed · 52 % Normal (n= 61 ) Top reported issues
Spike & recovery email alerts 1 selected Opus 5.6 GPT-6.3 Claude Code Gemini 4 Neon Gemini 4 Carbon + 8 more Notify me Live community notes
Anonymous developer notes, GitHub bug issues, official dev forums, Hacker News, and X signals. Submit a note and see it live instantly.
Add your note All live 123 Dev notes 21 GitHub, Forums, HN & X 102 HN Opus 5.6 / Refusals 11m ago Tell HN: Opus 5.5 is aggressively checking licenses
HN Claude Web / Refusals 15m ago Claude Fable refused deep research on Peptides, Cell engineering and mRNA
HN Gemini / Dumbed Down 32m ago Gemini Neon Nerfed
GitHub GPT-6.3 Astra / Dumbed Down 34m ago Repeated cybersecurity flags interrupting scientific software development in Codex
Forum ChatGPT / Codex / Usage Drain 43m ago Six holiday resets prove the Plus quota merge is not working — please answer
GitHub GPT-6.3 Astra / Dumbed Down 47m ago Possible False Positive in Codex Cybersecurity Safety Screening for an Insurance Calculation Project
GitHub GPT-6.3 Astra / Dumbed Down 1h ago constant false alarms about cybersecurity prevent getting anything done.
Forum Gemini / Usage Drain 1h ago [Bug] Gemini Team multi-seat orgs deadlock 429 QUOTA_EXHAUSTED (0s) at 1x Standard combined 7d quota
GitHub GPT-6.3 Astra / Dumbed Down 1h ago [Pro] Severe GPT-6.3 Astra regression and abnormal allowance consumption on a paid account (case #24636739)
Forum Gemini / Usage Drain 2h ago Claude/GPT quota dropped to 0% (5h) & 50% (Weekly) while only using Gemini models
GitHub Claude Code / Refusals 2h ago [BUG] Easel drops rate units and ranks $15/h above $1/min
GitHub Claude Code / Usage Drain 2h ago [BUG] Windows: Claude Code crashes with "panic: mid > len" whenever a tool call or API request fails
GitHub ChatGPT / Codex / Refusals 2h ago Codex Desktop: cybersecurity warning blocks 12 of 14 turns in one QA thread, including a request to report the bug
GitHub Fable 5.2 / Refusals 2h ago [Bug] Safeguard false positive flags legitimate coding message ("Fable 5.2 safeguards")
Follow live via Discord/Slack webhooks, RSS (/feed.xml), and @nerfcheck on X, or join the Email Alerts (Early Access) waitlist. Zero login.
All tools Opus 5.6 Sonnet 5.6 Opus 5.5 Fable 5.2 GPT-6.3 Astra Gemini 4 Neon Gemini 4 Carbon Claude Code Claude Web ChatGPT / Codex Cursor Gemini Antigravity Connect live webhook Live now: fires on verified NERF SPIKE events (6h cooldown). Zero account required. Disconnect existing webhook Prefer X? Follow @nerfcheck for live spike charts /feed.xml Event timeline
Official status incidents and npm CLI releases
Some purchases in the Claude iOS app failed or were delayed
Sign-in failing for Paid Users across X, grok.com, and the Grok Build command-line tool
Elevated errors for Voice and Grok Build
Degraded agent performance requests on Default and Grok models
Some Claude Code on the web and Claude Cowork sessions unresponsive
Why rely on live developer telemetry instead of synthetic benchmarks
Synthetic eval suites run on fixed schedules and small prompt sets, so they lag silent model regressions by hours or days and rarely catch usage-limit drain, ignored context, refusals, or tone shifts. NerfCheck status and evidence grading rely strictly on distinct-voter Working Normally and Nerf crowd votes (with 95% Wilson CIs), filtered GitHub/HN/X signals, and official provider incidents; external benchmarks are excluded from status scoring.
How spikes & confidence are calculated (Methodology v4.0)
Every model and coding tool is bucketed in 15-minute intervals, compared against a 28-day UTC spike-trimmed mean baseline (with weekday/diurnal adjustment, excluding the last 24h), and evaluated using exact Negative-Binomial p-values, Benjamini-Hochberg FDR, sequential NB-LLR CUSUM, and a FAERS site-traffic surge guard. Direct crowd consensus always displays exact distinct-voter sample size (n) and 95% Wilson confidence intervals, labeling n < 10 as low sample.
What models, symptoms & free API are included
NerfCheck monitors Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Fable 5.2, GPT-6.3 Astra, Gemini 4 Neon, and Gemini 4 Carbon alongside Claude Code, Claude Web, ChatGPT / Codex, Cursor, Gemini, and Antigravity. Users can anonymously vote Working Normally or log 7 nerf symptoms, compare models live head-to-head, and query the 100% free public JSON API, /llms.txt feed, and live SVG README badges with zero API key.
7-Day AI Reliability Leaderboard
Free AI Status MCP Server (/mcp)
Claude Code Statusline, tmux & Badges
GPT-6.3 Astra vs Gemini 4 Neon
GPT-6.3 Astra vs Gemini 4 Carbon
Best AI coding model right now
Cursor vs Claude Code reliability
Opus 5.5 vs GPT-6.3 reliability
Claude Code ignoring CLAUDE.md
