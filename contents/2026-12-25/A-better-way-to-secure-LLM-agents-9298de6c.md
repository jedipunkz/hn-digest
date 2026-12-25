---
source: "https://computronium.causalens.com/blog/actions-not-keys"
hn_url: "https://news.ycombinator.com/item?id=51048479"
title: "A better way to secure LLM agents"
article_title: "A better way to secure your agents · Computronium"
image: "https://computronium.causalens.com/img/og-card.png"
author: "mmnfrdmcx"
captured_at: "2026-12-25T12:03:26Z"
capture_tool: "hn-digest"
hn_id: 51048479
score: 2
comments: 0
posted_at: "2026-12-25T11:38:34Z"
tags:
  - hacker-news
---

# A better way to secure LLM agents

- HN: [51048479](https://news.ycombinator.com/item?id=51048479)
- Source: [computronium.causalens.com](https://computronium.causalens.com/blog/actions-not-keys)
- Score: 2
- Comments: 0
- Posted: 2026-12-25T11:38:34Z

## Translation

Title: A better way to secure LLM agents
Article title: A better way to secure your agents · Computronium
Description: Give agents actions, not keys. Ephemeral action microVMs enforce narrow operational permissions without handing over secrets or maintaining intermediate servers.

Article text:
computronium Product Features Solutions Docs Blog GitHub
Install Product Features Solutions Docs Blog GitHub
Install Blog
A better way to secure your agents
Give agents actions, not keys. Ephemeral action microVMs enforce narrow operational permissions without handing over secrets or maintaining intermediate servers.
December 25, 2026 · causaLens Labs
Say you have a coding agent that builds features, runs tests, and helps operate your stack. You want it to inspect production logs when something breaks, deploy merged commits, and cut signed releases. Most teams wire that up the same way: they hand the agent secrets. An SSH key for the production host, a cloud service account, a release signing key, a GitHub token with write access, or an MCP integration carrying broad OAuth scopes.
That creates a fundamental mismatch. Secrets grant blanket permissions, while real operational tasks need narrow ones.
Even with solid secret hygiene (short-lived tokens, secret managers, or host-side credential proxies that keep raw keys off disk), a credential still carries whatever authority the upstream service grants it. An SSH key cannot tell the difference between tailing a log file and modifying a running database. A GitHub write token does not distinguish publishing a reviewed release from pushing straight to main . A production cloud service account does not check whether the code being deployed ever passed review.
Put a probabilistic model behind a blanket credential, feed it untrusted inputs like issue comments, web pages, and third-party dependencies, and you are one prompt injection or hallucinated flag away from a real incident.
The traditional fix, and why teams skip it
Security engineers have known the textbook solution to blanket credentials for decades: put a narrow, deterministic boundary in front of the secret.
Instead of giving a caller an SSH key, give it an endpoint that only returns the last few hundred lines of an allowlisted service log. Instead of giving it a deploy key, give it an endpoint that verifies a commit is merged on main and runs one fixed deploy script. Instead of giving it a mail API key, give it an endpoint that can only email ops@example.com .
That is clean least privilege, and almost nobody builds it for AI agents.
Enforcing fine-grained permissions normally requires an intermediate service : a custom microservice, an internal API gateway, a bespoke MCP server, or a locked-down CI webhook. Every narrow capability you want to grant carries an infrastructure tax. Someone has to write the server, wire up authentication and authorization, provision hosting, store secrets in yet another place, monitor uptime, patch dependencies, and own it in production.
Worse, the agent cannot help you build or iterate on those guardrails, because every new capability requires shipping and operating backend infrastructure. Faced with that friction, teams default to one of two bad choices: hand the agent the raw secret and hope prompts hold the line, or lock the agent out of the operational work where it would actually save hours.
You can get all the granularity of a dedicated intermediate service without hosting or operating a server at all .
Instead of running a standing API in front of your secrets, package each narrow operation as a small, reviewed script that runs on demand inside its own ephemeral microVM . The calling agent never gets the secrets. It only gets permission to invoke named actions with typed JSON inputs (and files, when needed).
The calling agent holds zero production keys. Deterministic, human-reviewed scripts execute inside disposable microVMs that hold the credentials, run once, and disappear. This architecture changes four things at once:
Deterministic code enforces the boundary, not prompts. Each action defines a strict JSON Schema for its inputs and runs plain code (Bash, Python, Go, whatever fits). Prompt injection inside the calling agent cannot talk a 30-line script into doing something it was not coded to do. Even if the calling agent is completely hijacked, the worst it can do is call an allowlisted action with schema-valid arguments.
You can express domain rules that IAM never could. Cloud IAM policies and OAuth scopes operate on coarse resources. A short script can enforce the exact operational invariants your team actually cares about: “only deploy first-parent merge commits on main ,” “refuse any version older than the latest changelog entry,” “strip credentials from the environment before running third-party build steps,” or “only mail ops@example.com .”
Full microVM flexibility with zero standing infrastructure. An action runs inside a versioned microVM image with whatever runtime, CLI tools, egress allowlist, and secrets it needs. When called, a fresh VM spins up, executes the script once in a clean working directory, returns structured JSON and output files, and vanishes. There is no long-running API server to deploy, scale, monitor, or patch.
Agents can write the actions themselves. Because an action is just a schema and a short script rather than a hosted API with auth and deployment manifests, you do not have to author every guardrail by hand. An agent can draft a new action (or refine an existing one) and propose it. Nothing builds, runs, or touches a single secret until a human developer inspects the complete diff, script included, and approves that exact revision. You get the speed of agent-authored automation with the safety of human-reviewed deterministic code.
For read-only actions, calls can run immediately. For high-stakes actions like deployments or releases, the action can require a human approver to inspect the exact JSON input and attached files before the action VM even boots.
Case study: operating production with zero keys
We run this pattern ourselves for our own engineering stack. Our developer agent builds features, runs release candidates, helps debug our internal production host, deploys our public package catalog, and cuts signed releases of Computronium.
Under a traditional secret-based setup, doing those jobs would require handing the agent a frightening pile of credentials:
Root SSH access to our internal production host
A production Google Cloud service account key
Our release binary signing private key
A GitHub token with write access to our public repository
An SSH push key for the public repository
Instead, our developer agent holds none of them . Every one of those credentials lives inside a locked-down ops action VM, exposed to the developer agent exclusively through four narrow actions:
Look at how small and readable one of these actions is in practice. Here is the schema for catalog_deploy :
description : Deploy the package catalog from one commit on main.
timeout : 1800
approvers :
- eng-lead
input_schema :
type : object
required : [ commit]
additionalProperties : false
properties :
commit :
type : string
pattern : "^[0-9a-f]{40}$"
test :
type : boolean
And the core of its run script is roughly twenty lines of shell:
# Verify in the action script that the commit is a merged
# first-parent commit on main, never trusting an unmerged branch.
git clone -q --depth 50 --branch main " $REPO_URL " ~/repo
cd ~/repo
git rev-list --first-parent HEAD | grep -x " $commit " || {
echo " $commit is not one of main's latest merges" > " $here /error.txt"
exit 1
}
git checkout -q " $commit "
# Strip credentials before running third-party build steps.
env -u SSH_AUTH_SOCK -u GCLOUD_KEY_JSON mise run go:generate
# Dry-run checks build and login without changing production.
[[ " $test " == "true" ]] && mode = --dry-run || mode =
mise exec -- infra/catalog/deploy.sh $mode
Notice what happens to the blast radius. Suppose our developer agent reads a malicious pull request comment or gets steered off course during a debugging session. Because it holds zero production keys, there is nothing to exfiltrate and no raw shell into production. At worst, it can inspect logs from an allowlisted service, or submit a deploy request for a commit that is already merged on main , which immediately stops in a human’s inbox showing the exact commit SHA before any VM starts.
Meanwhile, day-to-day debugging actually gets faster . The agent can call prod_status on its own the moment a deploy looks suspicious, pull the exact error lines from a service log, and diagnose the issue without waiting on a human to grant temporary SSH access.
Details that make this architecture hold up
Turning ephemeral action microVMs from a neat idea into something you can trust with production comes down to a handful of practical safeguards:
Group actions strictly by shared secrets. An action VM’s actions share its image, egress allowlist, and secret bindings. Put actions in the same VM only when they genuinely require the same credentials. A mail-sending action should never share a VM with a release signing key.
Keep defense in depth inside the action VM. Even the action VM does not need raw private keys sitting on disk. Host-side HTTPS proxies can swap opaque credential placeholders only for allowlisted hosts, and server-side SSH signing lets ssh and git authenticate without the private key ever entering the guest. Inside the script itself, unsetting environment secrets before invoking third-party build tools stops supply-chain leaks at build time.
Make code review tamper-resistant. If agents can propose action scripts, the review flow has to treat every byte seriously. Show the full diff of every file, mark executable files explicitly, and surface hidden or non-printable Unicode characters so nothing can slip past a human reviewer.
Keep logs separate from caller outputs. A script’s stdout and stderr can easily leak sensitive details during debugging. Restricting raw execution logs to human developers while returning only explicit output.json and output files to the calling agent closes an easy exfiltration path.
Bake in a dry-run flag. Giving every mutating action an optional test: true input lets the script execute the exact same input validation, authentication, and build steps up to the final side effect. You can test a new action end to end before it ever touches a real system.
Layer time-bounded access on top. Even narrow actions do not need to be callable around the clock. Placing sensitive actions behind temporary, session-scoped grants lets an agent request access only for the duration of an incident or release window.
How this works in Computronium
This is the model we built into Computronium as Actions .
An action VM is defined with a vm.yaml (base image, tools, integrations, egress allowlist, concurrency slots) and one directory per action containing action.yaml and an executable run script. Workers can draft and propose new action VMs or edits directly via compc actions , and a human developer reviews the full diff, including executable flags and hidden-character checks, before approving.
At runtime, Computronium handles the rest:
Validated inputs and files: Every call is checked against input_schema and can pass files in and out, so actions can accept build artifacts or return service logs and generated reports.
Per-call approvals and live logs: Actions with approvers pause in the approver’s inbox and thread, showing the exact JSON payload and input files before any VM boots, then stream live execution logs to developers.
Time-bounded grants and auditability: Actions can be granted permanently to a worker or gated behind an escalation profile for temporary, thread-scoped access. Computronium’s Home view graphs every worker, action, action VM, and integration so you can verify at a glance that raw secrets stay isolated behind actions.
Read the Security architecture docs for the full microVM, action VM, and secret isolation model, or install Computronium on macOS, Linux, or Windows with a single command.
Runs on macOS, Linux, and Windows.
GitHub computronium Sovereign swarms of digital workers.

## Original Extract

Give agents actions, not keys. Ephemeral action microVMs enforce narrow operational permissions without handing over secrets or maintaining intermediate servers.

computronium Product Features Solutions Docs Blog GitHub
Install Product Features Solutions Docs Blog GitHub
Install Blog
A better way to secure your agents
Give agents actions, not keys. Ephemeral action microVMs enforce narrow operational permissions without handing over secrets or maintaining intermediate servers.
December 25, 2026 · causaLens Labs
Say you have a coding agent that builds features, runs tests, and helps operate your stack. You want it to inspect production logs when something breaks, deploy merged commits, and cut signed releases. Most teams wire that up the same way: they hand the agent secrets. An SSH key for the production host, a cloud service account, a release signing key, a GitHub token with write access, or an MCP integration carrying broad OAuth scopes.
That creates a fundamental mismatch. Secrets grant blanket permissions, while real operational tasks need narrow ones.
Even with solid secret hygiene (short-lived tokens, secret managers, or host-side credential proxies that keep raw keys off disk), a credential still carries whatever authority the upstream service grants it. An SSH key cannot tell the difference between tailing a log file and modifying a running database. A GitHub write token does not distinguish publishing a reviewed release from pushing straight to main . A production cloud service account does not check whether the code being deployed ever passed review.
Put a probabilistic model behind a blanket credential, feed it untrusted inputs like issue comments, web pages, and third-party dependencies, and you are one prompt injection or hallucinated flag away from a real incident.
The traditional fix, and why teams skip it
Security engineers have known the textbook solution to blanket credentials for decades: put a narrow, deterministic boundary in front of the secret.
Instead of giving a caller an SSH key, give it an endpoint that only returns the last few hundred lines of an allowlisted service log. Instead of giving it a deploy key, give it an endpoint that verifies a commit is merged on main and runs one fixed deploy script. Instead of giving it a mail API key, give it an endpoint that can only email ops@example.com .
That is clean least privilege, and almost nobody builds it for AI agents.
Enforcing fine-grained permissions normally requires an intermediate service : a custom microservice, an internal API gateway, a bespoke MCP server, or a locked-down CI webhook. Every narrow capability you want to grant carries an infrastructure tax. Someone has to write the server, wire up authentication and authorization, provision hosting, store secrets in yet another place, monitor uptime, patch dependencies, and own it in production.
Worse, the agent cannot help you build or iterate on those guardrails, because every new capability requires shipping and operating backend infrastructure. Faced with that friction, teams default to one of two bad choices: hand the agent the raw secret and hope prompts hold the line, or lock the agent out of the operational work where it would actually save hours.
You can get all the granularity of a dedicated intermediate service without hosting or operating a server at all .
Instead of running a standing API in front of your secrets, package each narrow operation as a small, reviewed script that runs on demand inside its own ephemeral microVM . The calling agent never gets the secrets. It only gets permission to invoke named actions with typed JSON inputs (and files, when needed).
The calling agent holds zero production keys. Deterministic, human-reviewed scripts execute inside disposable microVMs that hold the credentials, run once, and disappear. This architecture changes four things at once:
Deterministic code enforces the boundary, not prompts. Each action defines a strict JSON Schema for its inputs and runs plain code (Bash, Python, Go, whatever fits). Prompt injection inside the calling agent cannot talk a 30-line script into doing something it was not coded to do. Even if the calling agent is completely hijacked, the worst it can do is call an allowlisted action with schema-valid arguments.
You can express domain rules that IAM never could. Cloud IAM policies and OAuth scopes operate on coarse resources. A short script can enforce the exact operational invariants your team actually cares about: “only deploy first-parent merge commits on main ,” “refuse any version older than the latest changelog entry,” “strip credentials from the environment before running third-party build steps,” or “only mail ops@example.com .”
Full microVM flexibility with zero standing infrastructure. An action runs inside a versioned microVM image with whatever runtime, CLI tools, egress allowlist, and secrets it needs. When called, a fresh VM spins up, executes the script once in a clean working directory, returns structured JSON and output files, and vanishes. There is no long-running API server to deploy, scale, monitor, or patch.
Agents can write the actions themselves. Because an action is just a schema and a short script rather than a hosted API with auth and deployment manifests, you do not have to author every guardrail by hand. An agent can draft a new action (or refine an existing one) and propose it. Nothing builds, runs, or touches a single secret until a human developer inspects the complete diff, script included, and approves that exact revision. You get the speed of agent-authored automation with the safety of human-reviewed deterministic code.
For read-only actions, calls can run immediately. For high-stakes actions like deployments or releases, the action can require a human approver to inspect the exact JSON input and attached files before the action VM even boots.
Case study: operating production with zero keys
We run this pattern ourselves for our own engineering stack. Our developer agent builds features, runs release candidates, helps debug our internal production host, deploys our public package catalog, and cuts signed releases of Computronium.
Under a traditional secret-based setup, doing those jobs would require handing the agent a frightening pile of credentials:
Root SSH access to our internal production host
A production Google Cloud service account key
Our release binary signing private key
A GitHub token with write access to our public repository
An SSH push key for the public repository
Instead, our developer agent holds none of them . Every one of those credentials lives inside a locked-down ops action VM, exposed to the developer agent exclusively through four narrow actions:
Look at how small and readable one of these actions is in practice. Here is the schema for catalog_deploy :
description : Deploy the package catalog from one commit on main.
timeout : 1800
approvers :
- eng-lead
input_schema :
type : object
required : [ commit]
additionalProperties : false
properties :
commit :
type : string
pattern : "^[0-9a-f]{40}$"
test :
type : boolean
And the core of its run script is roughly twenty lines of shell:
# Verify in the action script that the commit is a merged
# first-parent commit on main, never trusting an unmerged branch.
git clone -q --depth 50 --branch main " $REPO_URL " ~/repo
cd ~/repo
git rev-list --first-parent HEAD | grep -x " $commit " || {
echo " $commit is not one of main's latest merges" > " $here /error.txt"
exit 1
}
git checkout -q " $commit "
# Strip credentials before running third-party build steps.
env -u SSH_AUTH_SOCK -u GCLOUD_KEY_JSON mise run go:generate
# Dry-run checks build and login without changing production.
[[ " $test " == "true" ]] && mode = --dry-run || mode =
mise exec -- infra/catalog/deploy.sh $mode
Notice what happens to the blast radius. Suppose our developer agent reads a malicious pull request comment or gets steered off course during a debugging session. Because it holds zero production keys, there is nothing to exfiltrate and no raw shell into production. At worst, it can inspect logs from an allowlisted service, or submit a deploy request for a commit that is already merged on main , which immediately stops in a human’s inbox showing the exact commit SHA before any VM starts.
Meanwhile, day-to-day debugging actually gets faster . The agent can call prod_status on its own the moment a deploy looks suspicious, pull the exact error lines from a service log, and diagnose the issue without waiting on a human to grant temporary SSH access.
Details that make this architecture hold up
Turning ephemeral action microVMs from a neat idea into something you can trust with production comes down to a handful of practical safeguards:
Group actions strictly by shared secrets. An action VM’s actions share its image, egress allowlist, and secret bindings. Put actions in the same VM only when they genuinely require the same credentials. A mail-sending action should never share a VM with a release signing key.
Keep defense in depth inside the action VM. Even the action VM does not need raw private keys sitting on disk. Host-side HTTPS proxies can swap opaque credential placeholders only for allowlisted hosts, and server-side SSH signing lets ssh and git authenticate without the private key ever entering the guest. Inside the script itself, unsetting environment secrets before invoking third-party build tools stops supply-chain leaks at build time.
Make code review tamper-resistant. If agents can propose action scripts, the review flow has to treat every byte seriously. Show the full diff of every file, mark executable files explicitly, and surface hidden or non-printable Unicode characters so nothing can slip past a human reviewer.
Keep logs separate from caller outputs. A script’s stdout and stderr can easily leak sensitive details during debugging. Restricting raw execution logs to human developers while returning only explicit output.json and output files to the calling agent closes an easy exfiltration path.
Bake in a dry-run flag. Giving every mutating action an optional test: true input lets the script execute the exact same input validation, authentication, and build steps up to the final side effect. You can test a new action end to end before it ever touches a real system.
Layer time-bounded access on top. Even narrow actions do not need to be callable around the clock. Placing sensitive actions behind temporary, session-scoped grants lets an agent request access only for the duration of an incident or release window.
How this works in Computronium
This is the model we built into Computronium as Actions .
An action VM is defined with a vm.yaml (base image, tools, integrations, egress allowlist, concurrency slots) and one directory per action containing action.yaml and an executable run script. Workers can draft and propose new action VMs or edits directly via compc actions , and a human developer reviews the full diff, including executable flags and hidden-character checks, before approving.
At runtime, Computronium handles the rest:
Validated inputs and files: Every call is checked against input_schema and can pass files in and out, so actions can accept build artifacts or return service logs and generated reports.
Per-call approvals and live logs: Actions with approvers pause in the approver’s inbox and thread, showing the exact JSON payload and input files before any VM boots, then stream live execution logs to developers.
Time-bounded grants and auditability: Actions can be granted permanently to a worker or gated behind an escalation profile for temporary, thread-scoped access. Computronium’s Home view graphs every worker, action, action VM, and integration so you can verify at a glance that raw secrets stay isolated behind actions.
Read the Security architecture docs for the full microVM, action VM, and secret isolation model, or install Computronium on macOS, Linux, or Windows with a single command.
Runs on macOS, Linux, and Windows.
GitHub computronium Sovereign swarms of digital workers.
