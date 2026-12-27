---
source: "https://github.com/rshetty/miser"
hn_url: "https://news.ycombinator.com/item?id=51071605"
title: "Miser – A security-first AI Gateway that saves you real money"
article_title: "GitHub - rShetty/miser: An AI Gateway that saves you money · GitHub"
image: "https://opengraph.githubassets.com/25a1d95055664e5074211d9179a82bfeee079184ffe4363a469ce2def37dcad2/rShetty/miser"
author: "rshetty"
captured_at: "2026-12-27T08:17:48Z"
capture_tool: "hn-digest"
hn_id: 51071605
score: 2
comments: 0
posted_at: "2026-12-27T08:05:41Z"
tags:
  - hacker-news
---

# Miser – A security-first AI Gateway that saves you real money

- HN: [51071605](https://news.ycombinator.com/item?id=51071605)
- Source: [github.com](https://github.com/rshetty/miser)
- Score: 2
- Comments: 0
- Posted: 2026-12-27T08:05:41Z

## Translation

Title: Miser – A security-first AI Gateway that saves you real money
Article title: GitHub - rShetty/miser: An AI Gateway that saves you money · GitHub
Description: An AI Gateway that saves you money. Contribute to rShetty/miser development by creating an account on GitHub.

Article text:
GitHub - rShetty/miser: An AI Gateway that saves you money · GitHub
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
rShetty
miser Public Notifications You must be signed in to change notification settings
Star 5 ( 5 ) You must be signed in to star a repository
An AI Gateway that saves you money
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
328 Commits 328 Commits Folders and files
.cargo .cargo .github/ workflows .github/ workflows addons addons config config crates crates deploy deploy docs docs evals evals experiments/ blood-classifier experiments/ blood-classifier formal/ lean formal/ lean prototypes/ typescript prototypes/ typescript scripts scripts spec spec ~/ .hermes ~/ .hermes .dockerignore .dockerignore .gitignore .gitignore .gitleaks.toml .gitleaks.toml Cargo.lock Cargo.lock Cargo.toml Cargo.toml Dockerfile Dockerfile LICENSE LICENSE README.md README.md deny.toml deny.toml opencode2 opencode2 start_server.sh start_server.sh stop_server.sh stop_server.sh trivy-secret.yaml trivy-secret.yaml View all files Repository files navigation
Miser is an open-source, Rust-based AI gateway that intelligently routes
OpenAI-compatible chat requests through OpenRouter. Powered by
Jev
(TypeSafe's System One evaluation model), Miser classifies request complexity
and routes to the model configured for that tier. Optional catalog routing can
select cheaper eligible models.
Routing accuracy : one measured Jev run achieved 89.7% exact and 100%
adjacent tier accuracy on 116 held-out cases, with 6.9% under-routing.
Output quality : a historical 10-case benchmark scored Miser at 0.97 mean
quality (90% pass) vs 0.90 (70% pass) for OpenRouter Auto. Results vary by
workload and tier models.
Cost : routing can reduce spend versus a strong fixed model. One Jev
classification benchmark estimated ~$0.05 per 1,000 classifications.
Built-in controls : inline data-loss prevention (DLP), exact and semantic
caching, quality-gate escalation, budgets/quotas, per-key policies, and
hot-reloadable DLP policies. DLP and semantic caching are off by default.
Full results and methodology: Benchmarks ,
Quality , and Evaluation Methodology .
Architecture and runtime behavior
High-Level Design · Low-Level Design
Security Model · Operations Runbook
Get an OpenRouter API key and, for Jev classification, a key from the
TypeSafe Console . A
Vercel AI Gateway key requires
changing the endpoint settings as described in the install guide.
export OPENROUTER_API_KEY= ' replace-with-your-openrouter-key '
export JEV_API_KEY= ' replace-with-your-typesafe-key '
export MISER_ADMIN_KEY= " $( openssl rand -hex 32 ) "
# Keep the local listener private.
sed ' s/^host = "0.0.0.0"/host = "127.0.0.1"/ ' config/miser.toml > miser.local.toml
cargo run -p miser-gateway -- --config miser.local.toml
In another terminal, run curl -fsS http://127.0.0.1:8787/health/live . The
binary reads the process environment, not .env itself. To persist credentials,
issue client keys, or use ./start_server.sh (which sources .env and requires
an existing key-store file), follow the install guide.
classifier.mode = "heuristic" needs no classifier key; OpenRouter still
requires its provider key.
For keys, admin API, agent wiring (OpenCode, OMP, OpenAI-compatible clients),
and troubleshooting, follow the Install Guide .
Admin endpoints (API keys, DLP policies, catalog, audit, usage): see
Authentication , DLP , and the
Operations Runbook .
The included Dockerfile creates a non-root image. deploy/miser.service
provides a hardened systemd unit. Set up the config, mode-600 environment
file, and writable state directory before starting it. See the
Operations Runbook for deployment, backups, and failure
diagnosis.
cargo fmt --all
cargo check --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
Prototype
The original Bun/TypeScript prototype is preserved under
prototypes/typescript for comparison and migration reference.
An AI Gateway that saves you money
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

An AI Gateway that saves you money. Contribute to rShetty/miser development by creating an account on GitHub.

GitHub - rShetty/miser: An AI Gateway that saves you money · GitHub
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
rShetty
miser Public Notifications You must be signed in to change notification settings
Star 5 ( 5 ) You must be signed in to star a repository
An AI Gateway that saves you money
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
328 Commits 328 Commits Folders and files
.cargo .cargo .github/ workflows .github/ workflows addons addons config config crates crates deploy deploy docs docs evals evals experiments/ blood-classifier experiments/ blood-classifier formal/ lean formal/ lean prototypes/ typescript prototypes/ typescript scripts scripts spec spec ~/ .hermes ~/ .hermes .dockerignore .dockerignore .gitignore .gitignore .gitleaks.toml .gitleaks.toml Cargo.lock Cargo.lock Cargo.toml Cargo.toml Dockerfile Dockerfile LICENSE LICENSE README.md README.md deny.toml deny.toml opencode2 opencode2 start_server.sh start_server.sh stop_server.sh stop_server.sh trivy-secret.yaml trivy-secret.yaml View all files Repository files navigation
Miser is an open-source, Rust-based AI gateway that intelligently routes
OpenAI-compatible chat requests through OpenRouter. Powered by
Jev
(TypeSafe's System One evaluation model), Miser classifies request complexity
and routes to the model configured for that tier. Optional catalog routing can
select cheaper eligible models.
Routing accuracy : one measured Jev run achieved 89.7% exact and 100%
adjacent tier accuracy on 116 held-out cases, with 6.9% under-routing.
Output quality : a historical 10-case benchmark scored Miser at 0.97 mean
quality (90% pass) vs 0.90 (70% pass) for OpenRouter Auto. Results vary by
workload and tier models.
Cost : routing can reduce spend versus a strong fixed model. One Jev
classification benchmark estimated ~$0.05 per 1,000 classifications.
Built-in controls : inline data-loss prevention (DLP), exact and semantic
caching, quality-gate escalation, budgets/quotas, per-key policies, and
hot-reloadable DLP policies. DLP and semantic caching are off by default.
Full results and methodology: Benchmarks ,
Quality , and Evaluation Methodology .
Architecture and runtime behavior
High-Level Design · Low-Level Design
Security Model · Operations Runbook
Get an OpenRouter API key and, for Jev classification, a key from the
TypeSafe Console . A
Vercel AI Gateway key requires
changing the endpoint settings as described in the install guide.
export OPENROUTER_API_KEY= ' replace-with-your-openrouter-key '
export JEV_API_KEY= ' replace-with-your-typesafe-key '
export MISER_ADMIN_KEY= " $( openssl rand -hex 32 ) "
# Keep the local listener private.
sed ' s/^host = "0.0.0.0"/host = "127.0.0.1"/ ' config/miser.toml > miser.local.toml
cargo run -p miser-gateway -- --config miser.local.toml
In another terminal, run curl -fsS http://127.0.0.1:8787/health/live . The
binary reads the process environment, not .env itself. To persist credentials,
issue client keys, or use ./start_server.sh (which sources .env and requires
an existing key-store file), follow the install guide.
classifier.mode = "heuristic" needs no classifier key; OpenRouter still
requires its provider key.
For keys, admin API, agent wiring (OpenCode, OMP, OpenAI-compatible clients),
and troubleshooting, follow the Install Guide .
Admin endpoints (API keys, DLP policies, catalog, audit, usage): see
Authentication , DLP , and the
Operations Runbook .
The included Dockerfile creates a non-root image. deploy/miser.service
provides a hardened systemd unit. Set up the config, mode-600 environment
file, and writable state directory before starting it. See the
Operations Runbook for deployment, backups, and failure
diagnosis.
cargo fmt --all
cargo check --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
Prototype
The original Bun/TypeScript prototype is preserved under
prototypes/typescript for comparison and migration reference.
An AI Gateway that saves you money
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
