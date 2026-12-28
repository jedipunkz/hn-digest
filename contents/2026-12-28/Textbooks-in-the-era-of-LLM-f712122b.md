---
source: "https://systemsapproach.org/2026/06/01/textbooks-in-tokenland/"
hn_url: "https://news.ycombinator.com/item?id=51083394"
title: "Textbooks in the era of LLM"
article_title: "Textbooks in Tokenland - Systems Approach"
image: "https://i0.wp.com/systemsapproach.org/wp-content/uploads/2025/12/Library_of_the_Universtity_of_Coimbra.jpg?fit=680%2C453&ssl=1"
author: "teleforce"
captured_at: "2026-12-28T07:46:34Z"
capture_tool: "hn-digest"
hn_id: 51083394
score: 1
comments: 0
posted_at: "2026-12-28T07:43:39Z"
tags:
  - hacker-news
---

# Textbooks in the era of LLM

- HN: [51083394](https://news.ycombinator.com/item?id=51083394)
- Source: [systemsapproach.org](https://systemsapproach.org/2026/06/01/textbooks-in-tokenland/)
- Score: 1
- Comments: 0
- Posted: 2026-12-28T07:43:39Z

## Translation

Title: Textbooks in the era of LLM
Article title: Textbooks in Tokenland - Systems Approach
Description: Teaching judgement and providing guidance on how to think about complex systems are areas where we think we still have the edge over LLMs.

Article text:
Textbooks in Tokenland - Systems Approach
Skip to content
About Us
It has been a few years since a colleague first suggested to me that writing textbooks was no longer worthwhile when everyone could get their information from large language models (LLMs). As I always try to take a balanced view on LLMs—neither subscribing to the hype nor dismissing them out of hand—I feel the need to engage with this viewpoint rather than just writing books as we have for the last 30 years. As LLMs have improved , it’s clear that a query about a networking topic, which might have once led a student to the online version of one of our open source books, will increasingly (for better or worse) be answered by an LLM. Recent announcements by Google exemplify the latest efforts to minimize direct reader engagement with any source material outside an LLM.
At this year’s SIGCOMM conference there is a workshop on networking education , which is obviously of interest to us at Systems Approach given our focus on textbooks and other educational materials. We contributed to an earlier instance of this workshop, discussing our foray into open source textbook publishing, in 2020. The workshop this year has the somewhat provocative title “Networking Education for the AI Generation”. That has led to my thinking again about what value we can offer as authors in this brave new world.
A guiding principle of our work, going all the way back to our first edition of Computer Networks: A Systems Approach (1996), has been to provide the reader with a sense of perspective. One of our favorite reviewer quotes appeared on the jacket of our first edition, from Chris Edmondson-Yurkanan:
This book is incredibly rich in perspective! Each network protocol is first motivated by a unique description of the problem that needs to be solved, followed by a very clean abstraction of the important issues, and finished with a discussion of performance and implementation. I like this book as much as I like the Hennessy/Patterson architecture texts.
We don’t just love the comparison to legendary computer architecture pioneers and authors Hennessy and Patterson . This sense of perspective is what we were striving for in 1996, and we think it’s still a unique value proposition compared to what one gets from an LLM. Perspective means helping the reader see the bigger picture, and situating technologies relative to that big-picture view.
In those early days, one of our principles was: don’t be an encyclopedia. By that we meant: don’t assume that every networking technology or protocol needs to get its own paragraph or subsection. Help the reader grasp the important aspects of networking. Choosing what to omit is a part of that goal just as much as choosing what to include, because that tells the reader what’s central rather than peripheral.
Deciding what to leave out has always been a bit of a challenge with the revisions to our book: it’s painful to drop a section that you sweated over in the last edition. With each edition we’ve tried to be disciplined in dropping technologies that haven’t stood the test of time or that don’t serve an important purpose to illustrate some foundational principle. Our new edition is such a comprehensive refactoring relative to prior editions—essentially a clean slate approach—that it’s been much easier to drop material that doesn’t serve a solid educational purpose.
If “don’t be an encyclopedia” guided us in previous editions, “don’t replicate an LLM” is a reasonable goal for this one. Just as an encyclopedia has something on every topic, an LLM will give you an answer to any question (making something up if necessary). But how does the student of today know which questions to ask? That is where we hope our sense of perspective comes into play.
One of the challenges to providing a sense of perspective was described in Larry’s “fitting it all in your head” post. With modern networks being so complex, how does a student get a mental picture of networking in their head? After a couple of iterations on our book outline with input from some friendly professors, we’ve settled on a 3-part structure for the book, with Part I aiming to solve this problem. It starts by defining the problem space that today’s networks need to address and then gives a top-to-bottom view of networking—necessarily leaving out a lot of details. Our thinking is that by covering key requirements such as scalability, cost effectiveness, resource sharing, and performance, and some core implementation artifacts like application protocols (exemplified by HTTP), packet switching (exemplified by Ethernet), we can get across a big picture of networking in Part I. In other words we are using a two-pass approach.
The rest of the book—the second pass—fills in the details. Part II focuses on what’s inside the network: routers, routing protocols, shared resources that need to be managed, etc. Part III covers what happens at the edge to make the network useful: reliable delivery, message transactions, secure channels, overlays, and so on. I’m sure lots of these details could be delivered by an LLM, but it is the book-length structure of concepts that gives the reader a big-picture view within which the details make sense.
Closely related to the matter of perspective is the question of how a student can develop good judgement in matters of system design. We often use the end-to-end arguments as a canonical example of a system design principle—in this case, how to make judgements about function placement within a networked system. Another example cropped up last week in the flurry of articles and obituaries that were published after the death of Peter G. Neumann. Security expert Steve Bellovin wrote about PGN ’s extraordinary abilities as a systems thinker, using the example of buffer overflows. What causes buffer overflows?
Take your choice, then: the person, the language, the compiler, the OS, or the hardware? The real answer is that it’s a system problem: all of these pieces interact.
This is what Peter really understood—and taught others.
Teaching judgement and providing guidance on how to think about complex systems—these are areas where we like to think we still have the edge over LLMs. Not many people have the luck to be educated by someone like Peter G. Neumann (who in turn was influenced by discussions with Einstein!) but the nuances of systems thinking are, in our view, teachable. That’s what we aim to teach in our books, rather than a collection of protocol machinery.
As I was working on this piece, I came across a new article from Emily Bender that revisits her famous “ Stochastic Parrots ” paper of 2021. This quote (actually from the original paper) jumped out, capturing what we can do in our books that an LLM can’t:
Text generated by an LM is not grounded in communicative intent, any model of the world, or any model of the reader’s state of mind. It can’t have been, because the training data never included sharing thoughts with a listener, nor does the machine have the ability to do that.
(Go read the article, which backs up that stark claim.) This is, I think, a version of what Brooks called the “ symbol grounding problem “—LLMs lack a model of the world, and what we are trying to do is enable our readers to build a model of the world of networking.
There remains a question of how people will find our books if the default way to answer any question is to ask an LLM. We’re cautiously optimistic that those seeking to teach networking will continue to refer students to our book. Whether students decide that the book is more useful to them than an LLM is, I suppose, a question that will be answered in due course. If recent pushback on commencement speakers arguing for the inevitability of A.I. tells us anything, we might have some grounds for optimism.
While we hesitate to compare our work to the creative endeavors of Zadie Smith, we enjoyed her spirited defence of the value of human-powered creative work in a recent speech .
One reason we keep producing a newsletter is that email still sort-of works as a way to get our content into the hands of readers. We recently passed 3,000 subscribers, so thanks for supporting our work. We have an archive of posts going back to 2020, and our curated collection of essays that aims to pass along the ideas behind systems thinking is available here .
Share on Mastodon (Opens in new window)
Mastodon
Loading…
Discover more from Systems Approach
Subscribe to get the latest posts sent to your email.
Responses to “Textbooks in Tokenland”
Phil
June 1, 2026
This is a remarkable point of view, deftfully straddling the line between the hype and promise of LLMs. I hadn’t considered the economic advantages of killing the search engine to increase dual time on the advertising sites. The increasing inaccessibility of original content will be a tremendous loss.
I fully agree with your perspective; writing with intent and point of view provides irreplaceably rich information. Once again, you are living up to your name by zooming out and looking at LLMs as a system rather than a product. Your advice on generating content and perspective in the era of LLMs is sharp, well referenced, and actionable. This is why I subscribe.
rprustagi
June 1, 2026
I really liked ‘“don’t replicate an LLM” is a reasonable goal’.
Incentive for a student to come to a class is to participate in live discussion and get all the perspective, experience and anecdotal summary in the given context.
That is my goal to achieve in my classes
Aderemi OJ
June 3, 2026
@bsd80d9a8044275 Hello Sir Bruce & Systems Approach Team. Thanks for the networking resource.
Language models presume intuition in a specific domain(understanding without conscious reasoning or study).
But a person cannot elicit intuition in a field they don't have experience in.
Didactic resource help build intuition required to put language models to meaningful use.
Datasets are never a replacement for anecdotes.
It was Hawthorne who said "easy reading makes for a difficult writing".
Reply on the Fediverse
Remote Reply
Original Comment URL
Paste the comment URL into the search field of your favorite open social app or platform.
Comment URL
Your Profile
Or, if you know your own profile, we can start things that way!
Why do I need to enter my profile?
This site is part of the ⁂ open social web, a network of interconnected social platforms (like Mastodon, Pixelfed, Friendica, and others). Unlike centralized social media, your account lives on a platform of your choice, and you can interact with people across different platforms.
By entering your profile, we can send you to your account where you can complete this action.
All our content is crafted by humans, not by AI

## Original Extract

Teaching judgement and providing guidance on how to think about complex systems are areas where we think we still have the edge over LLMs.

Textbooks in Tokenland - Systems Approach
Skip to content
About Us
It has been a few years since a colleague first suggested to me that writing textbooks was no longer worthwhile when everyone could get their information from large language models (LLMs). As I always try to take a balanced view on LLMs—neither subscribing to the hype nor dismissing them out of hand—I feel the need to engage with this viewpoint rather than just writing books as we have for the last 30 years. As LLMs have improved , it’s clear that a query about a networking topic, which might have once led a student to the online version of one of our open source books, will increasingly (for better or worse) be answered by an LLM. Recent announcements by Google exemplify the latest efforts to minimize direct reader engagement with any source material outside an LLM.
At this year’s SIGCOMM conference there is a workshop on networking education , which is obviously of interest to us at Systems Approach given our focus on textbooks and other educational materials. We contributed to an earlier instance of this workshop, discussing our foray into open source textbook publishing, in 2020. The workshop this year has the somewhat provocative title “Networking Education for the AI Generation”. That has led to my thinking again about what value we can offer as authors in this brave new world.
A guiding principle of our work, going all the way back to our first edition of Computer Networks: A Systems Approach (1996), has been to provide the reader with a sense of perspective. One of our favorite reviewer quotes appeared on the jacket of our first edition, from Chris Edmondson-Yurkanan:
This book is incredibly rich in perspective! Each network protocol is first motivated by a unique description of the problem that needs to be solved, followed by a very clean abstraction of the important issues, and finished with a discussion of performance and implementation. I like this book as much as I like the Hennessy/Patterson architecture texts.
We don’t just love the comparison to legendary computer architecture pioneers and authors Hennessy and Patterson . This sense of perspective is what we were striving for in 1996, and we think it’s still a unique value proposition compared to what one gets from an LLM. Perspective means helping the reader see the bigger picture, and situating technologies relative to that big-picture view.
In those early days, one of our principles was: don’t be an encyclopedia. By that we meant: don’t assume that every networking technology or protocol needs to get its own paragraph or subsection. Help the reader grasp the important aspects of networking. Choosing what to omit is a part of that goal just as much as choosing what to include, because that tells the reader what’s central rather than peripheral.
Deciding what to leave out has always been a bit of a challenge with the revisions to our book: it’s painful to drop a section that you sweated over in the last edition. With each edition we’ve tried to be disciplined in dropping technologies that haven’t stood the test of time or that don’t serve an important purpose to illustrate some foundational principle. Our new edition is such a comprehensive refactoring relative to prior editions—essentially a clean slate approach—that it’s been much easier to drop material that doesn’t serve a solid educational purpose.
If “don’t be an encyclopedia” guided us in previous editions, “don’t replicate an LLM” is a reasonable goal for this one. Just as an encyclopedia has something on every topic, an LLM will give you an answer to any question (making something up if necessary). But how does the student of today know which questions to ask? That is where we hope our sense of perspective comes into play.
One of the challenges to providing a sense of perspective was described in Larry’s “fitting it all in your head” post. With modern networks being so complex, how does a student get a mental picture of networking in their head? After a couple of iterations on our book outline with input from some friendly professors, we’ve settled on a 3-part structure for the book, with Part I aiming to solve this problem. It starts by defining the problem space that today’s networks need to address and then gives a top-to-bottom view of networking—necessarily leaving out a lot of details. Our thinking is that by covering key requirements such as scalability, cost effectiveness, resource sharing, and performance, and some core implementation artifacts like application protocols (exemplified by HTTP), packet switching (exemplified by Ethernet), we can get across a big picture of networking in Part I. In other words we are using a two-pass approach.
The rest of the book—the second pass—fills in the details. Part II focuses on what’s inside the network: routers, routing protocols, shared resources that need to be managed, etc. Part III covers what happens at the edge to make the network useful: reliable delivery, message transactions, secure channels, overlays, and so on. I’m sure lots of these details could be delivered by an LLM, but it is the book-length structure of concepts that gives the reader a big-picture view within which the details make sense.
Closely related to the matter of perspective is the question of how a student can develop good judgement in matters of system design. We often use the end-to-end arguments as a canonical example of a system design principle—in this case, how to make judgements about function placement within a networked system. Another example cropped up last week in the flurry of articles and obituaries that were published after the death of Peter G. Neumann. Security expert Steve Bellovin wrote about PGN ’s extraordinary abilities as a systems thinker, using the example of buffer overflows. What causes buffer overflows?
Take your choice, then: the person, the language, the compiler, the OS, or the hardware? The real answer is that it’s a system problem: all of these pieces interact.
This is what Peter really understood—and taught others.
Teaching judgement and providing guidance on how to think about complex systems—these are areas where we like to think we still have the edge over LLMs. Not many people have the luck to be educated by someone like Peter G. Neumann (who in turn was influenced by discussions with Einstein!) but the nuances of systems thinking are, in our view, teachable. That’s what we aim to teach in our books, rather than a collection of protocol machinery.
As I was working on this piece, I came across a new article from Emily Bender that revisits her famous “ Stochastic Parrots ” paper of 2021. This quote (actually from the original paper) jumped out, capturing what we can do in our books that an LLM can’t:
Text generated by an LM is not grounded in communicative intent, any model of the world, or any model of the reader’s state of mind. It can’t have been, because the training data never included sharing thoughts with a listener, nor does the machine have the ability to do that.
(Go read the article, which backs up that stark claim.) This is, I think, a version of what Brooks called the “ symbol grounding problem “—LLMs lack a model of the world, and what we are trying to do is enable our readers to build a model of the world of networking.
There remains a question of how people will find our books if the default way to answer any question is to ask an LLM. We’re cautiously optimistic that those seeking to teach networking will continue to refer students to our book. Whether students decide that the book is more useful to them than an LLM is, I suppose, a question that will be answered in due course. If recent pushback on commencement speakers arguing for the inevitability of A.I. tells us anything, we might have some grounds for optimism.
While we hesitate to compare our work to the creative endeavors of Zadie Smith, we enjoyed her spirited defence of the value of human-powered creative work in a recent speech .
One reason we keep producing a newsletter is that email still sort-of works as a way to get our content into the hands of readers. We recently passed 3,000 subscribers, so thanks for supporting our work. We have an archive of posts going back to 2020, and our curated collection of essays that aims to pass along the ideas behind systems thinking is available here .
Share on Mastodon (Opens in new window)
Mastodon
Loading…
Discover more from Systems Approach
Subscribe to get the latest posts sent to your email.
Responses to “Textbooks in Tokenland”
Phil
June 1, 2026
This is a remarkable point of view, deftfully straddling the line between the hype and promise of LLMs. I hadn’t considered the economic advantages of killing the search engine to increase dual time on the advertising sites. The increasing inaccessibility of original content will be a tremendous loss.
I fully agree with your perspective; writing with intent and point of view provides irreplaceably rich information. Once again, you are living up to your name by zooming out and looking at LLMs as a system rather than a product. Your advice on generating content and perspective in the era of LLMs is sharp, well referenced, and actionable. This is why I subscribe.
rprustagi
June 1, 2026
I really liked ‘“don’t replicate an LLM” is a reasonable goal’.
Incentive for a student to come to a class is to participate in live discussion and get all the perspective, experience and anecdotal summary in the given context.
That is my goal to achieve in my classes
Aderemi OJ
June 3, 2026
@bsd80d9a8044275 Hello Sir Bruce & Systems Approach Team. Thanks for the networking resource.
Language models presume intuition in a specific domain(understanding without conscious reasoning or study).
But a person cannot elicit intuition in a field they don't have experience in.
Didactic resource help build intuition required to put language models to meaningful use.
Datasets are never a replacement for anecdotes.
It was Hawthorne who said "easy reading makes for a difficult writing".
Reply on the Fediverse
Remote Reply
Original Comment URL
Paste the comment URL into the search field of your favorite open social app or platform.
Comment URL
Your Profile
Or, if you know your own profile, we can start things that way!
Why do I need to enter my profile?
This site is part of the ⁂ open social web, a network of interconnected social platforms (like Mastodon, Pixelfed, Friendica, and others). Unlike centralized social media, your account lives on a platform of your choice, and you can interact with people across different platforms.
By entering your profile, we can send you to your account where you can complete this action.
All our content is crafted by humans, not by AI
