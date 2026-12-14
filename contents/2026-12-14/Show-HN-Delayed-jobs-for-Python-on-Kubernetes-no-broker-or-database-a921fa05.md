---
source: "https://github.com/PranavTyagi-3/Deferd"
hn_url: "https://news.ycombinator.com/item?id=50892199"
title: "Show HN: Delayed jobs for Python on Kubernetes, no broker or database"
article_title: "GitHub - PranavTyagi-3/Deferd: A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database · GitHub"
image: "https://opengraph.githubassets.com/090f8eaf8a0a35cfd266794a9a8784afa5bddd6ea3703a52814681b97eea0563/PranavTyagi-3/Deferd"
author: "pranavTy"
captured_at: "2026-12-14T16:56:09Z"
capture_tool: "hn-digest"
hn_id: 50892199
score: 1
comments: 0
posted_at: "2026-12-14T16:19:45Z"
tags:
  - hacker-news
---

# Show HN: Delayed jobs for Python on Kubernetes, no broker or database

- HN: [50892199](https://news.ycombinator.com/item?id=50892199)
- Source: [github.com](https://github.com/PranavTyagi-3/Deferd)
- Score: 1
- Comments: 0
- Posted: 2026-12-14T16:19:45Z

## Translation

Title: Show HN: Delayed jobs for Python on Kubernetes, no broker or database
Article title: GitHub - PranavTyagi-3/Deferd: A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database · GitHub
Description: A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database - PranavTyagi-3/Deferd

Article text:
GitHub - PranavTyagi-3/Deferd: A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database · GitHub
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
PranavTyagi-3
Deferd Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database
Readme MIT license Activity Stars
0 forks Report repository master Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
.github/ workflows .github/ workflows benchmarks benchmarks deploy deploy examples examples src/ deferd src/ deferd tests tests .gitignore .gitignore .python-version .python-version CHANGELOG.md CHANGELOG.md LICENSE LICENSE README.md README.md pyproject.toml pyproject.toml uv.lock uv.lock View all files Repository files navigation
Delayed jobs for Python services on Kubernetes: a Celery and Redis-free alternative.
No broker, no polling, and no new infrastructure.
Your pods hold the jobs and back each other up; add a database only if you want jobs to survive
everything restarting at once.
A request arrives at a FastAPI endpoint, or a message arrives at a consumer, and the requirement is:
"do this 30 minutes from now." Send a reminder, expire a hold, follow up on a payment.
Today that usually means adding Redis and Celery, or a database-backed queue that polls constantly.
That's infrastructure to run, monitor, and pay for, just to wait 30 minutes.
The pod that receives a job owns it and keeps its timer in memory . Timers fire at the right
moment; nothing polls.
Each job is copied to backup pods on other nodes (one by default, up to three) before
schedule() returns. If every pod is on one node, the backups go on that node and the job is
reported as weakly placed.
If the owner dies, a backup takes over. If a pod shuts down, it hands its jobs off first.
For jobs that must survive anything, deferd also writes them to a store you already run:
MySQL, MongoDB, Redis or Elasticsearch.
from datetime import timedelta
from deferd import Durability , JobContext , Scheduler
scheduler = Scheduler (
app_name = "orders" ,
discovery = "kubernetes" , # or "static" for local development
)
@ scheduler . handler ( timeout = timedelta ( minutes = 5 ), max_attempts = 5 )
async def send_reminder ( payload : dict , ctx : JobContext ) -> None :
... # ctx.job_id is the idempotency key
@ scheduler . handler ( durability = Durability . MEMORY , expires_after = timedelta ( minutes = 10 ))
async def warm_cache ( payload : dict , ctx : JobContext ) -> None :
...
async with scheduler . run (): # joins the cluster; leaves gracefully on exit
await scheduler . schedule ( "send_reminder" , { "order_id" : 123 }, delay = timedelta ( minutes = 30 ))
... # the rest of your service
Every handler receives (payload, ctx) . ctx.job_id is the same across retries and duplicate runs,
so use it as the idempotency key. Pass delay or at to schedule() , not both. With neither, the job
runs as soon as possible. Handlers must be async .
Use one app_name per application. Every pod of the app uses the same value, and different
applications must use different values, even in the same Kubernetes namespace or database.
To react when a job finishes, pass on_succeeded , on_dead (out of attempts) or on_expired
to Scheduler . Each is called with the job.
Preset
Copies
Survives
Cost
Needs
MEMORY
Owner only
Nothing beyond the process
Free
Nothing
REPLICATED (default)
Owner + backup pod
Pod and node failures, rolling deploys
One network round trip
A second pod
PERSISTED
Owner + store
Everything, with slower failover
One store write
A store
DURABLE
Owner + backup + store
Everything, with fast failover
Both
A store
Set it per handler ( @scheduler.handler(durability=...) ), per call ( schedule(..., durability=...) )
or for the whole app ( default_durability= ). A preset can be given as a Durability value or by
name ( "memory" , "replicated" , ...). PERSISTED and DURABLE without a store raise
ConfigurationError .
replicas sets how many backups a job gets (0 to 3). min_replicas sets how many must acknowledge
before schedule() returns:
Durability ( replicas = 2 , min_replicas = 1 ) # three copies; returns once one backup acknowledges
Durability ( replicas = 1 , min_replicas = 0 ) # accepted even with no other pod; backed up when one joins
Pods on an older deferd version can't read a policy with min_replicas , so upgrade every pod first.
PERSISTED and DURABLE jobs need a store. Pass one as a URL, or set DEFERD_STORE :
scheduler = Scheduler ( app_name = "orders" , store = "mysql://user:pass@db:3306/app" )
Store
URL
Extra
Notes
MySQL 8 / MariaDB 10.6+
mysql://user:pass@host:3306/db
deferd[mysql]
Run deferd migrate first
MongoDB
mongodb://host:27017/db
deferd[mongo]
Creates its indexes on connect
Redis 7 / Valkey
redis://host:6379/0
deferd[redis]
Needs AOF, or deferd refuses it
Elasticsearch 8
elasticsearch://host:9200
deferd[elasticsearch]
Creates its indexes on connect
Create the MySQL schema before the first deploy, and again after upgrading deferd. Check what a
store guarantees with deferd check :
deferd migrate --store " mysql://user:pass@db:3306/app "
deferd check --store " mysql://user:pass@db:3306/app "
deferd check reports the store as SAFE, WEAK (a warning, such as MySQL not flushing every commit or
a single-node Elasticsearch) or UNSAFE (Redis without AOF: refused unless allow_unsafe_store=True ).
Several applications, one database: each must use its own app_name . With Kubernetes
discovery, deferd refuses to start a second application under an app_name another one uses.
With static or custom discovery, choosing distinct names is up to you.
Store down: a pod starts anyway and logs a warning. Persisted schedule() calls are refused
until the store answers; memory and replicated jobs keep working.
Cleanup: finished persisted jobs are kept for 7 days ( DEFERD_FINISHED_RETENTION ). Set
retain_for on a handler to change it for that handler (at least 10 minutes).
Install deferd[kubernetes] . Pods find each other through the Kubernetes API, so your Deployment
needs a few additions. deploy/kubernetes/ has complete manifests to copy.
Changes to your Deployment ( deployment.yaml ):
spec :
strategy :
type : RollingUpdate # never Recreate: it stops every pod at once
rollingUpdate : {maxUnavailable: 0, maxSurge: 1}
template :
spec :
serviceAccountName : orders-deferd
terminationGracePeriodSeconds : 60 # time to hand jobs off and finish running ones
containers :
- name : orders
ports :
- {name: deferd, containerPort: 7946} # pod-to-pod traffic; no Service needed
- {name: admin, containerPort: 9090} # /healthz, /readyz, /metrics
env :
- {name: DEFERD_DISCOVERY, value: kubernetes}
- name : DEFERD_SECRET
valueFrom : {secretKeyRef: {name: deferd-secret, key: DEFERD_SECRET}}
# filled in by Kubernetes for each pod; copy as is
- name : DEFERD_POD_NAME
valueFrom : {fieldRef: {fieldPath: metadata.name}}
- name : DEFERD_POD_NAMESPACE
valueFrom : {fieldRef: {fieldPath: metadata.namespace}}
- name : DEFERD_POD_IP
valueFrom : {fieldRef: {fieldPath: status.podIP}}
- name : DEFERD_NODE_NAME
valueFrom : {fieldRef: {fieldPath: spec.nodeName}}
readinessProbe :
httpGet : {path: /readyz, port: admin}
livenessProbe :
httpGet : {path: /healthz, port: admin}
lifecycle :
preStop : {exec: {command: ["sleep", "5"]}} # peers stop sending work first
Pods are peers when they share the Deployment's app label. Spread them over nodes with soft pod
anti-affinity or topologySpreadConstraints ( whenUnsatisfiable: ScheduleAnyway ), so a job and
its backup don't sit on the same machine. deploy/kubernetes/README.md
explains each rule and lists the startup errors and their fixes.
Embedded (one process per pod, such as a queue consumer or a single-worker web app): the
service runs async with scheduler.run() and is a cluster member itself.
Dedicated (several web workers per pod, such as gunicorn): one deferd run module:scheduler
process per pod is the member, and the workers schedule jobs through scheduler.client()
( client(sync=True) for Flask or classic Django) over a Unix socket.
See examples/ : a queue consumer, FastAPI embedded, and FastAPI with gunicorn.
With no store, jobs live only in pod memory. Two failures lose REPLICATED jobs:
A job's owner and all its backups die at the same time , for example pods on one node that
fails.
Every pod restarts at once : the Recreate deploy strategy, scaling to zero, or a
whole-cluster outage.
These losses can't be counted: every member that knew about those jobs is gone. Jobs left with a
single copy are visible ( deferd_under_replicated_jobs ). To make losses unlikely:
Run at least two replicas, on different nodes , with soft anti-affinity (hard anti-affinity
leaves pods Pending when there are more pods than nodes).
Use RollingUpdate , never Recreate , and add a PodDisruptionBudget .
Set terminationGracePeriodSeconds above the expected handoff time plus the longest job you're
willing to wait for.
Never scale to zero while jobs are pending.
Keep pod clocks in sync (NTP). deferd assumes they agree within one second.
On a single pod (local development, or one replica), REPLICATED jobs have no second pod to back
up to, so schedule() raises DurabilityNotSatisfied . Set default_durability="memory" for those
environments, or use min_replicas=0 to accept replicated jobs anyway. Those jobs have one copy
until a second pod joins, so losing that pod first loses them. deferd never downgrades a policy
silently.
At-least-once. A job runs at least once, unless every copy its policy keeps is lost at the
same time.
Duplicates are possible during failover, and when callers retry schedule() .
Handlers must be idempotent. Use ctx.job_id as the idempotency key.
No silent downgrades. If a policy can't be met (no backup available, store down),
schedule() raises instead of quietly keeping fewer copies.
Failover time. A pod is declared dead after 15 seconds of silence ( DEFERD_DEAD_AFTER ), then
its backups take over. A graceful shutdown hands jobs off without that wait.
A pod dying mid-run uses up the attempt. The job runs again on another pod after its retry
backoff, and is dead ( on_dead , reason "owner died during run") past max_attempts . So a job
that crashes or freezes every pod it runs on stops instead of taking the cluster down.
A frozen pod checks before it runs. A pod whose event loop was blocked long enough for the
others to take its jobs over asks them first when it wakes up, and lets go of those jobs.
Payloads

[truncated]

## Original Extract

A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database - PranavTyagi-3/Deferd

GitHub - PranavTyagi-3/Deferd: A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database · GitHub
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
PranavTyagi-3
Deferd Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
A lightweight, distributed, brokerless task scheduler for Python that enables delayed and scheduled job execution without requiring external infrastructure like Redis, RabbitMQ, or a database
Readme MIT license Activity Stars
0 forks Report repository master Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
.github/ workflows .github/ workflows benchmarks benchmarks deploy deploy examples examples src/ deferd src/ deferd tests tests .gitignore .gitignore .python-version .python-version CHANGELOG.md CHANGELOG.md LICENSE LICENSE README.md README.md pyproject.toml pyproject.toml uv.lock uv.lock View all files Repository files navigation
Delayed jobs for Python services on Kubernetes: a Celery and Redis-free alternative.
No broker, no polling, and no new infrastructure.
Your pods hold the jobs and back each other up; add a database only if you want jobs to survive
everything restarting at once.
A request arrives at a FastAPI endpoint, or a message arrives at a consumer, and the requirement is:
"do this 30 minutes from now." Send a reminder, expire a hold, follow up on a payment.
Today that usually means adding Redis and Celery, or a database-backed queue that polls constantly.
That's infrastructure to run, monitor, and pay for, just to wait 30 minutes.
The pod that receives a job owns it and keeps its timer in memory . Timers fire at the right
moment; nothing polls.
Each job is copied to backup pods on other nodes (one by default, up to three) before
schedule() returns. If every pod is on one node, the backups go on that node and the job is
reported as weakly placed.
If the owner dies, a backup takes over. If a pod shuts down, it hands its jobs off first.
For jobs that must survive anything, deferd also writes them to a store you already run:
MySQL, MongoDB, Redis or Elasticsearch.
from datetime import timedelta
from deferd import Durability , JobContext , Scheduler
scheduler = Scheduler (
app_name = "orders" ,
discovery = "kubernetes" , # or "static" for local development
)
@ scheduler . handler ( timeout = timedelta ( minutes = 5 ), max_attempts = 5 )
async def send_reminder ( payload : dict , ctx : JobContext ) -> None :
... # ctx.job_id is the idempotency key
@ scheduler . handler ( durability = Durability . MEMORY , expires_after = timedelta ( minutes = 10 ))
async def warm_cache ( payload : dict , ctx : JobContext ) -> None :
...
async with scheduler . run (): # joins the cluster; leaves gracefully on exit
await scheduler . schedule ( "send_reminder" , { "order_id" : 123 }, delay = timedelta ( minutes = 30 ))
... # the rest of your service
Every handler receives (payload, ctx) . ctx.job_id is the same across retries and duplicate runs,
so use it as the idempotency key. Pass delay or at to schedule() , not both. With neither, the job
runs as soon as possible. Handlers must be async .
Use one app_name per application. Every pod of the app uses the same value, and different
applications must use different values, even in the same Kubernetes namespace or database.
To react when a job finishes, pass on_succeeded , on_dead (out of attempts) or on_expired
to Scheduler . Each is called with the job.
Preset
Copies
Survives
Cost
Needs
MEMORY
Owner only
Nothing beyond the process
Free
Nothing
REPLICATED (default)
Owner + backup pod
Pod and node failures, rolling deploys
One network round trip
A second pod
PERSISTED
Owner + store
Everything, with slower failover
One store write
A store
DURABLE
Owner + backup + store
Everything, with fast failover
Both
A store
Set it per handler ( @scheduler.handler(durability=...) ), per call ( schedule(..., durability=...) )
or for the whole app ( default_durability= ). A preset can be given as a Durability value or by
name ( "memory" , "replicated" , ...). PERSISTED and DURABLE without a store raise
ConfigurationError .
replicas sets how many backups a job gets (0 to 3). min_replicas sets how many must acknowledge
before schedule() returns:
Durability ( replicas = 2 , min_replicas = 1 ) # three copies; returns once one backup acknowledges
Durability ( replicas = 1 , min_replicas = 0 ) # accepted even with no other pod; backed up when one joins
Pods on an older deferd version can't read a policy with min_replicas , so upgrade every pod first.
PERSISTED and DURABLE jobs need a store. Pass one as a URL, or set DEFERD_STORE :
scheduler = Scheduler ( app_name = "orders" , store = "mysql://user:pass@db:3306/app" )
Store
URL
Extra
Notes
MySQL 8 / MariaDB 10.6+
mysql://user:pass@host:3306/db
deferd[mysql]
Run deferd migrate first
MongoDB
mongodb://host:27017/db
deferd[mongo]
Creates its indexes on connect
Redis 7 / Valkey
redis://host:6379/0
deferd[redis]
Needs AOF, or deferd refuses it
Elasticsearch 8
elasticsearch://host:9200
deferd[elasticsearch]
Creates its indexes on connect
Create the MySQL schema before the first deploy, and again after upgrading deferd. Check what a
store guarantees with deferd check :
deferd migrate --store " mysql://user:pass@db:3306/app "
deferd check --store " mysql://user:pass@db:3306/app "
deferd check reports the store as SAFE, WEAK (a warning, such as MySQL not flushing every commit or
a single-node Elasticsearch) or UNSAFE (Redis without AOF: refused unless allow_unsafe_store=True ).
Several applications, one database: each must use its own app_name . With Kubernetes
discovery, deferd refuses to start a second application under an app_name another one uses.
With static or custom discovery, choosing distinct names is up to you.
Store down: a pod starts anyway and logs a warning. Persisted schedule() calls are refused
until the store answers; memory and replicated jobs keep working.
Cleanup: finished persisted jobs are kept for 7 days ( DEFERD_FINISHED_RETENTION ). Set
retain_for on a handler to change it for that handler (at least 10 minutes).
Install deferd[kubernetes] . Pods find each other through the Kubernetes API, so your Deployment
needs a few additions. deploy/kubernetes/ has complete manifests to copy.
Changes to your Deployment ( deployment.yaml ):
spec :
strategy :
type : RollingUpdate # never Recreate: it stops every pod at once
rollingUpdate : {maxUnavailable: 0, maxSurge: 1}
template :
spec :
serviceAccountName : orders-deferd
terminationGracePeriodSeconds : 60 # time to hand jobs off and finish running ones
containers :
- name : orders
ports :
- {name: deferd, containerPort: 7946} # pod-to-pod traffic; no Service needed
- {name: admin, containerPort: 9090} # /healthz, /readyz, /metrics
env :
- {name: DEFERD_DISCOVERY, value: kubernetes}
- name : DEFERD_SECRET
valueFrom : {secretKeyRef: {name: deferd-secret, key: DEFERD_SECRET}}
# filled in by Kubernetes for each pod; copy as is
- name : DEFERD_POD_NAME
valueFrom : {fieldRef: {fieldPath: metadata.name}}
- name : DEFERD_POD_NAMESPACE
valueFrom : {fieldRef: {fieldPath: metadata.namespace}}
- name : DEFERD_POD_IP
valueFrom : {fieldRef: {fieldPath: status.podIP}}
- name : DEFERD_NODE_NAME
valueFrom : {fieldRef: {fieldPath: spec.nodeName}}
readinessProbe :
httpGet : {path: /readyz, port: admin}
livenessProbe :
httpGet : {path: /healthz, port: admin}
lifecycle :
preStop : {exec: {command: ["sleep", "5"]}} # peers stop sending work first
Pods are peers when they share the Deployment's app label. Spread them over nodes with soft pod
anti-affinity or topologySpreadConstraints ( whenUnsatisfiable: ScheduleAnyway ), so a job and
its backup don't sit on the same machine. deploy/kubernetes/README.md
explains each rule and lists the startup errors and their fixes.
Embedded (one process per pod, such as a queue consumer or a single-worker web app): the
service runs async with scheduler.run() and is a cluster member itself.
Dedicated (several web workers per pod, such as gunicorn): one deferd run module:scheduler
process per pod is the member, and the workers schedule jobs through scheduler.client()
( client(sync=True) for Flask or classic Django) over a Unix socket.
See examples/ : a queue consumer, FastAPI embedded, and FastAPI with gunicorn.
With no store, jobs live only in pod memory. Two failures lose REPLICATED jobs:
A job's owner and all its backups die at the same time , for example pods on one node that
fails.
Every pod restarts at once : the Recreate deploy strategy, scaling to zero, or a
whole-cluster outage.
These losses can't be counted: every member that knew about those jobs is gone. Jobs left with a
single copy are visible ( deferd_under_replicated_jobs ). To make losses unlikely:
Run at least two replicas, on different nodes , with soft anti-affinity (hard anti-affinity
leaves pods Pending when there are more pods than nodes).
Use RollingUpdate , never Recreate , and add a PodDisruptionBudget .
Set terminationGracePeriodSeconds above the expected handoff time plus the longest job you're
willing to wait for.
Never scale to zero while jobs are pending.
Keep pod clocks in sync (NTP). deferd assumes they agree within one second.
On a single pod (local development, or one replica), REPLICATED jobs have no second pod to back
up to, so schedule() raises DurabilityNotSatisfied . Set default_durability="memory" for those
environments, or use min_replicas=0 to accept replicated jobs anyway. Those jobs have one copy
until a second pod joins, so losing that pod first loses them. deferd never downgrades a policy
silently.
At-least-once. A job runs at least once, unless every copy its policy keeps is lost at the
same time.
Duplicates are possible during failover, and when callers retry schedule() .
Handlers must be idempotent. Use ctx.job_id as the idempotency key.
No silent downgrades. If a policy can't be met (no backup available, store down),
schedule() raises instead of quietly keeping fewer copies.
Failover time. A pod is declared dead after 15 seconds of silence ( DEFERD_DEAD_AFTER ), then
its backups take over. A graceful shutdown hands jobs off without that wait.
A pod dying mid-run uses up the attempt. The job runs again on another pod after its retry
backoff, and is dead ( on_dead , reason "owner died during run") past max_attempts . So a job
that crashes or freezes every pod it runs on stops instead of taking the cluster down.
A frozen pod checks before it runs. A pod whose event loop was blocked long enough for the
others to take its jobs over asks them first when it wakes up, and lets go of those jobs.
Payloads

[truncated]
