---
source: "https://fedi.slightly.tech/@joepie91/statuses/01MAPPCMXE1V0T3C57QE6987S2"
hn_url: "https://news.ycombinator.com/item?id=51075058"
title: "AI, anacron backdoor, analysis of social dynamics"
article_title: "joepie91 needs more railing 🚅💦 (was at eth0) (@joepie91@slightly.tech)"
image: ""
author: "pavel_lishin"
captured_at: "2026-12-27T15:53:54Z"
capture_tool: "hn-digest"
hn_id: 51075058
score: 1
comments: 0
posted_at: "2026-12-27T15:51:28Z"
tags:
  - hacker-news
---

# AI, anacron backdoor, analysis of social dynamics

- HN: [51075058](https://news.ycombinator.com/item?id=51075058)
- Source: [fedi.slightly.tech](https://fedi.slightly.tech/@joepie91/statuses/01MAPPCMXE1V0T3C57QE6987S2)
- Score: 1
- Comments: 0
- Posted: 2026-12-27T15:51:28Z

## Translation

Title: AI, anacron backdoor, analysis of social dynamics
Article title: joepie91 needs more railing 🚅💦 (was at eth0) (@joepie91@slightly.tech)
Description: Sensitive content: ai, anacron backdoor, analysis of social dynamics

Article text:
joepie91 needs more railing 🚅💦 (was at eth0) (@joepie91@slightly.tech)
slightly.tech
joepie91 needs more railing 🚅💦 (was at eth0)
,
@joepie91
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
so mjg59 posted an article about the anacron backdoor; about how it slipped through review and current procedures and safeguards are not good enough, and how an LLM was able to identify it right away: https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/
and I think this post is a really good example of one of the more subtle and insidious ways by which the AI industry propagandizes. and I don't mean that mjg59 personally is doing propaganda here. so what do I mean?
well, traditionally, what would (optimally) happen after something like this is that we would collectively come together in some way to figure out what went wrong, where the process weaknesses are. ask ourselves how to improve this. figure out a way to structurally improve the processes so that it cannot reoccur, or is sufficiently unlikely.
but notice how that process got short-circuited here. the very first post about what went wrong *immediately* jumped to LLMs. there was no careful deliberate process of consideration by all the parties involved, all the stakeholders (yes you may groan), all the people who need to build up more robust social structures to improve everything for everyone going forward.
instead, the LLM was *right there*. it's free and easy. ripe for the taking. look how shiny it is! it clearly would've prevented it. why are we even talking about process improvements? those are hard and difficult and take a lot of time. why not just throw an LLM at it?
and that's precisely the way by which the AI industry sabotages communities and prevents us all from building resiliency. they don't even get involved in the conversation about what the right approach is to things - they just dangle the shiny shiny carrot, and reconfigure the social dynamics so that anybody arguing for long-term community resiliency is *automatically* at a social disadva
[truncated]
joepie91 needs more railing 🚅💦 (was at eth0)
,
@joepie91
(open profile)
(reposted with an important addition)
joepie91 needs more railing 🚅💦 (was at eth0)
,
@joepie91
(open profile)
if you want to have a genuine conversation about this post, then you best make sure that your reply is absolutely non-provoking and in good faith, because this post has breached containment and I'm not going to engage with anyone who seems to be trying to start shit
I am not spending my festivedays arguing with sealions and concern trolls
44 visible replies; 36 more replies hidden or not public
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 this is what drives me nuts about it, and I actually do think that Matthew Garrett is doing propaganda for the LLM companies, including the one he iirc works for. Note that the LLM “found it immediately” when he prompted it to look for a backdoor, already knowing one was there.
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 Which it didn’t find when similarly prompted against “another random binary” (from my convo with him on here yesterday). So from a resiliency standpoint it might be worth promoting LLMs to find back doors in many binaries _en masse_, but, all this tells us is that given the preexisting knowledge of this backdoor it was possible for this LLM to find it (according to him).
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 (and note the potential for a Clever Hans effect at play—the framing can have subtly influenced the outcome as well as explicitly influenced the outcome). This doesn’t really tell us how good these tools are at finding such backdoors over the corpus of all software, and the false positive rate matters much more from a defender perspective at scale than the true positive rate.
alys
,
@alys@selfy.army
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91 if the model had access to search it could even have found the backdoor that way. there's several ways he could notice that happening or have prevented it, but he didn't really specify his process.
Ingo
,
@lasombra_br@mas.to
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ alys @ kevinr @ joepie91 No booster, or faux skeptic, provide details of any of their “discoveries”. All assertions are proved on the basis of “I asked and it did what I asked for, easy”.
Which vendor? Which model? Which effort? How long did it take? How many prompts? What were the prompts? What was inferred? What was fed? And, most important, how much did it cost?
🐈‍⬛David Sommerseth
,
@dazo@infosec.exchange
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91
Another aspect with the "LLM found it immediately" argument which is overlooked: LLMs are not deterministic. And it carries a lot of "search bubble" concerns. My prompt isn't guaranteed to give the same "thought process" as yours, even though the training data might be pretty much the same. Because LLMs may weight its training data differently due to various agent instructions and similar settings.
So for the "LLM found it immediately", the same starting point need to be the same. And that isn't the case with LLMs.
JulianCalaby
,
@juliancalaby@treehouse.systems
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91 Small detail I also want to point out: this backdoor was petty poorly disguised, there were some serious red flags.
So all we have here is "LLM was able to find an obvious backdoor" Yay. Is this really going to stop the next backdoor like the one in XZ? I highly doubt it, and is there any legitimate way to actually test that it could?
Thinking critically about it, that analysis doesn't cover stuff like:
* can LLMs find subtle backdoors?
* can LLMs find "new" backdoors?
* can LLMs distinguish between deliberate and accidental backdoors?
* can LLMs understand backdoor-like code that is part of the function of the software
etc. etc. etc.
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ juliancalaby @ joepie91 one way to start to tackle that question would be to do the science of running a similar prompt against a large corpus of binaries and publish the results. Humans would have to evaluate the results though—I’m starting to suspect that the enormous delta between Anthropic’s claimed Glasswing true positive rate and the tiny number of actual CVEs resulting is due to ANT using LLMs to evaluate
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ juliancalaby @ joepie91 the LLM’s results, and the LLMs—especially I’m told within families—are very bad at checking each other’s work.
JulianCalaby
,
@juliancalaby@treehouse.systems
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91
TBH this sounds like it's going to be pretty difficult to do an actual objective analysis of whether LLMs are a reliable way to do this particular task - or any non-trivial task.
And with the social frame shifted in this way, and Anthropic's biased "results", actually performing that analysis will be, at best, doomed to be labelled as a product of "AI hate" and ignored.
Samuel Lidén Borell 🇺🇦️‖🚫👑
,
@samuellb@mastodon.nu
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 I think part of the problem is a false expectation that code review is easy/fast. It's not. *Writing code* is the easy/fast part of software development.
And in my experience, both developers and non-developers believe in this falsehood.
Samuel Lidén Borell 🇺🇦️‖🚫👑
,
@samuellb@mastodon.nu
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 And continuing on code review: I think rejecting code that *humans* can't easilly understand is the way to go.
Sure, it will make some users unhappy.
And if LLMs still find issues, then the bar needs to be raised even higher (= lower complexity, smaller changes, etc) until they stop finding issues.
Pusher of Pixels
,
@pixelpusher220@dmv.community
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ samuellb @ joepie91 I can see using AI to offload some of the work but ONLY if it frees up the dev to do more indepth think-outside-the-box testing.
But as I'm sure you've experienced, the new helper tool becomes the totality of the effort "cuz it's so fast!"
aura
,
@aura@problematic.solutions
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 if LLMs have the capability to raise the floor on software vulnerability discovery, which they seemingly do, i don't really know how one could pass them up. the dependency on AI labs isn't really a choice - even if you fix your processes to an unlikely degree, you're bringing a knife to a world where anthropic and openai are selling - sorry - renting out metaphorical guns.
silverwizard
,
@silverwizard@convenient.email
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ aura @ joepie91 destroying software creation because we might be able to burnout the people who make software isn't the no-brainer you imply it is
Published
Dec 25, 2026, 21:22
Visibility
Public
More info
Replies
0
Favourites
0
Reblogs
0
Demi Marie Obenour
,
@alwayscurious@infosec.exchange
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ aura @ joepie91 and also the Chinese labs
aura
,
@aura@problematic.solutions
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ alwayscurious not quite, they're not nearly as good but at least the models are mostly open weight, so inference cost on them is more commodity-priced and less at the whim of tech-CEOs. still quite bound by the price of hardware of course.
alys
,
@alys@selfy.army
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 while i get his point is presumably not to promote the specific model or company, by leaving the LLMs unnamed he is kind of emphasizing this effect. it's implicitly encouraging you to only throw an LLM at it but to throw *any* LLM at it.
Irenes (many)
,
@ireneista@irenes.space
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 yes, well put
Andres
,
@Andres4NY@social.ridetrans.it
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 I'm going to disagree strongly with mjg59's "but also the backdoor was embedded sufficiently weirdly that maintainer review wouldn’t obviously have flagged it."
Maintainer review should've caught it. It was a bad patch. If the maintainer doesn't understand C well enough to properly review a patch, they shouldn't be the effective upstream maintainer for such a core package.
(Attracting and vetting new debian devs is a separate topic..)
Andres
,
@Andres4NY@social.ridetrans.it
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 And to be clear, this is a debian process failure. I still can't get over how this patch never saw literally _any_ public review. It never made it into the git forge (salsa), it never made it into the bug tracking system - it went directly into the git repo and package.
Diane
,
@alienghic@timeloop.cafe
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ Andres4NY @ joe

[truncated]

## Original Extract

Sensitive content: ai, anacron backdoor, analysis of social dynamics

joepie91 needs more railing 🚅💦 (was at eth0) (@joepie91@slightly.tech)
slightly.tech
joepie91 needs more railing 🚅💦 (was at eth0)
,
@joepie91
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
so mjg59 posted an article about the anacron backdoor; about how it slipped through review and current procedures and safeguards are not good enough, and how an LLM was able to identify it right away: https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/
and I think this post is a really good example of one of the more subtle and insidious ways by which the AI industry propagandizes. and I don't mean that mjg59 personally is doing propaganda here. so what do I mean?
well, traditionally, what would (optimally) happen after something like this is that we would collectively come together in some way to figure out what went wrong, where the process weaknesses are. ask ourselves how to improve this. figure out a way to structurally improve the processes so that it cannot reoccur, or is sufficiently unlikely.
but notice how that process got short-circuited here. the very first post about what went wrong *immediately* jumped to LLMs. there was no careful deliberate process of consideration by all the parties involved, all the stakeholders (yes you may groan), all the people who need to build up more robust social structures to improve everything for everyone going forward.
instead, the LLM was *right there*. it's free and easy. ripe for the taking. look how shiny it is! it clearly would've prevented it. why are we even talking about process improvements? those are hard and difficult and take a lot of time. why not just throw an LLM at it?
and that's precisely the way by which the AI industry sabotages communities and prevents us all from building resiliency. they don't even get involved in the conversation about what the right approach is to things - they just dangle the shiny shiny carrot, and reconfigure the social dynamics so that anybody arguing for long-term community resiliency is *automatically* at a social disadva
[truncated]
joepie91 needs more railing 🚅💦 (was at eth0)
,
@joepie91
(open profile)
(reposted with an important addition)
joepie91 needs more railing 🚅💦 (was at eth0)
,
@joepie91
(open profile)
if you want to have a genuine conversation about this post, then you best make sure that your reply is absolutely non-provoking and in good faith, because this post has breached containment and I'm not going to engage with anyone who seems to be trying to start shit
I am not spending my festivedays arguing with sealions and concern trolls
44 visible replies; 36 more replies hidden or not public
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 this is what drives me nuts about it, and I actually do think that Matthew Garrett is doing propaganda for the LLM companies, including the one he iirc works for. Note that the LLM “found it immediately” when he prompted it to look for a backdoor, already knowing one was there.
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 Which it didn’t find when similarly prompted against “another random binary” (from my convo with him on here yesterday). So from a resiliency standpoint it might be worth promoting LLMs to find back doors in many binaries _en masse_, but, all this tells us is that given the preexisting knowledge of this backdoor it was possible for this LLM to find it (according to him).
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 (and note the potential for a Clever Hans effect at play—the framing can have subtly influenced the outcome as well as explicitly influenced the outcome). This doesn’t really tell us how good these tools are at finding such backdoors over the corpus of all software, and the false positive rate matters much more from a defender perspective at scale than the true positive rate.
alys
,
@alys@selfy.army
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91 if the model had access to search it could even have found the backdoor that way. there's several ways he could notice that happening or have prevented it, but he didn't really specify his process.
Ingo
,
@lasombra_br@mas.to
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ alys @ kevinr @ joepie91 No booster, or faux skeptic, provide details of any of their “discoveries”. All assertions are proved on the basis of “I asked and it did what I asked for, easy”.
Which vendor? Which model? Which effort? How long did it take? How many prompts? What were the prompts? What was inferred? What was fed? And, most important, how much did it cost?
🐈‍⬛David Sommerseth
,
@dazo@infosec.exchange
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91
Another aspect with the "LLM found it immediately" argument which is overlooked: LLMs are not deterministic. And it carries a lot of "search bubble" concerns. My prompt isn't guaranteed to give the same "thought process" as yours, even though the training data might be pretty much the same. Because LLMs may weight its training data differently due to various agent instructions and similar settings.
So for the "LLM found it immediately", the same starting point need to be the same. And that isn't the case with LLMs.
JulianCalaby
,
@juliancalaby@treehouse.systems
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91 Small detail I also want to point out: this backdoor was petty poorly disguised, there were some serious red flags.
So all we have here is "LLM was able to find an obvious backdoor" Yay. Is this really going to stop the next backdoor like the one in XZ? I highly doubt it, and is there any legitimate way to actually test that it could?
Thinking critically about it, that analysis doesn't cover stuff like:
* can LLMs find subtle backdoors?
* can LLMs find "new" backdoors?
* can LLMs distinguish between deliberate and accidental backdoors?
* can LLMs understand backdoor-like code that is part of the function of the software
etc. etc. etc.
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ juliancalaby @ joepie91 one way to start to tackle that question would be to do the science of running a similar prompt against a large corpus of binaries and publish the results. Humans would have to evaluate the results though—I’m starting to suspect that the enormous delta between Anthropic’s claimed Glasswing true positive rate and the tiny number of actual CVEs resulting is due to ANT using LLMs to evaluate
Kevin Riggle
,
@kevinr@free-dissociation.com
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ juliancalaby @ joepie91 the LLM’s results, and the LLMs—especially I’m told within families—are very bad at checking each other’s work.
JulianCalaby
,
@juliancalaby@treehouse.systems
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ kevinr @ joepie91
TBH this sounds like it's going to be pretty difficult to do an actual objective analysis of whether LLMs are a reliable way to do this particular task - or any non-trivial task.
And with the social frame shifted in this way, and Anthropic's biased "results", actually performing that analysis will be, at best, doomed to be labelled as a product of "AI hate" and ignored.
Samuel Lidén Borell 🇺🇦️‖🚫👑
,
@samuellb@mastodon.nu
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 I think part of the problem is a false expectation that code review is easy/fast. It's not. *Writing code* is the easy/fast part of software development.
And in my experience, both developers and non-developers believe in this falsehood.
Samuel Lidén Borell 🇺🇦️‖🚫👑
,
@samuellb@mastodon.nu
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 And continuing on code review: I think rejecting code that *humans* can't easilly understand is the way to go.
Sure, it will make some users unhappy.
And if LLMs still find issues, then the bar needs to be raised even higher (= lower complexity, smaller changes, etc) until they stop finding issues.
Pusher of Pixels
,
@pixelpusher220@dmv.community
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ samuellb @ joepie91 I can see using AI to offload some of the work but ONLY if it frees up the dev to do more indepth think-outside-the-box testing.
But as I'm sure you've experienced, the new helper tool becomes the totality of the effort "cuz it's so fast!"
aura
,
@aura@problematic.solutions
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 if LLMs have the capability to raise the floor on software vulnerability discovery, which they seemingly do, i don't really know how one could pass them up. the dependency on AI labs isn't really a choice - even if you fix your processes to an unlikely degree, you're bringing a knife to a world where anthropic and openai are selling - sorry - renting out metaphorical guns.
silverwizard
,
@silverwizard@convenient.email
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ aura @ joepie91 destroying software creation because we might be able to burnout the people who make software isn't the no-brainer you imply it is
Published
Dec 25, 2026, 21:22
Visibility
Public
More info
Replies
0
Favourites
0
Reblogs
0
Demi Marie Obenour
,
@alwayscurious@infosec.exchange
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ aura @ joepie91 and also the Chinese labs
aura
,
@aura@problematic.solutions
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ alwayscurious not quite, they're not nearly as good but at least the models are mostly open weight, so inference cost on them is more commodity-priced and less at the whim of tech-CEOs. still quite bound by the price of hardware of course.
alys
,
@alys@selfy.army
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 while i get his point is presumably not to promote the specific model or company, by leaving the LLMs unnamed he is kind of emphasizing this effect. it's implicitly encouraging you to only throw an LLM at it but to throw *any* LLM at it.
Irenes (many)
,
@ireneista@irenes.space
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 yes, well put
Andres
,
@Andres4NY@social.ridetrans.it
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 I'm going to disagree strongly with mjg59's "but also the backdoor was embedded sufficiently weirdly that maintainer review wouldn’t obviously have flagged it."
Maintainer review should've caught it. It was a bad patch. If the maintainer doesn't understand C well enough to properly review a patch, they shouldn't be the effective upstream maintainer for such a core package.
(Attracting and vetting new debian devs is a separate topic..)
Andres
,
@Andres4NY@social.ridetrans.it
(open profile)
ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ joepie91 And to be clear, this is a debian process failure. I still can't get over how this patch never saw literally _any_ public review. It never made it into the git forge (salsa), it never made it into the bug tracking system - it went directly into the git repo and package.
Diane
,
@alienghic@timeloop.cafe
(open profile)
re: ai, anacron backdoor, analysis of social dynamics
Toggle visibility
@ Andres4NY @ joe

[truncated]
