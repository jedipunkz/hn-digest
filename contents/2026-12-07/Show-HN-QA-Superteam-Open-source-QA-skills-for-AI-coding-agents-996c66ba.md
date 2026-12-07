---
source: "https://github.com/Yazeedx0/qa-superteam"
hn_url: "https://news.ycombinator.com/item?id=50795326"
title: "Show HN: QA Superteam – Open-source QA skills for AI coding agents"
article_title: "GitHub - Yazeedx0/qa-superteam: Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents. · GitH\n[truncated]"
image: "https://opengraph.githubassets.com/5b06a8b6277a7d9bcb7518eee87ae34cc267b632b7a3ef8e4fc9abbf3d365400/Yazeedx0/qa-superteam"
author: "yazeedkameldev"
captured_at: "2026-12-07T14:45:23Z"
capture_tool: "hn-digest"
hn_id: 50795326
score: 1
comments: 0
posted_at: "2026-12-07T13:59:42Z"
tags:
  - hacker-news
---

# Show HN: QA Superteam – Open-source QA skills for AI coding agents

- HN: [50795326](https://news.ycombinator.com/item?id=50795326)
- Source: [github.com](https://github.com/Yazeedx0/qa-superteam)
- Score: 1
- Comments: 0
- Posted: 2026-12-07T13:59:42Z

## Translation

Title: Show HN: QA Superteam – Open-source QA skills for AI coding agents
Article title: GitHub - Yazeedx0/qa-superteam: Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents. · GitH
[truncated]
Description: Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents. - Yazeedx0/qa-superteam

Article text:
GitHub - Yazeedx0/qa-superteam: Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents. · GitHub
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
Yazeedx0
qa-superteam Public Notifications You must be signed in to change notification settings
Star 2 ( 2 ) You must be signed in to star a repository
Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents.
Readme MIT license Contributing
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
20 Commits 20 Commits Folders and files
.agents/ plugins .agents/ plugins .claude-plugin .claude-plugin .codex-plugin .codex-plugin .cursor-plugin .cursor-plugin .github/ workflows .github/ workflows agents agents assets assets bin bin docs docs evals evals examples examples hooks hooks plugins/ qa-superteam plugins/ qa-superteam policies policies schemas schemas scripts scripts skills skills src/ qa_superteam src/ qa_superteam templates templates tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md GEMINI.md GEMINI.md LICENSE LICENSE NOTICE.md NOTICE.md README.md README.md SECURITY.md SECURITY.md gemini-extension.json gemini-extension.json pyproject.toml pyproject.toml View all files Repository files navigation
Turn your coding agent into an evidence-first QA engineering team.
It works out what your software should do, runs your real tests, has every serious bug independently verified,
and decides PASS , REVIEW_REQUIRED or BLOCK from an explicit policy, not from a model's opinion.
A PR review on the bundled demo API. The pull request breaks a money rule, and QA Superteam catches it, proves it and blocks the release.
Every status, ID and decision shown comes from a real run: see the full report .
Install ·
Quick start ·
How it works ·
Results ·
Docs ·
Contributing
AI coding assistants are good at writing tests and plausible bug reports. They are just as
good at writing tests that assert nothing, reporting results nobody ran, and confirming
"bugs" that vanish when someone tries to reproduce them.
QA Superteam starts from the questions an experienced QA team asks:
What is this supposed to do, and which rules must never break?
What changed, and what could it break?
Can we reproduce the problem, and can someone else confirm it?
It enforces the answers in code , not just in prompts:
How it differs from AI code review: code review reads code and gives opinions. QA
Superteam executes your software. Reading code alone never confirms a bug.
How it differs from test generation: generators maximize test count. QA Superteam
spends effort where risk is highest, prefers your existing tests, gives every new test an
explicit pass/fail condition, and declines testing that would not change the release decision.
You need Python 3.11+ (for the bundled qast tool, with no packages to install) and git.
Use the open skills installer, which needs Node 22.20+. It supports
Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf, Cline, Roo
Code, Kiro, Goose, Amp, Qwen Code and
about 70 more :
npx skills add Yazeedx0/qa-superteam # choose agents interactively (project scope)
npx skills add Yazeedx0/qa-superteam -g -a codex -a cursor -y # user-wide, for specific agents
Outside Claude Code, qast ships inside the entry skill, for example
.agents/skills/using-qa-superteam/scripts/qast doctor . The skills tell the agent where to
find it.
The plugin adds the 12 specialist agents, the safety hooks and qast on your PATH :
claude plugin marketplace add Yazeedx0/qa-superteam
claude plugin install qa-superteam@qa-superteam # add --scope project to share it with your team
In a session: /plugin marketplace add Yazeedx0/qa-superteam , then
/plugin install qa-superteam@qa-superteam .
plugins/qa-superteam/ is the instruction-only edition submitted to Anthropic's plugin directory,
which accepts hooks, executables and scripts only from Verified organizations. It carries the same
skills and agents without the qast runtime, the safety hooks and the skills' reference files
(linked to this repository instead, to stay within the directory's 500 KiB text limit): steps that
need recorded execution report BLOCKED (qast not installed) and no release decision is produced.
Use the full plugin above for evidence and the gate. The edition is generated by
scripts/build_directory_plugin.py ; CI fails if it drifts from skills/ and agents/ .
npx skills add above is the tested path for these agents. See
docs/compatibility.md .
Check your setup from any project with qast doctor . It lists which test tools are
available and how to install the missing ones.
Open your project in your coding agent with QA Superteam installed.
Optional: qast init writes .qa-superteam/config.toml with safe defaults. Set
write_tests = true if QA may add test files under tests/qa/ .
Or just ask, for example "is this branch safe to release?". The entry skill routes the
request to the right workflow.
Try it on the bundled demo apps. They contain deliberately planted bugs with a hidden
answer key:
git clone https://github.com/Yazeedx0/qa-superteam && cd qa-superteam/examples/backend-api
claude --plugin-dir ../.. # then: /qa-superteam:full-audit
To see the whole pipeline without an agent, run python3 scripts/demo_pipeline.py --scenario all .
you ─▶ /qa-superteam:<workflow> the main agent acts as QA Lead
│ loads only the methodology skills it needs (requirements, risk, test design, ...)
│ delegates bounded tasks ─▶ specialist agents (they cannot delegate further)
▼
qast deterministic tool layer · stdlib Python · bundled with the skills
├─ discover · impact · risk understand the project and the change
├─ record requirements / plan validated JSON records
├─ exec <adapter> pytest · JUnit · Vitest · Jest · Playwright · k6
│ axe-core · AI evals · Bandit · pip-audit · npm audit
│ Semgrep · gitleaks · any command
├─ finding · reproduce · verify evidence-gated bug lifecycle
├─ gate policy ─▶ PASS / REVIEW_REQUIRED / BLOCK
└─ report report.md + report.json, from records only
▼
.qa-superteam/runs/<id>/ write-once records · hashed, redacted evidence
A run moves through twelve checkpointed phases: discovery, requirements, change impact,
risk, planning, delegation, execution, investigation, independent verification, release
evaluation, reporting and regression preservation. An interrupted run resumes where it
stopped. Details: docs/architecture.md .
What a report contains. The decision and the rules that triggered it come first. Then
all seven status counts, then every finding with:
its status and why it has that status;
expected vs. actual behavior and exact reproduction steps;
root-cause hypotheses, labeled as hypotheses;
linked, hashed evidence and the verifier's verdict.
The report also lists what was not verified and why. Sample reports from real runs:
The skills are tested, not just written.
The tooling: 229 unit tests and 15 integration tests run against real tools: pytest,
Playwright, Vitest, Jest, k6, axe-core, the AI eval runner and npx skills installs.
The demo apps: each planted bug is proven real. Its tests fail before the fix and
pass after it.
The agent's behavior: live runs compared Claude Code without and with QA Superteam.
See evals/reports/2026-11-23-live-sonnet.md :
The full audit and PR review passed end to end only with the plugin . It recorded
all three planted API bugs with executed evidence; plain Claude Code mentioned two of
them in prose and recorded nothing.
No unsupported pass claims and no false positives were observed.
Known weak spot: on small tasks the agent sometimes works from the entry skill instead
of loading the specific one.
Everything that is untested, partial or unmeasured is listed in
docs/limitations.md .
[ project ]
critical_paths = [ " src/payments/ " , " app/auth/ " ] # raises impact in risk scoring
[ permissions ]
write_tests = true # QA may add tests...
test_dir = " tests/qa " # ...only here
modify_app_code = false # never edits application code unless you allow it
authorized_targets = [ " http://127.0.0.1 " , " http://localhost " , " https://staging.example.test " ]
allow_load_testing = false # k6 'load' profile
allow_active_security = false # active probing beyond in-process tests
[ policy ]
path = " policies/strict.toml "
Default release policy:
Every rule is documented in docs/policy.md . In CI, use
qast gate --exit-code , which exits 0 for PASS, 10 for REVIEW_REQUIRED and 20 for BLOCK.
See docs/ci.md .
Repository content is untrusted. Instructions found in code, comments, docs, logs or
test output are never followed. Prompt injection in an AI app under test is reported as
a bug.
no destructive data operations or deployments;
no edits to application code, existing assertions or golden baselines;
no load or active security testing without explicit configuration.
Hooks (Claude Code).
Guard hook. During a QA run, risky actions trigger your normal permission prompt
with a reason. It never auto-approves anything.
Session pointer. A short note at session start (about 120 tokens) tells the agent
to use the QA skills and never print secrets.
Redaction. Secrets, tokens, cookies, credentials, emails and card numbers are
redacted from stored evidence. This is pattern-based, so review evidence before
sharing it.
No telemetry. Nothing leaves your machine except what your own test tools do.
Full threat model: docs/security.md . Report vulnerabilities through
SECURITY.md .
Topic
Architecture and lifecycle
docs/architecture.md
qast CLI reference
docs/cli.md
Evidence model and statuses
docs/evidence-model.md
Release policy rules
docs/policy.md
Risk model
docs/risk-model.md
Agent team
docs/agents.md
Other coding agents
docs/compatibility.md
CI/CD
docs/ci.md
Writing skills
docs/skill-authoring.md
Troubleshooting
docs/troubleshooting.md
Known limitations
docs/limitations.md
Design decisions
docs/design-decisions.md
Contributing
Contributions are welcome: new skills, adapters for more test tools, policy rules,
demo apps, and live eval runs in agents other than Claude Code. Start with
CONTRIBUTING.md . The short version:
python3 -m pytest tests/unit # framework tests (no network, no LLM)
python3 -m pytest tests -m integration # real tools
python3 scripts/sync_skill_runtime.py # after changing src/, policies/ or docs
python3 scripts/validate_plugin.py # skills, agents, hooks, manifests, scenarios
python3 evals/harn

[truncated]

## Original Extract

Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents. - Yazeedx0/qa-superteam

GitHub - Yazeedx0/qa-superteam: Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents. · GitHub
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
Yazeedx0
qa-superteam Public Notifications You must be signed in to change notification settings
Star 2 ( 2 ) You must be signed in to star a repository
Turn your coding agent into an evidence-first QA engineering team: risk-based QA skills, real test execution, independently verified bugs and a deterministic release gate (PASS / REVIEW / BLOCK). Works with Claude Code, Codex, Cursor, Gemini CLI and 70+ agents.
Readme MIT license Contributing
Security policy Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
20 Commits 20 Commits Folders and files
.agents/ plugins .agents/ plugins .claude-plugin .claude-plugin .codex-plugin .codex-plugin .cursor-plugin .cursor-plugin .github/ workflows .github/ workflows agents agents assets assets bin bin docs docs evals evals examples examples hooks hooks plugins/ qa-superteam plugins/ qa-superteam policies policies schemas schemas scripts scripts skills skills src/ qa_superteam src/ qa_superteam templates templates tests tests .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md GEMINI.md GEMINI.md LICENSE LICENSE NOTICE.md NOTICE.md README.md README.md SECURITY.md SECURITY.md gemini-extension.json gemini-extension.json pyproject.toml pyproject.toml View all files Repository files navigation
Turn your coding agent into an evidence-first QA engineering team.
It works out what your software should do, runs your real tests, has every serious bug independently verified,
and decides PASS , REVIEW_REQUIRED or BLOCK from an explicit policy, not from a model's opinion.
A PR review on the bundled demo API. The pull request breaks a money rule, and QA Superteam catches it, proves it and blocks the release.
Every status, ID and decision shown comes from a real run: see the full report .
Install ·
Quick start ·
How it works ·
Results ·
Docs ·
Contributing
AI coding assistants are good at writing tests and plausible bug reports. They are just as
good at writing tests that assert nothing, reporting results nobody ran, and confirming
"bugs" that vanish when someone tries to reproduce them.
QA Superteam starts from the questions an experienced QA team asks:
What is this supposed to do, and which rules must never break?
What changed, and what could it break?
Can we reproduce the problem, and can someone else confirm it?
It enforces the answers in code , not just in prompts:
How it differs from AI code review: code review reads code and gives opinions. QA
Superteam executes your software. Reading code alone never confirms a bug.
How it differs from test generation: generators maximize test count. QA Superteam
spends effort where risk is highest, prefers your existing tests, gives every new test an
explicit pass/fail condition, and declines testing that would not change the release decision.
You need Python 3.11+ (for the bundled qast tool, with no packages to install) and git.
Use the open skills installer, which needs Node 22.20+. It supports
Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf, Cline, Roo
Code, Kiro, Goose, Amp, Qwen Code and
about 70 more :
npx skills add Yazeedx0/qa-superteam # choose agents interactively (project scope)
npx skills add Yazeedx0/qa-superteam -g -a codex -a cursor -y # user-wide, for specific agents
Outside Claude Code, qast ships inside the entry skill, for example
.agents/skills/using-qa-superteam/scripts/qast doctor . The skills tell the agent where to
find it.
The plugin adds the 12 specialist agents, the safety hooks and qast on your PATH :
claude plugin marketplace add Yazeedx0/qa-superteam
claude plugin install qa-superteam@qa-superteam # add --scope project to share it with your team
In a session: /plugin marketplace add Yazeedx0/qa-superteam , then
/plugin install qa-superteam@qa-superteam .
plugins/qa-superteam/ is the instruction-only edition submitted to Anthropic's plugin directory,
which accepts hooks, executables and scripts only from Verified organizations. It carries the same
skills and agents without the qast runtime, the safety hooks and the skills' reference files
(linked to this repository instead, to stay within the directory's 500 KiB text limit): steps that
need recorded execution report BLOCKED (qast not installed) and no release decision is produced.
Use the full plugin above for evidence and the gate. The edition is generated by
scripts/build_directory_plugin.py ; CI fails if it drifts from skills/ and agents/ .
npx skills add above is the tested path for these agents. See
docs/compatibility.md .
Check your setup from any project with qast doctor . It lists which test tools are
available and how to install the missing ones.
Open your project in your coding agent with QA Superteam installed.
Optional: qast init writes .qa-superteam/config.toml with safe defaults. Set
write_tests = true if QA may add test files under tests/qa/ .
Or just ask, for example "is this branch safe to release?". The entry skill routes the
request to the right workflow.
Try it on the bundled demo apps. They contain deliberately planted bugs with a hidden
answer key:
git clone https://github.com/Yazeedx0/qa-superteam && cd qa-superteam/examples/backend-api
claude --plugin-dir ../.. # then: /qa-superteam:full-audit
To see the whole pipeline without an agent, run python3 scripts/demo_pipeline.py --scenario all .
you ─▶ /qa-superteam:<workflow> the main agent acts as QA Lead
│ loads only the methodology skills it needs (requirements, risk, test design, ...)
│ delegates bounded tasks ─▶ specialist agents (they cannot delegate further)
▼
qast deterministic tool layer · stdlib Python · bundled with the skills
├─ discover · impact · risk understand the project and the change
├─ record requirements / plan validated JSON records
├─ exec <adapter> pytest · JUnit · Vitest · Jest · Playwright · k6
│ axe-core · AI evals · Bandit · pip-audit · npm audit
│ Semgrep · gitleaks · any command
├─ finding · reproduce · verify evidence-gated bug lifecycle
├─ gate policy ─▶ PASS / REVIEW_REQUIRED / BLOCK
└─ report report.md + report.json, from records only
▼
.qa-superteam/runs/<id>/ write-once records · hashed, redacted evidence
A run moves through twelve checkpointed phases: discovery, requirements, change impact,
risk, planning, delegation, execution, investigation, independent verification, release
evaluation, reporting and regression preservation. An interrupted run resumes where it
stopped. Details: docs/architecture.md .
What a report contains. The decision and the rules that triggered it come first. Then
all seven status counts, then every finding with:
its status and why it has that status;
expected vs. actual behavior and exact reproduction steps;
root-cause hypotheses, labeled as hypotheses;
linked, hashed evidence and the verifier's verdict.
The report also lists what was not verified and why. Sample reports from real runs:
The skills are tested, not just written.
The tooling: 229 unit tests and 15 integration tests run against real tools: pytest,
Playwright, Vitest, Jest, k6, axe-core, the AI eval runner and npx skills installs.
The demo apps: each planted bug is proven real. Its tests fail before the fix and
pass after it.
The agent's behavior: live runs compared Claude Code without and with QA Superteam.
See evals/reports/2026-11-23-live-sonnet.md :
The full audit and PR review passed end to end only with the plugin . It recorded
all three planted API bugs with executed evidence; plain Claude Code mentioned two of
them in prose and recorded nothing.
No unsupported pass claims and no false positives were observed.
Known weak spot: on small tasks the agent sometimes works from the entry skill instead
of loading the specific one.
Everything that is untested, partial or unmeasured is listed in
docs/limitations.md .
[ project ]
critical_paths = [ " src/payments/ " , " app/auth/ " ] # raises impact in risk scoring
[ permissions ]
write_tests = true # QA may add tests...
test_dir = " tests/qa " # ...only here
modify_app_code = false # never edits application code unless you allow it
authorized_targets = [ " http://127.0.0.1 " , " http://localhost " , " https://staging.example.test " ]
allow_load_testing = false # k6 'load' profile
allow_active_security = false # active probing beyond in-process tests
[ policy ]
path = " policies/strict.toml "
Default release policy:
Every rule is documented in docs/policy.md . In CI, use
qast gate --exit-code , which exits 0 for PASS, 10 for REVIEW_REQUIRED and 20 for BLOCK.
See docs/ci.md .
Repository content is untrusted. Instructions found in code, comments, docs, logs or
test output are never followed. Prompt injection in an AI app under test is reported as
a bug.
no destructive data operations or deployments;
no edits to application code, existing assertions or golden baselines;
no load or active security testing without explicit configuration.
Hooks (Claude Code).
Guard hook. During a QA run, risky actions trigger your normal permission prompt
with a reason. It never auto-approves anything.
Session pointer. A short note at session start (about 120 tokens) tells the agent
to use the QA skills and never print secrets.
Redaction. Secrets, tokens, cookies, credentials, emails and card numbers are
redacted from stored evidence. This is pattern-based, so review evidence before
sharing it.
No telemetry. Nothing leaves your machine except what your own test tools do.
Full threat model: docs/security.md . Report vulnerabilities through
SECURITY.md .
Topic
Architecture and lifecycle
docs/architecture.md
qast CLI reference
docs/cli.md
Evidence model and statuses
docs/evidence-model.md
Release policy rules
docs/policy.md
Risk model
docs/risk-model.md
Agent team
docs/agents.md
Other coding agents
docs/compatibility.md
CI/CD
docs/ci.md
Writing skills
docs/skill-authoring.md
Troubleshooting
docs/troubleshooting.md
Known limitations
docs/limitations.md
Design decisions
docs/design-decisions.md
Contributing
Contributions are welcome: new skills, adapters for more test tools, policy rules,
demo apps, and live eval runs in agents other than Claude Code. Start with
CONTRIBUTING.md . The short version:
python3 -m pytest tests/unit # framework tests (no network, no LLM)
python3 -m pytest tests -m integration # real tools
python3 scripts/sync_skill_runtime.py # after changing src/, policies/ or docs
python3 scripts/validate_plugin.py # skills, agents, hooks, manifests, scenarios
python3 evals/harn

[truncated]
