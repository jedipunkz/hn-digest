---
source: "https://github.com/0xSufi/lab-control"
hn_url: "https://news.ycombinator.com/item?id=50958758"
title: "A network-operations console for a homelab that serves LLMs"
article_title: "GitHub - 0xSufi/lab-control: A network-operations console for a homelab that serves LLMs · GitHub"
image: "https://opengraph.githubassets.com/44caa5868f9c35ca0c25d9d4de13ac20c4da4d03f367bde5a6e44dbbc328ddba/0xSufi/lab-control"
author: "binyu"
captured_at: "2026-12-18T23:23:06Z"
capture_tool: "hn-digest"
hn_id: 50958758
score: 2
comments: 0
posted_at: "2026-12-18T23:11:51Z"
tags:
  - hacker-news
---

# A network-operations console for a homelab that serves LLMs

- HN: [50958758](https://news.ycombinator.com/item?id=50958758)
- Source: [github.com](https://github.com/0xSufi/lab-control)
- Score: 2
- Comments: 0
- Posted: 2026-12-18T23:11:51Z

## Translation

Title: A network-operations console for a homelab that serves LLMs
Article title: GitHub - 0xSufi/lab-control: A network-operations console for a homelab that serves LLMs · GitHub
Description: A network-operations console for a homelab that serves LLMs - 0xSufi/lab-control

Article text:
GitHub - 0xSufi/lab-control: A network-operations console for a homelab that serves LLMs · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
0xSufi
lab-control Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A network-operations console for a homelab that serves LLMs
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
11 Commits 11 Commits Folders and files
docs docs web web .gitignore .gitignore .mcp.json .mcp.json README.md README.md agent.py agent.py gateway.py gateway.py lab.json lab.json labctl.py labctl.py labctl_mcp.py labctl_mcp.py run.sh run.sh View all files Repository files navigation
A network-operations console for a homelab that serves LLMs.
See every machine, drag a model onto a node to serve it, and route requests across the lab.
Python standard library · plain HTML/CSS/JS · no build step · nothing installed on the nodes
./run.sh # → http://localhost:7700
Requirements: Python 3.9+ on the machine that runs the console, and ssh access to the other nodes. The
console pipes a small telemetry agent to each node over SSH; nothing is installed there except files under
~/.labctl (engine units, specs, logs) and, when you ask for them, runtime builds and transferred weights
in the directories named in lab.json .
Shows the hardware. CPU per thread, memory, GPUs (VRAM, load, temperature, power), disks and network
for every node, once a second, with alerts for what needs attention.
Serves models by drag and drop. Four runtimes: llama.cpp, ds4 (the 0xSufi/ds4 fork), Strata and Jev.
Weights and runtimes are copied or built on the target node when it lacks them.
Balances requests. One OpenAI-compatible endpoint in front of every engine, with failover.
Goes deep where it matters. Decks for compute (fleet load, power, every running task), storage
(drive health, volumes, live I/O) and network (what each link can do and what it actually delivers).
Works from an agent too. An MCP server gives Claude Code and other agents the same controls.
Drag a card from the armory onto a node. The deploy order shows whether the model fits, what has to be
copied first, and the exact command that will run:
Engines that were started outside the console (for example a system llama-server.service ) show up as
EXTERNAL : you can inspect, restart or stop them, but they are not adopted.
COMPUTE in the header ( CPU on a narrow screen), or any of the fleet tiles, opens the compute deck.
Fleet load & power — threads busy across the lab, summed load average, CPU package power, GPU
power and the total, with a daily energy figure at the current draw. Four plots, one colour per
node throughout: threads busy and CPU power and GPU power as stacked areas, load average as
lines. Three windows: live (one sample a second, five minutes), one hour and twelve hours (one-minute
averages kept by the console in state/trend.json ). Hover any plot for the value of every node at
that moment. A table underneath gives each node's current figures, clock speed and governor.
Running tasks — every process in the lab above 3% of one thread or 400 MB, with its node,
owner, where it runs (container, systemd unit, engine or login session), threads in use with a
three-minute history, memory and GPU memory. Filter by node, sort by CPU or memory, or group by
workload to see one program's footprint across machines. A bar per node shows where its CPU goes.
CPU power is read from the RAPL energy counters. They are root-only, so the agent keeps one
sudo -n reader open per node for as long as it runs; it ends when the agent does. A node without
the counters (the DGX Spark) shows "no sensor" and is left out of the CPU power total.
STORAGE in the header ( DISK on a narrow screen) opens the storage deck; each node's drawer has a STORAGE tab with the same data.
Drives — every physical drive: model, firmware, capacity, interface and negotiated link
(PCIe generation and lanes, or SATA speed against what the drive supports), SMART health,
temperature, flash wear, power-on time, data written. Plain-language notes call out pending or
reallocated sectors, cable CRC errors, a link running below the drive's capability, and a drive
reading far slower than the same model elsewhere in the lab.
Volumes — each mounted filesystem with its backing drive, usage, space reserved for root,
inode usage, live read/write rate and how long an 80 GB model would take to load from it.
Live I/O — read/write throughput per node over five minutes, per-device busy %, IOPS, wait
time and queue depth, the kernel's I/O stall figure (PSI), and the busiest tasks.
SMART is read with sudo -n smartctl once every 30 minutes, in a mode that does not spin up a
sleeping disk. Measure on a drive runs a read-only test as root — 3 s of sequential 1 MiB
reads, then 2 s of random 4 KiB reads, direct from the device — and stores the result in
state/disktest.json . Nothing is written to the drive. One test runs per node at a time.
Alerts are raised for a failing SMART status, pending/uncorrectable/reallocated sectors, media
errors, flash wear of 90% or more, low spare, a hot drive, a degraded md array and sustained I/O stall.
NETWORK → INTERFACES lists every adapter on every node: model and driver,
negotiated speed against what the NIC supports and what the far end (the switch
port) advertises, MTU, addresses, live traffic, error and drop counters, and
whether Wake-on-LAN is armed. Each wired link gets a verdict: at NIC limit ,
headroom (the NIC is faster than its switch port) or degraded (below
gigabit, with the likely cause).
NETWORK → LINK MATRIX shows round-trip time between every pair of nodes and to
the gateway (each node pings the others every 15 s) and measured TCP throughput.
Throughput is measured on demand, because a test saturates the path for 3 s:
click a cell to test one pair, or MEASURE ALL PATHS . The test is memory to
memory using Python on both ends ( nettest_port , default 7719) and reports TCP
retransmits, which separates a slow port from a noisy cable.
One OpenAI-compatible endpoint in front of every engine in the lab:
http://<workstation LAN address>:7710/v1
Every engine that is online joins automatically, including ones started outside
the console. Engines that serve the same model name form a pool; deploy a model
on two nodes under the same name and requests are spread across both. GET /v1/models lists what is live. The response headers X-Labctl-Node and
X-Labctl-Engine say which engine answered.
Strategy — least busy (in-flight requests per slot, then latency), round
robin, or fastest (measured tokens/s).
Failover — if an engine refuses the connection or answers 5xx before any
byte has reached the client, the request is retried on the next engine. Two
failures in a row eject an engine for 15 s, doubling up to 2 min.
Drain — take one engine out of rotation without stopping it.
Exposure — lan listens on loopback and the workstation's LAN address;
local on loopback only. The port serves inference routes and nothing else:
the control API is not reachable through it. Set an API key if the LAN is not
trusted. Engines bound to 127.0.0.1 are never exposed through it.
Settings live under gateway in lab.json : enabled , bind , port ,
strategy , key , disabled , timeout .
MCP — control the lab from an agent
labctl_mcp.py exposes the console to any MCP client (Claude Code, Claude Desktop, your own agents) as tools.
It speaks MCP over stdio, uses only the Python standard library, and opens no port: it calls the console's
HTTP API on this machine, so the console has to be running.
# this project only: .mcp.json is in the repo (edit the path in it); approve it the next time you start `claude` here
# everywhere on this machine:
claude mcp add --scope user labctl -- python3 " $PWD /labctl_mcp.py " --access operate
From another machine, run it over SSH — stdio travels through the connection:
{ "mcpServers" : { "labctl" : { "command" : " ssh " , "args" : [ " you@workstation " , " python3 " , " /path/to/lab-control/labctl_mcp.py " ] } } }
Access levels ( --access or LABCTL_MCP_ACCESS ). Tools above the level are not offered to the agent at all.
Engine tools only act on engines the console deployed. Model servers started some other way are reported as
managed: false ; touching those takes service_action at admin .
deploy_model runs the console's own preflight first and refuses when it reports a blocker (port taken,
runtime missing with nothing to copy from, weights on no online node).
Long jobs return a task_id ; task_status follows them. The agent also sees progress while it waits.
power_action needs the node id repeated in confirm for reboot and poweroff.
Everything an agent changes appears in the console's operations log tagged · via MCP .
python3 labctl_mcp.py --access admin --list-tools prints what a level exposes.
ds4 — cloned from ds4_repo @ ds4_branch ( https://github.com/0xSufi/ds4 ,
main ) and built with make <ds4_make> ( cuda-generic , or cuda-spark on
the DGX Spark). A checkout whose origin is the fork is preferred over any
upstream build. Deploying a ds4 model to a node without the fork installs it
first.
llama.cpp — built per node with CMake from the first existing llama_src
checkout (or a clone of llama_repo ). Binaries built on one machine are not
assumed to run on another.
Strata — detected from strata_roots . Its run configs
( <root>/install/*.json ) appear as models. Strata profiles hold absolute
paths, so they are served only on the node that owns them.
Jev (System One classifier) — a Python server ( python -m jev.server ) with its own
virtualenv, found in the checkouts listed under jev_dirs . Each checkpoints/*/ directory
with a jev_head.json appears in the armory as a model. It has no public repository, so
deploying to a node without it copies the package, the 1.7 GB backbone and the checkpoints
from a node that has them, then builds the environment with uv — pinned to the exact
package versions of a working node of the same architecture, because the package's own
[gpu] extra does not resolve. The first request on a node compiles GPU kernels (tens of
seconds); the deploy sends one so callers do not pay for it. Jev speaks
POST /v1/systemone , which the balancer routes like any other model ( jev-latest ,
jev-preview ) and for which it supplies a bearer token when the caller sends none. A Jev
server started outside the console (its own systemd unit) shows in its node's bay as
EXTERNAL; one bound to 127.0.0.1 is not reachable by the balancer.
A node with no CUDA toolkit receives a build transplanted from a node of
the same architecture and GPU model, together with the CUDA runtime
libraries it links. CPU feature flags are compared first.
Top level: bind , port , toke

[truncated]

## Original Extract

A network-operations console for a homelab that serves LLMs - 0xSufi/lab-control

GitHub - 0xSufi/lab-control: A network-operations console for a homelab that serves LLMs · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
0xSufi
lab-control Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A network-operations console for a homelab that serves LLMs
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
11 Commits 11 Commits Folders and files
docs docs web web .gitignore .gitignore .mcp.json .mcp.json README.md README.md agent.py agent.py gateway.py gateway.py lab.json lab.json labctl.py labctl.py labctl_mcp.py labctl_mcp.py run.sh run.sh View all files Repository files navigation
A network-operations console for a homelab that serves LLMs.
See every machine, drag a model onto a node to serve it, and route requests across the lab.
Python standard library · plain HTML/CSS/JS · no build step · nothing installed on the nodes
./run.sh # → http://localhost:7700
Requirements: Python 3.9+ on the machine that runs the console, and ssh access to the other nodes. The
console pipes a small telemetry agent to each node over SSH; nothing is installed there except files under
~/.labctl (engine units, specs, logs) and, when you ask for them, runtime builds and transferred weights
in the directories named in lab.json .
Shows the hardware. CPU per thread, memory, GPUs (VRAM, load, temperature, power), disks and network
for every node, once a second, with alerts for what needs attention.
Serves models by drag and drop. Four runtimes: llama.cpp, ds4 (the 0xSufi/ds4 fork), Strata and Jev.
Weights and runtimes are copied or built on the target node when it lacks them.
Balances requests. One OpenAI-compatible endpoint in front of every engine, with failover.
Goes deep where it matters. Decks for compute (fleet load, power, every running task), storage
(drive health, volumes, live I/O) and network (what each link can do and what it actually delivers).
Works from an agent too. An MCP server gives Claude Code and other agents the same controls.
Drag a card from the armory onto a node. The deploy order shows whether the model fits, what has to be
copied first, and the exact command that will run:
Engines that were started outside the console (for example a system llama-server.service ) show up as
EXTERNAL : you can inspect, restart or stop them, but they are not adopted.
COMPUTE in the header ( CPU on a narrow screen), or any of the fleet tiles, opens the compute deck.
Fleet load & power — threads busy across the lab, summed load average, CPU package power, GPU
power and the total, with a daily energy figure at the current draw. Four plots, one colour per
node throughout: threads busy and CPU power and GPU power as stacked areas, load average as
lines. Three windows: live (one sample a second, five minutes), one hour and twelve hours (one-minute
averages kept by the console in state/trend.json ). Hover any plot for the value of every node at
that moment. A table underneath gives each node's current figures, clock speed and governor.
Running tasks — every process in the lab above 3% of one thread or 400 MB, with its node,
owner, where it runs (container, systemd unit, engine or login session), threads in use with a
three-minute history, memory and GPU memory. Filter by node, sort by CPU or memory, or group by
workload to see one program's footprint across machines. A bar per node shows where its CPU goes.
CPU power is read from the RAPL energy counters. They are root-only, so the agent keeps one
sudo -n reader open per node for as long as it runs; it ends when the agent does. A node without
the counters (the DGX Spark) shows "no sensor" and is left out of the CPU power total.
STORAGE in the header ( DISK on a narrow screen) opens the storage deck; each node's drawer has a STORAGE tab with the same data.
Drives — every physical drive: model, firmware, capacity, interface and negotiated link
(PCIe generation and lanes, or SATA speed against what the drive supports), SMART health,
temperature, flash wear, power-on time, data written. Plain-language notes call out pending or
reallocated sectors, cable CRC errors, a link running below the drive's capability, and a drive
reading far slower than the same model elsewhere in the lab.
Volumes — each mounted filesystem with its backing drive, usage, space reserved for root,
inode usage, live read/write rate and how long an 80 GB model would take to load from it.
Live I/O — read/write throughput per node over five minutes, per-device busy %, IOPS, wait
time and queue depth, the kernel's I/O stall figure (PSI), and the busiest tasks.
SMART is read with sudo -n smartctl once every 30 minutes, in a mode that does not spin up a
sleeping disk. Measure on a drive runs a read-only test as root — 3 s of sequential 1 MiB
reads, then 2 s of random 4 KiB reads, direct from the device — and stores the result in
state/disktest.json . Nothing is written to the drive. One test runs per node at a time.
Alerts are raised for a failing SMART status, pending/uncorrectable/reallocated sectors, media
errors, flash wear of 90% or more, low spare, a hot drive, a degraded md array and sustained I/O stall.
NETWORK → INTERFACES lists every adapter on every node: model and driver,
negotiated speed against what the NIC supports and what the far end (the switch
port) advertises, MTU, addresses, live traffic, error and drop counters, and
whether Wake-on-LAN is armed. Each wired link gets a verdict: at NIC limit ,
headroom (the NIC is faster than its switch port) or degraded (below
gigabit, with the likely cause).
NETWORK → LINK MATRIX shows round-trip time between every pair of nodes and to
the gateway (each node pings the others every 15 s) and measured TCP throughput.
Throughput is measured on demand, because a test saturates the path for 3 s:
click a cell to test one pair, or MEASURE ALL PATHS . The test is memory to
memory using Python on both ends ( nettest_port , default 7719) and reports TCP
retransmits, which separates a slow port from a noisy cable.
One OpenAI-compatible endpoint in front of every engine in the lab:
http://<workstation LAN address>:7710/v1
Every engine that is online joins automatically, including ones started outside
the console. Engines that serve the same model name form a pool; deploy a model
on two nodes under the same name and requests are spread across both. GET /v1/models lists what is live. The response headers X-Labctl-Node and
X-Labctl-Engine say which engine answered.
Strategy — least busy (in-flight requests per slot, then latency), round
robin, or fastest (measured tokens/s).
Failover — if an engine refuses the connection or answers 5xx before any
byte has reached the client, the request is retried on the next engine. Two
failures in a row eject an engine for 15 s, doubling up to 2 min.
Drain — take one engine out of rotation without stopping it.
Exposure — lan listens on loopback and the workstation's LAN address;
local on loopback only. The port serves inference routes and nothing else:
the control API is not reachable through it. Set an API key if the LAN is not
trusted. Engines bound to 127.0.0.1 are never exposed through it.
Settings live under gateway in lab.json : enabled , bind , port ,
strategy , key , disabled , timeout .
MCP — control the lab from an agent
labctl_mcp.py exposes the console to any MCP client (Claude Code, Claude Desktop, your own agents) as tools.
It speaks MCP over stdio, uses only the Python standard library, and opens no port: it calls the console's
HTTP API on this machine, so the console has to be running.
# this project only: .mcp.json is in the repo (edit the path in it); approve it the next time you start `claude` here
# everywhere on this machine:
claude mcp add --scope user labctl -- python3 " $PWD /labctl_mcp.py " --access operate
From another machine, run it over SSH — stdio travels through the connection:
{ "mcpServers" : { "labctl" : { "command" : " ssh " , "args" : [ " you@workstation " , " python3 " , " /path/to/lab-control/labctl_mcp.py " ] } } }
Access levels ( --access or LABCTL_MCP_ACCESS ). Tools above the level are not offered to the agent at all.
Engine tools only act on engines the console deployed. Model servers started some other way are reported as
managed: false ; touching those takes service_action at admin .
deploy_model runs the console's own preflight first and refuses when it reports a blocker (port taken,
runtime missing with nothing to copy from, weights on no online node).
Long jobs return a task_id ; task_status follows them. The agent also sees progress while it waits.
power_action needs the node id repeated in confirm for reboot and poweroff.
Everything an agent changes appears in the console's operations log tagged · via MCP .
python3 labctl_mcp.py --access admin --list-tools prints what a level exposes.
ds4 — cloned from ds4_repo @ ds4_branch ( https://github.com/0xSufi/ds4 ,
main ) and built with make <ds4_make> ( cuda-generic , or cuda-spark on
the DGX Spark). A checkout whose origin is the fork is preferred over any
upstream build. Deploying a ds4 model to a node without the fork installs it
first.
llama.cpp — built per node with CMake from the first existing llama_src
checkout (or a clone of llama_repo ). Binaries built on one machine are not
assumed to run on another.
Strata — detected from strata_roots . Its run configs
( <root>/install/*.json ) appear as models. Strata profiles hold absolute
paths, so they are served only on the node that owns them.
Jev (System One classifier) — a Python server ( python -m jev.server ) with its own
virtualenv, found in the checkouts listed under jev_dirs . Each checkpoints/*/ directory
with a jev_head.json appears in the armory as a model. It has no public repository, so
deploying to a node without it copies the package, the 1.7 GB backbone and the checkpoints
from a node that has them, then builds the environment with uv — pinned to the exact
package versions of a working node of the same architecture, because the package's own
[gpu] extra does not resolve. The first request on a node compiles GPU kernels (tens of
seconds); the deploy sends one so callers do not pay for it. Jev speaks
POST /v1/systemone , which the balancer routes like any other model ( jev-latest ,
jev-preview ) and for which it supplies a bearer token when the caller sends none. A Jev
server started outside the console (its own systemd unit) shows in its node's bay as
EXTERNAL; one bound to 127.0.0.1 is not reachable by the balancer.
A node with no CUDA toolkit receives a build transplanted from a node of
the same architecture and GPU model, together with the CUDA runtime
libraries it links. CPU feature flags are compared first.
Top level: bind , port , toke

[truncated]
