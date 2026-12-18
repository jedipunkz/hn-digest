---
source: "https://memnos.net/blog-v0211-benchmarks.html"
hn_url: "https://news.ycombinator.com/item?id=50951710"
title: "Reaching 92.2% on LoCoMo with zero retrieval LLM calls on PostgreSQL"
article_title: "How Memnos Reaches 92.2% on LoCoMo with Zero Query-Time LLMs — Memnos"
image: "https://memnos.net/og-image.png"
author: "thameema"
captured_at: "2026-12-18T14:44:35Z"
capture_tool: "hn-digest"
hn_id: 50951710
score: 1
comments: 0
posted_at: "2026-12-18T14:10:45Z"
tags:
  - hacker-news
---

# Reaching 92.2% on LoCoMo with zero retrieval LLM calls on PostgreSQL

- HN: [50951710](https://news.ycombinator.com/item?id=50951710)
- Source: [memnos.net](https://memnos.net/blog-v0211-benchmarks.html)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T14:10:45Z

## Translation

Title: Reaching 92.2% on LoCoMo with zero retrieval LLM calls on PostgreSQL
Article title: How Memnos Reaches 92.2% on LoCoMo with Zero Query-Time LLMs — Memnos
Description: Inside the five retrieval pillars powering Memnos v0.2.11 — reaching 92.2% (gpt-4.1) and 87.3% (gpt-4o-mini) on full 10-conversation LoCoMo with zero query-time LLM calls and 164 ms local recall.

Article text:
← Engineering Blog · December 17, 2026 · 6 min read
How Memnos Reaches 92.2% on LoCoMo with Zero Query-Time LLMs
Inside the five retrieval pillars in Memnos v0.2.11 — reaching 92.2% (gpt-4.1) and 87.3% (gpt-4o-mini) on full 10-conversation LoCoMo with zero extra model calls on recall, 164 ms local lookup, and every raw prediction file checked into GitHub.
Most high-scoring agent memory benchmarks rely on multi-round LLM loops at query time — rewriting queries, grading intermediate passages, and summarizing retrieved notes on every turn. That works in a paper, but in real coding-agent hooks or production AI apps it adds seconds of latency and unpredictable token bills.
In Memnos v0.2.11 , our goal was simple: hit frontier accuracy on the full 10-conversation LoCoMo benchmark (1,540 scored questions across 5,882 turns) while keeping default recall strictly at zero query-time LLM calls and preserving 164 ms local lookup latency.
The five architectural pillars in v0.2.11
1. Hybrid vector + resilient lexical search (AND-first with stemmed OR fallback)
Natural-language questions rarely match every single word inside one stored fact or turn. Memnos runs strict AND lexical matching first, then automatically falls back to a Unicode-preserving stemmed OR query ranked with ts_rank_cd across facts, verbatim turns, and episode summaries — fused with vector similarity via Reciprocal Rank Fusion (RRF). Exact names, identifiers, and rare terms stay sharply retrievable alongside semantic paraphrases.
2. Historical timestamps, coreference windows, and date grounding at write time
POST /remember supports historical observed_at timestamps (clamped safely and ignored on security rules), a 3-turn prior-session coreference window so short replies resolve cleanly into standalone facts, and an explicit opt-in profile: "conversation" with word-boundary relative-date grounding.
3. Token-level bi-temporal supersession
When a single-valued attribute changes ( lives_in , works_at ), Memnos closes out the superseded row with valid_to inside a transaction while preserving full audit history. Token-based predicate matching ensures multi-valued actions and relationships accumulate cleanly without false overwrites.
4. Similarity-ranked entity graph & Stage-2 provenance expansion
Instead of dumping recent facts for a mentioned entity, Memnos ranks direct 0-hop entity facts and 1/2-hop graph neighbors by relevance to the query. Zero-LLM Stage-2 expansion then pulls predicate siblings, provenance-linked source turns, ±1 adjacent session turns, and 2nd-hop bridge entities — scoring expansion rows directly into the local cross-encoder reranker.
5. Section-balanced context assembly & envelope-safe entity rollups
With opt-in budget: "auto" , facts, verbatim turns, parallel-summarized session episodes, and chronologically deduplicated entity [profile] rollups share balanced budgets inside ~3,938 tokens (vs. 26,000+ for full conversation history). Any peer-authored item in a profile rollup is HTML-escaped and wrapped in an untrusted <memnos:peer_memory> data envelope.
Verified v0.2.11 LoCoMo Results (n = 1,540)
Because memory scores vary heavily by judge rubric, we publish every run under both the verbatim open-source Mem0 / EverMemOS gpt-4o-mini judge ( benchmarks/regrade_judge.py ) and our strict gpt-4o judge:
Holdout validation: Development used only conversations s0..s2 ; the untouched 7-conversation holdout ( s3..s9 , 1,155 questions) achieved 95.06% Hit@Context and 91.34% ( gpt-4.1 ) / 86.23% ( gpt-4o-mini ) under the standard judge.
Opt-in mode: "deep" for complex multi-hop research
Everyday hooks and MCP calls stay on 0 query-time LLM calls ( mode: "standard" ). When a developer or agent explicitly needs multi-hop synthesis, memnos recall --deep (or MCP mode: "deep" ) runs parallel query decomposition plus a Round-2 sufficiency check — lifting Open-Domain inferential accuracy by +5.2 pp (75.0% → 80.2%).
Production latency & security verified at $0
Default local 6-arm recall ( n=60 , 0 query LLMs): p50 = 164.0 ms with 100% pinned-rule accuracy.
Zero-LLM memnos relay : p50 = 127.5 ms with 100% deterministic secret redaction.
Bounded PreCompact hook: flat O(1) 161–202 ms across 256 KB, 1 MB, and 5 MB logs.
Rule Quarantine & Ed25519 Signed Rules: 5/5 (100%) PASS , dropping unsigned or directly injected constraint rows at read time.
curl -fsSL https://raw.githubusercontent.com/thameema/memnos/master/install.sh | sh
memnos upgrade
Inspect the full benchmark proof on GitHub
Browse every raw prediction file, dual-judge rubric, and one-command reproduce script in the repository.

## Original Extract

Inside the five retrieval pillars powering Memnos v0.2.11 — reaching 92.2% (gpt-4.1) and 87.3% (gpt-4o-mini) on full 10-conversation LoCoMo with zero query-time LLM calls and 164 ms local recall.

← Engineering Blog · December 17, 2026 · 6 min read
How Memnos Reaches 92.2% on LoCoMo with Zero Query-Time LLMs
Inside the five retrieval pillars in Memnos v0.2.11 — reaching 92.2% (gpt-4.1) and 87.3% (gpt-4o-mini) on full 10-conversation LoCoMo with zero extra model calls on recall, 164 ms local lookup, and every raw prediction file checked into GitHub.
Most high-scoring agent memory benchmarks rely on multi-round LLM loops at query time — rewriting queries, grading intermediate passages, and summarizing retrieved notes on every turn. That works in a paper, but in real coding-agent hooks or production AI apps it adds seconds of latency and unpredictable token bills.
In Memnos v0.2.11 , our goal was simple: hit frontier accuracy on the full 10-conversation LoCoMo benchmark (1,540 scored questions across 5,882 turns) while keeping default recall strictly at zero query-time LLM calls and preserving 164 ms local lookup latency.
The five architectural pillars in v0.2.11
1. Hybrid vector + resilient lexical search (AND-first with stemmed OR fallback)
Natural-language questions rarely match every single word inside one stored fact or turn. Memnos runs strict AND lexical matching first, then automatically falls back to a Unicode-preserving stemmed OR query ranked with ts_rank_cd across facts, verbatim turns, and episode summaries — fused with vector similarity via Reciprocal Rank Fusion (RRF). Exact names, identifiers, and rare terms stay sharply retrievable alongside semantic paraphrases.
2. Historical timestamps, coreference windows, and date grounding at write time
POST /remember supports historical observed_at timestamps (clamped safely and ignored on security rules), a 3-turn prior-session coreference window so short replies resolve cleanly into standalone facts, and an explicit opt-in profile: "conversation" with word-boundary relative-date grounding.
3. Token-level bi-temporal supersession
When a single-valued attribute changes ( lives_in , works_at ), Memnos closes out the superseded row with valid_to inside a transaction while preserving full audit history. Token-based predicate matching ensures multi-valued actions and relationships accumulate cleanly without false overwrites.
4. Similarity-ranked entity graph & Stage-2 provenance expansion
Instead of dumping recent facts for a mentioned entity, Memnos ranks direct 0-hop entity facts and 1/2-hop graph neighbors by relevance to the query. Zero-LLM Stage-2 expansion then pulls predicate siblings, provenance-linked source turns, ±1 adjacent session turns, and 2nd-hop bridge entities — scoring expansion rows directly into the local cross-encoder reranker.
5. Section-balanced context assembly & envelope-safe entity rollups
With opt-in budget: "auto" , facts, verbatim turns, parallel-summarized session episodes, and chronologically deduplicated entity [profile] rollups share balanced budgets inside ~3,938 tokens (vs. 26,000+ for full conversation history). Any peer-authored item in a profile rollup is HTML-escaped and wrapped in an untrusted <memnos:peer_memory> data envelope.
Verified v0.2.11 LoCoMo Results (n = 1,540)
Because memory scores vary heavily by judge rubric, we publish every run under both the verbatim open-source Mem0 / EverMemOS gpt-4o-mini judge ( benchmarks/regrade_judge.py ) and our strict gpt-4o judge:
Holdout validation: Development used only conversations s0..s2 ; the untouched 7-conversation holdout ( s3..s9 , 1,155 questions) achieved 95.06% Hit@Context and 91.34% ( gpt-4.1 ) / 86.23% ( gpt-4o-mini ) under the standard judge.
Opt-in mode: "deep" for complex multi-hop research
Everyday hooks and MCP calls stay on 0 query-time LLM calls ( mode: "standard" ). When a developer or agent explicitly needs multi-hop synthesis, memnos recall --deep (or MCP mode: "deep" ) runs parallel query decomposition plus a Round-2 sufficiency check — lifting Open-Domain inferential accuracy by +5.2 pp (75.0% → 80.2%).
Production latency & security verified at $0
Default local 6-arm recall ( n=60 , 0 query LLMs): p50 = 164.0 ms with 100% pinned-rule accuracy.
Zero-LLM memnos relay : p50 = 127.5 ms with 100% deterministic secret redaction.
Bounded PreCompact hook: flat O(1) 161–202 ms across 256 KB, 1 MB, and 5 MB logs.
Rule Quarantine & Ed25519 Signed Rules: 5/5 (100%) PASS , dropping unsigned or directly injected constraint rows at read time.
curl -fsSL https://raw.githubusercontent.com/thameema/memnos/master/install.sh | sh
memnos upgrade
Inspect the full benchmark proof on GitHub
Browse every raw prediction file, dual-judge rubric, and one-command reproduce script in the repository.
