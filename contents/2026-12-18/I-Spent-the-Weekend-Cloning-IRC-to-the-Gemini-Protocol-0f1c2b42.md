---
source: "https://wgx.gemlogger.com/spent-weekend-cloning-irc-to-gemini-protocol"
hn_url: "https://news.ycombinator.com/item?id=50945460"
title: "I Spent the Weekend Cloning IRC to the Gemini Protocol"
article_title: "I Spent the Weekend Cloning IRC to the Gemini Protocol"
image: ""
author: "birdculture"
captured_at: "2026-12-18T01:14:40Z"
capture_tool: "hn-digest"
hn_id: 50945460
score: 2
comments: 0
posted_at: "2026-12-18T00:57:01Z"
tags:
  - hacker-news
---

# I Spent the Weekend Cloning IRC to the Gemini Protocol

- HN: [50945460](https://news.ycombinator.com/item?id=50945460)
- Source: [wgx.gemlogger.com](https://wgx.gemlogger.com/spent-weekend-cloning-irc-to-gemini-protocol)
- Score: 2
- Comments: 0
- Posted: 2026-12-18T00:57:01Z

## Translation

Title: I Spent the Weekend Cloning IRC to the Gemini Protocol

Article text:
I Spent the Weekend Cloning IRC to the Gemini Protocol
My wife was away with her family for the weekend, so it was an ideal time to hack on a side project.
As any nerdy procrastinator will attest, there’s always a domain name lying around that was impulse-purchased for something, and then forgotten about. Say hello to:
(It’s not geo-based, and it’s not a website. Let’s ignore those details for now.)
The gemini protocol is entirely stateless: every request is handled independently without the server remembering past connections. The pages are also plain text with no formatting and no javascript. So how did I do it?
A little bit of cheating, mostly. Gemini supports TLS client certificates, which give each user a persistent identity without the need for cookies, passwords or sessions. The server keeps the chat history, nicknames and a record of when it last saw each user in memory. Gemini also has a native input mechanism, which I’ve commandeered for sending messages and changing nicknames.
Follow “Say something” and the server replies with 10 Say something. That’s enough for a Gemini client to put up a text box. Hit return and the client asks for the same URL again, this time with your message in the query string. Which raises a small problem: you’ve now got a URL that says “send this message”, and someone might visit it twice. So each “Say something” link contains a random token tied to your client certificate. Once the server accepts the message, it uses up the token and sends back 30 /room, a temporary redirect. Refresh the room and you get the latest chat. Revisit the old URL and you’re spared the indignity of saying “anyone here?” twice.
The downside of this in-memory approach is that every app restart (new version) flushes everything, including nicknames and chat history.
As for real-time updates, well, you can't do 'em.*
However: some Gemini clients (notably: Lagrange) support automatically reloading a page at regular intervals. Set that to once a minute and you’ve got yourself something approaching IRC, albeit at a slightly more leisurely pace.
Working out who’s actually in the room was a little more interesting. With no persistent connection, there’s no way of knowing when someone rage-quits their client, shuts their laptop or wanders off to make a cup of tea.
Instead, each refresh acts as a heartbeat. The first time we see a user, they’ve joined the room. If we haven’t heard from them for five minutes, we assume they’ve gone away. If they subsequently reappear, we announce their return. It’s entirely possible to be sitting in the chat room reading the conversation and be declared absent, which feels quite wonderfully imperfect and very Gemini.
As I’ve often found, constraints make you think in a different way and produce unexpected outcomes - here’s an example in photography:
If you decide to give it a go, then I’ll see you in chat. :)
*There's a possibility: keeping the connection open and writing to the stream for a pseudo-realtime effect, but I'm not sure if clients support it. More experimentation for another time.

## Original Extract

I Spent the Weekend Cloning IRC to the Gemini Protocol
My wife was away with her family for the weekend, so it was an ideal time to hack on a side project.
As any nerdy procrastinator will attest, there’s always a domain name lying around that was impulse-purchased for something, and then forgotten about. Say hello to:
(It’s not geo-based, and it’s not a website. Let’s ignore those details for now.)
The gemini protocol is entirely stateless: every request is handled independently without the server remembering past connections. The pages are also plain text with no formatting and no javascript. So how did I do it?
A little bit of cheating, mostly. Gemini supports TLS client certificates, which give each user a persistent identity without the need for cookies, passwords or sessions. The server keeps the chat history, nicknames and a record of when it last saw each user in memory. Gemini also has a native input mechanism, which I’ve commandeered for sending messages and changing nicknames.
Follow “Say something” and the server replies with 10 Say something. That’s enough for a Gemini client to put up a text box. Hit return and the client asks for the same URL again, this time with your message in the query string. Which raises a small problem: you’ve now got a URL that says “send this message”, and someone might visit it twice. So each “Say something” link contains a random token tied to your client certificate. Once the server accepts the message, it uses up the token and sends back 30 /room, a temporary redirect. Refresh the room and you get the latest chat. Revisit the old URL and you’re spared the indignity of saying “anyone here?” twice.
The downside of this in-memory approach is that every app restart (new version) flushes everything, including nicknames and chat history.
As for real-time updates, well, you can't do 'em.*
However: some Gemini clients (notably: Lagrange) support automatically reloading a page at regular intervals. Set that to once a minute and you’ve got yourself something approaching IRC, albeit at a slightly more leisurely pace.
Working out who’s actually in the room was a little more interesting. With no persistent connection, there’s no way of knowing when someone rage-quits their client, shuts their laptop or wanders off to make a cup of tea.
Instead, each refresh acts as a heartbeat. The first time we see a user, they’ve joined the room. If we haven’t heard from them for five minutes, we assume they’ve gone away. If they subsequently reappear, we announce their return. It’s entirely possible to be sitting in the chat room reading the conversation and be declared absent, which feels quite wonderfully imperfect and very Gemini.
As I’ve often found, constraints make you think in a different way and produce unexpected outcomes - here’s an example in photography:
If you decide to give it a go, then I’ll see you in chat. :)
*There's a possibility: keeping the connection open and writing to the stream for a pseudo-realtime effect, but I'm not sure if clients support it. More experimentation for another time.
