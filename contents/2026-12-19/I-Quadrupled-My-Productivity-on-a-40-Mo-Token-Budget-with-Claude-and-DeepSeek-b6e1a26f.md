---
source: "https://www.davidsobsessions.com/p/4x-productivity-40-dollars-of-tokens/"
hn_url: "https://news.ycombinator.com/item?id=50968953"
title: "I Quadrupled My Productivity on a $40/Mo Token Budget with Claude and DeepSeek"
article_title: "I Quadrupled my Productivity on a $40/mo Token Budget with Claude and Deepseek"
image: ""
author: "newswangerd"
captured_at: "2026-12-19T19:32:56Z"
capture_tool: "hn-digest"
hn_id: 50968953
score: 1
comments: 0
posted_at: "2026-12-19T19:22:11Z"
tags:
  - hacker-news
---

# I Quadrupled My Productivity on a $40/Mo Token Budget with Claude and DeepSeek

- HN: [50968953](https://news.ycombinator.com/item?id=50968953)
- Source: [www.davidsobsessions.com](https://www.davidsobsessions.com/p/4x-productivity-40-dollars-of-tokens/)
- Score: 1
- Comments: 0
- Posted: 2026-12-19T19:22:11Z

## Translation

Title: I Quadrupled My Productivity on a $40/Mo Token Budget with Claude and DeepSeek
Article title: I Quadrupled my Productivity on a $40/mo Token Budget with Claude and Deepseek
Description: My initial foray into agentic engineering

Article text:
I like making things and this is where I talk about them. Digital Carrot is the best thing I’ve made so far!
How do I do this on a $40/mo Budget?
I Quadrupled my Productivity on a $40/mo Token Budget with Claude and Deepseek
My initial foray into agentic engineering
Saturday, December 19, 2026
7 minutes read
Table of contents 4x Productivity
How do I do this on a $40/mo Budget?
I’ve been holding out on agentic engineering until the dam finally broke last month when I realized that nobody would hire me if I don’t learn how to get good at it. I’ve held off on it for a number of reasons:
It’s expensive. I kept hearing about companies spending thousands per month per employee. I don’t have that kind of money.
It decreases code quality and increases bugs.
It doesn’t lead to a meaningful increase in productivity.
None of this has turned out to be true based on my experience from the last few weeks. All of it can be true if you approach AI without a strategy, but it doesn’t have to be true.
As the title suggests, over the past 2 weeks I’ve managed to 4x my productivity on a small budget while maintaining a codebase that is well designed, well tested and still something I maintain a deep understanding of. This article is about how I did it.
Before we go any further, I need to substantiate some of my claims.
This figure was largely vibes based at first. I looked at everything I accomplished over the last two weeks and thought “that probably would have taken me 2 months to hand write”.
Now, coding productivity is famously impossible to quantify. While there is some merit to a vibes based approach to estimating how much effort a given set of work will take, I wanted to try and quantify it to see if my gut check was right.
I’m going to look at two metrics from scc , which is a nice little utility to measure code. I had DeepSeek write me a script that goes through my git history in 2 week increments and quantifies how much code was added/removed as well as SCC’s total complexity estimate for the project. This complexity measure looks through the code’s AST to estimate how much logic it contains and should be a decent proxy for how much functionality was added over time.
I’m excluding the following from these graphs:
Tests (I have the AI write an order of magnitude more than I normally would)
Generated code (mostly from protobuf)
Both of these graphs show 2 week intervals for the past 2 years. There are a few things to point out
There’s a huge spike in lines of code in July 2025. This was because I reorganized my repositories in a way that messed up the directories that SCC looks at.
There are a number of big dips and spikes in September 2026 that were the result of a bunch of systems that I commented out while I was refactoring.
The huge rise in complexity in the last two weeks is a little bit misleading. I’m rewriting the UI and I’ve left a lot of the old screens in place to use as a reference,
The best comparison is to look at the period from July to December of 2025. That’s when I was deepest in development, and you can see a steady increase in the project’s complexity.
If you exclude the anomalies I mentioned, the most I’ve ever added to the project in a 2 week period is about 4000 lines of code, compared to the 20,000 over the last two weeks.
Lines of code aren’t the only thing to look at though. AI has expanded what I can accomplish in ways that are hard to quantify. Take a look at the updated visuals for the app:
I’ve always struggled with design. The old designs for the apps took me weeks to scrape together and they were just alright. More importantly, the old UX was confusing to a lot of users, and led to 60% of new users abandoning the app after the first time they opened it. I don’t have numbers on how the new UX will perform since it hasn’t been released yet, but early in person testing is looking positive. The new designs were made with the help of Claude design.
Unfortunately I don’t have any hard data here yet, other than the code my agents have written passes my bar for excellence. My testing has so far gone well, but we’ll find out for sure in a few weeks when Digital Carrot 2.0 hits production.
How do I do this on a $40/mo Budget?
My workflow basically looks like this:
I create a ticket.md file that lays out the work I want to do. This includes: Acceptance criteria.
A high level description of the problem.
An optional set of screenshots that I’ve exported from Claude Design.
I use a /ticket-plan skill to have an agent develop a comprehensive plan.md document that lays out the exact steps the agent will take to enforce my will. The agent and I go back and forth until I’m happy with the plan.
I use a /ticket-tdd to develop red/green TDD tests.
Once tests are written to my liking I use /ticket-implement to have another agent implement the plan.
Once work is done I use my /ticket-review skill to have another agent review the work of the first agent.
Once my clankers are happy with the implementation, I’ll go through and review the work and provide feedback as needed.
flowchart TD
A([Ticket idea]) --> B["Write ticket.md"]
B --> C["Agent drafts plan.md"]
C --> D{"Happy with the plan?"}
D -- "No — revise" --> C
D -- "Yes" --> E["Write red/green TDD tests"]
E --> F{"Tests to your liking?"}
F -- "No — revise" --> E
F -- "Yes" --> G["Agent implements the plan"]
G --> H["Another agent reviews the work"]
H --> I{"Clankers happy?"}
I -- "No — feedback" --> G
I -- "Yes" --> J["Human review of the implementation"]
J --> K{"Approve?"}
K -- "Changes needed" --> G
K -- "Yes" --> L([Ship it])
classDef human fill:#e8f4ff,stroke:#2f6fb3,color:#1a3550
classDef claude fill:#f3e8ff,stroke:#8b5cf6,color:#3b1d6e
classDef deepseek fill:#e6f7ef,stroke:#16a34a,color:#0f4a2a
classDef reviewer fill:#fff4e5,stroke:#d97706,color:#5c3b00
class B,D,F,J,K human
class C claude
class E,G deepseek
class H reviewer The main feature of this workflow is that work is divided between Claude and Deepseek .
Claude Opus is very good, but very expensive. Deepseek is very good at following directions while also being about 20x to 50x cheaper than Claude. I find that I can get my cake and eat it to by breaking up work like this:
Creates designs via Claude Design
Serves as a sounding board for me to bounce ideas off of
I’ll also have DeepSeek handle the planning for smaller tickets that are lower stakes if I’m running low on Claude tokens.
On a normal day with this dynamic duo I can get pretty much all of the planning I need to do with the two 5 hour sessions that I get with my $20 Claude subscription. The rest of the implementation costs about $1.0 in token spent on DeepSeek 4.1 flash. In total this comes out to $20/mo for my Claude subscription and $20 in tokes for DeepSeek.
The session limits I get from Claude usually give me enough time left over to fully review all the code that was produced. My Claude token allotment fits almost perfectly into my 8 hour work day. I’ve had a few days where I hit my limit a little early and end up finishing the day working on something else, but so far this has been remarkably consistent.
I’m planning a follow up to this post once I have more time with this workflow. Two weeks is not a long time, but I feel comfortable writing about it now because the quality of the code I’m producing is on par with the code I would have handwritten.
I first tried vibe coding back in 2025 and it was a total disaster. The AI introduced crippling bugs, wrote tests I couldn’t maintain, tried to change my license, cheated on test coverage and so much more. This time around feels much different. Agents are better. Harnesses are better. The tools are in place to get real work done. I don’t know if it will be possible for me to go back to how I used to do things.
Licensed under CC BY-NC-SA 4.0 Related content

## Original Extract

My initial foray into agentic engineering

I like making things and this is where I talk about them. Digital Carrot is the best thing I’ve made so far!
How do I do this on a $40/mo Budget?
I Quadrupled my Productivity on a $40/mo Token Budget with Claude and Deepseek
My initial foray into agentic engineering
Saturday, December 19, 2026
7 minutes read
Table of contents 4x Productivity
How do I do this on a $40/mo Budget?
I’ve been holding out on agentic engineering until the dam finally broke last month when I realized that nobody would hire me if I don’t learn how to get good at it. I’ve held off on it for a number of reasons:
It’s expensive. I kept hearing about companies spending thousands per month per employee. I don’t have that kind of money.
It decreases code quality and increases bugs.
It doesn’t lead to a meaningful increase in productivity.
None of this has turned out to be true based on my experience from the last few weeks. All of it can be true if you approach AI without a strategy, but it doesn’t have to be true.
As the title suggests, over the past 2 weeks I’ve managed to 4x my productivity on a small budget while maintaining a codebase that is well designed, well tested and still something I maintain a deep understanding of. This article is about how I did it.
Before we go any further, I need to substantiate some of my claims.
This figure was largely vibes based at first. I looked at everything I accomplished over the last two weeks and thought “that probably would have taken me 2 months to hand write”.
Now, coding productivity is famously impossible to quantify. While there is some merit to a vibes based approach to estimating how much effort a given set of work will take, I wanted to try and quantify it to see if my gut check was right.
I’m going to look at two metrics from scc , which is a nice little utility to measure code. I had DeepSeek write me a script that goes through my git history in 2 week increments and quantifies how much code was added/removed as well as SCC’s total complexity estimate for the project. This complexity measure looks through the code’s AST to estimate how much logic it contains and should be a decent proxy for how much functionality was added over time.
I’m excluding the following from these graphs:
Tests (I have the AI write an order of magnitude more than I normally would)
Generated code (mostly from protobuf)
Both of these graphs show 2 week intervals for the past 2 years. There are a few things to point out
There’s a huge spike in lines of code in July 2025. This was because I reorganized my repositories in a way that messed up the directories that SCC looks at.
There are a number of big dips and spikes in September 2026 that were the result of a bunch of systems that I commented out while I was refactoring.
The huge rise in complexity in the last two weeks is a little bit misleading. I’m rewriting the UI and I’ve left a lot of the old screens in place to use as a reference,
The best comparison is to look at the period from July to December of 2025. That’s when I was deepest in development, and you can see a steady increase in the project’s complexity.
If you exclude the anomalies I mentioned, the most I’ve ever added to the project in a 2 week period is about 4000 lines of code, compared to the 20,000 over the last two weeks.
Lines of code aren’t the only thing to look at though. AI has expanded what I can accomplish in ways that are hard to quantify. Take a look at the updated visuals for the app:
I’ve always struggled with design. The old designs for the apps took me weeks to scrape together and they were just alright. More importantly, the old UX was confusing to a lot of users, and led to 60% of new users abandoning the app after the first time they opened it. I don’t have numbers on how the new UX will perform since it hasn’t been released yet, but early in person testing is looking positive. The new designs were made with the help of Claude design.
Unfortunately I don’t have any hard data here yet, other than the code my agents have written passes my bar for excellence. My testing has so far gone well, but we’ll find out for sure in a few weeks when Digital Carrot 2.0 hits production.
How do I do this on a $40/mo Budget?
My workflow basically looks like this:
I create a ticket.md file that lays out the work I want to do. This includes: Acceptance criteria.
A high level description of the problem.
An optional set of screenshots that I’ve exported from Claude Design.
I use a /ticket-plan skill to have an agent develop a comprehensive plan.md document that lays out the exact steps the agent will take to enforce my will. The agent and I go back and forth until I’m happy with the plan.
I use a /ticket-tdd to develop red/green TDD tests.
Once tests are written to my liking I use /ticket-implement to have another agent implement the plan.
Once work is done I use my /ticket-review skill to have another agent review the work of the first agent.
Once my clankers are happy with the implementation, I’ll go through and review the work and provide feedback as needed.
flowchart TD
A([Ticket idea]) --> B["Write ticket.md"]
B --> C["Agent drafts plan.md"]
C --> D{"Happy with the plan?"}
D -- "No — revise" --> C
D -- "Yes" --> E["Write red/green TDD tests"]
E --> F{"Tests to your liking?"}
F -- "No — revise" --> E
F -- "Yes" --> G["Agent implements the plan"]
G --> H["Another agent reviews the work"]
H --> I{"Clankers happy?"}
I -- "No — feedback" --> G
I -- "Yes" --> J["Human review of the implementation"]
J --> K{"Approve?"}
K -- "Changes needed" --> G
K -- "Yes" --> L([Ship it])
classDef human fill:#e8f4ff,stroke:#2f6fb3,color:#1a3550
classDef claude fill:#f3e8ff,stroke:#8b5cf6,color:#3b1d6e
classDef deepseek fill:#e6f7ef,stroke:#16a34a,color:#0f4a2a
classDef reviewer fill:#fff4e5,stroke:#d97706,color:#5c3b00
class B,D,F,J,K human
class C claude
class E,G deepseek
class H reviewer The main feature of this workflow is that work is divided between Claude and Deepseek .
Claude Opus is very good, but very expensive. Deepseek is very good at following directions while also being about 20x to 50x cheaper than Claude. I find that I can get my cake and eat it to by breaking up work like this:
Creates designs via Claude Design
Serves as a sounding board for me to bounce ideas off of
I’ll also have DeepSeek handle the planning for smaller tickets that are lower stakes if I’m running low on Claude tokens.
On a normal day with this dynamic duo I can get pretty much all of the planning I need to do with the two 5 hour sessions that I get with my $20 Claude subscription. The rest of the implementation costs about $1.0 in token spent on DeepSeek 4.1 flash. In total this comes out to $20/mo for my Claude subscription and $20 in tokes for DeepSeek.
The session limits I get from Claude usually give me enough time left over to fully review all the code that was produced. My Claude token allotment fits almost perfectly into my 8 hour work day. I’ve had a few days where I hit my limit a little early and end up finishing the day working on something else, but so far this has been remarkably consistent.
I’m planning a follow up to this post once I have more time with this workflow. Two weeks is not a long time, but I feel comfortable writing about it now because the quality of the code I’m producing is on par with the code I would have handwritten.
I first tried vibe coding back in 2025 and it was a total disaster. The AI introduced crippling bugs, wrote tests I couldn’t maintain, tried to change my license, cheated on test coverage and so much more. This time around feels much different. Agents are better. Harnesses are better. The tools are in place to get real work done. I don’t know if it will be possible for me to go back to how I used to do things.
Licensed under CC BY-NC-SA 4.0 Related content
