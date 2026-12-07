---
source: "https://upcairn.com/try"
hn_url: "https://news.ycombinator.com/item?id=50795551"
title: "Show HN: Practice AI-engineer interview questions, get written feedback"
article_title: "Try an interview question · Upcairn"
image: "https://upcairn.com/og-image.png"
author: "amin10043"
captured_at: "2026-12-07T14:44:59Z"
capture_tool: "hn-digest"
hn_id: 50795551
score: 1
comments: 0
posted_at: "2026-12-07T14:21:19Z"
tags:
  - hacker-news
---

# Show HN: Practice AI-engineer interview questions, get written feedback

- HN: [50795551](https://news.ycombinator.com/item?id=50795551)
- Source: [upcairn.com](https://upcairn.com/try)
- Score: 1
- Comments: 0
- Posted: 2026-12-07T14:21:19Z

## Translation

Title: Show HN: Practice AI-engineer interview questions, get written feedback
Article title: Try an interview question · Upcairn
Description: Answer one real interview question in your own words and get written feedback on what you wrote. No account, no card, nothing saved.

Article text:
/index.html,
which nginx serves for that path. So the dev server shows these tags on every route, and a
production build does not — do not "fix" a per-route card by setting tags from JavaScript;
the scrapers that need them are exactly the ones that will not run it.
og:image is relative HERE and absolute in a deployed build. Open Graph requires an absolute
URL (LinkedIn's and Facebook's scrapers do not resolve a relative one), but compiling a
hostname into this file would tie the repository to one deployment, which the rest of the
frontend avoids (VITE_API_BASE_URL empty means same origin). The build step makes it absolute
from VITE_PUBLIC_ORIGIN, and adds og:url and the canonical from the same value.
-->
Try an interview question · Upcairn
and no og:url in this file, on purpose. Either one written here
would be the same value on every route, which tells search engines that /help, /privacy and
/terms are all duplicates of / and should be dropped from the index — the opposite of what a
canonical is for. Both are emitted per route by the build step, and only when it knows the
deployed origin.
-->

## Original Extract

Answer one real interview question in your own words and get written feedback on what you wrote. No account, no card, nothing saved.

/index.html,
which nginx serves for that path. So the dev server shows these tags on every route, and a
production build does not — do not "fix" a per-route card by setting tags from JavaScript;
the scrapers that need them are exactly the ones that will not run it.
og:image is relative HERE and absolute in a deployed build. Open Graph requires an absolute
URL (LinkedIn's and Facebook's scrapers do not resolve a relative one), but compiling a
hostname into this file would tie the repository to one deployment, which the rest of the
frontend avoids (VITE_API_BASE_URL empty means same origin). The build step makes it absolute
from VITE_PUBLIC_ORIGIN, and adds og:url and the canonical from the same value.
-->
Try an interview question · Upcairn
and no og:url in this file, on purpose. Either one written here
would be the same value on every route, which tells search engines that /help, /privacy and
/terms are all duplicates of / and should be dropped from the index — the opposite of what a
canonical is for. Both are emitted per route by the build step, and only when it knows the
deployed origin.
-->
