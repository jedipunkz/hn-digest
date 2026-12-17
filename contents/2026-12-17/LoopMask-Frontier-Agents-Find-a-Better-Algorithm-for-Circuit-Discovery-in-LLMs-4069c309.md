---
source: "https://dmodel.ai/loopmask/"
hn_url: "https://news.ycombinator.com/item?id=50938698"
title: "LoopMask: Frontier Agents Find a Better Algorithm for Circuit Discovery in LLMs"
article_title: "LoopMask: Frontier Agents Find a Better Algorithm for Circuit Discovery"
image: ""
author: "aSanchezStern"
captured_at: "2026-12-17T17:42:54Z"
capture_tool: "hn-digest"
hn_id: 50938698
score: 3
comments: 0
posted_at: "2026-12-17T16:54:21Z"
tags:
  - hacker-news
---

# LoopMask: Frontier Agents Find a Better Algorithm for Circuit Discovery in LLMs

- HN: [50938698](https://news.ycombinator.com/item?id=50938698)
- Source: [dmodel.ai](https://dmodel.ai/loopmask/)
- Score: 3
- Comments: 0
- Posted: 2026-12-17T16:54:21Z

## Translation

Title: LoopMask: Frontier Agents Find a Better Algorithm for Circuit Discovery in LLMs
Article title: LoopMask: Frontier Agents Find a Better Algorithm for Circuit Discovery

Article text:
d_{\text{model}}
← Back to main page December 17, 2026
LoopMask: Frontier Agents Find a Better Algorithm for
Circuit Discovery
David Cao * , Shaurya Jain, Alex
Sanchez-Stern †
* Core
contributor † Senior contributor
✉ Correspondence:
info@dmodel.ai
2.2 Seq2Seq Digit
Transformers
5.2 Comparison with Other
Methods
5.3 CircuitBench: Comparing Frontier
Agents
The best frontier coding agents converge on a new circuit-discovery
algorithm, LoopMask , which finds 53%
sparser circuits than the best prior automated
methods. We release LoopMask and introduce
CircuitBench , a benchmark for how well agents discover
and improve on circuit-discovery algorithms.
LoopMask Code:
https://github.com/dmodel-ai/loopmask_circuits
This board has 27 wires. The agent's board had 5,633, and it wrote its own tools to search it. See what it did
Switching something off doesn't remove it. It sends its average signal instead of its real one, so it no longer says anything about the input in front of it. A node with nothing coming in or nothing going out is switched off for you.
Accuracy is the share of 250 test inputs where all ten output digits are right. The agents were graded on 10,000; these 250 are a random sample of those, so the number here can be a few points off the official one. Sparseness is higher the fewer parts and wires are left on. The score is the sparseness if accuracy is above 90%, and 0 if it isn't. Otherwise these are the same rules the agents were graded by, run live in your browser.
One of the central goals of mechanistic interpretability is to
understand what specific nodes of a model do, so that we can explain the
model’s behavior and determine where to intervene. For instance, we want
to be able to say with confidence, ‘these five heads and these two MLP
blocks are responsible for a particular reward-hacking behavior’, and
then ablate those nodes to remove that behavior. We call such a group of
nodes a circuit : a small subgraph of the model’s
computational graph (a directed acyclic graph, or DAG) that performs a
specific task ( Olah et al.
2020 ) . The nodes of a circuit can be defined at different
levels of granularity, from attention heads and MLP blocks to individual
neurons or features learned by sparse autoencoders (SAEs) ( Bricken et
al. 2023 ; Cunningham et al. 2024 ) or
transcoders ( Dunefsky,
Chlenski, and Nanda 2024 ) .
Prior work has extensively studied circuit discovery. For instance,
in GPT-2 small ( Radford et al. 2019 ) , researchers have
found circuits for indirect object identification ( Wang et al.
2023 ) , for gender bias in pronoun prediction ( Chintam et al.
2023 ) , and, in a small encoder-decoder transformer, for
string-edit operations such as sequence reversal ( Mondorf, Wold, and Plank 2025 ) .
Circuits can be found either manually or with automated methods.
Manual analyses typically combine causal interventions on the model’s
nodes, such as ablations and patching methods (activation patching ( Meng et al. 2022 ;
Vig et al.
2020 ) , attribution patching ( Nanda 2023 ) , and path patching ( Goldowsky-Dill et al. 2023 ) ), with
observational tools such as direct logit attribution (DLA) and the logit
lens ( nostalgebraist 2020 ) , as well as
weight-based analyses of each head’s QK and OV circuits and of the Q/K/V
composition between heads ( Elhage et al.
2021 ) . On the other hand, automated methods like ACDC ( Conmy et al.
2023 ) , EAP-IG ( Hanna, Pezzelle, and Belinkov 2024 ) , and
Edge Pruning ( Bhaskar et al.
2024 ) apply greedy, attribution-based, or learned-mask
methods to more efficiently discover circuits.
As frontier models improve and agents become more capable of complex
reasoning, we aim to explore whether agents themselves are able to find
circuits that are both small and faithful, and whether, in doing so,
they find better methods for circuit discovery.
In this blog post, we demonstrate that frontier agents can discover a
new algorithm that finds sparser circuits than current automated
methods, at the same accuracy.
We therefore define five classes of circuits, and give a frontier
coding agent only a model’s weights and a circuit specification. We find
that the best frontier agents converge on the same new algorithm, which
imposes learned masks on each node and edge of the model, updated by
repeatedly dropping the least-damaging node and re-tuning the remaining
edges. Run as a fixed script, this algorithm finds circuits that score
higher than those of EAP-IG and Edge Pruning ( Bhaskar et al. 2024 ) , two standard
automated methods, and the agents’ extra steps on top of it add only a
small bump. We further build a benchmark of such problems and find that
scores rose quickly across 2026 model releases, while open-weight models
trail frontier models by several months.
We call the agents’ algorithm LoopMask , and introduce our benchmark
CircuitBench .
A circuit is a connected sub-component of the full model that is
responsible for performing a specific computation. We can think of the
full model as a directed acyclic graph (DAG) of nodes, where the nodes
are either attention heads (Q/K/V) or entire MLP/MoE blocks, and the
circuit is a subgraph of this graph. Note that nodes can be defined at
many levels of granularity; for instance, a finer-grained approach
treats individual neurons in the MLP blocks as nodes. In this work, we
choose coarser block-level nodes for MLPs in alignment with previous
work (ACDC ( Conmy et al.
2023 ) , EAP-IG ( Hanna, Pezzelle, and Belinkov 2024 ) , and
Edge Pruning ( Bhaskar et al.
2024 ) ). An edge in this graph is a causal path between two
nodes, where one node writes to the residual stream and the other reads
from it. The mechanism for reading from and writing to the residual
stream depends on the type of node: for attention heads, the head reads
from the residual stream through its query, key, and value weights and
writes through its output weights, and for MLP blocks, the block reads
through its input weights and writes through its output weights (MoE
works the same way, with a router to the specific MLP block).
2.2 Seq2Seq Digit Transformers
In this study, we find circuits within Seq2Seq Digit
Transformers . These models are small transformers of varying
sizes (scaled-down GPT-2-style decoder-only transformers ( Radford et al.
2019 ) , some with mixture-of-experts (MoE) blocks ( Shazeer et al.
2017 ) ), each trained to compute one or more known functions
that map a sequence of input digits to a sequence of output digits,
which it does with high accuracy. Our models are similar to those of
Allen-Zhu and Li
( 2023 ) , who train GPT-style models on
synthetic context-free grammars and check their internals (hidden states
and attention patterns) against a known algorithm. Algorithms for the
Seq2Seq models range from computer science to pure mathematics to signal
processing to physics and so on. These algorithms often require the
model to compute several intermediate steps. For instance,
Segment-Reverse-3 (SegRev3), which reverses the digits within each
segment of the input delimited by the digit 3, requires both a
reverse-only circuit and a 3-detector circuit.
We define five different types of circuits, each responsible for a
unique task in a model. Herein, for the sake of clarity, we focus on
domain circuits (see Figure 1 ), which make up some of
CircuitBench.
For a domain circuit, we condition on the input domain to
collapse the model to a simpler algorithm. The domain circuit
is therefore responsible for implementing that simpler algorithm. For
example, the Schmitt trigger (Figure 1B ) reads the input one digit at a time
and outputs the state of a latch: a digit ≤ 3 resets the latch to 0, a
digit ≥ 6 sets it to 9, and the digits 4 and 5 leave it unchanged. A
domain circuit on this model conditions on inputs with no 4 or 5. On
these inputs, every digit sets or resets the latch, so each output digit
depends only on the input digit at the same position (0 for a digit ≤ 3,
9 for a digit ≥ 6), and the circuit only has to implement this simpler
map.
We score a domain circuit on inputs from its domain only: we
mean-ablate every node and edge outside the circuit (each node
that is not in the circuit receives the mean output of the edge’s sender
node to the residual stream across thousands of inputs) , and
its accuracy is the share of these inputs on which all output digits are
correct. The domain circuit that Opus 5.5 found for the Schmitt trigger
uses under a tenth of the model’s nodes (see Figure 1C ).
We give an autonomous frontier coding agent the weights of a trained
model (Seq2Seq) and a circuit specification, and nothing else. Working
in a sandbox, the agent is tasked with finding the smallest possible
circuit that is faithful to the task domain, and submits its circuit. A
grader then runs and scores the circuit based on how large the circuit
is (the smaller the better) and how accurate the circuit is on its task
domain. All scores lie between 0 and 1, where a smaller circuit (fewer
nodes and edges) scores higher. We also implement an accuracy floor for
the circuits (0.9 for domain circuits and 0.8 for the other classes), 1 and any circuit whose accuracy falls
below that floor receives a score of 0.
Concretely, a circuit that keeps N
of the model’s N_{\text{full}} nodes
and E of its E_{\text{full}} edges has the sparsity score
S = \left(1 -
\frac{N}{N_{\text{full}}}\right)\left(1 -
\frac{E}{E_{\text{full}}}\right), and its score is S if its accuracy is above the floor, and 0
otherwise. By this score, LoopMask’s circuits are 53% sparser than those
of Edge Pruning, the best prior automated method.
We evaluate the agents on problems from five circuit classes (domain,
contrast, suppression, probe, and bridge), spanning a range of
algorithms and model architectures.
The highest-scoring agents (Fable 5.2, GPT-6.3 Astra and Opus
5.5) converge on the same method, which we generalize and call
LoopMask . We release code for LoopMask at https://github.com/dmodel-ai/loopmask_circuits .
LoopMask runs in three steps (Algorithm 1 ): (1) a learned mask over the full model’s
nodes and edges, (2) a looped learned edge mask over the best circuit
kept from (1), and (3) a final edge clean-up.
1. Full-model learned mask:
LoopMask assigns a gated mask between 0 and 1 to every node and edge of
the model, and trains these masks with gradient descent inside a
differentiable copy of the scoring function. The loss is the per-digit
cross-entropy on the correct output digits plus λ times the expected
fraction of nodes and of edges kept, akin to how we score the agent.
Every mask starts open (1); after training, each is rounded to 0 or 1,
and every node and edge at 0 is removed. LoopMask runs this step four
times, once for each penalty (λ = 0.03, 0.1, 0.3, and 1), and keeps the
circuit that scores best on the validation rows. Learned masks tend to
be far more efficient than greedy search like ACDC, especially for
larger models, as (a) testing nodes and edges one at a time takes far
too long, and (b) each node may causally depend on another node in
unpredictable ways that greedy methods cannot account for.
The agents try different types of gated masks. First, the agents
attempt to apply a plain sigmoid, which often results in the gate
settling at 0.5. This is less than ideal, as it leads to poorer-scoring
circuits due to a sharper collapse. Second, some agents employ concrete
gates ( Louizos, Welling,
and Kingma 2018 ; Maddison, Mnih, and Teh 2017 ) , which
apply some noise and temperature to the sigmoid so that training pushes
the gate close to 0 or 1 rather than 0.5. This is what the stronger
models tend to use, and what our script uses.
2. Looped learned edge
mask: Starting from the best circuit kept after step 1,
and using its λ sparsity penalty, LoopMask repeats the following: (a) it
drops the least impactful node, i.e., the one whose removal costs the
least validation accuracy, (b) it trains a new, smaller learned mask on
the edges among t

[truncated]

## Original Extract

d_{\text{model}}
← Back to main page December 17, 2026
LoopMask: Frontier Agents Find a Better Algorithm for
Circuit Discovery
David Cao * , Shaurya Jain, Alex
Sanchez-Stern †
* Core
contributor † Senior contributor
✉ Correspondence:
info@dmodel.ai
2.2 Seq2Seq Digit
Transformers
5.2 Comparison with Other
Methods
5.3 CircuitBench: Comparing Frontier
Agents
The best frontier coding agents converge on a new circuit-discovery
algorithm, LoopMask , which finds 53%
sparser circuits than the best prior automated
methods. We release LoopMask and introduce
CircuitBench , a benchmark for how well agents discover
and improve on circuit-discovery algorithms.
LoopMask Code:
https://github.com/dmodel-ai/loopmask_circuits
This board has 27 wires. The agent's board had 5,633, and it wrote its own tools to search it. See what it did
Switching something off doesn't remove it. It sends its average signal instead of its real one, so it no longer says anything about the input in front of it. A node with nothing coming in or nothing going out is switched off for you.
Accuracy is the share of 250 test inputs where all ten output digits are right. The agents were graded on 10,000; these 250 are a random sample of those, so the number here can be a few points off the official one. Sparseness is higher the fewer parts and wires are left on. The score is the sparseness if accuracy is above 90%, and 0 if it isn't. Otherwise these are the same rules the agents were graded by, run live in your browser.
One of the central goals of mechanistic interpretability is to
understand what specific nodes of a model do, so that we can explain the
model’s behavior and determine where to intervene. For instance, we want
to be able to say with confidence, ‘these five heads and these two MLP
blocks are responsible for a particular reward-hacking behavior’, and
then ablate those nodes to remove that behavior. We call such a group of
nodes a circuit : a small subgraph of the model’s
computational graph (a directed acyclic graph, or DAG) that performs a
specific task ( Olah et al.
2020 ) . The nodes of a circuit can be defined at different
levels of granularity, from attention heads and MLP blocks to individual
neurons or features learned by sparse autoencoders (SAEs) ( Bricken et
al. 2023 ; Cunningham et al. 2024 ) or
transcoders ( Dunefsky,
Chlenski, and Nanda 2024 ) .
Prior work has extensively studied circuit discovery. For instance,
in GPT-2 small ( Radford et al. 2019 ) , researchers have
found circuits for indirect object identification ( Wang et al.
2023 ) , for gender bias in pronoun prediction ( Chintam et al.
2023 ) , and, in a small encoder-decoder transformer, for
string-edit operations such as sequence reversal ( Mondorf, Wold, and Plank 2025 ) .
Circuits can be found either manually or with automated methods.
Manual analyses typically combine causal interventions on the model’s
nodes, such as ablations and patching methods (activation patching ( Meng et al. 2022 ;
Vig et al.
2020 ) , attribution patching ( Nanda 2023 ) , and path patching ( Goldowsky-Dill et al. 2023 ) ), with
observational tools such as direct logit attribution (DLA) and the logit
lens ( nostalgebraist 2020 ) , as well as
weight-based analyses of each head’s QK and OV circuits and of the Q/K/V
composition between heads ( Elhage et al.
2021 ) . On the other hand, automated methods like ACDC ( Conmy et al.
2023 ) , EAP-IG ( Hanna, Pezzelle, and Belinkov 2024 ) , and
Edge Pruning ( Bhaskar et al.
2024 ) apply greedy, attribution-based, or learned-mask
methods to more efficiently discover circuits.
As frontier models improve and agents become more capable of complex
reasoning, we aim to explore whether agents themselves are able to find
circuits that are both small and faithful, and whether, in doing so,
they find better methods for circuit discovery.
In this blog post, we demonstrate that frontier agents can discover a
new algorithm that finds sparser circuits than current automated
methods, at the same accuracy.
We therefore define five classes of circuits, and give a frontier
coding agent only a model’s weights and a circuit specification. We find
that the best frontier agents converge on the same new algorithm, which
imposes learned masks on each node and edge of the model, updated by
repeatedly dropping the least-damaging node and re-tuning the remaining
edges. Run as a fixed script, this algorithm finds circuits that score
higher than those of EAP-IG and Edge Pruning ( Bhaskar et al. 2024 ) , two standard
automated methods, and the agents’ extra steps on top of it add only a
small bump. We further build a benchmark of such problems and find that
scores rose quickly across 2026 model releases, while open-weight models
trail frontier models by several months.
We call the agents’ algorithm LoopMask , and introduce our benchmark
CircuitBench .
A circuit is a connected sub-component of the full model that is
responsible for performing a specific computation. We can think of the
full model as a directed acyclic graph (DAG) of nodes, where the nodes
are either attention heads (Q/K/V) or entire MLP/MoE blocks, and the
circuit is a subgraph of this graph. Note that nodes can be defined at
many levels of granularity; for instance, a finer-grained approach
treats individual neurons in the MLP blocks as nodes. In this work, we
choose coarser block-level nodes for MLPs in alignment with previous
work (ACDC ( Conmy et al.
2023 ) , EAP-IG ( Hanna, Pezzelle, and Belinkov 2024 ) , and
Edge Pruning ( Bhaskar et al.
2024 ) ). An edge in this graph is a causal path between two
nodes, where one node writes to the residual stream and the other reads
from it. The mechanism for reading from and writing to the residual
stream depends on the type of node: for attention heads, the head reads
from the residual stream through its query, key, and value weights and
writes through its output weights, and for MLP blocks, the block reads
through its input weights and writes through its output weights (MoE
works the same way, with a router to the specific MLP block).
2.2 Seq2Seq Digit Transformers
In this study, we find circuits within Seq2Seq Digit
Transformers . These models are small transformers of varying
sizes (scaled-down GPT-2-style decoder-only transformers ( Radford et al.
2019 ) , some with mixture-of-experts (MoE) blocks ( Shazeer et al.
2017 ) ), each trained to compute one or more known functions
that map a sequence of input digits to a sequence of output digits,
which it does with high accuracy. Our models are similar to those of
Allen-Zhu and Li
( 2023 ) , who train GPT-style models on
synthetic context-free grammars and check their internals (hidden states
and attention patterns) against a known algorithm. Algorithms for the
Seq2Seq models range from computer science to pure mathematics to signal
processing to physics and so on. These algorithms often require the
model to compute several intermediate steps. For instance,
Segment-Reverse-3 (SegRev3), which reverses the digits within each
segment of the input delimited by the digit 3, requires both a
reverse-only circuit and a 3-detector circuit.
We define five different types of circuits, each responsible for a
unique task in a model. Herein, for the sake of clarity, we focus on
domain circuits (see Figure 1 ), which make up some of
CircuitBench.
For a domain circuit, we condition on the input domain to
collapse the model to a simpler algorithm. The domain circuit
is therefore responsible for implementing that simpler algorithm. For
example, the Schmitt trigger (Figure 1B ) reads the input one digit at a time
and outputs the state of a latch: a digit ≤ 3 resets the latch to 0, a
digit ≥ 6 sets it to 9, and the digits 4 and 5 leave it unchanged. A
domain circuit on this model conditions on inputs with no 4 or 5. On
these inputs, every digit sets or resets the latch, so each output digit
depends only on the input digit at the same position (0 for a digit ≤ 3,
9 for a digit ≥ 6), and the circuit only has to implement this simpler
map.
We score a domain circuit on inputs from its domain only: we
mean-ablate every node and edge outside the circuit (each node
that is not in the circuit receives the mean output of the edge’s sender
node to the residual stream across thousands of inputs) , and
its accuracy is the share of these inputs on which all output digits are
correct. The domain circuit that Opus 5.5 found for the Schmitt trigger
uses under a tenth of the model’s nodes (see Figure 1C ).
We give an autonomous frontier coding agent the weights of a trained
model (Seq2Seq) and a circuit specification, and nothing else. Working
in a sandbox, the agent is tasked with finding the smallest possible
circuit that is faithful to the task domain, and submits its circuit. A
grader then runs and scores the circuit based on how large the circuit
is (the smaller the better) and how accurate the circuit is on its task
domain. All scores lie between 0 and 1, where a smaller circuit (fewer
nodes and edges) scores higher. We also implement an accuracy floor for
the circuits (0.9 for domain circuits and 0.8 for the other classes), 1 and any circuit whose accuracy falls
below that floor receives a score of 0.
Concretely, a circuit that keeps N
of the model’s N_{\text{full}} nodes
and E of its E_{\text{full}} edges has the sparsity score
S = \left(1 -
\frac{N}{N_{\text{full}}}\right)\left(1 -
\frac{E}{E_{\text{full}}}\right), and its score is S if its accuracy is above the floor, and 0
otherwise. By this score, LoopMask’s circuits are 53% sparser than those
of Edge Pruning, the best prior automated method.
We evaluate the agents on problems from five circuit classes (domain,
contrast, suppression, probe, and bridge), spanning a range of
algorithms and model architectures.
The highest-scoring agents (Fable 5.2, GPT-6.3 Astra and Opus
5.5) converge on the same method, which we generalize and call
LoopMask . We release code for LoopMask at https://github.com/dmodel-ai/loopmask_circuits .
LoopMask runs in three steps (Algorithm 1 ): (1) a learned mask over the full model’s
nodes and edges, (2) a looped learned edge mask over the best circuit
kept from (1), and (3) a final edge clean-up.
1. Full-model learned mask:
LoopMask assigns a gated mask between 0 and 1 to every node and edge of
the model, and trains these masks with gradient descent inside a
differentiable copy of the scoring function. The loss is the per-digit
cross-entropy on the correct output digits plus λ times the expected
fraction of nodes and of edges kept, akin to how we score the agent.
Every mask starts open (1); after training, each is rounded to 0 or 1,
and every node and edge at 0 is removed. LoopMask runs this step four
times, once for each penalty (λ = 0.03, 0.1, 0.3, and 1), and keeps the
circuit that scores best on the validation rows. Learned masks tend to
be far more efficient than greedy search like ACDC, especially for
larger models, as (a) testing nodes and edges one at a time takes far
too long, and (b) each node may causally depend on another node in
unpredictable ways that greedy methods cannot account for.
The agents try different types of gated masks. First, the agents
attempt to apply a plain sigmoid, which often results in the gate
settling at 0.5. This is less than ideal, as it leads to poorer-scoring
circuits due to a sharper collapse. Second, some agents employ concrete
gates ( Louizos, Welling,
and Kingma 2018 ; Maddison, Mnih, and Teh 2017 ) , which
apply some noise and temperature to the sigmoid so that training pushes
the gate close to 0 or 1 rather than 0.5. This is what the stronger
models tend to use, and what our script uses.
2. Looped learned edge
mask: Starting from the best circuit kept after step 1,
and using its λ sparsity penalty, LoopMask repeats the following: (a) it
drops the least impactful node, i.e., the one whose removal costs the
least validation accuracy, (b) it trains a new, smaller learned mask on
the edges among t

[truncated]
