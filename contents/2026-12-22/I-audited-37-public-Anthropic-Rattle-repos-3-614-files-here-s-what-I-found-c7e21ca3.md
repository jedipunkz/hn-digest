---
source: "https://github.com/Krshs90/rattle-guard/blob/main/docs/ecosystem-report.md"
hn_url: "https://news.ycombinator.com/item?id=51011231"
title: "I audited 37 public Anthropic Rattle repos (3,614 files) – here's what I found"
article_title: "rattle-guard/docs/ecosystem-report.md at main · Krshs90/rattle-guard · GitHub"
image: "https://opengraph.githubassets.com/8f0a3873ce78f38634762df107f1b4b747dec50648132ff98743fb6349fde769/Krshs90/rattle-guard"
author: "Krshs90"
captured_at: "2026-12-22T18:50:04Z"
capture_tool: "hn-digest"
hn_id: 51011231
score: 1
comments: 0
posted_at: "2026-12-22T18:47:18Z"
tags:
  - hacker-news
---

# I audited 37 public Anthropic Rattle repos (3,614 files) – here's what I found

- HN: [51011231](https://news.ycombinator.com/item?id=51011231)
- Source: [github.com](https://github.com/Krshs90/rattle-guard/blob/main/docs/ecosystem-report.md)
- Score: 1
- Comments: 0
- Posted: 2026-12-22T18:47:18Z

## Translation

Title: I audited 37 public Anthropic Rattle repos (3,614 files) – here's what I found
Article title: rattle-guard/docs/ecosystem-report.md at main · Krshs90/rattle-guard · GitHub
Description: Formal verification, specification loophole, and TCB auditor for Anthropic's Rattle programming language (CLI + GitHub Action + SARIF + HTML Dashboard) - rattle-guard/docs/ecosystem-report.md at main · Krshs90/rattle-guard

Article text:
rattle-guard/docs/ecosystem-report.md at main · Krshs90/rattle-guard · GitHub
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
Krshs90
Copy path Blame More file actions Blame More file actions Latest commit
History History 65 lines (51 loc) · 4.26 KB main Breadcrumbs
Copy path Top File metadata and controls
Copy raw file Download raw file Outline Edit and raw actions State of the Rattle Ecosystem — Day 5
Static TCB & contract audit of 37 public community Rattle repositories ( 3,614 files, 865,567 lines of code) scanned in 24.3 seconds with rattle-guard v0.1.0 .
Date: December 22, 2026 (5 days after anthropics/rattle launched).
We pulled the top 42 public community repositories listed in mikamika06/awesome-rattle . 37 contained .rt or .antt source files and were audited (5 were skipped because they had no .rt / .antt files or failed to clone).
Percentage of the 37 audited repositories triggering each rattle-guard rule (spot-checked for zero false positives on Critical findings):
(Rules RG001 , RG006 , and RG011 triggered in 0/37 repos in this snapshot.)
Cleanest Community Repos Spotlight
Instead of shaming early prototypes (Rattle is only 5 days old!), here are the highest-scoring repositories we audited that keep their TCB remarkably clean:
Static analysis only: rattle-guard reads .rt , .antt , BUILD.bazel / *.bzl , and *.verdict.axioms files directly and does not run AnTT or compile Rattle code.
Early ecosystem context: Rattle launched on December 17, 2026 as an unmaintained research preview. Many community repos are active experiments, emulators, OS kernels, or FFI wrappers where unsafe or proved = False is temporarily expected during prototyping.
Reproduce on your own repo:
rattle-guard scan /path/to/your-rattle-repo --html report.html
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Formal verification, specification loophole, and TCB auditor for Anthropic's Rattle programming language (CLI + GitHub Action + SARIF + HTML Dashboard) - rattle-guard/docs/ecosystem-report.md at main · Krshs90/rattle-guard

rattle-guard/docs/ecosystem-report.md at main · Krshs90/rattle-guard · GitHub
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
Krshs90
Copy path Blame More file actions Blame More file actions Latest commit
History History 65 lines (51 loc) · 4.26 KB main Breadcrumbs
Copy path Top File metadata and controls
Copy raw file Download raw file Outline Edit and raw actions State of the Rattle Ecosystem — Day 5
Static TCB & contract audit of 37 public community Rattle repositories ( 3,614 files, 865,567 lines of code) scanned in 24.3 seconds with rattle-guard v0.1.0 .
Date: December 22, 2026 (5 days after anthropics/rattle launched).
We pulled the top 42 public community repositories listed in mikamika06/awesome-rattle . 37 contained .rt or .antt source files and were audited (5 were skipped because they had no .rt / .antt files or failed to clone).
Percentage of the 37 audited repositories triggering each rattle-guard rule (spot-checked for zero false positives on Critical findings):
(Rules RG001 , RG006 , and RG011 triggered in 0/37 repos in this snapshot.)
Cleanest Community Repos Spotlight
Instead of shaming early prototypes (Rattle is only 5 days old!), here are the highest-scoring repositories we audited that keep their TCB remarkably clean:
Static analysis only: rattle-guard reads .rt , .antt , BUILD.bazel / *.bzl , and *.verdict.axioms files directly and does not run AnTT or compile Rattle code.
Early ecosystem context: Rattle launched on December 17, 2026 as an unmaintained research preview. Many community repos are active experiments, emulators, OS kernels, or FFI wrappers where unsafe or proved = False is temporarily expected during prototyping.
Reproduce on your own repo:
rattle-guard scan /path/to/your-rattle-repo --html report.html
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
