---
source: "https://github.com/Granite900/NeuralCPU"
hn_url: "https://news.ycombinator.com/item?id=51001013"
title: "NeuralCPU – A neural network that emulates a CHIP-8"
article_title: "GitHub - Granite900/NeuralCPU · GitHub"
image: "https://opengraph.githubassets.com/12c5b45dba41964c43181562aa14c66c1e232f5ddb8202d19c61c58ac4702b83/Granite900/NeuralCPU"
author: "bane"
captured_at: "2026-12-22T03:03:07Z"
capture_tool: "hn-digest"
hn_id: 51001013
score: 1
comments: 0
posted_at: "2026-12-22T02:40:01Z"
tags:
  - hacker-news
---

# NeuralCPU – A neural network that emulates a CHIP-8

- HN: [51001013](https://news.ycombinator.com/item?id=51001013)
- Source: [github.com](https://github.com/Granite900/NeuralCPU)
- Score: 1
- Comments: 0
- Posted: 2026-12-22T02:40:01Z

## Translation

Title: NeuralCPU – A neural network that emulates a CHIP-8
Article title: GitHub - Granite900/NeuralCPU · GitHub
Description: Contribute to Granite900/NeuralCPU development by creating an account on GitHub.

Article text:
GitHub - Granite900/NeuralCPU · GitHub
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
Granite900
NeuralCPU Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
figures figures notebooks notebooks results results rom rom src src README.md README.md requirements.txt requirements.txt View all files Repository files navigation
A neural network that runs Snake by acting as the CPU.
I trained a 4.9-million-parameter transformer to act as the CPU of CHIP-8, a simple virtual console from the 1970s, and had it run a Snake game I wrote. The network does all of the CPU's work: decoding, math, jumps, the stack, timers and drawing. A fixed memory bus just moves bytes between it and the machine's memory.
About 2.8 million instructions without a single wrong bit. That's a little over an hour of play, including brand-new games with up to 60% random moves.
Error rate of at most about 1 in a million. For comparison, a simulated CPU that randomly flips bits needed between 1 error in 10,000 and 1 in 33,333 instructions just to keep Snake running for a minute.
Trained in under two hours on one NVIDIA L4 GPU in Google Colab.
Every instruction, the memory bus gathers 48 bytes from the machine: the registers, the current instruction, 16 bytes of memory, a row of 8 pixels, the keys, a random number and the timer tick. The network answers with 43 bytes: the new values of everything the instruction can change. The bus writes them back.
Folder
What it holds
notebooks/
The three Colab notebooks that make up the whole project
src/
The CHIP-8 emulator, the neural CPU, the experiments and the demo page
rom/
The Snake game: assembly source ( snake.asm ) and the built ROM ( snake.ch8 , 223 bytes)
figures/
The figures from the paper
results/
The crash curve numbers
The notebooks are self-contained: each one writes the files it needs from src/ and rom/ into Colab, so you don't need to clone the repo to run them.
Open the notebooks in Google Colab, in order. They save everything to a neural-snake folder on your Google Drive.
part1_data.ipynb (CPU runtime, about 10 minutes): builds the emulator and the Snake ROM, records 100 games of 500,000 instructions with an autopilot, and measures the crash curve.
part2_train.ipynb (GPU runtime, under two hours on an L4): trains the neural CPU and replays held-out games with it.
part3_experiments_and_demo.ipynb (GPU runtime): the long-run and stress-test experiments, then a playable demo where you steer the snake with your keyboard while the network runs the game and a real CPU checks every bit.
snake.ch8 also runs in any normal CHIP-8 emulator. Keys: 2 = up, 8 = down, 4 = left, 6 = right.
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Contribute to Granite900/NeuralCPU development by creating an account on GitHub.

GitHub - Granite900/NeuralCPU · GitHub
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
Granite900
NeuralCPU Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
figures figures notebooks notebooks results results rom rom src src README.md README.md requirements.txt requirements.txt View all files Repository files navigation
A neural network that runs Snake by acting as the CPU.
I trained a 4.9-million-parameter transformer to act as the CPU of CHIP-8, a simple virtual console from the 1970s, and had it run a Snake game I wrote. The network does all of the CPU's work: decoding, math, jumps, the stack, timers and drawing. A fixed memory bus just moves bytes between it and the machine's memory.
About 2.8 million instructions without a single wrong bit. That's a little over an hour of play, including brand-new games with up to 60% random moves.
Error rate of at most about 1 in a million. For comparison, a simulated CPU that randomly flips bits needed between 1 error in 10,000 and 1 in 33,333 instructions just to keep Snake running for a minute.
Trained in under two hours on one NVIDIA L4 GPU in Google Colab.
Every instruction, the memory bus gathers 48 bytes from the machine: the registers, the current instruction, 16 bytes of memory, a row of 8 pixels, the keys, a random number and the timer tick. The network answers with 43 bytes: the new values of everything the instruction can change. The bus writes them back.
Folder
What it holds
notebooks/
The three Colab notebooks that make up the whole project
src/
The CHIP-8 emulator, the neural CPU, the experiments and the demo page
rom/
The Snake game: assembly source ( snake.asm ) and the built ROM ( snake.ch8 , 223 bytes)
figures/
The figures from the paper
results/
The crash curve numbers
The notebooks are self-contained: each one writes the files it needs from src/ and rom/ into Colab, so you don't need to clone the repo to run them.
Open the notebooks in Google Colab, in order. They save everything to a neural-snake folder on your Google Drive.
part1_data.ipynb (CPU runtime, about 10 minutes): builds the emulator and the Snake ROM, records 100 games of 500,000 instructions with an autopilot, and measures the crash curve.
part2_train.ipynb (GPU runtime, under two hours on an L4): trains the neural CPU and replays held-out games with it.
part3_experiments_and_demo.ipynb (GPU runtime): the long-run and stress-test experiments, then a playable demo where you steer the snake with your keyboard while the network runs the game and a real CPU checks every bit.
snake.ch8 also runs in any normal CHIP-8 emulator. Keys: 2 = up, 8 = down, 4 = left, 6 = right.
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
