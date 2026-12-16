---
source: "https://ajaychavda.com/blog/most-of-your-claude-bill-is-probably-the-model-rereading-the-conversation"
hn_url: "https://news.ycombinator.com/item?id=50927762"
title: "Most of your Claude bill is probably the model rereading the conversation"
article_title: "Most of your Claude bill is probably the model rereading the conversation | Ajay Chavda"
image: ""
author: "zenincognito"
captured_at: "2026-12-16T23:48:08Z"
capture_tool: "hn-digest"
hn_id: 50927762
score: 1
comments: 0
posted_at: "2026-12-16T23:23:18Z"
tags:
  - hacker-news
---

# Most of your Claude bill is probably the model rereading the conversation

- HN: [50927762](https://news.ycombinator.com/item?id=50927762)
- Source: [ajaychavda.com](https://ajaychavda.com/blog/most-of-your-claude-bill-is-probably-the-model-rereading-the-conversation)
- Score: 1
- Comments: 0
- Posted: 2026-12-16T23:23:18Z

## Translation

Title: Most of your Claude bill is probably the model rereading the conversation
Article title: Most of your Claude bill is probably the model rereading the conversation | Ajay Chavda
Description: I counted 204,558 tool calls from my Claude coding agent logs. Output tokens were 15% of cost. The other 85% was the conversation being sent again before every step, and half the spend came from the 1 in 5 prompts that ran 32 steps or more.

Article text:
-->
Skip to content
Ajay Chavda .
About Me
Most of your Claude bill is probably the model rereading the conversation
2026-12-16 · 5 min · Ajay Chavda
Ian Barber's post No cap starts with a UK stamp duty quirk. A house up to £250,000 is taxed at 1%. At £250,001 it is taxed at 3% on the whole price. So a suspicious number of houses sell for exactly £250,000, and the buyer pays £5,000 for a very valuable dining table the seller happened to leave behind.
A limit tells people where to stop. It says nothing about how much to do before they get there. Xiaomi found this when they zeroed the reward for any model rollout with more than 32 tool calls. The model made more calls, right up to 32. Models acted just like humans - who knew.
I run Claude Opus in a coding agent all day and I have set no limit at all, so I looked at my costs. These numbers come from a long-context coding agent. I pay per token through the API with prompt caching on. On a flat subscription maybe this might look different. If you build agents, none of the mechanism I will talk about is new.
My logs hold 2,837 sessions, 10,384 prompts, 221,034 model calls and 204,558 tool calls.
A tool call is one action, such as reading a file, running a command or editing a line.
A prompt is something I typed plus things the agent does until it stops and waits for me. Cost at list API prices is about $18,960, which I use as a unit. 99% of the spend was Opus, so mixed model prices are not skewing anything, and subagent sessions are included.
85% of the bill is the conversation being sent again
I expected the cost to be the model writing. Output tokens are only 15% of it.
Before every action the agent sends the whole conversation taken so far. In my work that is 120,000 to 150,000 tokens.
Cache reads are the model rereading it and cache writes are the new part being stored so the next step can read it. Both are the conversation, so I count both: 39% and 46%. I run with the 1 hour cache option, which prices writes higher. Only 30% of my written tokens used it, and repricing those at the short cache rate totals from 85% to 84%.
Over the period the model read 29.7 billion cached tokens and wrote 136 million. This was very surprising to me.
Every step costs the same whatever it does
The first call of a prompt costs $0.42. After that each call costs about $0.065 whether it is a one line ls or the edit that fixes the bug. It rises past call 70 as the context grows, and passes $0.10 beyond call 100.
It works like a taxi meter that charges per stop. A trip with 50 stops costs more than one with 5 even when both end at the same house.
The long prompts are where the money goes
About 21% of my prompts run 32 calls or more. Those prompts hold 66% of all tool calls and 53% of the spend. Calls past number 32 within a prompt cost about $5,170, which is 27% of the total. Calls past number 8 cost 56%.
I looked for a pile-up/bundle at some number, like the houses at £250,000, and found nothing. The chart of prompt lengths is a smooth slope with a big fat tail. With no limit, the kids can eat as many candies as they can and they probably will.
Long does not mean wasted. The 573 call prompt was a big migration, and many of the 50 plus ones were pipelines I asked to run unattended, so some of this is my workflow and not the model misbehaving. The logs show that a prompt was long. They do not show whether call 45 was needed, and I have no capped run on the same tasks to compare against.
Only 1.4% of calls are exact repeats of an earlier call in the same session. The longest run of identical back to back calls was 7.
The bigger habit is checking. About 8,500 bash calls were a sleep, a tail or a wait loop, which is "are we there yet" for builds and deploys. Each one costs the full $0.065 for the novel to be reread first. Some were reasonable, because builds take time. About 7% of bash calls were near copies of the previous one once numbers are ignored. 4.9% of all calls failed, and 156 of those were schema validation errors.
Barber's point is that a cap does not teach stopping, so I am not adding a hard limit at 32. Barber's cap is a reward in model training. Thoroughness costs the agent nothing, and it is as thorough as a dog is about a walk or maybe a bone. I am trying some changes based on these learnings:
A step counter on screen to see it live
A check at about 30 calls that asks whether the last ten moved the task forward, and lets the run continue if they did. If not break and perhaps stop.
One blocking wait on a process in place of sleep and look loops, which removes most of the 8,500 polling calls.
I will rerun these numbers after a few weeks with the changes in place. If spend past call 32 drops and the work still gets done, the tail was habit. If the work starts failing, it was real work.
this theme: ≤ 13.37 KB · 0 requests · 0 JS · 0 trackers ✓ 1 round trip
© 2026 Ajay Chavda · Hatamoto CMS

## Original Extract

I counted 204,558 tool calls from my Claude coding agent logs. Output tokens were 15% of cost. The other 85% was the conversation being sent again before every step, and half the spend came from the 1 in 5 prompts that ran 32 steps or more.

-->
Skip to content
Ajay Chavda .
About Me
Most of your Claude bill is probably the model rereading the conversation
2026-12-16 · 5 min · Ajay Chavda
Ian Barber's post No cap starts with a UK stamp duty quirk. A house up to £250,000 is taxed at 1%. At £250,001 it is taxed at 3% on the whole price. So a suspicious number of houses sell for exactly £250,000, and the buyer pays £5,000 for a very valuable dining table the seller happened to leave behind.
A limit tells people where to stop. It says nothing about how much to do before they get there. Xiaomi found this when they zeroed the reward for any model rollout with more than 32 tool calls. The model made more calls, right up to 32. Models acted just like humans - who knew.
I run Claude Opus in a coding agent all day and I have set no limit at all, so I looked at my costs. These numbers come from a long-context coding agent. I pay per token through the API with prompt caching on. On a flat subscription maybe this might look different. If you build agents, none of the mechanism I will talk about is new.
My logs hold 2,837 sessions, 10,384 prompts, 221,034 model calls and 204,558 tool calls.
A tool call is one action, such as reading a file, running a command or editing a line.
A prompt is something I typed plus things the agent does until it stops and waits for me. Cost at list API prices is about $18,960, which I use as a unit. 99% of the spend was Opus, so mixed model prices are not skewing anything, and subagent sessions are included.
85% of the bill is the conversation being sent again
I expected the cost to be the model writing. Output tokens are only 15% of it.
Before every action the agent sends the whole conversation taken so far. In my work that is 120,000 to 150,000 tokens.
Cache reads are the model rereading it and cache writes are the new part being stored so the next step can read it. Both are the conversation, so I count both: 39% and 46%. I run with the 1 hour cache option, which prices writes higher. Only 30% of my written tokens used it, and repricing those at the short cache rate totals from 85% to 84%.
Over the period the model read 29.7 billion cached tokens and wrote 136 million. This was very surprising to me.
Every step costs the same whatever it does
The first call of a prompt costs $0.42. After that each call costs about $0.065 whether it is a one line ls or the edit that fixes the bug. It rises past call 70 as the context grows, and passes $0.10 beyond call 100.
It works like a taxi meter that charges per stop. A trip with 50 stops costs more than one with 5 even when both end at the same house.
The long prompts are where the money goes
About 21% of my prompts run 32 calls or more. Those prompts hold 66% of all tool calls and 53% of the spend. Calls past number 32 within a prompt cost about $5,170, which is 27% of the total. Calls past number 8 cost 56%.
I looked for a pile-up/bundle at some number, like the houses at £250,000, and found nothing. The chart of prompt lengths is a smooth slope with a big fat tail. With no limit, the kids can eat as many candies as they can and they probably will.
Long does not mean wasted. The 573 call prompt was a big migration, and many of the 50 plus ones were pipelines I asked to run unattended, so some of this is my workflow and not the model misbehaving. The logs show that a prompt was long. They do not show whether call 45 was needed, and I have no capped run on the same tasks to compare against.
Only 1.4% of calls are exact repeats of an earlier call in the same session. The longest run of identical back to back calls was 7.
The bigger habit is checking. About 8,500 bash calls were a sleep, a tail or a wait loop, which is "are we there yet" for builds and deploys. Each one costs the full $0.065 for the novel to be reread first. Some were reasonable, because builds take time. About 7% of bash calls were near copies of the previous one once numbers are ignored. 4.9% of all calls failed, and 156 of those were schema validation errors.
Barber's point is that a cap does not teach stopping, so I am not adding a hard limit at 32. Barber's cap is a reward in model training. Thoroughness costs the agent nothing, and it is as thorough as a dog is about a walk or maybe a bone. I am trying some changes based on these learnings:
A step counter on screen to see it live
A check at about 30 calls that asks whether the last ten moved the task forward, and lets the run continue if they did. If not break and perhaps stop.
One blocking wait on a process in place of sleep and look loops, which removes most of the 8,500 polling calls.
I will rerun these numbers after a few weeks with the changes in place. If spend past call 32 drops and the work still gets done, the tail was habit. If the work starts failing, it was real work.
this theme: ≤ 13.37 KB · 0 requests · 0 JS · 0 trackers ✓ 1 round trip
© 2026 Ajay Chavda · Hatamoto CMS
