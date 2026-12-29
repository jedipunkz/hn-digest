---
source: "https://konvu.com/checklists/ai-application-security"
hn_url: "https://news.ycombinator.com/item?id=51106982"
title: "AI Application Security Checklist: 59 Checks by Maturity Level – Konvu"
article_title: "AI Application Security Checklist: 59 Checks by Maturity Level | Konvu"
image: "https://konvu.com/images/social/ai-application-security.jpg"
author: "vinnyglennon"
captured_at: "2026-12-29T18:33:05Z"
capture_tool: "hn-digest"
hn_id: 51106982
score: 2
comments: 0
posted_at: "2026-12-29T17:32:53Z"
tags:
  - hacker-news
---

# AI Application Security Checklist: 59 Checks by Maturity Level – Konvu

- HN: [51106982](https://news.ycombinator.com/item?id=51106982)
- Source: [konvu.com](https://konvu.com/checklists/ai-application-security)
- Score: 2
- Comments: 0
- Posted: 2026-12-29T17:32:53Z

## Translation

Title: AI Application Security Checklist: 59 Checks by Maturity Level – Konvu
Article title: AI Application Security Checklist: 59 Checks by Maturity Level | Konvu
Description: An application security checklist for agentic AppSec. 59 checks across 6 categories and 3 maturity levels. From manual triage to autonomous response.

Article text:
Most of your backlog can't be exploited. Most of your backlog can't be exploited. Konvu proves which findings can, then ships the fix. Try it → Book a demo
The code you ship Pull request reviews The vulnerabilities others find Triage and prioritization Remediation Company About Konvu Careers Security Press Legal Resources Documentation Integrations Blog Case studies Tool comparisons ROI calculator Datasheets Konvu overview Checklists AI AppSec CRA readiness Log in Book a demo Start The AI Application Security Checklist
Time-to-exploit has collapsed from years to hours, and rogue agents are on the loose. The annual pentest, the bounty queue, the scanner backlog: all built for human speed. This is the working checklist for AI application security: how to evolve your AppSec program into an agentic loop.
59 checks, sorted into three maturity levels by who does the work: Reactive (humans), Automated (machines, humans approve), and Autonomous (machines, humans handle exceptions). Each level includes everything from the earlier levels, so you see both where you stand and what comes next.
Most programs today are not even at Reactive yet, and that is the starting line, not a judgment. Pick the level that matches your program today, and use the checklist to turn the shift to machine-speed exploitation into controls your team can run.
This list has opinions, and the occasional swear word. Both are on purpose 🙈
Happy Patchmageddon/Vulnpocalypse 🤙
Download the PDF Jump to checklist Free checklist. PDF download requires email.
Filter the checklist by how much of your loop still depends on humans.
Move through the loop: know your assets, find what matters, prioritize, fix, contain, and govern.
Download the PDF or share a link that preserves the controls you have checked.
Download the PDF Email required. No spam.
Run the checklist in Claude Code or Codex locally.
AI application security is a progression. Higher levels include the items from earlier levels.
Humans do the work. Tools find and report, people interpret every finding, decide what matters, and push fixes through a queue. Most programs are not here yet.
Machines do the work, humans approve it. Agents review code, collect evidence, validate exploitability, and draft fixes. People decide what ships.
The system acts on its own inside bounds humans set. Priorities update themselves, proven fixes merge, containment fires at machine speed. People handle the exceptions.
Map your crown jewels, not the whole estate
You were not keeping a perfect asset inventory before Mythos, so stop even trying. List the systems whose compromise would actually disrupt the business.
Generate and refresh SBOMs for all production services
A current SBOM is the difference between a 2-hour and a 2-week patch decision.
Track source-control, package, and artifact provenance
Know where every line of production code and every dependency came from.
Inventory AI agents in your environment
Coding agents and MCP servers are a new asset class with their own vulnerability surface.
Inventory business-built apps and agent-generated automations
Non-engineers can now ship working software. That surface still needs to enter the vulnerability loop.
Track the vendors that can reach your code, pipeline, and identity
Your IdP, source host, CI, cloud, and AI coding tools are each one vendor breach away from being your breach.
Remove or isolate unsupported software
End-of-life runtimes and abandoned services create findings no scanner can fix for you.
Use agents to enumerate shadow assets weekly
Asset discovery is a job that runs forever. Give it to a machine.
Contain assets that fail to identify themselves
An unclaimed asset that touches anything sensitive gets contained until someone claims it. The inert rest gets tagged and watched.
Find what matters continuously
Scanners are still the cheapest way to find vulns, and attackers run them too. Run SCA, SAST, and secrets where it matters.
Run a coordinated vulnerability disclosure program
Outside researchers now burn their own tokens finding your bugs. Keep the channel open; automate the reading.
Find the authorization bugs scanners miss
Nothing crashes, no CVE fires. Scanners can't see these bugs, and coding agents keep writing them.
Split pentesting between AI and humans
AI pentests take the cadence; humans take the targeted hard parts. Both are tests of whether your pipeline holds, not paperwork.
Rebuild test environments on demand
Every safe attack, reproduction, and fix test needs a realistic target. Regenerate it from code instead of babysitting a mirror that drifts.
Add AI security review to every risky PR
PR review is the cheapest place to stop newly introduced security bugs.
Know what wrote the code, and review it with something else
Provenance is a security signal. The prompter does not approve the change, and the model that wrote the diff does not review it.
Turn every confirmed bug into a variant hunt
Confirmed findings are targeting data. Seed a harness with them and read the whole system for the bug class.
Simulate attacker paths against controlled environments
Bugs are inputs. Simulation shows what an attacker reaches with them, and which controls stand in the way.
Keep a map of what your discovery loop does not cover
An uncovered asset should be a decision, not a surprise. Know where your scanners never looked.
Test your agents for prompt injection and tool poisoning
Your agents read text that attackers write. Nothing in your scanner stack tests what that text can make them do.
Secure the AI features you ship to customers
Your product's chatbots and AI assistants act on user input, including whatever an attacker types. App scanners were not built to test that.
Fold every adversarial test into one standing loop
Adversarial testing runs continuously instead of in scheduled bursts. Every suspected exploit reproduces itself in a sandbox, feeds the fix path, and sharpens the next run.
Sort the queue with data you can get for free
Four columns you can fill today, crown jewel, internet-facing, CISA KEV, and automatable exploit.
Deduplicate and cluster findings across scanners
Five scanners reporting the same bug as five findings is five times the work, not five times the signal.
Rank findings by what's exploitable in your code
CVSS scores the bug, not your bug. Analyze the code to see what is actually exploitable, and most of the queue is not.
Reproduce the exploit in a sandbox
Exploitability analysis clears most of the backlog, but the rest is still too much for a developer.
Prioritize on blast radius and business context
A proven bug on your billing service outranks the same bug on a dev sandbox. Score each finding by blast radius and what is at stake.
Re-prioritize automatically when exploitability changes
A finding you dismissed turns exploitable the day a developer changes a config or a line of code.
Tie fix speed to exposure, not calendar policy
Your policy says 90 days. The exploit PoC dropped on day two. Guess who wins that race.
Pre-stage deploy capacity for surge patching
A patch you cannot deploy is not a patch.
Automate dependency upgrades behind a cooldown
Both "update everything" and "trust no new package" are right. Now what?
Use temporary controls when the real fix cannot land fast enough
The choice is not only patch now or wait. Buy time when the vulnerable path is exposed.
Make the secure path the default path
Golden templates, hardened images, safe-by-default libraries. Agents make most of the choices now, so the defaults have to live where agents look.
Adopt base images and libraries someone else keeps patched
Most container CVEs come from the base image, and the libraries are next. Swap them for builds that ship patched, and know the trade-offs.
Minimize software footprint to shrink the patch surface
The fastest patch is the one you do not have to ship because the code is gone.
Route findings to a single owning team automatically
Agents write the fix. Ownership decides who reviews the risky ones, and the trivial ones merge without a human.
Generate fix PRs with an agent for fixable classes of bugs
Many vulnerabilities have a known shape and a known fix. Have an agent draft the PR.
Verify the fix is running in production
A patch merged in Git is not a patch verified in production.
Auto-merge safe fixes once the proof is there
When every automated check agrees a fix is safe, a human merging it adds only latency.
Let an agent land the breaking upgrades
The upgrades you defer are the ones that break your build, which is also why you are still on the vulnerable version. Hand those to an agent.
Limit blast radius at the network layer
The rare controls that work on a vuln you haven't patched yet. A popped service can't phone home, and it can't reach anything worth stealing.
Protect every identity that can control the loop
As the loop automates, the identities that can approve, deploy, or override it become the target, and more of them are agents, not people.
Pre-authorize containment actions with clear blast-radius limits
Asking for permission to contain costs minutes you no longer have.
Deploy canaries and honey tokens across your estate
Deception is one of the few detections that fires on intent, not signature.
Use short-lived, scoped credentials by default
A leaked long-lived secret is a permanent breach. A leaked short-lived one is a bad hour.
Harden the CI/CD pipeline your agents ship through
Every agent PR, auto-merge, and deploy rides your CI/CD. A compromised pipeline hands an attacker the same reach your automation has.
Treat agents as privileged principals
A coding agent with repo access and prod credentials is an actor in your environment. Bound what it can reach, and log what it does.
Automate containment for the obvious moves
Human-paced containment cannot match machine-paced attacks. Automate the obvious moves.
Measure how fast your loop closes findings
Track time-to-validate, time-to-remediate, and total exposure backlog. A backlog count alone does not tell you whether you can keep up with machine-speed exploitation.
Run a CVE-surge fire drill, not a tabletop
Pick ten live findings, put a clock on the team, and find out where the loop breaks under load.
Treat every externally found vulnerability as a loop failure
You track the false positives your pipeline produces. Nobody tracks the bugs it never saw.
Write the promotion rules for autonomy
"Start narrow, expand from evidence" is a slogan until the criteria are written down. Define how a task graduates to autonomous, and what demotes it.
Keep a reproducible evidence trail for every triage decision
"We used AI" is not an audit defense. Every verdict needs a record an engineer and a regulator can both replay.
Verify automated verdicts before trusting them at volume
At machine volume, one model's blind spot becomes a category of findings you've closed as safe. Grade the reasoning and get a second opinion before you trust the verdict.
Write the contract between your agents and engineering's
Security's agents find, triage, and verify. Engineering's agents fix. The boundary between them needs a contract.
Put agent guardrails in the pull request
Agents open pull requests across your whole codebase now. The PR is where you set what they can change alone and what a human has to see first.
Keep a model you control for the work hosted ones refuse
Your security agents run on hosted models that can refuse work for "safety" reasons. Keep one you control for when they do.
Put kill switches around autonomous agents
Agents can move faster than humans can review. Give the system a way to stop them.
Run vulnerability management as a continuous control loop
A standing function runs vulnerability management as a control loop, where AI proposes and deterministic gates decide.
Time-to-exploit collapsed. Konvu turns your AppSec program into an agentic loop.
Machine-speed attacks do not wait for human-speed triage. Konvu is a team of AI security agents that plugs

[truncated]

## Original Extract

An application security checklist for agentic AppSec. 59 checks across 6 categories and 3 maturity levels. From manual triage to autonomous response.

Most of your backlog can't be exploited. Most of your backlog can't be exploited. Konvu proves which findings can, then ships the fix. Try it → Book a demo
The code you ship Pull request reviews The vulnerabilities others find Triage and prioritization Remediation Company About Konvu Careers Security Press Legal Resources Documentation Integrations Blog Case studies Tool comparisons ROI calculator Datasheets Konvu overview Checklists AI AppSec CRA readiness Log in Book a demo Start The AI Application Security Checklist
Time-to-exploit has collapsed from years to hours, and rogue agents are on the loose. The annual pentest, the bounty queue, the scanner backlog: all built for human speed. This is the working checklist for AI application security: how to evolve your AppSec program into an agentic loop.
59 checks, sorted into three maturity levels by who does the work: Reactive (humans), Automated (machines, humans approve), and Autonomous (machines, humans handle exceptions). Each level includes everything from the earlier levels, so you see both where you stand and what comes next.
Most programs today are not even at Reactive yet, and that is the starting line, not a judgment. Pick the level that matches your program today, and use the checklist to turn the shift to machine-speed exploitation into controls your team can run.
This list has opinions, and the occasional swear word. Both are on purpose 🙈
Happy Patchmageddon/Vulnpocalypse 🤙
Download the PDF Jump to checklist Free checklist. PDF download requires email.
Filter the checklist by how much of your loop still depends on humans.
Move through the loop: know your assets, find what matters, prioritize, fix, contain, and govern.
Download the PDF or share a link that preserves the controls you have checked.
Download the PDF Email required. No spam.
Run the checklist in Claude Code or Codex locally.
AI application security is a progression. Higher levels include the items from earlier levels.
Humans do the work. Tools find and report, people interpret every finding, decide what matters, and push fixes through a queue. Most programs are not here yet.
Machines do the work, humans approve it. Agents review code, collect evidence, validate exploitability, and draft fixes. People decide what ships.
The system acts on its own inside bounds humans set. Priorities update themselves, proven fixes merge, containment fires at machine speed. People handle the exceptions.
Map your crown jewels, not the whole estate
You were not keeping a perfect asset inventory before Mythos, so stop even trying. List the systems whose compromise would actually disrupt the business.
Generate and refresh SBOMs for all production services
A current SBOM is the difference between a 2-hour and a 2-week patch decision.
Track source-control, package, and artifact provenance
Know where every line of production code and every dependency came from.
Inventory AI agents in your environment
Coding agents and MCP servers are a new asset class with their own vulnerability surface.
Inventory business-built apps and agent-generated automations
Non-engineers can now ship working software. That surface still needs to enter the vulnerability loop.
Track the vendors that can reach your code, pipeline, and identity
Your IdP, source host, CI, cloud, and AI coding tools are each one vendor breach away from being your breach.
Remove or isolate unsupported software
End-of-life runtimes and abandoned services create findings no scanner can fix for you.
Use agents to enumerate shadow assets weekly
Asset discovery is a job that runs forever. Give it to a machine.
Contain assets that fail to identify themselves
An unclaimed asset that touches anything sensitive gets contained until someone claims it. The inert rest gets tagged and watched.
Find what matters continuously
Scanners are still the cheapest way to find vulns, and attackers run them too. Run SCA, SAST, and secrets where it matters.
Run a coordinated vulnerability disclosure program
Outside researchers now burn their own tokens finding your bugs. Keep the channel open; automate the reading.
Find the authorization bugs scanners miss
Nothing crashes, no CVE fires. Scanners can't see these bugs, and coding agents keep writing them.
Split pentesting between AI and humans
AI pentests take the cadence; humans take the targeted hard parts. Both are tests of whether your pipeline holds, not paperwork.
Rebuild test environments on demand
Every safe attack, reproduction, and fix test needs a realistic target. Regenerate it from code instead of babysitting a mirror that drifts.
Add AI security review to every risky PR
PR review is the cheapest place to stop newly introduced security bugs.
Know what wrote the code, and review it with something else
Provenance is a security signal. The prompter does not approve the change, and the model that wrote the diff does not review it.
Turn every confirmed bug into a variant hunt
Confirmed findings are targeting data. Seed a harness with them and read the whole system for the bug class.
Simulate attacker paths against controlled environments
Bugs are inputs. Simulation shows what an attacker reaches with them, and which controls stand in the way.
Keep a map of what your discovery loop does not cover
An uncovered asset should be a decision, not a surprise. Know where your scanners never looked.
Test your agents for prompt injection and tool poisoning
Your agents read text that attackers write. Nothing in your scanner stack tests what that text can make them do.
Secure the AI features you ship to customers
Your product's chatbots and AI assistants act on user input, including whatever an attacker types. App scanners were not built to test that.
Fold every adversarial test into one standing loop
Adversarial testing runs continuously instead of in scheduled bursts. Every suspected exploit reproduces itself in a sandbox, feeds the fix path, and sharpens the next run.
Sort the queue with data you can get for free
Four columns you can fill today, crown jewel, internet-facing, CISA KEV, and automatable exploit.
Deduplicate and cluster findings across scanners
Five scanners reporting the same bug as five findings is five times the work, not five times the signal.
Rank findings by what's exploitable in your code
CVSS scores the bug, not your bug. Analyze the code to see what is actually exploitable, and most of the queue is not.
Reproduce the exploit in a sandbox
Exploitability analysis clears most of the backlog, but the rest is still too much for a developer.
Prioritize on blast radius and business context
A proven bug on your billing service outranks the same bug on a dev sandbox. Score each finding by blast radius and what is at stake.
Re-prioritize automatically when exploitability changes
A finding you dismissed turns exploitable the day a developer changes a config or a line of code.
Tie fix speed to exposure, not calendar policy
Your policy says 90 days. The exploit PoC dropped on day two. Guess who wins that race.
Pre-stage deploy capacity for surge patching
A patch you cannot deploy is not a patch.
Automate dependency upgrades behind a cooldown
Both "update everything" and "trust no new package" are right. Now what?
Use temporary controls when the real fix cannot land fast enough
The choice is not only patch now or wait. Buy time when the vulnerable path is exposed.
Make the secure path the default path
Golden templates, hardened images, safe-by-default libraries. Agents make most of the choices now, so the defaults have to live where agents look.
Adopt base images and libraries someone else keeps patched
Most container CVEs come from the base image, and the libraries are next. Swap them for builds that ship patched, and know the trade-offs.
Minimize software footprint to shrink the patch surface
The fastest patch is the one you do not have to ship because the code is gone.
Route findings to a single owning team automatically
Agents write the fix. Ownership decides who reviews the risky ones, and the trivial ones merge without a human.
Generate fix PRs with an agent for fixable classes of bugs
Many vulnerabilities have a known shape and a known fix. Have an agent draft the PR.
Verify the fix is running in production
A patch merged in Git is not a patch verified in production.
Auto-merge safe fixes once the proof is there
When every automated check agrees a fix is safe, a human merging it adds only latency.
Let an agent land the breaking upgrades
The upgrades you defer are the ones that break your build, which is also why you are still on the vulnerable version. Hand those to an agent.
Limit blast radius at the network layer
The rare controls that work on a vuln you haven't patched yet. A popped service can't phone home, and it can't reach anything worth stealing.
Protect every identity that can control the loop
As the loop automates, the identities that can approve, deploy, or override it become the target, and more of them are agents, not people.
Pre-authorize containment actions with clear blast-radius limits
Asking for permission to contain costs minutes you no longer have.
Deploy canaries and honey tokens across your estate
Deception is one of the few detections that fires on intent, not signature.
Use short-lived, scoped credentials by default
A leaked long-lived secret is a permanent breach. A leaked short-lived one is a bad hour.
Harden the CI/CD pipeline your agents ship through
Every agent PR, auto-merge, and deploy rides your CI/CD. A compromised pipeline hands an attacker the same reach your automation has.
Treat agents as privileged principals
A coding agent with repo access and prod credentials is an actor in your environment. Bound what it can reach, and log what it does.
Automate containment for the obvious moves
Human-paced containment cannot match machine-paced attacks. Automate the obvious moves.
Measure how fast your loop closes findings
Track time-to-validate, time-to-remediate, and total exposure backlog. A backlog count alone does not tell you whether you can keep up with machine-speed exploitation.
Run a CVE-surge fire drill, not a tabletop
Pick ten live findings, put a clock on the team, and find out where the loop breaks under load.
Treat every externally found vulnerability as a loop failure
You track the false positives your pipeline produces. Nobody tracks the bugs it never saw.
Write the promotion rules for autonomy
"Start narrow, expand from evidence" is a slogan until the criteria are written down. Define how a task graduates to autonomous, and what demotes it.
Keep a reproducible evidence trail for every triage decision
"We used AI" is not an audit defense. Every verdict needs a record an engineer and a regulator can both replay.
Verify automated verdicts before trusting them at volume
At machine volume, one model's blind spot becomes a category of findings you've closed as safe. Grade the reasoning and get a second opinion before you trust the verdict.
Write the contract between your agents and engineering's
Security's agents find, triage, and verify. Engineering's agents fix. The boundary between them needs a contract.
Put agent guardrails in the pull request
Agents open pull requests across your whole codebase now. The PR is where you set what they can change alone and what a human has to see first.
Keep a model you control for the work hosted ones refuse
Your security agents run on hosted models that can refuse work for "safety" reasons. Keep one you control for when they do.
Put kill switches around autonomous agents
Agents can move faster than humans can review. Give the system a way to stop them.
Run vulnerability management as a continuous control loop
A standing function runs vulnerability management as a control loop, where AI proposes and deterministic gates decide.
Time-to-exploit collapsed. Konvu turns your AppSec program into an agentic loop.
Machine-speed attacks do not wait for human-speed triage. Konvu is a team of AI security agents that plugs

[truncated]
