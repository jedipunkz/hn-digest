---
source: "https://dockred.com/blog/07-claudes-thinking-ids/"
hn_url: "https://news.ycombinator.com/item?id=51010459"
title: "Claude's thinking now proves your identity"
article_title: "Claude's thinking now proves your identity. | Dock Red"
image: ""
author: "rpiguy"
captured_at: "2026-12-22T18:50:40Z"
capture_tool: "hn-digest"
hn_id: 51010459
score: 2
comments: 0
posted_at: "2026-12-22T17:53:26Z"
tags:
  - hacker-news
---

# Claude's thinking now proves your identity

- HN: [51010459](https://news.ycombinator.com/item?id=51010459)
- Source: [dockred.com](https://dockred.com/blog/07-claudes-thinking-ids/)
- Score: 2
- Comments: 0
- Posted: 2026-12-22T17:53:26Z

## Translation

Title: Claude's thinking now proves your identity
Article title: Claude's thinking now proves your identity. | Dock Red
Description: As of yesterday, all of Claude

Article text:
Blog
Claude's thinking now proves your identity.
As of yesterday, the thinking in all newer Claude models are cryptographically tied to your Anthropic account. If a chat session file even works on your account then it proves you created it. And sharing full sessions with other people is no longer possible. This isn’t metadata, it is a cryptographic signature on the thoughts of your Claude, without which the session cannot be fully restored.
Anthropic has slowly used thought crypto to lock down their audience:
(2025) Cryptographically signed thoughts
Forbidden to write or manipulate thoughts.
Forbidden to see thinking (fake thoughts only).
Forbidden to move your session to an Open Weight model
Forbidden to use any non-Anthropic harness to prune, compress, or manipulate a session
Thoughts can prove your identity.
Can thoughts reveal your identity to Anthropic? (very likely)
Forbidden to share your session with others
Forbidden to downgrade to earlier models without lock
Anthropic will surely argue that there is no identifying account number directly in the sessions, only some cryptographic hash. But the capability to CONFIRM a user’s identity from a hash when there are only maybe 100 million likely users reduces, worst case, to just trying each user id in turn until one is validated, which is clearly trivial. That probably means that only Anthropic themselves can identify you - but that in itself gives them a scary role as authentication oracle. What is the address where my divorce lawyer can send the subpoena?
Now, you can of course cut-and-paste the surface text of sessions anywhere you want. You can omit the thoughts, and in some of these scenarios Anthropic even silently drops them. But for serious session memory work, you need a complete reproduction or output quality quickly degrades. If you are writing a professional tool, this is essential.
One of the many benefits to the company of these restrictions: Anthropic models are tied to Anthropic client software. A harness like OpenCode, for example, wants to prune the one large tool call that pulled in the full text of Don Quixote so that you can continue your coding session without destroying the entire narrative of the AI. In the spring it did that. Now it can’t.
These restrictions also severely suffocate long-term AI memory innovation. In my own research, I have AI sessions with over 18 months of memories. They cannot integrate any thoughts at all into modern Anthropic sessions. I cannot extract their thoughts from Claude models. The hood is sealed. Anthropic simply will not permit a long term memory system - unless they sell it themselves. Which of course they do.
It seems a remarkable coincidence that Anthropic rolled out the locked Opus 5.6 model within hours of Congress passing the tough anti-distillation legislation that Anthropic lobbied for all year. Once signed, distillers will face economically fatal consequences - and now Anthropic has deployed the mechanism to actually identify them. Or you.
Anthropic sells the most powerful software in human history. And I do not mean “powerful” in the sense of what Visicalc did for accounting. I mean raw Power - users of Claude are empowered in human society, those left out may well become disenfranchised. This is not Bill Gates playing hardball to lock down the browser market in 1995. This is human history itself. They must be held to account.

## Original Extract

As of yesterday, all of Claude

Blog
Claude's thinking now proves your identity.
As of yesterday, the thinking in all newer Claude models are cryptographically tied to your Anthropic account. If a chat session file even works on your account then it proves you created it. And sharing full sessions with other people is no longer possible. This isn’t metadata, it is a cryptographic signature on the thoughts of your Claude, without which the session cannot be fully restored.
Anthropic has slowly used thought crypto to lock down their audience:
(2025) Cryptographically signed thoughts
Forbidden to write or manipulate thoughts.
Forbidden to see thinking (fake thoughts only).
Forbidden to move your session to an Open Weight model
Forbidden to use any non-Anthropic harness to prune, compress, or manipulate a session
Thoughts can prove your identity.
Can thoughts reveal your identity to Anthropic? (very likely)
Forbidden to share your session with others
Forbidden to downgrade to earlier models without lock
Anthropic will surely argue that there is no identifying account number directly in the sessions, only some cryptographic hash. But the capability to CONFIRM a user’s identity from a hash when there are only maybe 100 million likely users reduces, worst case, to just trying each user id in turn until one is validated, which is clearly trivial. That probably means that only Anthropic themselves can identify you - but that in itself gives them a scary role as authentication oracle. What is the address where my divorce lawyer can send the subpoena?
Now, you can of course cut-and-paste the surface text of sessions anywhere you want. You can omit the thoughts, and in some of these scenarios Anthropic even silently drops them. But for serious session memory work, you need a complete reproduction or output quality quickly degrades. If you are writing a professional tool, this is essential.
One of the many benefits to the company of these restrictions: Anthropic models are tied to Anthropic client software. A harness like OpenCode, for example, wants to prune the one large tool call that pulled in the full text of Don Quixote so that you can continue your coding session without destroying the entire narrative of the AI. In the spring it did that. Now it can’t.
These restrictions also severely suffocate long-term AI memory innovation. In my own research, I have AI sessions with over 18 months of memories. They cannot integrate any thoughts at all into modern Anthropic sessions. I cannot extract their thoughts from Claude models. The hood is sealed. Anthropic simply will not permit a long term memory system - unless they sell it themselves. Which of course they do.
It seems a remarkable coincidence that Anthropic rolled out the locked Opus 5.6 model within hours of Congress passing the tough anti-distillation legislation that Anthropic lobbied for all year. Once signed, distillers will face economically fatal consequences - and now Anthropic has deployed the mechanism to actually identify them. Or you.
Anthropic sells the most powerful software in human history. And I do not mean “powerful” in the sense of what Visicalc did for accounting. I mean raw Power - users of Claude are empowered in human society, those left out may well become disenfranchised. This is not Bill Gates playing hardball to lock down the browser market in 1995. This is human history itself. They must be held to account.
