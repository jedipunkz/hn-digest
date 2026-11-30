---
source: "https://github.com/federicolucca/hexfolk"
hn_url: "https://news.ycombinator.com/item?id=50700210"
title: "Show HN: Hexfolk – a deterministic hex strategy game for benchmarking AI agents"
article_title: "GitHub - federicolucca/hexfolk: Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D) · GitHub"
image: "https://opengraph.githubassets.com/d5fc16bfaaa1dd5938c6b8c9c2a03c8d818d5560e6704f02f7d0ab0bd3ad9394/federicolucca/hexfolk"
author: "federico8585"
captured_at: "2026-11-30T15:10:16Z"
capture_tool: "hn-digest"
hn_id: 50700210
score: 1
comments: 0
posted_at: "2026-11-30T14:21:00Z"
tags:
  - hacker-news
---

# Show HN: Hexfolk – a deterministic hex strategy game for benchmarking AI agents

- HN: [50700210](https://news.ycombinator.com/item?id=50700210)
- Source: [github.com](https://github.com/federicolucca/hexfolk)
- Score: 1
- Comments: 0
- Posted: 2026-11-30T14:21:00Z

## Translation

Title: Show HN: Hexfolk – a deterministic hex strategy game for benchmarking AI agents
Article title: GitHub - federicolucca/hexfolk: Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D) · GitHub
Description: Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D) - federicolucca/hexfolk

