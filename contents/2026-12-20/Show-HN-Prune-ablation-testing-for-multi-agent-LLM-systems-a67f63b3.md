---
source: "https://prune-agents.vercel.app/case-studies"
hn_url: "https://news.ycombinator.com/item?id=50976785"
title: "Show HN: Prune – ablation testing for multi-agent LLM systems"
article_title: "Prune case studies: every verdict on three public agent templates"
image: ""
author: "vijaynishanth"
captured_at: "2026-12-20T14:06:42Z"
capture_tool: "hn-digest"
hn_id: 50976785
score: 2
comments: 1
posted_at: "2026-12-20T13:36:13Z"
tags:
  - hacker-news
---

# Show HN: Prune – ablation testing for multi-agent LLM systems

- HN: [50976785](https://news.ycombinator.com/item?id=50976785)
- Source: [prune-agents.vercel.app](https://prune-agents.vercel.app/case-studies)
- Score: 2
- Comments: 1
- Posted: 2026-12-20T13:36:13Z

## Translation

Title: Show HN: Prune – ablation testing for multi-agent LLM systems
Article title: Prune case studies: every verdict on three public agent templates
Description: Prune audited LangGraph

Article text:
Skip to content
Prune
How it works
Results
Case studies
Docs
Get started
Case studies · Prune 0.1.1 · December 2026
We audited three public agent templates. Here is every verdict.
Prune removes one agent at a time from a multi-agent team, reruns the same tasks, and
keeps a cut only when paired statistics show quality holds. We ran it on gpt-4o-mini against
LangGraph's supervisor quickstart, two of CrewAI's own example crews, and Prune's four example
teams. All seven audits together cost $0.35.
Every number comes from public GitHub Actions runs, linked under the table. Intervals are 90%.
Runs: public templates ,
example teams , and the reruns with stricter
scoring for the game builder and the
plain-Python support team . Each run's
artifacts hold the full report, results.json and every output.
Model: gpt-4o-mini for every agent, and as the LLM judge where one is used.
Upstream code: the CrewAI crews load from crewAI-examples at a pinned commit
( da94a91 ), unchanged apart from the model. The supervisor is the
langgraph-supervisor 0.0.31 README quickstart, with gpt-4o-mini in place of the
README's gpt-4o. Both upstream repositories are now archived on GitHub, so these are templates
people still copy, not maintained projects. Details in
case-studies/ .
Method: every task runs with the full team and with each removable agent taken
out, 2 to 3 times. Quality changes are paired by task with bootstrap intervals. An agent is
safe to cut when the low end of its interval stays above −0.05 and every constraint holds.
Candidates are then combined, and the final team is rerun three times on every task.
Budget: each audit was capped at $0.60. None came close.
LangGraph supervisor: the team got more answers right without its math agent
The quickstart has a supervisor, a research expert with a headcount search tool, and a math expert
with add and multiply tools. We asked 12 questions about 2024 FAANG headcounts, such as "If
Netflix grew its 2024 headcount tenfold, how many employees would it have?"
The full team got 9 of 12 right. On the other 3, on all three repeats, the supervisor sent the
question straight to the math expert. The math expert has no data, so it asked the user for the
headcount, and the team never answered. Without the math expert, the supervisor has to go to the
research expert, which looks the number up and does the arithmetic itself: 12 of 12, quality
+0.25 (interval +0.08 to +0.50). Its prompt says "Do not do any math", so the better result
comes from an agent ignoring its own instructions.
Removing the agent costs 7% more, because the research expert now does more work.
Prune reports that as "raises cost by about 7% and improves quality", not as a saving. This is
really a routing failure: a better supervisor prompt might fix it too. Prune found it by
measuring, without anyone reading traces.
The research expert is essential (quality −0.75 without it). The supervisor routes all work, so it
is not removable.
CrewAI game builder: the two QA reviewers changed nothing measurable, but the test is easy
A senior engineer writes a terminal game, a QA engineer checks it, and a chief QA engineer reviews
it again. We scored ten games by running each one on scripted input (weight 2) and with a strict
judge that lists every rule in the request and checks each one (weight 1).
Both QA engineers: safe to cut together. Quality stayed at 1.000 (change 0.000,
interval 0.000 to 0.000), 74% cheaper, and the smaller crew passed final validation.
Senior engineer: safe to cut on its own (−0.005, interval −0.015 to 0.000), but the
combination Prune validated keeps it.
Read this as weak evidence. The full crew scored full marks on every game, so these games are too
easy to show what a reviewer adds. It says that on gpt-4o-mini, for games this size, the review
passes did not change the code in a way the tests or the judge could see. An earlier run on six
games with a more lenient judge cut only the chief QA engineer (42% cheaper).
CrewAI screenplay writer: nothing to cut, and why
An analyst summarises a forum discussion, a scriptwriter turns it into dialogue and a formatter
cleans it up. Nothing can be cut:
Analyst: keep (−0.83). Its task is the only one that receives the discussion, so
without it the crew never sees its input and replies "Please provide the discussion".
Formatter: keep (−0.46): the format checks fail without it.
Scriptwriter: not enough evidence (−0.090, interval −0.173 to −0.015).
One finding about the template itself: as published, its script calls kickoff() without
inputs, so its agents never receive the post they are meant to adapt. The audit passes the post in.
Coding crew (CrewAI): 84% cheaper. A coder alone passes at least as many hidden unit tests
as the coder with a planner, tester and critic: 0.953 → 0.986 (+0.033, interval 0.000 to
+0.100), validated. The functions are short; planning and review pay off on larger work.
Research team (LangGraph): 46% cheaper, but weak evidence. gpt-4o-mini answers every
task perfectly with or without any one agent, so these tasks are too easy to tell the agents
apart. Removing a third agent with the two cut drops quality sharply, and Prune stops there.
Support team (plain Python): the reviewer, 27% cheaper. Quality 0.927 → 0.938 (+0.010,
interval −0.017 to +0.042), validated. The researcher and policy checker are needed: without
either, policy violations go up. An earlier run said "not enough evidence" for the reviewer,
but its judge was scoring the whole output, including the list of agents that ran; it now
scores only the reply. The free model qwen2.5:7b reached the same cut.
Support team (OpenAI Agents SDK): the reviewer never ran. It made no model or
tool call in 32 runs of the full team, because the writer never hands off to it. Prune reports
this from the traces, at no extra cost, rather than calling it a saving.
What the LLM judge does and does not decide
A cut is only as good as the score behind it, so the headline results do not rest on an LLM
judge: the coding crew is scored by unit tests, the supervisor by exact answers, and the game
builder mostly by running the game. The judge matters most for the screenplay writer and the support
teams.
We have not yet checked the judge against a person. A first comparison of 20 pairs was scored by
a second model (Claude), not by a human, and 6 of the pairs showed which agents had run, so it was
not blind. We are not counting it. Until the judge is checked against people, read the judge-scored
results, the screenplay writer and the support teams, with that in mind.
These are small, public templates with 10 to 16 tasks each, not production systems. The point is
the method, which runs the same way on your team with your tasks.
One model. A cut on gpt-4o-mini is not a cut on every model: audit on the model you ship.
Scoring decides the answer. Two results here changed when we made the judge stricter or
scored the right field; both changes are described above.
"Safe to cut" means no measurable loss on these tasks, within the margin, at 90% confidence. It
does not mean the agent can never help.
pip install "prune-agents[crewai,langgraph]" langchain-openai langgraph-supervisor==0.0.31
git clone https://github.com/Vijayesvar/prune && cd prune
bash case-studies/fetch_upstream.sh
cd case-studies/game_builder
PRUNE_EXAMPLE_MODEL=gpt-4o-mini OPENAI_API_KEY=... prune audit
Or point it at your own team: quickstart .
Found a mistake? Open an issue .
Find the agents your AI team doesn't need, prove it, and ship a smaller team.

## Original Extract

Prune audited LangGraph

Skip to content
Prune
How it works
Results
Case studies
Docs
Get started
Case studies · Prune 0.1.1 · December 2026
We audited three public agent templates. Here is every verdict.
Prune removes one agent at a time from a multi-agent team, reruns the same tasks, and
keeps a cut only when paired statistics show quality holds. We ran it on gpt-4o-mini against
LangGraph's supervisor quickstart, two of CrewAI's own example crews, and Prune's four example
teams. All seven audits together cost $0.35.
Every number comes from public GitHub Actions runs, linked under the table. Intervals are 90%.
Runs: public templates ,
example teams , and the reruns with stricter
scoring for the game builder and the
plain-Python support team . Each run's
artifacts hold the full report, results.json and every output.
Model: gpt-4o-mini for every agent, and as the LLM judge where one is used.
Upstream code: the CrewAI crews load from crewAI-examples at a pinned commit
( da94a91 ), unchanged apart from the model. The supervisor is the
langgraph-supervisor 0.0.31 README quickstart, with gpt-4o-mini in place of the
README's gpt-4o. Both upstream repositories are now archived on GitHub, so these are templates
people still copy, not maintained projects. Details in
case-studies/ .
Method: every task runs with the full team and with each removable agent taken
out, 2 to 3 times. Quality changes are paired by task with bootstrap intervals. An agent is
safe to cut when the low end of its interval stays above −0.05 and every constraint holds.
Candidates are then combined, and the final team is rerun three times on every task.
Budget: each audit was capped at $0.60. None came close.
LangGraph supervisor: the team got more answers right without its math agent
The quickstart has a supervisor, a research expert with a headcount search tool, and a math expert
with add and multiply tools. We asked 12 questions about 2024 FAANG headcounts, such as "If
Netflix grew its 2024 headcount tenfold, how many employees would it have?"
The full team got 9 of 12 right. On the other 3, on all three repeats, the supervisor sent the
question straight to the math expert. The math expert has no data, so it asked the user for the
headcount, and the team never answered. Without the math expert, the supervisor has to go to the
research expert, which looks the number up and does the arithmetic itself: 12 of 12, quality
+0.25 (interval +0.08 to +0.50). Its prompt says "Do not do any math", so the better result
comes from an agent ignoring its own instructions.
Removing the agent costs 7% more, because the research expert now does more work.
Prune reports that as "raises cost by about 7% and improves quality", not as a saving. This is
really a routing failure: a better supervisor prompt might fix it too. Prune found it by
measuring, without anyone reading traces.
The research expert is essential (quality −0.75 without it). The supervisor routes all work, so it
is not removable.
CrewAI game builder: the two QA reviewers changed nothing measurable, but the test is easy
A senior engineer writes a terminal game, a QA engineer checks it, and a chief QA engineer reviews
it again. We scored ten games by running each one on scripted input (weight 2) and with a strict
judge that lists every rule in the request and checks each one (weight 1).
Both QA engineers: safe to cut together. Quality stayed at 1.000 (change 0.000,
interval 0.000 to 0.000), 74% cheaper, and the smaller crew passed final validation.
Senior engineer: safe to cut on its own (−0.005, interval −0.015 to 0.000), but the
combination Prune validated keeps it.
Read this as weak evidence. The full crew scored full marks on every game, so these games are too
easy to show what a reviewer adds. It says that on gpt-4o-mini, for games this size, the review
passes did not change the code in a way the tests or the judge could see. An earlier run on six
games with a more lenient judge cut only the chief QA engineer (42% cheaper).
CrewAI screenplay writer: nothing to cut, and why
An analyst summarises a forum discussion, a scriptwriter turns it into dialogue and a formatter
cleans it up. Nothing can be cut:
Analyst: keep (−0.83). Its task is the only one that receives the discussion, so
without it the crew never sees its input and replies "Please provide the discussion".
Formatter: keep (−0.46): the format checks fail without it.
Scriptwriter: not enough evidence (−0.090, interval −0.173 to −0.015).
One finding about the template itself: as published, its script calls kickoff() without
inputs, so its agents never receive the post they are meant to adapt. The audit passes the post in.
Coding crew (CrewAI): 84% cheaper. A coder alone passes at least as many hidden unit tests
as the coder with a planner, tester and critic: 0.953 → 0.986 (+0.033, interval 0.000 to
+0.100), validated. The functions are short; planning and review pay off on larger work.
Research team (LangGraph): 46% cheaper, but weak evidence. gpt-4o-mini answers every
task perfectly with or without any one agent, so these tasks are too easy to tell the agents
apart. Removing a third agent with the two cut drops quality sharply, and Prune stops there.
Support team (plain Python): the reviewer, 27% cheaper. Quality 0.927 → 0.938 (+0.010,
interval −0.017 to +0.042), validated. The researcher and policy checker are needed: without
either, policy violations go up. An earlier run said "not enough evidence" for the reviewer,
but its judge was scoring the whole output, including the list of agents that ran; it now
scores only the reply. The free model qwen2.5:7b reached the same cut.
Support team (OpenAI Agents SDK): the reviewer never ran. It made no model or
tool call in 32 runs of the full team, because the writer never hands off to it. Prune reports
this from the traces, at no extra cost, rather than calling it a saving.
What the LLM judge does and does not decide
A cut is only as good as the score behind it, so the headline results do not rest on an LLM
judge: the coding crew is scored by unit tests, the supervisor by exact answers, and the game
builder mostly by running the game. The judge matters most for the screenplay writer and the support
teams.
We have not yet checked the judge against a person. A first comparison of 20 pairs was scored by
a second model (Claude), not by a human, and 6 of the pairs showed which agents had run, so it was
not blind. We are not counting it. Until the judge is checked against people, read the judge-scored
results, the screenplay writer and the support teams, with that in mind.
These are small, public templates with 10 to 16 tasks each, not production systems. The point is
the method, which runs the same way on your team with your tasks.
One model. A cut on gpt-4o-mini is not a cut on every model: audit on the model you ship.
Scoring decides the answer. Two results here changed when we made the judge stricter or
scored the right field; both changes are described above.
"Safe to cut" means no measurable loss on these tasks, within the margin, at 90% confidence. It
does not mean the agent can never help.
pip install "prune-agents[crewai,langgraph]" langchain-openai langgraph-supervisor==0.0.31
git clone https://github.com/Vijayesvar/prune && cd prune
bash case-studies/fetch_upstream.sh
cd case-studies/game_builder
PRUNE_EXAMPLE_MODEL=gpt-4o-mini OPENAI_API_KEY=... prune audit
Or point it at your own team: quickstart .
Found a mistake? Open an issue .
Find the agents your AI team doesn't need, prove it, and ship a smaller team.
