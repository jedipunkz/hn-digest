---
source: "https://lmwarden.com/leanprompt/audits/"
hn_url: "https://news.ycombinator.com/item?id=50682866"
title: "Show HN: We audited 32 open-source apps; 26 pay for LLM tokens they don't need"
article_title: "Audits | leanprompt"
image: "https://lmwarden.com/leanprompt/assets/og-image.png"
author: "ingvarp"
captured_at: "2026-11-28T23:34:10Z"
capture_tool: "hn-digest"
hn_id: 50682866
score: 1
comments: 0
posted_at: "2026-11-28T22:36:44Z"
tags:
  - hacker-news
---

# Show HN: We audited 32 open-source apps; 26 pay for LLM tokens they don't need

- HN: [50682866](https://news.ycombinator.com/item?id=50682866)
- Source: [lmwarden.com](https://lmwarden.com/leanprompt/audits/)
- Score: 1
- Comments: 0
- Posted: 2026-11-28T22:36:44Z

## Translation

Title: Show HN: We audited 32 open-source apps; 26 pay for LLM tokens they don't need
Article title: Audits | leanprompt
Description: Audits of public repositories: what each app’s LLM calls get wrong and what it costs, estimated from the code, dated, with the maintainers’ response.
HN text: Hi HN. We build LM Warden, a self-hosted LLM gateway, so we spend our days looking at what apps actually send to model APIs. We see same mistakes popping up over and over again; everywhere in github projects with thousands of stars and in small vibecoded apps. We classified them and wrote down as rules and turned them into leanprompt - a skill + scripts that your agent use to code review projects that call external llm providers. Then we ran it on public repositories: 32 apps so far, among them NextChat (89k stars), MiroFish (87k), OpenMontage (84k), screenshot-to-code (81k), learn-claude-code (81k), AnythingLLM (69k), LightRAG (41k), GPT Researcher (31k), DeepWiki-Open (18k) and ChatGPTBox (11k). Every one had at least one problem in how it calls an LLM. In 26 the problem costs tokens. What we keep finding: The cache never hits, Cut-off answers, Retries of the same failure, Oversized prompts, Retired models. Our audits estimate tokens per 1000 calls from the code, not measurements.
Weighted by stars, fixing what we found saves about $4 per 1,000 calls at Claude Sonnet-class prices. We don't know how many calls these apps make; nobody publishes that. If all installs of these apps together make a billion calls a month, which is not much when the biggest of them have 30k to 90k stars, that is about $4M a month at Sonnet-class prices, or about $300k a month on the cheapest models. leanprompt is free and open-source (Apache-2.0)

Article text:
Skip to content
LM Warden
/
leanprompt
Menu
How it works
GitHub Code
Install
leanprompt
28 reported to the maintainers
1 already planned by the maintainers
What a leanprompt audit finds in public repositories. Each audit names the commit and the leanprompt version it ran on, and links the maintainers’ issue and response. The figures are estimates from reading the code, not measurements.
We tell the maintainers before an audit is published. Where a repository has no public channel for it, the audit page says so. Corrections and takedown: email info@podwarden.com or open an issue .
No chapter marks its prompt for caching, so each agent turn is billed in full
PROMPT Whole growing conversation, resent every turn PROVIDER CACHE No cache_control mark anywhere in the repository YOU PAY about 7.7M tokens per 1,000 loop calls at full price Nothing is marked, so nothing is read from the cache The mistake: Cache never hits APP learn-claude-code PROMPT Whole growing conversation, resent every turn PROVIDER CACHE No cache_control mark anywhere in the repository YOU PAY about 7.7M tokens per 1,000 loop calls at full price Nothing is marked, so nothing is read from the cache The mistake: Cache never hits APP learn-claude-code PROMPT Whole growing conversation, resent every turn PROVIDER CACHE No cache_control mark anywhere in the repository Nothing is marked, so nothing is read from the cache YOU PAY about 7.7M tokens per 1,000 loop calls at full price
Cache never hits Reported
A step-by-step teaching build of a Claude-Code-style agent: 17 chapters with tests, in three languages, and an active maintainer team.
≈ 7,700,000 tokens per 1,000 calls, prompt tokens the cache could have served, on the default Claude model estimate
shareAI-lab/learn-claude-code ★ 81k GitHub stars · 2026-11-27
The default model probably never uses its prompt cache
PROMPT Chat on the default model, alibaba/ qwen3.6-plus PROVIDER CACHE Probably none: no cache mark, gateway caching not set YOU PAY about 8M prompt tokens per 1,000 calls, if never cached The default model's chats probably never use the cache The mistake: Cache never hits APP better-chatbot PROMPT Chat on the default model, alibaba/ qwen3.6-plus PROVIDER CACHE Probably none: no cache mark, gateway caching not set YOU PAY about 8M prompt tokens per 1,000 calls, if never cached The default model's chats probably never use the cache The mistake: Cache never hits APP better-chatbot PROMPT Chat on the default model, alibaba/qwen3.6-plus PROVIDER CACHE Probably none: no cache mark, gateway caching not set The default model's chats probably never use the cache YOU PAY about 8M prompt tokens per 1,000 calls, if never cached
Cache never hits Reported
A chat app whose 2.0 code already takes caching seriously, with Anthropic cache marks and a stable system prompt.
≈ 8,000,000 tokens per 1,000 calls, for default-model chats, if the gateway does not cache them estimate
keinsaasforever/better-chatbot ★ 1.2k GitHub stars · 2026-11-27
Pays to write the same wiki pages again every night
INPUT Every .md file under raw/, changed or not MODEL CALLS A full ingest call for each file, every night Files that did not change are ingested again The mistake: Runs again every night SCHEDULED JOB Documented nightly job: tools/ingest.py INPUT Every .md file under raw/, changed or not MODEL CALLS A full ingest call for each file, every night Files that did not change are ingested again The mistake: Runs again every night SCHEDULED JOB Documented nightly job: tools/ingest.py INPUT Every .md file under raw/, changed or not MODEL CALLS A full ingest call for each file, every night Files that did not change are ingested again
Runs again every night Reported
A wiki builder used mainly as a coding agent; its optional Python scripts share one small, tidy LLM helper.
≈ 2,000,000 tokens per 1,000 calls, if the documented nightly job ingests files that did not change estimate
SamurAIGPT/llm-wiki-agent ★ 3.7k GitHub stars · 2026-11-27
A gateway that keeps your cache marks, then bills cached tokens at full price
CALL Request with a cached part of the prompt USAGE REPORTED Input includes cache reads and cache writes PRICE APPLIED Charged at the full input price Cache reads are billed like fresh input The mistake: Cache billed at full price APP a1o-platform CALL Request with a cached part of the prompt USAGE REPORTED Input includes cache reads and cache writes PRICE APPLIED Charged at the full input price Cache reads are billed like fresh input The mistake: Cache billed at full price APP a1o-platform CALL Request with a cached part of the prompt USAGE REPORTED Input includes cache reads and cache writes PRICE APPLIED Charged at the full input price Cache reads are billed like fresh input
Cache billed at full price No public channel to report
A self-hosted gateway that passes native requests through byte for byte and reads every provider's usage correctly, derived from One API.
≈ 1,200,000 tokens per 1,000 calls, billed uncached on Studio's agent legs to Claude, which carry no cache mark (call mix assumed) estimate
infinmalum/a1o-platform ★ 2 GitHub stars · 2026-11-27
Every item's prompt carries the seller's whole rating and listing history
PROMPT CARRIES The seller's whole rating list and whole listing list YOU PAY about 3.5M prompt tokens per 1,000 items The seller's complete history rides on every item The mistake: Oversized prompt SMALL ASK Judge one second-hand item PROMPT CARRIES The seller's whole rating list and whole listing list The seller's complete history rides on every item YOU PAY about 3.5M prompt tokens per 1,000 items The mistake: Oversized prompt SMALL ASK Judge one second-hand item PROMPT CARRIES The seller's whole rating list and whole listing list The seller's complete history rides on every item YOU PAY about 3.5M prompt tokens per 1,000 items
Oversized prompt Reported
A second-hand listing monitor that scrapes with a browser and analyses each item with a multimodal model, caching the seller profile it scrapes.
≈ 3,500,000 tokens per 1,000 calls, prompt tokens for the seller's whole rating and listing lists, sent again for each item estimate
Usagi-org/ai-goofish-monitor ★ 21.1k GitHub stars · 2026-11-28
Changing documents come before the chat history, so the cache cannot reuse it
PROMPT Document chunks first, then the chat history PROVIDER CACHE Chunks change every question: history cannot match YOU PAY about 1.2M tokens per 1,000 calls not cached Changing documents sit before the history The mistake: Cache never hits APP anything-llm PROMPT Document chunks first, then the chat history PROVIDER CACHE Chunks change every question: history cannot match YOU PAY about 1.2M tokens per 1,000 calls not cached Changing documents sit before the history The mistake: Cache never hits APP anything-llm PROMPT Document chunks first, then the chat history PROVIDER CACHE Chunks change every question: history cannot match Changing documents sit before the history YOU PAY about 1.2M tokens per 1,000 calls not cached
Cache never hits Already planned by the maintainers
An all-in-one AI app with 40 chat providers, whose maintainers already describe the fix in their own issue.
≈ 1,200,000 tokens per 1,000 calls, for chat history the cache could have served estimate
Mintplex-Labs/anything-llm ★ 68.7k GitHub stars · 2026-11-26
A cut-off web page is saved as finished
REQUEST Output limit: 50,000 tokens REPLY Cut off at the limit THEN Cut-off page saved and shown as finished Nothing reads why the turn stopped The mistake: Cut-off answer APP screenshot-to-code REQUEST Output limit: 50,000 tokens REPLY Cut off at the limit THEN Cut-off page saved and shown as finished Nothing reads why the turn stopped The mistake: Cut-off answer APP screenshot-to-code REQUEST Output limit: 50,000 tokens REPLY Cut off at the limit THEN Cut-off page saved and shown as finished Nothing reads why the turn stopped
Cut-off answer Reported
Turns screenshots and recordings into code with OpenAI, Anthropic and Gemini models, and stops any single generation at a $3 spend ceiling.
≈ 900,000 tokens per 1,000 calls, output and prompt tokens spent when a turn hits the output limit and is retried estimate
abi/screenshot-to-code ★ 81.5k GitHub stars · 2026-11-27
OpenAI-compatible answers cut off at the token limit are saved as if complete
REQUEST Output limit: 2,000 tokens by default REPLY Cut off at the limit THEN Saved to history as a finished answer Any finish reason counts as finished The mistake: Cut-off answer APP chatGPTBox REQUEST Output limit: 2,000 tokens by default REPLY Cut off at the limit THEN Saved to history as a finished answer Any finish reason counts as finished The mistake: Cut-off answer APP chatGPTBox REQUEST Output limit: 2,000 tokens by default REPLY Cut off at the limit THEN Saved to history as a finished answer Any finish reason counts as finished
Cut-off answer Reported
A browser extension that streams answers from 15+ providers and already flags cut-off Claude replies.
≈ 100,000 tokens per 1,000 calls, for answers cut off at the 2,000-token default and asked again estimate
ChatGPTBox-dev/chatGPTBox ★ 10.8k GitHub stars · 2026-11-27
The same empty, cut-off request is sent up to ten times, unchanged
REQUEST Completion request to a reasoning model REPLY Empty answer: the output limit is usually used up THEN Sent again, unchanged up to 10 times Same request, same failure, every attempt billed The mistake: Retry loop APP gpt-researcher REQUEST Completion request to a reasoning model REPLY Empty answer: the output limit is usually used up THEN Sent again, unchanged up to 10 times Same request, same failure, every attempt billed The mistake: Retry loop APP gpt-researcher REQUEST Completion request to a reasoning model REPLY Empty answer: the output limit is usually used up THEN Sent again, unchanged up to 10 times Same request, same failure, every attempt billed
Retry loop Reported
A research agent that already meters every attempt and keeps a standard report to three calls.
≈ 660,000 tokens per 1,000 calls, for empty, cut-off answers asked for again unchanged estimate
assafelovic/gpt-researcher ★ 31k GitHub stars · 2026-11-26
The admin page's max tokens setting does nothing on the default model
REQUEST Request sent without max tokens or temperature RESULT Answer has no output limit Saved values are ignored on the default model The mistake: Setting that does nothing SETTING Admin page: OpenAI max tokens REQUEST Request sent without max tokens or temperature Saved values are ignored on the default model RESULT Answer has no output limit The mistake: Setting that does nothing SETTING Admin page: OpenAI max tokens REQUEST Request sent without max tokens or temperature Saved values are ignored on the default model RESULT Answer has no output limit
Setting that does nothing Reported
A RAG sample on Azure OpenAI with two orchestrators, clean provider registries and a reasoning panel.
≈ 250,000 tokens per 1,000 calls, if a lower reasoning effort saves about 500 tokens per answer estimate
Azure-Samples/chat-with-your-data-solution-accelerator ★ 1.2k GitHub stars · 2026-11-27
The current time leads every GPT prompt, so the prompt cache cannot match
PROMPT System prompt starts with the time, to the second PROVIDER CACHE First line differs on every call: nothing reused YOU PAY about 360,000 uncached tokens per 1,000 calls The current time leads, so the start never repeats The mistake: Cache never hits APP NextChat PROMPT System prompt starts with the time, to the second PROVIDER CACHE First line differs on every call: nothing reused YOU PAY about 360,000 uncached tokens per 1,000 calls The current time leads, so the start never repeats The mistake: Cache never hits APP NextChat PROMPT System prompt starts with the time, to the second PROVIDER CACHE First line differs on every call: nothing reused The current time leads, so the start never repeats YOU PAY about 360,000 uncached tokens per 1,000 calls
Cache never hits Repor

[truncated]

## Original Extract

Audits of public repositories: what each app’s LLM calls get wrong and what it costs, estimated from the code, dated, with the maintainers’ response.

Hi HN. We build LM Warden, a self-hosted LLM gateway, so we spend our days looking at what apps actually send to model APIs. We see same mistakes popping up over and over again; everywhere in github projects with thousands of stars and in small vibecoded apps. We classified them and wrote down as rules and turned them into leanprompt - a skill + scripts that your agent use to code review projects that call external llm providers. Then we ran it on public repositories: 32 apps so far, among them NextChat (89k stars), MiroFish (87k), OpenMontage (84k), screenshot-to-code (81k), learn-claude-code (81k), AnythingLLM (69k), LightRAG (41k), GPT Researcher (31k), DeepWiki-Open (18k) and ChatGPTBox (11k). Every one had at least one problem in how it calls an LLM. In 26 the problem costs tokens. What we keep finding: The cache never hits, Cut-off answers, Retries of the same failure, Oversized prompts, Retired models. Our audits estimate tokens per 1000 calls from the code, not measurements.
Weighted by stars, fixing what we found saves about $4 per 1,000 calls at Claude Sonnet-class prices. We don't know how many calls these apps make; nobody publishes that. If all installs of these apps together make a billion calls a month, which is not much when the biggest of them have 30k to 90k stars, that is about $4M a month at Sonnet-class prices, or about $300k a month on the cheapest models. leanprompt is free and open-source (Apache-2.0)

Skip to content
LM Warden
/
leanprompt
Menu
How it works
GitHub Code
Install
leanprompt
28 reported to the maintainers
1 already planned by the maintainers
What a leanprompt audit finds in public repositories. Each audit names the commit and the leanprompt version it ran on, and links the maintainers’ issue and response. The figures are estimates from reading the code, not measurements.
We tell the maintainers before an audit is published. Where a repository has no public channel for it, the audit page says so. Corrections and takedown: email info@podwarden.com or open an issue .
No chapter marks its prompt for caching, so each agent turn is billed in full
PROMPT Whole growing conversation, resent every turn PROVIDER CACHE No cache_control mark anywhere in the repository YOU PAY about 7.7M tokens per 1,000 loop calls at full price Nothing is marked, so nothing is read from the cache The mistake: Cache never hits APP learn-claude-code PROMPT Whole growing conversation, resent every turn PROVIDER CACHE No cache_control mark anywhere in the repository YOU PAY about 7.7M tokens per 1,000 loop calls at full price Nothing is marked, so nothing is read from the cache The mistake: Cache never hits APP learn-claude-code PROMPT Whole growing conversation, resent every turn PROVIDER CACHE No cache_control mark anywhere in the repository Nothing is marked, so nothing is read from the cache YOU PAY about 7.7M tokens per 1,000 loop calls at full price
Cache never hits Reported
A step-by-step teaching build of a Claude-Code-style agent: 17 chapters with tests, in three languages, and an active maintainer team.
≈ 7,700,000 tokens per 1,000 calls, prompt tokens the cache could have served, on the default Claude model estimate
shareAI-lab/learn-claude-code ★ 81k GitHub stars · 2026-11-27
The default model probably never uses its prompt cache
PROMPT Chat on the default model, alibaba/ qwen3.6-plus PROVIDER CACHE Probably none: no cache mark, gateway caching not set YOU PAY about 8M prompt tokens per 1,000 calls, if never cached The default model's chats probably never use the cache The mistake: Cache never hits APP better-chatbot PROMPT Chat on the default model, alibaba/ qwen3.6-plus PROVIDER CACHE Probably none: no cache mark, gateway caching not set YOU PAY about 8M prompt tokens per 1,000 calls, if never cached The default model's chats probably never use the cache The mistake: Cache never hits APP better-chatbot PROMPT Chat on the default model, alibaba/qwen3.6-plus PROVIDER CACHE Probably none: no cache mark, gateway caching not set The default model's chats probably never use the cache YOU PAY about 8M prompt tokens per 1,000 calls, if never cached
Cache never hits Reported
A chat app whose 2.0 code already takes caching seriously, with Anthropic cache marks and a stable system prompt.
≈ 8,000,000 tokens per 1,000 calls, for default-model chats, if the gateway does not cache them estimate
keinsaasforever/better-chatbot ★ 1.2k GitHub stars · 2026-11-27
Pays to write the same wiki pages again every night
INPUT Every .md file under raw/, changed or not MODEL CALLS A full ingest call for each file, every night Files that did not change are ingested again The mistake: Runs again every night SCHEDULED JOB Documented nightly job: tools/ingest.py INPUT Every .md file under raw/, changed or not MODEL CALLS A full ingest call for each file, every night Files that did not change are ingested again The mistake: Runs again every night SCHEDULED JOB Documented nightly job: tools/ingest.py INPUT Every .md file under raw/, changed or not MODEL CALLS A full ingest call for each file, every night Files that did not change are ingested again
Runs again every night Reported
A wiki builder used mainly as a coding agent; its optional Python scripts share one small, tidy LLM helper.
≈ 2,000,000 tokens per 1,000 calls, if the documented nightly job ingests files that did not change estimate
SamurAIGPT/llm-wiki-agent ★ 3.7k GitHub stars · 2026-11-27
A gateway that keeps your cache marks, then bills cached tokens at full price
CALL Request with a cached part of the prompt USAGE REPORTED Input includes cache reads and cache writes PRICE APPLIED Charged at the full input price Cache reads are billed like fresh input The mistake: Cache billed at full price APP a1o-platform CALL Request with a cached part of the prompt USAGE REPORTED Input includes cache reads and cache writes PRICE APPLIED Charged at the full input price Cache reads are billed like fresh input The mistake: Cache billed at full price APP a1o-platform CALL Request with a cached part of the prompt USAGE REPORTED Input includes cache reads and cache writes PRICE APPLIED Charged at the full input price Cache reads are billed like fresh input
Cache billed at full price No public channel to report
A self-hosted gateway that passes native requests through byte for byte and reads every provider's usage correctly, derived from One API.
≈ 1,200,000 tokens per 1,000 calls, billed uncached on Studio's agent legs to Claude, which carry no cache mark (call mix assumed) estimate
infinmalum/a1o-platform ★ 2 GitHub stars · 2026-11-27
Every item's prompt carries the seller's whole rating and listing history
PROMPT CARRIES The seller's whole rating list and whole listing list YOU PAY about 3.5M prompt tokens per 1,000 items The seller's complete history rides on every item The mistake: Oversized prompt SMALL ASK Judge one second-hand item PROMPT CARRIES The seller's whole rating list and whole listing list The seller's complete history rides on every item YOU PAY about 3.5M prompt tokens per 1,000 items The mistake: Oversized prompt SMALL ASK Judge one second-hand item PROMPT CARRIES The seller's whole rating list and whole listing list The seller's complete history rides on every item YOU PAY about 3.5M prompt tokens per 1,000 items
Oversized prompt Reported
A second-hand listing monitor that scrapes with a browser and analyses each item with a multimodal model, caching the seller profile it scrapes.
≈ 3,500,000 tokens per 1,000 calls, prompt tokens for the seller's whole rating and listing lists, sent again for each item estimate
Usagi-org/ai-goofish-monitor ★ 21.1k GitHub stars · 2026-11-28
Changing documents come before the chat history, so the cache cannot reuse it
PROMPT Document chunks first, then the chat history PROVIDER CACHE Chunks change every question: history cannot match YOU PAY about 1.2M tokens per 1,000 calls not cached Changing documents sit before the history The mistake: Cache never hits APP anything-llm PROMPT Document chunks first, then the chat history PROVIDER CACHE Chunks change every question: history cannot match YOU PAY about 1.2M tokens per 1,000 calls not cached Changing documents sit before the history The mistake: Cache never hits APP anything-llm PROMPT Document chunks first, then the chat history PROVIDER CACHE Chunks change every question: history cannot match Changing documents sit before the history YOU PAY about 1.2M tokens per 1,000 calls not cached
Cache never hits Already planned by the maintainers
An all-in-one AI app with 40 chat providers, whose maintainers already describe the fix in their own issue.
≈ 1,200,000 tokens per 1,000 calls, for chat history the cache could have served estimate
Mintplex-Labs/anything-llm ★ 68.7k GitHub stars · 2026-11-26
A cut-off web page is saved as finished
REQUEST Output limit: 50,000 tokens REPLY Cut off at the limit THEN Cut-off page saved and shown as finished Nothing reads why the turn stopped The mistake: Cut-off answer APP screenshot-to-code REQUEST Output limit: 50,000 tokens REPLY Cut off at the limit THEN Cut-off page saved and shown as finished Nothing reads why the turn stopped The mistake: Cut-off answer APP screenshot-to-code REQUEST Output limit: 50,000 tokens REPLY Cut off at the limit THEN Cut-off page saved and shown as finished Nothing reads why the turn stopped
Cut-off answer Reported
Turns screenshots and recordings into code with OpenAI, Anthropic and Gemini models, and stops any single generation at a $3 spend ceiling.
≈ 900,000 tokens per 1,000 calls, output and prompt tokens spent when a turn hits the output limit and is retried estimate
abi/screenshot-to-code ★ 81.5k GitHub stars · 2026-11-27
OpenAI-compatible answers cut off at the token limit are saved as if complete
REQUEST Output limit: 2,000 tokens by default REPLY Cut off at the limit THEN Saved to history as a finished answer Any finish reason counts as finished The mistake: Cut-off answer APP chatGPTBox REQUEST Output limit: 2,000 tokens by default REPLY Cut off at the limit THEN Saved to history as a finished answer Any finish reason counts as finished The mistake: Cut-off answer APP chatGPTBox REQUEST Output limit: 2,000 tokens by default REPLY Cut off at the limit THEN Saved to history as a finished answer Any finish reason counts as finished
Cut-off answer Reported
A browser extension that streams answers from 15+ providers and already flags cut-off Claude replies.
≈ 100,000 tokens per 1,000 calls, for answers cut off at the 2,000-token default and asked again estimate
ChatGPTBox-dev/chatGPTBox ★ 10.8k GitHub stars · 2026-11-27
The same empty, cut-off request is sent up to ten times, unchanged
REQUEST Completion request to a reasoning model REPLY Empty answer: the output limit is usually used up THEN Sent again, unchanged up to 10 times Same request, same failure, every attempt billed The mistake: Retry loop APP gpt-researcher REQUEST Completion request to a reasoning model REPLY Empty answer: the output limit is usually used up THEN Sent again, unchanged up to 10 times Same request, same failure, every attempt billed The mistake: Retry loop APP gpt-researcher REQUEST Completion request to a reasoning model REPLY Empty answer: the output limit is usually used up THEN Sent again, unchanged up to 10 times Same request, same failure, every attempt billed
Retry loop Reported
A research agent that already meters every attempt and keeps a standard report to three calls.
≈ 660,000 tokens per 1,000 calls, for empty, cut-off answers asked for again unchanged estimate
assafelovic/gpt-researcher ★ 31k GitHub stars · 2026-11-26
The admin page's max tokens setting does nothing on the default model
REQUEST Request sent without max tokens or temperature RESULT Answer has no output limit Saved values are ignored on the default model The mistake: Setting that does nothing SETTING Admin page: OpenAI max tokens REQUEST Request sent without max tokens or temperature Saved values are ignored on the default model RESULT Answer has no output limit The mistake: Setting that does nothing SETTING Admin page: OpenAI max tokens REQUEST Request sent without max tokens or temperature Saved values are ignored on the default model RESULT Answer has no output limit
Setting that does nothing Reported
A RAG sample on Azure OpenAI with two orchestrators, clean provider registries and a reasoning panel.
≈ 250,000 tokens per 1,000 calls, if a lower reasoning effort saves about 500 tokens per answer estimate
Azure-Samples/chat-with-your-data-solution-accelerator ★ 1.2k GitHub stars · 2026-11-27
The current time leads every GPT prompt, so the prompt cache cannot match
PROMPT System prompt starts with the time, to the second PROVIDER CACHE First line differs on every call: nothing reused YOU PAY about 360,000 uncached tokens per 1,000 calls The current time leads, so the start never repeats The mistake: Cache never hits APP NextChat PROMPT System prompt starts with the time, to the second PROVIDER CACHE First line differs on every call: nothing reused YOU PAY about 360,000 uncached tokens per 1,000 calls The current time leads, so the start never repeats The mistake: Cache never hits APP NextChat PROMPT System prompt starts with the time, to the second PROVIDER CACHE First line differs on every call: nothing reused The current time leads, so the start never repeats YOU PAY about 360,000 uncached tokens per 1,000 calls
Cache never hits Repor

[truncated]
