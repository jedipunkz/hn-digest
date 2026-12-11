---
source: "https://rex.mindmeld360.com/blog/nine-equations-that-run-every-ai-coding-agent"
hn_url: "https://news.ycombinator.com/item?id=50851708"
title: "Nine Equations That Run Every AI Coding Agent"
article_title: "Nine Equations That Run Every AI Coding Agent | Rex Terminal IDE"
image: "https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgGxq2-z__7GXSurEjJfLwXTL-GeEEzI2OHgVhkVRpx9Fmx8G3Fgocff9em3uTzPsg38n9Hu4znWKYTR3yVEgx83X1kztnY29MDKd2KMa_69o6OhCasLss2Rm3GkrAPe_1_V-XewcaCeOomD2ayrKkXhFA_SQDsO4LYH5RQ5JY1iJOhxOkr34yZ2AX1FTHW/s1600-rw/coding-agents-math-v3.webp"
author: "tomerbd"
captured_at: "2026-12-11T11:55:58Z"
capture_tool: "hn-digest"
hn_id: 50851708
score: 1
comments: 0
posted_at: "2026-12-11T11:47:55Z"
tags:
  - hacker-news
---

# Nine Equations That Run Every AI Coding Agent

- HN: [50851708](https://news.ycombinator.com/item?id=50851708)
- Source: [rex.mindmeld360.com](https://rex.mindmeld360.com/blog/nine-equations-that-run-every-ai-coding-agent)
- Score: 1
- Comments: 0
- Posted: 2026-12-11T11:47:55Z

## Translation

Title: Nine Equations That Run Every AI Coding Agent
Article title: Nine Equations That Run Every AI Coding Agent | Rex Terminal IDE
Description: The token budget, cosine similarity, attention, BM25, AST diffs, temperature, KV cache, routing and quantization behind Claude Code, Codex and OpenCode, shown as one looping animated grid.

Article text:
Nine Equations That Run Every AI Coding Agent | Rex Terminal IDE RexIDE Home Blog Videos RSS Feedback Install Dec 11, 2026
Nine Equations That Run Every AI Coding Agent
The token budget, cosine similarity, attention, BM25, AST diffs, temperature, KV cache, routing and quantization behind Claude Code, Codex and OpenCode, shown as one looping animated grid.
Every AI coding agent you run, from Claude Code to Codex to OpenCode, is a stack of nine small equations that decide what it remembers, finds, trusts and costs.
T = T_sys + T_ctx + T_out <= W
The model can only see W tokens at once, and that window has to hold the system prompt, the whole conversation so far and the answer it is about to write. When the sum gets close to W, the agent has to summarize or drop older turns. That is the moment a long session suddenly forgets the file it opened an hour ago. Run Claude Code, Codex and OpenCode side by side in a Rex AI terminal and you can watch each one hit its own limit at a different point.
cos(q, d) = (q · d) / (||q|| ||d||)
Tools that index your repo with embeddings turn the question and every code chunk into vectors, then rank chunks by the angle between them. A smaller angle means a score closer to 1.00, and the length of the vectors does not matter. This is why asking where failed payments get retried can land on a function that never uses the word retry.
A = softmax(Q K^T / sqrt(d))
For every token it reads, the model scores every other token, and softmax turns those scores into weights that add up to one. The division by the square root of d keeps the scores from becoming so large that one token takes everything. You feel this when the agent follows a function name you mentioned twice but ignores a constraint buried in the middle of a long paste.
score = sum IDF(t) * tf / (tf + k)
When an agent greps your codebase for a symbol, ranking works like this. A rare term such as RateLimitError carries a high IDF, so one hit beats dozens of hits on a common word like error. The tf over tf plus k part makes repeated hits in one file saturate instead of growing forever, and the full formula also adjusts for file length.
edit(T1, T2) = min cost(ops)
Text diffs flag every line that moved or got reformatted. A tree diff parses both versions, matches the subtrees that did not change, and spends its cost only on the nodes that did. When an agent rewrites a file and you only care about the one condition it flipped, this is the idea that lets a review tool show you just that node.
p_i = exp(z_i / tau) / Z
The model scores every possible next token, and temperature tau reshapes those scores into probabilities. A low tau piles almost everything onto the top token, which is what you want for code. A high tau flattens the bars so unlikely tokens get picked more often, which is why the same prompt can return two different diffs.
cost = O(N_new) versus O(N_all)
After the model reads your prefix once, it stores the keys and values for those tokens. The next turn only computes the new suffix instead of the whole conversation again, although attention still reads the cached part. This is why the second message in a long session feels quick, and why changing something near the top of the prompt makes the next turn slow and expensive, because everything after the change has to be recomputed.
tier(x) = min { k : conf_k(x) >= theta }
A request goes to the cheapest tier whose confidence clears the threshold, so rules answer first, then classical models, then a small network, and an LLM only gets the open ended tail. Agent harnesses already work this way when file listing, grep and linters run as plain code and lighter jobs go to smaller models. The full reasoning is in the post on where rules, classical models and small networks still beat LLMs .
q = round(w / s)
A local model stores billions of weights as 16 bit numbers. Quantization divides each weight by a step size s and rounds it to the nearest of 16 levels, so it fits in 4 bits and the model takes about a quarter of the memory. That is what lets a model that needs around 16 GB at full precision run in roughly 4 to 5 GB on a laptop, at the price of a small rounding error on every weight.

## Original Extract

The token budget, cosine similarity, attention, BM25, AST diffs, temperature, KV cache, routing and quantization behind Claude Code, Codex and OpenCode, shown as one looping animated grid.

Nine Equations That Run Every AI Coding Agent | Rex Terminal IDE RexIDE Home Blog Videos RSS Feedback Install Dec 11, 2026
Nine Equations That Run Every AI Coding Agent
The token budget, cosine similarity, attention, BM25, AST diffs, temperature, KV cache, routing and quantization behind Claude Code, Codex and OpenCode, shown as one looping animated grid.
Every AI coding agent you run, from Claude Code to Codex to OpenCode, is a stack of nine small equations that decide what it remembers, finds, trusts and costs.
T = T_sys + T_ctx + T_out <= W
The model can only see W tokens at once, and that window has to hold the system prompt, the whole conversation so far and the answer it is about to write. When the sum gets close to W, the agent has to summarize or drop older turns. That is the moment a long session suddenly forgets the file it opened an hour ago. Run Claude Code, Codex and OpenCode side by side in a Rex AI terminal and you can watch each one hit its own limit at a different point.
cos(q, d) = (q · d) / (||q|| ||d||)
Tools that index your repo with embeddings turn the question and every code chunk into vectors, then rank chunks by the angle between them. A smaller angle means a score closer to 1.00, and the length of the vectors does not matter. This is why asking where failed payments get retried can land on a function that never uses the word retry.
A = softmax(Q K^T / sqrt(d))
For every token it reads, the model scores every other token, and softmax turns those scores into weights that add up to one. The division by the square root of d keeps the scores from becoming so large that one token takes everything. You feel this when the agent follows a function name you mentioned twice but ignores a constraint buried in the middle of a long paste.
score = sum IDF(t) * tf / (tf + k)
When an agent greps your codebase for a symbol, ranking works like this. A rare term such as RateLimitError carries a high IDF, so one hit beats dozens of hits on a common word like error. The tf over tf plus k part makes repeated hits in one file saturate instead of growing forever, and the full formula also adjusts for file length.
edit(T1, T2) = min cost(ops)
Text diffs flag every line that moved or got reformatted. A tree diff parses both versions, matches the subtrees that did not change, and spends its cost only on the nodes that did. When an agent rewrites a file and you only care about the one condition it flipped, this is the idea that lets a review tool show you just that node.
p_i = exp(z_i / tau) / Z
The model scores every possible next token, and temperature tau reshapes those scores into probabilities. A low tau piles almost everything onto the top token, which is what you want for code. A high tau flattens the bars so unlikely tokens get picked more often, which is why the same prompt can return two different diffs.
cost = O(N_new) versus O(N_all)
After the model reads your prefix once, it stores the keys and values for those tokens. The next turn only computes the new suffix instead of the whole conversation again, although attention still reads the cached part. This is why the second message in a long session feels quick, and why changing something near the top of the prompt makes the next turn slow and expensive, because everything after the change has to be recomputed.
tier(x) = min { k : conf_k(x) >= theta }
A request goes to the cheapest tier whose confidence clears the threshold, so rules answer first, then classical models, then a small network, and an LLM only gets the open ended tail. Agent harnesses already work this way when file listing, grep and linters run as plain code and lighter jobs go to smaller models. The full reasoning is in the post on where rules, classical models and small networks still beat LLMs .
q = round(w / s)
A local model stores billions of weights as 16 bit numbers. Quantization divides each weight by a step size s and rounds it to the nearest of 16 levels, so it fits in 4 bits and the model takes about a quarter of the memory. That is what lets a model that needs around 16 GB at full precision run in roughly 4 to 5 GB on a laptop, at the price of a small rounding error on every weight.
