---
source: "https://github.com/tidert/anytok"
hn_url: "https://news.ycombinator.com/item?id=50982834"
title: "Anytok – Offline LLM token counter and context X-Ray in Rust"
article_title: "GitHub - tidert/anytok: Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy) · GitHub"
image: "https://opengraph.githubassets.com/be2ef5d9a5df9a21d15f4a18701bd34ddf8976999db9442a19cdfc1ef4cf6d42/tidert/anytok"
author: "mbathepaul"
captured_at: "2026-12-20T23:06:39Z"
capture_tool: "hn-digest"
hn_id: 50982834
score: 1
comments: 0
posted_at: "2026-12-20T22:58:38Z"
tags:
  - hacker-news
---

# Anytok – Offline LLM token counter and context X-Ray in Rust

- HN: [50982834](https://news.ycombinator.com/item?id=50982834)
- Source: [github.com](https://github.com/tidert/anytok)
- Score: 1
- Comments: 0
- Posted: 2026-12-20T22:58:38Z

## Translation

Title: Anytok – Offline LLM token counter and context X-Ray in Rust
Article title: GitHub - tidert/anytok: Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy) · GitHub
Description: Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy) - tidert/anytok

Article text:
GitHub - tidert/anytok: Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy) · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
tidert
anytok Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy)
Readme MIT license Contributing
Contributing Activity Custom properties Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
24 Commits 24 Commits Folders and files
.githooks .githooks .github .github crates crates docs docs examples examples include include packages/ anytok-node packages/ anytok-node packaging/ homebrew packaging/ homebrew python/ anytok python/ anytok scripts scripts sdks/ go sdks/ go specs specs .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md pyproject.toml pyproject.toml View all files Repository files navigation
Ultra-fast, 100% local, zero-latency pre-flight LLM & RAG token counter, multimodal context X-Ray, 809-model cost matrix (100% of OpenRouter, Ollama, Bedrock, Vertex, Azure & RAG Embeddings), and AST-safe budget fitter in Rust.
OpenRouter, genai-prices , and models.dev tell you what an LLM request cost after you send it.
anytok is a 100% self-contained single binary (zero runtime downloads, zero network calls, 100% air-gapped ready) —embedding all 49 official open ByteLevel BPE, SentencePiece, SuperBPE, BERT WordPiece, ModernBERT, and XLM-RoBERTa Unigram Viterbi vocabularies + precompiled_charsmap & 78-profile added_tokens tries (6.57 million rules across 20 pre-tokenization & Unicode NFC/NFKC/NFD/nmt_nfkc grammars) and 810 canonical model specifications + universal multi-cloud/GGUF normalizer . For all open-vocabulary models ( IsExactModel == true ), anytok is certified at 100.0000% bit-for-bit parity across all 1,112,064 solo AND space-prefixed ( " X" ) Unicode codepoints ( +0 diff), 80,000+ Unicode character pairs ( "XY" , +0 diff), 200+ real source/doc/torture files ( +0.0000% drift), AND all 162 public official Hugging Face repositories ( 648 / 648 tests, +0 token error) at up to 1.40 billion tokens/sec ( 3.77 GB/s ) and 13.7 MB Peak RSS —while explicitly flagging closed proprietary server-only tokenizers ( Claude , Gemini , Nova , Grok-3/4 -> IsExactModel == false ) as local approximations, never presented as exact.
100% Self-Contained Zero-Download Binary ( ~37 MB standalone, ~3.1 MB /vocab L3-Resident Cache) — Embeds all 49 compressed official vocabularies ( crates/anytok-core/vocabs/*.ezbpe , 6,565,586 exact BPE, SentencePiece, SuperBPE, WordPiece, and Unigram rules) directly in .rodata . Works out of the box on completely air-gapped servers with zero external downloads , lazily promoting only touched vocabularies into compact 8-byte-slot POSIX mmap tables ( ATBPE006 , ~3.1 MB for DeepSeek, -69% disk footprint, or 0 bytes on disk with ANYTOK_NO_DISK_CACHE=1 ).
Universal Global Coverage: 100% OpenRouter ( 473/473 ), 100% Ollama ( 278/278 ), 100% Cloud ( 828/828 ), Hugging Face GGUF & RAG Embeddings — Natively resolves OpenRouter ( docs/OPENROUTER_CATALOG.md ), the full Ollama Library ( docs/OLLAMA_AND_GLOBAL_CATALOG.md ) including size-aware distillations ( deepseek-r1:14b -> QwenBpe vs deepseek-r1:70b -> Llama3Bpe vs deepseek-r1:671b -> DeepSeekBpe ), AWS Bedrock ( us.anthropic.claude-...-v1:0 , 221/221 ), Google Vertex AI ( @default , -maas , 53/53 ), Azure AI Foundry ( 104/104 ), Fireworks AI ( accounts/fireworks/routers/... ), Cloudflare Workers AI ( @cf/... ), community Hugging Face GGUF/AWQ/MLX repositories ( unsloth/Qwen4-35B-A3B-GGUF ), and RAG Embeddings ( BAAI/bge-m3 , multilingual-e5 , jina-embeddings-v3 , bge-small/base/large , nomic-embed-text , all-MiniLM , text-embedding-3-* , Qwen3-Embedding , gemini-embedding-001 ).
Zero-DOM Prompt X-Ray ( anytok xray / XrayFast / XrayParts — 3.1 µs , 0 allocs/op ) & Nanosecond 1M-Token Session ( ~22 ns/op on 1,000,000+ tokens, 0 allocs/op ) — Decomposes any OpenAI, Anthropic, or Gemini request into Instructions ( System ), Tools / MCP Schemas (ranked heaviest-first), User Messages (+ Last User ), Assistant Messages , Reasoning / Thinking , Tool Calls , Tool Results , Images , PDFs , Audio/Video , Structured Output , and Framing Overhead , each with its exact token count and % share , plus automatic SIMD lints for Prompt-Cache Busters and MCP Tool Bloat . In live multi-turn agent loops ( XraySession / Go anytok.Session ), incremental tracking produces the full 1,000,000+ token granular breakdown + USD cost in ~22 nanoseconds ( 0 B/op , 0 allocs/op , 100% exact, zero collision risk) .
1 Payload → 20 Flagship or All 809 Models Matrix ( anytok compare [--all] ) — Compares exact model-specific multimodal token counts, context window %, and cached/uncached costs across providers in microseconds.
Coding Agent & MCP Context Auditor ( anytok audit ) — Scans any repository ( CLAUDE.md , AGENTS.md , .cursor/rules , SKILL.md , mcp.json ) to measure how much of your context window is burned on Turn 0 before typing "Hello" .
AST-Safe Budget Guard ( anytok fit ) — Trims oversized payloads to satisfy max_input_tokens or max_cost_usd without ever orphaning a tool_call / tool_result pair (zero HTTP 400 errors).
Native Python ( PyO3 ABI3) & Node.js / Bun / TypeScript ( N-API ) SDKs — Releases the Python GIL ( 0.68 ms vs tiktoken 46.0 ms on 1 MB in Python — 67.6x faster !) and runs natively in Node.js ( 0.99 ms / MB) and Bun ( 0.48 ms / MB) with full TypeScript .d.ts and PEP 561 .pyi typings plus multi-core rayon batch counting ( count_batch / countBatch ).
Built-in Model Context Protocol Server ( anytok mcp ) — Zero-dependency JSON-RPC 2.0 stdio MCP server exposing anytok_count , anytok_xray , anytok_compare , anytok_audit , and anytok_fit directly to Claude Code, Claude Desktop, Cursor, Windsurf, Zed, Cline, and Antigravity.
5-Platform Turnkey Panic-Safe Go 1.27.4 SDK ( linux/amd64 , linux/arm64 , darwin/arm64 , darwin/amd64 , windows/amd64 + CGO_ENABLED=0 Client), C/C++ FFI & Microservice Daemon ( anytok serve ) — Ships .llvmbc -stripped static libanytok.a archives for Linux (x86_64 & ARM64), macOS (Apple Silicon & Intel), and Windows ( x86_64 ) directly inside the Go module for zero-setup go get github.com/tidert/anytok/sdks/go@v0.12.0 , exposes anytok.IsExactModel , zero-copy anytok.CountRaw / anytok.CountRawSpecial , Zero-DOM binary-ABI anytok.XrayFast ( 3.1 µs , 0 B/op , 0 allocs/op ) & anytok.XrayParts , and nanosecond incremental anytok.NewSession ( 22.3 ns/op , 0 B/op , 0 allocs/op on 1,000,000+ token conversations!), handles arbitrary/invalid UTF-8 bytes lossily ( U+FFFD ) without error, isolates every extern "C" boundary with std::panic::catch_unwind , and enforces an automated <= +2.0% non-overlapping 2 KB & 20 KB performance regression gate ( scripts/bench_vs_previous_release.py ).
Benchmarks & Memory Footprint ( cargo run --release -- bench )
Measured on an AMD Ryzen 9 8945H (16 threads, AVX2, standalone Fat-LTO binary):
Memory Footprint (Linux /usr/bin/time -v Peak RSS)
Runtime / Library
Peak RSS Memory
Private Heap Allocations During Counting
anytok (Single Model, Demand-Paged mmap )
13.7 MB (shared OS page cache)
0 bytes ( 0 mallocs on hot path; < 1 MB static L1/L2 caches)
Official Python + tiktoken ( o200k_base )
94.4 MB ( 6.9x more RAM )
Heap HashMap + Vec<u32> per call
Official Hugging Face tokenizers 1.0
114.9 MB ( 8.4x more RAM )
Full deserialized BPE graph + Encoding buffers
Real-File Corpus Latency & Accuracy ( python3 scripts/verify_real_files.py )
Verified across 191 real Go stdlib ( .go with tab indentation), Rust, Python, TypeScript, Markdown, and Unicode NFC/NFKC/NFD torture files ( 191 / 191 exact = +0.0000% drift across DeepSeek , Qwen 2.5 , Qwen 3.5/4 , GLM-5 , MiMo , Mistral Tekken , GPT-4o , GPT-4 , and BAAI/bge-m3 ). Median latency on real DeepSeek code/doc corpus:
1 MB End-to-End Speed vs Official Reference Tokenizers
Tokenizer Family (1 MB Corpus)
Official Reference Time
anytok Cold Subprocess
anytok Warm In-Process
Speedup
Token Match
Moonshot Kimi K3.1 / K2.5 (164k)
Official KimiTokenizer : 96.17 ms
2.15 ms
0.48 ms
44.7x – 200x faster
328,000 == 328,000
OpenAI cl100k_base (100k)
tiktoken : 67.55 ms
2.11 ms
0.26 – 0.50 ms
32.0x – 259x faster
316,000 == 316,000
OpenAI o200k_base (200k)
tiktoken : 41.56 ms
2.31 ms
0.26 – 0.51 ms
18.0x – 160x faster
312,000 == 312,000
Google Gemma 2 / 3 / 4 256k SP
HF tokenizers 1.0 : 14.85 ms
1.83 ms
0.48 ms
8.1x – 31x faster
368,000 == 368,000
Mistral Tekken 131k
HF tokenizers 1.0 : 10.14 ms
1.97 ms
0.49 ms
5.1x – 20x faster
340,000 == 340,000
Qwen 2.5 / 3 / 4 152k
HF tokenizers 1.0 : 7.60 ms
1.96 ms
0.48 ms
3.9x – 15x faster
332,000 == 332,000
DeepSeek-V4 / V4.1 / V3 128k
HF tokenizers 1.0 : 7.42 ms
1.90 ms
0.49 ms
3.9x – 15x faster
336,000 == 336,000
Meta Llama 3.3 128k
HF tokenizers 1.0 : 7.03 ms
1.85 ms
0.47 ms
3.8x – 15x faster
316,000 == 316,000
RAG XLM-R Unigram Viterbi ( BGE-M3 250k)
HF tokenizers 1.0 : 31.31 ms
6.39 ms
0.28 ms
4.9x – 111x faster
267,092 == 267,092
RAG BERT WordPiece ( BGE / Nomic 30.5k)
HF tokenizers 1.0 : 33.82 ms
9.85 ms
0.45 ms
3.4x – 75x faster
247,307 == 247,307
648 / 648 Official Ground-Truth Certification (162 Repositories, 49 Vocabularies)
In addition to the flagship matrix below, anytok v0.4.1 is continuously audited across all 162 public official Hugging Face tokenizer.json repositories spanning OpenRouter ( 473/473 ), the Ollama Library ( 278/278 ), and top RAG Embedding suites ( 162 repositories x 4 multilingual/code/JSON/prose corpora = 648 / 648 tests at 100.0000% exact parity, +0 token difference ), including 2026 vocabulary upgrades ( Qwen 3.5/3.8/4 248k, Mistral-Large-4 205k, Gemma-4 262k, Nemotron-3/3.5 Tekken, Cohere Command-A-Plus 255k, Tencent HY4 / HY-MT2 120k, Baidu ERNIE-5.5 201k, Liquid LFM-2.5/3 125k, InclusionAI Ling-3.2 157k, IBM Granite-4.2 100k, ModernBERT 50.3k, InternLM-2 92.5k, LG EXAONE 3.5 102k, Nanbeige-4.3 166k, BERT WordPiece 30.5k, and XLM-RoBERTa Unigram Viterbi 250k).
Every row below was tested directly against its official upstream reference library ( tiktoken , Moonshot tokenization_kimi.py , or Hugging Face tokenizers 1.0 CompiledTokenizer loaded from the official Hugging Face repository's tokenizer.json ). Format: anytok / official (diff) .
Open-Vocabulary Exactness vs Closed Proprietary Tokenizers ( IsExactModel )
Bit-for-Bit Exact ( IsExactModel == true ) : All models with published official vocabularies ( OpenAI o200k / cl100k / r50k /

[truncated]

## Original Extract

Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy) - tidert/anytok

GitHub - tidert/anytok: Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy) · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
tidert
anytok Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Ultra-fast local pre-flight multimodal LLM token counter, MCP context X-Ray, 15-model cost matrix, and AST-safe budget fitter in Rust (SIMD + Zero-Copy)
Readme MIT license Contributing
Contributing Activity Custom properties Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
24 Commits 24 Commits Folders and files
.githooks .githooks .github .github crates crates docs docs examples examples include include packages/ anytok-node packages/ anytok-node packaging/ homebrew packaging/ homebrew python/ anytok python/ anytok scripts scripts sdks/ go sdks/ go specs specs .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md pyproject.toml pyproject.toml View all files Repository files navigation
Ultra-fast, 100% local, zero-latency pre-flight LLM & RAG token counter, multimodal context X-Ray, 809-model cost matrix (100% of OpenRouter, Ollama, Bedrock, Vertex, Azure & RAG Embeddings), and AST-safe budget fitter in Rust.
OpenRouter, genai-prices , and models.dev tell you what an LLM request cost after you send it.
anytok is a 100% self-contained single binary (zero runtime downloads, zero network calls, 100% air-gapped ready) —embedding all 49 official open ByteLevel BPE, SentencePiece, SuperBPE, BERT WordPiece, ModernBERT, and XLM-RoBERTa Unigram Viterbi vocabularies + precompiled_charsmap & 78-profile added_tokens tries (6.57 million rules across 20 pre-tokenization & Unicode NFC/NFKC/NFD/nmt_nfkc grammars) and 810 canonical model specifications + universal multi-cloud/GGUF normalizer . For all open-vocabulary models ( IsExactModel == true ), anytok is certified at 100.0000% bit-for-bit parity across all 1,112,064 solo AND space-prefixed ( " X" ) Unicode codepoints ( +0 diff), 80,000+ Unicode character pairs ( "XY" , +0 diff), 200+ real source/doc/torture files ( +0.0000% drift), AND all 162 public official Hugging Face repositories ( 648 / 648 tests, +0 token error) at up to 1.40 billion tokens/sec ( 3.77 GB/s ) and 13.7 MB Peak RSS —while explicitly flagging closed proprietary server-only tokenizers ( Claude , Gemini , Nova , Grok-3/4 -> IsExactModel == false ) as local approximations, never presented as exact.
100% Self-Contained Zero-Download Binary ( ~37 MB standalone, ~3.1 MB /vocab L3-Resident Cache) — Embeds all 49 compressed official vocabularies ( crates/anytok-core/vocabs/*.ezbpe , 6,565,586 exact BPE, SentencePiece, SuperBPE, WordPiece, and Unigram rules) directly in .rodata . Works out of the box on completely air-gapped servers with zero external downloads , lazily promoting only touched vocabularies into compact 8-byte-slot POSIX mmap tables ( ATBPE006 , ~3.1 MB for DeepSeek, -69% disk footprint, or 0 bytes on disk with ANYTOK_NO_DISK_CACHE=1 ).
Universal Global Coverage: 100% OpenRouter ( 473/473 ), 100% Ollama ( 278/278 ), 100% Cloud ( 828/828 ), Hugging Face GGUF & RAG Embeddings — Natively resolves OpenRouter ( docs/OPENROUTER_CATALOG.md ), the full Ollama Library ( docs/OLLAMA_AND_GLOBAL_CATALOG.md ) including size-aware distillations ( deepseek-r1:14b -> QwenBpe vs deepseek-r1:70b -> Llama3Bpe vs deepseek-r1:671b -> DeepSeekBpe ), AWS Bedrock ( us.anthropic.claude-...-v1:0 , 221/221 ), Google Vertex AI ( @default , -maas , 53/53 ), Azure AI Foundry ( 104/104 ), Fireworks AI ( accounts/fireworks/routers/... ), Cloudflare Workers AI ( @cf/... ), community Hugging Face GGUF/AWQ/MLX repositories ( unsloth/Qwen4-35B-A3B-GGUF ), and RAG Embeddings ( BAAI/bge-m3 , multilingual-e5 , jina-embeddings-v3 , bge-small/base/large , nomic-embed-text , all-MiniLM , text-embedding-3-* , Qwen3-Embedding , gemini-embedding-001 ).
Zero-DOM Prompt X-Ray ( anytok xray / XrayFast / XrayParts — 3.1 µs , 0 allocs/op ) & Nanosecond 1M-Token Session ( ~22 ns/op on 1,000,000+ tokens, 0 allocs/op ) — Decomposes any OpenAI, Anthropic, or Gemini request into Instructions ( System ), Tools / MCP Schemas (ranked heaviest-first), User Messages (+ Last User ), Assistant Messages , Reasoning / Thinking , Tool Calls , Tool Results , Images , PDFs , Audio/Video , Structured Output , and Framing Overhead , each with its exact token count and % share , plus automatic SIMD lints for Prompt-Cache Busters and MCP Tool Bloat . In live multi-turn agent loops ( XraySession / Go anytok.Session ), incremental tracking produces the full 1,000,000+ token granular breakdown + USD cost in ~22 nanoseconds ( 0 B/op , 0 allocs/op , 100% exact, zero collision risk) .
1 Payload → 20 Flagship or All 809 Models Matrix ( anytok compare [--all] ) — Compares exact model-specific multimodal token counts, context window %, and cached/uncached costs across providers in microseconds.
Coding Agent & MCP Context Auditor ( anytok audit ) — Scans any repository ( CLAUDE.md , AGENTS.md , .cursor/rules , SKILL.md , mcp.json ) to measure how much of your context window is burned on Turn 0 before typing "Hello" .
AST-Safe Budget Guard ( anytok fit ) — Trims oversized payloads to satisfy max_input_tokens or max_cost_usd without ever orphaning a tool_call / tool_result pair (zero HTTP 400 errors).
Native Python ( PyO3 ABI3) & Node.js / Bun / TypeScript ( N-API ) SDKs — Releases the Python GIL ( 0.68 ms vs tiktoken 46.0 ms on 1 MB in Python — 67.6x faster !) and runs natively in Node.js ( 0.99 ms / MB) and Bun ( 0.48 ms / MB) with full TypeScript .d.ts and PEP 561 .pyi typings plus multi-core rayon batch counting ( count_batch / countBatch ).
Built-in Model Context Protocol Server ( anytok mcp ) — Zero-dependency JSON-RPC 2.0 stdio MCP server exposing anytok_count , anytok_xray , anytok_compare , anytok_audit , and anytok_fit directly to Claude Code, Claude Desktop, Cursor, Windsurf, Zed, Cline, and Antigravity.
5-Platform Turnkey Panic-Safe Go 1.27.4 SDK ( linux/amd64 , linux/arm64 , darwin/arm64 , darwin/amd64 , windows/amd64 + CGO_ENABLED=0 Client), C/C++ FFI & Microservice Daemon ( anytok serve ) — Ships .llvmbc -stripped static libanytok.a archives for Linux (x86_64 & ARM64), macOS (Apple Silicon & Intel), and Windows ( x86_64 ) directly inside the Go module for zero-setup go get github.com/tidert/anytok/sdks/go@v0.12.0 , exposes anytok.IsExactModel , zero-copy anytok.CountRaw / anytok.CountRawSpecial , Zero-DOM binary-ABI anytok.XrayFast ( 3.1 µs , 0 B/op , 0 allocs/op ) & anytok.XrayParts , and nanosecond incremental anytok.NewSession ( 22.3 ns/op , 0 B/op , 0 allocs/op on 1,000,000+ token conversations!), handles arbitrary/invalid UTF-8 bytes lossily ( U+FFFD ) without error, isolates every extern "C" boundary with std::panic::catch_unwind , and enforces an automated <= +2.0% non-overlapping 2 KB & 20 KB performance regression gate ( scripts/bench_vs_previous_release.py ).
Benchmarks & Memory Footprint ( cargo run --release -- bench )
Measured on an AMD Ryzen 9 8945H (16 threads, AVX2, standalone Fat-LTO binary):
Memory Footprint (Linux /usr/bin/time -v Peak RSS)
Runtime / Library
Peak RSS Memory
Private Heap Allocations During Counting
anytok (Single Model, Demand-Paged mmap )
13.7 MB (shared OS page cache)
0 bytes ( 0 mallocs on hot path; < 1 MB static L1/L2 caches)
Official Python + tiktoken ( o200k_base )
94.4 MB ( 6.9x more RAM )
Heap HashMap + Vec<u32> per call
Official Hugging Face tokenizers 1.0
114.9 MB ( 8.4x more RAM )
Full deserialized BPE graph + Encoding buffers
Real-File Corpus Latency & Accuracy ( python3 scripts/verify_real_files.py )
Verified across 191 real Go stdlib ( .go with tab indentation), Rust, Python, TypeScript, Markdown, and Unicode NFC/NFKC/NFD torture files ( 191 / 191 exact = +0.0000% drift across DeepSeek , Qwen 2.5 , Qwen 3.5/4 , GLM-5 , MiMo , Mistral Tekken , GPT-4o , GPT-4 , and BAAI/bge-m3 ). Median latency on real DeepSeek code/doc corpus:
1 MB End-to-End Speed vs Official Reference Tokenizers
Tokenizer Family (1 MB Corpus)
Official Reference Time
anytok Cold Subprocess
anytok Warm In-Process
Speedup
Token Match
Moonshot Kimi K3.1 / K2.5 (164k)
Official KimiTokenizer : 96.17 ms
2.15 ms
0.48 ms
44.7x – 200x faster
328,000 == 328,000
OpenAI cl100k_base (100k)
tiktoken : 67.55 ms
2.11 ms
0.26 – 0.50 ms
32.0x – 259x faster
316,000 == 316,000
OpenAI o200k_base (200k)
tiktoken : 41.56 ms
2.31 ms
0.26 – 0.51 ms
18.0x – 160x faster
312,000 == 312,000
Google Gemma 2 / 3 / 4 256k SP
HF tokenizers 1.0 : 14.85 ms
1.83 ms
0.48 ms
8.1x – 31x faster
368,000 == 368,000
Mistral Tekken 131k
HF tokenizers 1.0 : 10.14 ms
1.97 ms
0.49 ms
5.1x – 20x faster
340,000 == 340,000
Qwen 2.5 / 3 / 4 152k
HF tokenizers 1.0 : 7.60 ms
1.96 ms
0.48 ms
3.9x – 15x faster
332,000 == 332,000
DeepSeek-V4 / V4.1 / V3 128k
HF tokenizers 1.0 : 7.42 ms
1.90 ms
0.49 ms
3.9x – 15x faster
336,000 == 336,000
Meta Llama 3.3 128k
HF tokenizers 1.0 : 7.03 ms
1.85 ms
0.47 ms
3.8x – 15x faster
316,000 == 316,000
RAG XLM-R Unigram Viterbi ( BGE-M3 250k)
HF tokenizers 1.0 : 31.31 ms
6.39 ms
0.28 ms
4.9x – 111x faster
267,092 == 267,092
RAG BERT WordPiece ( BGE / Nomic 30.5k)
HF tokenizers 1.0 : 33.82 ms
9.85 ms
0.45 ms
3.4x – 75x faster
247,307 == 247,307
648 / 648 Official Ground-Truth Certification (162 Repositories, 49 Vocabularies)
In addition to the flagship matrix below, anytok v0.4.1 is continuously audited across all 162 public official Hugging Face tokenizer.json repositories spanning OpenRouter ( 473/473 ), the Ollama Library ( 278/278 ), and top RAG Embedding suites ( 162 repositories x 4 multilingual/code/JSON/prose corpora = 648 / 648 tests at 100.0000% exact parity, +0 token difference ), including 2026 vocabulary upgrades ( Qwen 3.5/3.8/4 248k, Mistral-Large-4 205k, Gemma-4 262k, Nemotron-3/3.5 Tekken, Cohere Command-A-Plus 255k, Tencent HY4 / HY-MT2 120k, Baidu ERNIE-5.5 201k, Liquid LFM-2.5/3 125k, InclusionAI Ling-3.2 157k, IBM Granite-4.2 100k, ModernBERT 50.3k, InternLM-2 92.5k, LG EXAONE 3.5 102k, Nanbeige-4.3 166k, BERT WordPiece 30.5k, and XLM-RoBERTa Unigram Viterbi 250k).
Every row below was tested directly against its official upstream reference library ( tiktoken , Moonshot tokenization_kimi.py , or Hugging Face tokenizers 1.0 CompiledTokenizer loaded from the official Hugging Face repository's tokenizer.json ). Format: anytok / official (diff) .
Open-Vocabulary Exactness vs Closed Proprietary Tokenizers ( IsExactModel )
Bit-for-Bit Exact ( IsExactModel == true ) : All models with published official vocabularies ( OpenAI o200k / cl100k / r50k /

[truncated]
