---
source: "https://github.com/google-deepmind/formal-papers"
hn_url: "https://news.ycombinator.com/item?id=50780547"
title: "Formal Papers by DeepMind"
article_title: "GitHub - google-deepmind/formal-papers: Open collection of machine-checked mathematical and computer science formalizations in Lean 4 · GitHub"
image: "https://opengraph.githubassets.com/2cbbe661a996e83b3c43182dd854d51dfb1b9b054e7139ce38e273866bf3ba79/google-deepmind/formal-papers"
author: "pama"
captured_at: "2026-12-06T03:42:34Z"
capture_tool: "hn-digest"
hn_id: 50780547
score: 1
comments: 1
posted_at: "2026-12-06T03:15:15Z"
tags:
  - hacker-news
---

# Formal Papers by DeepMind

- HN: [50780547](https://news.ycombinator.com/item?id=50780547)
- Source: [github.com](https://github.com/google-deepmind/formal-papers)
- Score: 1
- Comments: 1
- Posted: 2026-12-06T03:15:15Z

## Translation

Title: Formal Papers by DeepMind
Article title: GitHub - google-deepmind/formal-papers: Open collection of machine-checked mathematical and computer science formalizations in Lean 4 · GitHub
Description: Open collection of machine-checked mathematical and computer science formalizations in Lean 4 - google-deepmind/formal-papers

Article text:
GitHub - google-deepmind/formal-papers: Open collection of machine-checked mathematical and computer science formalizations in Lean 4 · GitHub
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
google-deepmind
formal-papers Public Notifications You must be signed in to change notification settings
Star 309 ( 309 ) You must be signed in to star a repository
Open collection of machine-checked mathematical and computer science formalizations in Lean 4
Readme Apache-2.0 license Contributing
Contributing Activity Custom properties Stars
28 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
.agents/ skills/ formalize .agents/ skills/ formalize .githooks .githooks .github .github PaperLib PaperLib annotations annotations scripts scripts .gitignore .gitignore AGENTS.md AGENTS.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE PaperLib.lean PaperLib.lean README.md README.md formalization.yaml formalization.yaml lake-manifest.json lake-manifest.json lakefile.toml lakefile.toml lean-toolchain lean-toolchain View all files Repository files navigation
Formal Papers is an open collection of machine-checked mathematical and computer science formalizations in Lean 4 , built on PaperLib , a shared library of reusable definitions, structures, and theorems.
Formalizing a research paper often requires developing background theory not yet available in Mathlib or other shared libraries. We are sharing these AI-generated formalizations and PaperLib to reduce that burden. PaperLib builds on Mathlib , TauCeti , cslib , and cslib-frontier : it is broader and less curated. Over time, we will remove material from PaperLib as the upstream libraries expand to cover it.
When a paper invokes a well-known theorem whose proof would require substantial missing theory, PaperLib states it as a megatheorem : a tagged declaration backed by a private Lean axiom ( @[megatheorem] , with transitive PaperLib dependents tagged @[megatheorem_corollary] ). Because the backing axiom is visible to Lean's kernel, lake exe axioms and #print axioms track exact dependencies per paper (recorded automatically in formalization.yaml ). When a megatheorem is later proved, its axiom is discharged and downstream theorems automatically drop the dependency.
The Lean formalizations, documentation, and per-paper notes in this project were generated autonomously by AI systems, and we expect there to be mistakes :
Although proofs are checked by the Lean 4 kernel (without sorry ), definitions and theorem statements can still misstate, oversimplify, specialize, or otherwise diverge from the intended informal mathematics.
Megatheorem declarations are unproved formal statements of results from the literature, so any misformulation in a megatheorem statement is not caught by proof checking and could affect downstream results that depend on it.
Formalization notes in each paper's README.md record discrepancies encountered when translating a paper's informal statements into Lean 4. These frequently stem from omitted standing conventions, implicit domain assumptions, or informal-to-formal translation mistakes by the AI, and should not be read as claims of errors in the source papers.
If a work exists in multiple versions, we may not have formalized the most up-to-date version.
Please treat all contents of these repositories as experimental research artifacts, and verify definitions, statements, and axiom dependencies carefully before relying on them. If you see mistakes or have any suggestions, please file an issue .
Prerequisites: git ( >= 2.25 ), curl , and elan :
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
1. Build and check a single formalized paper
You do not need to clone formal-papers . Sparse-checkout just the paper you want from its year/period repository (for example, arXiv:2407.14091 in formal-papers-2024 ):
git clone --filter=blob:none --sparse https://github.com/google-deepmind/formal-papers-2024
cd formal-papers-2024
git sparse-checkout set arxiv/2407.14091
cd arxiv/2407.14091
# Download prebuilt Mathlib, TauCeti, and PaperLib caches, then compile
# (`lakefile.toml` enables `warn.sorry = true` and `warningAsError = true`)
lake exe cache get
lake build
Optional axiom, linter, and module-system checks
# Audit duplicate declarations & axioms across the paper (verified PaperLib megatheorems allowed)
lake exe axioms --root Papers
lake exe axioms --module Papers.arxiv_2407_14091.MainTheorem
# Inspect a single theorem's axioms directly
printf ' import Papers.arxiv_2407_14091.MainTheorem\n#print axioms Papers.arxiv_2407_14091.minDegreeAt_le_choose_of_sized_intersecting\n ' | lake env lean --stdin
# Run Lean linters and `module` opt-in check
lake exe runLinter --no-build Papers.arxiv_2407_14091.MainTheorem
lake exe module-system Papers.arxiv_2407_14091.MainTheorem
2. Browse or search PaperLib
Clone this repository if you want to search PaperLib or build a library module ( python3 >= 3.10 required for the search script):
git clone --filter=blob:none https://github.com/google-deepmind/formal-papers
cd formal-papers && bash scripts/bootstrap.sh
# Optional: `lake exe cache get` also downloads the prebuilt PaperLib cache
python3 scripts/search_paper_lib.py --carriers LeibnizAlgebra
python3 scripts/search_paper_lib.py --topics Analysis
lake build --no-ansi -q PaperLib.Analysis.SpecialFunctions.AbelIteration.Basic
3. Formalize a paper or contribute
Organization of this repository
This repository ( formal-papers ) is a single Lake package defining the shared PaperLib library (it does not contain the formalized papers themselves):
PaperLib/ : Shared, source-agnostic Lean 4 modules, configured by the root lakefile.toml .
annotations/PaperLib/ : Bibliographic annotations paired 1-to-1 with PaperLib/ modules (using literature-links ).
scripts/ : Utilities for searching PaperLib, fetching prebuilt caches, and scaffolding or checking formalizations.
Organization of downstream formal-papers-* repositories
Formalized works live in separate repositories sharded by publication period. Unlike this repository, a formal-papers-<period> repository has no root lakefile.toml : instead, each work is an independent, standalone Lake package in its own subdirectory, pinning a revision of PaperLib from this repository.
Single-year repositories ( formal-papers-2000 onward): works live under {arxiv,journals,books,other}/<id-or-slug>/ (for example, arxiv/2407.14091/ ).
Multi-year repositories ( formal-papers-1990s and earlier): works live under <year>/{arxiv,journals,books,other}/<id-or-slug>/ (for example, 1954/journals/hoffman-taussky-normal-matrices-1954/ or bce300/books/euclid-elements-ix-20/ ).
Each work directory contains its own lakefile.toml , formalization.yaml , and Lean files under Papers/<mod_id>/ .
If you find a bug, formalization discrepancy, misformulated megatheorem , citation or attribution error, or outdated paper version, or if you have author feedback or suggestions, please open a GitHub issue:
Paper-specific discrepancies and author notes: file an issue in that work's formal-papers-<period> repository using its Report Discrepancy / Author Note issue template, or open a discrepancy report in formal-papers if you are unsure where it belongs.
PaperLib , tooling, build/cache bugs, or general feedback: open an issue in formal-papers .
Including the source work ( arXiv ID or DOI), repository path, and affected Lean module or declaration name helps us triage quickly. Pull requests fixing issues are also welcome; see CONTRIBUTING.md .
All code and documentation in formal-papers and formal-papers-<period> are licensed under the Apache License, Version 2.0 . We only publish formalizations of permissively licensed works (such as CC BY, CC0, MIT, Apache-2.0, or public domain), and do not redistribute the works themselves.
This is not an officially supported Google product.
Open collection of machine-checked mathematical and computer science formalizations in Lean 4
Readme Apache-2.0 license Contributing
Contributing Activity Custom properties Stars
28 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Open collection of machine-checked mathematical and computer science formalizations in Lean 4 - google-deepmind/formal-papers

GitHub - google-deepmind/formal-papers: Open collection of machine-checked mathematical and computer science formalizations in Lean 4 · GitHub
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
google-deepmind
formal-papers Public Notifications You must be signed in to change notification settings
Star 309 ( 309 ) You must be signed in to star a repository
Open collection of machine-checked mathematical and computer science formalizations in Lean 4
Readme Apache-2.0 license Contributing
Contributing Activity Custom properties Stars
28 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
.agents/ skills/ formalize .agents/ skills/ formalize .githooks .githooks .github .github PaperLib PaperLib annotations annotations scripts scripts .gitignore .gitignore AGENTS.md AGENTS.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE PaperLib.lean PaperLib.lean README.md README.md formalization.yaml formalization.yaml lake-manifest.json lake-manifest.json lakefile.toml lakefile.toml lean-toolchain lean-toolchain View all files Repository files navigation
Formal Papers is an open collection of machine-checked mathematical and computer science formalizations in Lean 4 , built on PaperLib , a shared library of reusable definitions, structures, and theorems.
Formalizing a research paper often requires developing background theory not yet available in Mathlib or other shared libraries. We are sharing these AI-generated formalizations and PaperLib to reduce that burden. PaperLib builds on Mathlib , TauCeti , cslib , and cslib-frontier : it is broader and less curated. Over time, we will remove material from PaperLib as the upstream libraries expand to cover it.
When a paper invokes a well-known theorem whose proof would require substantial missing theory, PaperLib states it as a megatheorem : a tagged declaration backed by a private Lean axiom ( @[megatheorem] , with transitive PaperLib dependents tagged @[megatheorem_corollary] ). Because the backing axiom is visible to Lean's kernel, lake exe axioms and #print axioms track exact dependencies per paper (recorded automatically in formalization.yaml ). When a megatheorem is later proved, its axiom is discharged and downstream theorems automatically drop the dependency.
The Lean formalizations, documentation, and per-paper notes in this project were generated autonomously by AI systems, and we expect there to be mistakes :
Although proofs are checked by the Lean 4 kernel (without sorry ), definitions and theorem statements can still misstate, oversimplify, specialize, or otherwise diverge from the intended informal mathematics.
Megatheorem declarations are unproved formal statements of results from the literature, so any misformulation in a megatheorem statement is not caught by proof checking and could affect downstream results that depend on it.
Formalization notes in each paper's README.md record discrepancies encountered when translating a paper's informal statements into Lean 4. These frequently stem from omitted standing conventions, implicit domain assumptions, or informal-to-formal translation mistakes by the AI, and should not be read as claims of errors in the source papers.
If a work exists in multiple versions, we may not have formalized the most up-to-date version.
Please treat all contents of these repositories as experimental research artifacts, and verify definitions, statements, and axiom dependencies carefully before relying on them. If you see mistakes or have any suggestions, please file an issue .
Prerequisites: git ( >= 2.25 ), curl , and elan :
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
1. Build and check a single formalized paper
You do not need to clone formal-papers . Sparse-checkout just the paper you want from its year/period repository (for example, arXiv:2407.14091 in formal-papers-2024 ):
git clone --filter=blob:none --sparse https://github.com/google-deepmind/formal-papers-2024
cd formal-papers-2024
git sparse-checkout set arxiv/2407.14091
cd arxiv/2407.14091
# Download prebuilt Mathlib, TauCeti, and PaperLib caches, then compile
# (`lakefile.toml` enables `warn.sorry = true` and `warningAsError = true`)
lake exe cache get
lake build
Optional axiom, linter, and module-system checks
# Audit duplicate declarations & axioms across the paper (verified PaperLib megatheorems allowed)
lake exe axioms --root Papers
lake exe axioms --module Papers.arxiv_2407_14091.MainTheorem
# Inspect a single theorem's axioms directly
printf ' import Papers.arxiv_2407_14091.MainTheorem\n#print axioms Papers.arxiv_2407_14091.minDegreeAt_le_choose_of_sized_intersecting\n ' | lake env lean --stdin
# Run Lean linters and `module` opt-in check
lake exe runLinter --no-build Papers.arxiv_2407_14091.MainTheorem
lake exe module-system Papers.arxiv_2407_14091.MainTheorem
2. Browse or search PaperLib
Clone this repository if you want to search PaperLib or build a library module ( python3 >= 3.10 required for the search script):
git clone --filter=blob:none https://github.com/google-deepmind/formal-papers
cd formal-papers && bash scripts/bootstrap.sh
# Optional: `lake exe cache get` also downloads the prebuilt PaperLib cache
python3 scripts/search_paper_lib.py --carriers LeibnizAlgebra
python3 scripts/search_paper_lib.py --topics Analysis
lake build --no-ansi -q PaperLib.Analysis.SpecialFunctions.AbelIteration.Basic
3. Formalize a paper or contribute
Organization of this repository
This repository ( formal-papers ) is a single Lake package defining the shared PaperLib library (it does not contain the formalized papers themselves):
PaperLib/ : Shared, source-agnostic Lean 4 modules, configured by the root lakefile.toml .
annotations/PaperLib/ : Bibliographic annotations paired 1-to-1 with PaperLib/ modules (using literature-links ).
scripts/ : Utilities for searching PaperLib, fetching prebuilt caches, and scaffolding or checking formalizations.
Organization of downstream formal-papers-* repositories
Formalized works live in separate repositories sharded by publication period. Unlike this repository, a formal-papers-<period> repository has no root lakefile.toml : instead, each work is an independent, standalone Lake package in its own subdirectory, pinning a revision of PaperLib from this repository.
Single-year repositories ( formal-papers-2000 onward): works live under {arxiv,journals,books,other}/<id-or-slug>/ (for example, arxiv/2407.14091/ ).
Multi-year repositories ( formal-papers-1990s and earlier): works live under <year>/{arxiv,journals,books,other}/<id-or-slug>/ (for example, 1954/journals/hoffman-taussky-normal-matrices-1954/ or bce300/books/euclid-elements-ix-20/ ).
Each work directory contains its own lakefile.toml , formalization.yaml , and Lean files under Papers/<mod_id>/ .
If you find a bug, formalization discrepancy, misformulated megatheorem , citation or attribution error, or outdated paper version, or if you have author feedback or suggestions, please open a GitHub issue:
Paper-specific discrepancies and author notes: file an issue in that work's formal-papers-<period> repository using its Report Discrepancy / Author Note issue template, or open a discrepancy report in formal-papers if you are unsure where it belongs.
PaperLib , tooling, build/cache bugs, or general feedback: open an issue in formal-papers .
Including the source work ( arXiv ID or DOI), repository path, and affected Lean module or declaration name helps us triage quickly. Pull requests fixing issues are also welcome; see CONTRIBUTING.md .
All code and documentation in formal-papers and formal-papers-<period> are licensed under the Apache License, Version 2.0 . We only publish formalizations of permissively licensed works (such as CC BY, CC0, MIT, Apache-2.0, or public domain), and do not redistribute the works themselves.
This is not an officially supported Google product.
Open collection of machine-checked mathematical and computer science formalizations in Lean 4
Readme Apache-2.0 license Contributing
Contributing Activity Custom properties Stars
28 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
