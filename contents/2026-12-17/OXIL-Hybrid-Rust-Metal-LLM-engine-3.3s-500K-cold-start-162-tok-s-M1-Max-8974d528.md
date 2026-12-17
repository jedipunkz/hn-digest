---
source: "https://github.com/zach0028/oxil/blob/main/docs/DIRECT_METAL_ENGINE.md"
hn_url: "https://news.ycombinator.com/item?id=50933973"
title: "OXIL: Hybrid Rust/Metal LLM engine (3.3s 500K cold start, 162 tok/s M1 Max)"
article_title: "oxil/docs/DIRECT_METAL_ENGINE.md at main · zach0028/oxil · GitHub"
image: "https://repository-images.githubusercontent.com/1494263296/775d9191-dae8-4bc5-afcd-73cdfcdc06e5"
author: "zachlba"
captured_at: "2026-12-17T11:28:16Z"
capture_tool: "hn-digest"
hn_id: 50933973
score: 1
comments: 0
posted_at: "2026-12-17T10:59:34Z"
tags:
  - hacker-news
---

# OXIL: Hybrid Rust/Metal LLM engine (3.3s 500K cold start, 162 tok/s M1 Max)

- HN: [50933973](https://news.ycombinator.com/item?id=50933973)
- Source: [github.com](https://github.com/zach0028/oxil/blob/main/docs/DIRECT_METAL_ENGINE.md)
- Score: 1
- Comments: 0
- Posted: 2026-12-17T10:59:34Z

## Translation

Title: OXIL: Hybrid Rust/Metal LLM engine (3.3s 500K cold start, 162 tok/s M1 Max)
Article title: oxil/docs/DIRECT_METAL_ENGINE.md at main · zach0028/oxil · GitHub
Description: Low-level Rust and custom Metal LLM/VLM inference engine for Apple Silicon. - oxil/docs/DIRECT_METAL_ENGINE.md at main · zach0028/oxil

Article text:
oxil/docs/DIRECT_METAL_ENGINE.md at main · zach0028/oxil · GitHub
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
zach0028
Copy path Blame More file actions Blame More file actions Latest commit
History History 150 lines (115 loc) · 14.2 KB main Breadcrumbs
Copy path Top File metadata and controls
Copy raw file Download raw file Outline Edit and raw actions Why I Put a Direct Metal 3/4 Decode Engine Behind libmlx for 1M-Context Local Coding Agents
Repository: https://github.com/zach0028/oxil
OXIL is an Apache-2.0 Rust inference server I built for Apple Silicon, focused on running 40-layer Qwen4 35B-A3B MoE coding agents at 500K to 1M tokens on the Mac already sitting on your desk.
In v0.1.8, prefill, vision, and 1M-token KV/NVMe storage stay on libmlx , while the entire decode loop moves onto a standalone zero-copy Metal 3/4 engine ( crates/oxil-metal ).
This is what happened when I stopped trusting microbenchmarks, profiled all 18 stages on a 2021 M1 Max, and learned what Apple Silicon actually wants at long context.
Most local LLM benchmarks are measured on a 2K-token prompt with a fresh session. They look great in a screenshot, then fall apart the minute a real coding agent opens 200 files, runs a test suite, edits a file halfway through the transcript, and restarts after a crash.
On a 2021 M1 Max 64 GB, or on a 24 GB / 32 GB MacBook, unified memory is still badly underused. Either the engine OOMs into swap past 64K tokens, or restarting a 500K-token session forces a 17-minute cold prefill. I built OXIL because I wanted local coding agents ( OpenCode , Claude Code , Aider , VS Code ) to hold an entire codebase in context, survive restarts in seconds from NVMe SSD, cost zero API dollars, and still feel fast when writing code.
The hard part is that mega-context memory discipline and raw decode speed pull in opposite directions. Keeping 1M tokens alive in 41.4 GiB of RAM required TurboQuant 4-bit KV ( TQ4 ), pread mmap offload for per-layer embeddings ( PLE ), and a HYPIC NVMe prefix/mid-edit store. Once that worked, libmlx became my decode ceiling: every speculative verify step paid graph construction, dispatch overhead, and un-fused layer boundaries across 40 layers.
Keeping libmlx Where It Wins, Replacing It Where It Hurts
The tempting move was to rip out libmlx completely and rewrite the whole stack in Metal. I refused to do it.
Chunked prefill up to 1,048,576 tokens, mid-context HYPIC stitching, lazy vision encoding, and NVMe hydration were already rock-solid on libmlx with 2/2 needle recall at 1M. Throwing away that stability for a rewrite before shipping v0.1.8 would have been pure ego. Instead, I split the server cleanly at the prefill/decode seam and slid a custom Metal 3/4 decode engine directly behind the exact same MTLBuffer pointers:
+-----------------------------------------------------------------------------+
| OXIL Server (Rust, v0.1.8) |
+--------------------------------------+--------------------------------------+
| PREFILL / CACHE (libmlx) | DECODE / SPEC (oxil-metal) |
| - 2K..1M chunked prefill | - DFlash2 draft (1-CB Metal 3/4) |
| - HYPIC prefix & mid-edit stitch | - Qwen4 L=1..16 verify (2-CB) |
| - NVMe SSD KV checkpoints | CB0 kick: layers 0..3 |
| - Vision encoder (lazy mmproj) | CB1 body: layers 4..39 + lm_head|
| - TQ4 KV + GDN state ownership | ordered via MTLEvent |
| | - Async commit step (MTLEvent) |
+------------------+-------------------+------------------+-------------------+
| |
| Zero-copy MTLBuffer + byte offset |
| MLX eval/sync + CoW write guards |
v v
+-----------------------------------------------------------------------------+
| Unified Memory (Apple Silicon MTLBuffer) |
| Weights: 2/3/4/5/6/8-bit affine + FITQ v1.0 / oQh v2 trellis + PLE mmap |
| Mutable state: TQ4 / BF16 KV pages, GDN conv/rec state, OxilArena scratch |
+-----------------------------------------------------------------------------+
Sharing live memory between two Metal submitters ( libmlx and my own MTLCommandQueue / Metal 4 queue) is unforgiving. Every handoff into oxil_metal_qwen4_verify_step explicitly synchronizes pending libmlx work on live KV and Gated DeltaNet ( GDN ) buffers, enforces copy-on-write uniqueness before any in-place mutation, and tracks speculative PendingTaps with a LIFO drop guard so cancelled requests never leave dangling buffers.
Inside decode ( oxil_qwen4.mm ), each 40-layer forward splits across two command buffers ( kick_end = 4 ). Layers 0..3 commit immediately ( kick = 3.67 ms ) so the GPU is already crunching while the CPU encodes layers 4..39 and lm_head into body ( 30.97 ms ), ordered via MTLEvent . All temporary activations live inside a pre-allocated bump arena ( OxilArena ), allocating zero MTLBuffer s per token.
My Microbenchmarks Lied: Chasing 51.79 ms Down to 34.65 ms
When my first big decode kernel rewrite finally passed the 40-layer KL oracle on Swift-Qwen4-35B-A3B-MLX-4bit ( kv=tq4 , ple=mmap , L=8 DFlash2 verify), I expected an instant jump. Instead, the L=8 step regressed to 51.79 ms , and 22.3K context crawled at 18.4 tok/s .
Isolated kernel microbenchmarks had lied to me. In isolation, extra accumulators and aggressive Split-K looked great on L2-warm tensors; inside a real 40-layer pass, they blew up register pressure and throttled occupancy. So I wired an 18-stage GPU profiler ( [oxil-prof] ) straight into oxil_qwen4.mm and stopped guessing. Five culprits jumped off the screen:
+-----------------------------------+------------------+------------------+------------------+
| Kernel / Stage (Swift-4bit, L=8) | Before (2ae3e25) | After (729e4e5+) | Delta |
+-----------------------------------+------------------+------------------+------------------+
| QSA TQ4 attention (qwen4_qsa_attn)| 5.87 / ~120 ms | 0.92 / ~4 ms | -95% at 22.3K |
| QGEMM MMA projections (oxil_qgemm)| 13.09 ms (sk4) | 7.61 ms (1-acc) | -5.48 ms |
| Fused Hyper-Connections (hc_fused)| 10.14 ms (2-acc) | 6.27 ms (1-acc) | -3.87 ms |
| MoE dense router (oxil_qgemm_skin)| 3.90 ms | 2.22 ms | -1.68 ms |
| GDN recurrence (qwen4_gdn) | 3.10 ms (eb9572) | 1.84 ms | -41% |
| Total L=8 UNSPLIT 2-CB GPU time | 51.79 ms | 34.65 ms | -33% |
+-----------------------------------+------------------+------------------+------------------+
Here is the resulting 18-stage trace on M1 Max at L=8 ( SPLIT(m=2) sums to 37.79-38.19 ms because timing splits add ~3 ms of inter-CB sync; unsplit 2-CB runs in 34.65 ms ):
Stage ms Share What runs here
embed 0.02 0.1% token lookup
ple 0.15 0.4% per-layer embedding (pread mmap or RAM)
hc_attn 3.11 8.1% register-resident H=2048 inject_norm + HC mix
gdn_in 4.07 10.7% 30x GDN fused input projection (QGEMM MMA)
gdn_rec 1.84 4.8% 30x GDN zero-barrier d=128 4-row recurrence
gdn_out 1.78 4.7% 30x GDN output projection
qsa_qkv 1.19 3.1% 10x QSA QKV + indexer projection
qsa_attn 1.11 2.9% 10x QSA TQ4 4-blk cooperative staging + bitonic Top-K
qsa_out 0.58 1.5% 10x QSA fused sigmoid output gate + out_proj
hc_mlp 3.09 8.1% fused Split-K=8 HC up_mix (removes reduce_silu_mma)
moe_route 2.22 5.8% wave-balanced N=256/257 router + register route_pack
moe_gu_s 3.83 10.1% MoE gate_up (small active-token buckets)
moe_gu_b 5.33 14.0% MoE gate_up (large active-token buckets)
moe_dn_s 2.95 7.8% MoE down_proj (small buckets)
moe_dn_b 3.29 8.6% MoE down_proj (large buckets)
moe_comb 0.38 1.0% top-8 weighted combine + shared expert
final_hc 0.07 0.2% final residual collapse + RMSNorm
lm_head 2.13 5.6% full 248,320-vocab logits (1.36 ms fused Q4 greedy argmax)
Three lessons stuck with me after that week of profiling:
Register pressure beats clever reuse on Apple7. Two simdgroup_matrix accumulators in Hyper-Connections and over-split QGEMM ( sk4_ ) spilled registers and stalled the whole pass. Going back to 1-accumulator MMA and removing threadgroup barriers in qwen4_gdn.hpp gave back more than 11 ms per step.
TQ4 attention died on scalar LUT reads at 22K+. Switching to 4-block cooperative threadgroup staging, simd_shuffle centroid LUT lookups, 16-block SRAM-cached QSA scoring, and a 512-element register-shuffle bitonic Top-K (with deterministic 32-bit tie-breaking) cut 22.3K attention time by 95% .
Never materialize 248,320 x 8 logits when you only want argmax. Fusing greedy argmax into qgemm_m3_argmax.hpp brought lm_head Q4 L=8 down to 1.36 ms ( 128.6 GB/s ), Q4 L=1 to 576.6 us ( 304.1 GB/s ), and Q3 L=1 to 612.5 us ( 222.8 GB/s ).
Making 24 GB Macs First-Class (and Four Days of Community Reality Checks)
When early users started testing OXIL over the past four days, they immediately ran into things I had not tested on my 64 GB M1 Max. People on 24 GB and 32 GB machines were running 2.5-bit / 3-bit / 6-bit mixed packs ( oQ4e-mtp , oQ6e ) and trellis checkpoints ( FITQ v1.0 , oQh v2 ), which initially fell back to libmlx . Others hit sampling hysteresis drops at temp=1.0 , or dropped to L=1 when passing presence_penalty with temp=0 .
So before tagging v0.1.8, I closed every one of those gaps in Direct Metal ( 8fc4596 ):
All affine bit-widths ( 2/3/4/5/6/8 -bit) now hit native coalesced dot/MMA kernels ( qwen4_quant_dot32.hpp ), including mixed (routed, shared) MoE layers, using exact 0x64006400u half2 unpack on Apple7/8 (zero FP16 subnormal loss) and 0x43004300u bfloat2 on Apple9+.
Native FITQ v1.0 & oQh v2 trellis ( t2..t6 + plain8 ) : oxil_qwen4_fitq.mm uses l_tile = min(m, 4) across all trellis codes, halving weight DRAM reads at L=8 at 0-ULP parity ( oQh oracle KL = 3.96e-6 , 62/62 top-1).
Multi-gen Metal tiers ( oxil_context.mm ) : apple7-8-metal3.1 (M1/M2), apple9-metal3.2-bfloat (M3/M4, verified via live cross-target MSL 3.2 compilation), and apple10-metal4-nax (M5+ Metal 4 queues, residency sets, and probe-compiled matmul2d NAX kernels with clean Metal 3 fallback). Stale .metallib caches in ~/Library/Caches/oxil/ are auto-pruned on boot.
Exact speculative decoding ( DFlash2 + MTP + SAM ) : SuffixLookup ( SAM , 131,072-token window, L=16 on >=12 -token verbatim matches) uses exact Leviathan verification in greedy and stochastic modes, is isolated from DFlash2 's EMA window, stays active inside long <tool_call> code edits, backs off ( 12 -> 24 -> 48 ) on random fenced blocks, and keeps temp=0 + presence_penalty != 0 speculative via exact point-mass penalized argmax in SparseDist .
Those first four days of community tests already showed the memory thesis holds across real machines: 18.8 GiB peak RAM after vision + 65.8K context on an M5 Pro, 16.3 GB RAM at 100K context on a base 24 GB M5, and on my own 2021 M1 Max 64 GB:
+--------------------------------------------------+---------------------+------------------------+
| Measured on 2021 M1 Max 64 GB (Swift-4bit, TQ4) | v0.1.8 | Reference / Notes |
+--------------------------------------------------+---------------------+----------

[truncated]

## Original Extract

Low-level Rust and custom Metal LLM/VLM inference engine for Apple Silicon. - oxil/docs/DIRECT_METAL_ENGINE.md at main · zach0028/oxil

oxil/docs/DIRECT_METAL_ENGINE.md at main · zach0028/oxil · GitHub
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
zach0028
Copy path Blame More file actions Blame More file actions Latest commit
History History 150 lines (115 loc) · 14.2 KB main Breadcrumbs
Copy path Top File metadata and controls
Copy raw file Download raw file Outline Edit and raw actions Why I Put a Direct Metal 3/4 Decode Engine Behind libmlx for 1M-Context Local Coding Agents
Repository: https://github.com/zach0028/oxil
OXIL is an Apache-2.0 Rust inference server I built for Apple Silicon, focused on running 40-layer Qwen4 35B-A3B MoE coding agents at 500K to 1M tokens on the Mac already sitting on your desk.
In v0.1.8, prefill, vision, and 1M-token KV/NVMe storage stay on libmlx , while the entire decode loop moves onto a standalone zero-copy Metal 3/4 engine ( crates/oxil-metal ).
This is what happened when I stopped trusting microbenchmarks, profiled all 18 stages on a 2021 M1 Max, and learned what Apple Silicon actually wants at long context.
Most local LLM benchmarks are measured on a 2K-token prompt with a fresh session. They look great in a screenshot, then fall apart the minute a real coding agent opens 200 files, runs a test suite, edits a file halfway through the transcript, and restarts after a crash.
On a 2021 M1 Max 64 GB, or on a 24 GB / 32 GB MacBook, unified memory is still badly underused. Either the engine OOMs into swap past 64K tokens, or restarting a 500K-token session forces a 17-minute cold prefill. I built OXIL because I wanted local coding agents ( OpenCode , Claude Code , Aider , VS Code ) to hold an entire codebase in context, survive restarts in seconds from NVMe SSD, cost zero API dollars, and still feel fast when writing code.
The hard part is that mega-context memory discipline and raw decode speed pull in opposite directions. Keeping 1M tokens alive in 41.4 GiB of RAM required TurboQuant 4-bit KV ( TQ4 ), pread mmap offload for per-layer embeddings ( PLE ), and a HYPIC NVMe prefix/mid-edit store. Once that worked, libmlx became my decode ceiling: every speculative verify step paid graph construction, dispatch overhead, and un-fused layer boundaries across 40 layers.
Keeping libmlx Where It Wins, Replacing It Where It Hurts
The tempting move was to rip out libmlx completely and rewrite the whole stack in Metal. I refused to do it.
Chunked prefill up to 1,048,576 tokens, mid-context HYPIC stitching, lazy vision encoding, and NVMe hydration were already rock-solid on libmlx with 2/2 needle recall at 1M. Throwing away that stability for a rewrite before shipping v0.1.8 would have been pure ego. Instead, I split the server cleanly at the prefill/decode seam and slid a custom Metal 3/4 decode engine directly behind the exact same MTLBuffer pointers:
+-----------------------------------------------------------------------------+
| OXIL Server (Rust, v0.1.8) |
+--------------------------------------+--------------------------------------+
| PREFILL / CACHE (libmlx) | DECODE / SPEC (oxil-metal) |
| - 2K..1M chunked prefill | - DFlash2 draft (1-CB Metal 3/4) |
| - HYPIC prefix & mid-edit stitch | - Qwen4 L=1..16 verify (2-CB) |
| - NVMe SSD KV checkpoints | CB0 kick: layers 0..3 |
| - Vision encoder (lazy mmproj) | CB1 body: layers 4..39 + lm_head|
| - TQ4 KV + GDN state ownership | ordered via MTLEvent |
| | - Async commit step (MTLEvent) |
+------------------+-------------------+------------------+-------------------+
| |
| Zero-copy MTLBuffer + byte offset |
| MLX eval/sync + CoW write guards |
v v
+-----------------------------------------------------------------------------+
| Unified Memory (Apple Silicon MTLBuffer) |
| Weights: 2/3/4/5/6/8-bit affine + FITQ v1.0 / oQh v2 trellis + PLE mmap |
| Mutable state: TQ4 / BF16 KV pages, GDN conv/rec state, OxilArena scratch |
+-----------------------------------------------------------------------------+
Sharing live memory between two Metal submitters ( libmlx and my own MTLCommandQueue / Metal 4 queue) is unforgiving. Every handoff into oxil_metal_qwen4_verify_step explicitly synchronizes pending libmlx work on live KV and Gated DeltaNet ( GDN ) buffers, enforces copy-on-write uniqueness before any in-place mutation, and tracks speculative PendingTaps with a LIFO drop guard so cancelled requests never leave dangling buffers.
Inside decode ( oxil_qwen4.mm ), each 40-layer forward splits across two command buffers ( kick_end = 4 ). Layers 0..3 commit immediately ( kick = 3.67 ms ) so the GPU is already crunching while the CPU encodes layers 4..39 and lm_head into body ( 30.97 ms ), ordered via MTLEvent . All temporary activations live inside a pre-allocated bump arena ( OxilArena ), allocating zero MTLBuffer s per token.
My Microbenchmarks Lied: Chasing 51.79 ms Down to 34.65 ms
When my first big decode kernel rewrite finally passed the 40-layer KL oracle on Swift-Qwen4-35B-A3B-MLX-4bit ( kv=tq4 , ple=mmap , L=8 DFlash2 verify), I expected an instant jump. Instead, the L=8 step regressed to 51.79 ms , and 22.3K context crawled at 18.4 tok/s .
Isolated kernel microbenchmarks had lied to me. In isolation, extra accumulators and aggressive Split-K looked great on L2-warm tensors; inside a real 40-layer pass, they blew up register pressure and throttled occupancy. So I wired an 18-stage GPU profiler ( [oxil-prof] ) straight into oxil_qwen4.mm and stopped guessing. Five culprits jumped off the screen:
+-----------------------------------+------------------+------------------+------------------+
| Kernel / Stage (Swift-4bit, L=8) | Before (2ae3e25) | After (729e4e5+) | Delta |
+-----------------------------------+------------------+------------------+------------------+
| QSA TQ4 attention (qwen4_qsa_attn)| 5.87 / ~120 ms | 0.92 / ~4 ms | -95% at 22.3K |
| QGEMM MMA projections (oxil_qgemm)| 13.09 ms (sk4) | 7.61 ms (1-acc) | -5.48 ms |
| Fused Hyper-Connections (hc_fused)| 10.14 ms (2-acc) | 6.27 ms (1-acc) | -3.87 ms |
| MoE dense router (oxil_qgemm_skin)| 3.90 ms | 2.22 ms | -1.68 ms |
| GDN recurrence (qwen4_gdn) | 3.10 ms (eb9572) | 1.84 ms | -41% |
| Total L=8 UNSPLIT 2-CB GPU time | 51.79 ms | 34.65 ms | -33% |
+-----------------------------------+------------------+------------------+------------------+
Here is the resulting 18-stage trace on M1 Max at L=8 ( SPLIT(m=2) sums to 37.79-38.19 ms because timing splits add ~3 ms of inter-CB sync; unsplit 2-CB runs in 34.65 ms ):
Stage ms Share What runs here
embed 0.02 0.1% token lookup
ple 0.15 0.4% per-layer embedding (pread mmap or RAM)
hc_attn 3.11 8.1% register-resident H=2048 inject_norm + HC mix
gdn_in 4.07 10.7% 30x GDN fused input projection (QGEMM MMA)
gdn_rec 1.84 4.8% 30x GDN zero-barrier d=128 4-row recurrence
gdn_out 1.78 4.7% 30x GDN output projection
qsa_qkv 1.19 3.1% 10x QSA QKV + indexer projection
qsa_attn 1.11 2.9% 10x QSA TQ4 4-blk cooperative staging + bitonic Top-K
qsa_out 0.58 1.5% 10x QSA fused sigmoid output gate + out_proj
hc_mlp 3.09 8.1% fused Split-K=8 HC up_mix (removes reduce_silu_mma)
moe_route 2.22 5.8% wave-balanced N=256/257 router + register route_pack
moe_gu_s 3.83 10.1% MoE gate_up (small active-token buckets)
moe_gu_b 5.33 14.0% MoE gate_up (large active-token buckets)
moe_dn_s 2.95 7.8% MoE down_proj (small buckets)
moe_dn_b 3.29 8.6% MoE down_proj (large buckets)
moe_comb 0.38 1.0% top-8 weighted combine + shared expert
final_hc 0.07 0.2% final residual collapse + RMSNorm
lm_head 2.13 5.6% full 248,320-vocab logits (1.36 ms fused Q4 greedy argmax)
Three lessons stuck with me after that week of profiling:
Register pressure beats clever reuse on Apple7. Two simdgroup_matrix accumulators in Hyper-Connections and over-split QGEMM ( sk4_ ) spilled registers and stalled the whole pass. Going back to 1-accumulator MMA and removing threadgroup barriers in qwen4_gdn.hpp gave back more than 11 ms per step.
TQ4 attention died on scalar LUT reads at 22K+. Switching to 4-block cooperative threadgroup staging, simd_shuffle centroid LUT lookups, 16-block SRAM-cached QSA scoring, and a 512-element register-shuffle bitonic Top-K (with deterministic 32-bit tie-breaking) cut 22.3K attention time by 95% .
Never materialize 248,320 x 8 logits when you only want argmax. Fusing greedy argmax into qgemm_m3_argmax.hpp brought lm_head Q4 L=8 down to 1.36 ms ( 128.6 GB/s ), Q4 L=1 to 576.6 us ( 304.1 GB/s ), and Q3 L=1 to 612.5 us ( 222.8 GB/s ).
Making 24 GB Macs First-Class (and Four Days of Community Reality Checks)
When early users started testing OXIL over the past four days, they immediately ran into things I had not tested on my 64 GB M1 Max. People on 24 GB and 32 GB machines were running 2.5-bit / 3-bit / 6-bit mixed packs ( oQ4e-mtp , oQ6e ) and trellis checkpoints ( FITQ v1.0 , oQh v2 ), which initially fell back to libmlx . Others hit sampling hysteresis drops at temp=1.0 , or dropped to L=1 when passing presence_penalty with temp=0 .
So before tagging v0.1.8, I closed every one of those gaps in Direct Metal ( 8fc4596 ):
All affine bit-widths ( 2/3/4/5/6/8 -bit) now hit native coalesced dot/MMA kernels ( qwen4_quant_dot32.hpp ), including mixed (routed, shared) MoE layers, using exact 0x64006400u half2 unpack on Apple7/8 (zero FP16 subnormal loss) and 0x43004300u bfloat2 on Apple9+.
Native FITQ v1.0 & oQh v2 trellis ( t2..t6 + plain8 ) : oxil_qwen4_fitq.mm uses l_tile = min(m, 4) across all trellis codes, halving weight DRAM reads at L=8 at 0-ULP parity ( oQh oracle KL = 3.96e-6 , 62/62 top-1).
Multi-gen Metal tiers ( oxil_context.mm ) : apple7-8-metal3.1 (M1/M2), apple9-metal3.2-bfloat (M3/M4, verified via live cross-target MSL 3.2 compilation), and apple10-metal4-nax (M5+ Metal 4 queues, residency sets, and probe-compiled matmul2d NAX kernels with clean Metal 3 fallback). Stale .metallib caches in ~/Library/Caches/oxil/ are auto-pruned on boot.
Exact speculative decoding ( DFlash2 + MTP + SAM ) : SuffixLookup ( SAM , 131,072-token window, L=16 on >=12 -token verbatim matches) uses exact Leviathan verification in greedy and stochastic modes, is isolated from DFlash2 's EMA window, stays active inside long <tool_call> code edits, backs off ( 12 -> 24 -> 48 ) on random fenced blocks, and keeps temp=0 + presence_penalty != 0 speculative via exact point-mass penalized argmax in SparseDist .
Those first four days of community tests already showed the memory thesis holds across real machines: 18.8 GiB peak RAM after vision + 65.8K context on an M5 Pro, 16.3 GB RAM at 100K context on a base 24 GB M5, and on my own 2021 M1 Max 64 GB:
+--------------------------------------------------+---------------------+------------------------+
| Measured on 2021 M1 Max 64 GB (Swift-4bit, TQ4) | v0.1.8 | Reference / Notes |
+--------------------------------------------------+---------------------+----------

[truncated]
