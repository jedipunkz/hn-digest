---
source: "https://huggingface.co/SYEDSHAAZ/Synapse-1-28B"
hn_url: "https://news.ycombinator.com/item?id=50963481"
title: "Show HN: Synapse-1 - 28B LLM in 96MB flat O(1) working memory"
article_title: "SYEDSHAAZ/Synapse-1-28B · Hugging Face"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/models/SYEDSHAAZ/Synapse-1-28B.png"
author: "syedshaazfa"
captured_at: "2026-12-19T10:29:04Z"
capture_tool: "hn-digest"
hn_id: 50963481
score: 1
comments: 0
posted_at: "2026-12-19T09:55:35Z"
tags:
  - hacker-news
---

# Show HN: Synapse-1 - 28B LLM in 96MB flat O(1) working memory

- HN: [50963481](https://news.ycombinator.com/item?id=50963481)
- Source: [huggingface.co](https://huggingface.co/SYEDSHAAZ/Synapse-1-28B)
- Score: 1
- Comments: 0
- Posted: 2026-12-19T09:55:35Z

## Translation

Title: Show HN: Synapse-1 - 28B LLM in 96MB flat O(1) working memory
Article title: SYEDSHAAZ/Synapse-1-28B · Hugging Face
Description: Text Generation model. Download, explore files and run it on Hugging Face.

Article text:
SYEDSHAAZ/Synapse-1-28B · Hugging Face
Hugging Face Search models, datasets, users... Ctrl K Models
SYEDSHAAZ / Synapse-1-28B Like 1
Text Generation Safetensors synapse-1 zero-kv constant-memory edge-ai long-context silent-reasoning License: apache-2.0 Model card Files Files and versions Xet Community More actions Copy to bucket 96.01 MB</code> Constant <code>O(1)</code> Working Memory, <code>0</code> Growing KV-Cache)","children":[{"id":"core-breakthroughs","label":"Core Breakthroughs","children":[],"isValid":true,"title":"Core Breakthroughs"},{"id":"1-head-to-head-edge-memory-scaling-vs-standard-qwen38-27b","label":"1. Head-to-Head Edge Memory Scaling vs. Standard <code>Qwen3.8-27B</code>","children":[],"isValid":true,"title":"1. Head-to-Head Edge Memory Scaling vs. Standard <code>Qwen3.8-27B</code>"},{"id":"2-verified-benchmark-comparison-synapse-1-28b-vs-base-qwenqwen38-27b","label":"2. Verified Benchmark Comparison: <code>Synapse-1-28B</code> vs. Base <code>Qwen/Qwen3.8-27B</code>","children":[],"isValid":true,"title":"2. Verified Benchmark Comparison: <code>Synapse-1-28B</code> vs. Base <code>Qwen/Qwen3.8-27B</code>"},{"id":"included-artifacts","label":"Included Artifacts","children":[],"isValid":true,"title":"Included Artifacts"},{"id":"physical-scope--design-trade-offs","label":"Physical Scope &amp; Design Trade-offs","children":[],"isValid":true,"title":"Physical Scope &amp; Design Trade-offs"}],"isValid":true,"title":"Synapse-1-28B (<code>96.01 MB</code> Constant <code>O(1)</code> Working Memory, <code>0</code> Growing KV-Cache)"}]}"> 96.01 MB</code> Constant <code>O(1)</code> Working Memory, <code>0</code> Growing KV-Cache)"> Synapse-1-28B ( 96.01 MB Constant O(1) Working Memory, 0 Growing KV-Cache) Core Breakthroughs
Qwen3.8-27B</code>"> 1. Head-to-Head Edge Memory Scaling vs. Standard Qwen3.8-27B
Synapse-1-28B</code> vs. Base <code>Qwen/Qwen3.8-27B</code>"> 2. Verified Benchmark Comparison: Synapse-1-28B vs. Base Qwen/Qwen3.8-27B
Physical Scope & Design Trade-offs
Synapse-1-28B ( 96.01 MB Constant O(1) Working Memory, 0 Growing KV-Cache)
Synapse-1-28B ( 28.38B total parameters, built atop Qwen/Qwen3.8-27B ; micro-edge companion: SYEDSHAAZ/Synapse-1-0.8B ) eliminates 100% of growing O(T) KV-cache across all 64 layers — compressing Qwen3.8-27B 's 16.58 GB long-context KV-cache down to a strictly constant 96.01 MB O(1) working state ( 177x reduction) from 4K to 262K+ tokens.
16.58 GB KV-Cache -> 96.01 MB Constant O(1) State ( 177x Reduction): Dynamic working memory never grows with sequence length, keeping a 4-bit 28B deployment ( ~14.2 GB static weights + 96.01 MB live state) permanently inside a 16 GB – 24 GB edge hardware envelope across arbitrarily long streams.
Portable 8.01 MB .synapse Memory Cartridges: Snapshot the model's live synaptic working memory after ingesting a repository or document stream into an 8.01 MB portable_brain.synapse file and reload in milliseconds without RAG or KV re-prefill.
17.67 ms Silent Latent Wave Reasoning ( 0 <think> Token Bloat): Executes multi-step latent reasoning waves internally in 17.67 ms before emitting concise answers, avoiding 1,000-token <think> latency and memory expansion.
1. Head-to-Head Edge Memory Scaling vs. Standard Qwen3.8-27B
2. Verified Benchmark Comparison: Synapse-1-28B vs. Base Qwen/Qwen3.8-27B
All Synapse-1-28B scores below run with 100% of growing O(T) KV-cache eliminated ( 96.01 MB flat working state across all 64 layers) and 0 verbose <think> prose tokens :
Note: Official Qwen/Qwen3.8-27B release cards report agentic benchmarks ( SWE-bench Pro 61.7 , LiveCodeBench v6 90.3 , GPQA Diamond 89.2 ) under high-effort verbose <think> + full O(T) KV-cache. Base GSM8K / MBPP figures above reflect published community harness ranges for transparent context.
synapse1_weights.safetensors : Open-weight bfloat16 Synapse-1 dynamic memory & latent wave organ weights ( Apache-2.0 , pairs with Qwen/Qwen3.8-27B ).
portable_brain.synapse : Sample 8.01 MB serialized synaptic memory cartridge.
benchmark_results.json : Machine-readable evaluation & 4K -> 128K memory scaling telemetry.
zerokv_runtime/ & quickstart.py : Pre-compiled Apple Silicon ( arm64 ) binary runtime & quickstart loader.
Physical Scope & Design Trade-offs
Compressing 16.58 GB of uncompressed token history into a constant 96.01 MB synaptic working state is engineered for coding, math, scientific reasoning, and tracking live causal or variable state updates across long streams on memory-constrained edge hardware , rather than acting as an uncompressed 16.58 GB verbatim buffer for quoting hundreds of arbitrary high-entropy random UUID strings character-for-character from 25,000 tokens earlier.

