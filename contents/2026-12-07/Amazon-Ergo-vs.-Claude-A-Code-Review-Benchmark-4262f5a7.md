---
source: "https://kodus.io/en/amazon-ergo-vs-claude/"
hn_url: "https://news.ycombinator.com/item?id=50795511"
title: "Amazon Ergo vs. Claude: A Code Review Benchmark"
article_title: "Amazon Ergo vs Claude: A Code Review Benchmark"
image: "https://kodus.io/wp-content/uploads/2026/12/Kody-apresenta-Amazon-Ergo-versus-Claude-1.png"
author: "eddfreitas"
captured_at: "2026-12-07T14:45:07Z"
capture_tool: "hn-digest"
hn_id: 50795511
score: 2
comments: 0
posted_at: "2026-12-07T14:17:32Z"
tags:
  - hacker-news
---

# Amazon Ergo vs. Claude: A Code Review Benchmark

- HN: [50795511](https://news.ycombinator.com/item?id=50795511)
- Source: [kodus.io](https://kodus.io/en/amazon-ergo-vs-claude/)
- Score: 2
- Comments: 0
- Posted: 2026-12-07T14:17:32Z

## Translation

Title: Amazon Ergo vs. Claude: A Code Review Benchmark
Article title: Amazon Ergo vs Claude: A Code Review Benchmark
Description: We compared Amazon Ergo and Claude on 30 real PRs to understand which model offers the best balance between code review quality and cost.

Article text:
Amazon Ergo vs Claude: A Code Review Benchmark
Docs
Resources ▾
Research
New research
State of AI Code Review 2026
180k AI review suggestions, analyzed.
AI code review tools benchmark
AI review tools, compared on real PRs.
Code Review Bench
LLMs scored on real PR diffs.
Learn
Blog
Notes on AI review and eng quality.
Security
How we handle your code and keys.
Changelog
What shipped, release by release.
Evaluate
Customers
Teams running Kody every day.
Self-hosted AI code review
Run Kodus on your own infrastructure.
BYO LLM code review
Your model, your key, zero markup.
--
Login
Start Free Trial
Code Review
7 de December de 2026
Amazon Ergo vs Claude: A Code Review Benchmark
Amazon Ergo 1.0, Amazon’s open-weights model built for software engineering and agentic work, has one trait that made me curious: its price per token is much lower than Claude’s.
We added Ergo to Code Review Bench , the open LLM benchmark for code review that we maintain at Kodus, to see how it actually stacks up against Claude Opus 5.5 and Claude Sonnet 5.5.
We used the same 30 real pull requests from open-source projects that we’ve used to evaluate models like Kimi, DeepSeek and GPT.
In the first runs, Ergo found almost as many bugs as Opus, with higher precision. What we didn’t expect was that, despite cheaper tokens, each review would cost nearly three times as much.
The comparison got more interesting once we added nine specialist agents to the review. Ergo found 48% more bugs, the biggest recall gain among the 14 models we’ve tested so far.
In this article, I share the results of these tests, what we found when we dug into token usage, and the scenarios where I think Amazon Ergo makes sense for code review.
With a single agent, Amazon Ergo 1.0 found 75 bugs, versus 73 for Claude Opus 5.5 and 66 for Claude Sonnet 5.5.
Even though its input tokens are 75% cheaper than Opus’s, Ergo cost nearly three times as much per review.
Ergo processed seven times more input tokens and nine times more output tokens than Opus.
With specialist agents, Ergo went from 75 to 111 bugs found, a 48% increase.
In Heavy mode, Ergo found 22 more bugs than Opus at practically the same cost per bug, but with lower precision.
Claude Sonnet had the lowest cost and the highest precision of the three models in both review modes.
How we tested Amazon Ergo and Claude for code review
For this comparison, we used 30 real, already-merged pull requests from five open-source projects: Cal.com, Discourse, Grafana, Keycloak and Sentry.
The sample covers projects written in TypeScript, Ruby, Go, Java and Python, with a ground truth of 236 previously identified and validated bugs.
The goal of the benchmark is to understand how different LLMs behave when reviewing real code, with changes that went through actual pull requests.
Beyond comparing the models, we also wanted to see how each one responds to different review architectures. So we ran the tests in two Kodus configurations:
Balanced: a single general-purpose agent reviews the pull request.
Heavy: nine specialist agents analyze different aspects of the code in parallel with the general-purpose agent. Findings go through verification and deduplication before being posted.
To evaluate the results, we used Claude Opus 5.5 to check which posted comments matched bugs in the ground truth.
For Amazon Ergo 1.0, we used Amazon Bedrock with the Global inference profile . Costs reflect provider list prices and prompt-caching discounts.
Full details on how the PRs were selected, how evaluation works and how the metrics are calculated are in the Code Review Bench methodology .
Amazon Ergo vs Claude: results on real pull requests
We started with Balanced mode, where all three models used a single code review agent.
Amazon Ergo came very close to Claude Opus in bugs found, while Claude Sonnet stood out for precision and the lowest cost.
On bugs found, there isn’t much separating Ergo and Opus. It’s a two-bug gap in a set of 236, and the confidence intervals are very close.
But when we looked at which issues each model actually caught, something interesting showed up.
50 bugs were found by both models.
25 bugs were found only by Ergo.
23 bugs were found only by Opus.
Comparing Ergo and Sonnet, we saw a similar pattern: 48 bugs in common, 27 found only by Ergo and 18 found only by Sonnet.
That’s a detail that gets lost when you only look at a benchmark ranking. Two models can have practically the same recall and still catch different problems in the same code.
Ergo also had higher precision than Opus. Of the 91 comments it posted across the 30 pull requests, 75 matched ground-truth bugs, for a precision of 82.4%.
On that front, it came very close to Sonnet, which had the highest precision of the three at 83.5%.
Up to this point, looking only at review quality, Ergo looked like a very interesting alternative to Opus.
How did the models do on the most serious bugs?
One metric I like to watch in these tests is the severity of the issues found. Depending on the context, catching a single important regression can be worth far more to a team than finding several low-severity problems.
The biggest difference showed up in high-severity bugs. Ergo found 40 of the 84 confirmed issues, while Opus and Sonnet found 34 each.
On critical bugs, all three models caught two of the four in the ground truth.
It’s a result to keep an eye on with a larger sample, especially for teams that use AI code review as an extra layer of protection before merge.
We also saw some interesting differences across repositories.
On Grafana, written in Go, Ergo found 16 of the 25 confirmed bugs, versus 10 for Opus and 10 for Sonnet. On Discourse, written in Ruby, it found 16 of the 71 bugs, close to the 18 Opus found.
On Cal.com, written in TypeScript, 27 of the 28 comments Ergo posted matched ground-truth bugs.
Since each language is represented by a single project, we can’t conclude that Ergo is better at Go than Ruby, for example. The type of change and the repository’s architecture can also affect these results.
You can explore the data for each pull request in the Amazon Ergo vs Claude Opus and Amazon Ergo vs Claude Sonnet comparisons.
Cheaper tokens, more expensive reviews
When we started looking at review costs, Ergo’s results were very different from what we expected.
Amazon Ergo 1.0 has the lowest price per token of the three models. Its input tokens cost a quarter of what Opus charges, and its output tokens cost 85% less.
Looking only at these prices, you’d naturally expect an Ergo review to be much cheaper.
In practice, the opposite happened.
In Balanced mode, an Ergo review cost $2.116 on average, versus $0.715 for Opus and $0.542 for Sonnet.
Ergo wasn’t just the most expensive of the three. It was the most expensive of the 14 models we’ve tested in the benchmark , in both Balanced and Heavy modes.
To understand what happened, we looked at the volume of tokens processed during the reviews.
Ergo processed roughly seven times more input tokens and nine times more output tokens than Opus, even with a fairly similar number of model calls: 355 versus 334.
One trait that may explain part of this usage is that Ergo always reasons , with no option to lower the effort on simpler tasks.
This isn’t the first time we’ve seen this kind of behavior. When we compared Kimi and Claude , we also saw that a model with cheaper tokens can end up costing more to do the same job.
The more models we add to the benchmark, the less sense it makes to me to use price per million tokens as the main criterion for picking an LLM for code review.
What really matters is how much it costs to review a pull request and how good that review is.
What changed when we added nine specialist agents to Amazon Ergo?
If we had stopped testing at Balanced mode, my take on Ergo would have been a model with good bug-detection ability that’s hard to justify on cost.
That started to change when we ran the tests in Heavy mode.
In this configuration, in addition to the general-purpose agent, nine specialist agents analyze different aspects of the code in parallel.
Amazon Ergo went from 75 to 111 bugs found, a 48% increase.
That was the biggest recall gain among the 14 models tested in the benchmark : 15.2 percentage points, versus an average of 8.6 points across all models.
The two-bug gap between Ergo and Opus in Balanced mode grew to 22 bugs in Heavy mode.
We also saw better detection of high-severity issues. Ergo found 52 of the 84 bugs in that category, versus 40 for Opus and 36 for Sonnet.
In the Ergo vs Opus comparison in Heavy mode , 71 bugs were found by both models, 40 only by Ergo and 18 only by Opus.
Against Sonnet, there were 68 bugs in common, 43 found only by Ergo and 12 found only by Sonnet.
The confidence intervals still overlap, so it would be worth checking whether this lead holds on other samples. Even so, the gain we observed was much larger than for the other two models.
Finding more bugs changed the cost-performance math
In Balanced mode, Ergo cost nearly three times as much as Opus to find practically the same number of bugs.
In Heavy mode, that cost gap shrank to about 21%, while Ergo found almost 25% more bugs.
On cost per bug found, the two came out practically even: $1.017 for Ergo versus $1.045 for Opus.
Another interesting data point was how each model’s cost changed when we added the specialist agents.
Ergo was the only one of the three whose cost per review didn’t double, although part of that comes from its already high cost in Balanced mode.
There’s an important trade-off, though: precision.
In Heavy mode, Ergo’s precision dropped from 82.4% to 65.3%. Of the 170 comments it posted, 59 didn’t match ground-truth bugs.
Opus and Sonnet also lost some precision, but much less. Opus went from 75.3% to 72.4%, and Sonnet from 83.5% to 80%.
Our methodology counts any comment that doesn’t match a previously identified bug as a false positive, even if it happens to point out another valid issue in the code.
For a team reviewing a critical change, getting a few extra comments in exchange for catching more bugs can be a good deal. But running that same setup on every pull request can generate more comments than the team is willing to go through.
This result reinforces something we also saw when testing DeepSeek and Claude : changing the review architecture can change the quality-to-cost ratio of the same model by a wide margin.
How much do Amazon Ergo and Claude cost at scale?
To put these numbers closer to the reality of an engineering team, we can estimate how much it would cost to review 1,000 pull requests a month with each model.
These estimates only include the API costs observed in the benchmark, not infrastructure, tool licenses or the time developers spend going through suggestions.
In practice, I don’t think it makes sense to run Heavy mode on every pull request a team opens.
A dependency update or a small UI change doesn’t need the same review process as a change involving authentication, permissions or payments.
So one option is to use a cheaper model for day-to-day reviews and save the more expensive models and architectures for higher-risk changes.
The calculator below lets you simulate different pull request volumes and different shares of reviews in Balanced and Heavy mode.
Amazon Ergo and Claude for self-hosted code review
Beyond the benchmark results, there’s one difference between Ergo and the Claude models that can matter a lot for some companies: access to the model weights.
Amazon Ergo 1.0 has 1.1 trillion parameters, 55 billion of which are active per token. It uses a mixture-of-experts (MoE) architecture and has a 1-million-token context window.
Its weights are publicly available under the Amazon Ergo Open-Weights License , which lets you run, modify and redistribute the model, including for commercial use, as long as you follow the license terms.
The Claude models, on the other hand, are proprietary and only available through managed

[truncated]

## Original Extract

We compared Amazon Ergo and Claude on 30 real PRs to understand which model offers the best balance between code review quality and cost.

Amazon Ergo vs Claude: A Code Review Benchmark
Docs
Resources ▾
Research
New research
State of AI Code Review 2026
180k AI review suggestions, analyzed.
AI code review tools benchmark
AI review tools, compared on real PRs.
Code Review Bench
LLMs scored on real PR diffs.
Learn
Blog
Notes on AI review and eng quality.
Security
How we handle your code and keys.
Changelog
What shipped, release by release.
Evaluate
Customers
Teams running Kody every day.
Self-hosted AI code review
Run Kodus on your own infrastructure.
BYO LLM code review
Your model, your key, zero markup.
--
Login
Start Free Trial
Code Review
7 de December de 2026
Amazon Ergo vs Claude: A Code Review Benchmark
Amazon Ergo 1.0, Amazon’s open-weights model built for software engineering and agentic work, has one trait that made me curious: its price per token is much lower than Claude’s.
We added Ergo to Code Review Bench , the open LLM benchmark for code review that we maintain at Kodus, to see how it actually stacks up against Claude Opus 5.5 and Claude Sonnet 5.5.
We used the same 30 real pull requests from open-source projects that we’ve used to evaluate models like Kimi, DeepSeek and GPT.
In the first runs, Ergo found almost as many bugs as Opus, with higher precision. What we didn’t expect was that, despite cheaper tokens, each review would cost nearly three times as much.
The comparison got more interesting once we added nine specialist agents to the review. Ergo found 48% more bugs, the biggest recall gain among the 14 models we’ve tested so far.
In this article, I share the results of these tests, what we found when we dug into token usage, and the scenarios where I think Amazon Ergo makes sense for code review.
With a single agent, Amazon Ergo 1.0 found 75 bugs, versus 73 for Claude Opus 5.5 and 66 for Claude Sonnet 5.5.
Even though its input tokens are 75% cheaper than Opus’s, Ergo cost nearly three times as much per review.
Ergo processed seven times more input tokens and nine times more output tokens than Opus.
With specialist agents, Ergo went from 75 to 111 bugs found, a 48% increase.
In Heavy mode, Ergo found 22 more bugs than Opus at practically the same cost per bug, but with lower precision.
Claude Sonnet had the lowest cost and the highest precision of the three models in both review modes.
How we tested Amazon Ergo and Claude for code review
For this comparison, we used 30 real, already-merged pull requests from five open-source projects: Cal.com, Discourse, Grafana, Keycloak and Sentry.
The sample covers projects written in TypeScript, Ruby, Go, Java and Python, with a ground truth of 236 previously identified and validated bugs.
The goal of the benchmark is to understand how different LLMs behave when reviewing real code, with changes that went through actual pull requests.
Beyond comparing the models, we also wanted to see how each one responds to different review architectures. So we ran the tests in two Kodus configurations:
Balanced: a single general-purpose agent reviews the pull request.
Heavy: nine specialist agents analyze different aspects of the code in parallel with the general-purpose agent. Findings go through verification and deduplication before being posted.
To evaluate the results, we used Claude Opus 5.5 to check which posted comments matched bugs in the ground truth.
For Amazon Ergo 1.0, we used Amazon Bedrock with the Global inference profile . Costs reflect provider list prices and prompt-caching discounts.
Full details on how the PRs were selected, how evaluation works and how the metrics are calculated are in the Code Review Bench methodology .
Amazon Ergo vs Claude: results on real pull requests
We started with Balanced mode, where all three models used a single code review agent.
Amazon Ergo came very close to Claude Opus in bugs found, while Claude Sonnet stood out for precision and the lowest cost.
On bugs found, there isn’t much separating Ergo and Opus. It’s a two-bug gap in a set of 236, and the confidence intervals are very close.
But when we looked at which issues each model actually caught, something interesting showed up.
50 bugs were found by both models.
25 bugs were found only by Ergo.
23 bugs were found only by Opus.
Comparing Ergo and Sonnet, we saw a similar pattern: 48 bugs in common, 27 found only by Ergo and 18 found only by Sonnet.
That’s a detail that gets lost when you only look at a benchmark ranking. Two models can have practically the same recall and still catch different problems in the same code.
Ergo also had higher precision than Opus. Of the 91 comments it posted across the 30 pull requests, 75 matched ground-truth bugs, for a precision of 82.4%.
On that front, it came very close to Sonnet, which had the highest precision of the three at 83.5%.
Up to this point, looking only at review quality, Ergo looked like a very interesting alternative to Opus.
How did the models do on the most serious bugs?
One metric I like to watch in these tests is the severity of the issues found. Depending on the context, catching a single important regression can be worth far more to a team than finding several low-severity problems.
The biggest difference showed up in high-severity bugs. Ergo found 40 of the 84 confirmed issues, while Opus and Sonnet found 34 each.
On critical bugs, all three models caught two of the four in the ground truth.
It’s a result to keep an eye on with a larger sample, especially for teams that use AI code review as an extra layer of protection before merge.
We also saw some interesting differences across repositories.
On Grafana, written in Go, Ergo found 16 of the 25 confirmed bugs, versus 10 for Opus and 10 for Sonnet. On Discourse, written in Ruby, it found 16 of the 71 bugs, close to the 18 Opus found.
On Cal.com, written in TypeScript, 27 of the 28 comments Ergo posted matched ground-truth bugs.
Since each language is represented by a single project, we can’t conclude that Ergo is better at Go than Ruby, for example. The type of change and the repository’s architecture can also affect these results.
You can explore the data for each pull request in the Amazon Ergo vs Claude Opus and Amazon Ergo vs Claude Sonnet comparisons.
Cheaper tokens, more expensive reviews
When we started looking at review costs, Ergo’s results were very different from what we expected.
Amazon Ergo 1.0 has the lowest price per token of the three models. Its input tokens cost a quarter of what Opus charges, and its output tokens cost 85% less.
Looking only at these prices, you’d naturally expect an Ergo review to be much cheaper.
In practice, the opposite happened.
In Balanced mode, an Ergo review cost $2.116 on average, versus $0.715 for Opus and $0.542 for Sonnet.
Ergo wasn’t just the most expensive of the three. It was the most expensive of the 14 models we’ve tested in the benchmark , in both Balanced and Heavy modes.
To understand what happened, we looked at the volume of tokens processed during the reviews.
Ergo processed roughly seven times more input tokens and nine times more output tokens than Opus, even with a fairly similar number of model calls: 355 versus 334.
One trait that may explain part of this usage is that Ergo always reasons , with no option to lower the effort on simpler tasks.
This isn’t the first time we’ve seen this kind of behavior. When we compared Kimi and Claude , we also saw that a model with cheaper tokens can end up costing more to do the same job.
The more models we add to the benchmark, the less sense it makes to me to use price per million tokens as the main criterion for picking an LLM for code review.
What really matters is how much it costs to review a pull request and how good that review is.
What changed when we added nine specialist agents to Amazon Ergo?
If we had stopped testing at Balanced mode, my take on Ergo would have been a model with good bug-detection ability that’s hard to justify on cost.
That started to change when we ran the tests in Heavy mode.
In this configuration, in addition to the general-purpose agent, nine specialist agents analyze different aspects of the code in parallel.
Amazon Ergo went from 75 to 111 bugs found, a 48% increase.
That was the biggest recall gain among the 14 models tested in the benchmark : 15.2 percentage points, versus an average of 8.6 points across all models.
The two-bug gap between Ergo and Opus in Balanced mode grew to 22 bugs in Heavy mode.
We also saw better detection of high-severity issues. Ergo found 52 of the 84 bugs in that category, versus 40 for Opus and 36 for Sonnet.
In the Ergo vs Opus comparison in Heavy mode , 71 bugs were found by both models, 40 only by Ergo and 18 only by Opus.
Against Sonnet, there were 68 bugs in common, 43 found only by Ergo and 12 found only by Sonnet.
The confidence intervals still overlap, so it would be worth checking whether this lead holds on other samples. Even so, the gain we observed was much larger than for the other two models.
Finding more bugs changed the cost-performance math
In Balanced mode, Ergo cost nearly three times as much as Opus to find practically the same number of bugs.
In Heavy mode, that cost gap shrank to about 21%, while Ergo found almost 25% more bugs.
On cost per bug found, the two came out practically even: $1.017 for Ergo versus $1.045 for Opus.
Another interesting data point was how each model’s cost changed when we added the specialist agents.
Ergo was the only one of the three whose cost per review didn’t double, although part of that comes from its already high cost in Balanced mode.
There’s an important trade-off, though: precision.
In Heavy mode, Ergo’s precision dropped from 82.4% to 65.3%. Of the 170 comments it posted, 59 didn’t match ground-truth bugs.
Opus and Sonnet also lost some precision, but much less. Opus went from 75.3% to 72.4%, and Sonnet from 83.5% to 80%.
Our methodology counts any comment that doesn’t match a previously identified bug as a false positive, even if it happens to point out another valid issue in the code.
For a team reviewing a critical change, getting a few extra comments in exchange for catching more bugs can be a good deal. But running that same setup on every pull request can generate more comments than the team is willing to go through.
This result reinforces something we also saw when testing DeepSeek and Claude : changing the review architecture can change the quality-to-cost ratio of the same model by a wide margin.
How much do Amazon Ergo and Claude cost at scale?
To put these numbers closer to the reality of an engineering team, we can estimate how much it would cost to review 1,000 pull requests a month with each model.
These estimates only include the API costs observed in the benchmark, not infrastructure, tool licenses or the time developers spend going through suggestions.
In practice, I don’t think it makes sense to run Heavy mode on every pull request a team opens.
A dependency update or a small UI change doesn’t need the same review process as a change involving authentication, permissions or payments.
So one option is to use a cheaper model for day-to-day reviews and save the more expensive models and architectures for higher-risk changes.
The calculator below lets you simulate different pull request volumes and different shares of reviews in Balanced and Heavy mode.
Amazon Ergo and Claude for self-hosted code review
Beyond the benchmark results, there’s one difference between Ergo and the Claude models that can matter a lot for some companies: access to the model weights.
Amazon Ergo 1.0 has 1.1 trillion parameters, 55 billion of which are active per token. It uses a mixture-of-experts (MoE) architecture and has a 1-million-token context window.
Its weights are publicly available under the Amazon Ergo Open-Weights License , which lets you run, modify and redistribute the model, including for commercial use, as long as you follow the license terms.
The Claude models, on the other hand, are proprietary and only available through managed

[truncated]
