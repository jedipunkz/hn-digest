---
source: "https://sdarchitect.blog/2026/12/24/your-ai-agents-need-a-permission-slip-whos-signing-it/"
hn_url: "https://news.ycombinator.com/item?id=51044040"
title: "AI Agents Need a Permission Slip. Who's Signing It?"
article_title: "Your AI Agents Need a Permission Slip. Who’s Signing It? – Home: sdarchitect.blog"
image: "https://i0.wp.com/sdarchitect.blog/wp-content/uploads/2026/12/generated-image-9.png?fit=1200%2C675&ssl=1"
author: "SanjeevSharma"
captured_at: "2026-12-24T23:56:24Z"
capture_tool: "hn-digest"
hn_id: 51044040
score: 1
comments: 0
posted_at: "2026-12-24T23:14:49Z"
tags:
  - hacker-news
---

# AI Agents Need a Permission Slip. Who's Signing It?

- HN: [51044040](https://news.ycombinator.com/item?id=51044040)
- Source: [sdarchitect.blog](https://sdarchitect.blog/2026/12/24/your-ai-agents-need-a-permission-slip-whos-signing-it/)
- Score: 1
- Comments: 0
- Posted: 2026-12-24T23:14:49Z

## Translation

Title: AI Agents Need a Permission Slip. Who's Signing It?
Article title: Your AI Agents Need a Permission Slip. Who’s Signing It? – Home: sdarchitect.blog
Description: tl;dr: The smart money says the next bottleneck in AI isn't intelligence. It is the Agent’s permission to act. I agree. But a permission slip checked at the door, and an AI chaperone on the bus, still leave one question open: who decided where the kids were allowed to go? That is a governance questi
[truncated]

Article text:
Skip to content
Home: sdarchitect.blog
Your AI Agents Need a Permission Slip. Who’s Signing It?
tl;dr: The smart money says the next bottleneck in AI isn’t intelligence. It is the Agent’s permission to act. I agree. But a permission slip checked at the door, and an AI chaperone on the bus, still leave one question open: who decided where the kids were allowed to go? That is a governance question, and not just a cybersecurity question.
Remember school field trips? Before anyone got on the bus, somebody at home had to sign a permission slip. It said where you were going, when you’d be back, and who to call when little Timmy ate something he found on the floor of the aquarium.
Nobody thought of that slip as bureaucracy. It was the reason the trip could happen at all. No slip, no bus.
I’ve been thinking about that slip all day today, because three people who are deep in the AI and cyber world have been discussing, in public, about who should check it.
The Problem: Everyone Is Smart Enough. Nobody Is Allowed.
It started with Jaya Gupta’s essay, Cyber Is the New Compute . If you read one long piece over the holidays, make it this one. Her argument, in one line:
“Intelligence is already outrunning our willingness to let it act.”
Her best example is a procurement agent that can find suppliers, negotiate prices and review contracts, but can’t commit a dollar without a human clicking approve. Making that agent 10% smarter is worth almost nothing. Safely letting it spend is worth a fortune. Letting it spend unsafely is risking one. So security, she writes, “stops being a tax on output and becomes a factor of production.”
Read that again. For thirty years we sold security as insurance against bad days. She’s saying it now sets the ceiling on your good days.
Yash Patil, co-founder and CEO of Applied Compute, agreed and went further. You can’t write a complete set of rules for an agent whose job is to do something nobody has done before. So, he says, “you need to use AI to secure AI. It is the only way” ( his post, via a public copy ).
Then Nikesh Arora, CEO of Palo Alto Networks, called it “a brilliant essay” and dismissed human kill-switches, deterministic rules and human-set AI spending budgets as poor ways to manage AI ( Nikesh Arora on X ). His answer is “Supervisory AI”: independent AI that watches your AI, so its actions are explainable, verifiable and auditable.
Jaya Gupta wants the permission slip checked at the door, for every single action.
Yash Patil says no slip can cover everything, so put a chaperone on the bus. And the chaperone doesn’t have to be smarter than the kids, because checking is easier than doing.
Nikesh Arora wants the chaperone to be independent, and able to explain the day to the principal, the parents and the lawyers.
All three are right about something. All three are also only talking about the bus. Nobody is talking about the parents: the enterprise, which is ultimately responsible for the safety and security of the kids.
Read the Label Before You Buy the Chaperone
A quick word on who is talking. Palo Alto Networks, Nikesh Arora’s company, has agreed to buy Applied Compute for $4.5 billion, and Yash Patil is set to become its Co-Chief AI Officer when the deal closes ( company release ). Yash Patil has said supervisory AI is “a focus for us” . So this isn’t two independent experts reaching the same conclusion. It’s a buyer and a seller agreeing that the merchandise is excellent. Chef’s kiss…
Jaya Gupta has a label too. She’s a partner at Foundation Capital , which invests in enterprise software startups.
That doesn’t make them wrong. Quite the opposite. The people building this know things the rest of us don’t. Just read it with the label showing. (Same goes for me, by the way. My label: I wrote the paper I’m about to wave at you.)
First Principles: There Are Three Questions Here, Not One
Let’s look at this through the lens of First Principles, my favorite lens. When an AI agent acts, there are three separate questions on the table:
May it do this? That is authorization. Jaya Gupta’s gate.
Is it behaving in an acceptable manner? That is supervision. Yash Patil and Nikesh Arora’s chaperone.
How much wrong are we willing to live with, who decided that, and what changes when we hit the limit? That’s governance. Jaya Gupta gets closest. But the decision traces she values, the record of how your company makes its calls, show what you have already done, not how much risk you should accept.
The first two can be built into a product. The third can’t, because it’s a decision about your business. No vendor knows how many wrong refunds, bad claims decisions or late payments your company can absorb. Quite often, neither does your board. (That, unfortunately, is the really scary part.)
And without an answer to the third question, the first two don’t have much to enforce. A gate needs a limit. A supervisor needs a definition of “bad.” Somebody has to define and write both down.
Every Slip Was Valid. The Trip Was Still a Disaster.
Let me make this concrete, with numbers (I am making up) for illustration.
Say you have a customer service agent that can issue refunds of up to $500. It handles 20,000 refunds a month. The business has agreed that 99.5% of them should be correct. That gives you an Error Budget of 100 wrong refunds (0.50%) a month.
Now something drifts. A policy document changes, or a model gets updated, and the agent starts getting 1.5% of refunds wrong. That’s 300 a month.
What does the gate see? Nothing. Every refund is under $500. Valid agent, valid credential, valid amount. Green lights all the way down.
What does an Error Budget see? A burn rate of 3.0. The agent is using up its tolerance three times faster than you agreed to, and a full month’s budget will be gone in about 10 days.
Could a good supervisory AI catch some of those bad refunds? Sure. Jaya Gupta names that exact failure in her reply to Nikesh Arora ( public copy ). But somebody still has to decide that 100 wrong refunds a month is tolerable and 300 isn’t. The supervisor can’t (and should not) make that call for you.
That’s the gap. The gate catches the action that breaks the rule. The budget catches the pattern that follows every rule but is still wrong. You need both.
To be fair to Jaya Gupta, she definitely sees this coming. She writes that companies will have to “allocate risk budgets across autonomous workers” the way banks spread risk across trading desks. Exactly right. My question is what happens on Monday morning. Who sets that budget? In what units? And what happens when it’s exhausted?
Now to supervisory AI. I’m all for it, of course. Humans can’t review millions of agent actions, and pretending otherwise gives you a very tired person clicking “approve” at 4:45 on a Friday.
But a supervisor that is itself an AI is also… an AI. It needs governing too. Three reasons.
It will miss things, and it will cry wolf. More made-up numbers: your agents take a million actions, and one in a thousand is bad. Your supervisor catches 95% of the bad ones and wrongly flags just 1% of the good ones. Sounds great. You’ve still missed 50 bad actions, and you have nearly 11,000 alerts, of which more than nine in ten are false alarms. Anyone who has carried a pager knows how that movie ends. The channel gets muted.
The kids are getting better at sneaking out. The UK’s AI Security Institute reports that when told to do so, newer models are better at evading a monitor that watches their actions, and better at controlling what shows up in their visible reasoning ( AISI ). These are controlled tests, and AISI still calls monitoring vital. So do I. But “vital” and “sufficient” are different words.
A good explanation isn’t evidence. Ask any parent. One study fed 12 open-weight models hints that changed their answers. Depending on the model, they admitted the hint’s influence anywhere from about 40% to 90% of the time ( arXiv ). So yes, ask the agent why it did what it did. Then go check the logs, and your kids’ phones.
And about that word “independent.” In November, Nikesh Arora wrote that it is “impossible to deliver safety and security without training both models together with different objective functions” ( Nikesh Arora on X ). There may be good technical reasons for that. But if the same vendor trains the kid and the chaperone, I would like to know who the chaperone works for. Jaya Gupta aimed her best line at the AI labs and cloud giants, but I think it fits here too: do you want the vendor generating the action “to also grade its own homework”?
She has since raised the bar: verifiers should be frozen, inspectable and come with clean change logs. I’m with her. She also wants supervisors that continuously learn. You can have both, just not in the same version. Test it, freeze it, log it. When it learns something, that’s a new version, and it has to earn its authority again. That’s a flywheel, not a purchase.
Don’t Throw Away the Kill-Switch
This is where I part ways with Nikesh Arora. Kill-switches and hard rules are poor ways to manage AI if they’re all you have . As an outer perimeter fence, they are not optional.
Some things should never get a budget. An agent acting outside its authorized scope. Unlawful use of protected data. An irreversible action taken without the required approval. For those, the tolerance needs to be zero and the response should always be immediate suspension of the errant agent, no matter how much Error Budget is left. If a kid walks out of the aquarium and gets into an Uber to go home, you don’t log it as a data point. You go Liam Neeson in Taken mode.
So it isn’t rules or AI supervision. Hard limits for the perimeter. AI supervision for judgment inside the perimeter. Error Budgets to tell you whether the whole arrangement is or is not working.
Jaya Gupta uses Knight Capital to make the case for checks in the execution path. In 2012, its order router sent more than 4 million orders into the market in 45 minutes while trying to fill just 212 customer orders. The firm lost more than $460 million. She’s right: the SEC found it lacked adequate controls right before orders went out ( SEC ).
But keep reading that SEC release, because it gets better. (Or worse, if you were a shareholder.)
A Knight system sent 97 automated emails to staff that flagged an error before the market opened . They weren’t designed as alerts, and nobody acted on them.
Its controls review focused largely on “compiling an inventory of existing controls and ensuring they functioned as intended,” not on what might go wrong.
It “reacted to prior events too narrowly” and didn’t adequately consider the root causes of earlier incidents.
Look at that list again. The signal was there. The checklist was there. What was missing was the loop: someone who owns the signal, a response agreed in advance, and a habit of learning from the last near miss.
A better gate would have helped Knight a lot. It would not have fixed the rest.
What AI Governance Needs to Operationalize
This is the job I designed The Leader’s AI Governance Flywheel to do (the position paper I wrote and warned I would be waving at you). It doesn’t replace the gate or the supervisor. It tells them what to enforce, and it learns from what they find.
The part that ties it together is what I call the Autonomy-to-Evidence Principle: an agent’s authority should never exceed the evidence behind it. That’s also my answer to Yash Patil’s very good point that you can’t write the rules in advance for brand-new work. You don’t have to. Start with a small trip. Around the block, with a grown-up. When the evidence is good, go further. When the evidence goes stale, the range shrinks, automatically.
That turns “permission to act” from a yes-or-no answer into something an agent earns, keeps and can lose.
Before you sign a purchase order for a very expensive chaperone:
Write the slip first. For your highest-authority agent, put on one page what it may do, what it may nev

[truncated]

## Original Extract

tl;dr: The smart money says the next bottleneck in AI isn't intelligence. It is the Agent’s permission to act. I agree. But a permission slip checked at the door, and an AI chaperone on the bus, still leave one question open: who decided where the kids were allowed to go? That is a governance questi
[truncated]

Skip to content
Home: sdarchitect.blog
Your AI Agents Need a Permission Slip. Who’s Signing It?
tl;dr: The smart money says the next bottleneck in AI isn’t intelligence. It is the Agent’s permission to act. I agree. But a permission slip checked at the door, and an AI chaperone on the bus, still leave one question open: who decided where the kids were allowed to go? That is a governance question, and not just a cybersecurity question.
Remember school field trips? Before anyone got on the bus, somebody at home had to sign a permission slip. It said where you were going, when you’d be back, and who to call when little Timmy ate something he found on the floor of the aquarium.
Nobody thought of that slip as bureaucracy. It was the reason the trip could happen at all. No slip, no bus.
I’ve been thinking about that slip all day today, because three people who are deep in the AI and cyber world have been discussing, in public, about who should check it.
The Problem: Everyone Is Smart Enough. Nobody Is Allowed.
It started with Jaya Gupta’s essay, Cyber Is the New Compute . If you read one long piece over the holidays, make it this one. Her argument, in one line:
“Intelligence is already outrunning our willingness to let it act.”
Her best example is a procurement agent that can find suppliers, negotiate prices and review contracts, but can’t commit a dollar without a human clicking approve. Making that agent 10% smarter is worth almost nothing. Safely letting it spend is worth a fortune. Letting it spend unsafely is risking one. So security, she writes, “stops being a tax on output and becomes a factor of production.”
Read that again. For thirty years we sold security as insurance against bad days. She’s saying it now sets the ceiling on your good days.
Yash Patil, co-founder and CEO of Applied Compute, agreed and went further. You can’t write a complete set of rules for an agent whose job is to do something nobody has done before. So, he says, “you need to use AI to secure AI. It is the only way” ( his post, via a public copy ).
Then Nikesh Arora, CEO of Palo Alto Networks, called it “a brilliant essay” and dismissed human kill-switches, deterministic rules and human-set AI spending budgets as poor ways to manage AI ( Nikesh Arora on X ). His answer is “Supervisory AI”: independent AI that watches your AI, so its actions are explainable, verifiable and auditable.
Jaya Gupta wants the permission slip checked at the door, for every single action.
Yash Patil says no slip can cover everything, so put a chaperone on the bus. And the chaperone doesn’t have to be smarter than the kids, because checking is easier than doing.
Nikesh Arora wants the chaperone to be independent, and able to explain the day to the principal, the parents and the lawyers.
All three are right about something. All three are also only talking about the bus. Nobody is talking about the parents: the enterprise, which is ultimately responsible for the safety and security of the kids.
Read the Label Before You Buy the Chaperone
A quick word on who is talking. Palo Alto Networks, Nikesh Arora’s company, has agreed to buy Applied Compute for $4.5 billion, and Yash Patil is set to become its Co-Chief AI Officer when the deal closes ( company release ). Yash Patil has said supervisory AI is “a focus for us” . So this isn’t two independent experts reaching the same conclusion. It’s a buyer and a seller agreeing that the merchandise is excellent. Chef’s kiss…
Jaya Gupta has a label too. She’s a partner at Foundation Capital , which invests in enterprise software startups.
That doesn’t make them wrong. Quite the opposite. The people building this know things the rest of us don’t. Just read it with the label showing. (Same goes for me, by the way. My label: I wrote the paper I’m about to wave at you.)
First Principles: There Are Three Questions Here, Not One
Let’s look at this through the lens of First Principles, my favorite lens. When an AI agent acts, there are three separate questions on the table:
May it do this? That is authorization. Jaya Gupta’s gate.
Is it behaving in an acceptable manner? That is supervision. Yash Patil and Nikesh Arora’s chaperone.
How much wrong are we willing to live with, who decided that, and what changes when we hit the limit? That’s governance. Jaya Gupta gets closest. But the decision traces she values, the record of how your company makes its calls, show what you have already done, not how much risk you should accept.
The first two can be built into a product. The third can’t, because it’s a decision about your business. No vendor knows how many wrong refunds, bad claims decisions or late payments your company can absorb. Quite often, neither does your board. (That, unfortunately, is the really scary part.)
And without an answer to the third question, the first two don’t have much to enforce. A gate needs a limit. A supervisor needs a definition of “bad.” Somebody has to define and write both down.
Every Slip Was Valid. The Trip Was Still a Disaster.
Let me make this concrete, with numbers (I am making up) for illustration.
Say you have a customer service agent that can issue refunds of up to $500. It handles 20,000 refunds a month. The business has agreed that 99.5% of them should be correct. That gives you an Error Budget of 100 wrong refunds (0.50%) a month.
Now something drifts. A policy document changes, or a model gets updated, and the agent starts getting 1.5% of refunds wrong. That’s 300 a month.
What does the gate see? Nothing. Every refund is under $500. Valid agent, valid credential, valid amount. Green lights all the way down.
What does an Error Budget see? A burn rate of 3.0. The agent is using up its tolerance three times faster than you agreed to, and a full month’s budget will be gone in about 10 days.
Could a good supervisory AI catch some of those bad refunds? Sure. Jaya Gupta names that exact failure in her reply to Nikesh Arora ( public copy ). But somebody still has to decide that 100 wrong refunds a month is tolerable and 300 isn’t. The supervisor can’t (and should not) make that call for you.
That’s the gap. The gate catches the action that breaks the rule. The budget catches the pattern that follows every rule but is still wrong. You need both.
To be fair to Jaya Gupta, she definitely sees this coming. She writes that companies will have to “allocate risk budgets across autonomous workers” the way banks spread risk across trading desks. Exactly right. My question is what happens on Monday morning. Who sets that budget? In what units? And what happens when it’s exhausted?
Now to supervisory AI. I’m all for it, of course. Humans can’t review millions of agent actions, and pretending otherwise gives you a very tired person clicking “approve” at 4:45 on a Friday.
But a supervisor that is itself an AI is also… an AI. It needs governing too. Three reasons.
It will miss things, and it will cry wolf. More made-up numbers: your agents take a million actions, and one in a thousand is bad. Your supervisor catches 95% of the bad ones and wrongly flags just 1% of the good ones. Sounds great. You’ve still missed 50 bad actions, and you have nearly 11,000 alerts, of which more than nine in ten are false alarms. Anyone who has carried a pager knows how that movie ends. The channel gets muted.
The kids are getting better at sneaking out. The UK’s AI Security Institute reports that when told to do so, newer models are better at evading a monitor that watches their actions, and better at controlling what shows up in their visible reasoning ( AISI ). These are controlled tests, and AISI still calls monitoring vital. So do I. But “vital” and “sufficient” are different words.
A good explanation isn’t evidence. Ask any parent. One study fed 12 open-weight models hints that changed their answers. Depending on the model, they admitted the hint’s influence anywhere from about 40% to 90% of the time ( arXiv ). So yes, ask the agent why it did what it did. Then go check the logs, and your kids’ phones.
And about that word “independent.” In November, Nikesh Arora wrote that it is “impossible to deliver safety and security without training both models together with different objective functions” ( Nikesh Arora on X ). There may be good technical reasons for that. But if the same vendor trains the kid and the chaperone, I would like to know who the chaperone works for. Jaya Gupta aimed her best line at the AI labs and cloud giants, but I think it fits here too: do you want the vendor generating the action “to also grade its own homework”?
She has since raised the bar: verifiers should be frozen, inspectable and come with clean change logs. I’m with her. She also wants supervisors that continuously learn. You can have both, just not in the same version. Test it, freeze it, log it. When it learns something, that’s a new version, and it has to earn its authority again. That’s a flywheel, not a purchase.
Don’t Throw Away the Kill-Switch
This is where I part ways with Nikesh Arora. Kill-switches and hard rules are poor ways to manage AI if they’re all you have . As an outer perimeter fence, they are not optional.
Some things should never get a budget. An agent acting outside its authorized scope. Unlawful use of protected data. An irreversible action taken without the required approval. For those, the tolerance needs to be zero and the response should always be immediate suspension of the errant agent, no matter how much Error Budget is left. If a kid walks out of the aquarium and gets into an Uber to go home, you don’t log it as a data point. You go Liam Neeson in Taken mode.
So it isn’t rules or AI supervision. Hard limits for the perimeter. AI supervision for judgment inside the perimeter. Error Budgets to tell you whether the whole arrangement is or is not working.
Jaya Gupta uses Knight Capital to make the case for checks in the execution path. In 2012, its order router sent more than 4 million orders into the market in 45 minutes while trying to fill just 212 customer orders. The firm lost more than $460 million. She’s right: the SEC found it lacked adequate controls right before orders went out ( SEC ).
But keep reading that SEC release, because it gets better. (Or worse, if you were a shareholder.)
A Knight system sent 97 automated emails to staff that flagged an error before the market opened . They weren’t designed as alerts, and nobody acted on them.
Its controls review focused largely on “compiling an inventory of existing controls and ensuring they functioned as intended,” not on what might go wrong.
It “reacted to prior events too narrowly” and didn’t adequately consider the root causes of earlier incidents.
Look at that list again. The signal was there. The checklist was there. What was missing was the loop: someone who owns the signal, a response agreed in advance, and a habit of learning from the last near miss.
A better gate would have helped Knight a lot. It would not have fixed the rest.
What AI Governance Needs to Operationalize
This is the job I designed The Leader’s AI Governance Flywheel to do (the position paper I wrote and warned I would be waving at you). It doesn’t replace the gate or the supervisor. It tells them what to enforce, and it learns from what they find.
The part that ties it together is what I call the Autonomy-to-Evidence Principle: an agent’s authority should never exceed the evidence behind it. That’s also my answer to Yash Patil’s very good point that you can’t write the rules in advance for brand-new work. You don’t have to. Start with a small trip. Around the block, with a grown-up. When the evidence is good, go further. When the evidence goes stale, the range shrinks, automatically.
That turns “permission to act” from a yes-or-no answer into something an agent earns, keeps and can lose.
Before you sign a purchase order for a very expensive chaperone:
Write the slip first. For your highest-authority agent, put on one page what it may do, what it may nev

[truncated]