Article text:
GitHub - federicolucca/hexfolk: Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D) · GitHub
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
federicolucca
hexfolk Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D)
Readme MIT license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
49 Commits 49 Commits Folders and files
.github/ workflows .github/ workflows assets/ raw assets/ raw bench bench docs docs packages/ mcp packages/ mcp public/ replays public/ replays scripts scripts src src tests tests .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE LICENSE-ART LICENSE-ART README.md README.md index.html index.html package-lock.json package-lock.json package.json package.json tsconfig.json tsconfig.json vite.config.ts vite.config.ts vite.node.config.ts vite.node.config.ts View all files Repository files navigation
A minimal turn-based 4X strategy game on a hex map, playable in desktop and mobile browsers.
Explore, expand, exploit and exterminate on a small procedurally generated island, against AI rivals,
in under 30 turns.
Demo: https://federicolucca.github.io/hexfolk/ (add ?seed=123 for a given map, &theme=icelands
to pick the theme, &players=2 for fewer capitals)
hexfolk is a single-player game: you lead one tribe against 1 to 3 AI opponents. Every game is
short, readable at a glance and playable one-handed on a phone. Each game is set in one of four
themes (greenlands, drylands, icelands, deadlands) with its own hand-drawn-style tile art, drawn on
a canvas. There is no backend and nothing to install.
Rules (v1.0.0, frozen for the benchmark at tag bench-v1 )
Map: 11x11 pointy-top hexes, generated from a seed. Terrains: grass, forest, hill, mountain, water.
Forests, hills and mountains end a unit's move when it enters them (mountains need Climbing).
Each player starts with a capital, and neutral villages wait to be captured.
Economy: every city produces stars each turn (a base amount plus its population).
Stars are the only currency; they buy techs, units and roads.
Resources: grain (grass), wood (forest), sheep (hills), stone (hills and mountains) and fish
(water). Harvesting one next to your city costs 2 stars and adds 1 population. Grain and wood
need no tech; sheep need Hunting, stone Climbing, fish Fishing.
Variety: a city that has harvested 3 or more different resource kinds earns +1 star per turn.
Number tokens: every resource tile carries a number from 2 to 12 (never 7). At the start of
each round two dice are rolled (from the game's seeded generator, so replays are identical), and
every harvested tile showing that number pays its owner +1 star. The last roll is in the status bar.
Roads: build one on a land tile in your territory (a city or a neighbour of one) for 2 stars,
with no tech. A step between two road tiles (cities count as road) costs half a movement point.
A city joined to your capital by an unbroken chain of road and city tiles earns +1 star per turn.
Cities: they grow by gathering resources from adjacent tiles, and level up at population
thresholds to unlock bonuses.
Techs (6): Hunting, Fishing, Riding, Climbing, Archery, Fortification. Each one unlocks a
resource, terrain or unit.
Units (4): Warrior, Archer, Rider, Defender, each with attack, defence, movement, range and
health.
Combat: deterministic, with no dice. The outcome comes from a simple formula based on the
attack/defence ratio and the units' health, so you always know what will happen before you
strike.
Victory: capture every enemy capital, or have the highest score at turn 30.
Saving: the game autosaves locally at the end of every turn. You can start a new game from
any seed.
Tap or click a tile to select it. Tap again to move or attack.
Drag to pan. Pinch or use the mouse wheel to zoom.
Small and complete. A tight rule set where every rule has a test.
Pure game logic. The rules, state, map generation and AI are plain TypeScript with no
rendering code. They can be tested in isolation, and the AI can be swapped for a smarter one
(for example, minimax) later on.
Fast on phones. An AI turn takes under 100 ms on a mobile device.
Zero runtime dependencies. TypeScript, Vite and native Canvas 2D. No UI framework: the
tiles are packed into one image atlas per theme at build time.
TypeScript (strict), Vite, Canvas 2D
GitHub Actions runs the tests and deploys to GitHub Pages
src/core rules, state, map generation, AI (pure, no DOM)
src/render canvas drawing, touch and mouse input
src/ui minimal HTML/CSS HUD
tests/ Vitest tests for src/core and the pure helpers
assets/ tile art: assets/raw/tiles/<theme>/<terrain>_<n>.png plus manifest.json
scripts/ dev tooling: tile generator, atlas builder
public/ static files; public/atlas/ is built from assets/ and not committed
npm run atlas (run automatically before dev and build ) packs each theme's tiles into
public/atlas/<theme>.png (128 px tiles), <theme>@2x.png (256 px, used on HiDPI screens and
close zoom) and <theme>.json (frames, the centre of each hex face, variants per terrain).
npm install
npm run dev # start the dev server
npm test # run the tests
npm run build # build for production (builds the tile atlas first)
npm run atlas # rebuild the tile atlas after changing assets/raw/tiles
Roadmap
v0.1: the playable game, built in milestones (plan, map, units, cities and economy, techs and
combat, greedy AI, autosave, victory, GitHub Pages deploy).
v1.0.0: the rules described above, frozen for the benchmark.
Agents and benchmark (tag bench-v1 ): the headless Agent interface, the simulator, the MCP server
( packages/mcp ), the replay viewer, six reference baselines and the pre-registered benchmark of
language and decision models ( docs/PROTOCOL.md , protocol v1–v5).
Next (not scheduled yet): more agents run through the frozen v1.0.0 rules and harness, and, for the game
itself, more tribes, larger maps and more techs and units. Rule changes would get a new version, so
bench-v1 stays reproducible.
hexfolk is also a small testbed for game-playing agents. The rules live in a pure, deterministic TypeScript
engine ( src/core : newGame , observe , legalActions , step ), so the same code runs in the browser, in a
headless simulator and behind an MCP server. There is no fog of war: observe() returns the whole board.
The harness ships with six built-in baselines: random , greedy-easy , greedy-normal , rule , lookahead
and search . The benchmark table below uses five of them (all but greedy-easy ).
MCP server ( packages/mcp , stdio, official @modelcontextprotocol/sdk ). Its dependencies live in
packages/mcp/package.json only: they never enter the browser bundle or the root package.json .
npm install # root dev tools
npm run mcp:build # installs packages/mcp deps and bundles packages/mcp/dist/server.js
node packages/mcp/examples/pass-client.mjs # smoke test: a tiny MCP client plays one match
Claude Code: claude mcp add hexfolk -- node /absolute/path/to/hexfolk/packages/mcp/dist/server.js
Claude Desktop ( claude_desktop_config.json ):
{
"mcpServers" : {
"hexfolk" : { "command" : " node " , "args" : [ " /absolute/path/to/hexfolk/packages/mcp/dist/server.js " ] }
}
}
Tools: create_match(seed?, players, turn_limit, difficulty?) , join_match(match_id, seat) ,
get_observation (compact JSON plus a short text summary), list_legal_actions , submit_actions ,
get_match_status , get_replay (JSONL). Seats nobody joins are played by the built-in AI once the match
starts (the first join_match starts it). Every action is validated server-side; illegal ones are rejected
with a reason and never applied. A joined seat has a per-turn timeout ( turn_timeout_ms , default 120 s);
when it passes, the turn ends by default ( end_turn ). The turn only ends when the client submits
{"type":"end_turn"} , so an agent can act in several calls.
Simulator. npm run sim -- --seeds 7 plays every pair of random , greedy-easy and greedy-normal
from both seats on each seed (mirrored; 42 matches for 7 seeds), and writes JSONL replays plus results.md
(win rate with a 95% Wilson interval, Elo, average turns, illegal-action rate, timeouts, decision latency)
to sim-out/ (gitignored). Options: --first-seed , --turn-limit , --agents a,b , --out ,
--timeout-ms . The sim makes no network calls and needs no API keys. External language-model agents plug
in through the same Agent interface ( npm run bench , see Benchmark below) or over MCP ( packages/mcp ).
Replay viewer. Open the game with ?replay=<url> (for example ?replay=replays/sample.jsonl ) or use
the Replay button to load a .jsonl file, then step with first / previous / play / next / last.
hexfolk is the game of the paper Legal Is Not Good: A Pre-Registered Benchmark of Low-Cost Language and
Decision Models on a New Strategy Game ( arXiv:2611.28713 ). The code it
used is the tag bench-v1 : the engine (rules
v1.0.0, frozen), the benchmark harness and its agents, and the pre-registered protocol
docs/PROTOCOL.md with its version history v1–v5.
To replay the games, check out the tag and use npm run bench ( bench/cli.ts lists every option):
git checkout bench-v1
npm install
# Batch 5 and batch 1: free reference players, seeds 100001–100100, no API key needed
npm run bench -- run --set test --seeds 100 --out bench-out/batch5 \
--pairs search:greedy-normal,search:rule,search:lookahead,search:random
npm run bench -- run --set test --seeds 100 --out bench-out/batch1 \
--pairs greedy-normal:rule,greedy-normal:lookahead,greedy-normal:random,rule:lookahead,rule:random,lookahead:random
npm run bench -- report bench-out/batch5
Model agents use the same command with their names in --pairs and --seeds 25 (seeds 100001–100025):
hosted ones need OPENROUTER_API_KEY , local ones ( localllama8b-* , localqwen7b-* ) an Ollama server in
OLLAMA_URL . The exact pairings of each batch are in docs/PROTOCOL.md .
Results (Table 2 of the paper). Head to head on the test seeds, both seats. In paid batches the paid agent
is A (in batch 3, the typed agent). A/B wins in % with 95% Wilson intervals; D = draws; verdict by
non-overlapping intervals. Batch 5 (search, the ceiling) is listed first. Batch 6 lists its 50-game
pairings; its 12-game pairings are in the paper's Appendix D. Batch 7 is the option-order control.
The per-game results and game logs are not in the repository; see the paper's Code and Data Availability
section.
Contributions are welcome. Read CONTRIBUTING.md and look for issues labelled
good first issue (drafts in docs/ISSUES.md ). The short version: keep game
logic in src/core with tests, and keep rendering free of rules.
Tile art: original, gener

[truncated]

## Original Extract

Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D) - federicolucca/hexfolk

