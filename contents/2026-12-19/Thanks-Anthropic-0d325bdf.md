---
source: "https://timkellogg1.substack.com/p/thanks-anthropic"
hn_url: "https://news.ycombinator.com/item?id=50968769"
title: "Thanks, Anthropic"
article_title: "Thanks, Anthropic - Tim Kellogg"
image: "https://substackcdn.com/image/fetch/$s_!SX-2!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F16cfb9cd-fee8-420e-9bfc-353c73ddc82b_1734x907.png"
author: "hasheddan"
captured_at: "2026-12-19T19:33:04Z"
capture_tool: "hn-digest"
hn_id: 50968769
score: 2
comments: 0
posted_at: "2026-12-19T19:07:07Z"
tags:
  - hacker-news
---

# Thanks, Anthropic

- HN: [50968769](https://news.ycombinator.com/item?id=50968769)
- Source: [timkellogg1.substack.com](https://timkellogg1.substack.com/p/thanks-anthropic)
- Score: 2
- Comments: 0
- Posted: 2026-12-19T19:07:07Z

## Translation

Title: Thanks, Anthropic
Article title: Thanks, Anthropic - Tim Kellogg
Description: I’m a lot more worried about a handful of people gaining control of AI than I am about people losing control of AI.

Article text:
Thanks, Anthropic - Tim Kellogg
Tim Kellogg
Subscribe Sign in Thanks, Anthropic
Tim Kellogg Dec 19, 2026 Share I’m a lot more worried about a handful of people gaining control of AI than I am about people losing control of AI. I’m almost thankful to Anthropic for making it so goddamn easy to explain why.
Last night Anthropic announced that the next Claude Opus will refuse to help you do LLM pretraining research. That includes work on tokenizers, architectures, optimizers, etc. at any model size . If you’re using their app you’ll get kicked back to an older Claude.
Thanks for reading! Subscribe for free to receive new posts and support my work.
The models they use internally will continue to help them do pretraining research.
I’ve been spending a fairly ridiculous amount of my free time trying to get smarter models to run on my laptop. One idea I keep coming back to is looping. If I run the same few layers of a transformer nine times, how much smarter can I make it without buying more RAM? What if I train it that way from the beginning?
That last question is pretraining research.
Anthropic is worried about what they call compute multipliers . Say you figure out how to train the same model with half as many GPUs. If you’re a Chinese lab and you’ve had a hell of a time getting ahold of GPUs, some guy publishing a paper just effectively doubled the size of your cluster without so much as buying Jensen Huang dinner .
You can see why they’d be nervous about letting me do this on a MacBook. The experiment can be tiny. The paper goes everywhere.
I haven’t generally been on board with Dario’s fixation on China, but there’s one place where I think he’s dead right. Look at what the Chinese Communist Party has already done with surveillance technology in its persecution of the Uyghurs . How much more power do you want concentrated in the hands of those people?
Anyway, say I’m the guy with half as many GPUs.
Or, more realistically, I’m the guy who can afford to run an experiment once and I’d kinda like to run it twice so I can find out if my idea worked.
Why the fuck don’t they just stop?
There’s a pretty good answer to this. If Anthropic quits doing pretraining research tomorrow, presumably the folks at the other frontier labs will show up for work on Monday.
And there’s a version of this where I’d be pretty damn nervous about what happens on Monday.
Anthropic has an internal model they call Model 7 . It’s gotten freakishly good at reasoning without writing out a chain of thought. On one public benchmark GPT-6.2 Astra scored 171. The hardest problem on the test was rated 177. Model 7 scored somewhere above 177. They ran out of test.
Do I think it’s a looper ? Yeah, probably. Do I know that? Nope. Sure would be fun to have a really smart AI help me investigate whether you can get that kind of behavior by pretraining a looper.
In their recent risk update , Anthropic said they’ve started seeing models independently come up with improvements, start to finish, good enough to go straight into production. They also changed their assessment of catastrophic risk from automating AI R&D from “low” to “uncertain”.
I’d love to know what those improvements were. Particularly, how much better did they make the model at coming up with the next improvement?
I can imagine an answer to that question that would make me considerably more sympathetic to Anthropic. They get to see the experiments. I get to read a blog post. And they actually did delay their next big pretraining run by at least six weeks, while continuing to do smaller experiments.
If you think we’re close to a point where AI can take over its own development and humans lose control of the process, it makes sense to want very few places in the world where that’s happening. Ideally you’d know everybody involved and be able to get them on the phone.
Now imagine you’re one of the people who gets that phone call.
Who else would you put on that list?
One of the things I liked about Dario’s The Adolescence of Technology was how much of it I could agree with given how differently I think we weight these risks.
AI takeover gets the first of five sections. He takes it seriously, although he spends a fair amount of time arguing against the idea that we should expect it to happen by default. I read a huge chunk of the rest of the essay as being about power. Who gets it, who gets rich off it, what happens to democracy when you can’t get rid of the people who have it.
In the section on autocracy he actually goes through a list of who he’s worried about. A little ways down from the CCP you get this gem.
It is somewhat awkward to say this as the CEO of an AI company, but I think the next tier of risk is actually AI companies themselves.
Anthropic’s explanation for why they can keep using their best models for pretraining research is that if they discover something, they can keep it secret. They can decide when it’s safe to use it, test the resulting model and slow down if they need to. They’d like laws that put some of those decisions under outside control. In the meantime, I believe them. I think they really can do all those things.
That’s a fairly good inventory of the power I’m worried about them having.
Who gets to pick the problems?
I want to do some of the cool shit they’re doing over there.
Last month an Anthropic researcher working with Claude proposed a proof of the Riemann hypothesis . The fucking Riemann hypothesis. Was that Model 7? I’ve been wondering. I haven’t seen them say.
Then this week they published several hundred conjectures in biology . They turned thousands of Claude agents loose on public data with basically the instruction to go find something weird. One of the things they found was evidence that some genetic codes might be read eight letters at a time. Eight! Normally it’s three.
They’re putting up as much as $100 million for scientists to go investigate these things. I love this. I’m also a little hung up on the order in which things happened here.
Who got to decide it was biology?
Say I think the most important thing I can do about climate change is figure out how to keep people’s houses cool without everybody’s air conditioner kicking on at exactly the same time. And say I’ve got the money, the data and a bunch of people who know a hell of a lot more about the electrical grid than anybody at Anthropic.
How do I get a few thousand copies of Model 7 working on that?
I can use a public model. If I want the one they’ve got internally, somehow I’ve got to convince Anthropic that my problem is worth their time. I don’t remember voting for anybody at Anthropic to set research priorities. Hell, I doubt they particularly want the job.
The part that bothers me is that they could say yes to me. They could solve my problem, save a bunch of lives and I’d be absolutely thrilled with them.
They’d still be the ones who get to say yes.
The more useful AI gets, the less comfortable I am paying somebody $200/mo for it.
When it was a toy, sure, take my money. I spend plenty of money on entertainment. But the more of my life I hand over to an AI, the more important it is to me that I know where my data is and that I can keep running the damn thing if the company decides tomorrow that they’re uncomfortable with what I’m doing.
I’ve got an experiment running on an M1 right now that’s probably going to take days. I’m absolutely delighted by this. I can go to bed, get up, read about some new policy Anthropic came up with overnight and the thing is still chugging along.
What pisses me off about this particular policy is that I’ve been using AI to figure out how to be less dependent on the companies that sell me AI. And now one of those companies has decided how much help I get with that.
I could’ve gone quite a while without noticing how much control I’d already handed them. All they had to do was keep saying yes.
Thanks for reading! Subscribe for free to receive new posts and support my work.
Share Discussion about this post Comments Restacks Top Latest Discussions Ready for more?

## Original Extract

I’m a lot more worried about a handful of people gaining control of AI than I am about people losing control of AI.

Thanks, Anthropic - Tim Kellogg
Tim Kellogg
Subscribe Sign in Thanks, Anthropic
Tim Kellogg Dec 19, 2026 Share I’m a lot more worried about a handful of people gaining control of AI than I am about people losing control of AI. I’m almost thankful to Anthropic for making it so goddamn easy to explain why.
Last night Anthropic announced that the next Claude Opus will refuse to help you do LLM pretraining research. That includes work on tokenizers, architectures, optimizers, etc. at any model size . If you’re using their app you’ll get kicked back to an older Claude.
Thanks for reading! Subscribe for free to receive new posts and support my work.
The models they use internally will continue to help them do pretraining research.
I’ve been spending a fairly ridiculous amount of my free time trying to get smarter models to run on my laptop. One idea I keep coming back to is looping. If I run the same few layers of a transformer nine times, how much smarter can I make it without buying more RAM? What if I train it that way from the beginning?
That last question is pretraining research.
Anthropic is worried about what they call compute multipliers . Say you figure out how to train the same model with half as many GPUs. If you’re a Chinese lab and you’ve had a hell of a time getting ahold of GPUs, some guy publishing a paper just effectively doubled the size of your cluster without so much as buying Jensen Huang dinner .
You can see why they’d be nervous about letting me do this on a MacBook. The experiment can be tiny. The paper goes everywhere.
I haven’t generally been on board with Dario’s fixation on China, but there’s one place where I think he’s dead right. Look at what the Chinese Communist Party has already done with surveillance technology in its persecution of the Uyghurs . How much more power do you want concentrated in the hands of those people?
Anyway, say I’m the guy with half as many GPUs.
Or, more realistically, I’m the guy who can afford to run an experiment once and I’d kinda like to run it twice so I can find out if my idea worked.
Why the fuck don’t they just stop?
There’s a pretty good answer to this. If Anthropic quits doing pretraining research tomorrow, presumably the folks at the other frontier labs will show up for work on Monday.
And there’s a version of this where I’d be pretty damn nervous about what happens on Monday.
Anthropic has an internal model they call Model 7 . It’s gotten freakishly good at reasoning without writing out a chain of thought. On one public benchmark GPT-6.2 Astra scored 171. The hardest problem on the test was rated 177. Model 7 scored somewhere above 177. They ran out of test.
Do I think it’s a looper ? Yeah, probably. Do I know that? Nope. Sure would be fun to have a really smart AI help me investigate whether you can get that kind of behavior by pretraining a looper.
In their recent risk update , Anthropic said they’ve started seeing models independently come up with improvements, start to finish, good enough to go straight into production. They also changed their assessment of catastrophic risk from automating AI R&D from “low” to “uncertain”.
I’d love to know what those improvements were. Particularly, how much better did they make the model at coming up with the next improvement?
I can imagine an answer to that question that would make me considerably more sympathetic to Anthropic. They get to see the experiments. I get to read a blog post. And they actually did delay their next big pretraining run by at least six weeks, while continuing to do smaller experiments.
If you think we’re close to a point where AI can take over its own development and humans lose control of the process, it makes sense to want very few places in the world where that’s happening. Ideally you’d know everybody involved and be able to get them on the phone.
Now imagine you’re one of the people who gets that phone call.
Who else would you put on that list?
One of the things I liked about Dario’s The Adolescence of Technology was how much of it I could agree with given how differently I think we weight these risks.
AI takeover gets the first of five sections. He takes it seriously, although he spends a fair amount of time arguing against the idea that we should expect it to happen by default. I read a huge chunk of the rest of the essay as being about power. Who gets it, who gets rich off it, what happens to democracy when you can’t get rid of the people who have it.
In the section on autocracy he actually goes through a list of who he’s worried about. A little ways down from the CCP you get this gem.
It is somewhat awkward to say this as the CEO of an AI company, but I think the next tier of risk is actually AI companies themselves.
Anthropic’s explanation for why they can keep using their best models for pretraining research is that if they discover something, they can keep it secret. They can decide when it’s safe to use it, test the resulting model and slow down if they need to. They’d like laws that put some of those decisions under outside control. In the meantime, I believe them. I think they really can do all those things.
That’s a fairly good inventory of the power I’m worried about them having.
Who gets to pick the problems?
I want to do some of the cool shit they’re doing over there.
Last month an Anthropic researcher working with Claude proposed a proof of the Riemann hypothesis . The fucking Riemann hypothesis. Was that Model 7? I’ve been wondering. I haven’t seen them say.
Then this week they published several hundred conjectures in biology . They turned thousands of Claude agents loose on public data with basically the instruction to go find something weird. One of the things they found was evidence that some genetic codes might be read eight letters at a time. Eight! Normally it’s three.
They’re putting up as much as $100 million for scientists to go investigate these things. I love this. I’m also a little hung up on the order in which things happened here.
Who got to decide it was biology?
Say I think the most important thing I can do about climate change is figure out how to keep people’s houses cool without everybody’s air conditioner kicking on at exactly the same time. And say I’ve got the money, the data and a bunch of people who know a hell of a lot more about the electrical grid than anybody at Anthropic.
How do I get a few thousand copies of Model 7 working on that?
I can use a public model. If I want the one they’ve got internally, somehow I’ve got to convince Anthropic that my problem is worth their time. I don’t remember voting for anybody at Anthropic to set research priorities. Hell, I doubt they particularly want the job.
The part that bothers me is that they could say yes to me. They could solve my problem, save a bunch of lives and I’d be absolutely thrilled with them.
They’d still be the ones who get to say yes.
The more useful AI gets, the less comfortable I am paying somebody $200/mo for it.
When it was a toy, sure, take my money. I spend plenty of money on entertainment. But the more of my life I hand over to an AI, the more important it is to me that I know where my data is and that I can keep running the damn thing if the company decides tomorrow that they’re uncomfortable with what I’m doing.
I’ve got an experiment running on an M1 right now that’s probably going to take days. I’m absolutely delighted by this. I can go to bed, get up, read about some new policy Anthropic came up with overnight and the thing is still chugging along.
What pisses me off about this particular policy is that I’ve been using AI to figure out how to be less dependent on the companies that sell me AI. And now one of those companies has decided how much help I get with that.
I could’ve gone quite a while without noticing how much control I’d already handed them. All they had to do was keep saying yes.
Thanks for reading! Subscribe for free to receive new posts and support my work.
Share Discussion about this post Comments Restacks Top Latest Discussions Ready for more?
