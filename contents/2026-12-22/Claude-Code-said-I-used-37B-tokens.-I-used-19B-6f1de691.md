---
source: "https://www.ampup.ai/blog/claude-code-token-usage"
hn_url: "https://news.ycombinator.com/item?id=51010792"
title: "Claude Code said I used 37B tokens. I used 19B"
article_title: "Claude Code Was Counting Your Tokens Twice"
image: "https://www.ampup.ai/api/og/article?title=Claude%20Code%20Was%20Counting%20Your%20Tokens%20Twice%2C%20So%20We%20Made%20Our%20Own%20Counter&subtitle=We%20ran%20into%20it%20while%20building%20Claude%20Code%20Wrapped"
author: "irodov_rg"
captured_at: "2026-12-22T18:50:21Z"
capture_tool: "hn-digest"
hn_id: 51010792
score: 3
comments: 2
posted_at: "2026-12-22T18:16:29Z"
tags:
  - hacker-news
---

# Claude Code said I used 37B tokens. I used 19B

- HN: [51010792](https://news.ycombinator.com/item?id=51010792)
- Source: [www.ampup.ai](https://www.ampup.ai/blog/claude-code-token-usage)
- Score: 3
- Comments: 2
- Posted: 2026-12-22T18:16:29Z

## Translation

Title: Claude Code said I used 37B tokens. I used 19B
Article title: Claude Code Was Counting Your Tokens Twice
Description: Claude Code's Stats screen counted most of my replies more than once. Here's why, how we count tokens in Wrapped, and where my tokens really went.

Article text:
Claude Code Was Counting Your Tokens Twice Skip to main content Memory Product Skills Notes Trace analytics How it works Use cases Coding agents For platforms Enterprise Evals Docs Blog Pricing Applications Sales coaching Roleplays Meeting prep Wealth management Home services Aerospace & defense Education Quickstart Sign in Quickstart Sign up Menu Back to Blog Claude Code Was Counting Your Tokens Twice, So We Made Our Own Counter
Going by Claude Code's Stats screen, I would've used 37.1 billion tokens in four weeks. I used 19.1 billion. Here's how we ran into this while building Claude Code Wrapped.
A79-ai/ampup-memory Subscribe & Share: Want to see your own numbers? Claude Code Wrapped shows your year with Claude Code. It's free and takes one command. Get your Wrapped
TL;DR
For most of the replies I got from Claude, Claude Code’s Stats screen counted the tokens more than once. Over four weeks it added up to 37.1 billion tokens, when I’d really used 19.1 billion. We ran into this while building Claude Code Wrapped and changed how we count tokens in Wrapped. Once I had the right count, it turned out Claude spent most of those tokens rereading.
We were building Claude Code Wrapped , a fun little year in review from AmpUp for Claude Code . When we looked closely at the stats file Wrapped was using, we found a couple of problems. We were including automated runs, and we could be missing entire months of usage.
The other thing we found was that we could be counting the same reply from Claude multiple times. I want to show you how that happened.
Why was Claude Code’s token count too high?
A token is a small piece of text, often part of a word. That’s how we measure AI usage.
Suppose you ask Claude something and it uses 1,000 tokens to reply. How many tokens would you see on the Stats screen?
Well, say Claude thinks for a bit, writes some text and calls a tool. You get one reply, but if you go back to your Claude Code log, you might see three lines for it. One for the thinking, one for the text and one for the tool call.
Now each of those lines has the token count for the whole reply. So the Stats screen would add up 1,000 tokens three times and show you 3,000.
So how much of a difference did that make for me? I counted my last four weeks of Claude Code usage both ways:
In my case, adding up every line gave me 1.9 times as many tokens as I’d used.
Here’s the little script I used if you want to try it on your logs. It looks at 28 full days, prints just the totals and doesn’t send anything anywhere.
Someone had already reported this in September , and Anthropic fixed it on December 21 in version 2.1.354 . This was a display problem. I haven’t seen anything to suggest it changed what anyone paid.
How does Claude Code Wrapped count now?
We stopped relying on the stats file and went back to the Claude Code logs on your machine. Wrapped now counts each reply once and leaves out automated runs.
But Claude Code deletes those logs after 30 days by default. So how do we give you a number for the whole year?
We use the prompts you typed to estimate your usage for the rest of the year. That’s why you’ll see “about” next to your total.
If you want yours, ask your Claude agent to run this:
Copy npx ampup-memory wrapped
Wrapped will ask for your email first and send you a code. Your email is all we get. Your prompts stay on your machine.
So where did the real 19.1 billion go?
I went back and looked at how much I’d typed in those four weeks. It came to 40,720 words, so Claude used about 469,000 tokens for every word I typed.
Rereading: 98%. At each step, Claude rereads the conversation you’ve had so far. You pay much less per token for that, but it adds up. About 0.3% of my tokens went into what Claude wrote.
Getting started: about 77,000 tokens. That’s how many tokens Claude used on the first request in a typical session of mine. Hardly any of those tokens came from what I’d typed. The rest came from instructions, tools, skills and project files.
Coming back from a break: about 142,000 tokens. That’s how many tokens it took Claude to save most of the context all over again when I came back. The context Claude saves expires after a while . I took 236 breaks of an hour or more, and Claude had to do this on 215 of those.
Subagents: 76%. That’s the share of my tokens that went to conversations Claude had with subagents. I didn’t type a single word in any of those conversations.
How do you give Claude less to reread?
The easy thing to do is start a fresh session for every new task. But then how does Claude know what you tried yesterday? If you tried a fix and it didn’t work, you get to explain to Claude all over again why it didn’t work.
That’s the reason we built AmpUp Memory in the first place. It saves what your agents learn as they work, so you can start a fresh session and bring over just the parts which are useful for that task. It’s open source , and Wrapped comes with it.
What did your Claude spend the year rereading?
Memory that learns from what worked
Open-source memory for Claude Code, Codex and your own agents. It turns runs that went well into notes the next run reads.

## Original Extract

Claude Code's Stats screen counted most of my replies more than once. Here's why, how we count tokens in Wrapped, and where my tokens really went.

Claude Code Was Counting Your Tokens Twice Skip to main content Memory Product Skills Notes Trace analytics How it works Use cases Coding agents For platforms Enterprise Evals Docs Blog Pricing Applications Sales coaching Roleplays Meeting prep Wealth management Home services Aerospace & defense Education Quickstart Sign in Quickstart Sign up Menu Back to Blog Claude Code Was Counting Your Tokens Twice, So We Made Our Own Counter
Going by Claude Code's Stats screen, I would've used 37.1 billion tokens in four weeks. I used 19.1 billion. Here's how we ran into this while building Claude Code Wrapped.
A79-ai/ampup-memory Subscribe & Share: Want to see your own numbers? Claude Code Wrapped shows your year with Claude Code. It's free and takes one command. Get your Wrapped
TL;DR
For most of the replies I got from Claude, Claude Code’s Stats screen counted the tokens more than once. Over four weeks it added up to 37.1 billion tokens, when I’d really used 19.1 billion. We ran into this while building Claude Code Wrapped and changed how we count tokens in Wrapped. Once I had the right count, it turned out Claude spent most of those tokens rereading.
We were building Claude Code Wrapped , a fun little year in review from AmpUp for Claude Code . When we looked closely at the stats file Wrapped was using, we found a couple of problems. We were including automated runs, and we could be missing entire months of usage.
The other thing we found was that we could be counting the same reply from Claude multiple times. I want to show you how that happened.
Why was Claude Code’s token count too high?
A token is a small piece of text, often part of a word. That’s how we measure AI usage.
Suppose you ask Claude something and it uses 1,000 tokens to reply. How many tokens would you see on the Stats screen?
Well, say Claude thinks for a bit, writes some text and calls a tool. You get one reply, but if you go back to your Claude Code log, you might see three lines for it. One for the thinking, one for the text and one for the tool call.
Now each of those lines has the token count for the whole reply. So the Stats screen would add up 1,000 tokens three times and show you 3,000.
So how much of a difference did that make for me? I counted my last four weeks of Claude Code usage both ways:
In my case, adding up every line gave me 1.9 times as many tokens as I’d used.
Here’s the little script I used if you want to try it on your logs. It looks at 28 full days, prints just the totals and doesn’t send anything anywhere.
Someone had already reported this in September , and Anthropic fixed it on December 21 in version 2.1.354 . This was a display problem. I haven’t seen anything to suggest it changed what anyone paid.
How does Claude Code Wrapped count now?
We stopped relying on the stats file and went back to the Claude Code logs on your machine. Wrapped now counts each reply once and leaves out automated runs.
But Claude Code deletes those logs after 30 days by default. So how do we give you a number for the whole year?
We use the prompts you typed to estimate your usage for the rest of the year. That’s why you’ll see “about” next to your total.
If you want yours, ask your Claude agent to run this:
Copy npx ampup-memory wrapped
Wrapped will ask for your email first and send you a code. Your email is all we get. Your prompts stay on your machine.
So where did the real 19.1 billion go?
I went back and looked at how much I’d typed in those four weeks. It came to 40,720 words, so Claude used about 469,000 tokens for every word I typed.
Rereading: 98%. At each step, Claude rereads the conversation you’ve had so far. You pay much less per token for that, but it adds up. About 0.3% of my tokens went into what Claude wrote.
Getting started: about 77,000 tokens. That’s how many tokens Claude used on the first request in a typical session of mine. Hardly any of those tokens came from what I’d typed. The rest came from instructions, tools, skills and project files.
Coming back from a break: about 142,000 tokens. That’s how many tokens it took Claude to save most of the context all over again when I came back. The context Claude saves expires after a while . I took 236 breaks of an hour or more, and Claude had to do this on 215 of those.
Subagents: 76%. That’s the share of my tokens that went to conversations Claude had with subagents. I didn’t type a single word in any of those conversations.
How do you give Claude less to reread?
The easy thing to do is start a fresh session for every new task. But then how does Claude know what you tried yesterday? If you tried a fix and it didn’t work, you get to explain to Claude all over again why it didn’t work.
That’s the reason we built AmpUp Memory in the first place. It saves what your agents learn as they work, so you can start a fresh session and bring over just the parts which are useful for that task. It’s open source , and Wrapped comes with it.
What did your Claude spend the year rereading?
Memory that learns from what worked
Open-source memory for Claude Code, Codex and your own agents. It turns runs that went well into notes the next run reads.
