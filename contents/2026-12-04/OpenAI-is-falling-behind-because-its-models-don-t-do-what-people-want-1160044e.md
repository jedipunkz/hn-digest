---
source: "https://micjm.com/blog/openai-is-falling-behind/"
hn_url: "https://news.ycombinator.com/item?id=50767660"
title: "OpenAI is falling behind because its models don't do what people want"
article_title: "OpenAI is falling behind because its models don’t do what people want | micjm"
image: ""
author: "seizethecheese"
captured_at: "2026-12-04T22:21:14Z"
capture_tool: "hn-digest"
hn_id: 50767660
score: 1
comments: 0
posted_at: "2026-12-04T22:13:53Z"
tags:
  - hacker-news
---

# OpenAI is falling behind because its models don't do what people want

- HN: [50767660](https://news.ycombinator.com/item?id=50767660)
- Source: [micjm.com](https://micjm.com/blog/openai-is-falling-behind/)
- Score: 1
- Comments: 0
- Posted: 2026-12-04T22:13:53Z

## Translation

Title: OpenAI is falling behind because its models don't do what people want
Article title: OpenAI is falling behind because its models don’t do what people want | micjm
Description: Two threads on HN today discussed OpenAI’s recent struggles. Comments ranged widely in terms of explanation (Enterprise adoption, data center bonds, etc, etc etc). Surely some of this is true, but I prefer a simpler explanation: OpenAI’s 6.2 series just doesn’t behave in a way people like.
This expl
[truncated]

Article text:
OpenAI is falling behind because its models don’t do what people want
Two threads on HN today discussed OpenAI’s recent struggles. Comments ranged widely in terms of explanation ( Enterprise adoption , data center bonds , etc , etc etc ). Surely some of this is true, but I prefer a simpler explanation: OpenAI’s 6.2 series just doesn’t behave in a way people like.
This explanation is backed by a model I’ve been building to predict what agent responses 1 people will like. The model predicts GPT 6.2 Sol will have a lousy 37% win rate, which turns out to be exactly right. The following chart shows what model features drove the prediction:
Basically, Sol 6.2 loses because it outputs less, doesn’t cover the whole request and doesn’t explain the work!
It turns out the model predicts what people will like really well! It can even predict user preference all the way to 90% for held-out battles 2 , and get pretty close!
The model itself is based on a combination of Jev labels and high-level battle stats:
GPT 6.2 Astra also performs poorly on behavioral signals, but actually does quite a bit better than its prediction:
Astra does a better job explaining and covering the work than Sol, but it just doesn’t output enough. Astra is likely quite a capable model that is held back by behaviors people don’t like.
OpenAI models appear to be suffering a lot from being cost tuned. (And another analysis I did also showed this.)
Gemini 4 Neon, a much beloved model, actually knocks it out of the park, behaviorally. If you accept that Astra is likely a good model held back by behavior, Neon is likely an okay model, boosted by good behavior:
What strikes me about the above is how Neon gets almost every parameter right.
Opus 5.5 also gets almost every parameter right, for a 54.5% win rate from behavior alone. Opus 5.5 hits above its behavior prediction, though.
Likewise, Fable 5.2 both performs well behaviorally and gets almost all parameters right.
What models are better and worse behaviorally than their win rates?
With Fable outperforming its behavior so much, I was curious what the 2x2 matrix looks like for behavior / actual win rate.
The obvious thing is that the upper right quadrant seems to predict the most beloved models (Neon, Opus) while the bottom left seems to predict the most hated (I see you Grok 4.7).
Leaderboard here: agentduel.com/leaderboard . ↩︎
Battles are from Agent Duel, our open source arena app built on OpenCode: agentduel.com . Code is on GitHub: github.com/bottomless/agent-duel . ↩︎
Agent Duel - a battle system on top of OpenCode

## Original Extract

Two threads on HN today discussed OpenAI’s recent struggles. Comments ranged widely in terms of explanation (Enterprise adoption, data center bonds, etc, etc etc). Surely some of this is true, but I prefer a simpler explanation: OpenAI’s 6.2 series just doesn’t behave in a way people like.
This expl
[truncated]

OpenAI is falling behind because its models don’t do what people want
Two threads on HN today discussed OpenAI’s recent struggles. Comments ranged widely in terms of explanation ( Enterprise adoption , data center bonds , etc , etc etc ). Surely some of this is true, but I prefer a simpler explanation: OpenAI’s 6.2 series just doesn’t behave in a way people like.
This explanation is backed by a model I’ve been building to predict what agent responses 1 people will like. The model predicts GPT 6.2 Sol will have a lousy 37% win rate, which turns out to be exactly right. The following chart shows what model features drove the prediction:
Basically, Sol 6.2 loses because it outputs less, doesn’t cover the whole request and doesn’t explain the work!
It turns out the model predicts what people will like really well! It can even predict user preference all the way to 90% for held-out battles 2 , and get pretty close!
The model itself is based on a combination of Jev labels and high-level battle stats:
GPT 6.2 Astra also performs poorly on behavioral signals, but actually does quite a bit better than its prediction:
Astra does a better job explaining and covering the work than Sol, but it just doesn’t output enough. Astra is likely quite a capable model that is held back by behaviors people don’t like.
OpenAI models appear to be suffering a lot from being cost tuned. (And another analysis I did also showed this.)
Gemini 4 Neon, a much beloved model, actually knocks it out of the park, behaviorally. If you accept that Astra is likely a good model held back by behavior, Neon is likely an okay model, boosted by good behavior:
What strikes me about the above is how Neon gets almost every parameter right.
Opus 5.5 also gets almost every parameter right, for a 54.5% win rate from behavior alone. Opus 5.5 hits above its behavior prediction, though.
Likewise, Fable 5.2 both performs well behaviorally and gets almost all parameters right.
What models are better and worse behaviorally than their win rates?
With Fable outperforming its behavior so much, I was curious what the 2x2 matrix looks like for behavior / actual win rate.
The obvious thing is that the upper right quadrant seems to predict the most beloved models (Neon, Opus) while the bottom left seems to predict the most hated (I see you Grok 4.7).
Leaderboard here: agentduel.com/leaderboard . ↩︎
Battles are from Agent Duel, our open source arena app built on OpenCode: agentduel.com . Code is on GitHub: github.com/bottomless/agent-duel . ↩︎
Agent Duel - a battle system on top of OpenCode
