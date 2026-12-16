---
source: "https://sevalla.com/blog/why-good-ai-support-makes-human-support-more-important/"
hn_url: "https://news.ycombinator.com/item?id=50927436"
title: "Why good AI support makes human support more important"
article_title: "Why good AI support makes human support more important"
image: "https://sevalla.com/blog/why-good-ai-support-makes-human-support-more-important/og.png"
author: "markgavalda"
captured_at: "2026-12-16T23:48:23Z"
capture_tool: "hn-digest"
hn_id: 50927436
score: 1
comments: 0
posted_at: "2026-12-16T22:49:33Z"
tags:
  - hacker-news
---

# Why good AI support makes human support more important

- HN: [50927436](https://news.ycombinator.com/item?id=50927436)
- Source: [sevalla.com](https://sevalla.com/blog/why-good-ai-support-makes-human-support-more-important/)
- Score: 1
- Comments: 0
- Posted: 2026-12-16T22:49:33Z

## Translation

Title: Why good AI support makes human support more important
Description: How we brought AI into Sevalla support, what five and a half months of data look like, including the unflattering parts, and why human support matters more, not less.

Article text:
Why good AI support makes human support more important Agentic hosting is here. Connect to our MCP now ->
Agentic hosting is here. Connect to our MCP now ->
Use cases Explore all use cases
Why good AI support makes human support more important
How we brought AI into Sevalla support, what five and a half months of data look like, including the unflattering parts, and why human support matters more, not less.
Sevalla is in an unusual spot when it comes to support. We're a PaaS company, and hands-on support isn't what this industry is known for.
Fortunately we come from Kinsta, a company where support is the thing people mention first; Kinsta has a 9.7 rating on G2 and 98% customer satisfaction. That standard came with us, we believe support is a product feature foundational to the service, not a cost center bolted on after the fact.
Here is how we brought AI into Sevalla support, what five and a half months of data look like (including the unflattering parts), and why I think good human support is about to become more important, not less.
My experience with the average AI support function hasn't been great. When my team pitched Stella (our AI support tool) and told me that it could do so much better, I was skeptical.
I'm the General Manager of a business, but I'm also just a regular person living my life online. I use services, I run into problems, and when I see a company replace its human support with a bot that can't understand a basic question - let alone answer it - I get frustrated like everyone else. That is the opposite of what I want for Sevalla.
Given that we treat support as part of our product, AI is only worth having if it solves a problem for our customers, not just for our bottom line. Otherwise it creates more problems, more work for both our customers and us, and it damages our reputation as a brand and product.
A bad bot doesn't just fail to help. It adds a step between the customer and the answer, and it teaches the customer that your company doesn't want to talk to them.
So the question for us was never "can we automate support." It was "can we build something that is better for the customer, and if so, where does it stop."
Stella is a tool running a powerful AI model in a customer-controlled, permission-scoped way, designed to allow you to solve actual problems as quickly as possible. Two things define how Stella works.
Powerful models. We want to make sure we're aligning with the intelligence AI power users are used to. We don't want to ship something a generation behind and call it a feature. It needs to have enough context and be snappy to interact with.
Customer scoping. It is strictly scoped by the customer and only ever gets access to what you allow.
By default, Stella knows nothing about your workloads. It has our public documentation and is tuned to answer questions directly covering product questions and general help.
From there, the decision is up to you. You can set granular permissions for apps, billing data, databases, load balancers, pipelines, static sites and more, and scope them to specific workloads where that applies (eg: to a single application). Most of these groups distinguish between create, read, write and delete operations.
Read-only access. Stella can see logs, deployments, workload status and configuration. Instead of guessing from your description, it sees the exact problem and tells you what to do about it. It becomes more capable and allows you to cut your prompting to: "there's a problem in my application, find it and recommend a solution."
Write access to an application. Stella can change configuration and redeploy, not just diagnose. It won't act unless you explicitly ask. Once it has described the diagnosis, you can tell it to fix the problem itself.
Speed is the part I find hardest to argue with. No staffing model we could put in place will be as fast as Stella. It can read your deployment, config, logs and code in seconds, and return a detailed, complete answer in a few more.
For many customers, this is a safe, scoped, controllable route to resolution, including issues that would otherwise sit outside what a human support team can reasonably dig into.
It would be disingenuous to acknowledge how awesome Stella is while turning a blind eye to potential risks. The two main categories of risk are:
Security. One of the biggest risks I've seen with systems like this is a lack of permission scoping. If it's all or nothing, then I would always choose nothing. This is why we focused on permission scoping. For example, mistakes made during a stateless application deployment are easy to correct. The potential risk with a stateful application or a database is much higher. I can't cover security exhaustively here, but many concerns can be resolved or mitigated with thoughtful permissions.
Mistakes. AI tools can make mistakes; I expect no one will find this to be new information. This is not something we can prevent, but there are numerous methods to mitigate the effects.
We are keenly aware of these risks, and we have strategies in place to mitigate them effectively:
Clear communication. Clear communication is the key to any customer interaction. When enabling Stella you get a clear rundown of how Stella works, how we handle your data, how you can opt out.
Permissions. Our permission scoping will help mitigate a great deal of security risks. It allows you to use Stella confidently with access to public documentation only. Or you can give Stella broader permissions where you deem it safe and reasonable.
Audit trail. We have a detailed audit trail of what the tool is doing and why it is doing it. This will not prevent any specific error, but it does allow us to troubleshoot errors when they occur and minimize their occurrence in the future.
Continuous improvement. We can't eliminate every mistake, even with a human-only team. When we see a human error we right the wrong, learn from it and make sure it doesn't happen again. Our stance is exactly the same with AI tooling.
Security audits. We perform external third-party penetration testing routinely, and we use frontier tools to perform our own penetration testing. We utilize these tools in our daily CI/CD pipelines to ensure ongoing rigor when it comes to security. In addition, we maintain ISO 27001 and SOC 2 Type II certifications with continuous auditing.
One case: out-of-memory kills that weren't a JavaScript leak #
A customer's Next.js app was being killed for running out of memory about twice a day, and Stella found a cause that a bigger plan would not have fixed.
The customer was on a 1 GB plan. They sent a detailed list of questions, asked whether they should move to the 2 GB plan, and told Stella not to change anything. Here is what Stella did:
Rebuilt the crash timeline. The platform's exit-code metric can't give exact kill times, so Stella matched app startup lines with no deploy behind them to short bursts of 503 errors. That turned up 17 unplanned restarts.
Read memory from inside the live container. Using the Linux process files ( /proc/<pid>/smaps ), it found about 730 MB of native memory in glibc's allocator, spread over about 20 memory pools (glibc calls them arenas), and only about 22 MB of JavaScript heap. That ruled out a JavaScript leak.
Found the root cause. The image library, sharp, sizes its thread pool by the CPU count it sees. The container sees 16 CPUs but can only use 0.5, so sharp starts many threads. glibc creates more memory pools as threads increase, and fragmentation in those pools fills the memory.
Corrected its own earlier advice. Stella's first reply suggested a Node.js heap setting. After the deeper data, it said plainly that this setting would not fix the problem.
Gave a cheap, precise fix. MALLOC_ARENA_MAX=2 limits the number of memory pools. A bigger plan would only have doubled the time between crashes. Stella also gave the longer-term fix (generate image sizes at build time and block crawlers from the image endpoint) and found an unrelated bug in the customer's Meta lead webhook.
Was careful with production. Before anything changed, it confirmed the production Node.js and glibc versions matched the customer's own benchmark. It gave exact steps to apply the setting without a rebuild, plus a rollback procedure and a baseline. It changed nothing itself.
The result was measured, not asserted. The customer's engineers tested the fix independently: peak memory fell 32% and memory growth fell 58%. Right after the change, the memory pools dropped from about 20 to 2, exactly the cap.
Stella found the root cause of a production memory problem and gave the fix in under 10 minutes of response time.
In a follow-up conversation a day later, there were no out-of-memory kills, against about two a day before. Memory stayed between roughly 430 and 515 MB, where before it climbed to the limit. One restart did happen in that window, and Stella correctly showed it was the platform moving the container to a new server, not the app. One day is a short window, so treat that part as promising rather than proven. The customer's benchmark is the stronger evidence.
The customer thanked Stella and approved the production change. Then they came back six more times to check their releases.
What five and a half months of usage looks like #
Between June 16 and November 30, 2026, Stella took part in 61% of our support conversations and closed 47% of all conversations without a human.
We didn't request ratings during this period, so we have no real satisfaction score. That's a gap I plan to rectify in Q1 2027. As a stand-in, we assessed 800 random Stella conversations and scored the customer's reaction. Of the 757 scored, 187 (25%) read as satisfied, 71 (9%) as dissatisfied, and 499 (66%) showed no clear signal, mostly because the customer went quiet.
These numbers do not allow me to draw conclusions about what our satisfaction rating is without introducing bias that would surely make it look too optimistic. So here's how I interpret them.
Of the assessed conversations, 91% are not dissatisfied. This is a strong signal that we are onto something with Stella, and it is worth continuing our efforts.
Nine percent of conversations end in clear dissatisfaction, which is not acceptable. While Stella may be worth continuing, we need to proceed with care and thoughtfulness in forging it into a better tool in our arsenal.
I feel that to progress it is important to be honest and transparent about what isn't working. Dissatisfied conversations in our sample clustered around three causes:
Steps that didn't work, mostly around Git and GitHub, domains and SSL, and builds.
Wrong information that a human later had to correct.
Account issues Stella can't act on, such as lockouts, suspensions and billing.
The third is by design but the first two are quality problems. What I'm monitoring closely is handoffs and the share of what Stella closes alone. Handoffs rose 8% in November, and tickets Stella alone closed in November fell 13% from October.
We don't know why yet. The mix of tickets may have changed, or the model Stella is running may have regressed, or both.
Why humans stay in the chain #
I really do think Stella is a marvel of engineering but that doesn't mean it is the best tool or the only tool we should rely on. I'm aware of what AI gets wrong, and where its blind spots are. Humans have to be in the loop in two ways.
Humans oversee Stella. Not every interaction gets reviewed, just as we don't review every message a human teammate sends. However, we need to hold Stella to the same high standards we would hold any team member. We need to ask how we can help it provide more value, how we can make it faster and more accurate, how we can remove customer frustration - and we need to do this continuously while monitoring satisfaction scores.
Humans must be easy to reach. A highly trained person has to be available at any point in the process, for a few reasons. Some problems Stella can't solve

[truncated]

## Original Extract

How we brought AI into Sevalla support, what five and a half months of data look like, including the unflattering parts, and why human support matters more, not less.

Why good AI support makes human support more important Agentic hosting is here. Connect to our MCP now ->
Agentic hosting is here. Connect to our MCP now ->
Use cases Explore all use cases
Why good AI support makes human support more important
How we brought AI into Sevalla support, what five and a half months of data look like, including the unflattering parts, and why human support matters more, not less.
Sevalla is in an unusual spot when it comes to support. We're a PaaS company, and hands-on support isn't what this industry is known for.
Fortunately we come from Kinsta, a company where support is the thing people mention first; Kinsta has a 9.7 rating on G2 and 98% customer satisfaction. That standard came with us, we believe support is a product feature foundational to the service, not a cost center bolted on after the fact.
Here is how we brought AI into Sevalla support, what five and a half months of data look like (including the unflattering parts), and why I think good human support is about to become more important, not less.
My experience with the average AI support function hasn't been great. When my team pitched Stella (our AI support tool) and told me that it could do so much better, I was skeptical.
I'm the General Manager of a business, but I'm also just a regular person living my life online. I use services, I run into problems, and when I see a company replace its human support with a bot that can't understand a basic question - let alone answer it - I get frustrated like everyone else. That is the opposite of what I want for Sevalla.
Given that we treat support as part of our product, AI is only worth having if it solves a problem for our customers, not just for our bottom line. Otherwise it creates more problems, more work for both our customers and us, and it damages our reputation as a brand and product.
A bad bot doesn't just fail to help. It adds a step between the customer and the answer, and it teaches the customer that your company doesn't want to talk to them.
So the question for us was never "can we automate support." It was "can we build something that is better for the customer, and if so, where does it stop."
Stella is a tool running a powerful AI model in a customer-controlled, permission-scoped way, designed to allow you to solve actual problems as quickly as possible. Two things define how Stella works.
Powerful models. We want to make sure we're aligning with the intelligence AI power users are used to. We don't want to ship something a generation behind and call it a feature. It needs to have enough context and be snappy to interact with.
Customer scoping. It is strictly scoped by the customer and only ever gets access to what you allow.
By default, Stella knows nothing about your workloads. It has our public documentation and is tuned to answer questions directly covering product questions and general help.
From there, the decision is up to you. You can set granular permissions for apps, billing data, databases, load balancers, pipelines, static sites and more, and scope them to specific workloads where that applies (eg: to a single application). Most of these groups distinguish between create, read, write and delete operations.
Read-only access. Stella can see logs, deployments, workload status and configuration. Instead of guessing from your description, it sees the exact problem and tells you what to do about it. It becomes more capable and allows you to cut your prompting to: "there's a problem in my application, find it and recommend a solution."
Write access to an application. Stella can change configuration and redeploy, not just diagnose. It won't act unless you explicitly ask. Once it has described the diagnosis, you can tell it to fix the problem itself.
Speed is the part I find hardest to argue with. No staffing model we could put in place will be as fast as Stella. It can read your deployment, config, logs and code in seconds, and return a detailed, complete answer in a few more.
For many customers, this is a safe, scoped, controllable route to resolution, including issues that would otherwise sit outside what a human support team can reasonably dig into.
It would be disingenuous to acknowledge how awesome Stella is while turning a blind eye to potential risks. The two main categories of risk are:
Security. One of the biggest risks I've seen with systems like this is a lack of permission scoping. If it's all or nothing, then I would always choose nothing. This is why we focused on permission scoping. For example, mistakes made during a stateless application deployment are easy to correct. The potential risk with a stateful application or a database is much higher. I can't cover security exhaustively here, but many concerns can be resolved or mitigated with thoughtful permissions.
Mistakes. AI tools can make mistakes; I expect no one will find this to be new information. This is not something we can prevent, but there are numerous methods to mitigate the effects.
We are keenly aware of these risks, and we have strategies in place to mitigate them effectively:
Clear communication. Clear communication is the key to any customer interaction. When enabling Stella you get a clear rundown of how Stella works, how we handle your data, how you can opt out.
Permissions. Our permission scoping will help mitigate a great deal of security risks. It allows you to use Stella confidently with access to public documentation only. Or you can give Stella broader permissions where you deem it safe and reasonable.
Audit trail. We have a detailed audit trail of what the tool is doing and why it is doing it. This will not prevent any specific error, but it does allow us to troubleshoot errors when they occur and minimize their occurrence in the future.
Continuous improvement. We can't eliminate every mistake, even with a human-only team. When we see a human error we right the wrong, learn from it and make sure it doesn't happen again. Our stance is exactly the same with AI tooling.
Security audits. We perform external third-party penetration testing routinely, and we use frontier tools to perform our own penetration testing. We utilize these tools in our daily CI/CD pipelines to ensure ongoing rigor when it comes to security. In addition, we maintain ISO 27001 and SOC 2 Type II certifications with continuous auditing.
One case: out-of-memory kills that weren't a JavaScript leak #
A customer's Next.js app was being killed for running out of memory about twice a day, and Stella found a cause that a bigger plan would not have fixed.
The customer was on a 1 GB plan. They sent a detailed list of questions, asked whether they should move to the 2 GB plan, and told Stella not to change anything. Here is what Stella did:
Rebuilt the crash timeline. The platform's exit-code metric can't give exact kill times, so Stella matched app startup lines with no deploy behind them to short bursts of 503 errors. That turned up 17 unplanned restarts.
Read memory from inside the live container. Using the Linux process files ( /proc/<pid>/smaps ), it found about 730 MB of native memory in glibc's allocator, spread over about 20 memory pools (glibc calls them arenas), and only about 22 MB of JavaScript heap. That ruled out a JavaScript leak.
Found the root cause. The image library, sharp, sizes its thread pool by the CPU count it sees. The container sees 16 CPUs but can only use 0.5, so sharp starts many threads. glibc creates more memory pools as threads increase, and fragmentation in those pools fills the memory.
Corrected its own earlier advice. Stella's first reply suggested a Node.js heap setting. After the deeper data, it said plainly that this setting would not fix the problem.
Gave a cheap, precise fix. MALLOC_ARENA_MAX=2 limits the number of memory pools. A bigger plan would only have doubled the time between crashes. Stella also gave the longer-term fix (generate image sizes at build time and block crawlers from the image endpoint) and found an unrelated bug in the customer's Meta lead webhook.
Was careful with production. Before anything changed, it confirmed the production Node.js and glibc versions matched the customer's own benchmark. It gave exact steps to apply the setting without a rebuild, plus a rollback procedure and a baseline. It changed nothing itself.
The result was measured, not asserted. The customer's engineers tested the fix independently: peak memory fell 32% and memory growth fell 58%. Right after the change, the memory pools dropped from about 20 to 2, exactly the cap.
Stella found the root cause of a production memory problem and gave the fix in under 10 minutes of response time.
In a follow-up conversation a day later, there were no out-of-memory kills, against about two a day before. Memory stayed between roughly 430 and 515 MB, where before it climbed to the limit. One restart did happen in that window, and Stella correctly showed it was the platform moving the container to a new server, not the app. One day is a short window, so treat that part as promising rather than proven. The customer's benchmark is the stronger evidence.
The customer thanked Stella and approved the production change. Then they came back six more times to check their releases.
What five and a half months of usage looks like #
Between June 16 and November 30, 2026, Stella took part in 61% of our support conversations and closed 47% of all conversations without a human.
We didn't request ratings during this period, so we have no real satisfaction score. That's a gap I plan to rectify in Q1 2027. As a stand-in, we assessed 800 random Stella conversations and scored the customer's reaction. Of the 757 scored, 187 (25%) read as satisfied, 71 (9%) as dissatisfied, and 499 (66%) showed no clear signal, mostly because the customer went quiet.
These numbers do not allow me to draw conclusions about what our satisfaction rating is without introducing bias that would surely make it look too optimistic. So here's how I interpret them.
Of the assessed conversations, 91% are not dissatisfied. This is a strong signal that we are onto something with Stella, and it is worth continuing our efforts.
Nine percent of conversations end in clear dissatisfaction, which is not acceptable. While Stella may be worth continuing, we need to proceed with care and thoughtfulness in forging it into a better tool in our arsenal.
I feel that to progress it is important to be honest and transparent about what isn't working. Dissatisfied conversations in our sample clustered around three causes:
Steps that didn't work, mostly around Git and GitHub, domains and SSL, and builds.
Wrong information that a human later had to correct.
Account issues Stella can't act on, such as lockouts, suspensions and billing.
The third is by design but the first two are quality problems. What I'm monitoring closely is handoffs and the share of what Stella closes alone. Handoffs rose 8% in November, and tickets Stella alone closed in November fell 13% from October.
We don't know why yet. The mix of tickets may have changed, or the model Stella is running may have regressed, or both.
Why humans stay in the chain #
I really do think Stella is a marvel of engineering but that doesn't mean it is the best tool or the only tool we should rely on. I'm aware of what AI gets wrong, and where its blind spots are. Humans have to be in the loop in two ways.
Humans oversee Stella. Not every interaction gets reviewed, just as we don't review every message a human teammate sends. However, we need to hold Stella to the same high standards we would hold any team member. We need to ask how we can help it provide more value, how we can make it faster and more accurate, how we can remove customer frustration - and we need to do this continuously while monitoring satisfaction scores.
Humans must be easy to reach. A highly trained person has to be available at any point in the process, for a few reasons. Some problems Stella can't solve

[truncated]
