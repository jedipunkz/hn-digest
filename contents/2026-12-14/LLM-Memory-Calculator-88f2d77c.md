---
source: "https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/"
hn_url: "https://news.ycombinator.com/item?id=50891904"
title: "LLM Memory Calculator"
article_title: "LLM Memory Calculator | Sebastian Raschka, PhD"
image: "https://sebastianraschka.com/llm-architecture-gallery/images/hero/memory-calculator.webp"
author: "sonabinu"
captured_at: "2026-12-14T16:56:26Z"
capture_tool: "hn-digest"
hn_id: 50891904
score: 3
comments: 0
posted_at: "2026-12-14T16:01:18Z"
tags:
  - hacker-news
---

# LLM Memory Calculator

- HN: [50891904](https://news.ycombinator.com/item?id=50891904)
- Source: [sebastianraschka.com](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/)
- Score: 3
- Comments: 0
- Posted: 2026-12-14T16:01:18Z

## Translation

Title: LLM Memory Calculator
Article title: LLM Memory Calculator | Sebastian Raschka, PhD
Description: Estimate LLM weight and KV-cache memory and find the highest-scoring models within your GPU budget using Artificial Analysis scores.

Article text:
Skip to main content
Sebastian
Raschka
-->
Home
Blog
Blog -->
Books
AI Newsletter -->
Courses
LLM Gallery
LLMs From Scratch
Reasoning Models
Talks
More
From Scratch
Blog Archive
X / Twitter Archive
Research
About
Contact -->
More -->
LLM Memory Calculator
Estimate inference memory or find the highest-scoring models for your GPU .
Enable JavaScript to use the calculator. The formulas and assumptions below are available without JavaScript.
Compare model
AliceAI-Foundation 80B-A3B-Base
Amazon Ergo 1.1T-A55B
Antares 1B
Arcee AI Trinity Large 400B
BTL-3 27B
Command A+ 218B-A25B
DR-Tulu2 4B
Datology XL 30B-A3B
DeepSeek R1
DeepSeek V3
DeepSeek V3.2
DeepSeek V4-Flash
DeepSeek V4-Pro
DeepSeek V4.1-Flash
Domyn Edge 3.93B
Dory1.0 4B
ERNIE 5.5 Flash Base
Ember-1
GLM-4.5 355B
GLM-4.5-Air
GLM-4.7 355B
GLM-5 744B
GLM-5.1
GLM-5.2
GLM-5.3-Flash
GLM-5.4
GPT-2 XL 1.5B
GPT-OSS 120B
GPT-OSS 20B
Gemma 3 270M
Gemma 3 27B
Gemma 4 12B
Gemma 4 26B-A4B
Gemma 4 31B
Gemma 4 E2B
Gemma 4 E4B
GigaChat 4 708B-A41B
Granite 4.1 30B
Grok 2.5 270B
INTELLECT-3
InfiX-V1 209B-A14B
Inkling
Inkling 2 Mini
Inkling 2 Small
Instella-MoE 16B-A3B
JetBrains Mellum2 Thinking 12B-A2.5B
Kimi K2
Kimi K2.5
Kimi K2.6
Kimi K2.7 Code
Kimi K3
Kimi K3.1 Pro
Kimi Linear 48B-A3B
Kolibri-1 78B
LFM2.5 1.2B
LFM2.5 350M
LFM2.5 8B-A1B
LFM3 1.7B
Laguna S 2.1
Laguna XS 2.1
Laguna XS.2
Ling 2.5 1T
Ling 2.6 1T
Ling 3.0 Flash
Ling 3.1 Flash
Llama 3 8B
Llama 3.2 1B
Llama 3.2 3B
Llama 4 Maverick
LongCat-2.5 1.6T-A48B
LongCat-Flash-Lite 68.5B-A3B
Marin Mochi 535B-A23B
MiniMax M2 230B
MiniMax M2.5 230B
MiniMax M2.7 230B
MiniMax M3 428B
MiniMax M3.1-Flash 428B
MiniMax M4 2.74T-A66B
Mistral Large 3
Mistral Large 4
Mistral Small 3.1 24B
Mistral Small 4
Motif 3 Beta
Muse Glimmer 30B
Muse Spark Open 816B-A42B
Naive-N0.5-Flash 309B
Nanbeige 4.1 3B
Nanbeige 4.2 3B
Nanbeige 4.3 33B
Nemotron 3 Nano 30B-A3B
Nemotron 3 Nano 4B
Nemotron 3 Super 120B-A12B
Nemotron 3 Ultra 550B-A55B
Nemotron 3.5 Lightning 30B-A3B
Nemotron 3.5 Super VL 120B-A12B
North Mini Code 30B-A3B
Nous Research Arete 27B
OLMo 2 7B
OLMo 3 32B
OLMo 3 7B
Olala v1.0 Mini 7A1B
Olmicro 2.7B
OpenEuroLLM Prelude 9B
Ornith 1.5 35B-A3B
Ouro-Thinking 2.6B
Phi-4
Qwen3 0.6B
Qwen3 235B-A22B
Qwen3 30B-A3B
Qwen3 32B
Qwen3 4B
Qwen3 8B
Qwen3 Coder Flash 30B-A3B
Qwen3 Next 80B-A3B
Qwen3.5 397B
Qwen3.6 27B
Qwen3.6 35B-A3B
Qwen3.8 27B
Qwen3.8-Flash-Next 125B-A6B
Qwen4 35B-A3B
Recursive Flint 40B-A2.5B
Reflection Beam 501B
Sarvam 105B
S
[truncated]
Count prompt and generated tokens per sequence.
Leave room for activations, quantization metadata, and runtime buffers.
Estimates exclude runtime overhead.
Select a row to change the context length.
Select a model to load it in the calculator. Remaining memory includes your reserve.
Artificial Analysis scores apply to the evaluated model, which may use a different precision. Actual memory use depends on your inference software.
Let's say we want to run Qwen3 8B in BF16. My back-of-the-envelope estimate for the weights is 8 billion parameters × 2 bytes = 16 GB. So why does this drop to 14.90 when I switch to GiB?
It's the little “i” in GiB. One GB is 10 9 bytes. One GiB is 2 30 bytes. So, 16 billion bytes ÷ 2 30 ≈ 14.90 GiB.
Suppose we feed Qwen3 a 3,072-token prompt and it generates another 1,024 tokens. That's 4K. Now try 4K with a batch size of 8 and 32K with a batch size of 1. You should get 20.83 GB (19.40 GiB) in both cases. We load the weights once, and either way we cache the keys and values for 32,768 tokens.
Weight bytes = parameter count × weight bits ÷ 8
KV-cache bytes = cached elements per token × context tokens × batch size × cache bits ÷ 8
In both equations, we multiply the number of elements by the number of bits we use to store each one. We divide by 8 to convert bits to bytes. That's how I got the 2 bytes per parameter for BF16 above (16 ÷ 8 = 2).
I use the rounded parameter counts from the gallery (M, B, and T for million, billion, and trillion). For the KV cache, I count how many elements we store for each token.
For example, Qwen3 8B caches 73,728 elements per token. I'll walk through that calculation below . In BF16, that's 73,728 × 2 = 147,456 bytes, or 144 KiB per token. With an 8-bit KV cache, we can skip the multiplication by 2. Each of the 73,728 elements takes up 1 byte, which gives us 72 KiB per token.
By the way, which number would you plug into the first equation for Qwen3 30B-A3B? This mixture-of-experts (MoE) model uses about 3B parameters per token. But the next token may use different experts, so I keep all 30B parameters in the calculation (60 GB in BF16).
To find models for your GPU, enter a memory budget and select Find models for my GPU . For example, with 24 GB and a 10% reserve , I allow 21.6 GB for the weights and KV cache. You can adjust the reserve to leave more or less room for the other tensors.
I rank up to five models using the index you select. If two models have the same score, I list the one that needs less memory first. I skip models without a score, a complete memory estimate, or a large enough context window. I use the native context length for models with optional YaRN scaling.
Compare model assumes you run one model at a time with the same settings and GPU budget. Only the displayed results are rounded.
By default, I assume all the weights are on a single GPU. In the Qwen3 8B example, we'd have 24 − 20.83 = 3.17 GB left on a 24 GB GPU. Some of that goes toward the activations and temporary buffers we need to process the prompt (prefill) and generate tokens. The memory allocator may also reserve more memory than we use.
Qwen4 35B-A3B has 35B parameters in the core model and another 20B in the n-gram lookup tables. At 4 bits per weight, the tables alone take up 20 billion × 4 ÷ 8 = 10 GB. Open this Qwen4 example and uncheck Offload n-gram tables . The weight estimate goes up by 10 GB, and the KV cache stays the same.
I assume the entire table can be offloaded. In practice, your inference software may keep some rows on the GPU. Also, if your CPU and GPU share the same memory, moving the table to CPU RAM won't free up any of it. On my DGX Spark, I left the table on the SSD and loaded the rows as needed.
If all 8 prompts in our 4K example start with the same 512-token system prompt, I count those 512 tokens 8 times, once in each sequence's KV cache . (I'm ignoring prefix sharing and beam search here.)
When I don't have the window or chunk size for each layer, I count the full sequence. For example, a layer with a 4K sliding window only needs the last 4K tokens of a 32K sequence if your inference library discards older entries . For Tencent Hy4-flash, I count all 32K tokens in the 12 global layers and only the last 512 in the 30 sliding-window layers.
The per-layer calculations count shared keys once and include the keys saved by sparse attention indexers. I left out temporary index buffers, fixed recurrent state, and optional multi-token prediction layers.
Example: How much KV cache does Qwen3 8B need at 32K tokens?
In my KV cache article , I showed how we can preallocate two tensors, cache_k and cache_v . For a single 32K sequence in Qwen3 8B, each would have the shape (1, 8, 32768, 128) .
You may wonder where the 8 comes from given that Qwen3 8B has 32 query heads . With grouped-query attention (GQA), heads 1 to 4 share the same keys and values, heads 5 to 8 share another set, and so forth. So, we only need 32 ÷ 4 = 8 KV heads.
For each token, we store 8 × 128 = 1,024 entries in cache_k and just as many in cache_v . Across all 36 transformer blocks, that's 36 × 2 × 1,024 = 73,728 cached elements per token.
Plugging these numbers into the second equation, we get 73,728 × 32,768 × 1 × 16 ÷ 8 = 4,831,838,208 bytes, or 4.5 GiB of BF16 KV cache (36 GiB for a batch of 8). Adding the 14.90 GiB for the weights gives us the 19.40 GiB from the example above.
Open the calculator with these Qwen3 8B settings and change just the weight precision to 4-bit. Now the KV cache (4.5 GiB) is larger than the model weights (3.73 GiB)!
Of course, 3.73 GiB assumes exactly 4 bits per weight. We still have to store the scaling factors somewhere, for example. I also left out zero points, padding, and the extra memory for any weights we keep at a higher precision.
With the weights still at 4 bits, try changing the KV cache precision to 8 bits. Now the weights are larger again (3.73 GiB versus 4.5 ÷ 2 = 2.25 GiB for the KV cache). Whether you can actually use this combination depends on your model and inference library.

