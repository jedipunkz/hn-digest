---
source: "https://www.i-kh.net/p/for-regression-testing-some-ai-models"
hn_url: "https://news.ycombinator.com/item?id=50989749"
title: "For regression testing, some AI models are better than others"
article_title: "For regression testing, some AI models are a lot better than others"
image: "https://substackcdn.com/image/fetch/$s_!h8ZG!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F660d78dc-dfc8-478a-ac61-5c0c147eca20_1208x613.png"
author: "bucket2015"
captured_at: "2026-12-21T12:39:11Z"
capture_tool: "hn-digest"
hn_id: 50989749
score: 2
comments: 0
posted_at: "2026-12-21T12:36:17Z"
tags:
  - hacker-news
---

# For regression testing, some AI models are better than others

- HN: [50989749](https://news.ycombinator.com/item?id=50989749)
- Source: [www.i-kh.net](https://www.i-kh.net/p/for-regression-testing-some-ai-models)
- Score: 2
- Comments: 0
- Posted: 2026-12-21T12:36:17Z

## Translation

Title: For regression testing, some AI models are better than others
Article title: For regression testing, some AI models are a lot better than others
Description: Can you use an LLM to do regression testing?

Article text:
For regression testing, some AI models are a lot better than others
Iouri Khramtsov
Subscribe Sign in For regression testing, some AI models are a lot better than others
Iouri Khramtsov Dec 21, 2026 Share Can you use an LLM to do regression testing? Like, to catch any unexpected issues for which you wouldn’t think to write an automated end-to-end test in advance?
I’ve decided to run a benchmark to see how well AI models can do this. Specifically, I wanted to check whether the models can:
Find any regressions between the “before” and “after” screenshots when given a list of planned changes (like changes from release notes or from a PR);
Distinguish unplanned changes from natural test noise: dates/times changing, usernames changing, the rotation angle of the “loading” icon, etc.;
Understand that a change meant for a ≤720px screen isn’t supposed to show up on a 1280px screen;
Do all of the above when the list of intended changes contains a lot of unrelated entries;
Plus a number of other scenarios that you’d naturally encounter in the wild.
To test this, I’ve made a benchmark with 100 pairs of before/after screenshots for a made-up test app, along with a list of planned changes for each pair. I then used these to test the leading AI models using several different prompting strategies.
This is how the models performed with the best prompt (the prompt details are later in the post):
Error bars show 95% confidence intervals I set a budget of $100 for this exercise, so I didn’t exhaustively test every model and every reasoning level; that said, the results were still informative.
No model was perfect, but some did noticeably better than others.
GPT-6.1 Terra (low) was the best value for the money with a score of 99/100 for the best prompt at a total price of ~$0.50 for 100 screenshot pairs. Higher reasoning levels didn’t meaningfully improve the performance. I didn’t test the “none” reasoning level; it might work just as well.
Haiku 5.5 (xhigh) did about as well as Sonnet 5.5 (high), getting 97/100 vs 96/100 at 1/7 of the cost.
To get the best results, ideally you should provide an exhaustive list of intentional changes plus what exactly would be considered “natural noise” in your app (e.g. auto-generated IDs, timestamps, specific animations, etc).
You can help the model by highlighting the exact regions of changed pixels.
Models from different families failed on different test cases, so there may be some merit to pooling their answers.
All GPT-6.1 Terra versions mistakenly thought that in one test case, the color of some displaced text changed when it actually didn’t. That makes me wonder whether the screenshots were resized during processing, and whether maybe including the before/after page content or styles could help.
The only failure for Opus 5.5 (medium) was on a screenshot where a column got narrower (correctly identified as intentional) and, as a result, names in it got cut off with a “…”: “First Lastname” → “First La…”. That was a natural and intended side effect, but it wasn’t explicitly documented as intentional; in retrospect, it was probably a good idea for Opus to raise it as a potential issue.
Gemini 4 Neon’s only failure was when it tripped on “unplanned shortening of the page’s vertical scrollbar thumb” after the page got longer due to a planned change.
The rest of the post goes into detail.
Like what you’re reading? Subscribe for more
Here’s the problem: previously, I’ve written that there’s no substitute for manual testing . However, it’s tedious and annoying, so I’d like to find a way to stop doing it.
The usual end-to-end tests don’t quite cut it here: Playwright/Cypress/etc. have been great at checking that everything you’ve been expecting turned out right, but only a manual check can tell you that nothing unexpected happened. It’s things like a page getting an extra 10px of padding at the bottom, or when you add new text to one workflow and it starts showing up elsewhere, or a tweak to a shared component resulting in clipping on a rarely used screen, or anything else that you didn’t think to test for in advance.
Sure, you can store screenshots or DOM snapshots and diff against them, but that tends to be quite noisy because the tools cannot tell the difference between planned changes and unplanned changes.
However, before getting excited, let’s try to figure out:
Can today’s models actually produce accurate results for real-life diff scenarios?
Which models are the best while still being cost-effective?
What’s the right prompting strategy?
Before running the benchmark, I spent some time playing around with various prompts and test cases, including generating a smaller 40-case “dev” benchmark to get a rough idea of what kind of prompts performed well and what kind of models I wanted to test.
I quickly got some immediate answers:
The prompt absolutely had to explain that some changes could be due to noise; otherwise, the models were just guessing.
Two-step prompts that first asked the model to list changes and then to judge the changes didn’t do better than one-step prompts, but they did cost more money.
The original test cases were too easy (few, simple changes) and I had to make them harder.
GPT-6.3 Astra, Fable 5.2, and Gemini-4 Carbon were too expensive and not worth the cost for this use. So I excluded them from the main benchmark run.
GPT-6.1 Terra, GPT-6 Luna, Haiku 5.5 and Sonnet 5.5 were the closest to providing the best value, and I wanted to try more reasoning levels for these.
The benchmark was based on six AI-generated pages in a fictitious test app.
A 1280x720 “before” screenshot with the page unmodified
A 1280x720 “after” screenshot with some changes
Text that listed between 0 and 20 intended changes, some of which were meant to be visible on the page and some weren’t.
Sometimes, the “after” screenshot changes contained noise: changes in autogenerated IDs, animation timing, timestamps, etc.
Altogether, there were 50 “pass” cases that had no unintended changes and 50 “fail” cases with at least one unwanted change. The before/after differences ranged from the obvious (e.g. either no changes at all or a blank “after” screen) to a mix of on- and off-screen changes plus some noise.
Some cases tested specific scenarios:
Some changes were phrased precisely (“Each field and list in the form has 24px of space below it instead of 16px”) or more colloquially (“Give the form inputs more breathing room”) to see if it affected the outcomes. It didn’t.
Some changes were meant to appear on-screen only in specific conditions: only for specific resolutions, or only if there was an error, or under some other condition that was met in some test cases but not in others. This did trip up a few models—see example immediately below.
Sometimes, as a result of changes, previously invisible elements appeared on-screen because the page got shorter or because the layout changed. Some of the models handled these scenarios better than others.
I’ll keep the exact cases to myself so that I can rerun them in the future on new models without fear that this benchmark has become a part of someone’s training set, but here’s an example of a typical test case.
This is the “before” screenshot:
And this is the “after” screenshot, which, among other changes, has some test noise—the change in the autogenerated name “ORG A {ID}” in the left nav:
And here’s the list of planned changes for this case:
Planned changes:
1. Backend: Reject GitHub webhooks whose signature doesn't match the app secret
2. Code repositories: While the repository lists are loading, each list shows three gray placeholder rows instead of 'Loading repositories...'
3. Code repositories: The icon on a failed prebuild's status line is amber instead of red
4. Code repositories: The 'Missing a repository?' line under the Other repositories list uses the small 12px font
5. Snapshot: The log opens with every step closed, including the step with the warning
6. Code repositories: On windows 720px wide or narrower, repository names in both lists leave out the owner prefix
7. Snapshot: Rows of open steps in the log have a light blue background (#e0f2fe) instead of light gray (#efeded)
8. Create Organization: Each trash-can remove button in the Owners and Members lists sits right after the person's name instead of at the list's right edge
9. Code repositories: The search field above the repository lists is wider: 24rem (384px) instead of 16rem (256px)
10. Snapshot: The Log section's Timestamps, Expand all and Download controls sit right after the 'Log' title instead of at the right edge
11. Code repositories: When preparing agent snapshots fails, the status line under the page heading sits in a box with a gray border, rounded corners and 12px padding
12. Backend: Raise the database connection pool from 50 to 100 connections
13. Code repositories: The sync status and Refresh button sit just right of the search field instead of at the toolbar's right edge
14. Backend: Store API tokens only as SHA-256 hashes In case you’re curious, this is a harder “fail” case: the status line under the page heading now sits in a box with a gray border, when this was supposed to happen only under the condition “When preparing agent snapshots fails”. Sonnet and Luna got it consistently wrong for all prompts and reasoning levels, while Haiku always got it right.
After trying a few variations on the “dev” set, I’ve settled on four prompts to try on the main benchmark set, each one testing a specific change.
You compare two screenshots of one screen of a web application: BEFORE a code change and AFTER it. The change was meant to alter the screen only as the planned changes describe. Your job is to say, for every difference between the screenshots, whether it is planned, noise or unplanned, so that a test can fail when something unplanned changed. The message gives the screen's name and the window (width × height), then the images, each preceded by a text label, then the numbered planned changes, each beginning with the page it concerns, or "Backend:" for a change that isn't to the interface, or "none" if nothing was planned. Your answer is read by a program.
## Finding the changes
Find every difference between the two screenshots yourself. Compare them area by area, including small differences such as spacing, color, font weight, icons, borders and scrollbars, and including anything that moved because something else changed.
## Judging each change
- A change is planned only if a specific planned change explains it. Anything beyond what that planned change describes, such as another value, another element or a wider area, is unplanned.
- A change is noise if it fits the noise definition below.
- Every other change is unplanned.
- A side effect, such as content shifted down by an inserted element, takes the label of its cause. The one exception is a side effect of a planned change that is itself a defect, such as overlap, clipping or a new scrollbar: that is unplanned.
- A planned change that doesn't appear on the screen is not a failure. Ignore it.
- A planned change for another page, or for the backend, does not explain a difference on this screen.
- A planned change limited to a condition, such as a window width or a state, explains a difference only if the condition holds in these screenshots, at this window size.
## Noise
Noise is a change that comes only from when or how the screenshots were taken, not from the code change. These categories apply to any user interfa
[truncated]
Whereas P1 passed just a generic list of what constitutes “noise”, P2 had the exact list of changes that would qualify as such in this specific app:
| Source | Examples |
|---|---|
| Absolute times | "Nov 23, 2026, 2:00 PM" in snapshot facts |
| Relative times | "just now", "5 minutes ago" in session rows and repository sync status |
| Durations and spend | "Thought for 3s", "Worked for 1m 12s · about $0.42" in the transcript |
| Job log times and sizes | "14:19:09" line pr

[truncated]

## Original Extract

Can you use an LLM to do regression testing?

For regression testing, some AI models are a lot better than others
Iouri Khramtsov
Subscribe Sign in For regression testing, some AI models are a lot better than others
Iouri Khramtsov Dec 21, 2026 Share Can you use an LLM to do regression testing? Like, to catch any unexpected issues for which you wouldn’t think to write an automated end-to-end test in advance?
I’ve decided to run a benchmark to see how well AI models can do this. Specifically, I wanted to check whether the models can:
Find any regressions between the “before” and “after” screenshots when given a list of planned changes (like changes from release notes or from a PR);
Distinguish unplanned changes from natural test noise: dates/times changing, usernames changing, the rotation angle of the “loading” icon, etc.;
Understand that a change meant for a ≤720px screen isn’t supposed to show up on a 1280px screen;
Do all of the above when the list of intended changes contains a lot of unrelated entries;
Plus a number of other scenarios that you’d naturally encounter in the wild.
To test this, I’ve made a benchmark with 100 pairs of before/after screenshots for a made-up test app, along with a list of planned changes for each pair. I then used these to test the leading AI models using several different prompting strategies.
This is how the models performed with the best prompt (the prompt details are later in the post):
Error bars show 95% confidence intervals I set a budget of $100 for this exercise, so I didn’t exhaustively test every model and every reasoning level; that said, the results were still informative.
No model was perfect, but some did noticeably better than others.
GPT-6.1 Terra (low) was the best value for the money with a score of 99/100 for the best prompt at a total price of ~$0.50 for 100 screenshot pairs. Higher reasoning levels didn’t meaningfully improve the performance. I didn’t test the “none” reasoning level; it might work just as well.
Haiku 5.5 (xhigh) did about as well as Sonnet 5.5 (high), getting 97/100 vs 96/100 at 1/7 of the cost.
To get the best results, ideally you should provide an exhaustive list of intentional changes plus what exactly would be considered “natural noise” in your app (e.g. auto-generated IDs, timestamps, specific animations, etc).
You can help the model by highlighting the exact regions of changed pixels.
Models from different families failed on different test cases, so there may be some merit to pooling their answers.
All GPT-6.1 Terra versions mistakenly thought that in one test case, the color of some displaced text changed when it actually didn’t. That makes me wonder whether the screenshots were resized during processing, and whether maybe including the before/after page content or styles could help.
The only failure for Opus 5.5 (medium) was on a screenshot where a column got narrower (correctly identified as intentional) and, as a result, names in it got cut off with a “…”: “First Lastname” → “First La…”. That was a natural and intended side effect, but it wasn’t explicitly documented as intentional; in retrospect, it was probably a good idea for Opus to raise it as a potential issue.
Gemini 4 Neon’s only failure was when it tripped on “unplanned shortening of the page’s vertical scrollbar thumb” after the page got longer due to a planned change.
The rest of the post goes into detail.
Like what you’re reading? Subscribe for more
Here’s the problem: previously, I’ve written that there’s no substitute for manual testing . However, it’s tedious and annoying, so I’d like to find a way to stop doing it.
The usual end-to-end tests don’t quite cut it here: Playwright/Cypress/etc. have been great at checking that everything you’ve been expecting turned out right, but only a manual check can tell you that nothing unexpected happened. It’s things like a page getting an extra 10px of padding at the bottom, or when you add new text to one workflow and it starts showing up elsewhere, or a tweak to a shared component resulting in clipping on a rarely used screen, or anything else that you didn’t think to test for in advance.
Sure, you can store screenshots or DOM snapshots and diff against them, but that tends to be quite noisy because the tools cannot tell the difference between planned changes and unplanned changes.
However, before getting excited, let’s try to figure out:
Can today’s models actually produce accurate results for real-life diff scenarios?
Which models are the best while still being cost-effective?
What’s the right prompting strategy?
Before running the benchmark, I spent some time playing around with various prompts and test cases, including generating a smaller 40-case “dev” benchmark to get a rough idea of what kind of prompts performed well and what kind of models I wanted to test.
I quickly got some immediate answers:
The prompt absolutely had to explain that some changes could be due to noise; otherwise, the models were just guessing.
Two-step prompts that first asked the model to list changes and then to judge the changes didn’t do better than one-step prompts, but they did cost more money.
The original test cases were too easy (few, simple changes) and I had to make them harder.
GPT-6.3 Astra, Fable 5.2, and Gemini-4 Carbon were too expensive and not worth the cost for this use. So I excluded them from the main benchmark run.
GPT-6.1 Terra, GPT-6 Luna, Haiku 5.5 and Sonnet 5.5 were the closest to providing the best value, and I wanted to try more reasoning levels for these.
The benchmark was based on six AI-generated pages in a fictitious test app.
A 1280x720 “before” screenshot with the page unmodified
A 1280x720 “after” screenshot with some changes
Text that listed between 0 and 20 intended changes, some of which were meant to be visible on the page and some weren’t.
Sometimes, the “after” screenshot changes contained noise: changes in autogenerated IDs, animation timing, timestamps, etc.
Altogether, there were 50 “pass” cases that had no unintended changes and 50 “fail” cases with at least one unwanted change. The before/after differences ranged from the obvious (e.g. either no changes at all or a blank “after” screen) to a mix of on- and off-screen changes plus some noise.
Some cases tested specific scenarios:
Some changes were phrased precisely (“Each field and list in the form has 24px of space below it instead of 16px”) or more colloquially (“Give the form inputs more breathing room”) to see if it affected the outcomes. It didn’t.
Some changes were meant to appear on-screen only in specific conditions: only for specific resolutions, or only if there was an error, or under some other condition that was met in some test cases but not in others. This did trip up a few models—see example immediately below.
Sometimes, as a result of changes, previously invisible elements appeared on-screen because the page got shorter or because the layout changed. Some of the models handled these scenarios better than others.
I’ll keep the exact cases to myself so that I can rerun them in the future on new models without fear that this benchmark has become a part of someone’s training set, but here’s an example of a typical test case.
This is the “before” screenshot:
And this is the “after” screenshot, which, among other changes, has some test noise—the change in the autogenerated name “ORG A {ID}” in the left nav:
And here’s the list of planned changes for this case:
Planned changes:
1. Backend: Reject GitHub webhooks whose signature doesn't match the app secret
2. Code repositories: While the repository lists are loading, each list shows three gray placeholder rows instead of 'Loading repositories...'
3. Code repositories: The icon on a failed prebuild's status line is amber instead of red
4. Code repositories: The 'Missing a repository?' line under the Other repositories list uses the small 12px font
5. Snapshot: The log opens with every step closed, including the step with the warning
6. Code repositories: On windows 720px wide or narrower, repository names in both lists leave out the owner prefix
7. Snapshot: Rows of open steps in the log have a light blue background (#e0f2fe) instead of light gray (#efeded)
8. Create Organization: Each trash-can remove button in the Owners and Members lists sits right after the person's name instead of at the list's right edge
9. Code repositories: The search field above the repository lists is wider: 24rem (384px) instead of 16rem (256px)
10. Snapshot: The Log section's Timestamps, Expand all and Download controls sit right after the 'Log' title instead of at the right edge
11. Code repositories: When preparing agent snapshots fails, the status line under the page heading sits in a box with a gray border, rounded corners and 12px padding
12. Backend: Raise the database connection pool from 50 to 100 connections
13. Code repositories: The sync status and Refresh button sit just right of the search field instead of at the toolbar's right edge
14. Backend: Store API tokens only as SHA-256 hashes In case you’re curious, this is a harder “fail” case: the status line under the page heading now sits in a box with a gray border, when this was supposed to happen only under the condition “When preparing agent snapshots fails”. Sonnet and Luna got it consistently wrong for all prompts and reasoning levels, while Haiku always got it right.
After trying a few variations on the “dev” set, I’ve settled on four prompts to try on the main benchmark set, each one testing a specific change.
You compare two screenshots of one screen of a web application: BEFORE a code change and AFTER it. The change was meant to alter the screen only as the planned changes describe. Your job is to say, for every difference between the screenshots, whether it is planned, noise or unplanned, so that a test can fail when something unplanned changed. The message gives the screen's name and the window (width × height), then the images, each preceded by a text label, then the numbered planned changes, each beginning with the page it concerns, or "Backend:" for a change that isn't to the interface, or "none" if nothing was planned. Your answer is read by a program.
## Finding the changes
Find every difference between the two screenshots yourself. Compare them area by area, including small differences such as spacing, color, font weight, icons, borders and scrollbars, and including anything that moved because something else changed.
## Judging each change
- A change is planned only if a specific planned change explains it. Anything beyond what that planned change describes, such as another value, another element or a wider area, is unplanned.
- A change is noise if it fits the noise definition below.
- Every other change is unplanned.
- A side effect, such as content shifted down by an inserted element, takes the label of its cause. The one exception is a side effect of a planned change that is itself a defect, such as overlap, clipping or a new scrollbar: that is unplanned.
- A planned change that doesn't appear on the screen is not a failure. Ignore it.
- A planned change for another page, or for the backend, does not explain a difference on this screen.
- A planned change limited to a condition, such as a window width or a state, explains a difference only if the condition holds in these screenshots, at this window size.
## Noise
Noise is a change that comes only from when or how the screenshots were taken, not from the code change. These categories apply to any user interfa
[truncated]
Whereas P1 passed just a generic list of what constitutes “noise”, P2 had the exact list of changes that would qualify as such in this specific app:
| Source | Examples |
|---|---|
| Absolute times | "Nov 23, 2026, 2:00 PM" in snapshot facts |
| Relative times | "just now", "5 minutes ago" in session rows and repository sync status |
| Durations and spend | "Thought for 3s", "Worked for 1m 12s · about $0.42" in the transcript |
| Job log times and sizes | "14:19:09" line pr

[truncated]