GitHub - federicolucca/hexfolk: Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D) · GitHub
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
federicolucca
hexfolk Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Minimal turn-based hex 4X strategy game for the browser (TypeScript + Canvas 2D)
Readme MIT license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
49 Commits 49 Commits Folders and files
.github/ workflows .github/ workflows assets/ raw assets/ raw bench bench docs docs packages/ mcp packages/ mcp public/ replays public/ replays scripts scripts src src tests tests .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE LICENSE-ART LICENSE-ART README.md README.md index.html index.html package-lock.json package-lock.json package.json package.json tsconfig.json tsconfig.json vite.config.ts vite.config.ts vite.node.config.ts vite.node.config.ts View all files Repository files navigation
A minimal turn-based 4X strategy game on a hex map, playable in desktop and mobile browsers.
Explore, expand, exploit and exterminate on a small procedurally generated island, against AI rivals,
in under 30 turns.
Demo: https://federicolucca.github.io/hexfolk/ (add ?seed=123 for a given map, &theme=icelands
to pick the theme, &players=2 for fewer capitals)
hexfolk is a single-player game: you lead one tribe against 1 to 3 AI opponents. Every game is
short, readable at a glance and playable one-handed on a phone. Each game is set in one of four
themes (greenlands, drylands, icelands, deadlands) with its own hand-drawn-style tile art, drawn on
a canvas. There is no backend and nothing to install.
Rules (v1.0.0, frozen for the benchmark at tag bench-v1 )
Map: 11x11 pointy-top hexes, generated from a seed. Terrains: grass, forest, hill, mountain, water.
Forests, hills and mountains end a unit's move when it enters them (mountains need Climbing).
Each player starts with a capital, and neutral villages wait to be captured.
Economy: every city produces stars each turn (a base amount plus its population).
Stars are the only currency; they buy techs, units and roads.
Resources: grain (grass), wood (forest), sheep (hills), stone (hills and mountains) and fish
(water). Harvesting one next to your city costs 2 stars and adds 1 population. Grain and wood
need no tech; sheep need Hunting, stone Climbing, fish Fishing.
Variety: a city that has harvested 3 or more different resource kinds earns +1 star per turn.
Number tokens: every resource tile carries a number from 2 to 12 (never 7). At the start of
each round two dice are rolled (from the game's seeded generator, so replays are identical), and
every harvested tile showing that number pays its owner +1 star. The last roll is in the status bar.
Roads: build one on a land tile in your territory (a city or a neighbour of one) for 2 stars,
with no tech. A step between two road tiles (cities count as road) costs half a movement point.
A city joined to your capital by an unbroken chain of road and city tiles earns +1 star per turn.
Cities: they grow by gathering resources from adjacent tiles, and level up at population
thresholds to unlock bonuses.
Techs (6): Hunting, Fishing, Riding, Climbing, Archery, Fortification. Each one unlocks a
resource, terrain or unit.
Units (4): Warrior, Archer, Rider, Defender, each with attack, defence, movement, range and
health.
Combat: deterministic, with no dice. The outcome comes from a simple formula based on the
attack/defence ratio and the units' health, so you always know what will happen before you
strike.
Victory: capture every enemy capital, or have the highest score at turn 30.
Saving: the game autosaves locally at the end of every turn. You can start a new game from
any seed.
Tap or click a tile to select it. Tap again to move or attack.
Drag to pan. Pinch or use the mouse wheel to zoom.
Small and complete. A tight rule set where every rule has a test.
Pure game logic. The rules, state, map generation and AI are plain TypeScript with no
rendering code. They can be tested in isolation, and the AI can be swapped for a smarter one
(for example, minimax) later on.
Fast on phones. An AI turn takes under 100 ms on a mobile device.
Zero runtime dependencies. TypeScript, Vite and native Canvas 2D. No UI framework: the
tiles are packed into one image atlas per theme at build time.
TypeScript (strict), Vite, Canvas 2D
GitHub Actions runs the tests and deploys to GitHub Pages
src/core rules, state, map generation, AI (pure, no DOM)
src/render canvas drawing, touch and mouse input
src/ui minimal HTML/CSS HUD
tests/ Vitest tests for src/core and the pure helpers
assets/ tile art: assets/raw/tiles/<theme>/<terrain>_<n>.png plus manifest.json
scripts/ dev tooling: tile generator, atlas builder
public/ static files; public/atlas/ is built from assets/ and not committed
npm run atlas (run automatically before dev and build ) packs each theme's tiles into
public/atlas/<theme>.png (128 px tiles), <theme>@2x.png (256 px, used on HiDPI screens and
close zoom) and <theme>.json (frames, the centre of each hex face, variants per terrain).
npm install
npm run dev # start the dev server
npm test # run the tests
npm run build # build for production (builds the tile atlas first)
npm run atlas # rebuild the tile atlas after changing assets/raw/tiles
Roadmap
v0.1: the playable game, built in milestones (plan, map, units, cities and economy, techs and
combat, greedy AI, autosave, victory, GitHub Pages deploy).
v1.0.0: the rules described above, frozen for the benchmark.
Agents and benchmark (tag bench-v1 ): the headless Agent interface, the simulator, the MCP server
( packages/mcp ), the replay viewer, six reference baselines and the pre-registered benchmark of
language and decision models ( docs/PROTOCOL.md , protocol v1–v5).
Next (not scheduled yet): more agents run through the frozen v1.0.0 rules and harness, and, for the game
itself, more tribes, larger maps and more techs and units. Rule changes would get a new version, so
bench-v1 stays reproducible.
hexfolk is also a small testbed for game-playing agents. The rules live in a pure, deterministic TypeScript
engine ( src/core : newGame , observe , legalActions , step ), so the same code runs in the browser, in a
headless simulator and behind an MCP server. There is no fog of war: observe() returns the whole board.
The harness ships with six built-in baselines: random , greedy-easy , greedy-normal , rule , lookahead
and search . The benchmark table below uses five of them (all but greedy-easy ).
MCP server ( packages/mcp , stdio, official @modelcontextprotocol/sdk ). Its dependencies live in
packages/mcp/package.json only: they never enter the browser bundle or the root package.json .
npm install # root dev tools
npm run mcp:build # installs packages/mcp deps and bundles packages/mcp/dist/server.js
node packages/mcp/examples/pass-client.mjs # smoke test: a tiny MCP client plays one match
Claude Code: claude mcp add hexfolk -- node /absolute/path/to/hexfolk/packages/mcp/dist/server.js
Claude Desktop ( claude_desktop_config.json ):
{
"mcpServers" : {
"hexfolk" : { "command" : " node " , "args" : [ " /absolute/path/to/hexfolk/packages/mcp/dist/server.js " ] }
}
}
Tools: create_match(seed?, players, turn_limit, difficulty?) , join_match(match_id, seat) ,
get_observation (compact JSON plus a short text summary), list_legal_actions , submit_actions ,
get_match_status , get_replay (JSONL). Seats nobody joins are played by the built-in AI once the match
starts (the first join_match starts it). Every action is validated server-side; illegal ones are rejected
with a reason and never applied. A joined seat has a per-turn timeout ( turn_timeout_ms , default 120 s);
when it passes, the turn ends by default ( end_turn ). The turn only ends when the client submits
{"type":"end_turn"} , so an agent can act in several calls.
Simulator. npm run sim -- --seeds 7 plays every pair of random , greedy-easy and greedy-normal
from both seats on each seed (mirrored; 42 matches for 7 seeds), and writes JSONL replays plus results.md
(win rate with a 95% Wilson interval, Elo, average turns, illegal-action rate, timeouts, decision latency)
to sim-out/ (gitignored). Options: --first-seed , --turn-limit , --agents a,b , --out ,
--timeout-ms . The sim makes no network calls and needs no API keys. External language-model agents plug
in through the same Agent interface ( npm run bench , see Benchmark below) or over MCP ( packages/mcp ).
Replay viewer. Open the game with ?replay=<url> (for example ?replay=replays/sample.jsonl ) or use
the Replay button to load a .jsonl file, then step with first / previous / play / next / last.
hexfolk is the game of the paper Legal Is Not Good: A Pre-Registered Benchmark of Low-Cost Language and
Decision Models on a New Strategy Game ( arXiv:2611.28713 ). The code it
used is the tag bench-v1 : the engine (rules
v1.0.0, frozen), the benchmark harness and its agents, and the pre-registered protocol
docs/PROTOCOL.md with its version history v1–v5.
To replay the games, check out the tag and use npm run bench ( bench/cli.ts lists every option):
git checkout bench-v1
npm install
# Batch 5 and batch 1: free reference players, seeds 100001–100100, no API key needed
npm run bench -- run --set test --seeds 100 --out bench-out/batch5 \
--pairs search:greedy-normal,search:rule,search:lookahead,search:random
npm run bench -- run --set test --seeds 100 --out bench-out/batch1 \
--pairs greedy-normal:rule,greedy-normal:lookahead,greedy-normal:random,rule:lookahead,rule:random,lookahead:random
npm run bench -- report bench-out/batch5
Model agents use the same command with their names in --pairs and --seeds 25 (seeds 100001–100025):
hosted ones need OPENROUTER_API_KEY , local ones ( localllama8b-* , localqwen7b-* ) an Ollama server in
OLLAMA_URL . The exact pairings of each batch are in docs/PROTOCOL.md .
Results (Table 2 of the paper). Head to head on the test seeds, both seats. In paid batches the paid agent
is A (in batch 3, the typed agent). A/B wins in % with 95% Wilson intervals; D = draws; verdict by
non-overlapping intervals. Batch 5 (search, the ceiling) is listed first. Batch 6 lists its 50-game
pairings; its 12-game pairings are in the paper's Appendix D. Batch 7 is the option-order control.
The per-game results and game logs are not in the repository; see the paper's Code and Data Availability
section.
Contributions are welcome. Read CONTRIBUTING.md and look for issues labelled
good first issue (drafts in docs/ISSUES.md ). The short version: keep game
logic in src/core with tests, and keep rendering free of rules.
Tile art: original, gener

[truncated]
