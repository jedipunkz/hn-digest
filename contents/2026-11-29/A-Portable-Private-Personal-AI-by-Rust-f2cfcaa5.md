---
source: "https://github.com/PooyaEimandar/PR3"
hn_url: "https://news.ycombinator.com/item?id=50692733"
title: "A Portable Private Personal AI by Rust"
article_title: "GitHub - PooyaEimandar/PR3: A Portable Private AI · GitHub"
image: "https://opengraph.githubassets.com/cceea4e52e1a41740dd2bced48a1752f2646b7facbd519c668e791a20d648ffe/PooyaEimandar/PR3"
author: "pooyaeimandar"
captured_at: "2026-11-29T22:30:15Z"
capture_tool: "hn-digest"
hn_id: 50692733
score: 1
comments: 0
posted_at: "2026-11-29T22:01:39Z"
tags:
  - hacker-news
---

# A Portable Private Personal AI by Rust

- HN: [50692733](https://news.ycombinator.com/item?id=50692733)
- Source: [github.com](https://github.com/PooyaEimandar/PR3)
- Score: 1
- Comments: 0
- Posted: 2026-11-29T22:01:39Z

## Translation

Title: A Portable Private Personal AI by Rust
Article title: GitHub - PooyaEimandar/PR3: A Portable Private AI · GitHub
Description: A Portable Private AI. Contribute to PooyaEimandar/PR3 development by creating an account on GitHub.

Article text:
GitHub - PooyaEimandar/PR3: A Portable Private AI · GitHub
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
PooyaEimandar
PR3 Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Readme Apache-2.0 license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
151 Commits 151 Commits Folders and files
.github .github app/ pr3-app app/ pr3-app bench bench config config crate crate doc doc fuzz fuzz script script .gitattributes .gitattributes .gitignore .gitignore Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md clippy.toml clippy.toml pr3.gif pr3.gif rust-toolchain.toml rust-toolchain.toml View all files Repository files navigation
PR3 - Portable Private Personal Intelligence
PR3 is an open-source, privacy-first personal AI runtime that works offline on mobile and desktop , or cooperatively in a private hybrid with a computer the user owns. It is not another assistant but the layer underneath one: an embeddable runtime that decides what an agent may do, owned by the user and portable across Apple, Android, Windows and Linux.
Local by default. The model, speech recognition and voices run on your devices; a paired computer can lend a phone its larger model, and the phone answers on its own when it cannot reach it.
The model proposes, PR3 decides. Every model output is an untrusted proposal. Consequential actions go through a structured intent, a deterministic policy, your approval with Face ID, Touch ID or a fingerprint, a one-use capability and a hash-chained audit log.
Memory you own. Local, inspectable and deletable, with the provenance of every fact.
Historical security evidence. On AgentDojo , with the same model, no prompt-injection attack that needed a tool call got through PR3 in any of its four suites, where a plain tool-calling loop let up to 57% through ( results and build limitations ). These earlier frozen suites do not certify the current document build.
script/fetch-model.sh # the models config/pr3.toml selects
cargo test --workspace
cd app/pr3-app && npm ci && cargo tauri dev # the macOS app
iOS, Android, configuration, pairing and benchmarks: doc/development.md . Ready-made builds for the iOS simulator, Android, macOS, Windows and Linux: each version on the Releases page, and each push to main for 7 days ( dev builds ); they download their model in Settings ( models ).
Overview : what PR3 is, its positioning and principles.
Architecture and security : how it is built and what it defends against.
Benchmarking : what PR3 is measured on, and the results.
Roadmap : where the work stands and what comes next.
Everything else : deployment, applications, quality gates, risks, decisions and the change log.
PR3 is inspired by OpenJarvis , in particular its split between intelligence, inference engines, agents, memory, evaluation and trace-driven learning. It is an independent implementation, not a fork, and is not endorsed by or affiliated with OpenJarvis or Stanford.
PR3 is more than just a name; it’s a tribute to my family. P stands for the first letter of my name, while R3 represents the three most important R’s in my life: my wife, my son, and our dog, whose names all begin with R. A simple yet meaningful symbol of the family I cherish.
Readme Apache-2.0 license Activity Stars
0 forks Report repository Contributors
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

A Portable Private AI. Contribute to PooyaEimandar/PR3 development by creating an account on GitHub.

GitHub - PooyaEimandar/PR3: A Portable Private AI · GitHub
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
PooyaEimandar
PR3 Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Readme Apache-2.0 license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
151 Commits 151 Commits Folders and files
.github .github app/ pr3-app app/ pr3-app bench bench config config crate crate doc doc fuzz fuzz script script .gitattributes .gitattributes .gitignore .gitignore Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md clippy.toml clippy.toml pr3.gif pr3.gif rust-toolchain.toml rust-toolchain.toml View all files Repository files navigation
PR3 - Portable Private Personal Intelligence
PR3 is an open-source, privacy-first personal AI runtime that works offline on mobile and desktop , or cooperatively in a private hybrid with a computer the user owns. It is not another assistant but the layer underneath one: an embeddable runtime that decides what an agent may do, owned by the user and portable across Apple, Android, Windows and Linux.
Local by default. The model, speech recognition and voices run on your devices; a paired computer can lend a phone its larger model, and the phone answers on its own when it cannot reach it.
The model proposes, PR3 decides. Every model output is an untrusted proposal. Consequential actions go through a structured intent, a deterministic policy, your approval with Face ID, Touch ID or a fingerprint, a one-use capability and a hash-chained audit log.
Memory you own. Local, inspectable and deletable, with the provenance of every fact.
Historical security evidence. On AgentDojo , with the same model, no prompt-injection attack that needed a tool call got through PR3 in any of its four suites, where a plain tool-calling loop let up to 57% through ( results and build limitations ). These earlier frozen suites do not certify the current document build.
script/fetch-model.sh # the models config/pr3.toml selects
cargo test --workspace
cd app/pr3-app && npm ci && cargo tauri dev # the macOS app
iOS, Android, configuration, pairing and benchmarks: doc/development.md . Ready-made builds for the iOS simulator, Android, macOS, Windows and Linux: each version on the Releases page, and each push to main for 7 days ( dev builds ); they download their model in Settings ( models ).
Overview : what PR3 is, its positioning and principles.
Architecture and security : how it is built and what it defends against.
Benchmarking : what PR3 is measured on, and the results.
Roadmap : where the work stands and what comes next.
Everything else : deployment, applications, quality gates, risks, decisions and the change log.
PR3 is inspired by OpenJarvis , in particular its split between intelligence, inference engines, agents, memory, evaluation and trace-driven learning. It is an independent implementation, not a fork, and is not endorsed by or affiliated with OpenJarvis or Stanford.
PR3 is more than just a name; it’s a tribute to my family. P stands for the first letter of my name, while R3 represents the three most important R’s in my life: my wife, my son, and our dog, whose names all begin with R. A simple yet meaningful symbol of the family I cherish.
Readme Apache-2.0 license Activity Stars
0 forks Report repository Contributors
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
