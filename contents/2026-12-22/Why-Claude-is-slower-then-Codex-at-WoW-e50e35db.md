---
source: "https://wow-bench-blog.bearblog.dev/why-was-codex-faster-they-claude/"
hn_url: "https://news.ycombinator.com/item?id=51000884"
title: "Why Claude is slower then Codex at WoW"
article_title: "Why was Codex faster they Claude – Wow bench dev blog"
image: "https://bearblog.dev/static/og-image.png"
author: "TuckerBMorgan"
captured_at: "2026-12-22T03:03:12Z"
capture_tool: "hn-digest"
hn_id: 51000884
score: 1
comments: 0
posted_at: "2026-12-22T02:23:10Z"
tags:
  - hacker-news
---

# Why Claude is slower then Codex at WoW

- HN: [51000884](https://news.ycombinator.com/item?id=51000884)
- Source: [wow-bench-blog.bearblog.dev](https://wow-bench-blog.bearblog.dev/why-was-codex-faster-they-claude/)
- Score: 1
- Comments: 0
- Posted: 2026-12-22T02:23:10Z

## Translation

Title: Why Claude is slower then Codex at WoW
Article title: Why was Codex faster they Claude – Wow bench dev blog
Description: Welcome to WoWBench · WoWBench.com
As the benchmarks came in, one thing I noticed was that OpenAI Models, Sol, Astra, were just strictly faster than Anthr...

Article text:
Why was Codex faster they Claude
Welcome to WoWBench · WoWBench.com
As the benchmarks came in, one thing I noticed was that OpenAI Models, Sol, Astra, were just strictly faster than Anthropic Models. I was curious because even Anthropic models like Fable, should in theory do better than models like Sol.
So I went looking for some explanation, reading though a bunch of transcripts, and logs, and building a rather nice dashboard, one story become very clear very quickly, OpenAI models just iterate faster then Anthropic models .
I came across a few reasons that add up to the difference.
One was how the two ran the scripts to interact with the game, Sol and Astra both opened a persistent connection to the game, logging in and then updating the controller that ran the character. As for Fable and Opus they would write a script, log in and out each time they ran a script, adding extra time.
Another was their questing strategy, on average Sol and Astra would have more quests going at once, meaning that there was less back and forth between a questing target and the quest giver, fewer trips, less time. Fable and Opus just took fewer quests, meaning more walking, meaning more time, in some sense the extra time these models took was a series of small paper cuts.
That is what I was thinking until I came across the biggest reason, almost 50% of the time difference can be attributed to it .
Playing WoW means coming across all new sorts of information, updating your priors, in the agents’ cases, changing their harnesses and then going again.
As an example, there was a bug in a shared library that all of the agents were given, where loot was not properly being placed in the characters’ bags.
Codex, running in a loop checking in noticed this bug, fixed it, and then got back to questing.
Whereas with Fable it preplanned out a whole route as a script, and then ran through the script for almost five minutes, and back grounded until the script was finished. Only after almost four and a half minutes did it notice the loot bug, wasting time and needing to start that route over again.
This shows a very different approach between the two models, codex wants to stay connected and update its controller more frequently, while Claude wanted to go back and forth, if I had to guess this has to do with the difference in post training between the two labs.
This is where we go into the realm of prophecy. I think that as I push these benchmarks further and further into the game, we will likely see the gap grow not shrink.
There is a gap in knowledge from what is in the LLMs already have in them from years of players writing about playing WoW, and then there is the on the ground knowledge, practice information, that you only learning by touching the game, and by the nature of how Codex played the game, it touched more often, and so learned more.
This knowledge only grows in scope and size as you get deeper into WoW, certainly as you start to get into harder dungeons and raids where so much of beating them is just learning each boss encounter, in your bones.
So If I had to guess these gap, which comes from the approach of the harnesses and models will widen as the sessions and benchmarks get longer and deeper.

## Original Extract

Welcome to WoWBench · WoWBench.com
As the benchmarks came in, one thing I noticed was that OpenAI Models, Sol, Astra, were just strictly faster than Anthr...

Why was Codex faster they Claude
Welcome to WoWBench · WoWBench.com
As the benchmarks came in, one thing I noticed was that OpenAI Models, Sol, Astra, were just strictly faster than Anthropic Models. I was curious because even Anthropic models like Fable, should in theory do better than models like Sol.
So I went looking for some explanation, reading though a bunch of transcripts, and logs, and building a rather nice dashboard, one story become very clear very quickly, OpenAI models just iterate faster then Anthropic models .
I came across a few reasons that add up to the difference.
One was how the two ran the scripts to interact with the game, Sol and Astra both opened a persistent connection to the game, logging in and then updating the controller that ran the character. As for Fable and Opus they would write a script, log in and out each time they ran a script, adding extra time.
Another was their questing strategy, on average Sol and Astra would have more quests going at once, meaning that there was less back and forth between a questing target and the quest giver, fewer trips, less time. Fable and Opus just took fewer quests, meaning more walking, meaning more time, in some sense the extra time these models took was a series of small paper cuts.
That is what I was thinking until I came across the biggest reason, almost 50% of the time difference can be attributed to it .
Playing WoW means coming across all new sorts of information, updating your priors, in the agents’ cases, changing their harnesses and then going again.
As an example, there was a bug in a shared library that all of the agents were given, where loot was not properly being placed in the characters’ bags.
Codex, running in a loop checking in noticed this bug, fixed it, and then got back to questing.
Whereas with Fable it preplanned out a whole route as a script, and then ran through the script for almost five minutes, and back grounded until the script was finished. Only after almost four and a half minutes did it notice the loot bug, wasting time and needing to start that route over again.
This shows a very different approach between the two models, codex wants to stay connected and update its controller more frequently, while Claude wanted to go back and forth, if I had to guess this has to do with the difference in post training between the two labs.
This is where we go into the realm of prophecy. I think that as I push these benchmarks further and further into the game, we will likely see the gap grow not shrink.
There is a gap in knowledge from what is in the LLMs already have in them from years of players writing about playing WoW, and then there is the on the ground knowledge, practice information, that you only learning by touching the game, and by the nature of how Codex played the game, it touched more often, and so learned more.
This knowledge only grows in scope and size as you get deeper into WoW, certainly as you start to get into harder dungeons and raids where so much of beating them is just learning each boss encounter, in your bones.
So If I had to guess these gap, which comes from the approach of the harnesses and models will widen as the sessions and benchmarks get longer and deeper.
