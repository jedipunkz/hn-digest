---
source: "https://llcrawler.com/reports/2026-11"
hn_url: "https://news.ycombinator.com/item?id=50780460"
title: "Checking if \"GPTBot\" and \"ClaudeBot\" requests come from OpenAI and Anthropic"
article_title: "Real and Fake Crawler Traffic, November 2026 | LLCrawler"
image: "https://llcrawler.com/icon.png"
author: "sofyt"
captured_at: "2026-12-06T03:42:36Z"
capture_tool: "hn-digest"
hn_id: 50780460
score: 1
comments: 0
posted_at: "2026-12-06T03:01:01Z"
tags:
  - hacker-news
---

# Checking if "GPTBot" and "ClaudeBot" requests come from OpenAI and Anthropic

- HN: [50780460](https://news.ycombinator.com/item?id=50780460)
- Source: [llcrawler.com](https://llcrawler.com/reports/2026-11)
- Score: 1
- Comments: 0
- Posted: 2026-12-06T03:01:01Z

## Translation

Title: Checking if "GPTBot" and "ClaudeBot" requests come from OpenAI and Anthropic
Article title: Real and Fake Crawler Traffic, November 2026 | LLCrawler
Description: November 2026: 5,543 requests claimed to be a known crawler. 1,443 came from the company named, 1,952 did not. From our own logs.

Article text:
Log in
Sign up
|
EN
/
ES
Monthly report
Real and fake crawler traffic: November 2026
We log every request to the sites we run. When a request says it is GPTBot, ClaudeBot, Googlebot or another known crawler, we check whether its address belongs to that company. This is what we saw.
5,543 requests said they were a known crawler
We check each address against the ranges the company publishes, or with a reverse and forward DNS lookup. We record the answer at the time, because addresses change hands and this cannot be checked later.
A separate signal, by behaviour: 3,274 of these requests (59%) asked for things a crawler never asks for, like /.env or /.git/config. The two signals are independent and we do not add them up.
Crawlers with at least 20 requests in the month. Percentages are of each crawler's own requests.
96 addresses used a crawler's name that was not theirs. The networks they sit in, by number of addresses. A network is where a machine is rented, not who runs it.
GOOGLE-CLOUD-PLATFORM
IPs: 95 · names: 13
81 of those addresses used three or more different crawler names. One used 10.
The most requested paths among requests that used a crawler's name while probing. Only paths asked for by several addresses.
Every request is logged by our web server. A request that names a known AI or search crawler in its user agent is checked once per address: first against the IP ranges the company publishes, then with a reverse DNS lookup confirmed by a forward lookup. We keep the evidence each verdict rests on. Visitor addresses are never stored; only crawler and scanner addresses are.
What this is and what it is not
This comes from 4 small sites we run, 30 of 30 days of data, 110,042 requests in total (75% of them from scanners). It is what reaches us, not a sample of the internet. Busier sites will see different numbers.
Figures frozen on 2026-12-06 (classifier v4). They are not edited after publication.
Free tool that scores any website on how visible it is to ChatGPT, Claude, Perplexity and other AI search engines.
Johan Alvarado is a software engineer with 10+ years of experience shipping SaaS products. We built this after running manual audits on hundreds of sites — based on our research, each check maps to a public specification: the llms.txt proposal , Schema.org , and Google's E-E-A-T quality guidelines .

## Original Extract

November 2026: 5,543 requests claimed to be a known crawler. 1,443 came from the company named, 1,952 did not. From our own logs.

Log in
Sign up
|
EN
/
ES
Monthly report
Real and fake crawler traffic: November 2026
We log every request to the sites we run. When a request says it is GPTBot, ClaudeBot, Googlebot or another known crawler, we check whether its address belongs to that company. This is what we saw.
5,543 requests said they were a known crawler
We check each address against the ranges the company publishes, or with a reverse and forward DNS lookup. We record the answer at the time, because addresses change hands and this cannot be checked later.
A separate signal, by behaviour: 3,274 of these requests (59%) asked for things a crawler never asks for, like /.env or /.git/config. The two signals are independent and we do not add them up.
Crawlers with at least 20 requests in the month. Percentages are of each crawler's own requests.
96 addresses used a crawler's name that was not theirs. The networks they sit in, by number of addresses. A network is where a machine is rented, not who runs it.
GOOGLE-CLOUD-PLATFORM
IPs: 95 · names: 13
81 of those addresses used three or more different crawler names. One used 10.
The most requested paths among requests that used a crawler's name while probing. Only paths asked for by several addresses.
Every request is logged by our web server. A request that names a known AI or search crawler in its user agent is checked once per address: first against the IP ranges the company publishes, then with a reverse DNS lookup confirmed by a forward lookup. We keep the evidence each verdict rests on. Visitor addresses are never stored; only crawler and scanner addresses are.
What this is and what it is not
This comes from 4 small sites we run, 30 of 30 days of data, 110,042 requests in total (75% of them from scanners). It is what reaches us, not a sample of the internet. Busier sites will see different numbers.
Figures frozen on 2026-12-06 (classifier v4). They are not edited after publication.
Free tool that scores any website on how visible it is to ChatGPT, Claude, Perplexity and other AI search engines.
Johan Alvarado is a software engineer with 10+ years of experience shipping SaaS products. We built this after running manual audits on hundreds of sites — based on our research, each check maps to a public specification: the llms.txt proposal , Schema.org , and Google's E-E-A-T quality guidelines .
