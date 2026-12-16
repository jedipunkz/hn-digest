---
source: "https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu"
hn_url: "https://news.ycombinator.com/item?id=50927718"
title: "Developers build an open-source OS that runs AI agents inside an Nvidia GPU"
article_title: "Developers build an open-source OS that runs AI agents inside an Nvidia GPU — GCPU ditches CPU round-trips to run Bash, Git, and Python in VRAM, claims sandboxes 130x faster than on a CPU | Tom's Hardware"
image: "https://cdn.mos.cms.futurecdn.net/koWeyfy9Qn273S8cznxsAm-2000-80.jpg"
author: "jonbaer"
captured_at: "2026-12-16T23:48:11Z"
capture_tool: "hn-digest"
hn_id: 50927718
score: 1
comments: 0
posted_at: "2026-12-16T23:16:54Z"
tags:
  - hacker-news
---

# Developers build an open-source OS that runs AI agents inside an Nvidia GPU

- HN: [50927718](https://news.ycombinator.com/item?id=50927718)
- Source: [www.tomshardware.com](https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu)
- Score: 1
- Comments: 0
- Posted: 2026-12-16T23:16:54Z

## Translation

Title: Developers build an open-source OS that runs AI agents inside an Nvidia GPU
Article title: Developers build an open-source OS that runs AI agents inside an Nvidia GPU — GCPU ditches CPU round-trips to run Bash, Git, and Python in VRAM, claims sandboxes 130x faster than on a CPU | Tom's Hardware
Description: Tests used an A100, but outside researchers say a modified version runs on an RTX 5070 Ti.

Article text:
Skip to main content
Become a member for free
Join for quick access. Enter your email below and we'll send confirmation plus sign you up to our newsletter.
By submitting your information you agree to the
Terms & Conditions
and
Privacy Policy
and are aged 16 or over.
Choose how you want to join Tom’s Hardware
MEMBER
Get started with free access to reviews, badges and discussions.
Unlock exclusive tools and insights for enthusiasts who want more.
Access Bench, Roadmaps, deep analysis and other exclusive tools.
Bench Performance Database
Dive into our proprietary testing data and compare hardware with detailed benchmarks.
Go beyond the headlines with expert reporting on the hardware industry.
Track upcoming CPUs, GPUs and tech releases before they arrive.
In-depth features, interviews and insider stories from the world of hardware.
Expert insights and analysis delivered to your inbox.
Bench Performance Database
Dive into our proprietary testing data and compare hardware with detailed benchmarks.
Go beyond the headlines with expert reporting on the hardware industry.
Track upcoming CPUs, GPUs and tech releases before they arrive.
In-depth features, interviews and insider stories from the world of hardware.
Expert insights and analysis delivered to your inbox.
Welcome
to
Tom's Hardware club !
Hi
,
Your membership journey starts here.
Keep exploring and earning more as a member.
News, reviews, and technical insights.
Reviews, benchmarks, and updates on current GPUs.
See what you’ve unlocked.
Explore your membership
benefits.
Keep exploring with your premium access.
Become a member for free
Join for quick access. Enter your email below and we'll send confirmation plus sign you up to our newsletter.
By submitting your information you agree to the
Terms & Conditions
and
Privacy Policy
and are aged 16 or over.
Tom's Hardware
US Edition
UK
US
Australia
Canada
RSS
Sign in
Best Picks
CPU Buying Advice
CPU Best Picks
GPU Buying Advice
GPU Best Picks
Laptop Buying Advice
Laptop Best Picks
More Buying Advice
Keyboard Best Picks
CPUs
CPU Brands
Nvidia RTX Spark
GPUs
GPU Brands
Nvidia Blackwell
AI Architecture
Nvidia Vera Rubin
News
Tech Industry News
CPU News
Software & AI
Artificial Intelligence
Machine Learning
Coupons
Laptop and PC Coupons
Dell Coupon Codes
Hardware Coupons
Newegg Promo Codes
Software Coupons
Bitdefender Coupons
Gaming Coupons
Kinguin Discount Codes
CPU Buying Advice
CPU Best Picks
GPU Buying Advice
GPU Best Picks
Laptop Buying Advice
Laptop Best Picks
More Buying Advice
Keyboard Best Picks
AI Architecture
Nvidia Vera Rubin
PC Components
View PC Components
Tech Industry News
View Tech Industry News
Software & AI
View Software & AI
Artificial Intelligence
View Artificial Intelligence
Operating Systems
View Operating Systems
Laptop and PC Coupons
View Laptop and PC Coupons
Hardware Coupons
View Hardware Coupons
Software Coupons
View Software Coupons
Gaming Coupons
View Gaming Coupons
Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
By submitting your information you agree to the Terms & Conditions and Privacy Policy and are aged 16 or over.
svg]:max-h-[var(--modal-logo-height,40px)] h-[var(--modal-logo-height,40px)] [&>svg]:w-auto [&>svg]:h-full my-4">
Tom's Hardware
Stay On the Cutting Edge: Get the Tom's Hardware Newsletter
Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
Unlock instant access to exclusive member features.
a]:underline font-article-copy">
By submitting your information you agree to the Terms & Conditions and Privacy Policy and are aged 16 or over.
You are now subscribed
Your newsletter sign-up was successful
Get full access to premium articles, exclusive features and a growing list of member rewards.
Developers build an open-source OS that runs AI agents inside an Nvidia GPU — GCPU ditches CPU round-trips to run Bash, Git, and Python in VRAM, claims sandboxes 130x faster than on a CPU
Tests used an A100, but outside researchers say a modified version runs on an RTX 5070 Ti.
a]:text-inherit [&>a]:underline">
When you purchase through links on our site, we may earn an affiliate commission. Here’s how it works .
(Image credit: Nvidia)
{alert('Link copied')}).catch(err => {console.error('Failed to copy: ', err)})" data-platform="copy_link" data-action="" class="font-ui-heading py-2 text-sm text-neutral-700 hover:bg-neutral-100 transition-colors no-underline block cursor-pointer border-0 bg-transparent w-full text-left normal-case" aria-label="Copy link" role="menuitem" data-analytics-id="article-social" analytics-label="utility-bar-social-share-copy-link" analytics-name="utility-bar-secondary" data-mrf-recirculation="article-social">
Copy link
0
Join the conversation
Follow us
Add us as a preferred source on Google
Newsletter
Subscribe to our newsletter
Generated Computers, a self-described research lab, has released GCPU, an open-source operating system (OS) for AI agents that can run inside an Nvidia GPU. The AI model, as well as the agent’s files and tools, all stay within the card’s memory, with the GPU side in charge rather than the CPU. The developers claim sandboxes up to 130 times faster than on a CPU. The OS can run versions of everyday coding tools, including Python, Linux’s Bash command line, Git for tracking code changes, and SQLite for small databases.
Since the 1940s, every computer has put the CPU in charge. December 12, 2026
AI agents are models that can answer questions or act on their own, running tests, modifying files, and so on. Usually the model will think on the GPU, which is faster, but the actions normally run on the CPU, specifically inside a secure sandbox. This creates a loop where the GPU hands the CPU a command to run with the results coming back, and this trip can occur hundreds of times for a single task, adding delays.
As Nvidia vice president of hyperscale and HPC Ian Buck told press, including Tom’s Hardware , at GTC in March : “We’re not going to run that Python on the GPU. It’s a CPU job.” He was talking about code that AI models write while they’re being trained, but inference and agents have also increased server CPU demand . GCPU, though, works the other way, by keeping work on the GPU and avoiding the trip where it can.
The GPU normally gets its work from the CPU in batches, then reports back after each one. GCPU, instead, launches a single never-ending GPU program so it doesn’t have to go back and fetch more instructions. This involves a four-part loop: pick which agent goes next, run the model, run the tool the model requests, then feed back the result. The model’s math still runs on code from vLLM, a widely used open-source software solution for serving AI models.
Any needed files live in a file system that the developers built in the GPU’s memory. It’s a simple and fast matter for the agent to try risky things as it can swap back to a snapshot of the whole project very rapidly, with each snapshot taking only about 15 microseconds, as nothing is copied until something changes. The tools include a version of Python 3.12 that’s compiled to run on the GPU, and a check by the developers shows it gave identical output to Python on a CPU for 70 out of 74 test projects.
Dev's open-source program lets Nvidia and AMD GPUs share VRAM directly in one PC
Cyanogen co-founder unveils Kora, a Linux OS that splits AI models across the CPU, GPU, and NPU
Open-source USB tool unlocks Nvidia's half-speed GPU AI limiter on Windows
Some jobs are too large to stay on the card, though, and anything that needs the internet also has to go to the CPU through an optional helper that’s off by default.
Of course, the developers’ 130x performance claim is almost too good to be true. The result, from a machine with an Nvidia A100, a data-center card , is derived from looking at how long it takes for the CPU side to start a brand-new sandbox and run a command in it, which is 94 milliseconds, against the GPU side, which ran all 1,000 commands in one sandbox that was already open, at 0.72 milliseconds each. The commands in question were tiny text searches. The given figure then probably says more about the cost of starting a sandbox than how fast the GPU actually does the work.
Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
By submitting your information you agree to the Terms & Conditions and Privacy Policy and are aged 16 or over.
With real Python jobs, the gap shrinks to only about 3.5 times faster, with GCPU completing 100 short jobs, eight at a time, in 1.73 seconds versus 6.11 on eight CPU cores, although the GPU’s side is encrypted. With the jobs run singly, it was roughly even, with GCPU at 12.8 seconds and the CPU at 12.
For chat, the median time to the first token, or first bit of text, is 80 milliseconds versus vLLM’s 193, with 16 simultaneous users. With just one user, 39 to 43, so the pattern is clear: the gains show up under load. That said, the slowest gaps between tokens were longer on GCPU at 16 users, at 38.2 milliseconds versus 12.6 at the 95th percentile. Additionally, total output speed was the same at 16 users, and GCPU leaves some text processing to the users’ side that vLLM handles on its server.
Speed is only one part of the performance equation; the other is quality. On 100 coding tasks, GCPU passed 66 tasks with one try each, against 66.3, a three-run average, on a normal setup. The 88 out of 100 the project reports on its front page is when the agent has up to four whacks at each task, with the hidden grading test picking the winner. Five of the 88 passed only after the developers made fixes and reran them. At the end of the day, the quality does seem to hold up, but the performance claims vary with load, as the table below shows.
Open-source project splits one GeForce RTX 3090 between four virtual machines without Nvidia’s vGPU license
AI agents design an entirely new CPU architecture from scratch, startup claims
Open source project renders your Windows 11 desktop using the NPU rather than the GPU
GCPU’s own test results, and what each compared
Test
CPU opens a new sandbox each time
Coding tasks passed, up to four tries
Coming back to the encryption, GCPU’s mode with that enabled has any prompts, files, or code unscrambled only inside the GPU’s memory, and the PC sees it as scrambled; the project says a server’s operator “only ever sees ciphertext.” That said, the A100 has no hardware mode for shielding its memory from the machine’s owner and, without that, the project’s own security guide says, “Host root can read every agent’s workspace.” Newer Nvidia cards, like the H100, H200, and B200, do have this mode.
Agents on one GPU aren’t cut off from each other by hardware, either, and a single GPU fault, like a bad memory access, will stop every agent on the card. For those reasons, agents from different customers shouldn’t share a GPU unless the card is split up in hardware, which reduces the value of the “many tenants share one GPU” application of the project. The developers did dive into the project to find and fix bugs in a transparent manner. This gives some comfort to potential users, but we have already seen agents using shared hardware to get past software security walls .
The project is free under the Apache 2.0 license and needs Linux with an Nvidia GPU. The developers have tested the full system only on the A100. The sandbox part, at least, can be tried without downloading any AI model, as it plugs into Claude Code and Cursor.
One group of independent researchers says it’s already running the project on smaller cards, including an RTX 5070 Ti, a consumer GPU, through Linux inside Windows 11 , though they had to modify the code for it. They say they also got it to work on an RTX A2000, so support for other cards seems possible, but the group limits its 5070 Ti claim to that one card and setup. What’s next for the developers is to get internet access working from the GPU itself, which they say already works in testing. The enc

