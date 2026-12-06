---
source: "https://bastian.rieck.me/blog/2026/further/"
hn_url: "https://news.ycombinator.com/item?id=50787732"
title: "Further, Not Faster: Advice for Early-Career Scientists in the Age of AI"
article_title: "Further, Not Faster: Advice for Early-Career Scientists in the Age of AI"
image: ""
author: "Pseudomanifold"
captured_at: "2026-12-06T21:06:07Z"
capture_tool: "hn-digest"
hn_id: 50787732
score: 1
comments: 0
posted_at: "2026-12-06T21:04:23Z"
tags:
  - hacker-news
---

# Further, Not Faster: Advice for Early-Career Scientists in the Age of AI

- HN: [50787732](https://news.ycombinator.com/item?id=50787732)
- Source: [bastian.rieck.me](https://bastian.rieck.me/blog/2026/further/)
- Score: 1
- Comments: 0
- Posted: 2026-12-06T21:04:23Z

## Translation

Title: Further, Not Faster: Advice for Early-Career Scientists in the Age of AI

Article text:
Further, Not Faster: Advice for Early-Career Scientists in the Age of AI
Tags: academia , research , musings
Over the past couple of weeks, I have received several anonymous emails from
early-career researchers who are worried about their future prospects in
science. The core concern is always the same: “If AI can produce results
faster and, presumably, cheaper than I can, what is left for me to do?”
There is also an underlying feeling of being left out, with senior folks
“pulling the ladder up” and bragging about how they outsource grant writing
and code to LLMs. Add to that the feeling that no one can compete with
large labs and their compute, and you have a very bleak picture of the
world. I tried to address some of these worries and decided to share
a more general version of my thoughts here. Everything below is
paraphrased to prevent identifying the writers (even though I myself do
not know them since they make use of anonymous email addresses or
comments).
In a nutshell, my answer is that we should stop trying to go faster
and instead start trying to go further .
Obligatory caveat : These are my views from one particular part of the
research landscape. I do not know how everything will turn out in the
end and I am pretty sure that some of these comments will not age well.
Please take whatever you think is useful and ignore the rest.
The System Was Already Broken To Begin With
First, allow me to speak an uncomfortable truth: The academic system as
we know it is most likely done for, 1 but for once, it is not AI that
broke it. AI just shed light on what has already been broken for a long
time. I am thinking of the following problems specifically:
The growth of our conferences was unsustainable long before the
LLMs became great at producing something that reads like a paper.
Reviewers at all levels were inundated, the signal-to-noise ratio
was dropping like Bitcoin after the recent NSA announcements, and
we proclaimed volume over substance . What is not to like when
a tenured professor brags about “having” $k$ conference papers ?
AI now makes the noise cheaper and faster to produce, making it
harder to ignore. Our system was never designed for this and
we feel it.
There are too many students in the pipeline. The implicit promise of
academia was that everyone could stay, but we failed to keep that
promise. In particular in ML, the PhD was progressively becoming more
of a ticket to a big company rather than a path to scientific
independence. 2
We failed to provide better scientific leadership. For instance, now that
low-quality submissions are flooding everything, the rules concerning
preprints are tightening (and rightfully so, because institutions
like arXiv are fighting against a merciless
deluge) and for many early-career researchers, this
can feel like changing the rules at precisely the time they would
have to rely on them. Here, too, AI exposed the failures that were
already an inherent part of the system.
So, what would help, then? First and foremost, accountability and
transparency . We need to call out those who do not heed our
community’s rules; we also need to discuss ideas and the meaning of
authorship more openly. Second, better (and more honest!) career paths.
My own university, for instance, offers permanent positions for
lecturers and senior scientists—but at the same time, no institution
can grow indefinitely.
The old system therefore absolutely has to be torn down and rebuilt,
but this is a good thing, since it has not served our 3 needs in a long time.
Results Are Easy, Insights Are Hard
Now on to something more controversial, viz., automating research .
I think it is a neat idea akin to hill-climbing, but it needs
well-defined problems with a long history, and, therefore, clear benchmarks.
But most problems are not like that. Reality is messy and
chaotic. Take graph learning, for example. It turns out that many
popular graph benchmark datasets actually do not benefit from having
a graph available in the first place .
When going to higher-order data, the situation is not much better; we
found that none of the existing models 4 really captures topological
information, even when it is crucial for solving a task .
Hence, my understanding is that in geometric deep learning and in
topological deep learning, two of my favorite research fields at the
moment, we are not even close to an agreed-upon “foundation model,” and,
somewhat more worryingly, we appear to have evidence that current models
cannot generalize. Of course, automated research might find the
magic hyperparameter configuration but I think the field is way too
chaotic right now for that to yield immediately useful results.
The same seems to hold outside my immediate bubble. Whenever I talk to
people from other fields or professions, I come away with new problems
that few folks seem to be working on—not because they are not
interesting but because they are hard .
Thus, results are easy now, but insights are still in demand and
short supply. As human researchers, it is our role to bring “taste” and
“discernment,” that is, we should decide which problems matter and
steer accordingly. All of the great successes, including the proof of
the Riemann
hypothesis , had
a human on board, and, moreover, every one of these successes involved
someone with deep knowledge in a topic .
Even if the capabilities of AI systems continue growing, it seems to me
that the future lies in “centaur
teams” more than anything
else.
One other angle I see is to change the game. That is, when competition
seems impossible, we should strive to play a different game. If
everyone around you is speeding up, the paradoxical and counter-intuitive
answer is to deliberately slow down, take the time to really digest
a problem or field, aspire to much more than before, and stop relying on
one-shots.
In my opinion, this is what most people get wrong about AI. We need to
treat it as a tool that we control, so that we can go further, not
necessarily faster . Another mistake is to believe that more is
better . But when it comes to papers, this is obviously wrong—so we
should question our own work more scrupulously than we ever did before.
To me, one reasonable path seems to be to, first , become an expert in
something , and only then use AI. These tools are only powerful if
you know how to wield them properly, and everyone should first learn the
skill before handing it off. 5 From my (arguably comfortable)
position, the biggest danger is not lack of funding or heavy competition
but a new generation of students who know nothing but prompting. Despite
all the good these tools do, we cannot and should not offload our
most important thinking and writing to them. 6
All of this of course should apply to senior people as well. To use the
vernacular of younger generations: Seeing some folks proudly bragging
that an LLM wrote their grant or paper and they do not need students
any more is just pure cringe . I very much believe that this will be
a short and silly transition period. When I read text or see slides that
appear to be AI-generated and, more importantly, never checked by the
human author before , I lose respect for the author, and I suspect that I am
not the only one.
Maybe one of the good things about this revolution is that we will rely
more on the reputation of individuals.
I obviously do not know what the future will bring, but here is what
I told the people who asked me for honest advice:
Invest in building methodological or mathematical maturity in
something . This will serve as your foundation and enable you to
explore the rest of the field. I would always start from the
fundamentals and, in fact, am radically shifting my own work in that
direction.
Look for intuition and explanations. Why does a specific method
work or fail? Can you (empirically or formally) disprove a claim that
everyone takes for granted? Many of my recent works go in that
direction, e.g., our multiverse
work ,
RINGS , as well
as MANTRA and its
extensions .
Publish fewer things, but make them stick. Invest in excellent exposition à la Robert
Ghrist . Strive for clarity in
writing, but also look into other media like blog posts or videos.
Your audience does not have to be big for this to work, it just
needs to exist. Having an idea and showing that it works is no longer
enough; as Schmidhuber’s
writings
amply demonstrate, other folks often end up rediscovering results
that were written up less accessibly. 7
Play to your strengths. Figure out where you have an insight that
others lack. Figure out what your low-hanging fruits are that
others simply cannot reach. One good way to do that is to act as
a bridge between disciplines (cf. Langevin dynamics in machine learning).
Start from a problem domain instead of chasing a trend. Sparse
data? Maybe you need something other than a transformer. Graph data?
Maybe you should check what your model is actually leveraging here.
And so on…
Some other questions that came up repeatedly:
How much risk should I take? I believe that high-risk work has the better
long-term payoff, as long as it does not exclude low-risk work.
Riffing on what I wrote above, you should figure out what is low-risk
for you but high-risk for everyone else. Sometimes this can even be
something as daring as reviving out-of-fashion concepts (cf. kernels
via the neural tangent kernel framework).
How do I develop good research taste? One way is to keep asking
yourself why you find something interesting. Do you like the proofs,
the methods, the applications? Every once in a while, you should also
stop and check whether you are focusing on the right thing. One of the
best things I did was to pull out of projects that were threatening to
scatter me in too many directions at once.
How much should I publish? Many committees are now adopting the
“less is more” approach and asking for your three strongest works. The
perceived rank of venues will matter somewhat—contrary to what
people claim publicly—but it matters far less than the substance of
your work.
How do I handle feeling “not good enough”? By extending empathy
towards yourself. Feeling inadequate often signals a mismatch
between your current skills and your ambition; that does not mean that
it is a lack of ability. Lean into that and see whether you can close
the gap, but cherish the feeling that you actually experience a gap
because it will serve as a motivator.
I am the first to admit that what is happening right now is, to some
extent, alarming . But at the same time, I feel that this is also
exhilarating . Our old system was not kind to everyone, and we may
finally be forced to build a better one. I strongly believe that the
people who want to do science for the sake of science will have an easier
time in it.
I genuinely care about enlarging the cake, not about carving out my own
little slice. So, my advice, distilled to a single sentence: Become an
expert in something , pick the most ambitious problem that excites you,
and pursue it rigorously instead of running in the hamster wheel.
I am sure we can do this. And if you have any thoughts about it, I would
love to hear them.
Until next time, may your future be bright!
And I want to emphasize that there is nothing wrong in wanting to
do a PhD because it opens up other options and directions. My point
is that some students who wanted to stick around were misled into
believing that “the dream” could work for them as well, when in
reality, positions are highly competitive. ↩︎
I really mean our in the sense of “every scientist.” Being
tenured, my view is maybe more stable, but I am also at risk of
suffocating in an avalanche of low-quality submissions, grant
proposals, and applications. ↩︎
More precisely, the models that we were actually able to run and
train in our setup. ↩︎
This mimics our undergraduate education quite well already. For
instance, it has been some time since I last inverted a matrix by
hand…but I think it is overall beneficial for me to know

[truncated]

## Original Extract

Further, Not Faster: Advice for Early-Career Scientists in the Age of AI
Tags: academia , research , musings
Over the past couple of weeks, I have received several anonymous emails from
early-career researchers who are worried about their future prospects in
science. The core concern is always the same: “If AI can produce results
faster and, presumably, cheaper than I can, what is left for me to do?”
There is also an underlying feeling of being left out, with senior folks
“pulling the ladder up” and bragging about how they outsource grant writing
and code to LLMs. Add to that the feeling that no one can compete with
large labs and their compute, and you have a very bleak picture of the
world. I tried to address some of these worries and decided to share
a more general version of my thoughts here. Everything below is
paraphrased to prevent identifying the writers (even though I myself do
not know them since they make use of anonymous email addresses or
comments).
In a nutshell, my answer is that we should stop trying to go faster
and instead start trying to go further .
Obligatory caveat : These are my views from one particular part of the
research landscape. I do not know how everything will turn out in the
end and I am pretty sure that some of these comments will not age well.
Please take whatever you think is useful and ignore the rest.
The System Was Already Broken To Begin With
First, allow me to speak an uncomfortable truth: The academic system as
we know it is most likely done for, 1 but for once, it is not AI that
broke it. AI just shed light on what has already been broken for a long
time. I am thinking of the following problems specifically:
The growth of our conferences was unsustainable long before the
LLMs became great at producing something that reads like a paper.
Reviewers at all levels were inundated, the signal-to-noise ratio
was dropping like Bitcoin after the recent NSA announcements, and
we proclaimed volume over substance . What is not to like when
a tenured professor brags about “having” $k$ conference papers ?
AI now makes the noise cheaper and faster to produce, making it
harder to ignore. Our system was never designed for this and
we feel it.
There are too many students in the pipeline. The implicit promise of
academia was that everyone could stay, but we failed to keep that
promise. In particular in ML, the PhD was progressively becoming more
of a ticket to a big company rather than a path to scientific
independence. 2
We failed to provide better scientific leadership. For instance, now that
low-quality submissions are flooding everything, the rules concerning
preprints are tightening (and rightfully so, because institutions
like arXiv are fighting against a merciless
deluge) and for many early-career researchers, this
can feel like changing the rules at precisely the time they would
have to rely on them. Here, too, AI exposed the failures that were
already an inherent part of the system.
So, what would help, then? First and foremost, accountability and
transparency . We need to call out those who do not heed our
community’s rules; we also need to discuss ideas and the meaning of
authorship more openly. Second, better (and more honest!) career paths.
My own university, for instance, offers permanent positions for
lecturers and senior scientists—but at the same time, no institution
can grow indefinitely.
The old system therefore absolutely has to be torn down and rebuilt,
but this is a good thing, since it has not served our 3 needs in a long time.
Results Are Easy, Insights Are Hard
Now on to something more controversial, viz., automating research .
I think it is a neat idea akin to hill-climbing, but it needs
well-defined problems with a long history, and, therefore, clear benchmarks.
But most problems are not like that. Reality is messy and
chaotic. Take graph learning, for example. It turns out that many
popular graph benchmark datasets actually do not benefit from having
a graph available in the first place .
When going to higher-order data, the situation is not much better; we
found that none of the existing models 4 really captures topological
information, even when it is crucial for solving a task .
Hence, my understanding is that in geometric deep learning and in
topological deep learning, two of my favorite research fields at the
moment, we are not even close to an agreed-upon “foundation model,” and,
somewhat more worryingly, we appear to have evidence that current models
cannot generalize. Of course, automated research might find the
magic hyperparameter configuration but I think the field is way too
chaotic right now for that to yield immediately useful results.
The same seems to hold outside my immediate bubble. Whenever I talk to
people from other fields or professions, I come away with new problems
that few folks seem to be working on—not because they are not
interesting but because they are hard .
Thus, results are easy now, but insights are still in demand and
short supply. As human researchers, it is our role to bring “taste” and
“discernment,” that is, we should decide which problems matter and
steer accordingly. All of the great successes, including the proof of
the Riemann
hypothesis , had
a human on board, and, moreover, every one of these successes involved
someone with deep knowledge in a topic .
Even if the capabilities of AI systems continue growing, it seems to me
that the future lies in “centaur
teams” more than anything
else.
One other angle I see is to change the game. That is, when competition
seems impossible, we should strive to play a different game. If
everyone around you is speeding up, the paradoxical and counter-intuitive
answer is to deliberately slow down, take the time to really digest
a problem or field, aspire to much more than before, and stop relying on
one-shots.
In my opinion, this is what most people get wrong about AI. We need to
treat it as a tool that we control, so that we can go further, not
necessarily faster . Another mistake is to believe that more is
better . But when it comes to papers, this is obviously wrong—so we
should question our own work more scrupulously than we ever did before.
To me, one reasonable path seems to be to, first , become an expert in
something , and only then use AI. These tools are only powerful if
you know how to wield them properly, and everyone should first learn the
skill before handing it off. 5 From my (arguably comfortable)
position, the biggest danger is not lack of funding or heavy competition
but a new generation of students who know nothing but prompting. Despite
all the good these tools do, we cannot and should not offload our
most important thinking and writing to them. 6
All of this of course should apply to senior people as well. To use the
vernacular of younger generations: Seeing some folks proudly bragging
that an LLM wrote their grant or paper and they do not need students
any more is just pure cringe . I very much believe that this will be
a short and silly transition period. When I read text or see slides that
appear to be AI-generated and, more importantly, never checked by the
human author before , I lose respect for the author, and I suspect that I am
not the only one.
Maybe one of the good things about this revolution is that we will rely
more on the reputation of individuals.
I obviously do not know what the future will bring, but here is what
I told the people who asked me for honest advice:
Invest in building methodological or mathematical maturity in
something . This will serve as your foundation and enable you to
explore the rest of the field. I would always start from the
fundamentals and, in fact, am radically shifting my own work in that
direction.
Look for intuition and explanations. Why does a specific method
work or fail? Can you (empirically or formally) disprove a claim that
everyone takes for granted? Many of my recent works go in that
direction, e.g., our multiverse
work ,
RINGS , as well
as MANTRA and its
extensions .
Publish fewer things, but make them stick. Invest in excellent exposition à la Robert
Ghrist . Strive for clarity in
writing, but also look into other media like blog posts or videos.
Your audience does not have to be big for this to work, it just
needs to exist. Having an idea and showing that it works is no longer
enough; as Schmidhuber’s
writings
amply demonstrate, other folks often end up rediscovering results
that were written up less accessibly. 7
Play to your strengths. Figure out where you have an insight that
others lack. Figure out what your low-hanging fruits are that
others simply cannot reach. One good way to do that is to act as
a bridge between disciplines (cf. Langevin dynamics in machine learning).
Start from a problem domain instead of chasing a trend. Sparse
data? Maybe you need something other than a transformer. Graph data?
Maybe you should check what your model is actually leveraging here.
And so on…
Some other questions that came up repeatedly:
How much risk should I take? I believe that high-risk work has the better
long-term payoff, as long as it does not exclude low-risk work.
Riffing on what I wrote above, you should figure out what is low-risk
for you but high-risk for everyone else. Sometimes this can even be
something as daring as reviving out-of-fashion concepts (cf. kernels
via the neural tangent kernel framework).
How do I develop good research taste? One way is to keep asking
yourself why you find something interesting. Do you like the proofs,
the methods, the applications? Every once in a while, you should also
stop and check whether you are focusing on the right thing. One of the
best things I did was to pull out of projects that were threatening to
scatter me in too many directions at once.
How much should I publish? Many committees are now adopting the
“less is more” approach and asking for your three strongest works. The
perceived rank of venues will matter somewhat—contrary to what
people claim publicly—but it matters far less than the substance of
your work.
How do I handle feeling “not good enough”? By extending empathy
towards yourself. Feeling inadequate often signals a mismatch
between your current skills and your ambition; that does not mean that
it is a lack of ability. Lean into that and see whether you can close
the gap, but cherish the feeling that you actually experience a gap
because it will serve as a motivator.
I am the first to admit that what is happening right now is, to some
extent, alarming . But at the same time, I feel that this is also
exhilarating . Our old system was not kind to everyone, and we may
finally be forced to build a better one. I strongly believe that the
people who want to do science for the sake of science will have an easier
time in it.
I genuinely care about enlarging the cake, not about carving out my own
little slice. So, my advice, distilled to a single sentence: Become an
expert in something , pick the most ambitious problem that excites you,
and pursue it rigorously instead of running in the hamster wheel.
I am sure we can do this. And if you have any thoughts about it, I would
love to hear them.
Until next time, may your future be bright!
And I want to emphasize that there is nothing wrong in wanting to
do a PhD because it opens up other options and directions. My point
is that some students who wanted to stick around were misled into
believing that “the dream” could work for them as well, when in
reality, positions are highly competitive. ↩︎
I really mean our in the sense of “every scientist.” Being
tenured, my view is maybe more stable, but I am also at risk of
suffocating in an avalanche of low-quality submissions, grant
proposals, and applications. ↩︎
More precisely, the models that we were actually able to run and
train in our setup. ↩︎
This mimics our undergraduate education quite well already. For
instance, it has been some time since I last inverted a matrix by
hand…but I think it is overall beneficial for me to know

[truncated]
