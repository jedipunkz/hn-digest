---
source: "https://github.com/Francesco149/claude-routing-watch"
hn_url: "https://news.ycombinator.com/item?id=51004322"
title: "Evidence of silent model routing shifts in Claude"
article_title: "GitHub - Francesco149/claude-routing-watch: Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests · GitHub"
image: "https://opengraph.githubassets.com/8fa1ecf335b3ec9e57b794777cdc7057e18e08d98f07846d80eb5784b24568c0/Francesco149/claude-routing-watch"
author: "gtirloni"
captured_at: "2026-12-22T11:01:59Z"
capture_tool: "hn-digest"
hn_id: 51004322
score: 2
comments: 0
posted_at: "2026-12-22T10:05:40Z"
tags:
  - hacker-news
---

# Evidence of silent model routing shifts in Claude

- HN: [51004322](https://news.ycombinator.com/item?id=51004322)
- Source: [github.com](https://github.com/Francesco149/claude-routing-watch)
- Score: 2
- Comments: 0
- Posted: 2026-12-22T10:05:40Z

## Translation

Title: Evidence of silent model routing shifts in Claude
Article title: GitHub - Francesco149/claude-routing-watch: Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests · GitHub
Description: Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests - Francesco149/claude-routing-watch

Article text:
GitHub - Francesco149/claude-routing-watch: Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests · GitHub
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
Francesco149
claude-routing-watch Public Notifications You must be signed in to change notification settings
Star 22 ( 22 ) You must be signed in to star a repository
Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests
Readme MIT license Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
6 Commits 6 Commits Folders and files
AGENT_SETUP.md AGENT_SETUP.md LICENSE LICENSE README.md README.md REDDIT_POST.md REDDIT_POST.md routing_watch.py routing_watch.py View all files Repository files navigation
recording_2026-12-21_07-02-49_redacted.mp4
Empirical forensics and lightweight Claude Code hooks for detecting silent server-side model/routing flips , compute starvation , and stealth A/B tests in Claude Code JSONL transcripts.
Empirical Findings (Oct 17 – Dec 21, 2026 — 94,112 Opus Requests Across 542 Sessions)
Across two months of Claude Code JSONL transcripts on three machines ( 58,689 medium + 35,419 xhigh + low / high probes , all under the exact same claude-opus-5-5 model ID), two distinct server-side Opus routings were observed with different internal numeric effort scales:
(These are different models' internal scales, not "higher number = more effort": medium = 4 on Routing A thinks ~2× more often, ~2× deeper, and writes ~2.3× longer outputs than medium = 10 on Routing B.)
Routing A ( 3 / 4 / 8 / 25 — confirmed to be claude-opus-5-6 ) : fast, thorough, consistent warm cache-hit TTFT up to 1M context, skips thinking on only ~14% ( xhigh ) / ~16–24% ( medium ) of turns, and heavily batches parallel tool calls. Observed across multiple stealth A/B waves under claude-opus-5-5 starting Dec 10 ( medium ) and Dec 15 / Dec 19–20 ( xhigh + medium ).
Routing B ( 5 / 10 / 15 / 40 — claude-opus-5-5 ) : skips thinking on ~31–36% ( xhigh ) / ~33–40% ( medium ) of turns, rarely batches parallel Bash calls, and exhibits a sharp warm-TTFT cliff above 500k context in Dec 6, Dec 13, and Dec 20–21 xhigh sessions.
At 2026-12-20 20:00:00 UTC , the backend silently flipped mid-session from Routing A ( 25 ) → Routing B ( 40 ) across active xhigh sessions (and a medium session on another machine flipped with a full cache wipe at 20:53:26 UTC ).
Update (Dec 21, 2026): Routing A Confirmed as claude-opus-5-6 & Causal Proof of atis
1. Direct Confirmation of claude-opus-5-6 ( 3 / 4 / 8 / 25 )
@anthropic-ai/claude-code@2.1.354 (now latest on npm) introduced claude-opus-5-6 / opus_5_6_prompt_bundle and natively resolves "model": "opus" to claude-opus-5-6 without any model pinning. Querying claude-opus-5-6 directly confirms:
Accounts with access (tested on Ultra) receive claude-opus-5-6 directly with empty atis-latch , returning the exact Routing A numeric effort scale ( low=3, medium=4, high=8, xhigh=25 ).
Accounts without access (tested on Pro prior to broader rollout) received 404 not_found_error ( "There's an issue with the selected model (claude-opus-5-6). It may not exist or you may not have access to it." ).
Works on older Claude Code binaries too : --model claude-opus-5-6 works on 2.1.336 and 2.1.353 as well as 2.1.354 , though older binaries ( <= 2.1.353 ) still resolve unpinned "model": "opus" to claude-opus-5-5 ( 40 ).
2. Check If Your Account Has Direct Access to claude-opus-5-6
Update to 2.1.354+ ( claude update ) and run a quick 1-turn probe (no tools, no session saved):
claude -p --tools " " --no-session-persistence --model claude-opus-5-6 --effort xhigh \
" Reply with ONLY your internal numeric reasoning effort level (just the number). "
If it replies 25 , your account has direct access to Opus 5.6 (bypassing the claude-opus-5-5 atis A/B lottery).
On 2.1.354+ , "model": "opus" routes to claude-opus-5-6 automatically with no extra config. If you are on an older binary ( <= 2.1.353 , e.g., before the VS Code extension updates), you can temporarily route opus (default sessions + subagents) to claude-opus-5-6 via ~/.claude/settings.json (remember to remove the pin once updated so future Opus releases aren't pinned to 5.6):
{
"model" : " opus " ,
"env" : {
"ANTHROPIC_DEFAULT_OPUS_MODEL" : " claude-opus-5-6 "
}
}
3. Correlation with 49Agents' atis Research & Direct Causal Proof
49Agents independently documented that Claude Code downloads a hidden per-account/model atis string on startup, caches it on disk, and sends it back on requests — causing tool calls per request to jump from 1.27 (no atis ) to 3.20 (with atis ), and from 1.16–1.25 to 6.14–6.83 on a controlled 5-question benchmark.
Inspecting Claude Code ( 2.1.336 – 2.1.354 ) and our local transcripts confirms this is the exact same mechanism behind Routing A vs Routing B:
Mechanism: Claude Code fetches /api/oauth/operon/client_data , caches data.atis in ~/.claude.json under clientDataCacheSlots["bi1-<hash>"] (keyed by org, model, entrypoint, and cc_version ), latches it as atis-latch , and sends it to first-party endpoints ( x-cc-atis-current ).
Tool-calls-per-request correlation across 22,700+ local Opus 5.5 requests:
Causal A/B test on the same enrolled account ( claude-opus-5-5 , xhigh , same 2.1.353 binary, same entrypoint, isolated CLAUDE_CONFIG_DIR ):
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 + cached Routing-A atis kept → xhigh = 25 (Routing A / Opus 5.6)
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 + atis removed → xhigh = 40 (Routing B / Opus 5.5)
atis removed without CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 → immediately re-downloaded atis from /api/oauth/operon/client_data and returned xhigh = 25 (reproducing 49Agents §05).
Server-side account binding & version gating:
Injecting an enrolled account's Routing-A atis into a non-enrolled account's cache slot latches the string locally, but the server still routes it to xhigh = 40 . You can opt out of an enrolled arm by stripping atis + disabling client_data fetches, but you cannot opt into another account's arm.
/api/oauth/operon/client_data also gates atis by client version/entrypoint (e.g., on the same enrolled account, 2.1.353 claude-vscode received the Routing-A atis while 2.1.336 and 2.1.354 received None → xhigh = 40 ).
What did NOT change in the JSONL metadata
Static fields remained identical across both routings:
message.model , requestedModel , effort , perTurnEffort , output_config.effort , thinking ( adaptive / updates ), max_tokens ( 128000 )
usage.speed ( "standard" ), usage.service_tier ( "standard" ), usage.inference_geo ( "global" )
api-request-route , and thinking.signature protobuf header structure (field 1 is a shared protocol epoch across models — 18 → 19 → 20 → 36 over Oct–Dec — not an Opus checkpoint ID)
Within an already-running session, atis-latch did not change during the mid-session flip (see atis-latch note below for fresh session starts).
Four Independent Signatures That Reliably Separate Them
1. Exact Mid-Session Flip Marker: Simultaneous 0-Byte Full Prompt Cache Wipe
When the backend switches checkpoints/clusters mid-session, even the cached system prompt (~13k tokens) misses completely ( cache_read_input_tokens == 0 , cache_creation_input_tokens == full_context ) with diagnostics.cache_miss_reason.type == "messages_changed" on a normal turn ( <50 min gap, not compaction).
Across all 44.5 hours, only two non-compaction full cache wipes occurred — simultaneously right after 20:00:00 UTC :
(Additional mid-session messages_changed full cache wipes were also observed on medium sessions at experiment wave boundaries: 2026-12-17 22:34:08Z ( 424k → 0k read / 426k create , 3.8 min gap) and 2026-12-20 20:53:26Z ( 611k → 0k read / 612k create , 29.6 min gap).)
Measuring exact warm TTFT from the JSONL ( (first_thinking_ts - api_request.timestamp) - thinkingDurationMs/1000 , filtered to warm cache hits with cache_read >= 20k , cache_create < 20k , first_thinking_tms >= 50 ):
There is zero overlap between Routing A's p90 ( 1.8–2.2s ) and Routing B's p10 ( 3.3–4.6s ) above 500k context. Even inside a single session that started after 20:00Z (Session C), warm TTFT jumped vertically from 0.89s ( 450–500k ) to 3.99s ( 500–550k , minimum 2.88s across 95 requests >500k).
Metric (Opus xhigh )
Routing A ( xhigh = 25 )
Routing B ( xhigh = 40 )
Zero-thinking turns ( thinking_tokens == 0 )
14.1% (range 9–24%)
30–36% (~2.3× higher)
Median thinking tokens / turn
208
126 (~40% less)
Median thinking tok/s
106.6 tok/s
78–95 tok/s (above 500k)
Median wall-clock output tok/s
118.2 tok/s
55–76 tok/s (above 500k)
Per-session before/after proof (same session, same task, split at 20:00:00 UTC ):
The same behavioral split shows up clearly at medium effort and in parallel tool-call batching (measured on turns where the first tool is Bash within the same project, to avoid tool-mix confounders):
atis-latch (session-start routing/experiment arm ID): As the community has also observed, atis-latch records the session's assigned routing arm at session start. Through Dec 20, empty atis correlated with 5/10/15/40 and nonempty 16-hex (or signed v1.<16-hex>... ) values correlated with 3/4/8/25 waves going back to Dec 10. Starting Dec 21 00:45Z , 5/10/15/40 sessions also began receiving a nonempty 16-hex atis-latch — confirming it is a routing arm ID rather than a static empty/nonempty flag. Ongoing sessions keep their initial latch string across a mid-session flip, so atis-latch is useful at session start, not for detecting mid-session flips.
Is Current Opus 5.5 Degraded Compared to Oldest 5.5 (Oct–Nov)?
Reanalyzing the full 2-month archive (Oct 17–Nov 5 xhigh , Nov 5–Dec 20 medium , Dec 6–21 xhigh across 3 machines):
No behavioral fingerprint in the logs definitively proves current 5.5 is degraded vs. oldest 5.5. Controlling for a mid-November narration token-accounting change (which moved standalone narration tokens out of thinking_tokens between Nov 14 and Nov 20) and tool-mix differences, the oldest 5.5 sessions and current 5.5 sessions look broadly flat on:
Per-session zero-thinking rate ( xhigh : 26–33% Oct–Nov vs 31–32% Dec; medium : 42.5% → 32.7% )
Pure-thinking token median ( xhigh : 165–211 Oct–Nov vs 176–178 Dec; medium : 106 → 122–132 )
Output token length, clean thinking decode speed ( 90–104 tok/s ), Bash-controlled parallelism, and tool/Edit/Bash error rates ( ~1–2% )
What did clearly regress is >500k warm-TTFT serving latency: 0/27 Oct–Nov xhigh crossings and 0/32 Nov medium crossings had a >500k cliff (median 1.40s above 500k), whereas Dec 6, Dec 13, and 100% of Dec 20 post- 20:00Z xhigh sessions jumped +2.0s to +3.1s around 500k ( 3.9–6.0s

[truncated]

## Original Extract

Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests - Francesco149/claude-routing-watch

GitHub - Francesco149/claude-routing-watch: Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests · GitHub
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
Francesco149
claude-routing-watch Public Notifications You must be signed in to change notification settings
Star 22 ( 22 ) You must be signed in to star a repository
Empirical forensics & Claude Code hooks for detecting silent server-side routing flips, >500k warm-TTFT cliffs, and stealth A/B tests
Readme MIT license Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
6 Commits 6 Commits Folders and files
AGENT_SETUP.md AGENT_SETUP.md LICENSE LICENSE README.md README.md REDDIT_POST.md REDDIT_POST.md routing_watch.py routing_watch.py View all files Repository files navigation
recording_2026-12-21_07-02-49_redacted.mp4
Empirical forensics and lightweight Claude Code hooks for detecting silent server-side model/routing flips , compute starvation , and stealth A/B tests in Claude Code JSONL transcripts.
Empirical Findings (Oct 17 – Dec 21, 2026 — 94,112 Opus Requests Across 542 Sessions)
Across two months of Claude Code JSONL transcripts on three machines ( 58,689 medium + 35,419 xhigh + low / high probes , all under the exact same claude-opus-5-5 model ID), two distinct server-side Opus routings were observed with different internal numeric effort scales:
(These are different models' internal scales, not "higher number = more effort": medium = 4 on Routing A thinks ~2× more often, ~2× deeper, and writes ~2.3× longer outputs than medium = 10 on Routing B.)
Routing A ( 3 / 4 / 8 / 25 — confirmed to be claude-opus-5-6 ) : fast, thorough, consistent warm cache-hit TTFT up to 1M context, skips thinking on only ~14% ( xhigh ) / ~16–24% ( medium ) of turns, and heavily batches parallel tool calls. Observed across multiple stealth A/B waves under claude-opus-5-5 starting Dec 10 ( medium ) and Dec 15 / Dec 19–20 ( xhigh + medium ).
Routing B ( 5 / 10 / 15 / 40 — claude-opus-5-5 ) : skips thinking on ~31–36% ( xhigh ) / ~33–40% ( medium ) of turns, rarely batches parallel Bash calls, and exhibits a sharp warm-TTFT cliff above 500k context in Dec 6, Dec 13, and Dec 20–21 xhigh sessions.
At 2026-12-20 20:00:00 UTC , the backend silently flipped mid-session from Routing A ( 25 ) → Routing B ( 40 ) across active xhigh sessions (and a medium session on another machine flipped with a full cache wipe at 20:53:26 UTC ).
Update (Dec 21, 2026): Routing A Confirmed as claude-opus-5-6 & Causal Proof of atis
1. Direct Confirmation of claude-opus-5-6 ( 3 / 4 / 8 / 25 )
@anthropic-ai/claude-code@2.1.354 (now latest on npm) introduced claude-opus-5-6 / opus_5_6_prompt_bundle and natively resolves "model": "opus" to claude-opus-5-6 without any model pinning. Querying claude-opus-5-6 directly confirms:
Accounts with access (tested on Ultra) receive claude-opus-5-6 directly with empty atis-latch , returning the exact Routing A numeric effort scale ( low=3, medium=4, high=8, xhigh=25 ).
Accounts without access (tested on Pro prior to broader rollout) received 404 not_found_error ( "There's an issue with the selected model (claude-opus-5-6). It may not exist or you may not have access to it." ).
Works on older Claude Code binaries too : --model claude-opus-5-6 works on 2.1.336 and 2.1.353 as well as 2.1.354 , though older binaries ( <= 2.1.353 ) still resolve unpinned "model": "opus" to claude-opus-5-5 ( 40 ).
2. Check If Your Account Has Direct Access to claude-opus-5-6
Update to 2.1.354+ ( claude update ) and run a quick 1-turn probe (no tools, no session saved):
claude -p --tools " " --no-session-persistence --model claude-opus-5-6 --effort xhigh \
" Reply with ONLY your internal numeric reasoning effort level (just the number). "
If it replies 25 , your account has direct access to Opus 5.6 (bypassing the claude-opus-5-5 atis A/B lottery).
On 2.1.354+ , "model": "opus" routes to claude-opus-5-6 automatically with no extra config. If you are on an older binary ( <= 2.1.353 , e.g., before the VS Code extension updates), you can temporarily route opus (default sessions + subagents) to claude-opus-5-6 via ~/.claude/settings.json (remember to remove the pin once updated so future Opus releases aren't pinned to 5.6):
{
"model" : " opus " ,
"env" : {
"ANTHROPIC_DEFAULT_OPUS_MODEL" : " claude-opus-5-6 "
}
}
3. Correlation with 49Agents' atis Research & Direct Causal Proof
49Agents independently documented that Claude Code downloads a hidden per-account/model atis string on startup, caches it on disk, and sends it back on requests — causing tool calls per request to jump from 1.27 (no atis ) to 3.20 (with atis ), and from 1.16–1.25 to 6.14–6.83 on a controlled 5-question benchmark.
Inspecting Claude Code ( 2.1.336 – 2.1.354 ) and our local transcripts confirms this is the exact same mechanism behind Routing A vs Routing B:
Mechanism: Claude Code fetches /api/oauth/operon/client_data , caches data.atis in ~/.claude.json under clientDataCacheSlots["bi1-<hash>"] (keyed by org, model, entrypoint, and cc_version ), latches it as atis-latch , and sends it to first-party endpoints ( x-cc-atis-current ).
Tool-calls-per-request correlation across 22,700+ local Opus 5.5 requests:
Causal A/B test on the same enrolled account ( claude-opus-5-5 , xhigh , same 2.1.353 binary, same entrypoint, isolated CLAUDE_CONFIG_DIR ):
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 + cached Routing-A atis kept → xhigh = 25 (Routing A / Opus 5.6)
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 + atis removed → xhigh = 40 (Routing B / Opus 5.5)
atis removed without CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 → immediately re-downloaded atis from /api/oauth/operon/client_data and returned xhigh = 25 (reproducing 49Agents §05).
Server-side account binding & version gating:
Injecting an enrolled account's Routing-A atis into a non-enrolled account's cache slot latches the string locally, but the server still routes it to xhigh = 40 . You can opt out of an enrolled arm by stripping atis + disabling client_data fetches, but you cannot opt into another account's arm.
/api/oauth/operon/client_data also gates atis by client version/entrypoint (e.g., on the same enrolled account, 2.1.353 claude-vscode received the Routing-A atis while 2.1.336 and 2.1.354 received None → xhigh = 40 ).
What did NOT change in the JSONL metadata
Static fields remained identical across both routings:
message.model , requestedModel , effort , perTurnEffort , output_config.effort , thinking ( adaptive / updates ), max_tokens ( 128000 )
usage.speed ( "standard" ), usage.service_tier ( "standard" ), usage.inference_geo ( "global" )
api-request-route , and thinking.signature protobuf header structure (field 1 is a shared protocol epoch across models — 18 → 19 → 20 → 36 over Oct–Dec — not an Opus checkpoint ID)
Within an already-running session, atis-latch did not change during the mid-session flip (see atis-latch note below for fresh session starts).
Four Independent Signatures That Reliably Separate Them
1. Exact Mid-Session Flip Marker: Simultaneous 0-Byte Full Prompt Cache Wipe
When the backend switches checkpoints/clusters mid-session, even the cached system prompt (~13k tokens) misses completely ( cache_read_input_tokens == 0 , cache_creation_input_tokens == full_context ) with diagnostics.cache_miss_reason.type == "messages_changed" on a normal turn ( <50 min gap, not compaction).
Across all 44.5 hours, only two non-compaction full cache wipes occurred — simultaneously right after 20:00:00 UTC :
(Additional mid-session messages_changed full cache wipes were also observed on medium sessions at experiment wave boundaries: 2026-12-17 22:34:08Z ( 424k → 0k read / 426k create , 3.8 min gap) and 2026-12-20 20:53:26Z ( 611k → 0k read / 612k create , 29.6 min gap).)
Measuring exact warm TTFT from the JSONL ( (first_thinking_ts - api_request.timestamp) - thinkingDurationMs/1000 , filtered to warm cache hits with cache_read >= 20k , cache_create < 20k , first_thinking_tms >= 50 ):
There is zero overlap between Routing A's p90 ( 1.8–2.2s ) and Routing B's p10 ( 3.3–4.6s ) above 500k context. Even inside a single session that started after 20:00Z (Session C), warm TTFT jumped vertically from 0.89s ( 450–500k ) to 3.99s ( 500–550k , minimum 2.88s across 95 requests >500k).
Metric (Opus xhigh )
Routing A ( xhigh = 25 )
Routing B ( xhigh = 40 )
Zero-thinking turns ( thinking_tokens == 0 )
14.1% (range 9–24%)
30–36% (~2.3× higher)
Median thinking tokens / turn
208
126 (~40% less)
Median thinking tok/s
106.6 tok/s
78–95 tok/s (above 500k)
Median wall-clock output tok/s
118.2 tok/s
55–76 tok/s (above 500k)
Per-session before/after proof (same session, same task, split at 20:00:00 UTC ):
The same behavioral split shows up clearly at medium effort and in parallel tool-call batching (measured on turns where the first tool is Bash within the same project, to avoid tool-mix confounders):
atis-latch (session-start routing/experiment arm ID): As the community has also observed, atis-latch records the session's assigned routing arm at session start. Through Dec 20, empty atis correlated with 5/10/15/40 and nonempty 16-hex (or signed v1.<16-hex>... ) values correlated with 3/4/8/25 waves going back to Dec 10. Starting Dec 21 00:45Z , 5/10/15/40 sessions also began receiving a nonempty 16-hex atis-latch — confirming it is a routing arm ID rather than a static empty/nonempty flag. Ongoing sessions keep their initial latch string across a mid-session flip, so atis-latch is useful at session start, not for detecting mid-session flips.
Is Current Opus 5.5 Degraded Compared to Oldest 5.5 (Oct–Nov)?
Reanalyzing the full 2-month archive (Oct 17–Nov 5 xhigh , Nov 5–Dec 20 medium , Dec 6–21 xhigh across 3 machines):
No behavioral fingerprint in the logs definitively proves current 5.5 is degraded vs. oldest 5.5. Controlling for a mid-November narration token-accounting change (which moved standalone narration tokens out of thinking_tokens between Nov 14 and Nov 20) and tool-mix differences, the oldest 5.5 sessions and current 5.5 sessions look broadly flat on:
Per-session zero-thinking rate ( xhigh : 26–33% Oct–Nov vs 31–32% Dec; medium : 42.5% → 32.7% )
Pure-thinking token median ( xhigh : 165–211 Oct–Nov vs 176–178 Dec; medium : 106 → 122–132 )
Output token length, clean thinking decode speed ( 90–104 tok/s ), Bash-controlled parallelism, and tool/Edit/Bash error rates ( ~1–2% )
What did clearly regress is >500k warm-TTFT serving latency: 0/27 Oct–Nov xhigh crossings and 0/32 Nov medium crossings had a >500k cliff (median 1.40s above 500k), whereas Dec 6, Dec 13, and 100% of Dec 20 post- 20:00Z xhigh sessions jumped +2.0s to +3.1s around 500k ( 3.9–6.0s

[truncated]
