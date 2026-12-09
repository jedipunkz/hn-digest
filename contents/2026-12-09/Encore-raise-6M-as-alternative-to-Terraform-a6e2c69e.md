---
source: "https://encore.dev/blog/introducing-cloud-sdk"
hn_url: "https://news.ycombinator.com/item?id=50822427"
title: "Encore raise €6M as alternative to Terraform"
article_title: "Open-Source Cloud SDK for Coding Agents and €6M in New Funding – Encore Blog"
image: "https://encore.dev/assets/blog/card/encore-6m-funding-card.png"
author: "samwho"
captured_at: "2026-12-09T14:21:22Z"
capture_tool: "hn-digest"
hn_id: 50822427
score: 13
comments: 3
posted_at: "2026-12-09T13:39:06Z"
tags:
  - hacker-news
---

# Encore raise €6M as alternative to Terraform

- HN: [50822427](https://news.ycombinator.com/item?id=50822427)
- Source: [encore.dev](https://encore.dev/blog/introducing-cloud-sdk)
- Score: 13
- Comments: 3
- Posted: 2026-12-09T13:39:06Z

## Translation

Title: Encore raise €6M as alternative to Terraform
Article title: Open-Source Cloud SDK for Coding Agents and €6M in New Funding – Encore Blog
Description: Encore's open-source Cloud SDK gives coding agents real local infrastructure for testing and deterministic deploys to your own AWS or GCP, without Terraform.

Article text:
Open-Source Cloud SDK for Coding Agents and €6M in New Funding – Encore Blog Encore Product Platform
Automate provisioning and DevOps in AWS & GCP
Run your entire stack locally with one command
Dedicated Cloud environments for each Pull Request
Built-in high performance CI/CD with GitHub integration
Platform controls and built-in security guardrails
Open source Cloud SDK for TypeScript
Open source Cloud SDK for Python
Open source Cloud SDK for Rust
Build production systems with AI
Let developers provision backend infrastructure without platform tickets
Modernize legacy backends one service at a time
Deploy to AWS, GCP, or both without code changes
Build event-driven backends with Pub/Sub and queues
Build and operate microservices without the toil
Backend for banks, payments, and crypto
Carrier integrations, tracking, and event-driven platforms
Checkout, payouts, partner APIs, end-to-end traced
Standardize across teams, ship at startup speed
Get practical advice from an Encore engineer
Join the community and talk shop with other developers
Engineering deep-dives and product updates
In-depth guides and reference content
vs Terraform, Pulumi, Heroku, Supabase, AWS CDK
Watch tutorials, talks, and product demos
The team and principles behind Encore
See how companies use Encore to move faster and cut costs
Discover products being built with Encore
Book a 30 min demo with an engineer
Sign in Get started Blog / Launch · Dec 9, 2026 · 8 min read Introducing an Open-Source Cloud SDK for Coding Agents and €6M in New Funding
Real local infrastructure for testing, and deterministic production deploys to your own AWS or GCP, without Terraform or giving agents cloud credentials.
Five years ago, we started Encore so developers wouldn't get stuck doing infrastructure work. I'm really proud of how far it's come, with nearly 13,000 GitHub stars and hundreds of companies like Groupon, Bookshop.org, Ashby, Gradient Labs, and Pallet using it in production.
Over the last year, most teams started using agents to write code, and the ones I talked to kept running into the same problems: being swamped with PRs they didn't know how to validate, and reviewing lots of Terraform changes.
When our customers started using coding agents, Encore was already solving a lot of this for them: real local infrastructure for testing, no Terraform to review, and safe cloud deploys. It made us realize we shouldn't lock those capabilities behind our API framework. So we set out to build a new Encore that can drop into any existing repo, designed from the ground up for coding agents.
Today, we're launching our new open-source Cloud SDK, along with a €6M Seed+ round (€10M total) led by DIG Ventures, with Crane Venture Partners, Alliance VC, Third Kind, Acequia Capital, and angels including Theo Browne (Founder of T3 Code) and Ott Kaukver (ex-CTO of Twilio).
This new version of Encore is based on three beliefs we've formed while studying how teams are shipping with agents.
Agents shouldn't write Terraform
Every agent building a cloud application encounters many of the same engineering problems: connecting services to databases, configuring permissions, setting up messaging, and making everything work across environments.
Generating infrastructure-as-code, like Terraform, gives the agent another implementation to write, debug, and validate alongside the application. And generally, getting the application code right still leaves questions about whether the infrastructure will let it run as expected.
We believe that handling these infrastructure implementations should be built into the tools agents use, removing that entire category of work from the agent's scope. That way, proven engineering decisions become reusable capabilities that every agent can build on.
Introducing an open-source Cloud SDK for developers and agents
Encore's Cloud SDK puts that belief into practice. It lets developers and agents define commonly used cloud primitives like services, databases, buckets, caches, and queues directly in application code.
Adding a database means declaring the database as an object in one line of code, then writing the business logic. The agent doesn't need to write Terraform, configure networking, set up IAM policies, or handle credentials and wire up connection strings. Encore handles that work, so you get a consistent implementation every time.
Here's a database, declared right next to the code that uses it:
import { Database } from "@encore.dev/sdk/storage/postgres" ;
const db = new Database ( "orders" , { migrations : "./migrations" });
export async function placeOrder ( id : string , total : number ) {
await db. exec `INSERT INTO orders (id, total) VALUES ( ${id} , ${total} )` ;
}
The SDK is open source and supports TypeScript, Python, Rust, and Go. You can explore the code on GitHub , follow the getting started guide , and dig into the documentation . We'd love your feedback and contributions.
Agents need a way to prove that the code works
Agents make writing code fast, but most teams I talk to end up spending the time they saved trying to figure out whether the code actually works. Recent DORA research shows the same thing: AI speeds up coding but software instability also goes up. 1
If you've reviewed an agent-generated PR, you know how hard it is to tell whether a change will hold up in production. In practice, it's way too easy to type "LGTM" and find out after deploy.
Our team built payments and subscription systems for a hundred million users at Spotify, so we've seen firsthand how expensive a distributed-system bug gets, and how painful it is to unwind. A lot of our customers run financial infrastructure and large marketplaces with the exact same stakes. Hoping a PR works in production just isn't good enough.
"But my agent already runs the system," you might be thinking. Sure, but how much of it is it actually running? Code can compile and pass every test against a mocked queue while still breaking in production: the event gets published, and the consumer never processes it. A green build doesn't tell you if a distributed system actually works.
With the Cloud SDK, your agent runs the app with real databases and queues, locally or in production-like sandboxes. When it changes a flow that writes to a database and publishes a message, it can run the whole path across services, inspect the trace, and fix failures before asking you to review. The agent checks and fixes its own work, instead of handing you a PR to guess on.
Agents shouldn't have cloud credentials
You shouldn’t trust agents with direct access to your cloud account. Encore is designed so you can delegate delivery without giving agents cloud credentials.
The Encore Platform takes the same resource definitions used during development and turns them into working infrastructure in your own AWS or GCP account. It handles provisioning, networking, security, permissions, and deployment using consistent engineering practices.
There's no AI in this part of the pipeline. Provisioning and deployment are fully deterministic: the same code always produces the same infrastructure, and no model ever runs against your cloud account.
So when a PR adds a database or a queue, the Encore Platform sets up the resources and permissions needed to run it in your cloud environment as part of CI/CD. The agent doesn't have to turn a locally working application into a separate set of cloud configuration, and it doesn't need to get permissions and IAM right.
That gives agents a reliable path to production, because Encore takes responsibility for ensuring that if it works locally it will work, safely, in production. We think this is what teams need to be able to delegate more of the delivery workflow to agents, while still keeping ownership of their cloud account and full control over how applications run.
How teams are using Encore today
Teams came to Encore so their engineers could ship independently and spend less time configuring infrastructure or waiting on handoffs.
Now those teams want agents to take on more of the delivery work. We’re evolving Encore to make that possible while engineers continue to design systems and decide what gets built.
Here’s what that looks like at Groupon and Pallet.
Our engineers are 10x more productive with Encore. Work that used to take days of back-and-forth with infrastructure teams now happens automatically, with the same engineering standards enforced across every service. Encore has become the backbone of how we build and ship software with agents.
AI agents now let us build software much faster, and Encore gets it into production just as quickly. It's basically our DevOps team. It's become the foundation for how our engineers and agents build together.
We’ll keep maintaining the original Encore framework
For those already using Encore, nothing needs to change. We’ll continue to maintain it going forward.
When you’re ready, we encourage you to explore the new Cloud SDK. It addresses much of your feedback, including better compatibility with other frameworks, mixing languages in one application, and faster local development and testing. These are improvements we couldn’t bring to the original framework without introducing lots of breaking changes anyway.
The new migration guide explains what’s changed and how to start using the Cloud SDK in your applications.
Our ambition is to make building reliable cloud software with thousands of agents an everyday engineering workflow, equally accessible to small startups and large enterprises.
In the coming months, we'll expand the Cloud SDK's infrastructure primitives, add Azure support, and make it easier to run many agents in parallel in cloud development environments so teams can keep agents working around the clock without relying on laptops or setting up sandboxes.
This €6M round will help us grow the team and move faster on all of it. We're incredibly grateful to DIG Ventures for leading the round and to our returning investors for continuing to support Encore. Personally, I'd like to thank Theo, Ott, and the DIG team for backing what we're building. They understand that as AI turns software development on its head, teams need better solutions for validating agent-generated code and orchestrating the cloud infrastructure to run it.
To the developers and teams whose feedback has helped shape Encore: thank you!! You keep us focused on the problems that matter, and your support is what keeps our team going.
I'm excited to see what people create when all the unoriginal, yet complex, engineering between an idea and secure production-grade software disappears. When builders can focus entirely on solving real problems. That's the future we're working toward, and we'd love for you to be part of it.
The Cloud SDK is open source: star it on GitHub and dig into the documentation . And if you want to help us build, check out our open roles .
Harder, better, faster, stronger.
Google DORA, Balancing AI Tensions , March 2026 ↩
On this page Agents shouldn't write Terraform
Introducing an open-source Cloud SDK for developers and agents
Agents need a way to prove that the code works
Agents shouldn't have cloud credentials
How teams are using Encore today
We’ll keep maintaining the original Encore framework
This blog is presented by Encore , automated infrastructure for humans and agents. Let agents build and validate features with real infrastructure in the dev loop, from local dev to production in your cloud on AWS/GCP.
Like this article? Get future ones straight to your mailbox.
You can unsubscribe at any time.
Introducing Encore × SurrealDB
Combine vector search and graph relationships with a backend agents can build and verify end-to-end.
Build messaging workflows and test backend changes end-to-end locally.
An early look at Encore for Rust, entering beta soon.
Product updates and engineering deep-dives.
Discord GitHub YouTube © 2026 Encore

## Original Extract

Encore's open-source Cloud SDK gives coding agents real local infrastructure for testing and deterministic deploys to your own AWS or GCP, without Terraform.

Open-Source Cloud SDK for Coding Agents and €6M in New Funding – Encore Blog Encore Product Platform
Automate provisioning and DevOps in AWS & GCP
Run your entire stack locally with one command
Dedicated Cloud environments for each Pull Request
Built-in high performance CI/CD with GitHub integration
Platform controls and built-in security guardrails
Open source Cloud SDK for TypeScript
Open source Cloud SDK for Python
Open source Cloud SDK for Rust
Build production systems with AI
Let developers provision backend infrastructure without platform tickets
Modernize legacy backends one service at a time
Deploy to AWS, GCP, or both without code changes
Build event-driven backends with Pub/Sub and queues
Build and operate microservices without the toil
Backend for banks, payments, and crypto
Carrier integrations, tracking, and event-driven platforms
Checkout, payouts, partner APIs, end-to-end traced
Standardize across teams, ship at startup speed
Get practical advice from an Encore engineer
Join the community and talk shop with other developers
Engineering deep-dives and product updates
In-depth guides and reference content
vs Terraform, Pulumi, Heroku, Supabase, AWS CDK
Watch tutorials, talks, and product demos
The team and principles behind Encore
See how companies use Encore to move faster and cut costs
Discover products being built with Encore
Book a 30 min demo with an engineer
Sign in Get started Blog / Launch · Dec 9, 2026 · 8 min read Introducing an Open-Source Cloud SDK for Coding Agents and €6M in New Funding
Real local infrastructure for testing, and deterministic production deploys to your own AWS or GCP, without Terraform or giving agents cloud credentials.
Five years ago, we started Encore so developers wouldn't get stuck doing infrastructure work. I'm really proud of how far it's come, with nearly 13,000 GitHub stars and hundreds of companies like Groupon, Bookshop.org, Ashby, Gradient Labs, and Pallet using it in production.
Over the last year, most teams started using agents to write code, and the ones I talked to kept running into the same problems: being swamped with PRs they didn't know how to validate, and reviewing lots of Terraform changes.
When our customers started using coding agents, Encore was already solving a lot of this for them: real local infrastructure for testing, no Terraform to review, and safe cloud deploys. It made us realize we shouldn't lock those capabilities behind our API framework. So we set out to build a new Encore that can drop into any existing repo, designed from the ground up for coding agents.
Today, we're launching our new open-source Cloud SDK, along with a €6M Seed+ round (€10M total) led by DIG Ventures, with Crane Venture Partners, Alliance VC, Third Kind, Acequia Capital, and angels including Theo Browne (Founder of T3 Code) and Ott Kaukver (ex-CTO of Twilio).
This new version of Encore is based on three beliefs we've formed while studying how teams are shipping with agents.
Agents shouldn't write Terraform
Every agent building a cloud application encounters many of the same engineering problems: connecting services to databases, configuring permissions, setting up messaging, and making everything work across environments.
Generating infrastructure-as-code, like Terraform, gives the agent another implementation to write, debug, and validate alongside the application. And generally, getting the application code right still leaves questions about whether the infrastructure will let it run as expected.
We believe that handling these infrastructure implementations should be built into the tools agents use, removing that entire category of work from the agent's scope. That way, proven engineering decisions become reusable capabilities that every agent can build on.
Introducing an open-source Cloud SDK for developers and agents
Encore's Cloud SDK puts that belief into practice. It lets developers and agents define commonly used cloud primitives like services, databases, buckets, caches, and queues directly in application code.
Adding a database means declaring the database as an object in one line of code, then writing the business logic. The agent doesn't need to write Terraform, configure networking, set up IAM policies, or handle credentials and wire up connection strings. Encore handles that work, so you get a consistent implementation every time.
Here's a database, declared right next to the code that uses it:
import { Database } from "@encore.dev/sdk/storage/postgres" ;
const db = new Database ( "orders" , { migrations : "./migrations" });
export async function placeOrder ( id : string , total : number ) {
await db. exec `INSERT INTO orders (id, total) VALUES ( ${id} , ${total} )` ;
}
The SDK is open source and supports TypeScript, Python, Rust, and Go. You can explore the code on GitHub , follow the getting started guide , and dig into the documentation . We'd love your feedback and contributions.
Agents need a way to prove that the code works
Agents make writing code fast, but most teams I talk to end up spending the time they saved trying to figure out whether the code actually works. Recent DORA research shows the same thing: AI speeds up coding but software instability also goes up. 1
If you've reviewed an agent-generated PR, you know how hard it is to tell whether a change will hold up in production. In practice, it's way too easy to type "LGTM" and find out after deploy.
Our team built payments and subscription systems for a hundred million users at Spotify, so we've seen firsthand how expensive a distributed-system bug gets, and how painful it is to unwind. A lot of our customers run financial infrastructure and large marketplaces with the exact same stakes. Hoping a PR works in production just isn't good enough.
"But my agent already runs the system," you might be thinking. Sure, but how much of it is it actually running? Code can compile and pass every test against a mocked queue while still breaking in production: the event gets published, and the consumer never processes it. A green build doesn't tell you if a distributed system actually works.
With the Cloud SDK, your agent runs the app with real databases and queues, locally or in production-like sandboxes. When it changes a flow that writes to a database and publishes a message, it can run the whole path across services, inspect the trace, and fix failures before asking you to review. The agent checks and fixes its own work, instead of handing you a PR to guess on.
Agents shouldn't have cloud credentials
You shouldn’t trust agents with direct access to your cloud account. Encore is designed so you can delegate delivery without giving agents cloud credentials.
The Encore Platform takes the same resource definitions used during development and turns them into working infrastructure in your own AWS or GCP account. It handles provisioning, networking, security, permissions, and deployment using consistent engineering practices.
There's no AI in this part of the pipeline. Provisioning and deployment are fully deterministic: the same code always produces the same infrastructure, and no model ever runs against your cloud account.
So when a PR adds a database or a queue, the Encore Platform sets up the resources and permissions needed to run it in your cloud environment as part of CI/CD. The agent doesn't have to turn a locally working application into a separate set of cloud configuration, and it doesn't need to get permissions and IAM right.
That gives agents a reliable path to production, because Encore takes responsibility for ensuring that if it works locally it will work, safely, in production. We think this is what teams need to be able to delegate more of the delivery workflow to agents, while still keeping ownership of their cloud account and full control over how applications run.
How teams are using Encore today
Teams came to Encore so their engineers could ship independently and spend less time configuring infrastructure or waiting on handoffs.
Now those teams want agents to take on more of the delivery work. We’re evolving Encore to make that possible while engineers continue to design systems and decide what gets built.
Here’s what that looks like at Groupon and Pallet.
Our engineers are 10x more productive with Encore. Work that used to take days of back-and-forth with infrastructure teams now happens automatically, with the same engineering standards enforced across every service. Encore has become the backbone of how we build and ship software with agents.
AI agents now let us build software much faster, and Encore gets it into production just as quickly. It's basically our DevOps team. It's become the foundation for how our engineers and agents build together.
We’ll keep maintaining the original Encore framework
For those already using Encore, nothing needs to change. We’ll continue to maintain it going forward.
When you’re ready, we encourage you to explore the new Cloud SDK. It addresses much of your feedback, including better compatibility with other frameworks, mixing languages in one application, and faster local development and testing. These are improvements we couldn’t bring to the original framework without introducing lots of breaking changes anyway.
The new migration guide explains what’s changed and how to start using the Cloud SDK in your applications.
Our ambition is to make building reliable cloud software with thousands of agents an everyday engineering workflow, equally accessible to small startups and large enterprises.
In the coming months, we'll expand the Cloud SDK's infrastructure primitives, add Azure support, and make it easier to run many agents in parallel in cloud development environments so teams can keep agents working around the clock without relying on laptops or setting up sandboxes.
This €6M round will help us grow the team and move faster on all of it. We're incredibly grateful to DIG Ventures for leading the round and to our returning investors for continuing to support Encore. Personally, I'd like to thank Theo, Ott, and the DIG team for backing what we're building. They understand that as AI turns software development on its head, teams need better solutions for validating agent-generated code and orchestrating the cloud infrastructure to run it.
To the developers and teams whose feedback has helped shape Encore: thank you!! You keep us focused on the problems that matter, and your support is what keeps our team going.
I'm excited to see what people create when all the unoriginal, yet complex, engineering between an idea and secure production-grade software disappears. When builders can focus entirely on solving real problems. That's the future we're working toward, and we'd love for you to be part of it.
The Cloud SDK is open source: star it on GitHub and dig into the documentation . And if you want to help us build, check out our open roles .
Harder, better, faster, stronger.
Google DORA, Balancing AI Tensions , March 2026 ↩
On this page Agents shouldn't write Terraform
Introducing an open-source Cloud SDK for developers and agents
Agents need a way to prove that the code works
Agents shouldn't have cloud credentials
How teams are using Encore today
We’ll keep maintaining the original Encore framework
This blog is presented by Encore , automated infrastructure for humans and agents. Let agents build and validate features with real infrastructure in the dev loop, from local dev to production in your cloud on AWS/GCP.
Like this article? Get future ones straight to your mailbox.
You can unsubscribe at any time.
Introducing Encore × SurrealDB
Combine vector search and graph relationships with a backend agents can build and verify end-to-end.
Build messaging workflows and test backend changes end-to-end locally.
An early look at Encore for Rust, entering beta soon.
Product updates and engineering deep-dives.
Discord GitHub YouTube © 2026 Encore