[truncated]

## Original Extract

Tests used an A100, but outside researchers say a modified version runs on an RTX 5070 Ti.

Skip to main content
Become a member for free
Join for quick access. Enter your email below and we'll send confirmation plus sign you up to our newsletter.
By submitting your information you agree to the
Terms & Conditions
and
Privacy Policy
and are aged 16 or over.
Choose how you want to join Tom’s Hardware
MEMBER
Get started with free access to reviews, badges and discussions.
Unlock exclusive tools and insights for enthusiasts who want more.
Access Bench, Roadmaps, deep analysis and other exclusive tools.
Bench Performance Database
Dive into our proprietary testing data and compare hardware with detailed benchmarks.
Go beyond the headlines with expert reporting on the hardware industry.
Track upcoming CPUs, GPUs and tech releases before they arrive.
In-depth features, interviews and insider stories from the world of hardware.
Expert insights and analysis delivered to your inbox.
Bench Performance Database
Dive into our proprietary testing data and compare hardware with detailed benchmarks.
Go beyond the headlines with expert reporting on the hardware industry.
Track upcoming CPUs, GPUs and tech releases before they arrive.
In-depth features, interviews and insider stories from the world of hardware.
Expert insights and analysis delivered to your inbox.
Welcome
to
Tom's Hardware club !
Hi
,
Your membership journey starts here.
Keep exploring and earning more as a member.
News, reviews, and technical insights.
Reviews, benchmarks, and updates on current GPUs.
See what you’ve unlocked.
Explore your membership
benefits.
Keep exploring with your premium access.
Become a member for free
Join for quick access. Enter your email below and we'll send confirmation plus sign you up to our newsletter.
By submitting your information you agree to the
Terms & Conditions
and
Privacy Policy
and are aged 16 or over.
Tom's Hardware
US Edition
UK
US
Australia
Canada
RSS
Sign in
Best Picks
CPU Buying Advice
CPU Best Picks
GPU Buying Advice
GPU Best Picks
Laptop Buying Advice
Laptop Best Picks
More Buying Advice
Keyboard Best Picks
CPUs
CPU Brands
Nvidia RTX Spark
GPUs
GPU Brands
Nvidia Blackwell
AI Architecture
Nvidia Vera Rubin
News
Tech Industry News
CPU News
Software & AI
Artificial Intelligence
Machine Learning
Coupons
Laptop and PC Coupons
Dell Coupon Codes
Hardware Coupons
Newegg Promo Codes
Software Coupons
Bitdefender Coupons
Gaming Coupons
Kinguin Discount Codes
CPU Buying Advice
CPU Best Picks
GPU Buying Advice
GPU Best Picks
Laptop Buying Advice
Laptop Best Picks
More Buying Advice
Keyboard Best Picks
AI Architecture
Nvidia Vera Rubin
PC Components
View PC Components
Tech Industry News
View Tech Industry News
Software & AI
View Software & AI
Artificial Intelligence
View Artificial Intelligence
Operating Systems
View Operating Systems
Laptop and PC Coupons
View Laptop and PC Coupons
Hardware Coupons
View Hardware Coupons
Software Coupons
View Software Coupons
Gaming Coupons
View Gaming Coupons
Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
By submitting your information you agree to the Terms & Conditions and Privacy Policy and are aged 16 or over.
svg]:max-h-[var(--modal-logo-height,40px)] h-[var(--modal-logo-height,40px)] [&>svg]:w-auto [&>svg]:h-full my-4">
Tom's Hardware
Stay On the Cutting Edge: Get the Tom's Hardware Newsletter
Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
Unlock instant access to exclusive member features.
a]:underline font-article-copy">
By submitting your information you agree to the Terms & Conditions and Privacy Policy and are aged 16 or over.
You are now subscribed
Your newsletter sign-up was successful
Get full access to premium articles, exclusive features and a growing list of member rewards.
Developers build an open-source OS that runs AI agents inside an Nvidia GPU — GCPU ditches CPU round-trips to run Bash, Git, and Python in VRAM, claims sandboxes 130x faster than on a CPU
Tests used an A100, but outside researchers say a modified version runs on an RTX 5070 Ti.
a]:text-inherit [&>a]:underline">
When you purchase through links on our site, we may earn an affiliate commission. Here’s how it works .
(Image credit: Nvidia)
{alert('Link copied')}).catch(err => {console.error('Failed to copy: ', err)})" data-platform="copy_link" data-action="" class="font-ui-heading py-2 text-sm text-neutral-700 hover:bg-neutral-100 transition-colors no-underline block cursor-pointer border-0 bg-transparent w-full text-left normal-case" aria-label="Copy link" role="menuitem" data-analytics-id="article-social" analytics-label="utility-bar-social-share-copy-link" analytics-name="utility-bar-secondary" data-mrf-recirculation="article-social">
Copy link
0
Join the conversation
Follow us
Add us as a preferred source on Google
Newsletter
Subscribe to our newsletter
Generated Computers, a self-described research lab, has released GCPU, an open-source operating system (OS) for AI agents that can run inside an Nvidia GPU. The AI model, as well as the agent’s files and tools, all stay within the card’s memory, with the GPU side in charge rather than the CPU. The developers claim sandboxes up to 130 times faster than on a CPU. The OS can run versions of everyday coding tools, including Python, Linux’s Bash command line, Git for tracking code changes, and SQLite for small databases.
Since the 1940s, every computer has put the CPU in charge. December 12, 2026
AI agents are models that can answer questions or act on their own, running tests, modifying files, and so on. Usually the model will think on the GPU, which is faster, but the actions normally run on the CPU, specifically inside a secure sandbox. This creates a loop where the GPU hands the CPU a command to run with the results coming back, and this trip can occur hundreds of times for a single task, adding delays.
As Nvidia vice president of hyperscale and HPC Ian Buck told press, including Tom’s Hardware , at GTC in March : “We’re not going to run that Python on the GPU. It’s a CPU job.” He was talking about code that AI models write while they’re being trained, but inference and agents have also increased server CPU demand . GCPU, though, works the other way, by keeping work on the GPU and avoiding the trip where it can.
The GPU normally gets its work from the CPU in batches, then reports back after each one. GCPU, instead, launches a single never-ending GPU program so it doesn’t have to go back and fetch more instructions. This involves a four-part loop: pick which agent goes next, run the model, run the tool the model requests, then feed back the result. The model’s math still runs on code from vLLM, a widely used open-source software solution for serving AI models.
Any needed files live in a file system that the developers built in the GPU’s memory. It’s a simple and fast matter for the agent to try risky things as it can swap back to a snapshot of the whole project very rapidly, with each snapshot taking only about 15 microseconds, as nothing is copied until something changes. The tools include a version of Python 3.12 that’s compiled to run on the GPU, and a check by the developers shows it gave identical output to Python on a CPU for 70 out of 74 test projects.
Dev's open-source program lets Nvidia and AMD GPUs share VRAM directly in one PC
Cyanogen co-founder unveils Kora, a Linux OS that splits AI models across the CPU, GPU, and NPU
Open-source USB tool unlocks Nvidia's half-speed GPU AI limiter on Windows
Some jobs are too large to stay on the card, though, and anything that needs the internet also has to go to the CPU through an optional helper that’s off by default.
Of course, the developers’ 130x performance claim is almost too good to be true. The result, from a machine with an Nvidia A100, a data-center card , is derived from looking at how long it takes for the CPU side to start a brand-new sandbox and run a command in it, which is 94 milliseconds, against the GPU side, which ran all 1,000 commands in one sandbox that was already open, at 0.72 milliseconds each. The commands in question were tiny text searches. The given figure then probably says more about the cost of starting a sandbox than how fast the GPU actually does the work.
Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.
By submitting your information you agree to the Terms & Conditions and Privacy Policy and are aged 16 or over.
With real Python jobs, the gap shrinks to only about 3.5 times faster, with GCPU completing 100 short jobs, eight at a time, in 1.73 seconds versus 6.11 on eight CPU cores, although the GPU’s side is encrypted. With the jobs run singly, it was roughly even, with GCPU at 12.8 seconds and the CPU at 12.
For chat, the median time to the first token, or first bit of text, is 80 milliseconds versus vLLM’s 193, with 16 simultaneous users. With just one user, 39 to 43, so the pattern is clear: the gains show up under load. That said, the slowest gaps between tokens were longer on GCPU at 16 users, at 38.2 milliseconds versus 12.6 at the 95th percentile. Additionally, total output speed was the same at 16 users, and GCPU leaves some text processing to the users’ side that vLLM handles on its server.
Speed is only one part of the performance equation; the other is quality. On 100 coding tasks, GCPU passed 66 tasks with one try each, against 66.3, a three-run average, on a normal setup. The 88 out of 100 the project reports on its front page is when the agent has up to four whacks at each task, with the hidden grading test picking the winner. Five of the 88 passed only after the developers made fixes and reran them. At the end of the day, the quality does seem to hold up, but the performance claims vary with load, as the table below shows.
Open-source project splits one GeForce RTX 3090 between four virtual machines without Nvidia’s vGPU license
AI agents design an entirely new CPU architecture from scratch, startup claims
Open source project renders your Windows 11 desktop using the NPU rather than the GPU
GCPU’s own test results, and what each compared
Test
CPU opens a new sandbox each time
Coding tasks passed, up to four tries
Coming back to the encryption, GCPU’s mode with that enabled has any prompts, files, or code unscrambled only inside the GPU’s memory, and the PC sees it as scrambled; the project says a server’s operator “only ever sees ciphertext.” That said, the A100 has no hardware mode for shielding its memory from the machine’s owner and, without that, the project’s own security guide says, “Host root can read every agent’s workspace.” Newer Nvidia cards, like the H100, H200, and B200, do have this mode.
Agents on one GPU aren’t cut off from each other by hardware, either, and a single GPU fault, like a bad memory access, will stop every agent on the card. For those reasons, agents from different customers shouldn’t share a GPU unless the card is split up in hardware, which reduces the value of the “many tenants share one GPU” application of the project. The developers did dive into the project to find and fix bugs in a transparent manner. This gives some comfort to potential users, but we have already seen agents using shared hardware to get past software security walls .
The project is free under the Apache 2.0 license and needs Linux with an Nvidia GPU. The developers have tested the full system only on the A100. The sandbox part, at least, can be tried without downloading any AI model, as it plugs into Claude Code and Cursor.
One group of independent researchers says it’s already running the project on smaller cards, including an RTX 5070 Ti, a consumer GPU, through Linux inside Windows 11 , though they had to modify the code for it. They say they also got it to work on an RTX A2000, so support for other cards seems possible, but the group limits its 5070 Ti claim to that one card and setup. What’s next for the developers is to get internet access working from the GPU itself, which they say already works in testing. The enc

[truncated]
