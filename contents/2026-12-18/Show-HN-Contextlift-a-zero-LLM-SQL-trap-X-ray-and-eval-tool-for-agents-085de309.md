---
source: "https://github.com/moutasemalakkad/context-lift"
hn_url: "https://news.ycombinator.com/item?id=50958775"
title: "Show HN: Contextlift, a zero-LLM SQL trap X-ray and eval tool for agents"
article_title: "GitHub - moutasemalakkad/context-lift: CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP. · GitHub"
image: "https://repository-images.githubusercontent.com/1370402655/4912ce73-1a13-4c3a-8696-b52929a6a9e9"
author: "moutasemakkad"
captured_at: "2026-12-18T23:23:02Z"
capture_tool: "hn-digest"
hn_id: 50958775
score: 1
comments: 0
posted_at: "2026-12-18T23:12:59Z"
tags:
  - hacker-news
---

# Show HN: Contextlift, a zero-LLM SQL trap X-ray and eval tool for agents

- HN: [50958775](https://news.ycombinator.com/item?id=50958775)
- Source: [github.com](https://github.com/moutasemalakkad/context-lift)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T23:12:59Z

## Translation

Title: Show HN: Contextlift, a zero-LLM SQL trap X-ray and eval tool for agents
Article title: GitHub - moutasemalakkad/context-lift: CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP. · GitHub
Description: CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP. - moutasemalakkad/context-lift

Article text:
GitHub - moutasemalakkad/context-lift: CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP. · GitHub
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
moutasemalakkad
context-lift Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP.
moutasemalakkad.github.io/context-lift/ Topics
Readme Apache-2.0 license Code of conduct
Security policy Cite this repository Activity Stars
0 forks Report repository Use this GitHub action with your project Add this Action to an existing workflow or create a new one View on Marketplace main Branches Tags Go to file Code Open more actions menu Latest commit
59 Commits 59 Commits Folders and files
.claude/ skills/ contextlift .claude/ skills/ contextlift .gemini/ extensions/ contextlift .gemini/ extensions/ contextlift .github .github deploy deploy docs docs examples examples scripts scripts src/ context_lift src/ context_lift tests tests .dockerignore .dockerignore .env.example .env.example .gitignore .gitignore .pre-commit-hooks.yaml .pre-commit-hooks.yaml AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CITATION.cff CITATION.cff CLAUDE.md CLAUDE.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE Makefile Makefile NOTICE NOTICE README.md README.md SECURITY.md SECURITY.md action.yml action.yml llms.txt llms.txt pyproject.toml pyproject.toml server.json server.json View all files Repository files navigation
CI for the context your SQL agent reads.
Pick live SQL traps and changed answers instead of hand-writing gold sets. Every context change gets a verdict before it merges.
Quickstart · Docs & live demos · How it decides · Install
Some context helps. Some does nothing. Some makes your agent worse.
Loop: xray & lint ($0) -> pick answers (forks or blinded diff) -> paired SQL proof & PR gate -> serve via MCP or compile.
Chart scope: +23.1 (39-Q 1-run BIRD walkthrough, CI +1.2 to +43.6; follow-up +18.5 across 11 DBs, unanimous 15/3 p=0.0075, majority p=0.0044) · +2.0 LookML (102 Qs, NOT PROVEN) · -8.6 Toxicology subset (Holm p=0.087 across 3 DBs; -2.2 pooled across 450 Qs, NOT PROVEN).
uvx contextlift demo # 5-sec offline demo: no key, no cloud, real SQL + stats
pip install contextlift # core (zero dependencies: SQLite, xray, lint, stats, MCP)
pip install " contextlift[duckdb,yaml] " # extras: [bigquery] [postgres] [snowflake] [databricks] [lookml]
1 X-ray your database & lint what you have
Start without writing a single test question. contextlift xray scans your database read-only for concrete traps where two plausible SQL queries return different live answers:
$ contextlift xray --db examples/kaggledbqa/GeoNuclearData.sqlite --golds examples/kaggledbqa/GeoNuclearData.json
1. [NUMBER STORED AS TEXT] nuclear_power_plants (Capacity) [hits 3 gold(s): q15, q23, q24]
nuclear_power_plants.Capacity is stored as text: MAX(Capacity) returns '998' alphabetically vs 1,660 numerically
trap answer: '998' | clean answer: 1,660
On the public KaggleDBQA nuclear-plants database, Capacity is stored as text: sorting alphabetically returns '998' MW instead of the true maximum 1,660 MW, silently corrupting three published benchmark gold queries. xray runs four zero-LLM detectors ( NUMBER STORED AS TEXT , FAN-OUT JOIN , ORPHAN JOIN , CASE / DEAD ENUM , plus CROSS-LAYER CONFLICT across two or more semantic layers) and writes Steward-ready xray/forks.csv .
Bootstrap a spec and run lint to catch live enum mismatches and cross-layer metric conflicts (Markdown, dbt, Snowflake Semantic Views, Apache Ossie, LookML) before any model call:
contextlift init --db warehouse.duckdb --dbt .
contextlift lint --spec spec/ --dbt . --db warehouse.duckdb # 0 LLM calls; exits non-zero on refusals
2 Pick answers instead of hand-writing gold SQL
pick, don't write no SQL needed for stakeholders
For zero-gold paired comparison , review --diff runs both arms read-only, skips unchanged answers, and blinds Option A vs Option B in an offline HTML pack ( live Steward pack ). Unblind once decisions return for an ADJUDICATED verdict, golds_exhaust.csv , and needs_gold.csv (or audit a gold CSV against 17 defect classes including TEXT_NUMERIC_SORT and lock a holdout split; see Building a gold set ):
# Option A: blinded diff verdict (no upfront golds.csv):
contextlift review --sheet diff_review/diff.csv --import-decisions decisions.json --verdict
# Option B: audit a gold set (17 defect classes) and seal a holdout split:
contextlift gate --db warehouse.duckdb --golds golds.csv --clean-out golds_clean.csv
contextlift split --golds golds_clean.csv # writes curate/holdout IDs to .contextlift/ (auto-read by round)
3 Prove a change on real SQL & gate PRs
10 minutes your warehouse any agent
Run your questions twice (without context vs. with context), execute both SQL answers read-only, and get a statistical verdict with separate regression counts ( live verdict report ):
export OPENAI_API_KEY= " your-key " # or pass --predictions-control/--predictions-treatment ($0)
export CONTEXTLIFT_SIGN_KEY= " $( openssl rand -hex 32 ) " # signs .contextlift/attestation.json
contextlift round --db warehouse.duckdb --spec spec/ --golds golds_clean.csv \
--runner openai:gpt-4.1 --target-lift 50 --budget 5 \
--out round.json --attestation-out .contextlift/attestation.json # 50-pt pilot floor (small sets expect UNDERPOWERED); $5 cap
contextlift bundle # writes .contextlift/verdict.html
contextlift pr-summary --report round.json # prints the PR comment below
Swap in anthropic:MODEL , gemini , Ollama/vLLM ( --base-url ), your own agent ( --runner command ), or offline CSVs. Enforce merge gates via policy: in contextlift.yaml , export OTLP metrics ( export-otel ), or isolate broken rules ( attribute , bisect , classes , holdout-safe suggest ). Run lint automatically on every PR for $0 (pass db-path , golds-csv , and runner for CI regression rounds with --yes ; see CI setup ):
# .github/workflows/context.yml
on : pull_request
permissions : { contents: read, pull-requests: write }
jobs :
context :
runs-on : ubuntu-latest
steps :
- uses : actions/checkout@v4
- uses : moutasemalakkad/context-lift@v0.4.0 # lints, comments on the PR, fails on a refusal
with : { spec-dir: spec/, dbt-dir: . }
4 Hand proven context to your agent
Ship that exact verified context (with the same CONTEXTLIFT_SIGN_KEY set; certified means a signed HMAC-SHA256 REAL GAIN under your policy, shared key, no built-in accuracy floor, see Security ):
Claude Code, Cursor, or any MCP client: contextlift serve-mcp --spec spec/ --attestation .contextlift/attestation.json --require-signature --require-certified
Snowflake Cortex, dbt Semantic Layer, or Apache Ossie (BigQuery Knowledge Catalog users can push with spec-push ): contextlift compile --spec spec/ --target snowflake-yaml --attestation .contextlift/attestation.json
Plain-English guide to these runs: We tested contextlift on public SQL benchmarks - BIRD (multi-database text-to-SQL benchmark), BEAVER (a 97-table enterprise warehouse), thelook (public e-commerce schema), and Toxicology (multi-table scientific database). REAL GAIN / REAL LOSS means the accuracy shift was statistically unlikely by luck ( p < 0.05 ); NOT PROVEN means the difference could just be noise. Every number below is recomputed from committed run files in CI.
1. Full 22 KB bundle vs. oracle retrieval (pooled NOT PROVEN; exploratory Toxicology subset). Giving each question only its own sentence instead of all 22 KB scored -2.2 points across 450 questions (NOT PROVEN) and -8.6 points [-17.0, -0.8] on Toxicology: 7 fixed, 19 broke, nominal p = 0.0290, REAL LOSS (Holm-adjusted p = 0.087 across the 3 databases; raw file prints -7.7% per-answer vs -8.6 per-question). Run
2. Undescribed BI model (NOT PROVEN, confounded by schema mismatch). LookML read straight into rules: +2.0 points over 102 questions, p = 0.6875, NOT PROVEN. Looker's public project also says orders.id where the warehouse has orders.order_id . Run
3. Escalation prompt without control (single observation). Told to answer INSUFFICIENT rather than guess: 2 of 139 questions escalated, 1.4%. The run had no positive control, so it cannot tell a model that will not escalate from a prompt it ignores. Run
Offline 39-question K=1 walkthrough (not a held-out measurement; see held-out K=3 runs in the table below), recomputed from committed predictions with make example-bird (no key, no network):
paired ablation on 39 questions (execution accuracy)
without context : 30.8% [18.6%, 46.4%]
with context : 53.8% [38.6%, 68.4%]
lift : +23.1% [+1.2%, +43.6%] (the two rates subtracted; 95% interval on the paired difference)
context fixed : 12 questions
context broke : 3 questions
McNemar p : 0.0352 significant at 0.05
one repetition per arm: a single sample, not a measurement; run each arm again before quoting this
ruling : REAL GAIN
Every published result:
*On the 11-database BIRD K=3 follow-up, 15 questions fixed and 3 broke unanimously across all 3 reps (exact McNemar p = 0.0075); 0.0044 is the recorded question-clustered majority-vote McNemar p-value. On BEAVER the worked examples came after hand-written rules scored -0.7 on the working set. Intervals are paired score intervals. results.json names the committed file and the test behind every row.
WITHDRAWN (transparency record): an earlier worked-examples penalty on thelook was one schema, one model, one run, and a scoring bug: _cmd_classes graded 22 stored-answer hits as errors. We keep the raw run in docs/evidence/classes-thelook-cost.txt and the full postmortem in docs/how-it-works.md#results rather than erasing mistakes.
Privacy & safety Read-only SQL ( --db-role ), zero telemetry, and no warehouse rows leave your environment to model APIs (only schema, rules, and questions; Security ).
Warehouses DuckDB, SQLite, BigQuery. Postgres, Snowflake and Databricks experimental (mock-tested only; see Security ).
Context Markdown rules, dbt schema.yml and manifest.json , Snowflake Semantic Views, Apache Ossie, LookML.
Agents OpenAI, Anthropic, Gemini, Ollama or vLLM, your own CLI agent, or offline prediction CSVs.
Core measurement verbs: demo doctor gate split lint round bundle next . contextlift --help lists those eight. contextlift --help-all adds xray , blinded review --diff , MCP, and compile commands.
Quickstart · How it works · Building a gold set · CI setup · Warehouses & agents · Extending · CLI reference · Formats · Security · Contributing
src/context_lift/ is the package: 8 core verbs, every number on this page pinned by

[truncated]

## Original Extract

CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP. - moutasemalakkad/context-lift

GitHub - moutasemalakkad/context-lift: CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP. · GitHub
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
moutasemalakkad
context-lift Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
CI for the context your SQL agent reads: lint rules/dbt/semantic layers, prove SQL lift on sealed holdouts, serve certified context over MCP.
moutasemalakkad.github.io/context-lift/ Topics
Readme Apache-2.0 license Code of conduct
Security policy Cite this repository Activity Stars
0 forks Report repository Use this GitHub action with your project Add this Action to an existing workflow or create a new one View on Marketplace main Branches Tags Go to file Code Open more actions menu Latest commit
59 Commits 59 Commits Folders and files
.claude/ skills/ contextlift .claude/ skills/ contextlift .gemini/ extensions/ contextlift .gemini/ extensions/ contextlift .github .github deploy deploy docs docs examples examples scripts scripts src/ context_lift src/ context_lift tests tests .dockerignore .dockerignore .env.example .env.example .gitignore .gitignore .pre-commit-hooks.yaml .pre-commit-hooks.yaml AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CITATION.cff CITATION.cff CLAUDE.md CLAUDE.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE Makefile Makefile NOTICE NOTICE README.md README.md SECURITY.md SECURITY.md action.yml action.yml llms.txt llms.txt pyproject.toml pyproject.toml server.json server.json View all files Repository files navigation
CI for the context your SQL agent reads.
Pick live SQL traps and changed answers instead of hand-writing gold sets. Every context change gets a verdict before it merges.
Quickstart · Docs & live demos · How it decides · Install
Some context helps. Some does nothing. Some makes your agent worse.
Loop: xray & lint ($0) -> pick answers (forks or blinded diff) -> paired SQL proof & PR gate -> serve via MCP or compile.
Chart scope: +23.1 (39-Q 1-run BIRD walkthrough, CI +1.2 to +43.6; follow-up +18.5 across 11 DBs, unanimous 15/3 p=0.0075, majority p=0.0044) · +2.0 LookML (102 Qs, NOT PROVEN) · -8.6 Toxicology subset (Holm p=0.087 across 3 DBs; -2.2 pooled across 450 Qs, NOT PROVEN).
uvx contextlift demo # 5-sec offline demo: no key, no cloud, real SQL + stats
pip install contextlift # core (zero dependencies: SQLite, xray, lint, stats, MCP)
pip install " contextlift[duckdb,yaml] " # extras: [bigquery] [postgres] [snowflake] [databricks] [lookml]
1 X-ray your database & lint what you have
Start without writing a single test question. contextlift xray scans your database read-only for concrete traps where two plausible SQL queries return different live answers:
$ contextlift xray --db examples/kaggledbqa/GeoNuclearData.sqlite --golds examples/kaggledbqa/GeoNuclearData.json
1. [NUMBER STORED AS TEXT] nuclear_power_plants (Capacity) [hits 3 gold(s): q15, q23, q24]
nuclear_power_plants.Capacity is stored as text: MAX(Capacity) returns '998' alphabetically vs 1,660 numerically
trap answer: '998' | clean answer: 1,660
On the public KaggleDBQA nuclear-plants database, Capacity is stored as text: sorting alphabetically returns '998' MW instead of the true maximum 1,660 MW, silently corrupting three published benchmark gold queries. xray runs four zero-LLM detectors ( NUMBER STORED AS TEXT , FAN-OUT JOIN , ORPHAN JOIN , CASE / DEAD ENUM , plus CROSS-LAYER CONFLICT across two or more semantic layers) and writes Steward-ready xray/forks.csv .
Bootstrap a spec and run lint to catch live enum mismatches and cross-layer metric conflicts (Markdown, dbt, Snowflake Semantic Views, Apache Ossie, LookML) before any model call:
contextlift init --db warehouse.duckdb --dbt .
contextlift lint --spec spec/ --dbt . --db warehouse.duckdb # 0 LLM calls; exits non-zero on refusals
2 Pick answers instead of hand-writing gold SQL
pick, don't write no SQL needed for stakeholders
For zero-gold paired comparison , review --diff runs both arms read-only, skips unchanged answers, and blinds Option A vs Option B in an offline HTML pack ( live Steward pack ). Unblind once decisions return for an ADJUDICATED verdict, golds_exhaust.csv , and needs_gold.csv (or audit a gold CSV against 17 defect classes including TEXT_NUMERIC_SORT and lock a holdout split; see Building a gold set ):
# Option A: blinded diff verdict (no upfront golds.csv):
contextlift review --sheet diff_review/diff.csv --import-decisions decisions.json --verdict
# Option B: audit a gold set (17 defect classes) and seal a holdout split:
contextlift gate --db warehouse.duckdb --golds golds.csv --clean-out golds_clean.csv
contextlift split --golds golds_clean.csv # writes curate/holdout IDs to .contextlift/ (auto-read by round)
3 Prove a change on real SQL & gate PRs
10 minutes your warehouse any agent
Run your questions twice (without context vs. with context), execute both SQL answers read-only, and get a statistical verdict with separate regression counts ( live verdict report ):
export OPENAI_API_KEY= " your-key " # or pass --predictions-control/--predictions-treatment ($0)
export CONTEXTLIFT_SIGN_KEY= " $( openssl rand -hex 32 ) " # signs .contextlift/attestation.json
contextlift round --db warehouse.duckdb --spec spec/ --golds golds_clean.csv \
--runner openai:gpt-4.1 --target-lift 50 --budget 5 \
--out round.json --attestation-out .contextlift/attestation.json # 50-pt pilot floor (small sets expect UNDERPOWERED); $5 cap
contextlift bundle # writes .contextlift/verdict.html
contextlift pr-summary --report round.json # prints the PR comment below
Swap in anthropic:MODEL , gemini , Ollama/vLLM ( --base-url ), your own agent ( --runner command ), or offline CSVs. Enforce merge gates via policy: in contextlift.yaml , export OTLP metrics ( export-otel ), or isolate broken rules ( attribute , bisect , classes , holdout-safe suggest ). Run lint automatically on every PR for $0 (pass db-path , golds-csv , and runner for CI regression rounds with --yes ; see CI setup ):
# .github/workflows/context.yml
on : pull_request
permissions : { contents: read, pull-requests: write }
jobs :
context :
runs-on : ubuntu-latest
steps :
- uses : actions/checkout@v4
- uses : moutasemalakkad/context-lift@v0.4.0 # lints, comments on the PR, fails on a refusal
with : { spec-dir: spec/, dbt-dir: . }
4 Hand proven context to your agent
Ship that exact verified context (with the same CONTEXTLIFT_SIGN_KEY set; certified means a signed HMAC-SHA256 REAL GAIN under your policy, shared key, no built-in accuracy floor, see Security ):
Claude Code, Cursor, or any MCP client: contextlift serve-mcp --spec spec/ --attestation .contextlift/attestation.json --require-signature --require-certified
Snowflake Cortex, dbt Semantic Layer, or Apache Ossie (BigQuery Knowledge Catalog users can push with spec-push ): contextlift compile --spec spec/ --target snowflake-yaml --attestation .contextlift/attestation.json
Plain-English guide to these runs: We tested contextlift on public SQL benchmarks - BIRD (multi-database text-to-SQL benchmark), BEAVER (a 97-table enterprise warehouse), thelook (public e-commerce schema), and Toxicology (multi-table scientific database). REAL GAIN / REAL LOSS means the accuracy shift was statistically unlikely by luck ( p < 0.05 ); NOT PROVEN means the difference could just be noise. Every number below is recomputed from committed run files in CI.
1. Full 22 KB bundle vs. oracle retrieval (pooled NOT PROVEN; exploratory Toxicology subset). Giving each question only its own sentence instead of all 22 KB scored -2.2 points across 450 questions (NOT PROVEN) and -8.6 points [-17.0, -0.8] on Toxicology: 7 fixed, 19 broke, nominal p = 0.0290, REAL LOSS (Holm-adjusted p = 0.087 across the 3 databases; raw file prints -7.7% per-answer vs -8.6 per-question). Run
2. Undescribed BI model (NOT PROVEN, confounded by schema mismatch). LookML read straight into rules: +2.0 points over 102 questions, p = 0.6875, NOT PROVEN. Looker's public project also says orders.id where the warehouse has orders.order_id . Run
3. Escalation prompt without control (single observation). Told to answer INSUFFICIENT rather than guess: 2 of 139 questions escalated, 1.4%. The run had no positive control, so it cannot tell a model that will not escalate from a prompt it ignores. Run
Offline 39-question K=1 walkthrough (not a held-out measurement; see held-out K=3 runs in the table below), recomputed from committed predictions with make example-bird (no key, no network):
paired ablation on 39 questions (execution accuracy)
without context : 30.8% [18.6%, 46.4%]
with context : 53.8% [38.6%, 68.4%]
lift : +23.1% [+1.2%, +43.6%] (the two rates subtracted; 95% interval on the paired difference)
context fixed : 12 questions
context broke : 3 questions
McNemar p : 0.0352 significant at 0.05
one repetition per arm: a single sample, not a measurement; run each arm again before quoting this
ruling : REAL GAIN
Every published result:
*On the 11-database BIRD K=3 follow-up, 15 questions fixed and 3 broke unanimously across all 3 reps (exact McNemar p = 0.0075); 0.0044 is the recorded question-clustered majority-vote McNemar p-value. On BEAVER the worked examples came after hand-written rules scored -0.7 on the working set. Intervals are paired score intervals. results.json names the committed file and the test behind every row.
WITHDRAWN (transparency record): an earlier worked-examples penalty on thelook was one schema, one model, one run, and a scoring bug: _cmd_classes graded 22 stored-answer hits as errors. We keep the raw run in docs/evidence/classes-thelook-cost.txt and the full postmortem in docs/how-it-works.md#results rather than erasing mistakes.
Privacy & safety Read-only SQL ( --db-role ), zero telemetry, and no warehouse rows leave your environment to model APIs (only schema, rules, and questions; Security ).
Warehouses DuckDB, SQLite, BigQuery. Postgres, Snowflake and Databricks experimental (mock-tested only; see Security ).
Context Markdown rules, dbt schema.yml and manifest.json , Snowflake Semantic Views, Apache Ossie, LookML.
Agents OpenAI, Anthropic, Gemini, Ollama or vLLM, your own CLI agent, or offline prediction CSVs.
Core measurement verbs: demo doctor gate split lint round bundle next . contextlift --help lists those eight. contextlift --help-all adds xray , blinded review --diff , MCP, and compile commands.
Quickstart · How it works · Building a gold set · CI setup · Warehouses & agents · Extending · CLI reference · Formats · Security · Contributing
src/context_lift/ is the package: 8 core verbs, every number on this page pinned by

[truncated]
