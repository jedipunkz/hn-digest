---
source: "https://pipelai.dev/"
hn_url: "https://news.ycombinator.com/item?id=51124617"
title: "Show HN: Pipelai – agentic CI/CD, from containers to full virtual machines"
article_title: "pipelai: the agentic CI/CD platform, from containers to full VMs"
image: "https://pipelai.dev/og.png"
author: "davutmugar"
captured_at: "2026-12-30T21:50:23Z"
capture_tool: "hn-digest"
hn_id: 51124617
score: 1
comments: 0
posted_at: "2026-12-30T21:26:24Z"
tags:
  - hacker-news
---

# Show HN: Pipelai – agentic CI/CD, from containers to full virtual machines

- HN: [51124617](https://news.ycombinator.com/item?id=51124617)
- Source: [pipelai.dev](https://pipelai.dev/)
- Score: 1
- Comments: 0
- Posted: 2026-12-30T21:26:24Z

## Translation

Title: Show HN: Pipelai – agentic CI/CD, from containers to full virtual machines
Article title: pipelai: the agentic CI/CD platform, from containers to full VMs
Description: pipelai is the agentic CI/CD platform, from containers to full virtual machines: builds, tests and signed releases in one place, on fresh VMs with their own firmware and networks, driven by your AI agents and your team.

Article text:
pipelai
Approach
See it
Features
Scale and security
Support
Pricing
Live
Developers
Sign in
Agentic CI/CD
The agentic CI/CD platform, from containers to full virtual machines
Builds, tests and signed releases for everything you make, in one place: light jobs in a small VM (LXC containers on request), boot, install and network tests on whole VMs with their own firmware and networks. Driven by your AI agents and your team.
Watch the lab live · For developers
AI agents write code faster than labs can test it
More of everything. Many commits and releases a day, from many agents at once.
Tests can’t shrink. Builds, unit tests and complete tests on real machines are what make agent code safe to ship.
Patchwork doesn’t scale. A container CI, a hand-built VM lab, build hosts, release scripts and a signing box: slow, costly and noisy, so tests get skipped.
From an account to a green run, with your agent at the keyboard
A person does the first three steps once: the account, the API token, the prompt. From then on the agent writes the tests, pushes, reads the verdict and fixes what failed, and pipelai gives every try fresh machines.
1 Your account Sign in to the portal; your organization and project are ready.
2 An API token Create it in the portal: write access, an expiry. Shown once.
3 Into the token file Where the CLI reads it. The agent uses it, never sees it in chat.
4 The prompt Paste the agent prompt from the guide; it reads the docs first.
5 pipelai.yaml The agent describes VMs, networks and scenarios, and validates.
6 Push Every scenario gets fresh VMs and its own network, on any host.
7 Verdict, fix, rerun Whose side, which check, the lines that matter. Rerun only what failed.
The prompt, the docs and every command: the agent prompt , pipelai for agents , the CLI manual .
Massive testing, without the massive bill
VMs in seconds, dozens of scenarios at once, longest first, and reruns of only what failed. Agents get a verdict while the change is fresh.
Your own hardware, packed to its safe limits and cleaned up after every run. No idle VMs, no cloud bill per test minute.
Real VMs, real firmware, real networks, whole scenarios. Every run pinned to a commit; zero failures or it doesn’t ship.
CI/CD where every test gets fresh machines
The unit of work is a scenario: a set of virtual machines on their own networks, plus the test that drives them. A pipeline is scenarios, grouped into stages and gated on the result.
A push, a release or a click. The commit is pinned before anything starts; the tests come from it.
The scenarios that matter most, in minutes, on every change.
Every scenario, every variant: firmwares, editions, upgrades from the last release.
Zero failures, or it does not ship. The release says so for itself.
Nothing is shared between tests: no leftovers, no flaky neighbours.
Nothing is kept after a test, except its results and evidence.
Nothing is guessed: every step, check, disk and second is recorded.
A real full stage, as the portal shows it
One run of a firmware product’s full stage: thirty-odd scenarios on fresh VMs, side by side. The run page says what each scenario did, and where every minute went.
One platform, containers to whole machines
Everything container CI does, and whole machines too
Container CI is good at builds and cloud-native services, but a container shares its host’s kernel and network, so the tests that need a real machine end up in a lab of their own, next to build hosts and release scripts. pipelai runs all of it in one platform: builds and unit tests, and desktop and mobile apps, appliances and whole operating systems on machines with their own firmware, boot, kernel, screen and network cards.
Kubernetes can run VMs through add-ons such as KubeVirt, but that is a platform project of its own. pipelai uses Proxmox directly.
Linked clones, checkpoints and a lab that never waits on itself
Copies the whole disk for every VM. Minutes per VM, and storage fills up long before the hosts are busy.
Shares the template’s disk; each VM stores only what it changes. Seconds per VM, so memory, not disk, sets how many run at once.
Checkpoints: a shared beginning, such as installing the image, runs once per run; every scenario that needs it starts from a clone of the result.
Runner templates and cache: your tools are built into the runner once, and what your scripts make once (toolchains, test keys) is kept per project.
Longest first, many at once: scenarios are ordered by their last duration, so a stage takes about as long as its longest scenario.
Templates pruned: old runner templates and old release images go by themselves; the newest releases stay for upgrade tests.
Everything a test lab should do for you
Branches you name start the fast or the full stage on each new commit; a newer commit replaces the one still waiting.
Your build runs in a fresh VM, its outputs kept with a SHA256SUMS pipelai computes itself: no build host of your own. A new tag is built, signed with your own key, made a Gitea prerelease, tested in its fast and full stages, and published once it passed.
One scenario over its variants, BIOS and UEFI, editions, architectures, without writing each one out.
Install once; scenarios start where the checkpoint ended, disks and firmware state included. With keep: , later runs and other branches reuse it until its inputs change.
Patterns on every VM’s serial console: a kernel panic fails the test, a login prompt is timed from power-on.
Serial console, screen and web UI of every test VM, in the browser, while the scenario runs.
A failure can hold its VMs for a person or an agent to inspect, then continue or stop.
Only the failed scenarios, or only from the failed step, linked to the original run.
The Gradle home and Android SDK carry over from the last passing run; Go, npm, PyPI, Maven, Cargo, apt and Docker caches and a caching proxy sit in the lab.
runs explain says whose side a failure is, which checks are new or flaky, the first failed step and the lines that matter: cheap for an agent’s context.
Every VM’s peak memory and CPU is recorded; a scenario that books far more than it uses gets a suggested size, and projects fit checks a yaml before the push.
Firmware, CPU, NIC models and fixed MACs, extra disks, USB sticks plugged in mid-test, watchdogs, power cycles.
What ran where, on which disk, from which template
Each run keeps the list of its VMs: host, template, disks and storage, address and boot times. Variants and checkpoint clones show for what they are.
What 4,000 agent-driven runs taught us
pipelai tests its own releases and a dozen projects whose code is mostly written by AI agents: Go services, Android apps, appliance images, web portals. Since November that is more than 4,000 runs on our own Proxmox lab, and every lesson went back into the product.
Agents push all day, so verdicts must be short
Waiting prints a one-line digest, a failure prints its explanation, and each project page shows what its agents read, with the cheaper command next to it. Agents spend tokens on fixes, not on logs.
The lab’s failures must never cost the project
Every failure is labelled the lab’s or the project’s. The lab’s open an incident, are retried once by themselves and don’t count against the quota, so an agent never “fixes” code that wasn’t broken.
Tests start on slow storage, busy templates get fast copies and idle ones lose them, and background copies are capped so the production VMs sharing the hosts keep their disks.
Docker-heavy setups are kept as checkpoints across runs and branches; Android builds start from the last Gradle home and SDK. A change rebuilds only what it touches.
Test VMs have no swap. A VM short of memory fails at once with its peak in the report, instead of slowing every VM on the host for an hour, and its scenario gets a suggested size.
Balance by what hosts really do
Each VM goes where memory, CPU and disk allow, and the checkpoints a run needs are copied to every host, so a run is not tied to the server that saved them.
Scalable, robust and secure by design
Add a host, get more tests: placement weighs every host’s live memory and CPU load and every storage’s free space, and keeps templates and checkpoints on every host so no run is tied to one server.
Limits at every level: per host and storage, per user, per project, down to what a scenario asks for. A scenario starts when it fits under all of them, else it waits.
Many projects, one lab: each with its own quotas, including internet bandwidth, so no one team crowds out the rest.
Upgrades without stopping tests: a new pipelai takes over while the old one finishes its runs. Nobody waits for a maintenance window.
The lab’s fault or yours: every failure is labelled. When it is the lab’s, pipelai opens an incident and retries once by itself.
Nothing left behind: VMs, networks and saved states are removed at the end; a reaper catches anything a crash left.
Isolated machines: each scenario has its own VLANs and gateway; it cannot reach the lab, the hosts or other runs.
Internet by permission: admins give it to people, owners switch it on for their projects. Private ranges stay blocked.
Least privilege: a per-run SSH key and run token, secrets only to the runner that names them, Proxmox access only to pipelai’s own pool.
Support that shapes the product
A platform that grows with what you need to test
Test needs change with every product. pipelai’s support is built so a customer’s new requirement becomes a general feature of the lab, tested in pipelai’s own pipeline, usually within days.
Console watches, checkpoints, USB sticks plugged in mid-test, firmware settings, disk tools on a stopped VM, longer runs: all of them started as a customer’s question.
Support threads per project: from the portal, the CLI or an agent. Asked from a run, the thread carries the run’s context: version, outcome, timings, the last lines, with tokens scrubbed.
Failures sorted for you: lab-side problems (the lab’s network, a busy host, a VM that would not start) open an incident by themselves and are retried, so your team only sees its own.
Evidence first: serial logs from power-on, journals, DHCP logs and packet captures when a VM gets no address. Answers come from facts, not guesses.
Your data stays yours: support sees only the thread and your runs’ outlines. To look deeper, you grant access to one run, read-only, for hours or days, logged and revocable. Never your repository, never your secrets.
Fixes are features: general, documented and tested in pipelai’s own stages, never one customer’s special case. You hear “fixed in version x” in your thread.
A closed loop between your agents and the lab
An agent pushes a change or cuts a release.
pipelai runs every scenario on fresh VMs.
The agent gets the verdict, the reasons and the evidence.
…and reruns only what failed, until it’s clean.
Agents drive the lab; people set the rules
API tokens and one CLI for everything the portal does: start, wait, rerun, read results and evidence, open a VM’s web page, ask support. Exit code 0 means passed. The same functions as MCP tools, and Markdown docs written for agents.
Every run, step and check in one portal. Pause a failure and look inside the VM. Permissions, support access and tokens are given in the portal only, by people.
Teams building with agents, whatever they ship
Many sessions, many commits, one pipeline for all.
Builds, unit tests and signed releases, next to the tests that need a machine.
Boot, update, rollback and recovery on every release.
Network software and platforms
Real networks, VLANs and multi-VM setups, end to end.
Use cases in depth: CI/CD on Proxmox VE · testing OS images: boot, A/B updates, power cuts · CI for AI coding agents · pipelai in Claude Code · the MCP server
Your lab, your code, your data
pipelai runs on your own Proxmox hosts next to your own Git server, where images, logs and results never leave your network. Or start on our hosted lab at app.pipelai.dev, with plans from a free tri

[truncated]

## Original Extract

pipelai is the agentic CI/CD platform, from containers to full virtual machines: builds, tests and signed releases in one place, on fresh VMs with their own firmware and networks, driven by your AI agents and your team.

pipelai
Approach
See it
Features
Scale and security
Support
Pricing
Live
Developers
Sign in
Agentic CI/CD
The agentic CI/CD platform, from containers to full virtual machines
Builds, tests and signed releases for everything you make, in one place: light jobs in a small VM (LXC containers on request), boot, install and network tests on whole VMs with their own firmware and networks. Driven by your AI agents and your team.
Watch the lab live · For developers
AI agents write code faster than labs can test it
More of everything. Many commits and releases a day, from many agents at once.
Tests can’t shrink. Builds, unit tests and complete tests on real machines are what make agent code safe to ship.
Patchwork doesn’t scale. A container CI, a hand-built VM lab, build hosts, release scripts and a signing box: slow, costly and noisy, so tests get skipped.
From an account to a green run, with your agent at the keyboard
A person does the first three steps once: the account, the API token, the prompt. From then on the agent writes the tests, pushes, reads the verdict and fixes what failed, and pipelai gives every try fresh machines.
1 Your account Sign in to the portal; your organization and project are ready.
2 An API token Create it in the portal: write access, an expiry. Shown once.
3 Into the token file Where the CLI reads it. The agent uses it, never sees it in chat.
4 The prompt Paste the agent prompt from the guide; it reads the docs first.
5 pipelai.yaml The agent describes VMs, networks and scenarios, and validates.
6 Push Every scenario gets fresh VMs and its own network, on any host.
7 Verdict, fix, rerun Whose side, which check, the lines that matter. Rerun only what failed.
The prompt, the docs and every command: the agent prompt , pipelai for agents , the CLI manual .
Massive testing, without the massive bill
VMs in seconds, dozens of scenarios at once, longest first, and reruns of only what failed. Agents get a verdict while the change is fresh.
Your own hardware, packed to its safe limits and cleaned up after every run. No idle VMs, no cloud bill per test minute.
Real VMs, real firmware, real networks, whole scenarios. Every run pinned to a commit; zero failures or it doesn’t ship.
CI/CD where every test gets fresh machines
The unit of work is a scenario: a set of virtual machines on their own networks, plus the test that drives them. A pipeline is scenarios, grouped into stages and gated on the result.
A push, a release or a click. The commit is pinned before anything starts; the tests come from it.
The scenarios that matter most, in minutes, on every change.
Every scenario, every variant: firmwares, editions, upgrades from the last release.
Zero failures, or it does not ship. The release says so for itself.
Nothing is shared between tests: no leftovers, no flaky neighbours.
Nothing is kept after a test, except its results and evidence.
Nothing is guessed: every step, check, disk and second is recorded.
A real full stage, as the portal shows it
One run of a firmware product’s full stage: thirty-odd scenarios on fresh VMs, side by side. The run page says what each scenario did, and where every minute went.
One platform, containers to whole machines
Everything container CI does, and whole machines too
Container CI is good at builds and cloud-native services, but a container shares its host’s kernel and network, so the tests that need a real machine end up in a lab of their own, next to build hosts and release scripts. pipelai runs all of it in one platform: builds and unit tests, and desktop and mobile apps, appliances and whole operating systems on machines with their own firmware, boot, kernel, screen and network cards.
Kubernetes can run VMs through add-ons such as KubeVirt, but that is a platform project of its own. pipelai uses Proxmox directly.
Linked clones, checkpoints and a lab that never waits on itself
Copies the whole disk for every VM. Minutes per VM, and storage fills up long before the hosts are busy.
Shares the template’s disk; each VM stores only what it changes. Seconds per VM, so memory, not disk, sets how many run at once.
Checkpoints: a shared beginning, such as installing the image, runs once per run; every scenario that needs it starts from a clone of the result.
Runner templates and cache: your tools are built into the runner once, and what your scripts make once (toolchains, test keys) is kept per project.
Longest first, many at once: scenarios are ordered by their last duration, so a stage takes about as long as its longest scenario.
Templates pruned: old runner templates and old release images go by themselves; the newest releases stay for upgrade tests.
Everything a test lab should do for you
Branches you name start the fast or the full stage on each new commit; a newer commit replaces the one still waiting.
Your build runs in a fresh VM, its outputs kept with a SHA256SUMS pipelai computes itself: no build host of your own. A new tag is built, signed with your own key, made a Gitea prerelease, tested in its fast and full stages, and published once it passed.
One scenario over its variants, BIOS and UEFI, editions, architectures, without writing each one out.
Install once; scenarios start where the checkpoint ended, disks and firmware state included. With keep: , later runs and other branches reuse it until its inputs change.
Patterns on every VM’s serial console: a kernel panic fails the test, a login prompt is timed from power-on.
Serial console, screen and web UI of every test VM, in the browser, while the scenario runs.
A failure can hold its VMs for a person or an agent to inspect, then continue or stop.
Only the failed scenarios, or only from the failed step, linked to the original run.
The Gradle home and Android SDK carry over from the last passing run; Go, npm, PyPI, Maven, Cargo, apt and Docker caches and a caching proxy sit in the lab.
runs explain says whose side a failure is, which checks are new or flaky, the first failed step and the lines that matter: cheap for an agent’s context.
Every VM’s peak memory and CPU is recorded; a scenario that books far more than it uses gets a suggested size, and projects fit checks a yaml before the push.
Firmware, CPU, NIC models and fixed MACs, extra disks, USB sticks plugged in mid-test, watchdogs, power cycles.
What ran where, on which disk, from which template
Each run keeps the list of its VMs: host, template, disks and storage, address and boot times. Variants and checkpoint clones show for what they are.
What 4,000 agent-driven runs taught us
pipelai tests its own releases and a dozen projects whose code is mostly written by AI agents: Go services, Android apps, appliance images, web portals. Since November that is more than 4,000 runs on our own Proxmox lab, and every lesson went back into the product.
Agents push all day, so verdicts must be short
Waiting prints a one-line digest, a failure prints its explanation, and each project page shows what its agents read, with the cheaper command next to it. Agents spend tokens on fixes, not on logs.
The lab’s failures must never cost the project
Every failure is labelled the lab’s or the project’s. The lab’s open an incident, are retried once by themselves and don’t count against the quota, so an agent never “fixes” code that wasn’t broken.
Tests start on slow storage, busy templates get fast copies and idle ones lose them, and background copies are capped so the production VMs sharing the hosts keep their disks.
Docker-heavy setups are kept as checkpoints across runs and branches; Android builds start from the last Gradle home and SDK. A change rebuilds only what it touches.
Test VMs have no swap. A VM short of memory fails at once with its peak in the report, instead of slowing every VM on the host for an hour, and its scenario gets a suggested size.
Balance by what hosts really do
Each VM goes where memory, CPU and disk allow, and the checkpoints a run needs are copied to every host, so a run is not tied to the server that saved them.
Scalable, robust and secure by design
Add a host, get more tests: placement weighs every host’s live memory and CPU load and every storage’s free space, and keeps templates and checkpoints on every host so no run is tied to one server.
Limits at every level: per host and storage, per user, per project, down to what a scenario asks for. A scenario starts when it fits under all of them, else it waits.
Many projects, one lab: each with its own quotas, including internet bandwidth, so no one team crowds out the rest.
Upgrades without stopping tests: a new pipelai takes over while the old one finishes its runs. Nobody waits for a maintenance window.
The lab’s fault or yours: every failure is labelled. When it is the lab’s, pipelai opens an incident and retries once by itself.
Nothing left behind: VMs, networks and saved states are removed at the end; a reaper catches anything a crash left.
Isolated machines: each scenario has its own VLANs and gateway; it cannot reach the lab, the hosts or other runs.
Internet by permission: admins give it to people, owners switch it on for their projects. Private ranges stay blocked.
Least privilege: a per-run SSH key and run token, secrets only to the runner that names them, Proxmox access only to pipelai’s own pool.
Support that shapes the product
A platform that grows with what you need to test
Test needs change with every product. pipelai’s support is built so a customer’s new requirement becomes a general feature of the lab, tested in pipelai’s own pipeline, usually within days.
Console watches, checkpoints, USB sticks plugged in mid-test, firmware settings, disk tools on a stopped VM, longer runs: all of them started as a customer’s question.
Support threads per project: from the portal, the CLI or an agent. Asked from a run, the thread carries the run’s context: version, outcome, timings, the last lines, with tokens scrubbed.
Failures sorted for you: lab-side problems (the lab’s network, a busy host, a VM that would not start) open an incident by themselves and are retried, so your team only sees its own.
Evidence first: serial logs from power-on, journals, DHCP logs and packet captures when a VM gets no address. Answers come from facts, not guesses.
Your data stays yours: support sees only the thread and your runs’ outlines. To look deeper, you grant access to one run, read-only, for hours or days, logged and revocable. Never your repository, never your secrets.
Fixes are features: general, documented and tested in pipelai’s own stages, never one customer’s special case. You hear “fixed in version x” in your thread.
A closed loop between your agents and the lab
An agent pushes a change or cuts a release.
pipelai runs every scenario on fresh VMs.
The agent gets the verdict, the reasons and the evidence.
…and reruns only what failed, until it’s clean.
Agents drive the lab; people set the rules
API tokens and one CLI for everything the portal does: start, wait, rerun, read results and evidence, open a VM’s web page, ask support. Exit code 0 means passed. The same functions as MCP tools, and Markdown docs written for agents.
Every run, step and check in one portal. Pause a failure and look inside the VM. Permissions, support access and tokens are given in the portal only, by people.
Teams building with agents, whatever they ship
Many sessions, many commits, one pipeline for all.
Builds, unit tests and signed releases, next to the tests that need a machine.
Boot, update, rollback and recovery on every release.
Network software and platforms
Real networks, VLANs and multi-VM setups, end to end.
Use cases in depth: CI/CD on Proxmox VE · testing OS images: boot, A/B updates, power cuts · CI for AI coding agents · pipelai in Claude Code · the MCP server
Your lab, your code, your data
pipelai runs on your own Proxmox hosts next to your own Git server, where images, logs and results never leave your network. Or start on our hosted lab at app.pipelai.dev, with plans from a free tri

[truncated]
