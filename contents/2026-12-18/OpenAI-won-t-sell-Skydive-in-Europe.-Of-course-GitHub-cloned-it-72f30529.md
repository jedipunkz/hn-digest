---
source: "https://shovelssignals.beehiiv.com/p/openai-charges-100-month-for-skydive-and-won-t-sell-it-in-europe-of-course-github-cloned-it"
hn_url: "https://news.ycombinator.com/item?id=50952086"
title: "OpenAI won't sell Skydive in Europe. Of course GitHub cloned it"
article_title: "OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it."
image: "https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,quality=80,width=1200,onerror=redirect/uploads/publication/logo/758bfdff-649b-48c1-a712-06ca61957d8a/shovels-signals-avatar.png"
author: "rocky_yorkspark"
captured_at: "2026-12-18T14:44:13Z"
capture_tool: "hn-digest"
hn_id: 50952086
score: 1
comments: 0
posted_at: "2026-12-18T14:39:30Z"
tags:
  - hacker-news
---

# OpenAI won't sell Skydive in Europe. Of course GitHub cloned it

- HN: [50952086](https://news.ycombinator.com/item?id=50952086)
- Source: [shovelssignals.beehiiv.com](https://shovelssignals.beehiiv.com/p/openai-charges-100-month-for-skydive-and-won-t-sell-it-in-europe-of-course-github-cloned-it)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T14:39:30Z

## Translation

Title: OpenAI won't sell Skydive in Europe. Of course GitHub cloned it
Article title: OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it.
Description: Three open-source clones, 33,000 stars in 48 hours, and four catches nobody's quoting. Numbers checked Dec 17, 21:25 Toronto time.

Article text:
OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it. Search Archive Authors Login Sign Up Home
OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it.
OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it.
Three open-source clones, 33,000 stars in 48 hours, and four catches nobody's quoting. Numbers checked Dec 17, 21:25 Toronto time.
On December 14, OpenAI shipped Skydive: a mode inside the ChatGPT Mac app where you talk, and it watches your screen and clicks, types and switches apps for you, completely hands-free. It’s impressive. It’s also locked down tight. Mac only. ChatGPT Pro only, which starts at $100 a month. Not available to Pro users in the EEA, the UK or Switzerland — unless you’re on Business Premium. And it draws from the same weekly allowance as ChatGPT and Codex.
GitHub answered within about 48 hours. I checked the numbers tonight (Dec 17, 21:25 Toronto time):
Freefall (walidboulanouar/freefall) — created Dec 15. 26,282 stars, 4,634 forks, MIT. macOS first, Apple silicon. It works with any model: OpenAI, Anthropic, Gemini, OpenRouter, or a local one.
OpenSky (saadkamal/opensky) — created Dec 14. 4,900 stars, 688 forks, MIT. It runs on macOS, Windows and Linux. It also runs fully offline with Ollama and Whisper.
DeskDive (lymvista/DeskDive) — created Dec 15. 2,339 stars, 275 forks, Rust, about 17 MB. It claims under-6ms screen capture. It ships an MCP server.
Full disclosure up front: I have not installed any of the three. Each one asks for the highest-privilege permissions your computer has: screen recording, accessibility control, microphone. I run a small studio. My main machine holds client data. I do not hand that machine to a two-day-old binary. This is a teardown of the repos and the business. It is not a review.
Nobody leaked code. Nobody forked Skydive. Skydive is closed-source. The clones copied the idea and the interaction: stream the screen, stream the voice, act before the sentence ends.
Read the demand signal. OpenAI proved people want to talk to their computer. Then OpenAI priced it at $100+ a month and fenced off three regions. The clones sell the opposite: free, any model, your machine, your keys.
Watch who benefits. Freefall’s pitch — “works with any model” — turns every model provider into a distribution channel. OpenSky targets everyone OpenAI left out. That is most of the world’s computers. DeskDive bets on engineering: a 17 MB Rust binary instead of an Electron app, plus MCP so other agents can use it as eyes and hands.
Hacker News tells the same story from the other side. The Skydive launch thread drew about 1,669 points and 1,440 comments. Commenters split three ways: Jarvis is here, the demos look staged, and streaming your whole screen to a vendor is a privacy nightmare. The Freefall thread drew about 8 points. The crowd did not debate Freefall on HN. The crowd starred it on GitHub and reposted it on X. Stars measure curiosity. They do not measure trust.
I count four catches. Two should stop you today.
Catch 1: the installer asks you to bypass your own OS. Freefall’s Mac app carries no Apple Developer ID signature. macOS blocks the first launch. You click “Open Anyway” yourself. Worse, a GitHub issue filed today ( https://github.com/walidboulanouar/freefall/issues/1776 ) shows the one-line install script downloads a checksum from the same release it verifies, then strips the Gatekeeper quarantine flag for you. The checksum only proves the download did not corrupt. It does not prove the maintainer published it. One compromised maintainer token ships a malicious release, and the script verifies it against itself and opens it. You never see a warning. Then you grant screen recording, accessibility and microphone. Read that chain again before you run curl | sh.
Catch 2: the speed numbers come from simulations. Freefall’s README states plainly that its headline latency figures come from a simulated environment, not real models. One six-task test posted on X measured a median 0.50 seconds to first instruction for Skydive and about 10.19 seconds for Freefall. One sample is not a benchmark. But issues and comments repeat the same words: very slow, stuck listening. Skydive streams continuous video and prepares actions mid-sentence. The clones chain frame capture, transcription, planning, a safety gate and injected input. That pipeline cannot match native streaming today. The moat is not the interface. The moat is the realtime inference stack behind it.
Catch 3: a cloned repo can undo your privacy settings. Freefall reads a freefall.toml from the folder you run it in. A reviewer tested this boundary this week. The maintainers already blocked one dangerous override: a project config can no longer switch off confirmations. But the same test showed a project config can still wipe your exclude_bundle_ids list — the apps you hid from capture, like 1Password and Messages, go back to the model. Clone a repo, run the agent inside it, and your exclusions quietly vanish. The maintainers know the risk. They have not closed it yet.
Catch 4: prompt injection does not care which logo you run. A screen-watching agent reads text other people wrote: web pages, emails, documents. Malicious text on screen can instruct the model to do things you never asked. Security researchers flagged this for Skydive and Freefall alike. Dry-run mode and confirmation gates help. They do not remove the risk. The risk returns the moment you approve an action and look away. Reddit’s r/AI_Agents thread on Skydive shows the same split: one user reported a day’s work done in an hour, and top comments answered with distrust of handing a big company the keyboard. Both reactions are rational.
Stars are not a business. Right now none of the three has one. Count the load instead. Freefall carries 1,658 open issues and pull requests combined tonight, against a maintainer who started Monday night. OpenSky carries 159. DeskDive carries 56. That ratio shows where the energy sits. It also shows where the burnout risk sits.
The unglamorous work hides the money: signed and notarized builds, auto-updates, a safety and audit layer a team can approve, support when it breaks on a Tuesday. Nobody sells that yet. Whoever sells it first owns a business. So does whoever builds the vertical version: a voice agent that does one job for one profession, really well. The generic clone is the gold rush. The shovel is everything around it.
Mac user who wants the closest Skydive feel: Freefall holds the momentum. Momentum matters when code is this young. Wait for a signed build. Do not run the install script on a machine with client data.
Windows or Linux user: OpenSky is your only real option of the three. Offline mode is a genuine differentiator. It also ships signed builds, which Freefall does not.
Developer who wants to build on top: DeskDive offers the most interesting codebase. Small binary, MCP, third in stars.
Builders, take the real lesson. The lesson is not “clone faster.” A $100 paywall plus a regional fence is a market signal you can read from space. OpenAI ran the demand validation. The clones collect the receipt. Your job is to find the next fence before GitHub does — and to sell the trust layer the clones have not built yet.
I run YorkSpark, a small software studio in Ontario. I tear down things that are trending — an open-source project, an app, a game, sometimes a whole gold rush: what it replaces, who pays, and whether there’s a business in it. No installs on my main machine, no hype without numbers.

## Original Extract

Three open-source clones, 33,000 stars in 48 hours, and four catches nobody's quoting. Numbers checked Dec 17, 21:25 Toronto time.

OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it. Search Archive Authors Login Sign Up Home
OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it.
OpenAI charges $100/month for Skydive and won't sell it in Europe. Of course GitHub cloned it.
Three open-source clones, 33,000 stars in 48 hours, and four catches nobody's quoting. Numbers checked Dec 17, 21:25 Toronto time.
On December 14, OpenAI shipped Skydive: a mode inside the ChatGPT Mac app where you talk, and it watches your screen and clicks, types and switches apps for you, completely hands-free. It’s impressive. It’s also locked down tight. Mac only. ChatGPT Pro only, which starts at $100 a month. Not available to Pro users in the EEA, the UK or Switzerland — unless you’re on Business Premium. And it draws from the same weekly allowance as ChatGPT and Codex.
GitHub answered within about 48 hours. I checked the numbers tonight (Dec 17, 21:25 Toronto time):
Freefall (walidboulanouar/freefall) — created Dec 15. 26,282 stars, 4,634 forks, MIT. macOS first, Apple silicon. It works with any model: OpenAI, Anthropic, Gemini, OpenRouter, or a local one.
OpenSky (saadkamal/opensky) — created Dec 14. 4,900 stars, 688 forks, MIT. It runs on macOS, Windows and Linux. It also runs fully offline with Ollama and Whisper.
DeskDive (lymvista/DeskDive) — created Dec 15. 2,339 stars, 275 forks, Rust, about 17 MB. It claims under-6ms screen capture. It ships an MCP server.
Full disclosure up front: I have not installed any of the three. Each one asks for the highest-privilege permissions your computer has: screen recording, accessibility control, microphone. I run a small studio. My main machine holds client data. I do not hand that machine to a two-day-old binary. This is a teardown of the repos and the business. It is not a review.
Nobody leaked code. Nobody forked Skydive. Skydive is closed-source. The clones copied the idea and the interaction: stream the screen, stream the voice, act before the sentence ends.
Read the demand signal. OpenAI proved people want to talk to their computer. Then OpenAI priced it at $100+ a month and fenced off three regions. The clones sell the opposite: free, any model, your machine, your keys.
Watch who benefits. Freefall’s pitch — “works with any model” — turns every model provider into a distribution channel. OpenSky targets everyone OpenAI left out. That is most of the world’s computers. DeskDive bets on engineering: a 17 MB Rust binary instead of an Electron app, plus MCP so other agents can use it as eyes and hands.
Hacker News tells the same story from the other side. The Skydive launch thread drew about 1,669 points and 1,440 comments. Commenters split three ways: Jarvis is here, the demos look staged, and streaming your whole screen to a vendor is a privacy nightmare. The Freefall thread drew about 8 points. The crowd did not debate Freefall on HN. The crowd starred it on GitHub and reposted it on X. Stars measure curiosity. They do not measure trust.
I count four catches. Two should stop you today.
Catch 1: the installer asks you to bypass your own OS. Freefall’s Mac app carries no Apple Developer ID signature. macOS blocks the first launch. You click “Open Anyway” yourself. Worse, a GitHub issue filed today ( https://github.com/walidboulanouar/freefall/issues/1776 ) shows the one-line install script downloads a checksum from the same release it verifies, then strips the Gatekeeper quarantine flag for you. The checksum only proves the download did not corrupt. It does not prove the maintainer published it. One compromised maintainer token ships a malicious release, and the script verifies it against itself and opens it. You never see a warning. Then you grant screen recording, accessibility and microphone. Read that chain again before you run curl | sh.
Catch 2: the speed numbers come from simulations. Freefall’s README states plainly that its headline latency figures come from a simulated environment, not real models. One six-task test posted on X measured a median 0.50 seconds to first instruction for Skydive and about 10.19 seconds for Freefall. One sample is not a benchmark. But issues and comments repeat the same words: very slow, stuck listening. Skydive streams continuous video and prepares actions mid-sentence. The clones chain frame capture, transcription, planning, a safety gate and injected input. That pipeline cannot match native streaming today. The moat is not the interface. The moat is the realtime inference stack behind it.
Catch 3: a cloned repo can undo your privacy settings. Freefall reads a freefall.toml from the folder you run it in. A reviewer tested this boundary this week. The maintainers already blocked one dangerous override: a project config can no longer switch off confirmations. But the same test showed a project config can still wipe your exclude_bundle_ids list — the apps you hid from capture, like 1Password and Messages, go back to the model. Clone a repo, run the agent inside it, and your exclusions quietly vanish. The maintainers know the risk. They have not closed it yet.
Catch 4: prompt injection does not care which logo you run. A screen-watching agent reads text other people wrote: web pages, emails, documents. Malicious text on screen can instruct the model to do things you never asked. Security researchers flagged this for Skydive and Freefall alike. Dry-run mode and confirmation gates help. They do not remove the risk. The risk returns the moment you approve an action and look away. Reddit’s r/AI_Agents thread on Skydive shows the same split: one user reported a day’s work done in an hour, and top comments answered with distrust of handing a big company the keyboard. Both reactions are rational.
Stars are not a business. Right now none of the three has one. Count the load instead. Freefall carries 1,658 open issues and pull requests combined tonight, against a maintainer who started Monday night. OpenSky carries 159. DeskDive carries 56. That ratio shows where the energy sits. It also shows where the burnout risk sits.
The unglamorous work hides the money: signed and notarized builds, auto-updates, a safety and audit layer a team can approve, support when it breaks on a Tuesday. Nobody sells that yet. Whoever sells it first owns a business. So does whoever builds the vertical version: a voice agent that does one job for one profession, really well. The generic clone is the gold rush. The shovel is everything around it.
Mac user who wants the closest Skydive feel: Freefall holds the momentum. Momentum matters when code is this young. Wait for a signed build. Do not run the install script on a machine with client data.
Windows or Linux user: OpenSky is your only real option of the three. Offline mode is a genuine differentiator. It also ships signed builds, which Freefall does not.
Developer who wants to build on top: DeskDive offers the most interesting codebase. Small binary, MCP, third in stars.
Builders, take the real lesson. The lesson is not “clone faster.” A $100 paywall plus a regional fence is a market signal you can read from space. OpenAI ran the demand validation. The clones collect the receipt. Your job is to find the next fence before GitHub does — and to sell the trust layer the clones have not built yet.
I run YorkSpark, a small software studio in Ontario. I tear down things that are trending — an open-source project, an app, a game, sometimes a whole gold rush: what it replaces, who pays, and whether there’s a business in it. No installs on my main machine, no hype without numbers.
