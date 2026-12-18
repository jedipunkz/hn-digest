---
source: "https://github.com/statechangelabs/neon-brass"
hn_url: "https://news.ycombinator.com/item?id=50948047"
title: "Show HN: Neon Brass – an open-source RTS where LLMs play through tool calls"
article_title: "GitHub - statechangelabs/neon-brass: Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training · GitHub"
image: "https://opengraph.githubassets.com/528edbd24927d86aafb0440c78585bee6d65aff5d7a05ea73bad1f83300096b5/statechangelabs/neon-brass"
author: "akshayrakheja"
captured_at: "2026-12-18T07:49:11Z"
capture_tool: "hn-digest"
hn_id: 50948047
score: 1
comments: 0
posted_at: "2026-12-18T07:23:57Z"
tags:
  - hacker-news
---

# Show HN: Neon Brass – an open-source RTS where LLMs play through tool calls

- HN: [50948047](https://news.ycombinator.com/item?id=50948047)
- Source: [github.com](https://github.com/statechangelabs/neon-brass)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T07:23:57Z

## Translation

Title: Show HN: Neon Brass – an open-source RTS where LLMs play through tool calls
Article title: GitHub - statechangelabs/neon-brass: Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training · GitHub
Description: Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training - statechangelabs/neon-brass

Article text:
GitHub - statechangelabs/neon-brass: Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training · GitHub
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
statechangelabs
neon-brass Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
350 Commits 350 Commits Folders and files
.claude/ skills/ define-bot .claude/ skills/ define-bot .github/ workflows .github/ workflows AGENTS.source AGENTS.source docs docs game game harness harness scripts scripts web web .gitignore .gitignore AGENTS.md AGENTS.md ASSETS.md ASSETS.md CONTRIBUTING.md CONTRIBUTING.md CREDITS.md CREDITS.md LICENSE LICENSE README.md README.md View all files Repository files navigation
A steampunk-neon 1v1 real-time strategy game where humans, scripted bots and LLM agents play each other through tool calls.
A real match, captured in the game: Hackers against Suits in the Depth rules.
Download the desktop game for macOS, Windows or Linux at https://neonbrass.rakheja.xyz .
The builds are not signed yet, so your system warns about an unknown publisher the first time;
docs/get-started.md shows how to open it.
Your first match. Open the game and choose Play : you against the scripted bot. Drag to
select, right-click to command, and press F1 for the controls. Build workers and a barracks,
gather brass, then take the other base. Choose Spectate to watch two bots, or set a seat to a
model ( Connect a model ): one running on your machine
through Ollama or llama.cpp, or one reached with your own API key. You can also play someone on
another computer ( docs/online.md ).
The browser build is not on the website. It can be run locally, and it is the build where
your own agent can play a seat through WebMCP: see docs/web.md .
Neon Brass started as a game and became a testbed for one question: how well can a language model
play a real-time game when it must use the same orders a person gives, and the clock does not wait
for it?
One action space. A mouse click and a model's tool call are the same command, and one table
generates both the UI's actions and the tool schema the model sees
( docs/ai.md ). Anyone can sit in a seat: a person, a scripted bot, a local model, a
model through the Anthropic, OpenAI, Gemini or OpenRouter APIs, or your own agent through WebMCP
( docs/webmcp.md ). Seats can be mixed in one match.
Thinking costs game time. In real-time play the game keeps running while a model thinks. In
fast and headless runs, each decision's measured latency is charged to that player as game ticks.
The model's reasoning shows in a thinking panel.
Matches make training data. The headless harness plays seeded, deterministic matches and
writes traces: each observation, the reply and the commands the game accepted
( docs/harness.md , docs/halo.md ). A GRPO environment restores a
saved game state, applies one model reply and plays on to score it ( docs/grpo_env.md ).
Tests of robustness. Friction (late orders, production and unit failures, wear) makes the
battlefield unreliable, at three strengths (low, medium, high), and is off by default ( docs/friction.md ).
Four small tactical drills (focus fire, hold a choke, mining under a raid, retreat a wounded unit)
score one skill in seconds ( docs/scenarios.md ). Friction has been measured
only on 40 scripted matches (10 per level): enough to see that its effects fire at their set
rates, not to say how it changes the balance.
Halo work. With White Circle's Halo framework we
post-trained Gemma 4 E2B to play, in five stages: SFT, DAgger, imitation of the hard bot, a second
DAgger round, then GRPO. It was an entry to the Halo competition, by Akshay Rakheja and Ray Deck
(co-author). Everything below is from the
writeup
(source: docs/halo_submission/writeup.md ).
On the judged decision eval, which scores agreement with the scripted reference player on 300
held-out game states with 3 seeds, the base model scores 0.080 and the submitted model 0.291.
The paired gain is +0.211 (95% CI +0.174 to +0.248).
The base model has not won a game in any of our runs. The submitted checkpoint won 7 of 60
held-out games against the scripted bots, at real latency on an L4 GPU. Three of our checkpoints
beat the scripted normal bot once each on the dev seeds, the first wins against normal in this
project.
The limits: ten games per cell is a small sample, and on the 30 eval-seed games the model won 2
(both against easy) and lost every game against normal and hard. Scripted hard is unbeaten. The
decision eval measures imitation of a scripted player, not strength. GRPO ran only 50 steps and
barely moved.
Models, data and the announcement: the checkpoints
SFT v2d ,
v2f c360 and the
submitted v2g c610
(each also has -merged and -gguf repos), the
agent trajectories
from building it, and the announcement .
The GGUF files have about 774 downloads in total (the three -gguf repos on Hugging Face, as of
2026-12-18).
Qwen models also play through Ollama ( qwen3:1.7b is the catalog default), but Gemma 4 E2B is the
only model we have trained so far.
Real-time strategy is an open-ended place to test agents: partial information, many decisions a
minute, and an opponent that keeps moving. Neon Brass makes that cheap to run and easy to inspect.
It is an open harness for training and evaluating agents on real-time strategy: deterministic
matches, replays that re-run to the same hash, batches, leagues and evals.
Its headless mode runs matches at about 3,000 ticks a second and writes traces for
fine-tuning.
WebMCP lets your own agent play a seat in the browser build ( docs/webmcp.md ).
API seats cover Anthropic, OpenAI, Gemini and OpenRouter, next to local models through
Ollama, llama.cpp or any OpenAI-compatible server ( docs/ai.md ).
Run the game from source. You need Godot 4.7 (on macOS,
brew install --cask godot ).
godot --headless --path game --import # once per checkout
scripts/play.sh --play # you vs the scripted bot (scripts/play.sh alone opens the menu)
scripts/play.sh --spectate watches two bots. Setup, local models and the exported app are in
docs/setup.md .
Collect data headless. You also need Python 3. From the repo root:
godot --headless --path game --import
godot --headless --path game -s res://runner/cli_main.gd -- --match=default --seed=7 # one match; prints one JSON line,
# writes traces/ and recordings/
godot --headless --path game -s res://runner/cli_main.gd -- --verify-replay=recordings/run_default.replay.json
python3 harness/validate_traces.py traces/run_default.jsonl --replays recordings/
python3 harness/run_batch.py harness/batches/bots.json --verify # 80 matches, replays verified
python3 harness/halo_export.py traces/bots --out traces/exports/bots_sft.jsonl # training rows (about 1 GB)
Headless runs and the harness use ruleset v1 (Rush) unless a config says "ruleset": "v2" , so
data already collected stays comparable. docs/harness.md has the rest.
Works today: the desktop game with human, scripted-bot, local-model and API-model seats,
thinking panels, spectating, replays and video export, online matches, the headless harness,
microscenarios and friction, and WebMCP in a local browser build.
Rules: the Depth rules (ruleset v2: counters, tech, expansions, masts to hold, three larger
maps) are the default. Rush (ruleset v1: three units, three buildings, one map) is the original
game, frozen so earlier data stays comparable; pick it in match setup or with --ruleset=v1 .
Unfinished: the desktop builds are unsigned, the browser build is not on the website, and the
models we trained cannot yet beat the scripted hard bot. docs/status.md and the
issues track the rest.
Read CONTRIBUTING.md and AGENTS.md . Branch from main , open pull
requests against main , and run the local suites AGENTS.md lists; there is no CI. The docs for each
area are indexed in CONTRIBUTING.md.
The code is released under the MIT license . The MIT license covers the code only: the
art, models, sounds, music and fonts keep their own licenses, listed in CREDITS.md
(full log in ASSETS.md ).
Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training - statechangelabs/neon-brass

GitHub - statechangelabs/neon-brass: Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training · GitHub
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
statechangelabs
neon-brass Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
350 Commits 350 Commits Folders and files
.claude/ skills/ define-bot .claude/ skills/ define-bot .github/ workflows .github/ workflows AGENTS.source AGENTS.source docs docs game game harness harness scripts scripts web web .gitignore .gitignore AGENTS.md AGENTS.md ASSETS.md ASSETS.md CONTRIBUTING.md CONTRIBUTING.md CREDITS.md CREDITS.md LICENSE LICENSE README.md README.md View all files Repository files navigation
A steampunk-neon 1v1 real-time strategy game where humans, scripted bots and LLM agents play each other through tool calls.
A real match, captured in the game: Hackers against Suits in the Depth rules.
Download the desktop game for macOS, Windows or Linux at https://neonbrass.rakheja.xyz .
The builds are not signed yet, so your system warns about an unknown publisher the first time;
docs/get-started.md shows how to open it.
Your first match. Open the game and choose Play : you against the scripted bot. Drag to
select, right-click to command, and press F1 for the controls. Build workers and a barracks,
gather brass, then take the other base. Choose Spectate to watch two bots, or set a seat to a
model ( Connect a model ): one running on your machine
through Ollama or llama.cpp, or one reached with your own API key. You can also play someone on
another computer ( docs/online.md ).
The browser build is not on the website. It can be run locally, and it is the build where
your own agent can play a seat through WebMCP: see docs/web.md .
Neon Brass started as a game and became a testbed for one question: how well can a language model
play a real-time game when it must use the same orders a person gives, and the clock does not wait
for it?
One action space. A mouse click and a model's tool call are the same command, and one table
generates both the UI's actions and the tool schema the model sees
( docs/ai.md ). Anyone can sit in a seat: a person, a scripted bot, a local model, a
model through the Anthropic, OpenAI, Gemini or OpenRouter APIs, or your own agent through WebMCP
( docs/webmcp.md ). Seats can be mixed in one match.
Thinking costs game time. In real-time play the game keeps running while a model thinks. In
fast and headless runs, each decision's measured latency is charged to that player as game ticks.
The model's reasoning shows in a thinking panel.
Matches make training data. The headless harness plays seeded, deterministic matches and
writes traces: each observation, the reply and the commands the game accepted
( docs/harness.md , docs/halo.md ). A GRPO environment restores a
saved game state, applies one model reply and plays on to score it ( docs/grpo_env.md ).
Tests of robustness. Friction (late orders, production and unit failures, wear) makes the
battlefield unreliable, at three strengths (low, medium, high), and is off by default ( docs/friction.md ).
Four small tactical drills (focus fire, hold a choke, mining under a raid, retreat a wounded unit)
score one skill in seconds ( docs/scenarios.md ). Friction has been measured
only on 40 scripted matches (10 per level): enough to see that its effects fire at their set
rates, not to say how it changes the balance.
Halo work. With White Circle's Halo framework we
post-trained Gemma 4 E2B to play, in five stages: SFT, DAgger, imitation of the hard bot, a second
DAgger round, then GRPO. It was an entry to the Halo competition, by Akshay Rakheja and Ray Deck
(co-author). Everything below is from the
writeup
(source: docs/halo_submission/writeup.md ).
On the judged decision eval, which scores agreement with the scripted reference player on 300
held-out game states with 3 seeds, the base model scores 0.080 and the submitted model 0.291.
The paired gain is +0.211 (95% CI +0.174 to +0.248).
The base model has not won a game in any of our runs. The submitted checkpoint won 7 of 60
held-out games against the scripted bots, at real latency on an L4 GPU. Three of our checkpoints
beat the scripted normal bot once each on the dev seeds, the first wins against normal in this
project.
The limits: ten games per cell is a small sample, and on the 30 eval-seed games the model won 2
(both against easy) and lost every game against normal and hard. Scripted hard is unbeaten. The
decision eval measures imitation of a scripted player, not strength. GRPO ran only 50 steps and
barely moved.
Models, data and the announcement: the checkpoints
SFT v2d ,
v2f c360 and the
submitted v2g c610
(each also has -merged and -gguf repos), the
agent trajectories
from building it, and the announcement .
The GGUF files have about 774 downloads in total (the three -gguf repos on Hugging Face, as of
2026-12-18).
Qwen models also play through Ollama ( qwen3:1.7b is the catalog default), but Gemma 4 E2B is the
only model we have trained so far.
Real-time strategy is an open-ended place to test agents: partial information, many decisions a
minute, and an opponent that keeps moving. Neon Brass makes that cheap to run and easy to inspect.
It is an open harness for training and evaluating agents on real-time strategy: deterministic
matches, replays that re-run to the same hash, batches, leagues and evals.
Its headless mode runs matches at about 3,000 ticks a second and writes traces for
fine-tuning.
WebMCP lets your own agent play a seat in the browser build ( docs/webmcp.md ).
API seats cover Anthropic, OpenAI, Gemini and OpenRouter, next to local models through
Ollama, llama.cpp or any OpenAI-compatible server ( docs/ai.md ).
Run the game from source. You need Godot 4.7 (on macOS,
brew install --cask godot ).
godot --headless --path game --import # once per checkout
scripts/play.sh --play # you vs the scripted bot (scripts/play.sh alone opens the menu)
scripts/play.sh --spectate watches two bots. Setup, local models and the exported app are in
docs/setup.md .
Collect data headless. You also need Python 3. From the repo root:
godot --headless --path game --import
godot --headless --path game -s res://runner/cli_main.gd -- --match=default --seed=7 # one match; prints one JSON line,
# writes traces/ and recordings/
godot --headless --path game -s res://runner/cli_main.gd -- --verify-replay=recordings/run_default.replay.json
python3 harness/validate_traces.py traces/run_default.jsonl --replays recordings/
python3 harness/run_batch.py harness/batches/bots.json --verify # 80 matches, replays verified
python3 harness/halo_export.py traces/bots --out traces/exports/bots_sft.jsonl # training rows (about 1 GB)
Headless runs and the harness use ruleset v1 (Rush) unless a config says "ruleset": "v2" , so
data already collected stays comparable. docs/harness.md has the rest.
Works today: the desktop game with human, scripted-bot, local-model and API-model seats,
thinking panels, spectating, replays and video export, online matches, the headless harness,
microscenarios and friction, and WebMCP in a local browser build.
Rules: the Depth rules (ruleset v2: counters, tech, expansions, masts to hold, three larger
maps) are the default. Rush (ruleset v1: three units, three buildings, one map) is the original
game, frozen so earlier data stays comparable; pick it in match setup or with --ruleset=v1 .
Unfinished: the desktop builds are unsigned, the browser build is not on the website, and the
models we trained cannot yet beat the scripted hard bot. docs/status.md and the
issues track the rest.
Read CONTRIBUTING.md and AGENTS.md . Branch from main , open pull
requests against main , and run the local suites AGENTS.md lists; there is no CI. The docs for each
area are indexed in CONTRIBUTING.md.
The code is released under the MIT license . The MIT license covers the code only: the
art, models, sounds, music and fonts keep their own licenses, listed in CREDITS.md
(full log in ASSETS.md ).
Steampunk-neon 1v1 RTS in Godot where any player can be a local LLM, with a high-speed data-collection harness for post-training
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
