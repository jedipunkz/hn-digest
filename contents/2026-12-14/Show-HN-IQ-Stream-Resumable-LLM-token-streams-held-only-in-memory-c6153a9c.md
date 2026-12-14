---
source: "https://iq-stream.dev/blog/iq-stream-1-0-release/"
hn_url: "https://news.ycombinator.com/item?id=50892083"
title: "Show HN: IQ-Stream – Resumable LLM token streams held only in memory"
article_title: "IQ-Stream · IQ-Stream 1.0: Open Source Streaming Server for AI Agent Responses"
image: "https://iq-stream.dev/_assets/cover.CAZqP9yF.png"
author: "valerione"
captured_at: "2026-12-14T16:56:17Z"
capture_tool: "hn-digest"
hn_id: 50892083
score: 1
comments: 0
posted_at: "2026-12-14T16:12:13Z"
tags:
  - hacker-news
---

# Show HN: IQ-Stream – Resumable LLM token streams held only in memory

- HN: [50892083](https://news.ycombinator.com/item?id=50892083)
- Source: [iq-stream.dev](https://iq-stream.dev/blog/iq-stream-1-0-release/)
- Score: 1
- Comments: 0
- Posted: 2026-12-14T16:12:13Z

## Translation

Title: Show HN: IQ-Stream – Resumable LLM token streams held only in memory
Article title: IQ-Stream · IQ-Stream 1.0: Open Source Streaming Server for AI Agent Responses
Description: IQ-Stream 1.0 is on GitHub: a Rust server that streams AI agent answers from your backend to the browser over Server-Sent Events, and resumes exactly where a dropped connection stopped.
HN text: IQ-Stream is a streaming server built for carrying the AI Agent response from your application backend to your users’ browsers, in real time. I built this server following my experience creating and maintaining Neuron AI, the agentic framework of the PHP ecosystem. As many developers initially do, I started using broadcasting services to transport the agent response to the user browser. Quickly I realized that they are the wrong tool for this problem. They are designed for something like notifications, that means receiving a few small events one at a time, and fan-out to a lot of subscribers. But the agent response is basically the opposite. A dense stream of events sent to one browser. Broadcasting servers also limit the size and the rate of messages that are incompatible with the agent response use case. I also implemented the RedisChannel in Neuron AI, that uses Redis Stream. But Redis gives you the buffer not the delivery to the browser. You still have to write and host the relay, and on long answers (an agent usually runs for a couple of minutes) the relay is the painful part: it forces you to consume the stream on an HTTP request, but it's precisely because of its limitations that agents run in background processes. My bet is to put the buffer and the relay in the same process, so a token goes from worker to IQ-Stream to browser and nothing else. The server keeps the full stream in memory so it can serve the publisher and the browser at high speed and concurrency (up to 3,500 concurrent streams on one vCPU). My experience building the Neuron framework suggests to me that it’s not worth it to persist the stream on the disk or a database. Once the stream ends, the agent writes the final answer in its chat history. So IQ-Stream just keeps the stream in memory and lets it go entirely when the publisher ends. Writing the stream to disk just completely destroys the efficiency. Here is the Github repository: https://github.com/iq-stream/iq-stream 3500 concurrent streams and 148,000 events/s on one vCPU in plain http. With HTTPS it goes to about 1200 concurrent streams.
Inside the repo you can find the "bench" directory that contains a benchmark scenario so you can test the IQ-stream numbers yourself. The server also start with gzip compression on by default that cuts your egress traffic costs up to 85% with almost no impact on performance. It's released under BSL license, free for one production instance, and becomes AGPL after four years. We offer a managed cloud or we provide a licence to run it on multiple machines for high availability and scaling. Here is the article that describes this release in greater detail: https://iq-stream.dev/blog/iq-stream-1-0-release/ My question is: do token streams really need to be durable, or is surviving a reconnect enough? What does your experience building agentic applications suggest?

Article text:
GitHub
Get started for free Blog / 1 December 2026 · 20 min read
IQ-Stream 1.0: Open Source Streaming Server for AI Agent Responses
IQ-Stream 1.0 is on GitHub, and from today you can run it on your own infrastructure: github.com/iq-stream/iq-stream .
IQ-Stream is a server that does one job. It carries the answer of an AI agent from your application backend to your users’ browsers while the model is still writing it, using Server-Sent Events, a standard every browser already supports. If the connection drops in the middle of an answer, the browser reconnects and continues from the exact event where it stopped, without missing or repeating anything. It’s written in Rust, it ships as a single binary and as a Docker image, and your backend talks to it with HTTP/HTTPS, so it works with PHP, Python, JavaScript, or any other language.
It exists because of my experience building Neuron AI . When I added the streaming architecture to the framework, I connected our agents to the real-time servers every PHP developer already knows, and I spent months tuning them to carry something they weren’t designed for. I told the long version of that story on the Neuron AI blog, in Event Broadcasting vs. AI Agent Streaming . Here you’ll find the short one. I’ll start from the basics, because many of you are building your first agent right now and not all of this is obvious. Then we’ll go from the first docker run to an agent streaming its answer into a web page.
IQ-Stream already has libraries for the most used agentic frameworks like LangChain, Mastra, LlamaIndex, Neuron AI, and others: https://iq-stream.dev/#frameworks
Why an AI agent needs a server in the middle
A large language model (LLM) doesn’t produce its answer all at once. It writes it in small pieces called tokens, roughly a word each, at something like 50 to 100 tokens per second. Streaming means sending every piece to the browser as soon as it’s ready, so the user starts reading right away instead of staring at a spinner.
An agent is a program built around the model that can also do things. It reads a document, calls a tool that queries your database, waits for an external API, and only then writes the final answer. That can easily take a couple of minutes at least. The first thing everyone tries is running the agent inside the controller and writing the tokens into the HTTP response. It works for short answers. For long ones, the HTTP default timeout is a hard limit, or the idle timeout of your load balancer can cut the answer in half.
So the agent moves inside a background worker. This fixes the timeouts and creates a new problem. The worker has no browser attached. It produces tokens, and nobody is listening. You need a server in the middle, something the worker can send events to and the browser can stay connected to. The real question is: “which kind of server?”
Broadcasting servers were built for different traffic
Most of us pick the one we already use for notifications: Pusher, Laravel Reverb, Soketi, or Mercure. They’re good tools, and in development they work fine. The trouble is that they were designed for a different shape of traffic.
Think of an app that shows live football scores. When a team scores, your backend sends one small event, and the server delivers it to the ten thousand browsers following the match. This is called fan-out, one message reaching many receivers, and it’s the reason a broadcasting server exists. An agent produces the opposite: dozens of events per second, for seconds or minutes, with tool results that can weigh tens of kilobytes, all going to a single browser, the one of the person who asked.
Push the right column through a tool designed for the left one, and its assumptions turn against you. Hosted services count messages, and a single answer of a few thousand tokens becomes thousands of messages, counted twice: once when your worker publishes them, and once when they’re delivered. Self-hosted servers turn the same problem into CPU, because they spend a lot of work on every single event. That’s irrelevant for occasional notifications, and it becomes the bottleneck at dozens of events per second for every user. Their limits also show up in the middle of a run: Pusher caps each event at 10 KB, so the first time a tool returns the content of a file, the event is rejected and the chat freezes halfway through a sentence.
The part YOUR USERS notice first: Reconnection
Picture a user with two chats open. In the first one, the agent is writing a long report. The user switches to the second chat, and the browser closes the connection that was receiving the first answer. A minute later they come back. The agent is still working in its background job, but the page has no way to show what it wrote in the meantime. The same happens without any navigation: a laptop waking up, someone continuing the agent session on a phone.
Pusher, Reverb, Soketi, and Mercure with its in-memory transport keep no history, so the events sent while the browser was away are simply gone. The only way a broadcasting server can offer replay is to store every event of a channel for a retention period. That means keeping your users’ conversations, and whatever your tools pulled out of your database, in a log you have to protect and explain in your privacy policy. It’s also slow, because writing every event to disk costs much more than relaying it. In our benchmark, Mercure with its history enabled delivered 490 events per second, when the test was asking for about 4,300: https://iq-stream.dev/performance/
The part YOU notice first: Costs
Your users notice the frozen answers. You notice the invoice, usually a few weeks after launch, when it starts growing faster than your traffic.
To see why, follow the bytes. Cloud providers charge for the data that leaves their network toward the internet, which is called egress, while the data coming in is usually free. Every real-time message makes two trips: from your backend to the real-time server, and from the server to the browsers. In the football app the first trip is tiny, a few hundred bytes that the server turns into ten thousand deliveries, and the second one is the service’s job, covered by its plan. With an agent there’s no fan-out. Every token is published once and delivered once, to one browser, so the two trips weigh the same. With a hosted service, every byte of every answer crosses the internet twice: first as egress on your cloud bill, then again on the service’s bill when it reaches the browser.
Services that count messages multiply the problem. Pusher, for example, counts every message your backend publishes and every message it delivers, so one token seen by one browser is two messages, and a single answer of 4,000 tokens uses 8,000 messages of your daily quota. The bill grows with every word your agents write, and agents are getting more talkative, not less: reasoning models think out loud before answering, and tool calls stream their arguments piece by piece.
Hosting the broadcasting server yourself removes the message count, but the cost only changes form and becomes CPU. Reverb, Soketi, and Mercure do a lot of work for every single event, which doesn’t matter for an occasional notification and adds up fast at dozens of events per second for every user. In our benchmark, on the same CPU, Laravel Reverb spent about 240 microseconds per event, Mercure about 100, and Soketi about 70. In practice, a hundred answers streaming at the same time were enough to fill a whole CPU with Reverb, and a few hundred with Mercure or Soketi. You start paying for bigger servers long before you have many users.
What IQ-Stream does differently
IQ-Stream starts from a different idea: the stream. A stream is one answer, with a beginning and an end. Your backend creates it when the user sends a message, the worker writes events into it while the agent runs, and closes it when the answer is complete or has failed. The server keeps the events of a running stream in memory, numbered in order, and lets them go once the stream is over. There are no topics that live forever, no retention period, and no disk. Your database stays the record of the final conversation answers, as it already is.
Since the server knows where a stream starts, and keeps all of it while it runs, replay comes naturally. The browser connects with EventSource , the object every browser already has for Server-Sent Events. When the connection drops, EventSource reconnects by itself and sends the ID of the last event it received in the Last-Event-ID header. IQ-Stream sends everything after that point, then continues live. A browser that connects late receives the stream from its first event, and one that arrives after the end is told immediately, so it can load the final answer from your backend instead of waiting for nothing.
The server is written in Rust and compiles to a single binary with no runtime dependencies. Every release is also published as a Docker image for amd64 and arm64, signed, and with an SBOM (the list of every component it’s built from) for the day your security team asks. You configure everything with environment variables. With APP_KEY and APP_SECRET alone it serves one application, and if you have several, it can read their keys from Redis, PostgreSQL, or MySQL. The streams themselves always live in memory, so the server doesn’t need any storage to do its job.
Around that core you’ll find what you need the day you go to production: HTTPS handled by the server itself or by your reverse proxy, HTTP/2, gzip compression of the events (in our measurements a stream of AG-UI events shrinks to about 15% of its size), heartbeats that stop proxies from closing a connection while a slow tool runs, a health check for your load balancer, stats in Prometheus format, and a graceful shutdown that lets running answers finish before the process exits. The bench folder contains the whole benchmark against Mercure, Reverb, and Soketi. The docs folder describes the wire protocol and exactly what a browser can rely on, in case you want to write a client for a language we don’t cover yet.
All you need is Docker. Create a .env file with a name for your app and a secret of at least 32 bytes:
echo "APP_KEY=my-app" > . env
echo "APP_SECRET= $(openssl rand -hex 32) " >> . env
Start the server and check that it answers:
docker run -d --name iq-stream --env-file . env -p 8080:8080 ghcr.io/iq-stream/iq-stream:1
curl http://localhost:8080/healthz
# {"status":"ok"}
To use a stream you need two tokens. Your backend signs a pub token that allows publishing into one specific stream, and keeps it for itself. Then it signs a sub token that allows reading that stream, and gives it to the browser, which can’t use it to publish anything. A token is just a small JSON payload with the app key, the stream ID, and an expiry time, signed with your secret. It’s simple enough to do in the shell:
set -a; source . env ; set +a
b64url () { openssl base64 -A | tr '+/' '-_' | tr -d '=' ; }
token () { # token <pub|sub> <stream id>
body=$( printf '{"app_key":"%s","stream":"%s","exp":%s}' " $APP_KEY " " $2 " " $(($(date +%s) + 3600))" | b64url)
echo " $body . $(printf '%s.%s' " $1 " " $body " | openssl dgst -sha256 -hmac " $APP_SECRET " -binary | b64url) "
}
STREAM=Q2hhdC1zdHJlYW0tMDAwMQ
PUB=$(token pub $STREAM ) SUB=$(token sub $STREAM )
Now subscribe to the stream, playing the part of the browser:
curl -N "http://localhost:8080/ $STREAM ?token= $SUB " &
Then publish an answer, playing the part of the worker:
printf '{"data":"Hello"}\n{"data":" world"}\n{"close":"end"}\n' |
curl -X POST -H "Authorization: Bearer $PUB " -H 'Content-Type: application/x-ndjson' \
--data-binary @- "http://localhost:8080/ $STREAM "
The subscriber receives:
retry: 2000
id: 1
data: Hello
id: 2
data: world
id: closed
event: iq:end
data: {"lastEventId":2}
Each line you publish is one event, and the last line closes the stream. The server numbers every event, and that number is what the br

[truncated]

## Original Extract

IQ-Stream 1.0 is on GitHub: a Rust server that streams AI agent answers from your backend to the browser over Server-Sent Events, and resumes exactly where a dropped connection stopped.

IQ-Stream is a streaming server built for carrying the AI Agent response from your application backend to your users’ browsers, in real time. I built this server following my experience creating and maintaining Neuron AI, the agentic framework of the PHP ecosystem. As many developers initially do, I started using broadcasting services to transport the agent response to the user browser. Quickly I realized that they are the wrong tool for this problem. They are designed for something like notifications, that means receiving a few small events one at a time, and fan-out to a lot of subscribers. But the agent response is basically the opposite. A dense stream of events sent to one browser. Broadcasting servers also limit the size and the rate of messages that are incompatible with the agent response use case. I also implemented the RedisChannel in Neuron AI, that uses Redis Stream. But Redis gives you the buffer not the delivery to the browser. You still have to write and host the relay, and on long answers (an agent usually runs for a couple of minutes) the relay is the painful part: it forces you to consume the stream on an HTTP request, but it's precisely because of its limitations that agents run in background processes. My bet is to put the buffer and the relay in the same process, so a token goes from worker to IQ-Stream to browser and nothing else. The server keeps the full stream in memory so it can serve the publisher and the browser at high speed and concurrency (up to 3,500 concurrent streams on one vCPU). My experience building the Neuron framework suggests to me that it’s not worth it to persist the stream on the disk or a database. Once the stream ends, the agent writes the final answer in its chat history. So IQ-Stream just keeps the stream in memory and lets it go entirely when the publisher ends. Writing the stream to disk just completely destroys the efficiency. Here is the Github repository: https://github.com/iq-stream/iq-stream 3500 concurrent streams and 148,000 events/s on one vCPU in plain http. With HTTPS it goes to about 1200 concurrent streams.
Inside the repo you can find the "bench" directory that contains a benchmark scenario so you can test the IQ-stream numbers yourself. The server also start with gzip compression on by default that cuts your egress traffic costs up to 85% with almost no impact on performance. It's released under BSL license, free for one production instance, and becomes AGPL after four years. We offer a managed cloud or we provide a licence to run it on multiple machines for high availability and scaling. Here is the article that describes this release in greater detail: https://iq-stream.dev/blog/iq-stream-1-0-release/ My question is: do token streams really need to be durable, or is surviving a reconnect enough? What does your experience building agentic applications suggest?

GitHub
Get started for free Blog / 1 December 2026 · 20 min read
IQ-Stream 1.0: Open Source Streaming Server for AI Agent Responses
IQ-Stream 1.0 is on GitHub, and from today you can run it on your own infrastructure: github.com/iq-stream/iq-stream .
IQ-Stream is a server that does one job. It carries the answer of an AI agent from your application backend to your users’ browsers while the model is still writing it, using Server-Sent Events, a standard every browser already supports. If the connection drops in the middle of an answer, the browser reconnects and continues from the exact event where it stopped, without missing or repeating anything. It’s written in Rust, it ships as a single binary and as a Docker image, and your backend talks to it with HTTP/HTTPS, so it works with PHP, Python, JavaScript, or any other language.
It exists because of my experience building Neuron AI . When I added the streaming architecture to the framework, I connected our agents to the real-time servers every PHP developer already knows, and I spent months tuning them to carry something they weren’t designed for. I told the long version of that story on the Neuron AI blog, in Event Broadcasting vs. AI Agent Streaming . Here you’ll find the short one. I’ll start from the basics, because many of you are building your first agent right now and not all of this is obvious. Then we’ll go from the first docker run to an agent streaming its answer into a web page.
IQ-Stream already has libraries for the most used agentic frameworks like LangChain, Mastra, LlamaIndex, Neuron AI, and others: https://iq-stream.dev/#frameworks
Why an AI agent needs a server in the middle
A large language model (LLM) doesn’t produce its answer all at once. It writes it in small pieces called tokens, roughly a word each, at something like 50 to 100 tokens per second. Streaming means sending every piece to the browser as soon as it’s ready, so the user starts reading right away instead of staring at a spinner.
An agent is a program built around the model that can also do things. It reads a document, calls a tool that queries your database, waits for an external API, and only then writes the final answer. That can easily take a couple of minutes at least. The first thing everyone tries is running the agent inside the controller and writing the tokens into the HTTP response. It works for short answers. For long ones, the HTTP default timeout is a hard limit, or the idle timeout of your load balancer can cut the answer in half.
So the agent moves inside a background worker. This fixes the timeouts and creates a new problem. The worker has no browser attached. It produces tokens, and nobody is listening. You need a server in the middle, something the worker can send events to and the browser can stay connected to. The real question is: “which kind of server?”
Broadcasting servers were built for different traffic
Most of us pick the one we already use for notifications: Pusher, Laravel Reverb, Soketi, or Mercure. They’re good tools, and in development they work fine. The trouble is that they were designed for a different shape of traffic.
Think of an app that shows live football scores. When a team scores, your backend sends one small event, and the server delivers it to the ten thousand browsers following the match. This is called fan-out, one message reaching many receivers, and it’s the reason a broadcasting server exists. An agent produces the opposite: dozens of events per second, for seconds or minutes, with tool results that can weigh tens of kilobytes, all going to a single browser, the one of the person who asked.
Push the right column through a tool designed for the left one, and its assumptions turn against you. Hosted services count messages, and a single answer of a few thousand tokens becomes thousands of messages, counted twice: once when your worker publishes them, and once when they’re delivered. Self-hosted servers turn the same problem into CPU, because they spend a lot of work on every single event. That’s irrelevant for occasional notifications, and it becomes the bottleneck at dozens of events per second for every user. Their limits also show up in the middle of a run: Pusher caps each event at 10 KB, so the first time a tool returns the content of a file, the event is rejected and the chat freezes halfway through a sentence.
The part YOUR USERS notice first: Reconnection
Picture a user with two chats open. In the first one, the agent is writing a long report. The user switches to the second chat, and the browser closes the connection that was receiving the first answer. A minute later they come back. The agent is still working in its background job, but the page has no way to show what it wrote in the meantime. The same happens without any navigation: a laptop waking up, someone continuing the agent session on a phone.
Pusher, Reverb, Soketi, and Mercure with its in-memory transport keep no history, so the events sent while the browser was away are simply gone. The only way a broadcasting server can offer replay is to store every event of a channel for a retention period. That means keeping your users’ conversations, and whatever your tools pulled out of your database, in a log you have to protect and explain in your privacy policy. It’s also slow, because writing every event to disk costs much more than relaying it. In our benchmark, Mercure with its history enabled delivered 490 events per second, when the test was asking for about 4,300: https://iq-stream.dev/performance/
The part YOU notice first: Costs
Your users notice the frozen answers. You notice the invoice, usually a few weeks after launch, when it starts growing faster than your traffic.
To see why, follow the bytes. Cloud providers charge for the data that leaves their network toward the internet, which is called egress, while the data coming in is usually free. Every real-time message makes two trips: from your backend to the real-time server, and from the server to the browsers. In the football app the first trip is tiny, a few hundred bytes that the server turns into ten thousand deliveries, and the second one is the service’s job, covered by its plan. With an agent there’s no fan-out. Every token is published once and delivered once, to one browser, so the two trips weigh the same. With a hosted service, every byte of every answer crosses the internet twice: first as egress on your cloud bill, then again on the service’s bill when it reaches the browser.
Services that count messages multiply the problem. Pusher, for example, counts every message your backend publishes and every message it delivers, so one token seen by one browser is two messages, and a single answer of 4,000 tokens uses 8,000 messages of your daily quota. The bill grows with every word your agents write, and agents are getting more talkative, not less: reasoning models think out loud before answering, and tool calls stream their arguments piece by piece.
Hosting the broadcasting server yourself removes the message count, but the cost only changes form and becomes CPU. Reverb, Soketi, and Mercure do a lot of work for every single event, which doesn’t matter for an occasional notification and adds up fast at dozens of events per second for every user. In our benchmark, on the same CPU, Laravel Reverb spent about 240 microseconds per event, Mercure about 100, and Soketi about 70. In practice, a hundred answers streaming at the same time were enough to fill a whole CPU with Reverb, and a few hundred with Mercure or Soketi. You start paying for bigger servers long before you have many users.
What IQ-Stream does differently
IQ-Stream starts from a different idea: the stream. A stream is one answer, with a beginning and an end. Your backend creates it when the user sends a message, the worker writes events into it while the agent runs, and closes it when the answer is complete or has failed. The server keeps the events of a running stream in memory, numbered in order, and lets them go once the stream is over. There are no topics that live forever, no retention period, and no disk. Your database stays the record of the final conversation answers, as it already is.
Since the server knows where a stream starts, and keeps all of it while it runs, replay comes naturally. The browser connects with EventSource , the object every browser already has for Server-Sent Events. When the connection drops, EventSource reconnects by itself and sends the ID of the last event it received in the Last-Event-ID header. IQ-Stream sends everything after that point, then continues live. A browser that connects late receives the stream from its first event, and one that arrives after the end is told immediately, so it can load the final answer from your backend instead of waiting for nothing.
The server is written in Rust and compiles to a single binary with no runtime dependencies. Every release is also published as a Docker image for amd64 and arm64, signed, and with an SBOM (the list of every component it’s built from) for the day your security team asks. You configure everything with environment variables. With APP_KEY and APP_SECRET alone it serves one application, and if you have several, it can read their keys from Redis, PostgreSQL, or MySQL. The streams themselves always live in memory, so the server doesn’t need any storage to do its job.
Around that core you’ll find what you need the day you go to production: HTTPS handled by the server itself or by your reverse proxy, HTTP/2, gzip compression of the events (in our measurements a stream of AG-UI events shrinks to about 15% of its size), heartbeats that stop proxies from closing a connection while a slow tool runs, a health check for your load balancer, stats in Prometheus format, and a graceful shutdown that lets running answers finish before the process exits. The bench folder contains the whole benchmark against Mercure, Reverb, and Soketi. The docs folder describes the wire protocol and exactly what a browser can rely on, in case you want to write a client for a language we don’t cover yet.
All you need is Docker. Create a .env file with a name for your app and a secret of at least 32 bytes:
echo "APP_KEY=my-app" > . env
echo "APP_SECRET= $(openssl rand -hex 32) " >> . env
Start the server and check that it answers:
docker run -d --name iq-stream --env-file . env -p 8080:8080 ghcr.io/iq-stream/iq-stream:1
curl http://localhost:8080/healthz
# {"status":"ok"}
To use a stream you need two tokens. Your backend signs a pub token that allows publishing into one specific stream, and keeps it for itself. Then it signs a sub token that allows reading that stream, and gives it to the browser, which can’t use it to publish anything. A token is just a small JSON payload with the app key, the stream ID, and an expiry time, signed with your secret. It’s simple enough to do in the shell:
set -a; source . env ; set +a
b64url () { openssl base64 -A | tr '+/' '-_' | tr -d '=' ; }
token () { # token <pub|sub> <stream id>
body=$( printf '{"app_key":"%s","stream":"%s","exp":%s}' " $APP_KEY " " $2 " " $(($(date +%s) + 3600))" | b64url)
echo " $body . $(printf '%s.%s' " $1 " " $body " | openssl dgst -sha256 -hmac " $APP_SECRET " -binary | b64url) "
}
STREAM=Q2hhdC1zdHJlYW0tMDAwMQ
PUB=$(token pub $STREAM ) SUB=$(token sub $STREAM )
Now subscribe to the stream, playing the part of the browser:
curl -N "http://localhost:8080/ $STREAM ?token= $SUB " &
Then publish an answer, playing the part of the worker:
printf '{"data":"Hello"}\n{"data":" world"}\n{"close":"end"}\n' |
curl -X POST -H "Authorization: Bearer $PUB " -H 'Content-Type: application/x-ndjson' \
--data-binary @- "http://localhost:8080/ $STREAM "
The subscriber receives:
retry: 2000
id: 1
data: Hello
id: 2
data: world
id: closed
event: iq:end
data: {"lastEventId":2}
Each line you publish is one event, and the last line closes the stream. The server numbers every event, and that number is what the br

[truncated]