## Original Extract

Text Generation model. Download, explore files and run it on Hugging Face.

SYEDSHAAZ/Synapse-1-28B · Hugging Face
Hugging Face Search models, datasets, users... Ctrl K Models
SYEDSHAAZ / Synapse-1-28B Like 1
Text Generation Safetensors synapse-1 zero-kv constant-memory edge-ai long-context silent-reasoning License: apache-2.0 Model card Files Files and versions Xet Community More actions Copy to bucket 96.01 MB</code> Constant <code>O(1)</code> Working Memory, <code>0</code> Growing KV-Cache)","children":[{"id":"core-breakthroughs","label":"Core Breakthroughs","children":[],"isValid":true,"title":"Core Breakthroughs"},{"id":"1-head-to-head-edge-memory-scaling-vs-standard-qwen38-27b","label":"1. Head-to-Head Edge Memory Scaling vs. Standard <code>Qwen3.8-27B</code>","children":[],"isValid":true,"title":"1. Head-to-Head Edge Memory Scaling vs. Standard <code>Qwen3.8-27B</code>"},{"id":"2-verified-benchmark-comparison-synapse-1-28b-vs-base-qwenqwen38-27b","label":"2. Verified Benchmark Comparison: <code>Synapse-1-28B</code> vs. Base <code>Qwen/Qwen3.8-27B</code>","children":[],"isValid":true,"title":"2. Verified Benchmark Comparison: <code>Synapse-1-28B</code> vs. Base <code>Qwen/Qwen3.8-27B</code>"},{"id":"included-artifacts","label":"Included Artifacts","children":[],"isValid":true,"title":"Included Artifacts"},{"id":"physical-scope--design-trade-offs","label":"Physical Scope &amp; Design Trade-offs","children":[],"isValid":true,"title":"Physical Scope &amp; Design Trade-offs"}],"isValid":true,"title":"Synapse-1-28B (<code>96.01 MB</code> Constant <code>O(1)</code> Working Memory, <code>0</code> Growing KV-Cache)"}]}"> 96.01 MB</code> Constant <code>O(1)</code> Working Memory, <code>0</code> Growing KV-Cache)"> Synapse-1-28B ( 96.01 MB Constant O(1) Working Memory, 0 Growing KV-Cache) Core Breakthroughs
Qwen3.8-27B</code>"> 1. Head-to-Head Edge Memory Scaling vs. Standard Qwen3.8-27B
Synapse-1-28B</code> vs. Base <code>Qwen/Qwen3.8-27B</code>"> 2. Verified Benchmark Comparison: Synapse-1-28B vs. Base Qwen/Qwen3.8-27B
Physical Scope & Design Trade-offs
Synapse-1-28B ( 96.01 MB Constant O(1) Working Memory, 0 Growing KV-Cache)
Synapse-1-28B ( 28.38B total parameters, built atop Qwen/Qwen3.8-27B ; micro-edge companion: SYEDSHAAZ/Synapse-1-0.8B ) eliminates 100% of growing O(T) KV-cache across all 64 layers — compressing Qwen3.8-27B 's 16.58 GB long-context KV-cache down to a strictly constant 96.01 MB O(1) working state ( 177x reduction) from 4K to 262K+ tokens.
16.58 GB KV-Cache -> 96.01 MB Constant O(1) State ( 177x Reduction): Dynamic working memory never grows with sequence length, keeping a 4-bit 28B deployment ( ~14.2 GB static weights + 96.01 MB live state) permanently inside a 16 GB – 24 GB edge hardware envelope across arbitrarily long streams.
Portable 8.01 MB .synapse Memory Cartridges: Snapshot the model's live synaptic working memory after ingesting a repository or document stream into an 8.01 MB portable_brain.synapse file and reload in milliseconds without RAG or KV re-prefill.
17.67 ms Silent Latent Wave Reasoning ( 0 <think> Token Bloat): Executes multi-step latent reasoning waves internally in 17.67 ms before emitting concise answers, avoiding 1,000-token <think> latency and memory expansion.
1. Head-to-Head Edge Memory Scaling vs. Standard Qwen3.8-27B
2. Verified Benchmark Comparison: Synapse-1-28B vs. Base Qwen/Qwen3.8-27B
All Synapse-1-28B scores below run with 100% of growing O(T) KV-cache eliminated ( 96.01 MB flat working state across all 64 layers) and 0 verbose <think> prose tokens :
Note: Official Qwen/Qwen3.8-27B release cards report agentic benchmarks ( SWE-bench Pro 61.7 , LiveCodeBench v6 90.3 , GPQA Diamond 89.2 ) under high-effort verbose <think> + full O(T) KV-cache. Base GSM8K / MBPP figures above reflect published community harness ranges for transparent context.
synapse1_weights.safetensors : Open-weight bfloat16 Synapse-1 dynamic memory & latent wave organ weights ( Apache-2.0 , pairs with Qwen/Qwen3.8-27B ).
portable_brain.synapse : Sample 8.01 MB serialized synaptic memory cartridge.
benchmark_results.json : Machine-readable evaluation & 4K -> 128K memory scaling telemetry.
zerokv_runtime/ & quickstart.py : Pre-compiled Apple Silicon ( arm64 ) binary runtime & quickstart loader.
Physical Scope & Design Trade-offs
Compressing 16.58 GB of uncompressed token history into a constant 96.01 MB synaptic working state is engineered for coding, math, scientific reasoning, and tracking live causal or variable state updates across long streams on memory-constrained edge hardware , rather than acting as an uncompressed 16.58 GB verbatim buffer for quoting hundreds of arbitrary high-entropy random UUID strings character-for-character from 25,000 tokens earlier.
