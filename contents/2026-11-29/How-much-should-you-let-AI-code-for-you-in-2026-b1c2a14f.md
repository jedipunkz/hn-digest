---
source: "https://dmitryfrank.com/articles/ai_for_coding_in_2026"
hn_url: "https://news.ycombinator.com/item?id=50688388"
title: "How much should you let AI code for you in 2026?"
article_title: "How much should you let AI code for you in 2026? [Dmitry Frank]"
image: ""
author: "dimonomid"
captured_at: "2026-11-29T15:11:29Z"
capture_tool: "hn-digest"
hn_id: 50688388
score: 1
comments: 0
posted_at: "2026-11-29T14:46:54Z"
tags:
  - hacker-news
---

# How much should you let AI code for you in 2026?

- HN: [50688388](https://news.ycombinator.com/item?id=50688388)
- Source: [dmitryfrank.com](https://dmitryfrank.com/articles/ai_for_coding_in_2026)
- Score: 1
- Comments: 0
- Posted: 2026-11-29T14:46:54Z

## Translation

Title: How much should you let AI code for you in 2026?
Article title: How much should you let AI code for you in 2026? [Dmitry Frank]

Article text:
Nerdlog: fast, remote-first, multi-host TUI log viewer with timeline histogram and no central server , or how I implemented a radically simple alternative to Graylog (Go)
Montray: a tray icon and desktop alerts for systemd services and custom health checks (Go, Rust)
Multiload-Qubes : System monitor charts right in XFCE panel for Qubes OS (Rust)
Geekmarks : an Open-Source, API -driven, geeky bookmarking service (Go)
Connect Four 3D : a virtual 3D board game (Rust)
Bot Terminal : a crossplatform utility that performs binary data exchange via serial port. It allows one to set up flexible rules about how to reply to various requests (C++, Qt)
Reliable, Secure and Universal Backup for U2F Token
Treating Email More Like a Password Manager
How much should you let AI code for you in 2026?
Mocking time and testing event loops in Go
Why not improve error handling in our Go projects?
Rust Module System Encourages Poor Practices (Comparing to Go)
How I ended up writing a new real-time kernel
Unit-testing (embedded) C applications with Ceedling : let's write C code that doesn't suck
Object-oriented techniques in C : my experience on the topic, plus an utility for autogeneration of boilerplate code
Visualizing the Heap on Embedded Devices , and getting highly efficient heap manager for memory-constrained devices
TNeo RTOS : well-formed and carefully tested real-time kernel for 16- and 32-bit MCUs
Bmp writer : C module for painless generation of bmp screenshots (mainly for embedded usage)
DFTrig : C module for calculation of trigonometric functions by lookup table, table generator included.
Indent with tabs, align with spaces
How JavaScript closures work under the hood : an illustrated explanation
Testing Socket.io + Passport.socketio with Mocha
Let's Run Lisp on a Microcontroller (this one is not at all practical, just for fun)
Vim: convenient code navigation for your projects : thorough explanation of advanced Indexer + Vimprj usage
Vim-Indexer : plugin for Vim that provides painless transparent tags generation
Vimprj : plugin for Vim that helps you manage options for multiple projects
Quit another window : plugin for Vim that helps you close arbitrary window without bothering to leave the current one
My Udev Notify : little bash script that shows notifications when any USB device is plugged/unplugged
Fuzzy bookmarks for your shell : very efficient and convenient way to keep a list of frequently accessed directories from shell
Docker: Printable Quick Reference (Cheat Sheet)
Mongoose Embedded Networking Library on nRF51 and nRF52 (Bluetooth)
Standard interface between a text editor and an IDE?
Microchip PICkit3, Don't Halloo Till You Are Out of the Wood
Qt Creator in VirtualBox with Windows guest OS
Outside of software engineering
Bulgaria Freelance Taxes: Detailed Breakdown
Yesterday (amateur cover with my own silly lyrics)
How much should you let AI code for you in 2026?
Levels of LLM involvement
Problems with vibejunior or vibefull
LLMs for natural language text
Other AI-related notes
Development and fun
How much time is actually saved by LLMs
How much should you let AI code for you in 2026?
(In this text I'll be using terms “AI” and “LLM” pretty much interchangeably)
It's interesting how much the engineering community is split right now.
On one hand, we have very respectable people like Andrej Karpathy, who even in 2025 said that he doesn't read diffs anymore (and he also coined the term “vibe coding”), or Peter Steinberger who ships the code he doesn't read . Or Coinbase CEO even saying that non-technical teams are now shipping production code .
On the other hand, there are a lot of anti-AI folks, with the open-source subreddit issuing an extremely broad anti-AI policy (effectively banning even the Linux kernel, apparently), or this community of people who proudly say that they write code by hand . Technical communities like Hacker News, Reddit or Lobsters regularly have heated debates in the comments, where anti-AI folks call their opponents “ignorant” or worse.
So of course I don't expect everyone to agree with me here.
My personal take on that is, shortly: use AI for what it's good at as much as you can, but not more.
We need to introduce some vocabulary as a basis for discussion. To use an LLM or not to use an LLM is not black-and-white, there are multiple ways to classify the levels of LLM involvement; but I find it most useful to categorize it roughly like this:
vibezero : No LLM involvement at all. We just pretend it doesn't exist;
vibereview : All code is written manually, but LLM is used to review the code and point out issues (and the human, again, fixes the issues manually);
vibetyping : Most or all the code is written by an LLM, and the human reviews all of it, fully understands it, and owns the design and implementation;
vibejunior : Most or all the code is written by an LLM, the human understands and owns the design, but does not read most of the code;
vibefull : Everything is written by an LLM, the human only checks that it apparently works the way it's intended to work, and has no idea how it's implemented. Doesn't even have to be a technical person.
We of course shouldn't try to choose one single level for the whole project - depending on which part of the project you're implementing, we should select the most suitable level. For example I tend to go with slightly more vibe on tests for the production code, rather than production code itself.
But with LLMs as of late 2026, for regular churning out of backend or frontend code, I almost never see the point in using anything less than vibetyping , i.e. typing the actual code manually. There are exceptions to that rule, of course: some small surgical changes and highly specialized code can deserve to be typed manually. Educational purposes are also a totally valid case. Surely there are more exceptions too, but they remain exceptions. A year ago I was still typing some code; now I almost don't. An LLM is so much faster, and the practical outcomes of vibezero or vibereview are no better than those of vibetyping , so what's the point. Churning out code is what LLMs are really good at, and not using them is just counterproductive.
But LLMs often don't have good taste, and that's the part which we should be very aware of. That's why we often have to stay in vibetyping , and only go to vibejunior or vibefull when we have good reasons to do so.
Problems with vibejunior or vibefull
LLMs have little strategic thinking on their own (without you helping them), and even if you give them enough context, they don't necessarily take advantage of it. They often come up with the wrong abstractions. And the wrong abstractions are probably the most dangerous kind of slop, since they undermine all the effort built on top of them. That's the main issue with vibefull . I only go with vibefull if the cost of tech debt is nearly zero - for some throwaway or otherwise low-priority code.
And even pure vibejunior is often too much: in my experience as of 2026, LLMs love to be very diligent about working around some corner cases, and they often fail to step back and see which of these corner cases are totally false, which are not worth the complexity, and which should be fixed by addressing some separate root cause. So if you don't read the code at all, it'll likely overengineer parts which don't need it at all, and not give enough attention to more important parts.
So in the end, proper architecture on many levels is still on us humans, and if you let an LLM design your code without oversight (for the actual production systems which are intended to keep evolving and survive for many years), it will likely accumulate too much tech debt for you too fast.
First, I decide the vibe level. With everything that I said above, my approach is like this:
Default to vibetyping , and then see if there are reasons to go with more vibe. As mentioned, I almost never go with less vibe than vibetyping .
If it's actual important production code, I often stay on vibetyping or maybe slightly above it.
If it's tests for production code, I often go somewhat closer to vibejunior (and I like to verify manually that if I break some important part of the prod code, the vibecoded tests do break too).
If it's some minor low-priority dev-only tool, it's vibejunior to vibefull
If it's some one-off throwaway thing that I need to run once or so, it's often vibefull
Then, for vibetyping or vibejunior or anything in between (which is the most frequent case):
I think of the design: how would I implement the feature.
Having a good idea of the design, I do not explain it to LLM. Instead, I explain what needs to be done, and ask it to come up with the design on its own, and share it with me.
Then I compare its design to mine, think of pros and cons of each, and just chat about it with LLM. It might have considered something that I haven't, or vice versa. So we just chat and over time agree on the actual design.
Once we're both happy with the design, I ask it to implement it. If possible, I also like to teach it how to run the feature and try it out with real data or whatever the feature is about - this way the LLM can do part of the testing for me as well.
Once the code is written, I review it. The attention of my review depends on the vibe level I decided (see the definitions of vibetyping and vibejunior above), and it also depends on which part I am reviewing: I do review the important parts carefully, but I might just glance over plumbing and other boring parts. Obviously I bring up the issues with the LLM, and it either fixes the code, or, in some cases, convinces me that there are good reasons for its implementation.
Run the app and test the feature manually.
Once I'm happy with the code and the behavior, I'm writing a commit message describing the change (I tend to write it myself, see reasons below)
Having the change committed with the proper message, I start a fresh chat with LLM, preferably a few of them with different models, and ask them to review the commit, usually with no extra context. The idea is that the commit message should give them all the context they need, so if the reviewer (LLM or not) needs to know something, better put it in the commit message instead of explaining that separately.
Check what the reviewer LLMs found, and if it looks legit to me, copy it to the implementation LLM chat, and if we agree it's legit, ask it to fix it.
Some final round of testing: maybe test it manually again if there were changes during the review, maybe break some important pieces and verify that the vibecoded tests break as well, etc.
Submit for the actual human review.
From my experience, with this process, vibetyping gives better results in much less time, comparing to vibezero . So yes: quality goes up, cost goes down. A complete win-win, in my opinion.
And, it's just as good as vibereview but, again, in much less time. That's why I almost never go with less vibe than vibetyping . Just doesn't make sense.
LLMs for natural language text
So as you figured, I really don't mind LLMs writing the code for me, but, perhaps ironically, I do not like most of the prose they generate: code comments, commit messages, ticket descriptions, etc. Even this article was written 100% manually; I only used an LLM for some limited proofreading (so you can say this article was written using vibereview ).
The reason I don't like it is that, for example for code comments and commit messages it tends to write long and useless laundry lists of some implementation details, and completely skip the important parts like the reason for the change, rationale of some design decisions, alternatives considered, etc - everything that the code doesn't show and that the reviewer wants to know. So long story short, I tend to write at least the commit messages myself. I do accept many of its code comments, though still often have to edit or rewrite them manually.
It's a small part of the overall work so I do

[truncated]

## Original Extract

Nerdlog: fast, remote-first, multi-host TUI log viewer with timeline histogram and no central server , or how I implemented a radically simple alternative to Graylog (Go)
Montray: a tray icon and desktop alerts for systemd services and custom health checks (Go, Rust)
Multiload-Qubes : System monitor charts right in XFCE panel for Qubes OS (Rust)
Geekmarks : an Open-Source, API -driven, geeky bookmarking service (Go)
Connect Four 3D : a virtual 3D board game (Rust)
Bot Terminal : a crossplatform utility that performs binary data exchange via serial port. It allows one to set up flexible rules about how to reply to various requests (C++, Qt)
Reliable, Secure and Universal Backup for U2F Token
Treating Email More Like a Password Manager
How much should you let AI code for you in 2026?
Mocking time and testing event loops in Go
Why not improve error handling in our Go projects?
Rust Module System Encourages Poor Practices (Comparing to Go)
How I ended up writing a new real-time kernel
Unit-testing (embedded) C applications with Ceedling : let's write C code that doesn't suck
Object-oriented techniques in C : my experience on the topic, plus an utility for autogeneration of boilerplate code
Visualizing the Heap on Embedded Devices , and getting highly efficient heap manager for memory-constrained devices
TNeo RTOS : well-formed and carefully tested real-time kernel for 16- and 32-bit MCUs
Bmp writer : C module for painless generation of bmp screenshots (mainly for embedded usage)
DFTrig : C module for calculation of trigonometric functions by lookup table, table generator included.
Indent with tabs, align with spaces
How JavaScript closures work under the hood : an illustrated explanation
Testing Socket.io + Passport.socketio with Mocha
Let's Run Lisp on a Microcontroller (this one is not at all practical, just for fun)
Vim: convenient code navigation for your projects : thorough explanation of advanced Indexer + Vimprj usage
Vim-Indexer : plugin for Vim that provides painless transparent tags generation
Vimprj : plugin for Vim that helps you manage options for multiple projects
Quit another window : plugin for Vim that helps you close arbitrary window without bothering to leave the current one
My Udev Notify : little bash script that shows notifications when any USB device is plugged/unplugged
Fuzzy bookmarks for your shell : very efficient and convenient way to keep a list of frequently accessed directories from shell
Docker: Printable Quick Reference (Cheat Sheet)
Mongoose Embedded Networking Library on nRF51 and nRF52 (Bluetooth)
Standard interface between a text editor and an IDE?
Microchip PICkit3, Don't Halloo Till You Are Out of the Wood
Qt Creator in VirtualBox with Windows guest OS
Outside of software engineering
Bulgaria Freelance Taxes: Detailed Breakdown
Yesterday (amateur cover with my own silly lyrics)
How much should you let AI code for you in 2026?
Levels of LLM involvement
Problems with vibejunior or vibefull
LLMs for natural language text
Other AI-related notes
Development and fun
How much time is actually saved by LLMs
How much should you let AI code for you in 2026?
(In this text I'll be using terms “AI” and “LLM” pretty much interchangeably)
It's interesting how much the engineering community is split right now.
On one hand, we have very respectable people like Andrej Karpathy, who even in 2025 said that he doesn't read diffs anymore (and he also coined the term “vibe coding”), or Peter Steinberger who ships the code he doesn't read . Or Coinbase CEO even saying that non-technical teams are now shipping production code .
On the other hand, there are a lot of anti-AI folks, with the open-source subreddit issuing an extremely broad anti-AI policy (effectively banning even the Linux kernel, apparently), or this community of people who proudly say that they write code by hand . Technical communities like Hacker News, Reddit or Lobsters regularly have heated debates in the comments, where anti-AI folks call their opponents “ignorant” or worse.
So of course I don't expect everyone to agree with me here.
My personal take on that is, shortly: use AI for what it's good at as much as you can, but not more.
We need to introduce some vocabulary as a basis for discussion. To use an LLM or not to use an LLM is not black-and-white, there are multiple ways to classify the levels of LLM involvement; but I find it most useful to categorize it roughly like this:
vibezero : No LLM involvement at all. We just pretend it doesn't exist;
vibereview : All code is written manually, but LLM is used to review the code and point out issues (and the human, again, fixes the issues manually);
vibetyping : Most or all the code is written by an LLM, and the human reviews all of it, fully understands it, and owns the design and implementation;
vibejunior : Most or all the code is written by an LLM, the human understands and owns the design, but does not read most of the code;
vibefull : Everything is written by an LLM, the human only checks that it apparently works the way it's intended to work, and has no idea how it's implemented. Doesn't even have to be a technical person.
We of course shouldn't try to choose one single level for the whole project - depending on which part of the project you're implementing, we should select the most suitable level. For example I tend to go with slightly more vibe on tests for the production code, rather than production code itself.
But with LLMs as of late 2026, for regular churning out of backend or frontend code, I almost never see the point in using anything less than vibetyping , i.e. typing the actual code manually. There are exceptions to that rule, of course: some small surgical changes and highly specialized code can deserve to be typed manually. Educational purposes are also a totally valid case. Surely there are more exceptions too, but they remain exceptions. A year ago I was still typing some code; now I almost don't. An LLM is so much faster, and the practical outcomes of vibezero or vibereview are no better than those of vibetyping , so what's the point. Churning out code is what LLMs are really good at, and not using them is just counterproductive.
But LLMs often don't have good taste, and that's the part which we should be very aware of. That's why we often have to stay in vibetyping , and only go to vibejunior or vibefull when we have good reasons to do so.
Problems with vibejunior or vibefull
LLMs have little strategic thinking on their own (without you helping them), and even if you give them enough context, they don't necessarily take advantage of it. They often come up with the wrong abstractions. And the wrong abstractions are probably the most dangerous kind of slop, since they undermine all the effort built on top of them. That's the main issue with vibefull . I only go with vibefull if the cost of tech debt is nearly zero - for some throwaway or otherwise low-priority code.
And even pure vibejunior is often too much: in my experience as of 2026, LLMs love to be very diligent about working around some corner cases, and they often fail to step back and see which of these corner cases are totally false, which are not worth the complexity, and which should be fixed by addressing some separate root cause. So if you don't read the code at all, it'll likely overengineer parts which don't need it at all, and not give enough attention to more important parts.
So in the end, proper architecture on many levels is still on us humans, and if you let an LLM design your code without oversight (for the actual production systems which are intended to keep evolving and survive for many years), it will likely accumulate too much tech debt for you too fast.
First, I decide the vibe level. With everything that I said above, my approach is like this:
Default to vibetyping , and then see if there are reasons to go with more vibe. As mentioned, I almost never go with less vibe than vibetyping .
If it's actual important production code, I often stay on vibetyping or maybe slightly above it.
If it's tests for production code, I often go somewhat closer to vibejunior (and I like to verify manually that if I break some important part of the prod code, the vibecoded tests do break too).
If it's some minor low-priority dev-only tool, it's vibejunior to vibefull
If it's some one-off throwaway thing that I need to run once or so, it's often vibefull
Then, for vibetyping or vibejunior or anything in between (which is the most frequent case):
I think of the design: how would I implement the feature.
Having a good idea of the design, I do not explain it to LLM. Instead, I explain what needs to be done, and ask it to come up with the design on its own, and share it with me.
Then I compare its design to mine, think of pros and cons of each, and just chat about it with LLM. It might have considered something that I haven't, or vice versa. So we just chat and over time agree on the actual design.
Once we're both happy with the design, I ask it to implement it. If possible, I also like to teach it how to run the feature and try it out with real data or whatever the feature is about - this way the LLM can do part of the testing for me as well.
Once the code is written, I review it. The attention of my review depends on the vibe level I decided (see the definitions of vibetyping and vibejunior above), and it also depends on which part I am reviewing: I do review the important parts carefully, but I might just glance over plumbing and other boring parts. Obviously I bring up the issues with the LLM, and it either fixes the code, or, in some cases, convinces me that there are good reasons for its implementation.
Run the app and test the feature manually.
Once I'm happy with the code and the behavior, I'm writing a commit message describing the change (I tend to write it myself, see reasons below)
Having the change committed with the proper message, I start a fresh chat with LLM, preferably a few of them with different models, and ask them to review the commit, usually with no extra context. The idea is that the commit message should give them all the context they need, so if the reviewer (LLM or not) needs to know something, better put it in the commit message instead of explaining that separately.
Check what the reviewer LLMs found, and if it looks legit to me, copy it to the implementation LLM chat, and if we agree it's legit, ask it to fix it.
Some final round of testing: maybe test it manually again if there were changes during the review, maybe break some important pieces and verify that the vibecoded tests break as well, etc.
Submit for the actual human review.
From my experience, with this process, vibetyping gives better results in much less time, comparing to vibezero . So yes: quality goes up, cost goes down. A complete win-win, in my opinion.
And, it's just as good as vibereview but, again, in much less time. That's why I almost never go with less vibe than vibetyping . Just doesn't make sense.
LLMs for natural language text
So as you figured, I really don't mind LLMs writing the code for me, but, perhaps ironically, I do not like most of the prose they generate: code comments, commit messages, ticket descriptions, etc. Even this article was written 100% manually; I only used an LLM for some limited proofreading (so you can say this article was written using vibereview ).
The reason I don't like it is that, for example for code comments and commit messages it tends to write long and useless laundry lists of some implementation details, and completely skip the important parts like the reason for the change, rationale of some design decisions, alternatives considered, etc - everything that the code doesn't show and that the reviewer wants to know. So long story short, I tend to write at least the commit messages myself. I do accept many of its code comments, though still often have to edit or rewrite them manually.
It's a small part of the overall work so I do

[truncated]
