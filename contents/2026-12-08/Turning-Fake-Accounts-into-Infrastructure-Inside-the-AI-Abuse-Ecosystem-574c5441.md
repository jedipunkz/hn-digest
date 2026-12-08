---
source: "https://castle.io/research/turning-fake-accounts-into-infrastructure-inside-the-ai-abuse-ecosystem"
hn_url: "https://news.ycombinator.com/item?id=50808988"
title: "Turning Fake Accounts into Infrastructure: Inside the AI Abuse Ecosystem"
article_title: "Turning Fake Accounts Into Infrastructure: Inside the AI Abuse Ecosystem – Castle"
image: "https://castle.io/research/og/turning-fake-accounts-into-infrastructure-inside-the-ai-abuse-ecosystem.png"
author: "avastel"
captured_at: "2026-12-08T15:23:45Z"
capture_tool: "hn-digest"
hn_id: 50808988
score: 2
comments: 0
posted_at: "2026-12-08T14:42:53Z"
tags:
  - hacker-news
---

# Turning Fake Accounts into Infrastructure: Inside the AI Abuse Ecosystem

- HN: [50808988](https://news.ycombinator.com/item?id=50808988)
- Source: [castle.io](https://castle.io/research/turning-fake-accounts-into-infrastructure-inside-the-ai-abuse-ecosystem)
- Score: 2
- Comments: 0
- Posted: 2026-12-08T14:42:53Z

## Translation

Title: Turning Fake Accounts into Infrastructure: Inside the AI Abuse Ecosystem
Article title: Turning Fake Accounts Into Infrastructure: Inside the AI Abuse Ecosystem – Castle
Description: How attackers use automated account farms, proxies, and other infrastructure to abuse AI platforms at scale.

Article text:
Turning Fake Accounts Into Infrastructure: Inside the AI Abuse Ecosystem – Castle
Skip to content span]:h-5 [&>span:first-child]:size-5">
Product
Search Ctrl K Login Open menu Research at Castle /
Turning Fake Accounts Into Infrastructure: Inside the AI Abuse Ecosystem
How attackers use automated account farms, proxies, and other infrastructure to abuse AI platforms at scale.
Ecosystem Overview The Complete Abuse Pipeline
Core Capabilities of Account Abuse Platforms
Reconstructing the Pipeline Registration Logs
Broader Implications What it Means for Abusers
What it Means for AI Platforms
Mitigation Strategies Proactive Prevention
Copy link Share Executive Summary #
Disclaimer: Castle’s Research Team conducted this study in April 2026. Account farm tools and attacker techniques evolve quickly, so the exact tooling and operating methods described in this report may have changed since then. Presented numbers reflect what the exposed instances reported at the time of collection.
Castle’s Research Team discovered a coordinated ecosystem of account farms targeting major AI platforms, with 158,691 fake accounts observed across multiple instances. We monitored abuse platforms being used to access promotional prices for OpenAI, Anthropic, and similar services, leveraging disposable infrastructure and automation to bypass detection layers at scale.
Our team conducted a thorough analysis to learn more about the account farm systems targeting LLMs and their impact on platform security, focusing on the following question:
How are abusers instrumenting large-scale automated account farms on AI platforms such as OpenAI?
Our findings explore how the account farms work, how to identify them, and actionable mitigation strategies to reduce their impact on AI platforms.
For AI enterprise security and fraud teams, the risks extend beyond automated registration to extraction campaigns and model distillation. While no one signal is sufficient on its own, defenders of AI platforms (and many other types of SaaS platforms) can combine signals such as email and IP intelligence, browser fingerprints, behavioral telemetry, and usage patterns into a risk-scoring system to make account farming significantly more expensive and less reliable for abusers.
Account farms are abuse services designed to industrialize the account lifecycle of subscription services, in this case targeting AI platforms from giants like OpenAI and Anthropic. The Castle Research Team identified and investigated large-scale account farm systems that were using open-source frameworks to:
Automate fake account creation at scale.
Store account credentials, OAuth tokens, refresh tokens, and account-state metadata.
Organize available account tokens into centralized pools and expose proxy interfaces to route requests across numerous backend accounts on demand.
Track token usage, account status, subscription state, and provider-specific errors.
The above characteristics indicated these were not isolated incidents of fake account creation, but a structured account farming and credential pooling ecosystem.
OpenAI, Anthropic, Google, DeepSeek, and various other AI vendors offer a chat-based UI that users can access for free (with limitations) or through paid subscriptions. Most individual plans start at about $20/month, while premium tiers such as ChatGPT Pro, Claude Max, or Google AI Ultra go up to $200-$250/month (prices at the time of writing).
Users can also access AI platforms via API, in which case usage is measured and billed by tokens , typically per million tokens (MTok). Prices vary a lot across models, from a few cents to tens of dollars per MTok, and output tokens usually cost more than input tokens. Some newly released models offer lower per-token pricing for a limited time after launch.
AI platforms often run promotional campaigns to incentivize new users at both the individual and business level. For example, OpenAI’s Codex offers individual plans and business plans with tailored pricing, as well as promos that offer businesses up to $500 in credits upon team creation. Most vendors also run credit programs for startups, researchers, or hackathons.
Anthropic also occasionally offers increased usage at a discounted price or a fixed amount of credits for new developers when they join.
Free trials, onboarding credits, referral promotions, and usage-based rewards were designed to accelerate AI platform adoption, but have unintentionally created opportunities for attackers to build abuse pipelines to benefit financially from free tiers. The account farm model reduces the cost of access for abusers and increases the scalability of abuse.
At the core of the account farm ecosystem are automated account creation pipelines in which:
Operators rely on automated tooling (bots) to mass-register accounts or complete OAuth flows at scale.
Accounts and OAuth tokens are treated as operational assets.
Tokens are stored in a pooled service that dynamically assigns requests to available credentials.
Our research into the 20+ account farms we observed revealed:
158,691 accounts created across all instances.
The largest instance registered 85,648 accounts.
Three other instances each registered more than 10,000 accounts.
Those numbers indicate that many account farms operate undetected at a significant scale.
In this investigation, we conducted open-source monitoring, exposed-infrastructure analysis, and manual review of registration panels, proxy dashboards, backend endpoints, and related tooling used to automate account creation and route traffic through pooled AI accounts.
The most notable aspect of the account farm ecosystem is the significant scale of abuse it facilitates. With anti-detection infrastructure and tools to optimize automation, such as programmatic emails, CAPTCHA-solving tools, and automated anti-detect browsers, the whole pipeline is designed to scale.
While an individual user might create multiple accounts to benefit from free credits or temporary pricing advantages, that process is too manual and time-consuming to scale beyond isolated opportunistic abuse.
To streamline and scale the process, abusers automate it to require little or no human intervention.
Besides cutting out manual steps, automation allows abusers to operate much faster by creating hundreds of accounts in parallel instead of one at a time.
But despite its clear speed and productivity advantages, automated account creation does bring its own set of challenges. For example, it can trigger security systems.
High-volume IP detection can be triggered by the rapid creation of large quantities of email accounts from just a few IPs.
Fingerprint detection can catch the use of unsophisticated automation frameworks.
Email intelligence tends to flag the use of low-reputation or custom email domains.
But the account creation ecosystem is purposefully built to evade such detection, with tools such as network proxies seamlessly embedded into the pipeline.
Core Capabilities of Account Abuse Platforms #
Today’s account farm ecosystem operates on advanced anti-detection infrastructure with core capabilities powered by a dynamic toolset.
A key resource for scaling fake account creation is access to mass volumes of emails, which tend to be disposable or temporary. While attackers might prefer to use common email providers like Gmail/Outlook/Yahoo, disposable domains are easier to access.
Unlike popular providers, some disposable email services even expose APIs specifically designed to automate mailbox creation and message retrieval at scale. The tradeoff is that custom domains are easier for defenders to block without impacting real users.
Gmail and similar domains, on the other hand, are highly common among real users, so blocking a Gmail address would bring more consequences. That makes them more valuable to abusers.
We observed account farms relying on alternative email platforms, temporary email services, and custom domains for identity provisioning, including a significant pool of 1,730 different email domains used across different instances.
Once the accounts are successfully created, the OAuth credentials are persisted by the platform to be reused. Refresh tokens are saved so they can mint new access tokens to keep each account active, ensuring that a single signup continues to fuel sessions without having to repeat the login flow.
Account tokens are organized through centralized stores in an account proxying tool, such as CLIProxyAPI, CatieCLI, or Sub2API, where each account becomes an entry in a larger pool associated with its current state, validity, and usable credentials. Proxying tools describe themselves as a way to allow users and teams to pool their accounts and share quotas for AI subscriptions.
Once a sufficient pool of valid tokens has been established, operators introduce a proxy layer that abstracts away the underlying accounts entirely.
This transforms a collection of individual accounts into a pool of sessions that can be consumed on demand. It’s where the system shifts from credential collection to service delivery, with incoming requests being forwarded to the backend token pool.
The pooling model introduces two important properties:
It decouples usage from account identity , so consumers no longer interact with specific accounts. Spreading usage across many identities ensures that no single account accumulates enough activity to trigger rate limits or detection.
It enables continuous rotation to handle account churn . As individual accounts and tokens expire, exhaust, or get banned, this allows them to be discarded and replaced without affecting the overall availability of the pool or interrupting the service.
The proxying tool dynamically assigns each request to an available account using routing strategies that resemble load balancing, enabling abusers to access tons of accounts as one, uninterrupted by single-account failures.
Most websites that operate at scale have anti-fraud and anti-bot security systems in place that often rely on device fingerprinting, which leverages information such as screen resolution, type of GPU, and time zone.
Account farms use anti-detect browsers to evade detection by reusing stable, browser-like fingerprints. Unlike regular browsers, which maintain a consistent fingerprint across sessions, anti-detect browsers make it easy for abusers to modify their device fingerprints to help bypass security mechanisms.
Features of anti-detect browsers include:
The ability to modify fingerprinting signals like user-agent strings, GPU information, and system characteristics.
Profile management capabilities that enable users to maintain multiple distinct virtual identities.
Built-in proxy and VPN support to mask IP addresses.
Integration with bot automation frameworks.
Abuse platforms often share information about the software fingerprints used to register or operate accounts in order to maintain consistency between requests.
Account farm pipelines tend to use one or both of two approaches to automate account creation :
Browser-Based Automation: Scraping the sites using crawlers on real browsers or headless variants driven by automation frameworks like Puppeteer or Playwright .
Request-Based (or “HTTP-Based”) Automation : Analyzing the network flow and bypassing the browser by replicating sequences of API calls directly or bypassing challenges using a solver tool (like a CAPTCHA solver).
Browser automation scripts can simulate user actions like opening a page, clicking a button, or submitting a form, just as a human would. This method offers nearly full access to a site’s frontend environment, including JavaScript execution, rendering, and client-side storage.
Since the automation runs inside a real browser, it benefits from built-in handling of cookies, sessions, and HTTP headers, so there’s no need to replicate them manually. But those benefits come with some tradeoffs.
Problems with browser-based automation:
Running full browsers at

[truncated]

## Original Extract

How attackers use automated account farms, proxies, and other infrastructure to abuse AI platforms at scale.

Turning Fake Accounts Into Infrastructure: Inside the AI Abuse Ecosystem – Castle
Skip to content span]:h-5 [&>span:first-child]:size-5">
Product
Search Ctrl K Login Open menu Research at Castle /
Turning Fake Accounts Into Infrastructure: Inside the AI Abuse Ecosystem
How attackers use automated account farms, proxies, and other infrastructure to abuse AI platforms at scale.
Ecosystem Overview The Complete Abuse Pipeline
Core Capabilities of Account Abuse Platforms
Reconstructing the Pipeline Registration Logs
Broader Implications What it Means for Abusers
What it Means for AI Platforms
Mitigation Strategies Proactive Prevention
Copy link Share Executive Summary #
Disclaimer: Castle’s Research Team conducted this study in April 2026. Account farm tools and attacker techniques evolve quickly, so the exact tooling and operating methods described in this report may have changed since then. Presented numbers reflect what the exposed instances reported at the time of collection.
Castle’s Research Team discovered a coordinated ecosystem of account farms targeting major AI platforms, with 158,691 fake accounts observed across multiple instances. We monitored abuse platforms being used to access promotional prices for OpenAI, Anthropic, and similar services, leveraging disposable infrastructure and automation to bypass detection layers at scale.
Our team conducted a thorough analysis to learn more about the account farm systems targeting LLMs and their impact on platform security, focusing on the following question:
How are abusers instrumenting large-scale automated account farms on AI platforms such as OpenAI?
Our findings explore how the account farms work, how to identify them, and actionable mitigation strategies to reduce their impact on AI platforms.
For AI enterprise security and fraud teams, the risks extend beyond automated registration to extraction campaigns and model distillation. While no one signal is sufficient on its own, defenders of AI platforms (and many other types of SaaS platforms) can combine signals such as email and IP intelligence, browser fingerprints, behavioral telemetry, and usage patterns into a risk-scoring system to make account farming significantly more expensive and less reliable for abusers.
Account farms are abuse services designed to industrialize the account lifecycle of subscription services, in this case targeting AI platforms from giants like OpenAI and Anthropic. The Castle Research Team identified and investigated large-scale account farm systems that were using open-source frameworks to:
Automate fake account creation at scale.
Store account credentials, OAuth tokens, refresh tokens, and account-state metadata.
Organize available account tokens into centralized pools and expose proxy interfaces to route requests across numerous backend accounts on demand.
Track token usage, account status, subscription state, and provider-specific errors.
The above characteristics indicated these were not isolated incidents of fake account creation, but a structured account farming and credential pooling ecosystem.
OpenAI, Anthropic, Google, DeepSeek, and various other AI vendors offer a chat-based UI that users can access for free (with limitations) or through paid subscriptions. Most individual plans start at about $20/month, while premium tiers such as ChatGPT Pro, Claude Max, or Google AI Ultra go up to $200-$250/month (prices at the time of writing).
Users can also access AI platforms via API, in which case usage is measured and billed by tokens , typically per million tokens (MTok). Prices vary a lot across models, from a few cents to tens of dollars per MTok, and output tokens usually cost more than input tokens. Some newly released models offer lower per-token pricing for a limited time after launch.
AI platforms often run promotional campaigns to incentivize new users at both the individual and business level. For example, OpenAI’s Codex offers individual plans and business plans with tailored pricing, as well as promos that offer businesses up to $500 in credits upon team creation. Most vendors also run credit programs for startups, researchers, or hackathons.
Anthropic also occasionally offers increased usage at a discounted price or a fixed amount of credits for new developers when they join.
Free trials, onboarding credits, referral promotions, and usage-based rewards were designed to accelerate AI platform adoption, but have unintentionally created opportunities for attackers to build abuse pipelines to benefit financially from free tiers. The account farm model reduces the cost of access for abusers and increases the scalability of abuse.
At the core of the account farm ecosystem are automated account creation pipelines in which:
Operators rely on automated tooling (bots) to mass-register accounts or complete OAuth flows at scale.
Accounts and OAuth tokens are treated as operational assets.
Tokens are stored in a pooled service that dynamically assigns requests to available credentials.
Our research into the 20+ account farms we observed revealed:
158,691 accounts created across all instances.
The largest instance registered 85,648 accounts.
Three other instances each registered more than 10,000 accounts.
Those numbers indicate that many account farms operate undetected at a significant scale.
In this investigation, we conducted open-source monitoring, exposed-infrastructure analysis, and manual review of registration panels, proxy dashboards, backend endpoints, and related tooling used to automate account creation and route traffic through pooled AI accounts.
The most notable aspect of the account farm ecosystem is the significant scale of abuse it facilitates. With anti-detection infrastructure and tools to optimize automation, such as programmatic emails, CAPTCHA-solving tools, and automated anti-detect browsers, the whole pipeline is designed to scale.
While an individual user might create multiple accounts to benefit from free credits or temporary pricing advantages, that process is too manual and time-consuming to scale beyond isolated opportunistic abuse.
To streamline and scale the process, abusers automate it to require little or no human intervention.
Besides cutting out manual steps, automation allows abusers to operate much faster by creating hundreds of accounts in parallel instead of one at a time.
But despite its clear speed and productivity advantages, automated account creation does bring its own set of challenges. For example, it can trigger security systems.
High-volume IP detection can be triggered by the rapid creation of large quantities of email accounts from just a few IPs.
Fingerprint detection can catch the use of unsophisticated automation frameworks.
Email intelligence tends to flag the use of low-reputation or custom email domains.
But the account creation ecosystem is purposefully built to evade such detection, with tools such as network proxies seamlessly embedded into the pipeline.
Core Capabilities of Account Abuse Platforms #
Today’s account farm ecosystem operates on advanced anti-detection infrastructure with core capabilities powered by a dynamic toolset.
A key resource for scaling fake account creation is access to mass volumes of emails, which tend to be disposable or temporary. While attackers might prefer to use common email providers like Gmail/Outlook/Yahoo, disposable domains are easier to access.
Unlike popular providers, some disposable email services even expose APIs specifically designed to automate mailbox creation and message retrieval at scale. The tradeoff is that custom domains are easier for defenders to block without impacting real users.
Gmail and similar domains, on the other hand, are highly common among real users, so blocking a Gmail address would bring more consequences. That makes them more valuable to abusers.
We observed account farms relying on alternative email platforms, temporary email services, and custom domains for identity provisioning, including a significant pool of 1,730 different email domains used across different instances.
Once the accounts are successfully created, the OAuth credentials are persisted by the platform to be reused. Refresh tokens are saved so they can mint new access tokens to keep each account active, ensuring that a single signup continues to fuel sessions without having to repeat the login flow.
Account tokens are organized through centralized stores in an account proxying tool, such as CLIProxyAPI, CatieCLI, or Sub2API, where each account becomes an entry in a larger pool associated with its current state, validity, and usable credentials. Proxying tools describe themselves as a way to allow users and teams to pool their accounts and share quotas for AI subscriptions.
Once a sufficient pool of valid tokens has been established, operators introduce a proxy layer that abstracts away the underlying accounts entirely.
This transforms a collection of individual accounts into a pool of sessions that can be consumed on demand. It’s where the system shifts from credential collection to service delivery, with incoming requests being forwarded to the backend token pool.
The pooling model introduces two important properties:
It decouples usage from account identity , so consumers no longer interact with specific accounts. Spreading usage across many identities ensures that no single account accumulates enough activity to trigger rate limits or detection.
It enables continuous rotation to handle account churn . As individual accounts and tokens expire, exhaust, or get banned, this allows them to be discarded and replaced without affecting the overall availability of the pool or interrupting the service.
The proxying tool dynamically assigns each request to an available account using routing strategies that resemble load balancing, enabling abusers to access tons of accounts as one, uninterrupted by single-account failures.
Most websites that operate at scale have anti-fraud and anti-bot security systems in place that often rely on device fingerprinting, which leverages information such as screen resolution, type of GPU, and time zone.
Account farms use anti-detect browsers to evade detection by reusing stable, browser-like fingerprints. Unlike regular browsers, which maintain a consistent fingerprint across sessions, anti-detect browsers make it easy for abusers to modify their device fingerprints to help bypass security mechanisms.
Features of anti-detect browsers include:
The ability to modify fingerprinting signals like user-agent strings, GPU information, and system characteristics.
Profile management capabilities that enable users to maintain multiple distinct virtual identities.
Built-in proxy and VPN support to mask IP addresses.
Integration with bot automation frameworks.
Abuse platforms often share information about the software fingerprints used to register or operate accounts in order to maintain consistency between requests.
Account farm pipelines tend to use one or both of two approaches to automate account creation :
Browser-Based Automation: Scraping the sites using crawlers on real browsers or headless variants driven by automation frameworks like Puppeteer or Playwright .
Request-Based (or “HTTP-Based”) Automation : Analyzing the network flow and bypassing the browser by replicating sequences of API calls directly or bypassing challenges using a solver tool (like a CAPTCHA solver).
Browser automation scripts can simulate user actions like opening a page, clicking a button, or submitting a form, just as a human would. This method offers nearly full access to a site’s frontend environment, including JavaScript execution, rendering, and client-side storage.
Since the automation runs inside a real browser, it benefits from built-in handling of cookies, sessions, and HTTP headers, so there’s no need to replicate them manually. But those benefits come with some tradeoffs.
Problems with browser-based automation:
Running full browsers at

[truncated]
