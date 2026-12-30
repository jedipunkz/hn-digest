---
source: "https://harmonique.one/posts/why-i-disabled-auto-memory-in-claude-code"
hn_url: "https://news.ycombinator.com/item?id=51119643"
title: "Why I Disabled Auto Memory in Claude Code"
article_title: "Why I Disabled Auto Memory in Claude Code | Harmonique by Marc in"
image: ""
author: "futurecat"
captured_at: "2026-12-30T15:49:13Z"
capture_tool: "hn-digest"
hn_id: 51119643
score: 1
comments: 0
posted_at: "2026-12-30T15:02:18Z"
tags:
  - hacker-news
---

# Why I Disabled Auto Memory in Claude Code

- HN: [51119643](https://news.ycombinator.com/item?id=51119643)
- Source: [harmonique.one](https://harmonique.one/posts/why-i-disabled-auto-memory-in-claude-code)
- Score: 1
- Comments: 0
- Posted: 2026-12-30T15:02:18Z

## Translation

Title: Why I Disabled Auto Memory in Claude Code
Article title: Why I Disabled Auto Memory in Claude Code | Harmonique by Marc in
Description: Claude Code's auto memory piles up hidden, unversioned context outside your project. Why I see it as context debt, and how to turn it off.

Article text:
Why I Disabled Auto Memory in Claude Code | Harmonique by Marc in
Harmonique
Why I Disabled Auto Memory in Claude Code
Why I Disabled Auto Memory in Claude Code
Since February 2026, Claude Code has had a feature called auto memory. It lets Claude keep information about your project from one session to the next, without you asking. Today, I turned it off. Here is why.
As you work in Claude Code, Claude decides what to write down. You can also ask it to remember something, to forget it, or not to save it at all.
It saves its notes as markdown files, outside your project. By default, you'll find them in a folder like this one:
~/.claude/projects/<your-project>/memory/
In new sessions, Claude Code digs into these files and adjusts how it behaves. So whatever is in there shapes both the context and what Claude does.
Even if you remove every bit of prose from your project ( AGENTS.md , CLAUDE.md , the docs), the memory is still there, and Claude can still act on it.
And these files stay there until you or Claude edits or deletes them. If you don't clean them up from time to time, you pile up stale information. Claude can then pull it into a fresh session, and you have no idea why it behaves that way.
Claude also loves saving things that will cause you trouble later. You make a decision for one day, and Claude turns it into law.
These notes aren't under version control either, and Claude writes them without asking you to review them first. When you do review them, it's a drag, because you've lost the context in which Claude wrote them. Keeping them clean takes real mental effort.
All of this becomes hidden context. You have a hard time debugging it, because it lives outside the project. It gets worse in a team: each person has their own memory on their own machine, so the context drifts from one person to the next.
You also end up with project knowledge in three places: auto memory, AGENTS.md / CLAUDE.md files, and documentation. Good luck knowing where to look.
I see this memory as context debt, and you have to manage it. Context debt then creates cognitive debt (both artificial and biological), and cognitive debt easily turns into technical debt.
With auto memory on, you can't get 100% reproducible development practices. Isn't that a bit anti-DevOps?
And you need this memory less and less, since models keep getting better at finding the right information. With auto memory, you also put off the changes your stack needs to be reproducible. Yes, updating your docs or your AGENTS.md is really boring. But you have to do it.
Finally, you can't take these notes with you. You don't get them in cloud sessions. You don't get them in another harness either, because auto memory only works with Claude Code.
For all these reasons, I'm turning auto memory off.
Add this to .claude/settings.json in your project. To turn it off for all your projects, put it in ~/.claude/settings.json instead.
{
" autoMemoryEnabled ": false
}
Other approaches
Hugging Face released funes , a kind of memory that works across several harnesses. I don't know if it's a good solution. Still, it shows that the need is real. At the very least, harnesses should work with each other. Ideally, we should also stop managing project knowledge only on our own machines.
Some people even see prose as bad practice. Cursor's pstack plugin, for example, has no-comments and no-prose skills that cut code comments and agent-facing prose down to the bare minimum.
Harness slop and cognitive comfort
To me, auto memory is a kind of hidden slop that causes mental strain. Maybe it's just the way my brain works, but one thing seems obvious to me: companies that build models or tools should care more about their users' cognitive comfort. That's basic UX design.
Sadly, I don't believe Anthropic sees it that way. They took months to fix the unbearable output of Opus 5. (I still treat that output as radioactive: it pollutes projects.) All this reminds me a bit of personal computing in the late '90s, before Apple came back and made user experience matter.
This is a stretch, of course. Still, once models are all smart enough, what do you think will make people pick one over another?
I Gave Claude Fable Access To My Pen Plotter
Was software a scarce commodity all along?
Estate Of The Nation by Sheldrick
I Gave Claude Access To My Pen Plotter
Turning AI-generated glitchy dance videos into pen-plotted album art
Subscribe to the newsletter. Low-volume, 100% signal, no spam!
I Gave Claude Fable Access To My Pen Plotter
I Gave Claude Access To My Pen Plotter
Turning AI-generated glitchy dance videos into pen-plotted album art
I pen plotted secp256k1 (Bitcoin's elliptic curve)
In loving memory of Tomi and Juno.

## Original Extract

Claude Code's auto memory piles up hidden, unversioned context outside your project. Why I see it as context debt, and how to turn it off.

Why I Disabled Auto Memory in Claude Code | Harmonique by Marc in
Harmonique
Why I Disabled Auto Memory in Claude Code
Why I Disabled Auto Memory in Claude Code
Since February 2026, Claude Code has had a feature called auto memory. It lets Claude keep information about your project from one session to the next, without you asking. Today, I turned it off. Here is why.
As you work in Claude Code, Claude decides what to write down. You can also ask it to remember something, to forget it, or not to save it at all.
It saves its notes as markdown files, outside your project. By default, you'll find them in a folder like this one:
~/.claude/projects/<your-project>/memory/
In new sessions, Claude Code digs into these files and adjusts how it behaves. So whatever is in there shapes both the context and what Claude does.
Even if you remove every bit of prose from your project ( AGENTS.md , CLAUDE.md , the docs), the memory is still there, and Claude can still act on it.
And these files stay there until you or Claude edits or deletes them. If you don't clean them up from time to time, you pile up stale information. Claude can then pull it into a fresh session, and you have no idea why it behaves that way.
Claude also loves saving things that will cause you trouble later. You make a decision for one day, and Claude turns it into law.
These notes aren't under version control either, and Claude writes them without asking you to review them first. When you do review them, it's a drag, because you've lost the context in which Claude wrote them. Keeping them clean takes real mental effort.
All of this becomes hidden context. You have a hard time debugging it, because it lives outside the project. It gets worse in a team: each person has their own memory on their own machine, so the context drifts from one person to the next.
You also end up with project knowledge in three places: auto memory, AGENTS.md / CLAUDE.md files, and documentation. Good luck knowing where to look.
I see this memory as context debt, and you have to manage it. Context debt then creates cognitive debt (both artificial and biological), and cognitive debt easily turns into technical debt.
With auto memory on, you can't get 100% reproducible development practices. Isn't that a bit anti-DevOps?
And you need this memory less and less, since models keep getting better at finding the right information. With auto memory, you also put off the changes your stack needs to be reproducible. Yes, updating your docs or your AGENTS.md is really boring. But you have to do it.
Finally, you can't take these notes with you. You don't get them in cloud sessions. You don't get them in another harness either, because auto memory only works with Claude Code.
For all these reasons, I'm turning auto memory off.
Add this to .claude/settings.json in your project. To turn it off for all your projects, put it in ~/.claude/settings.json instead.
{
" autoMemoryEnabled ": false
}
Other approaches
Hugging Face released funes , a kind of memory that works across several harnesses. I don't know if it's a good solution. Still, it shows that the need is real. At the very least, harnesses should work with each other. Ideally, we should also stop managing project knowledge only on our own machines.
Some people even see prose as bad practice. Cursor's pstack plugin, for example, has no-comments and no-prose skills that cut code comments and agent-facing prose down to the bare minimum.
Harness slop and cognitive comfort
To me, auto memory is a kind of hidden slop that causes mental strain. Maybe it's just the way my brain works, but one thing seems obvious to me: companies that build models or tools should care more about their users' cognitive comfort. That's basic UX design.
Sadly, I don't believe Anthropic sees it that way. They took months to fix the unbearable output of Opus 5. (I still treat that output as radioactive: it pollutes projects.) All this reminds me a bit of personal computing in the late '90s, before Apple came back and made user experience matter.
This is a stretch, of course. Still, once models are all smart enough, what do you think will make people pick one over another?
I Gave Claude Fable Access To My Pen Plotter
Was software a scarce commodity all along?
Estate Of The Nation by Sheldrick
I Gave Claude Access To My Pen Plotter
Turning AI-generated glitchy dance videos into pen-plotted album art
Subscribe to the newsletter. Low-volume, 100% signal, no spam!
I Gave Claude Fable Access To My Pen Plotter
I Gave Claude Access To My Pen Plotter
Turning AI-generated glitchy dance videos into pen-plotted album art
I pen plotted secp256k1 (Bitcoin's elliptic curve)
In loving memory of Tomi and Juno.
