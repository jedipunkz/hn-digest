---
source: "https://getlago.com/future-of-ai-billing"
hn_url: "https://news.ycombinator.com/item?id=50927840"
title: "The Future of AI Billing: How Metering and Billing Will Work in 2027"
article_title: "The Future of AI Billing: How Metering and Billing Will Work in 2027 | Lago"
image: "https://getlago.com/og/og-future-of-ai-billing.png"
author: "AnhTho_FR"
captured_at: "2026-12-16T23:48:06Z"
capture_tool: "hn-digest"
hn_id: 50927840
score: 1
comments: 0
posted_at: "2026-12-16T23:31:01Z"
tags:
  - hacker-news
---

# The Future of AI Billing: How Metering and Billing Will Work in 2027

- HN: [50927840](https://news.ycombinator.com/item?id=50927840)
- Source: [getlago.com](https://getlago.com/future-of-ai-billing)
- Score: 1
- Comments: 0
- Posted: 2026-12-16T23:31:01Z

## Translation

Title: The Future of AI Billing: How Metering and Billing Will Work in 2027
Article title: The Future of AI Billing: How Metering and Billing Will Work in 2027 | Lago
Description: Billing used to be the last step. AI made it a step in every request. Four shifts we expect by 2027, worked through one AI company's margins, with interactive charts.

Article text:
The Future of AI Billing: How Metering and Billing Will Work in 2027 | Lago Platform Platform
Ingest events and meter usage in real time.
Billing & invoicing without the headaches.
Real-time credit balances, alerts and auto top-ups.
Negotiated deals that provision billing.
Entitlements managed directly in billing.
Flexible cash collection for hybrid billing models.
Revenue analytics you can trust, across every stream.
Accrual-basis revenue, recognized from billing data.
White-label billing for platforms and ecosystems.
AI-powered billing intelligence.
Enterprise billing integrations that scale with you.
Solutions Use Cases Industries Teams Hybrid Plans Combine different pricing models.
Meter and bill any usage metric.
Bill multiple products in one system.
Bill tokens, GPUs, credits and hybrid models.
Complex billing with full compliance control.
Real-time flexible, auditable billing infrastructure.
Handle complex metering and device-level billing.
Don't build billing from scratch.
All your invoice data in one place.
Ship pricing changes without engineering bottlenecks.
Configure billing and verify usage from your terminal.
Build with the CLI and OpenAPI. Plugin optional.
CLI, OpenAPI, APIs, SDKs, and webhooks.
Complete API documentation and reference.
Latest updates and version changes.
Comprehensive guides and tutorials.
Contribute to our open source project.
How metering and billing will work in 2027.
Every launch week, from Winter '26 back.
From signup to revenue, which tool does each job.
Practical articles, guides and playbooks on pricing, billing and AI monetization.
Billing and revenue terms, defined without the marketing.
Work out what Stripe actually costs across its products.
Billing platform comparisons and buyer guides.
Guides and answers to common billing questions.
Loading the deck The Future of AI Billing Copy for agent View as deck Lago · 2027 manifesto
How metering and billing will work in 2027
By Raffi Sarkissian, Co-Founder and CPO · December 2026 · 30 min read
View as deck Copy for agent 0 1 2 3 4 5 6 7 8 9 0 0 1 2 3 4 5 6 7 8 9 0 0 1 2 3 4 5 6 7 8 9 0 2 0 2 $ 0 . 0 1 , 2 8 , 9x–900x
Yearly fall in LLM inference prices at a fixed level of capability
Software companies running hybrid pricing, up from 25%
Already sell AI credits. Another 33% plan to within a year
Anh-Tho Chuong and Raffi Sarkissian on the four predictions Watch the conversation ▶ Anh-Tho Chuong and Raffi Sarkissian on the four predictions
III How AI broke the monthly invoice
IV Relay, one AI company billed four ways
V Shift one: the meter moves into the request
VI Shift two: one customer becomes a crowd
VII Shift three: price detaches from cost
VIII Shift four: the customer becomes an agent
IX The strongest argument against this future
XI What Finance has to get ready for
XII How Lago is building for 2027
XIII How to get ready before 2027
A few years ago, billing was nobody's favorite topic. It lived in the back office, changed when pricing changed, and rarely made it onto a roadmap. AI changed that. When every request carries a real cost, billing becomes a margin question for Finance and an infrastructure question for Engineering, at the same time. Usage-based pricing makes it urgent: revenue now moves with usage, so it has to be measured as usage happens.
AI billing is the system that turns that usage into revenue. Every model call, tool call or finished task becomes an event. A meter aggregates the events, prices and credits turn them into charges, and invoices and payments follow. By 2027 that chain no longer runs once a month. It runs next to every request.
Under seat pricing, an invoice went out on the first of the month and described what had already happened. An AI request costs money while it runs, and the meter has to be there when it does.
The unit price of intelligence keeps falling, between 9x and 900x per year at a fixed level of capability according to Epoch AI, with the fastest drops in the most recent year. AI bills keep growing anyway. Agents make dozens of calls per task. Reasoning models think in thousands of tokens nobody reads. Margin used to be a quarterly number. It is now a property of each request.
This is our view of where metering and billing go from here, told through one hypothetical company and four shifts we expect to be obvious by the end of 2027.
What we believe about billing in 2027:
The meter moves from the end of the month into the request path , and the AI gateway becomes the most accurate meter in the stack.
One customer becomes a crowd of consumers , so knowing who consumed what becomes a governance problem.
Price detaches from cost. Customers buy credits, tiers and outcomes, while the billing system holds the mapping to tokens and margin.
The customer becomes an agent , and every price, limit and balance has to be readable by a machine.
Billing becomes commercial infrastructure , and the companies that treat it as an afterthought find out through their margins.
AI billing is usage-based billing for products whose cost of goods changes with every request. It records what each customer consumed, prices it under that customer's contract, and keeps three things consistent: the balance the customer sees, the invoice they receive and the revenue Finance recognizes.
That definition sounds like usage-based billing , and the pipeline is the same. What changed is where billing sits in the business. Each era moved it a little closer to the product.
Each era moved billing closer to the request
Day 1 Seat era A person Once a month Waiting for month end Usage era An application Once a month, metered in between 0 meter reads, unbilled AI era People, apps and agents on one account Next to every request 1 requests charged Day 1 Day 30 Billing runs Metered, billed later Replay the month Show data Pricing is the commercial decision about which unit to sell and at what price. Our guide to AI pricing models covers that decision. Billing is the system that has to execute it on every event, including the ugly exceptions. This piece is about the second part, because that is where the next two years get decided.
How AI broke the monthly invoice
The first wave of AI products borrowed the seat model, because it was what everyone knew. A flat monthly fee, unlimited use. It worked until usage stopped looking like a person clicking a button.
Then the meters started multiplying. A "price per million tokens" now hides half a dozen prices. Anthropic charges cache reads at 0.1x the base input rate on most models and discounts batch requests by 50%. OpenAI bills reasoning tokens as output tokens , even though the user never sees them. Google lists priority-tier prices that work out to 1.8x standard.
Price of the same input token relative to the standard rate, by how it is served. Multipliers from the providers' public pricing pages.
standard rate Reasoning tokens add a sixth price: OpenAI bills them at the output rate, though the user never sees them.
Show data The same answer to the same question can cost very different amounts depending on cache hits, the service tier and how long the model decided to think.
Companies reacted in two ways. Some passed the variability straight to customers and learned how that feels on the other side. Cursor's June 2025 pricing change ended with a public apology and refunds for unexpected charges. Most moved to a middle ground. In Kyle Poyar's 2026 monetization survey , 37% of software companies now run hybrid pricing, up from 25%, and 29% already sell AI credits, with another 33% planning to within a year.
Hybrid pricing and credits are the right answer to the buyer's problem. They also create a new one for the seller. Once the price the customer pays is decoupled from the cost of serving them, the only place where both are visible at once is the billing system. If it can't see the cost of each request, nobody can.
Relay, one AI company billed four ways
To see why, follow a hypothetical company. Call it Relay. Relay sells an AI support agent, and one of its customers runs 10,000 conversations in a month. The agent resolves 6,000 of them on its own.
Each conversation uses 4,000 fresh input tokens, 20,000 cached input tokens and 2,800 output tokens, of which 2,000 are reasoning the customer never sees. The agent also runs 2,000 web searches across the month. Relay's hypothetical provider charges $2.00 per million fresh input tokens, $0.20 per million cached tokens, $10.00 per million output tokens and $10.00 per 1,000 searches.
Serving one customer costs Relay $420 a month. Output and reasoning are two thirds of it
Relay's monthly provider cost for one customer, before and after a model update doubles reasoning. Hypothetical.
Fresh input $80, cached input $40, web search $20
Show data Now look at four ways Relay could have priced the same usage.
Cost-plus. A $500 platform fee plus provider cost with a 25% markup: $420 × 1.25 = $525 of usage, so the invoice is $500 + $525 = $1,025, with $605 of margin.
Credits. The customer prepaid 100,000 credits for $1,000. A conversation burns 8 credits and a search burns 1, so the month consumed 82,000 credits. Value consumed: 82,000 × $0.01 = $820, a $400 margin, with 18,000 credits left.
Outcomes. $0.15 per resolved conversation: 6,000 × $0.15 = $900, a $480 margin. The 4,000 unresolved conversations still cost tokens and earned nothing.
Reserved capacity. Relay could reserve provider capacity for a hypothetical $1,200 a month instead of paying per token. Token cost per conversation on demand is $400 ÷ 10,000 = $0.04, so the reservation only pays off above $1,200 ÷ $0.04 = 30,000 conversations a month.
Then the provider ships a model update, and the model starts thinking harder. Reasoning doubles to 4,000 tokens per conversation. Output rises to 48 million-token units, 48 × $10.00 = $480, and Relay's cost for the month goes from $420 to $620. The customer sees no difference: same conversations, same resolutions.
The model thinks harder. Relay pays
Relay's monthly margin on one customer as reasoning tokens per conversation grow. Hypothetical. Cost = $140 + $0.10 × (800 + reasoning tokens per conversation).
Revenue $1,275 · +$50 vs 2,000
-$400 $0 $400 $800 0 2,000 4,000 6,000 8,000 Relay loses money below this line Cost-plus: $500 fee + cost × 1.25
Credits: 82,000 credits at $0.01
Outcomes: $0.15 per resolved conversation
Credits hit $0 at 6,000 , outcomes at 6,800 .
Show data Under cost-plus, the customer absorbs the change. Under credits and outcomes, the models buyers prefer, Relay loses $200 of margin in a month without a single line of its own code changing.
That is the story of AI billing in one table. The pricing models customers want move cost risk to the seller, and the seller only survives that if billing keeps the model, token type and cost on every event, even when the customer is never billed in tokens.
Stretch the example over a year and a half, and the pattern gets clearer. Provider prices fall. Models get retired. New ones think longer. Caching arrives. Cost per conversation moves almost every month. The credit price on the customer's contract does not.
Price and cost will never meet again
Relay's price and cost per conversation over 18 months, with credits (flat) and cost-plus (tracks cost). Illustrative scenario, not market data.
Credits price, $0.08 per conversation
$0.00 $0.02 $0.04 $0.06 $0.08 $0.10 Month 1 Month 6 Month 12 Month 18 1 2 3 4 5 6 7 8 Cost above price 1 Month 4 : Provider cuts list prices
2 Month 6 : New reasoning model becomes the default
3 Month 8 : Agent adds tool calls
4 Month 9 : Prompt caching rolls out
5 Month 11 : Model A retired, successor costs more
6 Month 13 : Easy requests routed to a smaller model
7 Month 15 : Provider cuts list prices again
8 Month 17 : Customers send longer contexts
Show data The gap between the two lines is margin, and it moves every month. In months 11 and 12 it goes negative: Relay pays more to serve a conversation than the customer pays for

[truncated]

## Original Extract

Billing used to be the last step. AI made it a step in every request. Four shifts we expect by 2027, worked through one AI company's margins, with interactive charts.

The Future of AI Billing: How Metering and Billing Will Work in 2027 | Lago Platform Platform
Ingest events and meter usage in real time.
Billing & invoicing without the headaches.
Real-time credit balances, alerts and auto top-ups.
Negotiated deals that provision billing.
Entitlements managed directly in billing.
Flexible cash collection for hybrid billing models.
Revenue analytics you can trust, across every stream.
Accrual-basis revenue, recognized from billing data.
White-label billing for platforms and ecosystems.
AI-powered billing intelligence.
Enterprise billing integrations that scale with you.
Solutions Use Cases Industries Teams Hybrid Plans Combine different pricing models.
Meter and bill any usage metric.
Bill multiple products in one system.
Bill tokens, GPUs, credits and hybrid models.
Complex billing with full compliance control.
Real-time flexible, auditable billing infrastructure.
Handle complex metering and device-level billing.
Don't build billing from scratch.
All your invoice data in one place.
Ship pricing changes without engineering bottlenecks.
Configure billing and verify usage from your terminal.
Build with the CLI and OpenAPI. Plugin optional.
CLI, OpenAPI, APIs, SDKs, and webhooks.
Complete API documentation and reference.
Latest updates and version changes.
Comprehensive guides and tutorials.
Contribute to our open source project.
How metering and billing will work in 2027.
Every launch week, from Winter '26 back.
From signup to revenue, which tool does each job.
Practical articles, guides and playbooks on pricing, billing and AI monetization.
Billing and revenue terms, defined without the marketing.
Work out what Stripe actually costs across its products.
Billing platform comparisons and buyer guides.
Guides and answers to common billing questions.
Loading the deck The Future of AI Billing Copy for agent View as deck Lago · 2027 manifesto
How metering and billing will work in 2027
By Raffi Sarkissian, Co-Founder and CPO · December 2026 · 30 min read
View as deck Copy for agent 0 1 2 3 4 5 6 7 8 9 0 0 1 2 3 4 5 6 7 8 9 0 0 1 2 3 4 5 6 7 8 9 0 2 0 2 $ 0 . 0 1 , 2 8 , 9x–900x
Yearly fall in LLM inference prices at a fixed level of capability
Software companies running hybrid pricing, up from 25%
Already sell AI credits. Another 33% plan to within a year
Anh-Tho Chuong and Raffi Sarkissian on the four predictions Watch the conversation ▶ Anh-Tho Chuong and Raffi Sarkissian on the four predictions
III How AI broke the monthly invoice
IV Relay, one AI company billed four ways
V Shift one: the meter moves into the request
VI Shift two: one customer becomes a crowd
VII Shift three: price detaches from cost
VIII Shift four: the customer becomes an agent
IX The strongest argument against this future
XI What Finance has to get ready for
XII How Lago is building for 2027
XIII How to get ready before 2027
A few years ago, billing was nobody's favorite topic. It lived in the back office, changed when pricing changed, and rarely made it onto a roadmap. AI changed that. When every request carries a real cost, billing becomes a margin question for Finance and an infrastructure question for Engineering, at the same time. Usage-based pricing makes it urgent: revenue now moves with usage, so it has to be measured as usage happens.
AI billing is the system that turns that usage into revenue. Every model call, tool call or finished task becomes an event. A meter aggregates the events, prices and credits turn them into charges, and invoices and payments follow. By 2027 that chain no longer runs once a month. It runs next to every request.
Under seat pricing, an invoice went out on the first of the month and described what had already happened. An AI request costs money while it runs, and the meter has to be there when it does.
The unit price of intelligence keeps falling, between 9x and 900x per year at a fixed level of capability according to Epoch AI, with the fastest drops in the most recent year. AI bills keep growing anyway. Agents make dozens of calls per task. Reasoning models think in thousands of tokens nobody reads. Margin used to be a quarterly number. It is now a property of each request.
This is our view of where metering and billing go from here, told through one hypothetical company and four shifts we expect to be obvious by the end of 2027.
What we believe about billing in 2027:
The meter moves from the end of the month into the request path , and the AI gateway becomes the most accurate meter in the stack.
One customer becomes a crowd of consumers , so knowing who consumed what becomes a governance problem.
Price detaches from cost. Customers buy credits, tiers and outcomes, while the billing system holds the mapping to tokens and margin.
The customer becomes an agent , and every price, limit and balance has to be readable by a machine.
Billing becomes commercial infrastructure , and the companies that treat it as an afterthought find out through their margins.
AI billing is usage-based billing for products whose cost of goods changes with every request. It records what each customer consumed, prices it under that customer's contract, and keeps three things consistent: the balance the customer sees, the invoice they receive and the revenue Finance recognizes.
That definition sounds like usage-based billing , and the pipeline is the same. What changed is where billing sits in the business. Each era moved it a little closer to the product.
Each era moved billing closer to the request
Day 1 Seat era A person Once a month Waiting for month end Usage era An application Once a month, metered in between 0 meter reads, unbilled AI era People, apps and agents on one account Next to every request 1 requests charged Day 1 Day 30 Billing runs Metered, billed later Replay the month Show data Pricing is the commercial decision about which unit to sell and at what price. Our guide to AI pricing models covers that decision. Billing is the system that has to execute it on every event, including the ugly exceptions. This piece is about the second part, because that is where the next two years get decided.
How AI broke the monthly invoice
The first wave of AI products borrowed the seat model, because it was what everyone knew. A flat monthly fee, unlimited use. It worked until usage stopped looking like a person clicking a button.
Then the meters started multiplying. A "price per million tokens" now hides half a dozen prices. Anthropic charges cache reads at 0.1x the base input rate on most models and discounts batch requests by 50%. OpenAI bills reasoning tokens as output tokens , even though the user never sees them. Google lists priority-tier prices that work out to 1.8x standard.
Price of the same input token relative to the standard rate, by how it is served. Multipliers from the providers' public pricing pages.
standard rate Reasoning tokens add a sixth price: OpenAI bills them at the output rate, though the user never sees them.
Show data The same answer to the same question can cost very different amounts depending on cache hits, the service tier and how long the model decided to think.
Companies reacted in two ways. Some passed the variability straight to customers and learned how that feels on the other side. Cursor's June 2025 pricing change ended with a public apology and refunds for unexpected charges. Most moved to a middle ground. In Kyle Poyar's 2026 monetization survey , 37% of software companies now run hybrid pricing, up from 25%, and 29% already sell AI credits, with another 33% planning to within a year.
Hybrid pricing and credits are the right answer to the buyer's problem. They also create a new one for the seller. Once the price the customer pays is decoupled from the cost of serving them, the only place where both are visible at once is the billing system. If it can't see the cost of each request, nobody can.
Relay, one AI company billed four ways
To see why, follow a hypothetical company. Call it Relay. Relay sells an AI support agent, and one of its customers runs 10,000 conversations in a month. The agent resolves 6,000 of them on its own.
Each conversation uses 4,000 fresh input tokens, 20,000 cached input tokens and 2,800 output tokens, of which 2,000 are reasoning the customer never sees. The agent also runs 2,000 web searches across the month. Relay's hypothetical provider charges $2.00 per million fresh input tokens, $0.20 per million cached tokens, $10.00 per million output tokens and $10.00 per 1,000 searches.
Serving one customer costs Relay $420 a month. Output and reasoning are two thirds of it
Relay's monthly provider cost for one customer, before and after a model update doubles reasoning. Hypothetical.
Fresh input $80, cached input $40, web search $20
Show data Now look at four ways Relay could have priced the same usage.
Cost-plus. A $500 platform fee plus provider cost with a 25% markup: $420 × 1.25 = $525 of usage, so the invoice is $500 + $525 = $1,025, with $605 of margin.
Credits. The customer prepaid 100,000 credits for $1,000. A conversation burns 8 credits and a search burns 1, so the month consumed 82,000 credits. Value consumed: 82,000 × $0.01 = $820, a $400 margin, with 18,000 credits left.
Outcomes. $0.15 per resolved conversation: 6,000 × $0.15 = $900, a $480 margin. The 4,000 unresolved conversations still cost tokens and earned nothing.
Reserved capacity. Relay could reserve provider capacity for a hypothetical $1,200 a month instead of paying per token. Token cost per conversation on demand is $400 ÷ 10,000 = $0.04, so the reservation only pays off above $1,200 ÷ $0.04 = 30,000 conversations a month.
Then the provider ships a model update, and the model starts thinking harder. Reasoning doubles to 4,000 tokens per conversation. Output rises to 48 million-token units, 48 × $10.00 = $480, and Relay's cost for the month goes from $420 to $620. The customer sees no difference: same conversations, same resolutions.
The model thinks harder. Relay pays
Relay's monthly margin on one customer as reasoning tokens per conversation grow. Hypothetical. Cost = $140 + $0.10 × (800 + reasoning tokens per conversation).
Revenue $1,275 · +$50 vs 2,000
-$400 $0 $400 $800 0 2,000 4,000 6,000 8,000 Relay loses money below this line Cost-plus: $500 fee + cost × 1.25
Credits: 82,000 credits at $0.01
Outcomes: $0.15 per resolved conversation
Credits hit $0 at 6,000 , outcomes at 6,800 .
Show data Under cost-plus, the customer absorbs the change. Under credits and outcomes, the models buyers prefer, Relay loses $200 of margin in a month without a single line of its own code changing.
That is the story of AI billing in one table. The pricing models customers want move cost risk to the seller, and the seller only survives that if billing keeps the model, token type and cost on every event, even when the customer is never billed in tokens.
Stretch the example over a year and a half, and the pattern gets clearer. Provider prices fall. Models get retired. New ones think longer. Caching arrives. Cost per conversation moves almost every month. The credit price on the customer's contract does not.
Price and cost will never meet again
Relay's price and cost per conversation over 18 months, with credits (flat) and cost-plus (tracks cost). Illustrative scenario, not market data.
Credits price, $0.08 per conversation
$0.00 $0.02 $0.04 $0.06 $0.08 $0.10 Month 1 Month 6 Month 12 Month 18 1 2 3 4 5 6 7 8 Cost above price 1 Month 4 : Provider cuts list prices
2 Month 6 : New reasoning model becomes the default
3 Month 8 : Agent adds tool calls
4 Month 9 : Prompt caching rolls out
5 Month 11 : Model A retired, successor costs more
6 Month 13 : Easy requests routed to a smaller model
7 Month 15 : Provider cuts list prices again
8 Month 17 : Customers send longer contexts
Show data The gap between the two lines is margin, and it moves every month. In months 11 and 12 it goes negative: Relay pays more to serve a conversation than the customer pays for

[truncated]