## Original Extract

Estimate LLM weight and KV-cache memory and find the highest-scoring models within your GPU budget using Artificial Analysis scores.

Skip to main content
Sebastian
Raschka
-->
Home
Blog
Blog -->
Books
AI Newsletter -->
Courses
LLM Gallery
LLMs From Scratch
Reasoning Models
Talks
More
From Scratch
Blog Archive
X / Twitter Archive
Research
About
Contact -->
More -->
LLM Memory Calculator
Estimate inference memory or find the highest-scoring models for your GPU .
Enable JavaScript to use the calculator. The formulas and assumptions below are available without JavaScript.
Compare model
AliceAI-Foundation 80B-A3B-Base
Amazon Ergo 1.1T-A55B
Antares 1B
Arcee AI Trinity Large 400B
BTL-3 27B
Command A+ 218B-A25B
DR-Tulu2 4B
Datology XL 30B-A3B
DeepSeek R1
DeepSeek V3
DeepSeek V3.2
DeepSeek V4-Flash
DeepSeek V4-Pro
DeepSeek V4.1-Flash
Domyn Edge 3.93B
Dory1.0 4B
ERNIE 5.5 Flash Base
Ember-1
GLM-4.5 355B
GLM-4.5-Air
GLM-4.7 355B
GLM-5 744B
GLM-5.1
GLM-5.2
GLM-5.3-Flash
GLM-5.4
GPT-2 XL 1.5B
GPT-OSS 120B
GPT-OSS 20B
Gemma 3 270M
Gemma 3 27B
Gemma 4 12B
Gemma 4 26B-A4B
Gemma 4 31B
Gemma 4 E2B
Gemma 4 E4B
GigaChat 4 708B-A41B
Granite 4.1 30B
Grok 2.5 270B
INTELLECT-3
InfiX-V1 209B-A14B
Inkling
Inkling 2 Mini
Inkling 2 Small
Instella-MoE 16B-A3B
JetBrains Mellum2 Thinking 12B-A2.5B
Kimi K2
Kimi K2.5
Kimi K2.6
Kimi K2.7 Code
Kimi K3
Kimi K3.1 Pro
Kimi Linear 48B-A3B
Kolibri-1 78B
LFM2.5 1.2B
LFM2.5 350M
LFM2.5 8B-A1B
LFM3 1.7B
Laguna S 2.1
Laguna XS 2.1
Laguna XS.2
Ling 2.5 1T
Ling 2.6 1T
Ling 3.0 Flash
Ling 3.1 Flash
Llama 3 8B
Llama 3.2 1B
Llama 3.2 3B
Llama 4 Maverick
LongCat-2.5 1.6T-A48B
LongCat-Flash-Lite 68.5B-A3B
Marin Mochi 535B-A23B
MiniMax M2 230B
MiniMax M2.5 230B
MiniMax M2.7 230B
MiniMax M3 428B
MiniMax M3.1-Flash 428B
MiniMax M4 2.74T-A66B
Mistral Large 3
Mistral Large 4
Mistral Small 3.1 24B
Mistral Small 4
Motif 3 Beta
Muse Glimmer 30B
Muse Spark Open 816B-A42B
Naive-N0.5-Flash 309B
Nanbeige 4.1 3B
Nanbeige 4.2 3B
Nanbeige 4.3 33B
Nemotron 3 Nano 30B-A3B
Nemotron 3 Nano 4B
Nemotron 3 Super 120B-A12B
Nemotron 3 Ultra 550B-A55B
Nemotron 3.5 Lightning 30B-A3B
Nemotron 3.5 Super VL 120B-A12B
North Mini Code 30B-A3B
Nous Research Arete 27B
OLMo 2 7B
OLMo 3 32B
OLMo 3 7B
Olala v1.0 Mini 7A1B
Olmicro 2.7B
OpenEuroLLM Prelude 9B
Ornith 1.5 35B-A3B
Ouro-Thinking 2.6B
Phi-4
Qwen3 0.6B
Qwen3 235B-A22B
Qwen3 30B-A3B
Qwen3 32B
Qwen3 4B
Qwen3 8B
Qwen3 Coder Flash 30B-A3B
Qwen3 Next 80B-A3B
Qwen3.5 397B
Qwen3.6 27B
Qwen3.6 35B-A3B
Qwen3.8 27B
Qwen3.8-Flash-Next 125B-A6B
Qwen4 35B-A3B
Recursive Flint 40B-A2.5B
Reflection Beam 501B
Sarvam 105B
S
[truncated]
Count prompt and generated tokens per sequence.
Leave room for activations, quantization metadata, and runtime buffers.
Estimates exclude runtime overhead.
Select a row to change the context length.
Select a model to load it in the calculator. Remaining memory includes your reserve.
Artificial Analysis scores apply to the evaluated model, which may use a different precision. Actual memory use depends on your inference software.
Let's say we want to run Qwen3 8B in BF16. My back-of-the-envelope estimate for the weights is 8 billion parameters × 2 bytes = 16 GB. So why does this drop to 14.90 when I switch to GiB?
It's the little “i” in GiB. One GB is 10 9 bytes. One GiB is 2 30 bytes. So, 16 billion bytes ÷ 2 30 ≈ 14.90 GiB.
Suppose we feed Qwen3 a 3,072-token prompt and it generates another 1,024 tokens. That's 4K. Now try 4K with a batch size of 8 and 32K with a batch size of 1. You should get 20.83 GB (19.40 GiB) in both cases. We load the weights once, and either way we cache the keys and values for 32,768 tokens.
Weight bytes = parameter count × weight bits ÷ 8
KV-cache bytes = cached elements per token × context tokens × batch size × cache bits ÷ 8
In both equations, we multiply the number of elements by the number of bits we use to store each one. We divide by 8 to convert bits to bytes. That's how I got the 2 bytes per parameter for BF16 above (16 ÷ 8 = 2).
I use the rounded parameter counts from the gallery (M, B, and T for million, billion, and trillion). For the KV cache, I count how many elements we store for each token.
For example, Qwen3 8B caches 73,728 elements per token. I'll walk through that calculation below . In BF16, that's 73,728 × 2 = 147,456 bytes, or 144 KiB per token. With an 8-bit KV cache, we can skip the multiplication by 2. Each of the 73,728 elements takes up 1 byte, which gives us 72 KiB per token.
By the way, which number would you plug into the first equation for Qwen3 30B-A3B? This mixture-of-experts (MoE) model uses about 3B parameters per token. But the next token may use different experts, so I keep all 30B parameters in the calculation (60 GB in BF16).
To find models for your GPU, enter a memory budget and select Find models for my GPU . For example, with 24 GB and a 10% reserve , I allow 21.6 GB for the weights and KV cache. You can adjust the reserve to leave more or less room for the other tensors.
I rank up to five models using the index you select. If two models have the same score, I list the one that needs less memory first. I skip models without a score, a complete memory estimate, or a large enough context window. I use the native context length for models with optional YaRN scaling.
Compare model assumes you run one model at a time with the same settings and GPU budget. Only the displayed results are rounded.
By default, I assume all the weights are on a single GPU. In the Qwen3 8B example, we'd have 24 − 20.83 = 3.17 GB left on a 24 GB GPU. Some of that goes toward the activations and temporary buffers we need to process the prompt (prefill) and generate tokens. The memory allocator may also reserve more memory than we use.
Qwen4 35B-A3B has 35B parameters in the core model and another 20B in the n-gram lookup tables. At 4 bits per weight, the tables alone take up 20 billion × 4 ÷ 8 = 10 GB. Open this Qwen4 example and uncheck Offload n-gram tables . The weight estimate goes up by 10 GB, and the KV cache stays the same.
I assume the entire table can be offloaded. In practice, your inference software may keep some rows on the GPU. Also, if your CPU and GPU share the same memory, moving the table to CPU RAM won't free up any of it. On my DGX Spark, I left the table on the SSD and loaded the rows as needed.
If all 8 prompts in our 4K example start with the same 512-token system prompt, I count those 512 tokens 8 times, once in each sequence's KV cache . (I'm ignoring prefix sharing and beam search here.)
When I don't have the window or chunk size for each layer, I count the full sequence. For example, a layer with a 4K sliding window only needs the last 4K tokens of a 32K sequence if your inference library discards older entries . For Tencent Hy4-flash, I count all 32K tokens in the 12 global layers and only the last 512 in the 30 sliding-window layers.
The per-layer calculations count shared keys once and include the keys saved by sparse attention indexers. I left out temporary index buffers, fixed recurrent state, and optional multi-token prediction layers.
Example: How much KV cache does Qwen3 8B need at 32K tokens?
In my KV cache article , I showed how we can preallocate two tensors, cache_k and cache_v . For a single 32K sequence in Qwen3 8B, each would have the shape (1, 8, 32768, 128) .
You may wonder where the 8 comes from given that Qwen3 8B has 32 query heads . With grouped-query attention (GQA), heads 1 to 4 share the same keys and values, heads 5 to 8 share another set, and so forth. So, we only need 32 ÷ 4 = 8 KV heads.
For each token, we store 8 × 128 = 1,024 entries in cache_k and just as many in cache_v . Across all 36 transformer blocks, that's 36 × 2 × 1,024 = 73,728 cached elements per token.
Plugging these numbers into the second equation, we get 73,728 × 32,768 × 1 × 16 ÷ 8 = 4,831,838,208 bytes, or 4.5 GiB of BF16 KV cache (36 GiB for a batch of 8). Adding the 14.90 GiB for the weights gives us the 19.40 GiB from the example above.
Open the calculator with these Qwen3 8B settings and change just the weight precision to 4-bit. Now the KV cache (4.5 GiB) is larger than the model weights (3.73 GiB)!
Of course, 3.73 GiB assumes exactly 4 bits per weight. We still have to store the scaling factors somewhere, for example. I also left out zero points, padding, and the extra memory for any weights we keep at a higher precision.
With the weights still at 4 bits, try changing the KV cache precision to 8 bits. Now the weights are larger again (3.73 GiB versus 4.5 ÷ 2 = 2.25 GiB for the KV cache). Whether you can actually use this combination depends on your model and inference library.
