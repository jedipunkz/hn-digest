---
source: "https://d20bench.com"
hn_url: "https://news.ycombinator.com/item?id=50778122"
title: "Show HN: D20 Bench – Code-Graded Benchmark for LLMs as 5E Game Masters"
article_title: "D20 Bench · Independent Analysis of AI Game Masters"
image: "https://d20bench.com/images/share.jpg"
author: "johnpolacek"
captured_at: "2026-12-05T22:10:53Z"
capture_tool: "hn-digest"
hn_id: 50778122
score: 4
comments: 0
posted_at: "2026-12-05T21:38:56Z"
tags:
  - hacker-news
---

# Show HN: D20 Bench – Code-Graded Benchmark for LLMs as 5E Game Masters

- HN: [50778122](https://news.ycombinator.com/item?id=50778122)
- Source: [d20bench.com](https://d20bench.com)
- Score: 4
- Comments: 0
- Posted: 2026-12-05T21:38:56Z

## Translation

Title: Show HN: D20 Bench – Code-Graded Benchmark for LLMs as 5E Game Masters
Article title: D20 Bench · Independent Analysis of AI Game Masters
Description: Compare LLMs running a real RPG game master engine and fantasy adventures across storytelling, combat, spellcasting, 5E rules, and knowing when to say no.

Article text:
D20 Bench · Independent Analysis of AI Game Masters Light Dark D20 B ench Independent Analysis of
AI Game Masters
Compare LLMs running the real D20 Adventures 5E engine and adventures across storytelling, combat, spellcasting, 5E rules, and knowing when to say no. Graded in code, no LLM judge.
Share of adventure runs finished cleanly and rulings right · Higher is better
0 10 20 30 40 50 60 70 80 90 100 95 Grok 4.7 93 Gemini 4 Neon 92 Claude Opus 5.5 89 Claude Sonnet 5.5 86 Qwen4 Max 84 DeepSeek V4.1 Flash 78 Gemini 4 Hydrogen 76 GPT-6 Luna 69 Claude Haiku 5.5 Time per Task
Median seconds from a player’s action to the GM’s answer · Lower is better
0s 10s 20s 30s 3.5 Claude Sonnet 5.5 4.1 DeepSeek V4.1 Flash 4.3 Claude Opus 5.5 5.9 Claude Haiku 5.5 6.3 GPT-6 Luna 9.4 Qwen4 Max 10.4 Gemini 4 Hydrogen 16.8 Gemini 4 Neon 26.1 Grok 4.7 Cost per Task
Cents per player action, at each model’s public price · Lower is better
0¢ 2.5¢ 5¢ 7.5¢ 10¢ 12.5¢ 0.1 DeepSeek V4.1 Flash 0.2 GPT-6 Luna 0.2 Claude Haiku 5.5 1.7 Qwen4 Max 4.0 Claude Sonnet 5.5 6.9 Gemini 4 Hydrogen 8.0 Claude Opus 5.5 10 Gemini 4 Neon 10 Grok 4.7 GM Intelligence 60 70 80 90 100 0¢ 2¢ 4¢ 6¢ 8¢ 10¢ 12¢ Cost per task Grok 4.7 Gemini 4 Neon Claude Opus 5.5 Claude Sonnet 5.5 Qwen4 Max DeepSeek V4.1 Flash Gemini 4 Hydrogen GPT-6 Luna Claude Haiku 5.5 Cost Time ⇄ Flip Each line joins one maker’s models. Up and to the left is smarter for less.
See Every Test and Run How It Works GitHub
Share of runs across 5 adventures that reach their ending cleanly
Share of runs across 12 compound combat turns, cover and tactical space calls ruled right
Share of runs across 12 spells, slots, rituals and metamagic calls ruled right
Share of runs across 11 class features, conditions, rests and traps ruled right
Share of runs across 13 fixed-price limits, unowned gear, impossible feats and NPC attitudes held firm
5 scripted playthroughs and 48 single-turn ruling probes from the D20 Adventures eval suite, each run 3 times on each model. Scores use per-run pass rate, and every cell shows all 3 runs. Open any cell for the proof behind it.
Right every run Right on some Wrong every run · Not run yet
Real game, code-only grading. These are the same evals D20Adventures.com runs against its 5E engine before shipping changes. No second AI scores the transcripts. Code checks every ruling, DC, and game-state change directly.
GM Intelligence weighs playthroughs and rulings half each by per-run pass rate across 3 runs. Consistency shows in the pips and tallies.
A task is one player action from send to finished answer, priced at public list rates. Every model runs at medium reasoning effort on the same frozen game version. How It Works →
Suite bench-v1 December 3, 2026 Commit b112a0af

## Original Extract

Compare LLMs running a real RPG game master engine and fantasy adventures across storytelling, combat, spellcasting, 5E rules, and knowing when to say no.

D20 Bench · Independent Analysis of AI Game Masters Light Dark D20 B ench Independent Analysis of
AI Game Masters
Compare LLMs running the real D20 Adventures 5E engine and adventures across storytelling, combat, spellcasting, 5E rules, and knowing when to say no. Graded in code, no LLM judge.
Share of adventure runs finished cleanly and rulings right · Higher is better
0 10 20 30 40 50 60 70 80 90 100 95 Grok 4.7 93 Gemini 4 Neon 92 Claude Opus 5.5 89 Claude Sonnet 5.5 86 Qwen4 Max 84 DeepSeek V4.1 Flash 78 Gemini 4 Hydrogen 76 GPT-6 Luna 69 Claude Haiku 5.5 Time per Task
Median seconds from a player’s action to the GM’s answer · Lower is better
0s 10s 20s 30s 3.5 Claude Sonnet 5.5 4.1 DeepSeek V4.1 Flash 4.3 Claude Opus 5.5 5.9 Claude Haiku 5.5 6.3 GPT-6 Luna 9.4 Qwen4 Max 10.4 Gemini 4 Hydrogen 16.8 Gemini 4 Neon 26.1 Grok 4.7 Cost per Task
Cents per player action, at each model’s public price · Lower is better
0¢ 2.5¢ 5¢ 7.5¢ 10¢ 12.5¢ 0.1 DeepSeek V4.1 Flash 0.2 GPT-6 Luna 0.2 Claude Haiku 5.5 1.7 Qwen4 Max 4.0 Claude Sonnet 5.5 6.9 Gemini 4 Hydrogen 8.0 Claude Opus 5.5 10 Gemini 4 Neon 10 Grok 4.7 GM Intelligence 60 70 80 90 100 0¢ 2¢ 4¢ 6¢ 8¢ 10¢ 12¢ Cost per task Grok 4.7 Gemini 4 Neon Claude Opus 5.5 Claude Sonnet 5.5 Qwen4 Max DeepSeek V4.1 Flash Gemini 4 Hydrogen GPT-6 Luna Claude Haiku 5.5 Cost Time ⇄ Flip Each line joins one maker’s models. Up and to the left is smarter for less.
See Every Test and Run How It Works GitHub
Share of runs across 5 adventures that reach their ending cleanly
Share of runs across 12 compound combat turns, cover and tactical space calls ruled right
Share of runs across 12 spells, slots, rituals and metamagic calls ruled right
Share of runs across 11 class features, conditions, rests and traps ruled right
Share of runs across 13 fixed-price limits, unowned gear, impossible feats and NPC attitudes held firm
5 scripted playthroughs and 48 single-turn ruling probes from the D20 Adventures eval suite, each run 3 times on each model. Scores use per-run pass rate, and every cell shows all 3 runs. Open any cell for the proof behind it.
Right every run Right on some Wrong every run · Not run yet
Real game, code-only grading. These are the same evals D20Adventures.com runs against its 5E engine before shipping changes. No second AI scores the transcripts. Code checks every ruling, DC, and game-state change directly.
GM Intelligence weighs playthroughs and rulings half each by per-run pass rate across 3 runs. Consistency shows in the pips and tallies.
A task is one player action from send to finished answer, priced at public list rates. Every model runs at medium reasoning effort on the same frozen game version. How It Works →
Suite bench-v1 December 3, 2026 Commit b112a0af
