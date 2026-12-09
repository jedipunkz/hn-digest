---
source: "https://digitaliziran.si/2026/12/06/the-expediter-cant-cook.html"
hn_url: "https://news.ycombinator.com/item?id=50822626"
title: "The Expediter Can't Cook: Erlang/OTP Supervision for Teams of AI Agents"
article_title: "The Expediter Can't Cook | Digitaliziran si"
image: "https://digitaliziran.si/og-card.png"
author: "gregman1"
captured_at: "2026-12-09T14:21:14Z"
capture_tool: "hn-digest"
hn_id: 50822626
score: 1
comments: 0
posted_at: "2026-12-09T13:56:47Z"
tags:
  - hacker-news
---

# The Expediter Can't Cook: Erlang/OTP Supervision for Teams of AI Agents

- HN: [50822626](https://news.ycombinator.com/item?id=50822626)
- Source: [digitaliziran.si](https://digitaliziran.si/2026/12/06/the-expediter-cant-cook.html)
- Score: 1
- Comments: 0
- Posted: 2026-12-09T13:56:47Z

## Translation

Title: The Expediter Can't Cook: Erlang/OTP Supervision for Teams of AI Agents
Article title: The Expediter Can't Cook | Digitaliziran si
Description: What a Friday-night kitchen, a 1980s telephone switch and a folder of text files teach us about AI assistants for teams.

Article text:
What a Friday-night kitchen, a 1980s telephone switch and a folder of text files teach us about AI assistants for teams
The short answer: put ordinary code in charge of your team’s AI agents, and make the LLM orchestrator one of the workers it supervises. Send every change to shared data through one gate in that code, and pass the identity of the person who asked down to the system that finally acts.
Forty tables are full, six cooks work six stations, and the tickets arrive faster than anyone can read them. Nothing burnt leaves the kitchen, because between the stoves and the dining room stands one person at the pass - the expediter. Every plate goes past them. They read the ticket, check the plate, wipe the rim, and send it out or send it back. They don’t cook. There’s no time for it, and that’s the job.
Escoffier organised kitchens this way more than a century ago. It’s still how a busy kitchen avoids sending the steak to the vegetarian.
Now look at how most companies run AI assistants for teams. Everyone has their own chat, with its own memory, its own copy of the documents and, too often, its own API key. Three people ask three assistants about the same customer and get three versions of the truth. When one of them is wrong, nothing stops it at the pass, because there isn’t one.
I work on AI automations for companies, more and more of them under NIS2, and as a CISO I spend most of my time asking how these systems fail and who notices. In this post I build a better kitchen one station at a time. Each section adds one idea and one box to the diagram. By the end there’s an architecture I would sign off on: one supervisor for everyone, written in code and standing at the pass, agents in a tree under it, plain files for memory, scripts in sandboxes and credentials behind a broker.
None of the parts are new. Most of them are older than the people currently selling them.
If you buy AI tools rather than build them, the kitchen story, A Poisoned Ticket , Six Claims, Checked and What to Do This Week carry the argument. The sections in between are what I’d ask a builder to show me.
Start with the simplest setup: one person, one model, one conversation.
flowchart LR
U([You]) <--> M["Model<br/>one context window"] It works surprisingly well until the conversation gets long. The model reads the whole conversation at once, in what’s called its context window, and the longer that gets, the less reliably it handles any one part of it. In July 2025 Chroma tested 18 models on deliberately simple tasks, such as repeating a word that appears late in the input. Accuracy fell as the input grew, for every model, and near-miss distractors made it worse. They called it context rot.
In October I measured a cousin of the problem in The Half-Life of an Instruction . Two earlier turns answered in French were enough for DeepSeek’s V4 Pro (without thinking mode) to ignore “translate every question into Russian” 90 times out of 90 . Bigger context windows push the problem further out. They don’t remove it. A cook with too many tickets on the rail starts making mistakes.
What do you do when the model gets something wrong? The usual answers are to retry, to add “be careful” to the prompt, or to patch the conversation and hope.
Telecom engineers faced the same question in the 1980s, with software instead of models. Ericsson’s switches had to run for years while the code inside them contained bugs, as all large code does. Joe Armstrong’s 2003 PhD thesis at KTH sums up where they ended up: assume the programs contain errors, and build the system so it stays reliable anyway. The result was Erlang and its OTP libraries, built on three ideas:
Every unit of work runs in its own isolated process, with its own state. Processes talk only by sending messages.
When a process hits something unexpected, it crashes instead of guessing. Nobody tries to repair its state from outside.
A supervisor watches its processes and restarts a crashed one from a known good state.
The second idea is the famous “let it crash”. It sounds reckless. In practice it means you stop repairing a corrupted state and go back to a clean one.
There’s a nice loop in the history. Erlang’s processes behave much like actors, and the actor model comes from a 1973 paper by Carl Hewitt, Peter Bishop and Richard Steiger titled A Universal Modular ACTOR Formalism for Artificial Intelligence . The model was invented for AI. Fifty years later it’s coming back to it.
flowchart TB
S["Supervisor"] --> W["Cook (model)"]
W -. "crash" .-> S
S -- "restart from a clean state" --> W Erlang fans like to quote “nine nines” of availability for Ericsson’s AXD301 switch. Please don’t. Ulf Wiger , who worked on it, has pointed out that Ericsson never made the claim; it came from a British Telecom press release. By Wiger’s own account, the average field uptime of AXD301 systems was “better than 5 nines”. Erlang’s record is good enough without the other four.
The supervisor is where this gets interesting for AI.
In OTP a supervisor is deliberately boring. It starts its children, watches them and restarts them according to a fixed strategy, and it contains no business logic. It also has a restart budget. If more than a set number of restarts happen within a sliding window of seconds (by default, more than one in five seconds), the supervisor stops all its children, then itself, and its own parent treats that as one more crash to handle. A loop of failures turns into an escalation instead of an endless retry.
Many AI designs put an LLM at the top of the tree. I think that’s a mistake, and my October numbers are the reason. Instructions decay; code doesn’t. Rules that must hold go in code. An LLM that orchestrates work can be talked into things, confused by a document or simply wrong, and you can’t trust it the way you trust twenty lines of supervisor code. So the tree gets two kinds of boss:
At the root, a supervisor written in ordinary code. It owns the restart policy, the token and time budgets, the list of tools and folders each branch may touch, and the kill switch. Its code also runs the pass: the validators that check every result and the gate that makes every change to shared state.
Under it, the LLM orchestrator, as a child like any other. It plans, delegates and proposes changes. If it misbehaves, the root restarts it or stops it.
A real OTP supervisor knows nothing about tokens or folders. Mine keeps the same restart logic and adds those rules as a thin layer of code around it.
That’s the kitchen again. The orchestrator is the head chef: it plans, it cooks, and it can be wrong. The code at the root is the expediter: authority over every plate, and never touching a pan.
This is where the Erlang analogy breaks, and I want to be exact about where.
In 1985 Jim Gray studied outages in Tandem’s fault-tolerant computers and argued that most software faults in production are transient - they go away on a retry. In his own check of a spooler’s error logs, only one of 132 software faults came back on the retry. Gray used the systems programmers’ name for the transient kind, Heisenbugs. Faults that come back every time, Bohrbugs, survive any restart. Restarts work because most faults are the first kind.
LLMs produce both. A bad sample or a flaky tool call behaves like a Heisenbug, and a clean retry often fixes it. A misleading prompt, a poisoned document or a bad plan behaves like a Bohrbug: restart from the same state and you get the same wrong answer.
Erlang also assumes that a broken process crashes loudly. An LLM agent rarely crashes. It returns a confident, plausible, wrong answer and exits normally, and the supervision tree has nothing to react to.
So every agent output goes past a validator before anyone trusts it, and a failed check counts as a crash:
flowchart LR
W["Agent output"] --> V{"Validator<br/>schema · tests · citations · scope"}
V -- pass --> UP["Report up the tree"]
V -- fail --> C["Treat as a crash"]
C --> R{"Restarts left?"}
R -- yes --> CH["Refire with a change:<br/>clean context, other model, new split"]
CH --> W
R -- no --> ESC["Escalate: parent, then a human"] Two details make this work. A restart has to change something, or you’re replaying the Bohrbug. Kitchens call it a refire: the plate goes back and is cooked again from scratch, sometimes at another station. And the checkpoint you restart from is the handoff note from October: the trusted plan that came from the user, not state that has already read untrusted content.
One cook can’t run forty tables, so the next step is more agents. The evidence on whether that helps is mixed, in a useful way.
In June 2025 Anthropic described its multi-agent research system . A lead agent plans, subagents search in parallel, and a separate agent checks the citations. With Claude Opus 4 as the lead and Sonnet 4 subagents, it beat a single Opus 4 agent by 90.2% . Read the post, not the headline: that’s their internal research eval, and the system used roughly fifteen times the tokens of a normal chat. Anthropic’s own explanation is that multi-agent setups work largely because they let a system spend more tokens on a problem; in their analysis, token usage by itself explained 80% of the variance in performance.
The most careful study so far comes from Google Research, Google DeepMind and MIT. Yubin Kim and colleagues compared five architectures across six benchmarks and 260 configurations (the first version of the preprint had four benchmarks and 180). Two results matter here. When agents worked independently and their answers were simply combined, errors in their traces were amplified 17.2 times . With a central coordinator, amplification dropped to 4.4 times . And once a single agent already solved about 45% of a task, adding agents brought negative returns. The authors are careful to say the benefits depend on the task, so I will be too.
The MAST study from UC Berkeley went through more than 1'600 traces from seven multi-agent frameworks and sorted the failures into 14 modes in three groups: bad specifications, agents misaligned with each other, and nobody verifying the result. The authors cite Perrow’s Normal Accidents : an organisation of capable people can still fail badly when its structure is wrong.
Taken together: coordination beats crowds, and agents cost money and often aren’t needed. The orchestrator’s first decision on every task should be whether to delegate at all.
flowchart TB
ROOT["Root supervisor (code)"] --> ORCH["Orchestrator (LLM)"]
ORCH --> R["Research supervisor"] & X["Execution supervisor"]
R --> R1["reader"] & R2["reader"]
X --> X1["runner"]
R1 & R2 & X1 -. "summary, 1-2k tokens" .-> ORCH The tree also compresses context. Anthropic’s context engineering guide recommends that subagents work in clean context windows and hand back short summaries, often a thousand or two tokens. Each level up sees less detail and more meaning, which is how a head chef runs a kitchen without tasting every sauce.
In June 2025 Walden Yan of Cognition, the company behind the Devin coding agent, published Don’t Build Multi-Agents . Yan’s example: split “build a Flappy Bird clone” into the background and the bird, hand the halves to two agents, and you get a background in one style and a bird in another. Agents working in parallel make implicit decisions that contradict each other.
In April 2026 Yan followed up with Multi-Agents: What’s Actually Working . The setups that work at Cognition have one thing in common: writes stay single-threaded, and the other agents contribute intelligence rather than actions. A reviewer agent sees only the diff. The main agent can consult a stronger model. A manager splits work among child agents and coordinates them. Swarms of agents that all write still see little adoption. The post also lists what goes wrong with managers: they’re too prescriptive, they assume their children share state they don’t have, and they don’t report back up unless told to.
That’s the central rule of this

[truncated]

## Original Extract

What a Friday-night kitchen, a 1980s telephone switch and a folder of text files teach us about AI assistants for teams.

What a Friday-night kitchen, a 1980s telephone switch and a folder of text files teach us about AI assistants for teams
The short answer: put ordinary code in charge of your team’s AI agents, and make the LLM orchestrator one of the workers it supervises. Send every change to shared data through one gate in that code, and pass the identity of the person who asked down to the system that finally acts.
Forty tables are full, six cooks work six stations, and the tickets arrive faster than anyone can read them. Nothing burnt leaves the kitchen, because between the stoves and the dining room stands one person at the pass - the expediter. Every plate goes past them. They read the ticket, check the plate, wipe the rim, and send it out or send it back. They don’t cook. There’s no time for it, and that’s the job.
Escoffier organised kitchens this way more than a century ago. It’s still how a busy kitchen avoids sending the steak to the vegetarian.
Now look at how most companies run AI assistants for teams. Everyone has their own chat, with its own memory, its own copy of the documents and, too often, its own API key. Three people ask three assistants about the same customer and get three versions of the truth. When one of them is wrong, nothing stops it at the pass, because there isn’t one.
I work on AI automations for companies, more and more of them under NIS2, and as a CISO I spend most of my time asking how these systems fail and who notices. In this post I build a better kitchen one station at a time. Each section adds one idea and one box to the diagram. By the end there’s an architecture I would sign off on: one supervisor for everyone, written in code and standing at the pass, agents in a tree under it, plain files for memory, scripts in sandboxes and credentials behind a broker.
None of the parts are new. Most of them are older than the people currently selling them.
If you buy AI tools rather than build them, the kitchen story, A Poisoned Ticket , Six Claims, Checked and What to Do This Week carry the argument. The sections in between are what I’d ask a builder to show me.
Start with the simplest setup: one person, one model, one conversation.
flowchart LR
U([You]) <--> M["Model<br/>one context window"] It works surprisingly well until the conversation gets long. The model reads the whole conversation at once, in what’s called its context window, and the longer that gets, the less reliably it handles any one part of it. In July 2025 Chroma tested 18 models on deliberately simple tasks, such as repeating a word that appears late in the input. Accuracy fell as the input grew, for every model, and near-miss distractors made it worse. They called it context rot.
In October I measured a cousin of the problem in The Half-Life of an Instruction . Two earlier turns answered in French were enough for DeepSeek’s V4 Pro (without thinking mode) to ignore “translate every question into Russian” 90 times out of 90 . Bigger context windows push the problem further out. They don’t remove it. A cook with too many tickets on the rail starts making mistakes.
What do you do when the model gets something wrong? The usual answers are to retry, to add “be careful” to the prompt, or to patch the conversation and hope.
Telecom engineers faced the same question in the 1980s, with software instead of models. Ericsson’s switches had to run for years while the code inside them contained bugs, as all large code does. Joe Armstrong’s 2003 PhD thesis at KTH sums up where they ended up: assume the programs contain errors, and build the system so it stays reliable anyway. The result was Erlang and its OTP libraries, built on three ideas:
Every unit of work runs in its own isolated process, with its own state. Processes talk only by sending messages.
When a process hits something unexpected, it crashes instead of guessing. Nobody tries to repair its state from outside.
A supervisor watches its processes and restarts a crashed one from a known good state.
The second idea is the famous “let it crash”. It sounds reckless. In practice it means you stop repairing a corrupted state and go back to a clean one.
There’s a nice loop in the history. Erlang’s processes behave much like actors, and the actor model comes from a 1973 paper by Carl Hewitt, Peter Bishop and Richard Steiger titled A Universal Modular ACTOR Formalism for Artificial Intelligence . The model was invented for AI. Fifty years later it’s coming back to it.
flowchart TB
S["Supervisor"] --> W["Cook (model)"]
W -. "crash" .-> S
S -- "restart from a clean state" --> W Erlang fans like to quote “nine nines” of availability for Ericsson’s AXD301 switch. Please don’t. Ulf Wiger , who worked on it, has pointed out that Ericsson never made the claim; it came from a British Telecom press release. By Wiger’s own account, the average field uptime of AXD301 systems was “better than 5 nines”. Erlang’s record is good enough without the other four.
The supervisor is where this gets interesting for AI.
In OTP a supervisor is deliberately boring. It starts its children, watches them and restarts them according to a fixed strategy, and it contains no business logic. It also has a restart budget. If more than a set number of restarts happen within a sliding window of seconds (by default, more than one in five seconds), the supervisor stops all its children, then itself, and its own parent treats that as one more crash to handle. A loop of failures turns into an escalation instead of an endless retry.
Many AI designs put an LLM at the top of the tree. I think that’s a mistake, and my October numbers are the reason. Instructions decay; code doesn’t. Rules that must hold go in code. An LLM that orchestrates work can be talked into things, confused by a document or simply wrong, and you can’t trust it the way you trust twenty lines of supervisor code. So the tree gets two kinds of boss:
At the root, a supervisor written in ordinary code. It owns the restart policy, the token and time budgets, the list of tools and folders each branch may touch, and the kill switch. Its code also runs the pass: the validators that check every result and the gate that makes every change to shared state.
Under it, the LLM orchestrator, as a child like any other. It plans, delegates and proposes changes. If it misbehaves, the root restarts it or stops it.
A real OTP supervisor knows nothing about tokens or folders. Mine keeps the same restart logic and adds those rules as a thin layer of code around it.
That’s the kitchen again. The orchestrator is the head chef: it plans, it cooks, and it can be wrong. The code at the root is the expediter: authority over every plate, and never touching a pan.
This is where the Erlang analogy breaks, and I want to be exact about where.
In 1985 Jim Gray studied outages in Tandem’s fault-tolerant computers and argued that most software faults in production are transient - they go away on a retry. In his own check of a spooler’s error logs, only one of 132 software faults came back on the retry. Gray used the systems programmers’ name for the transient kind, Heisenbugs. Faults that come back every time, Bohrbugs, survive any restart. Restarts work because most faults are the first kind.
LLMs produce both. A bad sample or a flaky tool call behaves like a Heisenbug, and a clean retry often fixes it. A misleading prompt, a poisoned document or a bad plan behaves like a Bohrbug: restart from the same state and you get the same wrong answer.
Erlang also assumes that a broken process crashes loudly. An LLM agent rarely crashes. It returns a confident, plausible, wrong answer and exits normally, and the supervision tree has nothing to react to.
So every agent output goes past a validator before anyone trusts it, and a failed check counts as a crash:
flowchart LR
W["Agent output"] --> V{"Validator<br/>schema · tests · citations · scope"}
V -- pass --> UP["Report up the tree"]
V -- fail --> C["Treat as a crash"]
C --> R{"Restarts left?"}
R -- yes --> CH["Refire with a change:<br/>clean context, other model, new split"]
CH --> W
R -- no --> ESC["Escalate: parent, then a human"] Two details make this work. A restart has to change something, or you’re replaying the Bohrbug. Kitchens call it a refire: the plate goes back and is cooked again from scratch, sometimes at another station. And the checkpoint you restart from is the handoff note from October: the trusted plan that came from the user, not state that has already read untrusted content.
One cook can’t run forty tables, so the next step is more agents. The evidence on whether that helps is mixed, in a useful way.
In June 2025 Anthropic described its multi-agent research system . A lead agent plans, subagents search in parallel, and a separate agent checks the citations. With Claude Opus 4 as the lead and Sonnet 4 subagents, it beat a single Opus 4 agent by 90.2% . Read the post, not the headline: that’s their internal research eval, and the system used roughly fifteen times the tokens of a normal chat. Anthropic’s own explanation is that multi-agent setups work largely because they let a system spend more tokens on a problem; in their analysis, token usage by itself explained 80% of the variance in performance.
The most careful study so far comes from Google Research, Google DeepMind and MIT. Yubin Kim and colleagues compared five architectures across six benchmarks and 260 configurations (the first version of the preprint had four benchmarks and 180). Two results matter here. When agents worked independently and their answers were simply combined, errors in their traces were amplified 17.2 times . With a central coordinator, amplification dropped to 4.4 times . And once a single agent already solved about 45% of a task, adding agents brought negative returns. The authors are careful to say the benefits depend on the task, so I will be too.
The MAST study from UC Berkeley went through more than 1'600 traces from seven multi-agent frameworks and sorted the failures into 14 modes in three groups: bad specifications, agents misaligned with each other, and nobody verifying the result. The authors cite Perrow’s Normal Accidents : an organisation of capable people can still fail badly when its structure is wrong.
Taken together: coordination beats crowds, and agents cost money and often aren’t needed. The orchestrator’s first decision on every task should be whether to delegate at all.
flowchart TB
ROOT["Root supervisor (code)"] --> ORCH["Orchestrator (LLM)"]
ORCH --> R["Research supervisor"] & X["Execution supervisor"]
R --> R1["reader"] & R2["reader"]
X --> X1["runner"]
R1 & R2 & X1 -. "summary, 1-2k tokens" .-> ORCH The tree also compresses context. Anthropic’s context engineering guide recommends that subagents work in clean context windows and hand back short summaries, often a thousand or two tokens. Each level up sees less detail and more meaning, which is how a head chef runs a kitchen without tasting every sauce.
In June 2025 Walden Yan of Cognition, the company behind the Devin coding agent, published Don’t Build Multi-Agents . Yan’s example: split “build a Flappy Bird clone” into the background and the bird, hand the halves to two agents, and you get a background in one style and a bird in another. Agents working in parallel make implicit decisions that contradict each other.
In April 2026 Yan followed up with Multi-Agents: What’s Actually Working . The setups that work at Cognition have one thing in common: writes stay single-threaded, and the other agents contribute intelligence rather than actions. A reviewer agent sees only the diff. The main agent can consult a stronger model. A manager splits work among child agents and coordinates them. Swarms of agents that all write still see little adoption. The post also lists what goes wrong with managers: they’re too prescriptive, they assume their children share state they don’t have, and they don’t report back up unless told to.
That’s the central rule of this

[truncated]
