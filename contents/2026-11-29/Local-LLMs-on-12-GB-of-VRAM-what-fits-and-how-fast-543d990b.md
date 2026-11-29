---
source: "https://thestacksentinel.com/lab/12gb-vram/"
hn_url: "https://news.ycombinator.com/item?id=50688570"
title: "Local LLMs on 12 GB of VRAM: what fits and how fast"
article_title: "Local LLMs on 12 GB of VRAM: what fits and how fast — The Stack Sentinel"
image: "https://thestacksentinel.com/og-home.png"
author: "nspkord"
captured_at: "2026-11-29T15:11:25Z"
capture_tool: "hn-digest"
hn_id: 50688570
score: 1
comments: 0
posted_at: "2026-11-29T15:03:05Z"
tags:
  - hacker-news
---

# Local LLMs on 12 GB of VRAM: what fits and how fast

- HN: [50688570](https://news.ycombinator.com/item?id=50688570)
- Source: [thestacksentinel.com](https://thestacksentinel.com/lab/12gb-vram/)
- Score: 1
- Comments: 0
- Posted: 2026-11-29T15:03:05Z

## Translation

Title: Local LLMs on 12 GB of VRAM: what fits and how fast
Article title: Local LLMs on 12 GB of VRAM: what fits and how fast — The Stack Sentinel
Description: What fits a 12 GB GPU and how fast it runs: Qwen3 1.7B, Gemma 4 12B and Qwen3 14B at up to 32,768 tokens of context with every KV cache type, measured with llama.cpp b12723 on our NVIDIA GeForce RTX 4070 SUPER.

Article text:
Local LLMs on 12 GB of VRAM: what fits and how fast — The Stack Sentinel Skip to content THE STACK SENTINEL . Lab Latest Topics AI Security Languages DevOps Web Databases Backend Developer Tools All topics AI Security Languages DevOps Web Databases Backend Developer Tools Node.js Formats About Saved Light theme Search articles / All Release breakdowns Releases Migration guides Migrations Comparisons Comparisons Explainers Explainers News News Security analyses Security Lab reports Lab Home / Lab / 12 GB VRAM Lab Reference · NVIDIA GeForce RTX 4070 SUPER with 12 GB
Local LLMs on 12 GB of VRAM: what fits and how fast
Which local LLMs fit on a 12 GB card, and how fast do they run? We measured Qwen3 1.7B Q4_K_M, Gemma 4 12B Q4_0 and Qwen3 14B Q4_K_M with the KV cache in f16, q8_0 and q4_0, from an empty context to 32,768 tokens, every layer on the GPU, all with llama.cpp b12723 in one run.
Card NVIDIA GeForce RTX 4070 SUPER with 12 GB
Matrix 3 models × 3 KV cache types
Self-test 0.2% largest difference
What fits Speed How we tested Raw data (JSON)
Qwen3 1.7B Q4_K_M fits 32,768 tokens of context with every KV cache type we tried (f16, q8_0, q4_0), at most 4.9 GB.
Gemma 4 12B Q4_0 fits 32,768 tokens of context with every KV cache type we tried (f16, q8_0, q4_0), at most 8.2 GB.
Qwen3 14B Q4_K_M fits 16,384 tokens of context with a KV cache in f16 (10.9 GB); 32,768 tokens fit with q8_0 (11.0 GB) or q4_0 (9.7 GB).
Writing with 16,384 tokens already in the context against none (KV cache f16): Qwen3 1.7B −54.7%, Gemma 4 12B −7.9%, Qwen3 14B −20.6%.
Against f16, a KV cache in q8_0 changed prompt reading by −9.0% to −0.9% and writing by −7.3% to +40.9% (the most: Qwen3 1.7B at 32,768 tokens, +40.9%).
Against f16, a KV cache in q4_0 changed prompt reading by −6.0% to 0.0% and writing by −5.5% to +61.6% (the most: Qwen3 1.7B at 32,768 tokens, +61.6%).
A setting fits when what llama.cpp allocates on the card (weights, KV cache, compute buffer) stays within 11.24 GB: the card's 11.99 GB less 0.75 GB that the CUDA runtime and the Windows desktop keep. Past the card's memory, Windows moves the rest into system memory and generation crawls, so we stop such a test and count it as not fitting. Each bar shows the card's memory at the longest context that fits.
32K tokens with every KV cache type
KV q8_0 32,768 tokens · 3.2 GB
KV q4_0 32,768 tokens · 2.4 GB
32K tokens with every KV cache type
KV q8_0 32,768 tokens · 7.8 GB
KV q4_0 32,768 tokens · 7.5 GB
32K with q8_0 or q4_0 · 16K with f16
KV f16 16,384 tokens · 10.9 GB
KV q8_0 32,768 tokens · 11.0 GB
KV q4_0 32,768 tokens · 9.7 GB
What llama.cpp allocated to write 128 tokens with this many tokens already in the context, in GB of 1,024 MiB; a hollow mark is a test that did not fit, at what it asked for. One scale for all three charts.
11.24 GB limit 0 GB 4 GB 8 GB 12 GB 4K 16K 32K Qwen3 1.7B Q4_K_M, KV cache f16, 4,096 tokens: 1.8 GB, fits Qwen3 1.7B Q4_K_M, KV cache f16, 16,384 tokens: 3.1 GB, fits Qwen3 1.7B Q4_K_M, KV cache f16, 32,768 tokens: 4.9 GB, fits Qwen3 1.7B Q4_K_M, KV cache q8_0, 4,096 tokens: 1.6 GB, fits Qwen3 1.7B Q4_K_M, KV cache q8_0, 16,384 tokens: 2.3 GB, fits Qwen3 1.7B Q4_K_M, KV cache q8_0, 32,768 tokens: 3.2 GB, fits Qwen3 1.7B Q4_K_M, KV cache q4_0, 4,096 tokens: 1.5 GB, fits Qwen3 1.7B Q4_K_M, KV cache q4_0, 16,384 tokens: 1.8 GB, fits Qwen3 1.7B Q4_K_M, KV cache q4_0, 32,768 tokens: 2.4 GB, fits Gemma 4 12B Q4_0 6.7 GB file 11.24 GB limit 0 GB 4 GB 8 GB 12 GB 4K 16K 32K Gemma 4 12B Q4_0, KV cache f16, 4,096 tokens: 7.8 GB, fits Gemma 4 12B Q4_0, KV cache f16, 16,384 tokens: 8.0 GB, fits Gemma 4 12B Q4_0, KV cache f16, 32,768 tokens: 8.2 GB, fits Gemma 4 12B Q4_0, KV cache q8_0, 4,096 tokens: 7.5 GB, fits Gemma 4 12B Q4_0, KV cache q8_0, 16,384 tokens: 7.6 GB, fits Gemma 4 12B Q4_0, KV cache q8_0, 32,768 tokens: 7.8 GB, fits Gemma 4 12B Q4_0, KV cache q4_0, 4,096 tokens: 7.4 GB, fits Gemma 4 12B Q4_0, KV cache q4_0, 16,384 tokens: 7.5 GB, fits Gemma 4 12B Q4_0, KV cache q4_0, 32,768 tokens: 7.5 GB, fits Qwen3 14B Q4_K_M 8.4 GB file 11.24 GB limit 0 GB 4 GB 8 GB 12 GB 4K 16K 32K Qwen3 14B Q4_K_M, KV cache f16, 4,096 tokens: 9.0 GB, fits Qwen3 14B Q4_K_M, KV cache f16, 16,384 tokens: 10.9 GB, fits Qwen3 14B Q4_K_M, KV cache f16, 32,768 tokens: 13.4 GB, does not fit Qwen3 14B Q4_K_M, KV cache q8_0, 4,096 tokens: 8.7 GB, fits Qwen3 14B Q4_K_M, KV cache q8_0, 16,384 tokens: 9.7 GB, fits Qwen3 14B Q4_K_M, KV cache q8_0, 32,768 tokens: 11.0 GB, fits Qwen3 14B Q4_K_M, KV cache q4_0, 4,096 tokens: 8.5 GB, fits Qwen3 14B Q4_K_M, KV cache q4_0, 16,384 tokens: 9.0 GB, fits Qwen3 14B Q4_K_M, KV cache q4_0, 32,768 tokens: 9.7 GB, fits Speed
Writing slows as the context fills
Tokens per second to write 128 tokens with the context empty or already holding 4K, 16K or 32K tokens. Each chart has its own scale; a cross marks a test that does not fit.
0 125 250 375 500 Empty 4K 16K 32K Qwen3 1.7B Q4_K_M, KV cache f16, writing in an empty context: 293 tokens/s ±0.2% Qwen3 1.7B Q4_K_M, KV cache f16, writing after 4,096 tokens: 226 tokens/s ±0.2% Qwen3 1.7B Q4_K_M, KV cache f16, writing after 16,384 tokens: 133 tokens/s ±0.0% Qwen3 1.7B Q4_K_M, KV cache f16, writing after 32,768 tokens: 87.3 tokens/s ±0.1% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing in an empty context: 277 tokens/s ±0.8% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing after 4,096 tokens: 237 tokens/s ±0.2% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing after 16,384 tokens: 168 tokens/s ±0.5% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing after 32,768 tokens: 123 tokens/s ±0.1% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing in an empty context: 277 tokens/s ±0.4% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing after 4,096 tokens: 242 tokens/s ±0.6% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing after 16,384 tokens: 183 tokens/s ±0.4% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing after 32,768 tokens: 141 tokens/s ±0.1% Gemma 4 12B Q4_0 tokens per second 0 25 50 75 100 Empty 4K 16K 32K Gemma 4 12B Q4_0, KV cache f16, writing in an empty context: 56.9 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache f16, writing after 4,096 tokens: 53.6 tokens/s ±0.0% Gemma 4 12B Q4_0, KV cache f16, writing after 16,384 tokens: 52.4 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache f16, writing after 32,768 tokens: 50.8 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache q8_0, writing in an empty context: 55.4 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache q8_0, writing after 4,096 tokens: 53.0 tokens/s ±0.0% Gemma 4 12B Q4_0, KV cache q8_0, writing after 16,384 tokens: 51.0 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache q8_0, writing after 32,768 tokens: 47.1 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache q4_0, writing in an empty context: 55.4 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache q4_0, writing after 4,096 tokens: 53.6 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache q4_0, writing after 16,384 tokens: 51.3 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cach
[truncated]
Tokens per second to process the prompt, every model and KV cache type on one scale.
Each number is the median of 2 rounds, each the mean of llama-bench's repetitions; ± is the spread between the rounds. A dash: the test does not fit.
Processor AMD Ryzen 7 7800X3D (8 cores, 16 threads)
Graphics card NVIDIA GeForce RTX 4070 SUPER (driver 621.01)
System Windows 11 Pro, Docker Desktop (WSL 2)
Containers Docker Engine 29.9.3
llama.cpp b12723 ghcr.io/ggml-org/llama.cpp:full-cuda-b12723 sha256:1c72cbe908cb…
Self-test Qwen3 14B Q4_K_M, KV cache q8_0, twice a round in separate containers: the largest difference over 6 tests was 0.2%, none of them clear.
llama-bench from llama.cpp b12723 in its official CUDA image, every layer on the GPU (-ngl 99), flash attention on, 3 repetitions a test; each repetition of a writing test fills a context of its own
Median of 2 rounds; the setting that starts each round rotates, and every call loads the model again in a fresh container
What fits: llama-bench -v reports what llama.cpp allocates on the card for each test (weights, KV cache, compute buffer). A test that asks for more than 11.24 GB, the card's 11.99 GB less 0.75 GB for the CUDA runtime and the Windows desktop, is stopped there and does not fit: past the card's memory the Windows driver moves the rest into system memory, and the test crawls
GB of 1,024 MiB, as nvidia-smi and Windows count them; Hugging Face lists the files in GB of 1,000 MB
Models: GGUF files from ggml-org on Hugging Face (Apache-2.0), read-only from the PC
The card ran its cores at 2,700 MHz under load, the median of 318 readings with it busy; a card at other clocks is faster or slower
Before the tests the Windows desktop held 0.4–0.7 GB of the card; the driver moves some of it out when a test needs the room.
docker run --rm --gpus all -v ./models:/models:ro --entrypoint /app/llama-bench ghcr.io/ggml-org/llama.cpp:full-cuda-b12723 -m /models/Qwen3-14B-Q4_K_M.gguf -ngl 99 -fa 1 -ctk q8_0 -ctv q8_0 -r 3 -p 512,4096 -n 0 -v
Writing: the same with -p 0 -n 128 -r 1 -d 0,0,0,4096,4096,4096,16384,16384,16384,32768,32768,32768 (each repetition in a context of its own); -v prints the buffer sizes
Other settings: -ctk and -ctv f16, q8_0 or q4_0; other models: their file after -m
Model Qwen3 1.7B Q4_K_M: https://huggingface.co/ggml-org/Qwen3-1.7B-GGUF (Qwen3-1.7B-Q4_K_M.gguf)
Model Gemma 4 12B Q4_0: https://huggingface.co/ggml-org/gemma-4-12B-it-GGUF (gemma-4-12B-it-Q4_0.gguf)
Model Qwen3 14B Q4_K_M: https://huggingface.co/ggml-org/Qwen3-14B-GGUF (Qwen3-14B-Q4_K_M.gguf) Limits
One card: an NVIDIA GeForce RTX 4070 SUPER with 12 GB under Windows 11 and WSL 2, with the Windows desktop on it; a card without a desktop (a Linux server) has more of its memory free, and another driver or system may behave differently.
llama-bench's synthetic prompts with its default batch sizes (2,048 tokens, micro-batches of 512): a chat server with other batch sizes, several conversations at once or an image encoder needs more memory.
One quantization of each model: a larger one needs more memory, a smaller one less, and may answer worse.
Raw data (JSON) · How we test · Every llama.cpp build we measured
github.com /ggml-org/llama.cpp/releases/tag/b12723
huggingface.co /ggml-org/Qwen3-1.7B-GGUF
huggingface.co /ggml-org/gemma-4-12B-it-GGUF
huggingface.co /ggml-org/Qwen3-14B-GGUF

## Original Extract

What fits a 12 GB GPU and how fast it runs: Qwen3 1.7B, Gemma 4 12B and Qwen3 14B at up to 32,768 tokens of context with every KV cache type, measured with llama.cpp b12723 on our NVIDIA GeForce RTX 4070 SUPER.

Local LLMs on 12 GB of VRAM: what fits and how fast — The Stack Sentinel Skip to content THE STACK SENTINEL . Lab Latest Topics AI Security Languages DevOps Web Databases Backend Developer Tools All topics AI Security Languages DevOps Web Databases Backend Developer Tools Node.js Formats About Saved Light theme Search articles / All Release breakdowns Releases Migration guides Migrations Comparisons Comparisons Explainers Explainers News News Security analyses Security Lab reports Lab Home / Lab / 12 GB VRAM Lab Reference · NVIDIA GeForce RTX 4070 SUPER with 12 GB
Local LLMs on 12 GB of VRAM: what fits and how fast
Which local LLMs fit on a 12 GB card, and how fast do they run? We measured Qwen3 1.7B Q4_K_M, Gemma 4 12B Q4_0 and Qwen3 14B Q4_K_M with the KV cache in f16, q8_0 and q4_0, from an empty context to 32,768 tokens, every layer on the GPU, all with llama.cpp b12723 in one run.
Card NVIDIA GeForce RTX 4070 SUPER with 12 GB
Matrix 3 models × 3 KV cache types
Self-test 0.2% largest difference
What fits Speed How we tested Raw data (JSON)
Qwen3 1.7B Q4_K_M fits 32,768 tokens of context with every KV cache type we tried (f16, q8_0, q4_0), at most 4.9 GB.
Gemma 4 12B Q4_0 fits 32,768 tokens of context with every KV cache type we tried (f16, q8_0, q4_0), at most 8.2 GB.
Qwen3 14B Q4_K_M fits 16,384 tokens of context with a KV cache in f16 (10.9 GB); 32,768 tokens fit with q8_0 (11.0 GB) or q4_0 (9.7 GB).
Writing with 16,384 tokens already in the context against none (KV cache f16): Qwen3 1.7B −54.7%, Gemma 4 12B −7.9%, Qwen3 14B −20.6%.
Against f16, a KV cache in q8_0 changed prompt reading by −9.0% to −0.9% and writing by −7.3% to +40.9% (the most: Qwen3 1.7B at 32,768 tokens, +40.9%).
Against f16, a KV cache in q4_0 changed prompt reading by −6.0% to 0.0% and writing by −5.5% to +61.6% (the most: Qwen3 1.7B at 32,768 tokens, +61.6%).
A setting fits when what llama.cpp allocates on the card (weights, KV cache, compute buffer) stays within 11.24 GB: the card's 11.99 GB less 0.75 GB that the CUDA runtime and the Windows desktop keep. Past the card's memory, Windows moves the rest into system memory and generation crawls, so we stop such a test and count it as not fitting. Each bar shows the card's memory at the longest context that fits.
32K tokens with every KV cache type
KV q8_0 32,768 tokens · 3.2 GB
KV q4_0 32,768 tokens · 2.4 GB
32K tokens with every KV cache type
KV q8_0 32,768 tokens · 7.8 GB
KV q4_0 32,768 tokens · 7.5 GB
32K with q8_0 or q4_0 · 16K with f16
KV f16 16,384 tokens · 10.9 GB
KV q8_0 32,768 tokens · 11.0 GB
KV q4_0 32,768 tokens · 9.7 GB
What llama.cpp allocated to write 128 tokens with this many tokens already in the context, in GB of 1,024 MiB; a hollow mark is a test that did not fit, at what it asked for. One scale for all three charts.
11.24 GB limit 0 GB 4 GB 8 GB 12 GB 4K 16K 32K Qwen3 1.7B Q4_K_M, KV cache f16, 4,096 tokens: 1.8 GB, fits Qwen3 1.7B Q4_K_M, KV cache f16, 16,384 tokens: 3.1 GB, fits Qwen3 1.7B Q4_K_M, KV cache f16, 32,768 tokens: 4.9 GB, fits Qwen3 1.7B Q4_K_M, KV cache q8_0, 4,096 tokens: 1.6 GB, fits Qwen3 1.7B Q4_K_M, KV cache q8_0, 16,384 tokens: 2.3 GB, fits Qwen3 1.7B Q4_K_M, KV cache q8_0, 32,768 tokens: 3.2 GB, fits Qwen3 1.7B Q4_K_M, KV cache q4_0, 4,096 tokens: 1.5 GB, fits Qwen3 1.7B Q4_K_M, KV cache q4_0, 16,384 tokens: 1.8 GB, fits Qwen3 1.7B Q4_K_M, KV cache q4_0, 32,768 tokens: 2.4 GB, fits Gemma 4 12B Q4_0 6.7 GB file 11.24 GB limit 0 GB 4 GB 8 GB 12 GB 4K 16K 32K Gemma 4 12B Q4_0, KV cache f16, 4,096 tokens: 7.8 GB, fits Gemma 4 12B Q4_0, KV cache f16, 16,384 tokens: 8.0 GB, fits Gemma 4 12B Q4_0, KV cache f16, 32,768 tokens: 8.2 GB, fits Gemma 4 12B Q4_0, KV cache q8_0, 4,096 tokens: 7.5 GB, fits Gemma 4 12B Q4_0, KV cache q8_0, 16,384 tokens: 7.6 GB, fits Gemma 4 12B Q4_0, KV cache q8_0, 32,768 tokens: 7.8 GB, fits Gemma 4 12B Q4_0, KV cache q4_0, 4,096 tokens: 7.4 GB, fits Gemma 4 12B Q4_0, KV cache q4_0, 16,384 tokens: 7.5 GB, fits Gemma 4 12B Q4_0, KV cache q4_0, 32,768 tokens: 7.5 GB, fits Qwen3 14B Q4_K_M 8.4 GB file 11.24 GB limit 0 GB 4 GB 8 GB 12 GB 4K 16K 32K Qwen3 14B Q4_K_M, KV cache f16, 4,096 tokens: 9.0 GB, fits Qwen3 14B Q4_K_M, KV cache f16, 16,384 tokens: 10.9 GB, fits Qwen3 14B Q4_K_M, KV cache f16, 32,768 tokens: 13.4 GB, does not fit Qwen3 14B Q4_K_M, KV cache q8_0, 4,096 tokens: 8.7 GB, fits Qwen3 14B Q4_K_M, KV cache q8_0, 16,384 tokens: 9.7 GB, fits Qwen3 14B Q4_K_M, KV cache q8_0, 32,768 tokens: 11.0 GB, fits Qwen3 14B Q4_K_M, KV cache q4_0, 4,096 tokens: 8.5 GB, fits Qwen3 14B Q4_K_M, KV cache q4_0, 16,384 tokens: 9.0 GB, fits Qwen3 14B Q4_K_M, KV cache q4_0, 32,768 tokens: 9.7 GB, fits Speed
Writing slows as the context fills
Tokens per second to write 128 tokens with the context empty or already holding 4K, 16K or 32K tokens. Each chart has its own scale; a cross marks a test that does not fit.
0 125 250 375 500 Empty 4K 16K 32K Qwen3 1.7B Q4_K_M, KV cache f16, writing in an empty context: 293 tokens/s ±0.2% Qwen3 1.7B Q4_K_M, KV cache f16, writing after 4,096 tokens: 226 tokens/s ±0.2% Qwen3 1.7B Q4_K_M, KV cache f16, writing after 16,384 tokens: 133 tokens/s ±0.0% Qwen3 1.7B Q4_K_M, KV cache f16, writing after 32,768 tokens: 87.3 tokens/s ±0.1% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing in an empty context: 277 tokens/s ±0.8% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing after 4,096 tokens: 237 tokens/s ±0.2% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing after 16,384 tokens: 168 tokens/s ±0.5% Qwen3 1.7B Q4_K_M, KV cache q8_0, writing after 32,768 tokens: 123 tokens/s ±0.1% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing in an empty context: 277 tokens/s ±0.4% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing after 4,096 tokens: 242 tokens/s ±0.6% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing after 16,384 tokens: 183 tokens/s ±0.4% Qwen3 1.7B Q4_K_M, KV cache q4_0, writing after 32,768 tokens: 141 tokens/s ±0.1% Gemma 4 12B Q4_0 tokens per second 0 25 50 75 100 Empty 4K 16K 32K Gemma 4 12B Q4_0, KV cache f16, writing in an empty context: 56.9 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache f16, writing after 4,096 tokens: 53.6 tokens/s ±0.0% Gemma 4 12B Q4_0, KV cache f16, writing after 16,384 tokens: 52.4 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache f16, writing after 32,768 tokens: 50.8 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache q8_0, writing in an empty context: 55.4 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache q8_0, writing after 4,096 tokens: 53.0 tokens/s ±0.0% Gemma 4 12B Q4_0, KV cache q8_0, writing after 16,384 tokens: 51.0 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache q8_0, writing after 32,768 tokens: 47.1 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cache q4_0, writing in an empty context: 55.4 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache q4_0, writing after 4,096 tokens: 53.6 tokens/s ±0.2% Gemma 4 12B Q4_0, KV cache q4_0, writing after 16,384 tokens: 51.3 tokens/s ±0.1% Gemma 4 12B Q4_0, KV cach
[truncated]
Tokens per second to process the prompt, every model and KV cache type on one scale.
Each number is the median of 2 rounds, each the mean of llama-bench's repetitions; ± is the spread between the rounds. A dash: the test does not fit.
Processor AMD Ryzen 7 7800X3D (8 cores, 16 threads)
Graphics card NVIDIA GeForce RTX 4070 SUPER (driver 621.01)
System Windows 11 Pro, Docker Desktop (WSL 2)
Containers Docker Engine 29.9.3
llama.cpp b12723 ghcr.io/ggml-org/llama.cpp:full-cuda-b12723 sha256:1c72cbe908cb…
Self-test Qwen3 14B Q4_K_M, KV cache q8_0, twice a round in separate containers: the largest difference over 6 tests was 0.2%, none of them clear.
llama-bench from llama.cpp b12723 in its official CUDA image, every layer on the GPU (-ngl 99), flash attention on, 3 repetitions a test; each repetition of a writing test fills a context of its own
Median of 2 rounds; the setting that starts each round rotates, and every call loads the model again in a fresh container
What fits: llama-bench -v reports what llama.cpp allocates on the card for each test (weights, KV cache, compute buffer). A test that asks for more than 11.24 GB, the card's 11.99 GB less 0.75 GB for the CUDA runtime and the Windows desktop, is stopped there and does not fit: past the card's memory the Windows driver moves the rest into system memory, and the test crawls
GB of 1,024 MiB, as nvidia-smi and Windows count them; Hugging Face lists the files in GB of 1,000 MB
Models: GGUF files from ggml-org on Hugging Face (Apache-2.0), read-only from the PC
The card ran its cores at 2,700 MHz under load, the median of 318 readings with it busy; a card at other clocks is faster or slower
Before the tests the Windows desktop held 0.4–0.7 GB of the card; the driver moves some of it out when a test needs the room.
docker run --rm --gpus all -v ./models:/models:ro --entrypoint /app/llama-bench ghcr.io/ggml-org/llama.cpp:full-cuda-b12723 -m /models/Qwen3-14B-Q4_K_M.gguf -ngl 99 -fa 1 -ctk q8_0 -ctv q8_0 -r 3 -p 512,4096 -n 0 -v
Writing: the same with -p 0 -n 128 -r 1 -d 0,0,0,4096,4096,4096,16384,16384,16384,32768,32768,32768 (each repetition in a context of its own); -v prints the buffer sizes
Other settings: -ctk and -ctv f16, q8_0 or q4_0; other models: their file after -m
Model Qwen3 1.7B Q4_K_M: https://huggingface.co/ggml-org/Qwen3-1.7B-GGUF (Qwen3-1.7B-Q4_K_M.gguf)
Model Gemma 4 12B Q4_0: https://huggingface.co/ggml-org/gemma-4-12B-it-GGUF (gemma-4-12B-it-Q4_0.gguf)
Model Qwen3 14B Q4_K_M: https://huggingface.co/ggml-org/Qwen3-14B-GGUF (Qwen3-14B-Q4_K_M.gguf) Limits
One card: an NVIDIA GeForce RTX 4070 SUPER with 12 GB under Windows 11 and WSL 2, with the Windows desktop on it; a card without a desktop (a Linux server) has more of its memory free, and another driver or system may behave differently.
llama-bench's synthetic prompts with its default batch sizes (2,048 tokens, micro-batches of 512): a chat server with other batch sizes, several conversations at once or an image encoder needs more memory.
One quantization of each model: a larger one needs more memory, a smaller one less, and may answer worse.
Raw data (JSON) · How we test · Every llama.cpp build we measured
github.com /ggml-org/llama.cpp/releases/tag/b12723
huggingface.co /ggml-org/Qwen3-1.7B-GGUF
huggingface.co /ggml-org/gemma-4-12B-it-GGUF
huggingface.co /ggml-org/Qwen3-14B-GGUF
