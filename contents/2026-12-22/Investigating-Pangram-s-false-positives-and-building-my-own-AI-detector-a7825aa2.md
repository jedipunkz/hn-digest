---
source: "https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/"
hn_url: "https://news.ycombinator.com/item?id=51015681"
title: "Investigating Pangram's false positives and building my own AI detector"
article_title: "I spent three months investigating Pangram's false positives, built my own AI detector, and found more than I bargained for"
image: "https://static0.xdaimages.com/wordpress/wp-content/uploads/wm/2026/12/pangram-feature-image.jpg?w=1600&h=900&fit=crop"
author: "SupremumLimit"
captured_at: "2026-12-22T23:41:06Z"
capture_tool: "hn-digest"
hn_id: 51015681
score: 2
comments: 0
posted_at: "2026-12-22T23:27:42Z"
tags:
  - hacker-news
---

# Investigating Pangram's false positives and building my own AI detector

- HN: [51015681](https://news.ycombinator.com/item?id=51015681)
- Source: [www.xda-developers.com](https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/)
- Score: 2
- Comments: 0
- Posted: 2026-12-22T23:27:42Z

## Translation

Title: Investigating Pangram's false positives and building my own AI detector
Article title: I spent three months investigating Pangram's false positives, built my own AI detector, and found more than I bargained for
Description: Pangram has a lot of failure modes, and none of them are to do with authorship.

Article text:
I spent three months investigating Pangram's false positives, built my own AI detector, and found more than I bargained for
Menu
Add on Google
Sign in
Sign in now
Close
News
OS and Devices
Submenu
Windows
Entertainment
Submenu
Android Auto
Like
Follow
Followed
2
2
More Action
Claude
ESP32
AI Tools
Entertainment
Forums
XDB Builder
Add on Google
Sign in
Sign in now
Claude
ESP32
AI Tools
Entertainment
Forums
XDB Builder
Close
I spent three months investigating Pangram's false positives, built my own AI detector, and found more than I bargained for
By
Adam Conway
Published Dec 21, 2026, 10:30 AM EST
I’m Adam Conway, an Irish technology fanatic with a BSc in Computer Science and I'm XDA’s Lead Technical Editor. My Bachelor’s thesis was conducted on the viability of benchmarking the non-functional elements of Android apps and smartphones such as performance, and I’ve been working in the tech industry in some way or another since 2017.
In my spare time, you’ll probably find me playing Counter-Strike or VALORANT, and you can reach out to me at adam@xda-developers.com , on Twitter as @AdamConwayIE , on Instagram as AdamConwayIE , or u/AdamConwayIE on Reddit.
Sign in to your XDA account
Jump links
Jump Links
How Pangram became the AI detector everyone trusts
It’s a relatively new company
What does 1 in 10,000 actually mean?
It should be a constantly moving target
Either Pangram’s numbers are wrong, or I’ve been incredibly unlucky
The numbers just don’t make sense
I recorded myself writing the introduction to an article
How a transcript filled with nonsense flags as AI-generated is beyond me
I went looking for when I started writing like ChatGPT
But I couldn’t work it out
What if I asked ChatGPT to write like it was 2002?
And what if it flagged as 100% human?
Pangram changed its mind when I corrected a typo
Just don't type incorrectly, I guess
The invisible characters that changed my results
And you may not even have control over them
What exactly is Pangram highlighting?
It can constantly change its mind
I didn’t even have to edit a document
Where you export your PDF from matters
Can Pangram detect AI without any writing?
I recreated it myself
How do you teach a machine to recognize human writing?
It’s not as easy as it sounds
I decided to train my own AI detector
Repeat2 lets the model see the text twice
What training data can teach a model
Where did the mistakes go?
Hard negative mining introduces its own problems
My AI detectors accidentally learned about time
A pretty major shortcut
Reference populations are incredibly important
Does this survive translation, masking, and destroying sentences?
Could it simply be reading dates?
DRAM demonstrates significant temporal sensitivity
I changed what counts as human writing
Would the same people keep having to explain themselves?
Could I do the same in reverse?
Did I change, or did I teach the detector what to distrust?
There’s a fundamental difference
My own detector had a punctuation problem
Testing two human articles on my own detector
Four separate training runs
Had I actually built an AI detector?
Going back, and forward, and back again in time
Scanning almost three decades
What if I picked a different article?
It took a small number of articles to change my detector’s mind
Using my replica to predict Pangram’s results, and how to change its mind
What if I could actually look inside the detector?
What did Anagram actually learn?
I never tried to teach my AI detectors about time
What happens when Pangram is wrong?
And sometimes, how can you even know?
Students are noticing similar problems too
What constitutes additional evidence?
The business of certainty
It’s hard to sell a “we don’t know”
What chance does anyone have?
There’s no confirmatory test
Pangram advertises a false-positive rate of just 1 in 10,000. I randomly selected 19 articles of my own writing in 2025, and six contained passages it identified as AI-generated. In our testing, we discovered that changing a single year, replacing apostrophes, or copying and pasting text using Pangram's own copy button could dramatically change the results.
Over three months, I built my own AI detectors using parts of Pangram's published methodology. I discovered that both inadvertently learned to use chronological information in their assessment of authorship. I was able to use these to predict some of Pangram's behaviour, and they made it possible for me to demonstrate how an 806-word article copied directly from ChatGPT could be identified as 100% human-written with high-confidence. Pangram understandably prefers false negatives over false positives, but the manner in which we identified these false negatives has concerning implications for its false positive rate, too.
Our findings raise serious questions about AI detectors and their usage in high-stakes environments.
Earlier this year, I wrote an article about a gaming handheld, specifically the Konkr Pocket Advance . I discovered that, according to Pangram, one passage of the article was 74.66% AI-generated. In that passage, I had mentioned the year 2026. I discovered that changing only the year from 2026 to 2019 reduced what Pangram called AI-generated, dropping it to just 13.61%. After three months of investigation, that final article put me on the right track to discovering a mechanism that shows why AI detection struggles, and why its deployment in any high-stakes environment should be questioned.
This, amongst other examples, is one of the issues I raised with Pangram. The company told me that this was an example of "token flipping," demonstrating that they could replace "smartphone" with "cellphone" in order to also change its assessment. I completely agree with that, as changing a token can absolutely change a classifier's prediction. What I was particularly interested in, though, was whether there was a way to predict which changes a user could make to cause a flip, and whether you could predict what direction that flip would go. If you could, it would suggest that something more specific was happening underneath.
As it turns out, in some cases, you could.
Towards the end of my investigation, I approached the problem from the other direction. I asked ChatGPT to write two newspaper articles about Napster, using almost identical prompts, aside from a single number changed between them. According to Pangram, one was entirely human-written, marked as high-confidence, and I could replicate it in other topics. I've included conversation links with ChatGPT as well, so that you don't just have to take my word for it.
Three months ago, I found that one article of mine had been flagged as being 73.11% AI-generated by Pangram 4.0. I had an extensive revision history going back days including rewrites, factual clarifications, and more. I didn’t think too much of it until I discovered how much faith people had been putting in the tool. Interestingly, when I rescanned with Pangram 4.1, it now came in at 55.80%. The exact same article .
I first tested Pangram shortly after Pangram 3.3.2 was released. On a technical level, I found it fascinating, and the company was fighting “the good fight” against so-called AI slop. I wanted it to be right. But three months ago, scanning my own article and seeing the result frustrated me. I started to push it further, and cracks started to show. Verifiable false positives caused by different model versions. Single word changes affecting an entire document. An article that returns a different result one month to the next, despite both being on the same Pangram model version.
As time went on, I came to the realization that Pangram wasn’t as accurate as it appeared on the surface. I built my own AI detection model, using a base model I identified as a candidate for Pangram’s own, alongside a control model, too. With thousands of segments of data, alongside the company’s own technical reports, I worked back over the course of three months to reconstruct how Pangram works, how its detector breaks, and discovered, through my own implementation, that AI detection may be increasingly difficult to justify where it’s needed most.
I’m sure many people have cried “false positive” despite their text being AI-generated. In fact, I suspect, for the time being, Pangram is still a broadly accurate tool. But looking underneath the surface, past the impressive numbers Pangram itself shares on its website, are some considerably more reserved claims. I also found that some of the strongest claims from Pangram had disappeared from its site, and that an older article now carried a new date and new figures.
To get it out of the way as well: I do not use AI to write articles. Every article of mine has a revision history in our CMS, with the exception of this one, which has been written in Google Docs. My revision histories in our CMS often demonstrate days of work, showing new paragraphs, iteration, revisions, and more.
About this article : Pangram offers a research grant for testing its services, which we did not apply for. The company also previously offered a financial bounty for qualifying false positives, which I did not pursue at any point during this investigation. This is an entirely independent investigation of Pangram's services.
We reached out to Pangram with a number of questions on December 7th, 2026. We sent Pangram a follow-up request 24 hours before our original publication deadline, sharing key details about this investigation, select scan IDs, and additional questions. We received a response asking for a direct link to those scan IDs. After we provided those links, the company asked for additional time to respond. We granted them this request. After answering a small number of our questions, the company offered additional clarification if we needed.
When we sent follow-up questions, Pangram declined to comment further.
How Pangram became the AI detector everyone trusts
CheckForAi, founded by Max Spero and Bradley Emi, later rebranded to Pangram Labs in April 2024. Pangram began with Max Spero and Bradley Emi in 2023, originally built to verify marketplace reviews . They were Stanford roommates , with Spero becoming the company’s CEO and Emi becoming its CTO. After rebranding to Pangram in 2024, it raised $4 million in June 2025 , followed by an additional $9 million in July 2026 led by Menlo . On the 3rd of December, 2026, it raised $50 million in a round led by a16z .
Pangram’s monthly user count skyrocketed from just 2,700 monthly active users in June 2025 to 120,000 in June 2026 , according to Pangram via DealBook. Olivia Moore of a16z, who joined the board, said that "AI detection is a market that only exists if the product is near-perfect." Spero, at the time, said that “ We set out to build the most accurate AI detection technology, one that can be trusted in education and business sectors, and Pangram has proven this out time and time again.”
The company’s software is aimed at practically every industry where AI-generated text could pose a problem. Not only has the tool been used in classrooms for screening submitted papers from students, it’s also been used on the recruiter platform Ashby , it’s integrated into Substack , and it has even seen usage in courtrooms .
Pangram proclaims itself to be an “ AI detector that actually works ,” raising millions of dollars in funding thanks to its 1 in 10,000 false positive rate and a promise to educators of “No More False Accusations.” Of course, several have cast doubt on the claim that Pangram is as accurate as it claims to be. From what I’ve seen, those who claim to have been dealt a false positive are typically met with vitriol and told they must be lying. After all, the oracle has spoken, and the oracle has said that you must have written using AI. There is no other answer.
Yet something didn’t add up in my own experience. I wanted to know what, exactly, I was supposed to be 1 of 10,000 of.
What does 1 in 10,000 actually mean?
It should be a constantly movi

[truncated]

## Original Extract

Pangram has a lot of failure modes, and none of them are to do with authorship.

I spent three months investigating Pangram's false positives, built my own AI detector, and found more than I bargained for
Menu
Add on Google
Sign in
Sign in now
Close
News
OS and Devices
Submenu
Windows
Entertainment
Submenu
Android Auto
Like
Follow
Followed
2
2
More Action
Claude
ESP32
AI Tools
Entertainment
Forums
XDB Builder
Add on Google
Sign in
Sign in now
Claude
ESP32
AI Tools
Entertainment
Forums
XDB Builder
Close
I spent three months investigating Pangram's false positives, built my own AI detector, and found more than I bargained for
By
Adam Conway
Published Dec 21, 2026, 10:30 AM EST
I’m Adam Conway, an Irish technology fanatic with a BSc in Computer Science and I'm XDA’s Lead Technical Editor. My Bachelor’s thesis was conducted on the viability of benchmarking the non-functional elements of Android apps and smartphones such as performance, and I’ve been working in the tech industry in some way or another since 2017.
In my spare time, you’ll probably find me playing Counter-Strike or VALORANT, and you can reach out to me at adam@xda-developers.com , on Twitter as @AdamConwayIE , on Instagram as AdamConwayIE , or u/AdamConwayIE on Reddit.
Sign in to your XDA account
Jump links
Jump Links
How Pangram became the AI detector everyone trusts
It’s a relatively new company
What does 1 in 10,000 actually mean?
It should be a constantly moving target
Either Pangram’s numbers are wrong, or I’ve been incredibly unlucky
The numbers just don’t make sense
I recorded myself writing the introduction to an article
How a transcript filled with nonsense flags as AI-generated is beyond me
I went looking for when I started writing like ChatGPT
But I couldn’t work it out
What if I asked ChatGPT to write like it was 2002?
And what if it flagged as 100% human?
Pangram changed its mind when I corrected a typo
Just don't type incorrectly, I guess
The invisible characters that changed my results
And you may not even have control over them
What exactly is Pangram highlighting?
It can constantly change its mind
I didn’t even have to edit a document
Where you export your PDF from matters
Can Pangram detect AI without any writing?
I recreated it myself
How do you teach a machine to recognize human writing?
It’s not as easy as it sounds
I decided to train my own AI detector
Repeat2 lets the model see the text twice
What training data can teach a model
Where did the mistakes go?
Hard negative mining introduces its own problems
My AI detectors accidentally learned about time
A pretty major shortcut
Reference populations are incredibly important
Does this survive translation, masking, and destroying sentences?
Could it simply be reading dates?
DRAM demonstrates significant temporal sensitivity
I changed what counts as human writing
Would the same people keep having to explain themselves?
Could I do the same in reverse?
Did I change, or did I teach the detector what to distrust?
There’s a fundamental difference
My own detector had a punctuation problem
Testing two human articles on my own detector
Four separate training runs
Had I actually built an AI detector?
Going back, and forward, and back again in time
Scanning almost three decades
What if I picked a different article?
It took a small number of articles to change my detector’s mind
Using my replica to predict Pangram’s results, and how to change its mind
What if I could actually look inside the detector?
What did Anagram actually learn?
I never tried to teach my AI detectors about time
What happens when Pangram is wrong?
And sometimes, how can you even know?
Students are noticing similar problems too
What constitutes additional evidence?
The business of certainty
It’s hard to sell a “we don’t know”
What chance does anyone have?
There’s no confirmatory test
Pangram advertises a false-positive rate of just 1 in 10,000. I randomly selected 19 articles of my own writing in 2025, and six contained passages it identified as AI-generated. In our testing, we discovered that changing a single year, replacing apostrophes, or copying and pasting text using Pangram's own copy button could dramatically change the results.
Over three months, I built my own AI detectors using parts of Pangram's published methodology. I discovered that both inadvertently learned to use chronological information in their assessment of authorship. I was able to use these to predict some of Pangram's behaviour, and they made it possible for me to demonstrate how an 806-word article copied directly from ChatGPT could be identified as 100% human-written with high-confidence. Pangram understandably prefers false negatives over false positives, but the manner in which we identified these false negatives has concerning implications for its false positive rate, too.
Our findings raise serious questions about AI detectors and their usage in high-stakes environments.
Earlier this year, I wrote an article about a gaming handheld, specifically the Konkr Pocket Advance . I discovered that, according to Pangram, one passage of the article was 74.66% AI-generated. In that passage, I had mentioned the year 2026. I discovered that changing only the year from 2026 to 2019 reduced what Pangram called AI-generated, dropping it to just 13.61%. After three months of investigation, that final article put me on the right track to discovering a mechanism that shows why AI detection struggles, and why its deployment in any high-stakes environment should be questioned.
This, amongst other examples, is one of the issues I raised with Pangram. The company told me that this was an example of "token flipping," demonstrating that they could replace "smartphone" with "cellphone" in order to also change its assessment. I completely agree with that, as changing a token can absolutely change a classifier's prediction. What I was particularly interested in, though, was whether there was a way to predict which changes a user could make to cause a flip, and whether you could predict what direction that flip would go. If you could, it would suggest that something more specific was happening underneath.
As it turns out, in some cases, you could.
Towards the end of my investigation, I approached the problem from the other direction. I asked ChatGPT to write two newspaper articles about Napster, using almost identical prompts, aside from a single number changed between them. According to Pangram, one was entirely human-written, marked as high-confidence, and I could replicate it in other topics. I've included conversation links with ChatGPT as well, so that you don't just have to take my word for it.
Three months ago, I found that one article of mine had been flagged as being 73.11% AI-generated by Pangram 4.0. I had an extensive revision history going back days including rewrites, factual clarifications, and more. I didn’t think too much of it until I discovered how much faith people had been putting in the tool. Interestingly, when I rescanned with Pangram 4.1, it now came in at 55.80%. The exact same article .
I first tested Pangram shortly after Pangram 3.3.2 was released. On a technical level, I found it fascinating, and the company was fighting “the good fight” against so-called AI slop. I wanted it to be right. But three months ago, scanning my own article and seeing the result frustrated me. I started to push it further, and cracks started to show. Verifiable false positives caused by different model versions. Single word changes affecting an entire document. An article that returns a different result one month to the next, despite both being on the same Pangram model version.
As time went on, I came to the realization that Pangram wasn’t as accurate as it appeared on the surface. I built my own AI detection model, using a base model I identified as a candidate for Pangram’s own, alongside a control model, too. With thousands of segments of data, alongside the company’s own technical reports, I worked back over the course of three months to reconstruct how Pangram works, how its detector breaks, and discovered, through my own implementation, that AI detection may be increasingly difficult to justify where it’s needed most.
I’m sure many people have cried “false positive” despite their text being AI-generated. In fact, I suspect, for the time being, Pangram is still a broadly accurate tool. But looking underneath the surface, past the impressive numbers Pangram itself shares on its website, are some considerably more reserved claims. I also found that some of the strongest claims from Pangram had disappeared from its site, and that an older article now carried a new date and new figures.
To get it out of the way as well: I do not use AI to write articles. Every article of mine has a revision history in our CMS, with the exception of this one, which has been written in Google Docs. My revision histories in our CMS often demonstrate days of work, showing new paragraphs, iteration, revisions, and more.
About this article : Pangram offers a research grant for testing its services, which we did not apply for. The company also previously offered a financial bounty for qualifying false positives, which I did not pursue at any point during this investigation. This is an entirely independent investigation of Pangram's services.
We reached out to Pangram with a number of questions on December 7th, 2026. We sent Pangram a follow-up request 24 hours before our original publication deadline, sharing key details about this investigation, select scan IDs, and additional questions. We received a response asking for a direct link to those scan IDs. After we provided those links, the company asked for additional time to respond. We granted them this request. After answering a small number of our questions, the company offered additional clarification if we needed.
When we sent follow-up questions, Pangram declined to comment further.
How Pangram became the AI detector everyone trusts
CheckForAi, founded by Max Spero and Bradley Emi, later rebranded to Pangram Labs in April 2024. Pangram began with Max Spero and Bradley Emi in 2023, originally built to verify marketplace reviews . They were Stanford roommates , with Spero becoming the company’s CEO and Emi becoming its CTO. After rebranding to Pangram in 2024, it raised $4 million in June 2025 , followed by an additional $9 million in July 2026 led by Menlo . On the 3rd of December, 2026, it raised $50 million in a round led by a16z .
Pangram’s monthly user count skyrocketed from just 2,700 monthly active users in June 2025 to 120,000 in June 2026 , according to Pangram via DealBook. Olivia Moore of a16z, who joined the board, said that "AI detection is a market that only exists if the product is near-perfect." Spero, at the time, said that “ We set out to build the most accurate AI detection technology, one that can be trusted in education and business sectors, and Pangram has proven this out time and time again.”
The company’s software is aimed at practically every industry where AI-generated text could pose a problem. Not only has the tool been used in classrooms for screening submitted papers from students, it’s also been used on the recruiter platform Ashby , it’s integrated into Substack , and it has even seen usage in courtrooms .
Pangram proclaims itself to be an “ AI detector that actually works ,” raising millions of dollars in funding thanks to its 1 in 10,000 false positive rate and a promise to educators of “No More False Accusations.” Of course, several have cast doubt on the claim that Pangram is as accurate as it claims to be. From what I’ve seen, those who claim to have been dealt a false positive are typically met with vitriol and told they must be lying. After all, the oracle has spoken, and the oracle has said that you must have written using AI. There is no other answer.
Yet something didn’t add up in my own experience. I wanted to know what, exactly, I was supposed to be 1 of 10,000 of.
What does 1 in 10,000 actually mean?
It should be a constantly movi

[truncated]
