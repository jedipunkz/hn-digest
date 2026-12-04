---
source: "https://www.parseable.com/blog/total-tokens-to-root-cause"
hn_url: "https://news.ycombinator.com/item?id=50760868"
title: "Tokens to root cause: AI agent costs on Grafana LGTM, ClickHouse and Parseable"
article_title: "Total tokens to root cause"
image: "https://www.parseable.com/blogs/static/ttrc/blog-banner-paper.webp"
author: "pkb_98"
captured_at: "2026-12-04T14:24:34Z"
capture_tool: "hn-digest"
hn_id: 50760868
score: 2
comments: 1
posted_at: "2026-12-04T14:01:54Z"
tags:
  - hacker-news
---

# Tokens to root cause: AI agent costs on Grafana LGTM, ClickHouse and Parseable

- HN: [50760868](https://news.ycombinator.com/item?id=50760868)
- Source: [www.parseable.com](https://www.parseable.com/blog/total-tokens-to-root-cause)
- Score: 2
- Comments: 1
- Posted: 2026-12-04T14:01:54Z

## Translation

Title: Tokens to root cause: AI agent costs on Grafana LGTM, ClickHouse and Parseable
Article title: Total tokens to root cause
Description: We gave one AI agent the same 24 hours of telemetry on Grafana LGTM, ClickHouse and Parseable and asked it 30 incident questions. Accuracy was 96.7% to 100% on all three, and a correct answer cost 2.7 times as much on Grafana LGTM as on ClickHouse.

Article text:
Total tokens to root cause Upcoming event: Rewriting the SRE Book for the AI Era with Niall Murphy Dec 9, 2026 December 9, 2026 10:30 AM ET Register Upcoming event: Rewriting the SRE Book for the AI Era with Niall Murphy December 9, 2026 10:30 AM ET Register Home
Parseable Cloud Back Comparisons Engineering AI Infrastructure Total tokens to root cause
Explain with AI Table of contents
Historically, SREs were the ones reading telemetry during an incident. They opened dashboards, wrote ad hoc queries and pieced the story together. More and more teams now hand that first pass to an AI agent. Agents read telemetry through the Model Context Protocol (MCP), a standard way for a data system to give an agent a set of tools it can call. Almost every observability system ships an MCP server.
The cost of a human on-call is pretty well defined. It is natural to wonder - what does it cost for an agent to work an incident on a stack? We set out to measure this cost. We decided to measure this across different observability stacks to understand how the architecture and tooling affect the agent's efficiency and cost. We chose Grafana LGTM stack, ClickHouse and Parseable to compare the cost.
To find and compare the cost, we sent 24 hours of synthetic telemetry into all three, and asked an AI agent 30 questions (related to the incident) on each. We asked the same question five times, with two Claude models. The agent got 96.7% to 100% of its attempts right on every stack. However the cost varied significantly. A correct answer cost 2.7 times as much on Grafana LGTM as on ClickHouse, and 3.8 to 4.3 times as much as on Parseable.
This blog covers a high level summary of our approach and outcomes. Detailed analysis and methodology can be found in our whitepaper: Telemetry for Agentic Consumers: a deep dive into hidden costs of splitting data .
Here's one question from the benchmark: "Some customers could not complete checkout during a 38-minute window. Find the root cause."
For context, here's what happened in that window (as per the raw synthetic data). For four minutes, from 10:46 to 10:49 UTC, the payment service rejected card charges with "Payment request failed. Invalid token." The failure ran up the chain from payment to checkout to the frontend, and 11 checkout requests failed, while 5 of the 16 charges in those minutes still went through. The payment service kept running, its version didn't change and its latency stayed flat, so anything watching uptime, deploys or latency would have shown nothing unusual. It was one of the 32 faults we injected.
To answer, the agent has to name the service where the failure started, quote the error, count the affected requests and say when it started and stopped. On Grafana LGTM, that means finding the failing checkout traces in Tempo with TraceQL, the matching error logs in Loki with LogQL and the error rate in Prometheus with PromQL, and then lining the three up itself. On ClickHouse and Parseable, it writes SQL against one store.
All 15 attempts with Claude Sonnet 5.5, five per stack, got the same final answer, field for field: the payment service, that exact error text, 11 affected requests, 10:46 to 10:49, and an injected error. But the work required to get there varied significantly across stacks.
Range over the five attempts on each stack, Claude Sonnet 5.5.
Parseable ran the same way all five times: three tool calls, five rounds, about 25,000 input tokens and six or seven cents. Grafana LGTM varied a lot more, and four of its five attempts had one tool call come back with an error. Its most expensive attempt made 7 tool calls, had one result cut off at our 45 KB limit, and sent 321,000 input tokens to the model. That one attempt cost $0.67, more than ten average Parseable attempts put together.
On average, an attempt on Grafana LGTM came to 6.6 tool calls, 196,000 input tokens and $0.42. On Parseable, it came to 3 tool calls, 25,000 input tokens and $0.06, about a seventh of the cost for the same answer.
Unlike Grafana LGTM, which is a split stack: logs, metrics and traces each live in their own store, with their own query language, ClickHouse and Parseable are single stores: all three signals live in one place, and you query them with SQL. The difference between ClickHouse and Parseable is mostly under the hood. ClickHouse uses its own columnar format and Parseable stores Parquet on object storage, and as you'll see later, the agent never notices.
Agents also query differently from people. An agent fires off a quick burst of queries that can look unrelated while it works out the context, then narrows down to one service or time window. It sends more queries, and faster, than any of us would.
So the benchmark and the questions it asks are closely tied. Our core goals with this study are to find out:
Does the platform change how often the agent gets it right, and how long it takes?
How many tokens, tool calls and dollars does a correct answer cost on each platform?
Is one store for logs, metrics and traces cheaper than a split stack with one engine and query language per signal?
Does any of this change when you switch between models?
We wanted to ensure every platform gets exactly the same data, the answer keys come from somewhere other than the platforms, every question is tested, and each vendor's own MCP server is used. We built a harness that does all of this and called it TTRC-Bench , short for "tokens to root cause".
The data: we recorded the OpenTelemetry Demo for 24 hours with 8 simulated users. During the recording we injected 32 faults, covering errors, latency, CPU saturation, memory leaks, GC pressure, lock contention and cache failures. We also slipped in 7 decoys, events that look like incidents but aren't: service restarts, releases that changed nothing, and a gap in traffic. With background load added, the archive holds 6.57 million spans, 559 million log records and 1.05 billion metric points.
The platforms: every platform received the same frames in the same order, and each backend ran on 8 CPU and 32 GiB.
The questions: 30 of them, from one-query lookups (level 1) to triaging a real fault that happened right next to a harmless release (level 5). Ten are controls. Seven describe a decoy in the words a real incident would use, so the right answer is "nothing happened", and three ask for something the data simply can't give.
The answer keys: computed from the recording and the fault schedule, never from a platform. A second program, written without any of the harness's code, recomputed every key before we froze the question set.
The agent: Claude Code with Claude Sonnet 5.5 or Claude Opus 5.5. Each attempt ran in a fresh session, and its only tools were the platform's MCP server and a submit_answer tool. Every question ran 5 times per platform per model, totalling 900 graded attempts in all.
One more thing before the results: how we keep score. We compare platforms on cost per correct answer, which is the total model cost of every attempt on a platform divided by the number it got right. We priced every token at list price with no cache discount. Caching depends on the agent client rather than the platform, and a discount would hide how much text each platform actually sends to the model.
Good news first: every platform scored between 96.7% and 100%, and we found no statistically detectable difference in accuracy between them. ClickHouse got all 300 of its attempts right.
Averages per attempt, over 150 attempts each.
ClickHouse was the fastest at about 35 seconds per attempt, Parseable took 44 to 48 seconds and Grafana LGTM about 52. The model itself took 27 to 42 seconds of each attempt everywhere, so query speed was never the main cost.
Now for the part you came here for.
Grafana LGTM cost the most with both models.
We planned the Grafana LGTM vs ClickHouse comparison before running anything (p < 0.001). The two Parseable comparisons came up afterwards, so treat them as exploratory. The whitepaper explains why.
The order stays the same at billed prices with cache discounts, and the gaps shrink. At billed prices, Parseable cost 0.40 to 0.41 times as much as Grafana LGTM per correct answer.
So where does the money go? Think of every round of an agent's conversation as sending the whole conversation to the model again. That includes the system prompt, the MCP server's full list of tools and every tool result so far. An attempt with ten rounds sends the tool list ten times.
Grafana LGTM's tool list is the largest by far. Its MCP server needs 22 tools in 33 to 34 KB to reach three engines with three query languages, while the single stores need 2 to 5 KB. Joining three signals by hand also took the agent 1.7 times the tool calls and 1.5 times the rounds it needed on Parseable. And the results were bigger: 46.8 KB per attempt against 13.7 KB on Parseable, with 31 calls cut off at our 45 KB limit.
Input tokens made up 80% to 94% of the uncached cost on every platform, so this is where the bill comes from.
With Sonnet, an attempt on Grafana LGTM used 198,000 more input tokens than one on Parseable, 4.2 times as many. Over Parseable's 8 rounds per attempt, the larger tool list alone accounts for about 41% of that gap. The rest comes from the extra rounds and the larger results carried from round to round.
We expected the gap to come from the hard questions, where the agent has to join three signals. Instead, Grafana LGTM was the most expensive platform on all 30 questions, including the simplest ones.
On level 1 lookups, which need one query in one store, Grafana LGTM already cost 2.8 times as much per attempt as ClickHouse, and with Sonnet the ratio didn't grow with difficulty. We read this as a cost paid on every round, from the tool list and the results sent again, rather than a cost of hard joins. Grafana's discovery calls returned less than 1 KB per attempt, so extra exploration doesn't explain the gap either.
Out of 900 attempts, 11 were wrong, and in all 11 the answer key was right. Seven of the eleven were on Parseable, so let's talk about those.
One Parseable attempt never submitted its answer. The other six all came from how Parseable's query startTime and endTime work. A quick clarification: they select rows by the time Parseable received each record, not by the record's own timestamp, and a span arrives when it ends. A 600-second span that starts near the end of the question's window arrives after the window closes, so a query range that matches the window misses it.
The query returned a plausible count with no error, and the agent reported it. Our first tool note told the agent to end its range 10 minutes late, which isn't enough for spans that last 600 seconds. In a later exploratory run, a revised note fixed this question in all 10 attempts.
Any store that filters by arrival time has this problem. It should filter on the record's own time, or say in each result which time it filtered on.
We also ran every question with Claude Opus 5.5 to see whether a bigger model changes the picture.
Opus cost 1.8 to 2.1 times as much as Sonnet per correct answer on every platform, and it wasn't any more accurate. Opus's list price is exactly twice Sonnet's, so a ratio under 2 means Opus used fewer tokens. On Parseable, it used 52,000 input tokens per attempt against 61,000 for Sonnet. The order of the platforms and the size of the gaps were the same with both models.
If agents are going to be the main readers of your telemetry, the number of engines and query languages they have to join is the biggest cost. One store with one query language removed most of the overhead, and ClickHouse got that saving as well as Parseable. The size of the MCP server's tool list comes next, because it goes to the model on every round. And on these questions, Opus doubled the cost without improving accuracy.
Query speed mattered less than we expected. Query time was the smaller part of every attempt, and the model took 27 to 42 seconds of each one.
Run

[truncated]

## Original Extract

We gave one AI agent the same 24 hours of telemetry on Grafana LGTM, ClickHouse and Parseable and asked it 30 incident questions. Accuracy was 96.7% to 100% on all three, and a correct answer cost 2.7 times as much on Grafana LGTM as on ClickHouse.

Total tokens to root cause Upcoming event: Rewriting the SRE Book for the AI Era with Niall Murphy Dec 9, 2026 December 9, 2026 10:30 AM ET Register Upcoming event: Rewriting the SRE Book for the AI Era with Niall Murphy December 9, 2026 10:30 AM ET Register Home
Parseable Cloud Back Comparisons Engineering AI Infrastructure Total tokens to root cause
Explain with AI Table of contents
Historically, SREs were the ones reading telemetry during an incident. They opened dashboards, wrote ad hoc queries and pieced the story together. More and more teams now hand that first pass to an AI agent. Agents read telemetry through the Model Context Protocol (MCP), a standard way for a data system to give an agent a set of tools it can call. Almost every observability system ships an MCP server.
The cost of a human on-call is pretty well defined. It is natural to wonder - what does it cost for an agent to work an incident on a stack? We set out to measure this cost. We decided to measure this across different observability stacks to understand how the architecture and tooling affect the agent's efficiency and cost. We chose Grafana LGTM stack, ClickHouse and Parseable to compare the cost.
To find and compare the cost, we sent 24 hours of synthetic telemetry into all three, and asked an AI agent 30 questions (related to the incident) on each. We asked the same question five times, with two Claude models. The agent got 96.7% to 100% of its attempts right on every stack. However the cost varied significantly. A correct answer cost 2.7 times as much on Grafana LGTM as on ClickHouse, and 3.8 to 4.3 times as much as on Parseable.
This blog covers a high level summary of our approach and outcomes. Detailed analysis and methodology can be found in our whitepaper: Telemetry for Agentic Consumers: a deep dive into hidden costs of splitting data .
Here's one question from the benchmark: "Some customers could not complete checkout during a 38-minute window. Find the root cause."
For context, here's what happened in that window (as per the raw synthetic data). For four minutes, from 10:46 to 10:49 UTC, the payment service rejected card charges with "Payment request failed. Invalid token." The failure ran up the chain from payment to checkout to the frontend, and 11 checkout requests failed, while 5 of the 16 charges in those minutes still went through. The payment service kept running, its version didn't change and its latency stayed flat, so anything watching uptime, deploys or latency would have shown nothing unusual. It was one of the 32 faults we injected.
To answer, the agent has to name the service where the failure started, quote the error, count the affected requests and say when it started and stopped. On Grafana LGTM, that means finding the failing checkout traces in Tempo with TraceQL, the matching error logs in Loki with LogQL and the error rate in Prometheus with PromQL, and then lining the three up itself. On ClickHouse and Parseable, it writes SQL against one store.
All 15 attempts with Claude Sonnet 5.5, five per stack, got the same final answer, field for field: the payment service, that exact error text, 11 affected requests, 10:46 to 10:49, and an injected error. But the work required to get there varied significantly across stacks.
Range over the five attempts on each stack, Claude Sonnet 5.5.
Parseable ran the same way all five times: three tool calls, five rounds, about 25,000 input tokens and six or seven cents. Grafana LGTM varied a lot more, and four of its five attempts had one tool call come back with an error. Its most expensive attempt made 7 tool calls, had one result cut off at our 45 KB limit, and sent 321,000 input tokens to the model. That one attempt cost $0.67, more than ten average Parseable attempts put together.
On average, an attempt on Grafana LGTM came to 6.6 tool calls, 196,000 input tokens and $0.42. On Parseable, it came to 3 tool calls, 25,000 input tokens and $0.06, about a seventh of the cost for the same answer.
Unlike Grafana LGTM, which is a split stack: logs, metrics and traces each live in their own store, with their own query language, ClickHouse and Parseable are single stores: all three signals live in one place, and you query them with SQL. The difference between ClickHouse and Parseable is mostly under the hood. ClickHouse uses its own columnar format and Parseable stores Parquet on object storage, and as you'll see later, the agent never notices.
Agents also query differently from people. An agent fires off a quick burst of queries that can look unrelated while it works out the context, then narrows down to one service or time window. It sends more queries, and faster, than any of us would.
So the benchmark and the questions it asks are closely tied. Our core goals with this study are to find out:
Does the platform change how often the agent gets it right, and how long it takes?
How many tokens, tool calls and dollars does a correct answer cost on each platform?
Is one store for logs, metrics and traces cheaper than a split stack with one engine and query language per signal?
Does any of this change when you switch between models?
We wanted to ensure every platform gets exactly the same data, the answer keys come from somewhere other than the platforms, every question is tested, and each vendor's own MCP server is used. We built a harness that does all of this and called it TTRC-Bench , short for "tokens to root cause".
The data: we recorded the OpenTelemetry Demo for 24 hours with 8 simulated users. During the recording we injected 32 faults, covering errors, latency, CPU saturation, memory leaks, GC pressure, lock contention and cache failures. We also slipped in 7 decoys, events that look like incidents but aren't: service restarts, releases that changed nothing, and a gap in traffic. With background load added, the archive holds 6.57 million spans, 559 million log records and 1.05 billion metric points.
The platforms: every platform received the same frames in the same order, and each backend ran on 8 CPU and 32 GiB.
The questions: 30 of them, from one-query lookups (level 1) to triaging a real fault that happened right next to a harmless release (level 5). Ten are controls. Seven describe a decoy in the words a real incident would use, so the right answer is "nothing happened", and three ask for something the data simply can't give.
The answer keys: computed from the recording and the fault schedule, never from a platform. A second program, written without any of the harness's code, recomputed every key before we froze the question set.
The agent: Claude Code with Claude Sonnet 5.5 or Claude Opus 5.5. Each attempt ran in a fresh session, and its only tools were the platform's MCP server and a submit_answer tool. Every question ran 5 times per platform per model, totalling 900 graded attempts in all.
One more thing before the results: how we keep score. We compare platforms on cost per correct answer, which is the total model cost of every attempt on a platform divided by the number it got right. We priced every token at list price with no cache discount. Caching depends on the agent client rather than the platform, and a discount would hide how much text each platform actually sends to the model.
Good news first: every platform scored between 96.7% and 100%, and we found no statistically detectable difference in accuracy between them. ClickHouse got all 300 of its attempts right.
Averages per attempt, over 150 attempts each.
ClickHouse was the fastest at about 35 seconds per attempt, Parseable took 44 to 48 seconds and Grafana LGTM about 52. The model itself took 27 to 42 seconds of each attempt everywhere, so query speed was never the main cost.
Now for the part you came here for.
Grafana LGTM cost the most with both models.
We planned the Grafana LGTM vs ClickHouse comparison before running anything (p < 0.001). The two Parseable comparisons came up afterwards, so treat them as exploratory. The whitepaper explains why.
The order stays the same at billed prices with cache discounts, and the gaps shrink. At billed prices, Parseable cost 0.40 to 0.41 times as much as Grafana LGTM per correct answer.
So where does the money go? Think of every round of an agent's conversation as sending the whole conversation to the model again. That includes the system prompt, the MCP server's full list of tools and every tool result so far. An attempt with ten rounds sends the tool list ten times.
Grafana LGTM's tool list is the largest by far. Its MCP server needs 22 tools in 33 to 34 KB to reach three engines with three query languages, while the single stores need 2 to 5 KB. Joining three signals by hand also took the agent 1.7 times the tool calls and 1.5 times the rounds it needed on Parseable. And the results were bigger: 46.8 KB per attempt against 13.7 KB on Parseable, with 31 calls cut off at our 45 KB limit.
Input tokens made up 80% to 94% of the uncached cost on every platform, so this is where the bill comes from.
With Sonnet, an attempt on Grafana LGTM used 198,000 more input tokens than one on Parseable, 4.2 times as many. Over Parseable's 8 rounds per attempt, the larger tool list alone accounts for about 41% of that gap. The rest comes from the extra rounds and the larger results carried from round to round.
We expected the gap to come from the hard questions, where the agent has to join three signals. Instead, Grafana LGTM was the most expensive platform on all 30 questions, including the simplest ones.
On level 1 lookups, which need one query in one store, Grafana LGTM already cost 2.8 times as much per attempt as ClickHouse, and with Sonnet the ratio didn't grow with difficulty. We read this as a cost paid on every round, from the tool list and the results sent again, rather than a cost of hard joins. Grafana's discovery calls returned less than 1 KB per attempt, so extra exploration doesn't explain the gap either.
Out of 900 attempts, 11 were wrong, and in all 11 the answer key was right. Seven of the eleven were on Parseable, so let's talk about those.
One Parseable attempt never submitted its answer. The other six all came from how Parseable's query startTime and endTime work. A quick clarification: they select rows by the time Parseable received each record, not by the record's own timestamp, and a span arrives when it ends. A 600-second span that starts near the end of the question's window arrives after the window closes, so a query range that matches the window misses it.
The query returned a plausible count with no error, and the agent reported it. Our first tool note told the agent to end its range 10 minutes late, which isn't enough for spans that last 600 seconds. In a later exploratory run, a revised note fixed this question in all 10 attempts.
Any store that filters by arrival time has this problem. It should filter on the record's own time, or say in each result which time it filtered on.
We also ran every question with Claude Opus 5.5 to see whether a bigger model changes the picture.
Opus cost 1.8 to 2.1 times as much as Sonnet per correct answer on every platform, and it wasn't any more accurate. Opus's list price is exactly twice Sonnet's, so a ratio under 2 means Opus used fewer tokens. On Parseable, it used 52,000 input tokens per attempt against 61,000 for Sonnet. The order of the platforms and the size of the gaps were the same with both models.
If agents are going to be the main readers of your telemetry, the number of engines and query languages they have to join is the biggest cost. One store with one query language removed most of the overhead, and ClickHouse got that saving as well as Parseable. The size of the MCP server's tool list comes next, because it goes to the model on every round. And on these questions, Opus doubled the cost without improving accuracy.
Query speed mattered less than we expected. Query time was the smaller part of every attempt, and the model took 27 to 42 seconds of each one.
Run

[truncated]
