---
source: "https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start"
hn_url: "https://news.ycombinator.com/item?id=51054733"
title: "The path to an AI-native SDLC: where and how to start"
article_title: "The path to an AI-native SDLC: where and how to start | Claude by Anthropic"
image: "https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start/opengraph-image/og"
author: "cebert"
captured_at: "2026-12-25T23:43:21Z"
capture_tool: "hn-digest"
hn_id: 51054733
score: 3
comments: 0
posted_at: "2026-12-25T22:45:13Z"
tags:
  - hacker-news
---

# The path to an AI-native SDLC: where and how to start

- HN: [51054733](https://news.ycombinator.com/item?id=51054733)
- Source: [claude.com](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)
- Score: 3
- Comments: 0
- Posted: 2026-12-25T22:45:13Z

## Translation

Title: The path to an AI-native SDLC: where and how to start
Article title: The path to an AI-native SDLC: where and how to start | Claude by Anthropic
Description: How to start building an AI-native SDLC with Claude Code: the prerequisites, then three steps to set targets, find your longest wait, and fix one bottleneck.

Article text:
The path to an AI-native SDLC: where and how to start | Claude by Anthropic Skip to main content Product Products Claude
Login (opens in new tab) Developers Build with Claude Code
Claude Resources / The path to an AI-native SDLC: where and how to start
Home Articles Guides Webinars Videos Search
The path to an AI-native SDLC: where and how to start
The prerequisites and three steps for getting started: agree on targets, find your biggest bottleneck, and fix it with one team.
Authors Louis Claxton, Reshmi Krishna, Bernard Park
Before you begin: the prerequisites
Step 1: Agree on your overall targets
Step 3: Fix the bottleneck you picked
Your reward for all this hard work? A new bottleneck.
The most popular article on Claude.com, the AI-native SDLC playbook , lays out a comprehensive and practical blueprint for what an enterprise software development lifecycle looks like when each stage (plan, design, build, test, deploy, maintain) is fully enabled by AI. The goal is to ensure acceleration at one stage isn't bottlenecked by another.
Speeding up one stage isn't enough. AI-assisted coding gets more work moving, but it backs up at code review and release evidence.
It was written based on our experience at Anthropic , which moves fast, as well as our work with large, regulated enterprises undergoing ambitious transformations. Governance and auditability were essential components within each step.
Since its publication two things have prompted us to expand on its guidance:
We've worked with more teams with different levels of maturity, tech debt, budget, and organizational structures.
We've launched Claude Ship and made significant updates to Claude Security , which provide additional options that teams can adopt to streamline their processes from build to maintain.
The original article and free Claude Academy course remain the best place to understand the final state—this article will go deeper into the question we've heard most frequently from technical and business leaders on this topic, "how do we get started?"
We'll cover the prerequisites for this evolution and the three steps you can take to determine where to start so you can show meaningful progress (and continue to build on that progress).
You don't have to change everything at once. Find the stage where work waits the longest, fix it with one team, then move to the next one. Let's start with the prerequisites.
Before you begin: the prerequisites
You are ready for Step 1 when these statements are true for at least one team:
1. The team uses Claude Code on real work every week . In other words the build phase starts first. If you are rolling Claude Code out for the first time, make setup easy. Stripe deployed Claude Code to 1,370 engineers with a zero-configuration setup that worked immediately on every developer's machine.
2. Agents can read and check your codebase and ticket systems. Start with a repo where it's easier for Claude to act with full context. For example, one with a corrected and merged repo map and a short, shared CLAUDE.md . Make sure you can track all sessions there so you can produce evals to iterate downstream. Claude should also be able to connect to the tools your coding team uses whether internal tools or third-party plugins.
You'll also want to review how different features work with your stack. For example, Code Review is part of Claude Ship , which needs GitHub repositories and a Claude Team or Enterprise plan. Claude Ship isn't available with Zero Data Retention, the HIPAA configuration or customer-managed encryption keys. Find out if your teams use Claude directly or through a cloud provider. Identify what must stay in your network. Some features depend on the provider , so decide this before you choose tools.
3. Claude Code sessions export telemetry to a system you already monitor. You can see usage, cost and tool failures for each team. This data helps you identify bottlenecks, build the business case, and quickly catch technical issues.
4. Set limits on what agents can reach before you give them more autonomy . Claude Code's sandbox limits where shell commands can write and which sites they can reach. In our internal use, the sandbox cut permission prompts by 84% . Anthropic's engineers code on remote virtual machines (VMs), where agents can reach only an approved list of destinations . The enterprise guide to securing coding agents provides detailed best practice guidance.
5. You are set up technically for success. Tests and the build run with one command, so Claude can check its own work. If you repeat a code check by hand, make it a verification skill . Claude can query at least one internal system through a tool your team designed, such as an MCP server . This gives Claude the internal knowledge of your stack, company, and domain.
6. A directly responsible individual (DRI) or a specific team owns the rollout and a senior leader has agreed to serve as champion of the overall initiative.
Step 1: Agree on your overall targets
Engineering, security, product and release must be aligned on the same targets and desired outcomes or teams can start working at cross purposes. While you can also have stage specific goals, overall targets help focus efforts and scope.
Pick one number for speed and one for quality. The first identifies the bottleneck and the second ensures additional speed doesn't come from reducing the integrity of the final output.
Example An example of effective target setting
In the next 30 days, median days from ticket to deploy will be decreased from 20 to 15 with no increase in regression rate (reverted PRs divided by total merged PRs).
The target for the Claude Code team was for most PRs to merge with at most one person involved (inclusive of the author) without an increase in reverts or incidents.
From June to September, merged PRs to the Claude Code codebase more than doubled while the share we had to revert fell by more than 40%.
Intercom used slightly different speed and quality metrics: averaged PRs merged for everyone in R&D and downtime from breaking code changes.
Note Using PRs as a metric: pros and cons
PRs are an easily available metric for most teams and can provide a directional sense of productivity, but they are imperfect. For speed we're seeing more organizations start to focus on metrics like effective output that aim to better measure the value of the code delivered. For example, the effective output metric Salesforce created with Stanford looks at each commit's quality, complexity, and effort.
Each organization will have different approaches to measuring and tolerating risk. This is an essential step because, like a quality target, it creates a necessary constraint on what bottlenecks you can remove.
Ask a senior engineer and your control owner to sort recent changes into three lists with rationale: exploration, routine, and critical. These ideally should be decisions driven from a review of industry regulations and the scope of the impact as well as from data on past incidents, issues, reverts, and fix forwards.
At the risk of stating the obvious, if the team doesn't work to move more changes toward requiring fewer human approvals then the bottlenecks will remain. This should be the stated goal. The common misconception, however, is that this means having the enterprise take on more risk.
If every change gets the same level of review, the bottleneck will remain. The goal is to focus reviewers on the changes that carry the most risk, and to lighten review on lower-risk changes as your data supports it.
Getting there starts with stronger safeguards. Put guardrails in place to monitor changes, and use AI to reduce the burden on reviewers (e.g. with code review) before you reduce approvals.
As described in Our PRs doubled every 45 days. Here's how code review kept up , the Claude Code team used a classifier to identify risky changes based on their description of the product and risks (you can use Claude Approvals for this currently in beta). They also made design choices like starting to reduce the Claude Code CLI's startup path to isolate risk in smaller components.
Note A person can still approve every change
The lists tell that person how closely to look. The same migration can be low risk in one codebase and high risk in another. In Step 3, you can test whether low risk changes can safely use fewer approvals.
For example, Block might merge a thousand agent-orchestrated pull requests (PRs) in one migration. However their head of AI capabilities says: "We always leave merges to main and deploys to production up to people."
Evals are test cases that define correct results for your team. Look for them in your repos. We built our reviewer's eval set from past PRs that caused incidents, with their reverts and fix-forwards. Engineers who knew the code confirmed each bug. /eval-builder (beta) can help you build one from your own PRs. Start with:
Incidents, reverts and fix-forwards
Review comments that found real problems
If you save session transcripts, point Claude at them and ask how engineers actually used the skill or workflow you want to evaluate. It can pull out the tasks people gave it, where they corrected it, and which models, settings, and costs were involved. The corrections make good test cases.
Use a small sample as your first eval set. Test Claude's work against your own code and reviewers. Keep this step short.
An executive sponsor for engineering, security and assurance. This person is the DRI for priorities and agrees to one approach for all teams.
A product owner for the specs and the intent. The intent states what to build.
A tech lead who writes the review policy.
A security lead, from the start. Claude Code's security tools run in addition to your current scanners. If you can't use our managed products, the practices still apply. You can run /security-review and the open-source security review GitHub Action yourself.
A platform engineer and a release or change manager who build and run the approval gates.
At the end of this step, you should have identified one bottleneck with an owner and a baseline.
Map your current state and find your longest wait
Identify the path from idea to production for the work produced by the team. Gather data from the last month to three months at each stage.
Identify the stage with the longest wait. Make sure it has a willing owner with time reserved each week.
Then determine what maturity stage you are at currently and your desired end state. Generally:
Run : People set limits and/or policies
Diagnose the issue and plan your AI native solution
The implementation details of each stage and solution can be found in the AI-native SDLC playbook , but at a high level:
Step 3: Fix the bottleneck you picked
Apply the solution you chose to one real change using your own code and controls. At the end of this step, the change is in production and you can compare results to your baseline.
One option is a workshop where your team builds a feature together. Start these items early, because some take longer than the workshop:
One core feature on an existing repo, with its product owner present. A product requirements document (PRD) with eight features is too big. A one-person change is too small for a pod, which is a group of four to six people.
Real, masked examples of system inputs, and at least 10 acceptance cases with expected results
Your policies and standards in the repo, each with a named owner
Repo and CI access for all participants, and a way to deploy to production
Security, single sign-on and connector approvals for your tools and systems
Everyone on site. When people are remote, one person shares a screen and parallel work stops.
Check this list together two days before the workshop. If documents or test cases are missing, change the use case. You won't have time to create them during the workshop.
Follow the progression in Step 2 for the stage you picked. Prompt each step by hand, then automate the steps that wo

[truncated]

## Original Extract

How to start building an AI-native SDLC with Claude Code: the prerequisites, then three steps to set targets, find your longest wait, and fix one bottleneck.

The path to an AI-native SDLC: where and how to start | Claude by Anthropic Skip to main content Product Products Claude
Login (opens in new tab) Developers Build with Claude Code
Claude Resources / The path to an AI-native SDLC: where and how to start
Home Articles Guides Webinars Videos Search
The path to an AI-native SDLC: where and how to start
The prerequisites and three steps for getting started: agree on targets, find your biggest bottleneck, and fix it with one team.
Authors Louis Claxton, Reshmi Krishna, Bernard Park
Before you begin: the prerequisites
Step 1: Agree on your overall targets
Step 3: Fix the bottleneck you picked
Your reward for all this hard work? A new bottleneck.
The most popular article on Claude.com, the AI-native SDLC playbook , lays out a comprehensive and practical blueprint for what an enterprise software development lifecycle looks like when each stage (plan, design, build, test, deploy, maintain) is fully enabled by AI. The goal is to ensure acceleration at one stage isn't bottlenecked by another.
Speeding up one stage isn't enough. AI-assisted coding gets more work moving, but it backs up at code review and release evidence.
It was written based on our experience at Anthropic , which moves fast, as well as our work with large, regulated enterprises undergoing ambitious transformations. Governance and auditability were essential components within each step.
Since its publication two things have prompted us to expand on its guidance:
We've worked with more teams with different levels of maturity, tech debt, budget, and organizational structures.
We've launched Claude Ship and made significant updates to Claude Security , which provide additional options that teams can adopt to streamline their processes from build to maintain.
The original article and free Claude Academy course remain the best place to understand the final state—this article will go deeper into the question we've heard most frequently from technical and business leaders on this topic, "how do we get started?"
We'll cover the prerequisites for this evolution and the three steps you can take to determine where to start so you can show meaningful progress (and continue to build on that progress).
You don't have to change everything at once. Find the stage where work waits the longest, fix it with one team, then move to the next one. Let's start with the prerequisites.
Before you begin: the prerequisites
You are ready for Step 1 when these statements are true for at least one team:
1. The team uses Claude Code on real work every week . In other words the build phase starts first. If you are rolling Claude Code out for the first time, make setup easy. Stripe deployed Claude Code to 1,370 engineers with a zero-configuration setup that worked immediately on every developer's machine.
2. Agents can read and check your codebase and ticket systems. Start with a repo where it's easier for Claude to act with full context. For example, one with a corrected and merged repo map and a short, shared CLAUDE.md . Make sure you can track all sessions there so you can produce evals to iterate downstream. Claude should also be able to connect to the tools your coding team uses whether internal tools or third-party plugins.
You'll also want to review how different features work with your stack. For example, Code Review is part of Claude Ship , which needs GitHub repositories and a Claude Team or Enterprise plan. Claude Ship isn't available with Zero Data Retention, the HIPAA configuration or customer-managed encryption keys. Find out if your teams use Claude directly or through a cloud provider. Identify what must stay in your network. Some features depend on the provider , so decide this before you choose tools.
3. Claude Code sessions export telemetry to a system you already monitor. You can see usage, cost and tool failures for each team. This data helps you identify bottlenecks, build the business case, and quickly catch technical issues.
4. Set limits on what agents can reach before you give them more autonomy . Claude Code's sandbox limits where shell commands can write and which sites they can reach. In our internal use, the sandbox cut permission prompts by 84% . Anthropic's engineers code on remote virtual machines (VMs), where agents can reach only an approved list of destinations . The enterprise guide to securing coding agents provides detailed best practice guidance.
5. You are set up technically for success. Tests and the build run with one command, so Claude can check its own work. If you repeat a code check by hand, make it a verification skill . Claude can query at least one internal system through a tool your team designed, such as an MCP server . This gives Claude the internal knowledge of your stack, company, and domain.
6. A directly responsible individual (DRI) or a specific team owns the rollout and a senior leader has agreed to serve as champion of the overall initiative.
Step 1: Agree on your overall targets
Engineering, security, product and release must be aligned on the same targets and desired outcomes or teams can start working at cross purposes. While you can also have stage specific goals, overall targets help focus efforts and scope.
Pick one number for speed and one for quality. The first identifies the bottleneck and the second ensures additional speed doesn't come from reducing the integrity of the final output.
Example An example of effective target setting
In the next 30 days, median days from ticket to deploy will be decreased from 20 to 15 with no increase in regression rate (reverted PRs divided by total merged PRs).
The target for the Claude Code team was for most PRs to merge with at most one person involved (inclusive of the author) without an increase in reverts or incidents.
From June to September, merged PRs to the Claude Code codebase more than doubled while the share we had to revert fell by more than 40%.
Intercom used slightly different speed and quality metrics: averaged PRs merged for everyone in R&D and downtime from breaking code changes.
Note Using PRs as a metric: pros and cons
PRs are an easily available metric for most teams and can provide a directional sense of productivity, but they are imperfect. For speed we're seeing more organizations start to focus on metrics like effective output that aim to better measure the value of the code delivered. For example, the effective output metric Salesforce created with Stanford looks at each commit's quality, complexity, and effort.
Each organization will have different approaches to measuring and tolerating risk. This is an essential step because, like a quality target, it creates a necessary constraint on what bottlenecks you can remove.
Ask a senior engineer and your control owner to sort recent changes into three lists with rationale: exploration, routine, and critical. These ideally should be decisions driven from a review of industry regulations and the scope of the impact as well as from data on past incidents, issues, reverts, and fix forwards.
At the risk of stating the obvious, if the team doesn't work to move more changes toward requiring fewer human approvals then the bottlenecks will remain. This should be the stated goal. The common misconception, however, is that this means having the enterprise take on more risk.
If every change gets the same level of review, the bottleneck will remain. The goal is to focus reviewers on the changes that carry the most risk, and to lighten review on lower-risk changes as your data supports it.
Getting there starts with stronger safeguards. Put guardrails in place to monitor changes, and use AI to reduce the burden on reviewers (e.g. with code review) before you reduce approvals.
As described in Our PRs doubled every 45 days. Here's how code review kept up , the Claude Code team used a classifier to identify risky changes based on their description of the product and risks (you can use Claude Approvals for this currently in beta). They also made design choices like starting to reduce the Claude Code CLI's startup path to isolate risk in smaller components.
Note A person can still approve every change
The lists tell that person how closely to look. The same migration can be low risk in one codebase and high risk in another. In Step 3, you can test whether low risk changes can safely use fewer approvals.
For example, Block might merge a thousand agent-orchestrated pull requests (PRs) in one migration. However their head of AI capabilities says: "We always leave merges to main and deploys to production up to people."
Evals are test cases that define correct results for your team. Look for them in your repos. We built our reviewer's eval set from past PRs that caused incidents, with their reverts and fix-forwards. Engineers who knew the code confirmed each bug. /eval-builder (beta) can help you build one from your own PRs. Start with:
Incidents, reverts and fix-forwards
Review comments that found real problems
If you save session transcripts, point Claude at them and ask how engineers actually used the skill or workflow you want to evaluate. It can pull out the tasks people gave it, where they corrected it, and which models, settings, and costs were involved. The corrections make good test cases.
Use a small sample as your first eval set. Test Claude's work against your own code and reviewers. Keep this step short.
An executive sponsor for engineering, security and assurance. This person is the DRI for priorities and agrees to one approach for all teams.
A product owner for the specs and the intent. The intent states what to build.
A tech lead who writes the review policy.
A security lead, from the start. Claude Code's security tools run in addition to your current scanners. If you can't use our managed products, the practices still apply. You can run /security-review and the open-source security review GitHub Action yourself.
A platform engineer and a release or change manager who build and run the approval gates.
At the end of this step, you should have identified one bottleneck with an owner and a baseline.
Map your current state and find your longest wait
Identify the path from idea to production for the work produced by the team. Gather data from the last month to three months at each stage.
Identify the stage with the longest wait. Make sure it has a willing owner with time reserved each week.
Then determine what maturity stage you are at currently and your desired end state. Generally:
Run : People set limits and/or policies
Diagnose the issue and plan your AI native solution
The implementation details of each stage and solution can be found in the AI-native SDLC playbook , but at a high level:
Step 3: Fix the bottleneck you picked
Apply the solution you chose to one real change using your own code and controls. At the end of this step, the change is in production and you can compare results to your baseline.
One option is a workshop where your team builds a feature together. Start these items early, because some take longer than the workshop:
One core feature on an existing repo, with its product owner present. A product requirements document (PRD) with eight features is too big. A one-person change is too small for a pod, which is a group of four to six people.
Real, masked examples of system inputs, and at least 10 acceptance cases with expected results
Your policies and standards in the repo, each with a named owner
Repo and CI access for all participants, and a way to deploy to production
Security, single sign-on and connector approvals for your tools and systems
Everyone on site. When people are remote, one person shares a screen and parallel work stops.
Check this list together two days before the workshop. If documents or test cases are missing, change the use case. You won't have time to create them during the workshop.
Follow the progression in Step 2 for the stage you picked. Prompt each step by hand, then automate the steps that wo

[truncated]
