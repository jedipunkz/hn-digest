---
source: "https://goodstartlabs.com/benchmarks/good-game-skills"
hn_url: "https://news.ycombinator.com/item?id=51027653"
title: "Good Game Skills – AI and Games Benchmark"
article_title: "Good Game Skills | Good Start Labs"
image: "https://goodstartlabs.com/images/social-preview.png"
author: "tylermarques"
captured_at: "2026-12-23T19:28:35Z"
capture_tool: "hn-digest"
hn_id: 51027653
score: 1
comments: 1
posted_at: "2026-12-23T19:21:42Z"
tags:
  - hacker-news
---

# Good Game Skills – AI and Games Benchmark

- HN: [51027653](https://news.ycombinator.com/item?id=51027653)
- Source: [goodstartlabs.com](https://goodstartlabs.com/benchmarks/good-game-skills)
- Score: 1
- Comments: 1
- Posted: 2026-12-23T19:21:42Z

## Translation

Title: Good Game Skills – AI and Games Benchmark
Article title: Good Game Skills | Good Start Labs
Description: Towards verifying AI’s ability to build games

Article text:
Good Game Skills | Good Start Labs Products
Towards verifying AI’s ability to build games
We had nine AI models build 2,800 + game demos across 8 genres, in under an hour each on average.
Worked with industry experts to build our first automatic grading system Good Game Grader calibrated against real human rankings, to start measuring what’s possible with AI & games .
PRESS START to play and rank games
In many ways it is impossible to perfectly give a game a score for ‘quality’ but it is certainly possible to do it better. GG-SB builds on strategies from industry experts calibrated to real human rankings to judge game build quality across: graphical interface, game engine, play feel, creativity, and audio. There is inherent subjectivity in games; faithfulness to reality can be great in a racing simulator and lame in a tower defense game, but regardless making great games is a worthwhile goal.
Games are one of humanity's most expressive mediums
and often some of our most complex software.
More than 2,800 games were created by a range of models each provided with various tools, engines, and skill packs. Building on GG-SB will help us ensure AI models become better partners for game developers, define the frontier, and go beyond.
How did we build the benchmark?
A game can look great in a screenshot and still feel awful to play. We wanted to know whether a model could build the game you asked for, make it work and keep you playing.
We gave 9 models prompts a real person might give for 8 kinds of games. Each started with the same brief, different tools, and we tried 19 skill packs with different setups. We expected skill packs and tools to have a larger impact but they pale in comparison to the difference a better model makes.
What did we ask the models to build?
Each run had around 1 hour, and up to 256,000 output tokens.
Make me a great racing game, as realistic as possible: a web game that runs in the browser, where I drive a car in lap races on a circuit against computer drivers. Make up the cars, drivers and tracks: no real makes, teams, series, circuits or brands. There's no internet on this machine, though npm installs work from a local cache.
Read through it before you start and use it.
How do you score something as personal as a game?
Measure it The racing game’s compressed game code is 37,383 bytes . Play it Does the car turn when you steer? Judge it Can you spot your car in a crowd? Getting closer to a perfect measure for ‘game quality’ will always mean keeping up with players’ changing tastes. Right now, decision models can help because they can use a wide range of context and get better at answering specific questions even if they’re broad. We’ll keep improving our grader and just as importantly iterating on what we ask about or measure in each game.
We used 600 + games to develop our Good Game Grader v0.1 . GGG combines several models, including a custom 857 million parameter decision model. Looking back at those games, each scored by a version that had not trained on it, GGG came within one point of human votes 86 % of the time. This is a first look from a small group of raters, so we don’t yet know how well this holds for other players.
On games by Opus 5.6 and Sonnet 5.6 that it had never trained on, our grader averaged about 0.4 points below one reviewer.
Gemini Decision 2 scored 548 of the same games. Ours was closer to people overall and in every category.
Our scoring isn’t good enough. Our grader missed by more on play feel and creativity than on interface and rules. These are much harder to verify but can be described; fun carries fingerprints in the audio-visual experience and code.
For now, 5.0/10 is our bar for a decent game jam entry. We’ll revisit it as models improve. 300 of 2,860 games pass . No game has a likely range entirely above 5.0 .
Every model has strengths, weaknesses, and habits. Models often reach for the same ideas, even when you add a skill pack or prompt. Nearly every Claude roguelike (~ 94% ) slows time after a last-second dodge, all other models combined do it about 15% of the time. We see this as a significant risk to mitigate going forward to ensure human creativity is fostered.
We recommend that while building a game, spend more time planning, and be specific with what you want!
Otherwise, you might find some of these tendencies in your games:
28% of racing games have “Apex” in the title. We never asked for it.
The first car in the menu is red 58% of the time.
99% of web roguelikes offer three upgrades at a time, and none let you ask for new ones. 89% end in a final fight.
In football games by Astra 6.3, Opus 5.6 and Sonnet 5.6 , 90% replay your goals . For the other six models it is 7% .
Opus 5.5 names the same four animals, in the same order, in 30% of its strategy games.
Boar Wolf Raven Stag Island strategy In 92% of island games by Sonnet 5.6 high , the resources you gather and trade include barley and fleece.
Fable 5.2 names its shotgun Thumper in 40% of battle royales, with the same stats every time.
Opus 5.6 lets you undo a build in 86% of its factory games , Astra 6.3 in 83% and Sonnet 5.6 in 20% . For the other six models it is 7% .
Fable 5.2 forces you to build on fixed sites in 100% of its tower defense games , DeepSeek 1017 in 93% , Opus 5.5 in 83% and Astra 6.2 in 74% , and I hate that. No other model does it.
* Fewer than 10 games. Pick a row for the details.
Astra 6.3 if you have a ChatGPT subscription, Claude Opus 5.6 if you don’t. Paying API prices? Claude Sonnet 5.6 . One subscription covered 24 of our builds .
Models skip these unless you ask. We asked Astra 6.3 and Opus 5.5 for each one and compared the games with others built from the same brief.
No page to open. 33 of 83 failed builds had no launch page. Get a small playable version in place first.
It opens, then breaks. 39 of 83 failed builds crashed, froze or missed a script when they started.
Nobody played it. The model tested with real key presses in 11 of 12 higher-scoring builds and 3 of 12 lower-scoring ones. Only 19 of 40 test files tried a restart.
5 of 5 Godot runs from Astra 6.3 low with logs sent inputs. 3 of 5 included a restart command. Of the 62 web and Unreal games we checked, 40 had test files, and 23 of those held input commands. It opened the browser for 12 of 12 Unreal games. The 12 pairs cover two models and four game types.
Racing and real-time strategy games take longest to build, roguelike games the shortest. Unreal takes 1.8 times as long as the web. For the slow ones, ask for one track or one match first and add to it once it plays.
Racing The same request, built for the web without a pack. One game each.
98.6% of the tokens go into reading: the brief, the files and everything the model has done so far. New code and thinking are the other 1.4% . Everything you load gets read again on every step.
Load one pack, and one that helps. A pack adds $0.68 of tokens to a game on average . Three.js Game Skills raised scores most.
Build on the web when you can. An Unreal build uses 4.0 times the tokens of a web build, 18.0M against 4.5M .
To get started quickly, use the web. Agents know it really well.
Unreal fails more, and that doesn’t make it bad. It suits bigger builds and needs more tokens. It is also changing fast. Unreal 5.9 can ship to the web, but agents don’t know that yet, so it will take time until they know it in and out.
Three did. Three.js Game Skills added 0.16, Three.js Skills added 0.13 and OpenGame added 0.12 points out of ten. Across all packs the average was +0.03 . None clearly helped in Godot or Unreal Engine.
Taken together, packs did not clearly change the scores of any model or game type, except racing games (+0.18; 95% range +0.07 to +0.25) .
Scores and points are out of ten, for Astra 6.3, Opus 5.6 and Sonnet 5.6 . A pack is compared with the same model, engine and task without it. Darker blue is a higher score. Green is points gained and orange points lost, darker for a larger change. Bold in the All column of the packs means that the 95% range stays on one side of zero.
With the same models, Godot beat Unreal Engine by 0.69 points in racing, Godot beat Unreal Engine by 0.50 points in football, Godot beat Web by 0.25 points in tower defense, Godot beat Unreal Engine by 0.37 points in tower defense and Godot beat Unreal Engine by 0.46 points in real-time strategy . No other pair of engines was clearly apart.
The same request to Opus 5.5 came back top-down without a pack and in 3D with Three.js Skills .
−0.01 with the pack. One game with it, one without.
Which games fail to run, and why?
83 of 2,954 builds failed ( 2.8% ), including 49 of 371 Unreal builds ( 13.2% ). Another 20 ran in the wrong engine .
Not counted: 42 builds where the test machine ran out of memory (4 GB) while the model was working: 26 by Opus 5.6, 15 by Sonnet 5.6, 1 by Astra 6.3 . Most were battle royale games. In every session we could read, the model was building or testing its game.
35 failed runs hit the output limit and 16 ran out of time. 29 other runs were stopped by a limit of ours and are left out.
Of the 83 failures, 44 left nothing to open ( 33 missing launch pages and 11 empty deliveries). The other 39 broke at startup or froze.
Gemini 4 Neon accounted for 25 of 83 failures. A run can hit its token or time limit and leave no launch page.
© 2026 Good Start Labs. All rights reserved.

## Original Extract

Towards verifying AI’s ability to build games

Good Game Skills | Good Start Labs Products
Towards verifying AI’s ability to build games
We had nine AI models build 2,800 + game demos across 8 genres, in under an hour each on average.
Worked with industry experts to build our first automatic grading system Good Game Grader calibrated against real human rankings, to start measuring what’s possible with AI & games .
PRESS START to play and rank games
In many ways it is impossible to perfectly give a game a score for ‘quality’ but it is certainly possible to do it better. GG-SB builds on strategies from industry experts calibrated to real human rankings to judge game build quality across: graphical interface, game engine, play feel, creativity, and audio. There is inherent subjectivity in games; faithfulness to reality can be great in a racing simulator and lame in a tower defense game, but regardless making great games is a worthwhile goal.
Games are one of humanity's most expressive mediums
and often some of our most complex software.
More than 2,800 games were created by a range of models each provided with various tools, engines, and skill packs. Building on GG-SB will help us ensure AI models become better partners for game developers, define the frontier, and go beyond.
How did we build the benchmark?
A game can look great in a screenshot and still feel awful to play. We wanted to know whether a model could build the game you asked for, make it work and keep you playing.
We gave 9 models prompts a real person might give for 8 kinds of games. Each started with the same brief, different tools, and we tried 19 skill packs with different setups. We expected skill packs and tools to have a larger impact but they pale in comparison to the difference a better model makes.
What did we ask the models to build?
Each run had around 1 hour, and up to 256,000 output tokens.
Make me a great racing game, as realistic as possible: a web game that runs in the browser, where I drive a car in lap races on a circuit against computer drivers. Make up the cars, drivers and tracks: no real makes, teams, series, circuits or brands. There's no internet on this machine, though npm installs work from a local cache.
Read through it before you start and use it.
How do you score something as personal as a game?
Measure it The racing game’s compressed game code is 37,383 bytes . Play it Does the car turn when you steer? Judge it Can you spot your car in a crowd? Getting closer to a perfect measure for ‘game quality’ will always mean keeping up with players’ changing tastes. Right now, decision models can help because they can use a wide range of context and get better at answering specific questions even if they’re broad. We’ll keep improving our grader and just as importantly iterating on what we ask about or measure in each game.
We used 600 + games to develop our Good Game Grader v0.1 . GGG combines several models, including a custom 857 million parameter decision model. Looking back at those games, each scored by a version that had not trained on it, GGG came within one point of human votes 86 % of the time. This is a first look from a small group of raters, so we don’t yet know how well this holds for other players.
On games by Opus 5.6 and Sonnet 5.6 that it had never trained on, our grader averaged about 0.4 points below one reviewer.
Gemini Decision 2 scored 548 of the same games. Ours was closer to people overall and in every category.
Our scoring isn’t good enough. Our grader missed by more on play feel and creativity than on interface and rules. These are much harder to verify but can be described; fun carries fingerprints in the audio-visual experience and code.
For now, 5.0/10 is our bar for a decent game jam entry. We’ll revisit it as models improve. 300 of 2,860 games pass . No game has a likely range entirely above 5.0 .
Every model has strengths, weaknesses, and habits. Models often reach for the same ideas, even when you add a skill pack or prompt. Nearly every Claude roguelike (~ 94% ) slows time after a last-second dodge, all other models combined do it about 15% of the time. We see this as a significant risk to mitigate going forward to ensure human creativity is fostered.
We recommend that while building a game, spend more time planning, and be specific with what you want!
Otherwise, you might find some of these tendencies in your games:
28% of racing games have “Apex” in the title. We never asked for it.
The first car in the menu is red 58% of the time.
99% of web roguelikes offer three upgrades at a time, and none let you ask for new ones. 89% end in a final fight.
In football games by Astra 6.3, Opus 5.6 and Sonnet 5.6 , 90% replay your goals . For the other six models it is 7% .
Opus 5.5 names the same four animals, in the same order, in 30% of its strategy games.
Boar Wolf Raven Stag Island strategy In 92% of island games by Sonnet 5.6 high , the resources you gather and trade include barley and fleece.
Fable 5.2 names its shotgun Thumper in 40% of battle royales, with the same stats every time.
Opus 5.6 lets you undo a build in 86% of its factory games , Astra 6.3 in 83% and Sonnet 5.6 in 20% . For the other six models it is 7% .
Fable 5.2 forces you to build on fixed sites in 100% of its tower defense games , DeepSeek 1017 in 93% , Opus 5.5 in 83% and Astra 6.2 in 74% , and I hate that. No other model does it.
* Fewer than 10 games. Pick a row for the details.
Astra 6.3 if you have a ChatGPT subscription, Claude Opus 5.6 if you don’t. Paying API prices? Claude Sonnet 5.6 . One subscription covered 24 of our builds .
Models skip these unless you ask. We asked Astra 6.3 and Opus 5.5 for each one and compared the games with others built from the same brief.
No page to open. 33 of 83 failed builds had no launch page. Get a small playable version in place first.
It opens, then breaks. 39 of 83 failed builds crashed, froze or missed a script when they started.
Nobody played it. The model tested with real key presses in 11 of 12 higher-scoring builds and 3 of 12 lower-scoring ones. Only 19 of 40 test files tried a restart.
5 of 5 Godot runs from Astra 6.3 low with logs sent inputs. 3 of 5 included a restart command. Of the 62 web and Unreal games we checked, 40 had test files, and 23 of those held input commands. It opened the browser for 12 of 12 Unreal games. The 12 pairs cover two models and four game types.
Racing and real-time strategy games take longest to build, roguelike games the shortest. Unreal takes 1.8 times as long as the web. For the slow ones, ask for one track or one match first and add to it once it plays.
Racing The same request, built for the web without a pack. One game each.
98.6% of the tokens go into reading: the brief, the files and everything the model has done so far. New code and thinking are the other 1.4% . Everything you load gets read again on every step.
Load one pack, and one that helps. A pack adds $0.68 of tokens to a game on average . Three.js Game Skills raised scores most.
Build on the web when you can. An Unreal build uses 4.0 times the tokens of a web build, 18.0M against 4.5M .
To get started quickly, use the web. Agents know it really well.
Unreal fails more, and that doesn’t make it bad. It suits bigger builds and needs more tokens. It is also changing fast. Unreal 5.9 can ship to the web, but agents don’t know that yet, so it will take time until they know it in and out.
Three did. Three.js Game Skills added 0.16, Three.js Skills added 0.13 and OpenGame added 0.12 points out of ten. Across all packs the average was +0.03 . None clearly helped in Godot or Unreal Engine.
Taken together, packs did not clearly change the scores of any model or game type, except racing games (+0.18; 95% range +0.07 to +0.25) .
Scores and points are out of ten, for Astra 6.3, Opus 5.6 and Sonnet 5.6 . A pack is compared with the same model, engine and task without it. Darker blue is a higher score. Green is points gained and orange points lost, darker for a larger change. Bold in the All column of the packs means that the 95% range stays on one side of zero.
With the same models, Godot beat Unreal Engine by 0.69 points in racing, Godot beat Unreal Engine by 0.50 points in football, Godot beat Web by 0.25 points in tower defense, Godot beat Unreal Engine by 0.37 points in tower defense and Godot beat Unreal Engine by 0.46 points in real-time strategy . No other pair of engines was clearly apart.
The same request to Opus 5.5 came back top-down without a pack and in 3D with Three.js Skills .
−0.01 with the pack. One game with it, one without.
Which games fail to run, and why?
83 of 2,954 builds failed ( 2.8% ), including 49 of 371 Unreal builds ( 13.2% ). Another 20 ran in the wrong engine .
Not counted: 42 builds where the test machine ran out of memory (4 GB) while the model was working: 26 by Opus 5.6, 15 by Sonnet 5.6, 1 by Astra 6.3 . Most were battle royale games. In every session we could read, the model was building or testing its game.
35 failed runs hit the output limit and 16 ran out of time. 29 other runs were stopped by a limit of ours and are left out.
Of the 83 failures, 44 left nothing to open ( 33 missing launch pages and 11 empty deliveries). The other 39 broke at startup or froze.
Gemini 4 Neon accounted for 25 of 83 failures. A run can hit its token or time limit and leave no launch page.
© 2026 Good Start Labs. All rights reserved.
