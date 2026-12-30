---
source: "https://media.ccc.de/v/40c3-3109-from-finding-bugs-to-shipping-fixes-scaling-firefox-security-in-the-age-of-llms"
hn_url: "https://news.ycombinator.com/item?id=51119578"
title: "From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs [video]"
article_title: "From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs\n- media.ccc.de"
image: "https://static.media.ccc.de/media/congress/2026/3109-74023aea-c6cf-5c65-85d8-8bd005451908_preview.jpg"
author: "speckx"
captured_at: "2026-12-30T15:49:16Z"
capture_tool: "hn-digest"
hn_id: 51119578
score: 1
comments: 0
posted_at: "2026-12-30T14:58:02Z"
tags:
  - hacker-news
---

# From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs [video]

- HN: [51119578](https://news.ycombinator.com/item?id=51119578)
- Source: [media.ccc.de](https://media.ccc.de/v/40c3-3109-from-finding-bugs-to-shipping-fixes-scaling-firefox-security-in-the-age-of-llms)
- Score: 1
- Comments: 0
- Posted: 2026-12-30T14:58:02Z

## Translation

Title: From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs [video]
Article title: From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs
- media.ccc.de
Description: In January-August 2026, LLM-driven bug discovery using models such as Claude Mythos Preview became Firefox's largest source of security b...

Article text:
From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs
- media.ccc.de
System
From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs
Frederik Braun and
Christian Holler
access
Security and Hacking
Playlists:
'40c3' videos starting here
/
audio
40 min
In January-August 2026, LLM-driven bug discovery using models such as Claude Mythos Preview became Firefox's largest source of security bugs. Overall, security reports increased more than sevenfold compared with the previous year. Most of these findings came from our own tooling: We used our existing threat model to guide discovery and automated verification, which resulted in easily reproducible reports for hard-to-fuzz vulnerabilities, including sandbox escapes. The unexpected volume exposed bottlenecks across every step in our development lifecycle, requiring additional tooling. With this automation, we fixed more security bugs per release than ever. After being the "fastest vendor to patch" at Pwn2Own 2025, we got ahead of the attacks in 2026: our pre-event fixes forced several contestants to withdraw, and Firefox emerged from the competition without a successful compromise. However, not everything that can be automated should be. We still require humans to make the early design decisions and review our changes. As the workload increases, we must take care of the people doing the work and keep the pressure on teams manageable. This talk will share what worked for us, where bottlenecks remain and how others might learn from our experience.
Outline of the presentation content:
A spreadsheet is not enough. Manually reviewing bugs is already outpaced by tooling on the very first day.
Despite fuzzing being relevant and productive, the LLM-discovered bugs outscale all other findings
Making developers trust our findings: How we focus on verification and reproduction
A moving bottleneck: After bug filing, we need to support triage, fix verification and other parts of the process. A pre-existing fuzzing infrastructure helps here.
pwn2own 2026 as a deadline. Are others finding as many bugs as we are?
What to scale and how to keep humans sane. Maintaining responsibility during increased throughput
What can others learn from all of this?
Licensed to the public under http://creativecommons.org/licenses/by/4.0
This Talk was translated into multiple languages. The files available
for download contain all languages as separate audio-tracks. Most
desktop video players allow you to choose between them.
Please look for "audio tracks" in your desktop video player.

## Original Extract

In January-August 2026, LLM-driven bug discovery using models such as Claude Mythos Preview became Firefox's largest source of security b...

From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs
- media.ccc.de
System
From Finding Bugs to Shipping Fixes: Scaling Firefox Security in the Age of LLMs
Frederik Braun and
Christian Holler
access
Security and Hacking
Playlists:
'40c3' videos starting here
/
audio
40 min
In January-August 2026, LLM-driven bug discovery using models such as Claude Mythos Preview became Firefox's largest source of security bugs. Overall, security reports increased more than sevenfold compared with the previous year. Most of these findings came from our own tooling: We used our existing threat model to guide discovery and automated verification, which resulted in easily reproducible reports for hard-to-fuzz vulnerabilities, including sandbox escapes. The unexpected volume exposed bottlenecks across every step in our development lifecycle, requiring additional tooling. With this automation, we fixed more security bugs per release than ever. After being the "fastest vendor to patch" at Pwn2Own 2025, we got ahead of the attacks in 2026: our pre-event fixes forced several contestants to withdraw, and Firefox emerged from the competition without a successful compromise. However, not everything that can be automated should be. We still require humans to make the early design decisions and review our changes. As the workload increases, we must take care of the people doing the work and keep the pressure on teams manageable. This talk will share what worked for us, where bottlenecks remain and how others might learn from our experience.
Outline of the presentation content:
A spreadsheet is not enough. Manually reviewing bugs is already outpaced by tooling on the very first day.
Despite fuzzing being relevant and productive, the LLM-discovered bugs outscale all other findings
Making developers trust our findings: How we focus on verification and reproduction
A moving bottleneck: After bug filing, we need to support triage, fix verification and other parts of the process. A pre-existing fuzzing infrastructure helps here.
pwn2own 2026 as a deadline. Are others finding as many bugs as we are?
What to scale and how to keep humans sane. Maintaining responsibility during increased throughput
What can others learn from all of this?
Licensed to the public under http://creativecommons.org/licenses/by/4.0
This Talk was translated into multiple languages. The files available
for download contain all languages as separate audio-tracks. Most
desktop video players allow you to choose between them.
Please look for "audio tracks" in your desktop video player.
