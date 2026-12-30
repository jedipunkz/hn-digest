---
source: "https://strideinnovate.com/guides/ai-search-robots-txt-checklist"
hn_url: "https://news.ycombinator.com/item?id=51112187"
title: "We tested 1,140 AI search checklists. Every one missed a change"
article_title: "We tested 1,140 AI search checklists. Every one missed a change. | StrideInnovate"
image: "https://strideinnovate.com/brand/strideinnovate-og.png"
author: "developersavers"
captured_at: "2026-12-30T00:08:49Z"
capture_tool: "hn-digest"
hn_id: 51112187
score: 1
comments: 0
posted_at: "2026-12-29T23:56:52Z"
tags:
  - hacker-news
---

# We tested 1,140 AI search checklists. Every one missed a change

- HN: [51112187](https://news.ycombinator.com/item?id=51112187)
- Source: [strideinnovate.com](https://strideinnovate.com/guides/ai-search-robots-txt-checklist)
- Score: 1
- Comments: 0
- Posted: 2026-12-29T23:56:52Z

## Translation

Title: We tested 1,140 AI search checklists. Every one missed a change
Article title: We tested 1,140 AI search checklists. Every one missed a change. | StrideInnovate
Description: We replayed a robots.txt edit on 527 archived files. See what 1,140 three-URL checklists missed and how to test your own rules for ChatGPT search.

Article text:
We tested 1,140 AI search checklists. Every one missed a change. | StrideInnovate
StrideInnovate / Founder notes December 29, 2026 We tested 1,140 AI search checklists. Every one missed a change.
The number I keep coming back to is 57. In 57 of our offline tests, we asked ChatGPT's search crawler to skip an archive and, in the process, gave it the go-ahead to visit a different URL. The total stayed the same. If I'd checked just the count, I'd have signed off on the wrong result.
Share The page I wouldn't have thought to check
Imagine you run a shoe shop. You want people to find this year's running shoes in ChatGPT search. You'd rather the crawler skipped all the search results your store generates when someone filters by size or color.
Now you want it to skip last year's catalog, too. You add two lines to your site's robots.txt file, the instructions you leave for crawlers. You check the homepage. Still allowed. You check the archive. Now excluded.
I'd have checked those two pages first. Here's the one I'd have missed: the results for someone searching your shop for shoes.
User-agent: *
Disallow: /search Now add a rule for OpenAI's search crawler .
User-agent: OAI-SearchBot
Disallow: /archive/ Two URLs allowed before. Two allowed after. Test URL Before After / Allowed Allowed /archive/2024/ Allowed Excluded /search?q=shoes Excluded Allowed Why the old instruction stopped working
The asterisk in the first group means “use these rules if there's no group for you.” As soon as we gave OAI-SearchBot its own group, it stopped using the general one. Our new rule said nothing about search results, so they became fair game for that crawler.
That left me with a practical question. If you've got time to check three more URLs before you ship a change, which three should you pick?
What happened when we tried it 527 times
We took a public archive of robots.txt files from 1,000 popular domains. Only 527 had readable files. We made the same edit to a copy of each one and tested 22 example URLs before and after. We didn't change anyone's site or ask a crawler to visit it.
In 76 files, the archive was already off limits. In the other 451, the edit did what we asked. The archive went from allowed to excluded, and the homepage stayed allowed. But in 146 of those 451 files, at least one other test URL went from excluded to allowed.
In 57 cases, one URL took the place of another. In 89, adding a restriction actually left more of our test URLs open to the crawler.
Only the archive test changed 305
One URL dropped out, another took its place 57
More test URLs were allowed overall 89
We also tried replacing the new restriction with Allow: / for the same crawler. In all 146 files with a side effect, the other 20 URLs got identical answers under both edits.
I'd have picked pricing, contact and signup
Those are three pages I care about at StrideInnovate. Together they caught just 10 of the 146 side effects. Three versions of an internal search URL caught 120.
We tried every way to pick three URLs out of the 20 left after the homepage and archive checks. That's 1,140 combinations. We gave a checklist credit if it caught even one unexpected change in a file. The median score was 41. The best trio, two search URLs and a checkout page, still missed 20.
Pricing, contact and signup 10
Median across all 1,140 checklists 41
Three internal search variants 120
We compared /pricing , /contact/ and /signup/ with /search/ , /search?q=shoes and /?s=shoes . The highest score came from swapping the last search for /checkout/ .
We picked these examples after seeing the scores. The URLs were test inputs, not pages we verified on each site.
The trouble with our own checklist
We'd put four versions of internal search in our test. Take those out and the number of files with a visible side effect drops from 146 to 67. A shop with a search box and a consultant with a five-page website have little reason to use the same list.
So we went back to the files. This time we looked for simple paths the sites themselves had named in exclusion rules, such as a shop or help directory. In 126 of the 451 files, at least one of those paths went from excluded to allowed. And 24 of those files had passed all 20 of our extra checks.
That's what changed my mind about handing out a list of three URLs. The best place to look for a test case is the rule you wrote last time.
Before you change your own file
Start with a page you want customers to find. Add the page you're trying to exclude. Then pick a real URL your old rules already exclude and that you still want excluded. Do this for each kind of rule that matters to you, including filtered results if your site has them.
Compare the old and proposed files in a robots.txt tester for the same crawler. Put the answers side by side. If an unrelated answer changes, pause before publishing.
We tried a second approach on the 430 files where the search crawler used the general rules. We explicitly included it in those rules as well as giving it the new archive restriction. That kept every other test decision unchanged in all 430 files. The standalone edit had changed other decisions in 187 of them. If you already have custom rules for a crawler, test those separately.
An allowed product page is an invitation. It doesn't tell me whether a crawler came, whether ChatGPT cited the page, or whether a customer bought a pair of shoes. For those questions I'd look at server logs, referrals and completed orders separately.
The question I'd ask before approving the next automated change is a small one: what did we check that was supposed to stay the same?
A four-URL example on r/TechSEO showed the effect. The robots.txt standard explains the rule. We tested how often different checklists would catch it.
We used Skald Analytics' October 23, 2026 archive of the Tranco top 1,000 ( CC BY 4.0 data ). The checklist scores come from our offline tests, not observed visits or an estimate for the whole web.
Before we tried the three-URL checklists, we asked how often the homepage stayed allowed while another test URL became allowed. We found 156 of 527 files. In ten the archive was already excluded, leaving the 146 we studied here.
We ran the tests with Protego and checked them with gpyrobotstxt. The second parser couldn't read two files. Both agreed on the main outcome for the other 525, but disagreed about one search URL in one file. That changed 120 checklist scores by one.
Even our comparison test had a surprise. Adding a rule for GPTBot, the training crawler, changed search instructions in nine files. Each ended in a general group without a rule. A blank line alone didn't separate the new instruction.
Download the methods, data and Python analysis (ZIP)
Download all 1,140 checklists and their scores (CSV)
Once someone finds your page, can they take the next step?
Pick a page you want customers to find. Growth Preview checks that public page for a contact or signup link. It's a separate check for the next step a visitor can take, not a robots.txt simulator.
No signup or Google account needed. To check more pages, verify your work email and choose a plan. Eligible businesses can try it for 14 days without a card. Plans start at $ 29 /month.
Why your website gets Google impressions but no customers
Why your business isn't appearing on Google Maps
583 prospect checks, zero qualified leads. What did we miss?
© 2026 SaverStride LLC. StrideInnovate is a product of SaverStride LLC. All rights reserved.
Allow analytics to help us see which pages people use?

## Original Extract

We replayed a robots.txt edit on 527 archived files. See what 1,140 three-URL checklists missed and how to test your own rules for ChatGPT search.

We tested 1,140 AI search checklists. Every one missed a change. | StrideInnovate
StrideInnovate / Founder notes December 29, 2026 We tested 1,140 AI search checklists. Every one missed a change.
The number I keep coming back to is 57. In 57 of our offline tests, we asked ChatGPT's search crawler to skip an archive and, in the process, gave it the go-ahead to visit a different URL. The total stayed the same. If I'd checked just the count, I'd have signed off on the wrong result.
Share The page I wouldn't have thought to check
Imagine you run a shoe shop. You want people to find this year's running shoes in ChatGPT search. You'd rather the crawler skipped all the search results your store generates when someone filters by size or color.
Now you want it to skip last year's catalog, too. You add two lines to your site's robots.txt file, the instructions you leave for crawlers. You check the homepage. Still allowed. You check the archive. Now excluded.
I'd have checked those two pages first. Here's the one I'd have missed: the results for someone searching your shop for shoes.
User-agent: *
Disallow: /search Now add a rule for OpenAI's search crawler .
User-agent: OAI-SearchBot
Disallow: /archive/ Two URLs allowed before. Two allowed after. Test URL Before After / Allowed Allowed /archive/2024/ Allowed Excluded /search?q=shoes Excluded Allowed Why the old instruction stopped working
The asterisk in the first group means “use these rules if there's no group for you.” As soon as we gave OAI-SearchBot its own group, it stopped using the general one. Our new rule said nothing about search results, so they became fair game for that crawler.
That left me with a practical question. If you've got time to check three more URLs before you ship a change, which three should you pick?
What happened when we tried it 527 times
We took a public archive of robots.txt files from 1,000 popular domains. Only 527 had readable files. We made the same edit to a copy of each one and tested 22 example URLs before and after. We didn't change anyone's site or ask a crawler to visit it.
In 76 files, the archive was already off limits. In the other 451, the edit did what we asked. The archive went from allowed to excluded, and the homepage stayed allowed. But in 146 of those 451 files, at least one other test URL went from excluded to allowed.
In 57 cases, one URL took the place of another. In 89, adding a restriction actually left more of our test URLs open to the crawler.
Only the archive test changed 305
One URL dropped out, another took its place 57
More test URLs were allowed overall 89
We also tried replacing the new restriction with Allow: / for the same crawler. In all 146 files with a side effect, the other 20 URLs got identical answers under both edits.
I'd have picked pricing, contact and signup
Those are three pages I care about at StrideInnovate. Together they caught just 10 of the 146 side effects. Three versions of an internal search URL caught 120.
We tried every way to pick three URLs out of the 20 left after the homepage and archive checks. That's 1,140 combinations. We gave a checklist credit if it caught even one unexpected change in a file. The median score was 41. The best trio, two search URLs and a checkout page, still missed 20.
Pricing, contact and signup 10
Median across all 1,140 checklists 41
Three internal search variants 120
We compared /pricing , /contact/ and /signup/ with /search/ , /search?q=shoes and /?s=shoes . The highest score came from swapping the last search for /checkout/ .
We picked these examples after seeing the scores. The URLs were test inputs, not pages we verified on each site.
The trouble with our own checklist
We'd put four versions of internal search in our test. Take those out and the number of files with a visible side effect drops from 146 to 67. A shop with a search box and a consultant with a five-page website have little reason to use the same list.
So we went back to the files. This time we looked for simple paths the sites themselves had named in exclusion rules, such as a shop or help directory. In 126 of the 451 files, at least one of those paths went from excluded to allowed. And 24 of those files had passed all 20 of our extra checks.
That's what changed my mind about handing out a list of three URLs. The best place to look for a test case is the rule you wrote last time.
Before you change your own file
Start with a page you want customers to find. Add the page you're trying to exclude. Then pick a real URL your old rules already exclude and that you still want excluded. Do this for each kind of rule that matters to you, including filtered results if your site has them.
Compare the old and proposed files in a robots.txt tester for the same crawler. Put the answers side by side. If an unrelated answer changes, pause before publishing.
We tried a second approach on the 430 files where the search crawler used the general rules. We explicitly included it in those rules as well as giving it the new archive restriction. That kept every other test decision unchanged in all 430 files. The standalone edit had changed other decisions in 187 of them. If you already have custom rules for a crawler, test those separately.
An allowed product page is an invitation. It doesn't tell me whether a crawler came, whether ChatGPT cited the page, or whether a customer bought a pair of shoes. For those questions I'd look at server logs, referrals and completed orders separately.
The question I'd ask before approving the next automated change is a small one: what did we check that was supposed to stay the same?
A four-URL example on r/TechSEO showed the effect. The robots.txt standard explains the rule. We tested how often different checklists would catch it.
We used Skald Analytics' October 23, 2026 archive of the Tranco top 1,000 ( CC BY 4.0 data ). The checklist scores come from our offline tests, not observed visits or an estimate for the whole web.
Before we tried the three-URL checklists, we asked how often the homepage stayed allowed while another test URL became allowed. We found 156 of 527 files. In ten the archive was already excluded, leaving the 146 we studied here.
We ran the tests with Protego and checked them with gpyrobotstxt. The second parser couldn't read two files. Both agreed on the main outcome for the other 525, but disagreed about one search URL in one file. That changed 120 checklist scores by one.
Even our comparison test had a surprise. Adding a rule for GPTBot, the training crawler, changed search instructions in nine files. Each ended in a general group without a rule. A blank line alone didn't separate the new instruction.
Download the methods, data and Python analysis (ZIP)
Download all 1,140 checklists and their scores (CSV)
Once someone finds your page, can they take the next step?
Pick a page you want customers to find. Growth Preview checks that public page for a contact or signup link. It's a separate check for the next step a visitor can take, not a robots.txt simulator.
No signup or Google account needed. To check more pages, verify your work email and choose a plan. Eligible businesses can try it for 14 days without a card. Plans start at $ 29 /month.
Why your website gets Google impressions but no customers
Why your business isn't appearing on Google Maps
583 prospect checks, zero qualified leads. What did we miss?
© 2026 SaverStride LLC. StrideInnovate is a product of SaverStride LLC. All rights reserved.
Allow analytics to help us see which pages people use?
