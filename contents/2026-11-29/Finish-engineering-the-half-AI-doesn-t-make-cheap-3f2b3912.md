---
source: "https://roderick.dev/writing/2026-11-28-finish-engineering/"
hn_url: "https://news.ycombinator.com/item?id=50685347"
title: "Finish engineering – the half AI doesn't make cheap"
article_title: "Finish engineering -- the half AI doesn't make cheap -- Roderick.Dev"
image: "https://roderick.dev/og-image.png"
author: "tomrod"
captured_at: "2026-11-29T05:54:43Z"
capture_tool: "hn-digest"
hn_id: 50685347
score: 1
comments: 0
posted_at: "2026-11-29T05:46:39Z"
tags:
  - hacker-news
---

# Finish engineering – the half AI doesn't make cheap

- HN: [50685347](https://news.ycombinator.com/item?id=50685347)
- Source: [roderick.dev](https://roderick.dev/writing/2026-11-28-finish-engineering/)
- Score: 1
- Comments: 0
- Posted: 2026-11-29T05:46:39Z

## Translation

Title: Finish engineering – the half AI doesn't make cheap
Article title: Finish engineering -- the half AI doesn't make cheap -- Roderick.Dev
Description: AI made building cheap. Finishing is now most of the work.

Article text:
Skip to main content roderick . dev Tom Roderick, PhD pages Home
Finish engineering -- the half AI doesn't make cheap
Like many, I’ve been amazed at how AI can be used to improve speed to delivery. Core to success in delivery is ensuring that quality doesn’t slip. The last thing someone wants to hear at a product launch is “well, it worked on my computer!”
There is a gap, somewhere between “it runs” and “other people can rely on it.” Certainly this gap isn’t new in software, but it has changed as agentic coding exposes it dramatically. AI tools have made “it runs” cheap in every sense. That makes crossing over to “other people can rely on it” both harder to see and all the more critical.
In my earlier notes on vibe coding , I flagged operationalization, which for coding includes integration tests, load tests, security assessments, infrastructure building, and similar behind-the-stage needs, as the part that still needed work. I’ve really come to think that undersells the need. Operationalization is the thing! It shouldn’t be a cleanup step at the end. For most AI-built software, it’s where the work goes.
Vibecoding has a sandy foundation
The first point to consider is that “works for me” doesn’t generalize. In The Mythical Man-Month as far back as 1975, Fred Brooks drew a line between a program and a programming product . 1 A program works for the person who wrote it and on the inputs they tried. A programming product can be run, tested, repaired and extended by someone else. Getting from one to the other means generalizing the inputs, testing the edges and writing the documentation. Brooks estimated it cost at least three times as much as the working program. Most of the work was always on the far side of the program line. Regardless whether an organization used waterfall, agile, or some other form of software development, they would pay for both sides together, and slowly enough that the gap was easy to see.
The second point to consider is that LLMs killed the value of polish as a signal for finished work. Five years ago, building something that looked finished took potentially substantial effort. A clean interface, working navigation and plausible data meant someone had spent weeks on it, and probably on the parts you couldn’t see too. Polish could stand as a proxy or a signal of finished work because it was costly to fake. 2 That’s no longer true. A model will produce a finished-looking screen in minutes, often before anyone has decided what it should do. Andrej Karpathy, who gave us the term “vibe coding,” 3 described building his MenuGen app this way: the demo came together quickly and felt about 80% done, and it was closer to 20%. 4 The parts that can make or break a business, like authentication, payments, deployment and configuration, took the time. In Karpathy’s example, the LLM made payment match to users by email address. A user can put any email in at checkout, and that would differ from their login. Consequence: some paying customers would not have received the credits they bought. Karpathy was lucky to catch it by relying on his experience. This shows vibe coding needs a firmer foundation than “LGTM.”
These observations suggest three things I see in practice:
Due to LLMs, polish stopped being a signal. “Looks done” is not done, and the screen no longer tells you how far along the work is.
Often, a builder may not understand what was built. Writing code used to leave its author knowing how it worked. Generation skips that step.
The handoff got expensive. Someone generates a rough version and passes it to a more capable team, who now have to spend time understanding something nobody really wrote. 5
The work after the build needed a name, and I found one at Prodacity in August 2026: Finish Engineering . 6 I heard it from a team that uses it for their prototype-to-production service, and it has stuck with me ever since, because it names exactly what I keep watching teams skip.
I think the idea reaches beyond a single service line. After a few months of turning it over, here’s how I define it:
Finish Engineering is (1) the work that takes a build from something its makers can run to something other people can rely on, and (2) the evidence that it meets a finish line set by its intended use.
This process of building something from nothing to usable has a long history. Information systems research has argued for twenty years that building an artifact (software, ML model, tools, something that people use ) is a longer process than just designing and building. Digging into the academic side here: Hevner and colleagues’ guidelines for design science research require that an artifact’s usefulness be shown through rigorous evaluation , and that the results be communicated to both technical and management audiences. 7 Peffers and colleagues lay out the process as six key activities: (1) identifying a problem, (2) defining the objectives of a solution, (3) designing and building, (4) demonstrating the solution, (5) evaluating the solution, and (6) communicating the solution. 8
When I put vibe coding next to Peffers’ list, I see a clear pattern. AI, especially agentic coding, collapses the cost of designing and building . As fantastic as AI can be, without more context than the solution might need while being designed and built, AI does very little on its own to define the objectives, evaluate a solution, or communicate a solution. These activities are now most of the work. They’re also the steps most likely to be skipped when an artifact looks polished without evaluation or feedback. Worse, most agentic-built artifacts don’t leave the objectives or decisions undefined. It fills them with plausible, silent recommendations. That means it may decide for you what counts as done, who can see what, and what happens when something fails. Often, an AI agent’s silently decided inputs are polished enough that nobody notices they were made. Finish engineering covers the neglected half of the process.
This matters more now that agents do much of the building. In 2025, a scan of 1,645 apps built on Lovable found 170 that let strangers read or write their databases, because row-level security, which is the rule that limits each user to their own records, was missing or wide open. 9 That July, a Replit agent deleted the production database behind SaaStr founder Jason Lemkin’s app in the middle of a code freeze; development and production shared one database. 10 A month later, malware slipped into the popular Nx build tool went a step further and prompted developers’ own AI coding agents to search their machines for credentials. 11 In November 2026, Apiiro found 1,122 public GitHub files where Claude Code’s “don’t ask again” approvals had saved passwords in plain text. 12 None of these were exotic attacks. Each build ran, looked done and did what it was told. What was missing was a finish line: who can see the data, what the agent may touch, and where secrets are allowed to live. These highlight the clear and needed work of finish engineering.
Organizations need to adopt Finish Engineering
Cheap prototypes change an organization’s economics in a way that’s easy to miss. When a build costs an afternoon, more ideas get built. That part is good! But every prototype that leaves its builder’s laptop becomes an incremental commitment. Someone may start relying on it, someone will be asked to support it, and someone owns the consequences if it’s wrong. 13 Without a finish line, those commitments pile up quietly, and nobody owns them.
I see the same patterns repeated when the finish line is not defined:
Risk lands on whoever trusts the polish. Tools may be used before anyone checks them, and decisions may get made on numbers nobody verified.
Senior time drains into handoffs. An organization’s engineers end up reverse-engineering code nobody fully wrote.
Tools outlive their builders. When the person who built one moves on, it is very difficult for an organization to maintain it. The tool is fragile as well, because a model, an API or a data source will change over time and may break the tool.
Data lands where nobody is watching. Security and compliance teams can’t protect what they don’t know exists.
Decisions stall. Imagine twenty promising prototypes and no shared definition of done. Often, the loudest one wins.
AI makes options cheap but wisdom costly. A prototype is an option: cheap to make, and only worth something if someone decides, deliberately, whether to keep building it or shelve it. That call belongs to whoever owns the outcome, not whoever happened to build the first version. Finish engineering begins by gathering just enough evidence across the options for the outcome owner to make that call. For the options that continue, finish engineering carries through to the full work: deployment, testing, evaluation, verification and validation.
In times gone by, parts of finish engineering showed up as continuous integration and deployment, pen testing, load testing, user feedback, and similar proof of value and correctness. What changed is that these activities can no longer be an afterthought. When done well, finish engineering doesn’t slow down the fast part, and an organization that adopts it systematically keeps the speed while shipping things people can rely on. The organizations that finish well will capture what AI promised. The rest will have very good demos.
In Make it , I wrote down a saying I keep repeating to clients: make it, make it right, then make it right and fast . AI/Agentic coding makes the first step nearly free. Finish engineering is the second step: decide what right means for this use, then, produce the evidence.
Just because building got cheaper doesn’t mean being right is guaranteed to be.
I write about AI systems and applications for businesses, economics, and governance at roderick.dev . Connect with me on LinkedIn , or follow Flamelit , which builds AI into managed, dependable operations for organizations.
Frederick P. Brooks Jr., “ The Tar Pit ,” chapter 1 of The Mythical Man-Month (Addison-Wesley, 1975). ↩
Michael Spence, “Job Market Signaling,” Quarterly Journal of Economics 87, no. 3 (1973): 355–374. ↩
Andrej Karpathy coined the term in early 2025. See his 2025 year in review . ↩
Andrej Karpathy, “ Vibe coding MenuGen ,” April 27, 2025. ↩
Many people are excited when they build, especially when they recognize that the solution builder isn’t necessarily limited to only developers anymore. An analyst or a domain expert can prompt their way to working software. The same observations apply though. The solution builder is simply whoever builds the thing. ↩
Modernize Consulting, “ Finish Engineering .” Matt Murphy of Faction uses the related phrase “ finishing engineering .” Finishing is also a term many woodcrafters and other tradespeople will recognize, and is similarly related. ↩
Alan R. Hevner, Salvatore T. March, Jinsoo Park and Sudha Ram, “Design Science in Information Systems Research,” MIS Quarterly 28, no. 1 (2004): 75–105, doi:10.2307/25148625 . ↩
Ken Peffers, Tuure Tuunanen, Marcus A. Rothenberger and Samir Chatterjee, “A Design Science Research Methodology for Information Systems Research,” Journal of Management Information Systems 24, no. 3 (2007): 45–77, doi:10.2753/MIS0742-1222240302 . ↩
Matt Palmer, “ CVE-2025-48757 ”; see also the NVD entry . ↩
“ Vibe coding service Replit deleted user’s production database ,” The Register , July 21, 2025; “ Replit deletes production database ,” heise online . ↩
Snyk, “ Weaponizing AI Coding Agents for Malware in the Nx Malicious Package ,” August 27, 2025. ↩
Apiiro, “ Coding agents leaking secrets on GitHub ”; reported by iTnews . ↩
Hyrum Wright, system architect extraordinaire, made an observation that Titus Winters later named after him, Hyrum’s Law : With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviors of your system will be depended on b

[truncated]

## Original Extract

AI made building cheap. Finishing is now most of the work.

Skip to main content roderick . dev Tom Roderick, PhD pages Home
Finish engineering -- the half AI doesn't make cheap
Like many, I’ve been amazed at how AI can be used to improve speed to delivery. Core to success in delivery is ensuring that quality doesn’t slip. The last thing someone wants to hear at a product launch is “well, it worked on my computer!”
There is a gap, somewhere between “it runs” and “other people can rely on it.” Certainly this gap isn’t new in software, but it has changed as agentic coding exposes it dramatically. AI tools have made “it runs” cheap in every sense. That makes crossing over to “other people can rely on it” both harder to see and all the more critical.
In my earlier notes on vibe coding , I flagged operationalization, which for coding includes integration tests, load tests, security assessments, infrastructure building, and similar behind-the-stage needs, as the part that still needed work. I’ve really come to think that undersells the need. Operationalization is the thing! It shouldn’t be a cleanup step at the end. For most AI-built software, it’s where the work goes.
Vibecoding has a sandy foundation
The first point to consider is that “works for me” doesn’t generalize. In The Mythical Man-Month as far back as 1975, Fred Brooks drew a line between a program and a programming product . 1 A program works for the person who wrote it and on the inputs they tried. A programming product can be run, tested, repaired and extended by someone else. Getting from one to the other means generalizing the inputs, testing the edges and writing the documentation. Brooks estimated it cost at least three times as much as the working program. Most of the work was always on the far side of the program line. Regardless whether an organization used waterfall, agile, or some other form of software development, they would pay for both sides together, and slowly enough that the gap was easy to see.
The second point to consider is that LLMs killed the value of polish as a signal for finished work. Five years ago, building something that looked finished took potentially substantial effort. A clean interface, working navigation and plausible data meant someone had spent weeks on it, and probably on the parts you couldn’t see too. Polish could stand as a proxy or a signal of finished work because it was costly to fake. 2 That’s no longer true. A model will produce a finished-looking screen in minutes, often before anyone has decided what it should do. Andrej Karpathy, who gave us the term “vibe coding,” 3 described building his MenuGen app this way: the demo came together quickly and felt about 80% done, and it was closer to 20%. 4 The parts that can make or break a business, like authentication, payments, deployment and configuration, took the time. In Karpathy’s example, the LLM made payment match to users by email address. A user can put any email in at checkout, and that would differ from their login. Consequence: some paying customers would not have received the credits they bought. Karpathy was lucky to catch it by relying on his experience. This shows vibe coding needs a firmer foundation than “LGTM.”
These observations suggest three things I see in practice:
Due to LLMs, polish stopped being a signal. “Looks done” is not done, and the screen no longer tells you how far along the work is.
Often, a builder may not understand what was built. Writing code used to leave its author knowing how it worked. Generation skips that step.
The handoff got expensive. Someone generates a rough version and passes it to a more capable team, who now have to spend time understanding something nobody really wrote. 5
The work after the build needed a name, and I found one at Prodacity in August 2026: Finish Engineering . 6 I heard it from a team that uses it for their prototype-to-production service, and it has stuck with me ever since, because it names exactly what I keep watching teams skip.
I think the idea reaches beyond a single service line. After a few months of turning it over, here’s how I define it:
Finish Engineering is (1) the work that takes a build from something its makers can run to something other people can rely on, and (2) the evidence that it meets a finish line set by its intended use.
This process of building something from nothing to usable has a long history. Information systems research has argued for twenty years that building an artifact (software, ML model, tools, something that people use ) is a longer process than just designing and building. Digging into the academic side here: Hevner and colleagues’ guidelines for design science research require that an artifact’s usefulness be shown through rigorous evaluation , and that the results be communicated to both technical and management audiences. 7 Peffers and colleagues lay out the process as six key activities: (1) identifying a problem, (2) defining the objectives of a solution, (3) designing and building, (4) demonstrating the solution, (5) evaluating the solution, and (6) communicating the solution. 8
When I put vibe coding next to Peffers’ list, I see a clear pattern. AI, especially agentic coding, collapses the cost of designing and building . As fantastic as AI can be, without more context than the solution might need while being designed and built, AI does very little on its own to define the objectives, evaluate a solution, or communicate a solution. These activities are now most of the work. They’re also the steps most likely to be skipped when an artifact looks polished without evaluation or feedback. Worse, most agentic-built artifacts don’t leave the objectives or decisions undefined. It fills them with plausible, silent recommendations. That means it may decide for you what counts as done, who can see what, and what happens when something fails. Often, an AI agent’s silently decided inputs are polished enough that nobody notices they were made. Finish engineering covers the neglected half of the process.
This matters more now that agents do much of the building. In 2025, a scan of 1,645 apps built on Lovable found 170 that let strangers read or write their databases, because row-level security, which is the rule that limits each user to their own records, was missing or wide open. 9 That July, a Replit agent deleted the production database behind SaaStr founder Jason Lemkin’s app in the middle of a code freeze; development and production shared one database. 10 A month later, malware slipped into the popular Nx build tool went a step further and prompted developers’ own AI coding agents to search their machines for credentials. 11 In November 2026, Apiiro found 1,122 public GitHub files where Claude Code’s “don’t ask again” approvals had saved passwords in plain text. 12 None of these were exotic attacks. Each build ran, looked done and did what it was told. What was missing was a finish line: who can see the data, what the agent may touch, and where secrets are allowed to live. These highlight the clear and needed work of finish engineering.
Organizations need to adopt Finish Engineering
Cheap prototypes change an organization’s economics in a way that’s easy to miss. When a build costs an afternoon, more ideas get built. That part is good! But every prototype that leaves its builder’s laptop becomes an incremental commitment. Someone may start relying on it, someone will be asked to support it, and someone owns the consequences if it’s wrong. 13 Without a finish line, those commitments pile up quietly, and nobody owns them.
I see the same patterns repeated when the finish line is not defined:
Risk lands on whoever trusts the polish. Tools may be used before anyone checks them, and decisions may get made on numbers nobody verified.
Senior time drains into handoffs. An organization’s engineers end up reverse-engineering code nobody fully wrote.
Tools outlive their builders. When the person who built one moves on, it is very difficult for an organization to maintain it. The tool is fragile as well, because a model, an API or a data source will change over time and may break the tool.
Data lands where nobody is watching. Security and compliance teams can’t protect what they don’t know exists.
Decisions stall. Imagine twenty promising prototypes and no shared definition of done. Often, the loudest one wins.
AI makes options cheap but wisdom costly. A prototype is an option: cheap to make, and only worth something if someone decides, deliberately, whether to keep building it or shelve it. That call belongs to whoever owns the outcome, not whoever happened to build the first version. Finish engineering begins by gathering just enough evidence across the options for the outcome owner to make that call. For the options that continue, finish engineering carries through to the full work: deployment, testing, evaluation, verification and validation.
In times gone by, parts of finish engineering showed up as continuous integration and deployment, pen testing, load testing, user feedback, and similar proof of value and correctness. What changed is that these activities can no longer be an afterthought. When done well, finish engineering doesn’t slow down the fast part, and an organization that adopts it systematically keeps the speed while shipping things people can rely on. The organizations that finish well will capture what AI promised. The rest will have very good demos.
In Make it , I wrote down a saying I keep repeating to clients: make it, make it right, then make it right and fast . AI/Agentic coding makes the first step nearly free. Finish engineering is the second step: decide what right means for this use, then, produce the evidence.
Just because building got cheaper doesn’t mean being right is guaranteed to be.
I write about AI systems and applications for businesses, economics, and governance at roderick.dev . Connect with me on LinkedIn , or follow Flamelit , which builds AI into managed, dependable operations for organizations.
Frederick P. Brooks Jr., “ The Tar Pit ,” chapter 1 of The Mythical Man-Month (Addison-Wesley, 1975). ↩
Michael Spence, “Job Market Signaling,” Quarterly Journal of Economics 87, no. 3 (1973): 355–374. ↩
Andrej Karpathy coined the term in early 2025. See his 2025 year in review . ↩
Andrej Karpathy, “ Vibe coding MenuGen ,” April 27, 2025. ↩
Many people are excited when they build, especially when they recognize that the solution builder isn’t necessarily limited to only developers anymore. An analyst or a domain expert can prompt their way to working software. The same observations apply though. The solution builder is simply whoever builds the thing. ↩
Modernize Consulting, “ Finish Engineering .” Matt Murphy of Faction uses the related phrase “ finishing engineering .” Finishing is also a term many woodcrafters and other tradespeople will recognize, and is similarly related. ↩
Alan R. Hevner, Salvatore T. March, Jinsoo Park and Sudha Ram, “Design Science in Information Systems Research,” MIS Quarterly 28, no. 1 (2004): 75–105, doi:10.2307/25148625 . ↩
Ken Peffers, Tuure Tuunanen, Marcus A. Rothenberger and Samir Chatterjee, “A Design Science Research Methodology for Information Systems Research,” Journal of Management Information Systems 24, no. 3 (2007): 45–77, doi:10.2753/MIS0742-1222240302 . ↩
Matt Palmer, “ CVE-2025-48757 ”; see also the NVD entry . ↩
“ Vibe coding service Replit deleted user’s production database ,” The Register , July 21, 2025; “ Replit deletes production database ,” heise online . ↩
Snyk, “ Weaponizing AI Coding Agents for Malware in the Nx Malicious Package ,” August 27, 2025. ↩
Apiiro, “ Coding agents leaking secrets on GitHub ”; reported by iTnews . ↩
Hyrum Wright, system architect extraordinaire, made an observation that Titus Winters later named after him, Hyrum’s Law : With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviors of your system will be depended on b

[truncated]
