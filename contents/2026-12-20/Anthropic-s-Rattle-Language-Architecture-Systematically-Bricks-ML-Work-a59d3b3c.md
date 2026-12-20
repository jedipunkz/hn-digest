---
source: "https://macintog.github.io/rattle-ml-audit/"
hn_url: "https://news.ycombinator.com/item?id=50982662"
title: "Anthropic's Rattle Language Architecture Systematically Bricks ML Work"
article_title: "Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work"
image: "https://macintog.github.io/rattle-ml-audit/og-image.png"
author: "myth_drannon"
captured_at: "2026-12-20T23:06:46Z"
capture_tool: "hn-digest"
hn_id: 50982662
score: 13
comments: 6
posted_at: "2026-12-20T22:38:49Z"
tags:
  - hacker-news
---

# Anthropic's Rattle Language Architecture Systematically Bricks ML Work

- HN: [50982662](https://news.ycombinator.com/item?id=50982662)
- Source: [macintog.github.io](https://macintog.github.io/rattle-ml-audit/)
- Score: 13
- Comments: 6
- Posted: 2026-12-20T22:38:49Z

## Translation

Title: Anthropic's Rattle Language Architecture Systematically Bricks ML Work
Article title: Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work
Description: A 59,147-file source audit of anthropics/rattle (commit 3237c149) identifies seven design contours that degrade quantized math, block zero-copy weight loading, strip proofs across Python/GPU FFI, and put frontier-model refusal policies in the compiler critical path.

Article text:
Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work
A 59,147-file source audit of anthropics/rattle (December 20, 2026) identifies seven interlocking design contours that starve AI training and inference of hardware instructions, inflict 10× to 100× numerical slowdowns, strip formal proofs at every Python or GPU boundary, and place frontier-model refusal policies directly in the compiler critical path.
Architectural Contouring Across the Stack
When an AI laboratory announces that future models will actively refuse or disrupt machine learning research it deems sensitive—and simultaneously releases a headline open-source programming language designed for "a world where LLMs write most code"—the obvious security question is whether the language itself is rigged against independent AI builders.
We audited the Rattle repository assuming adversarial intent. Rattle contains no overt tampering: it ships under unmodified Apache 2.0, its Bazel build disables network access by default, it makes no phone-home calls to Anthropic servers, and its bundled AI agent skills contain no hidden prompt-injection tags.
Instead, the obstacles are built into the language's design: architectural contouring . You do not need a keyword censor inside a compiler if the language's math rules, memory allocator, operating-system permissions, and proof engine are shaped so that defensive utilities (like file compressors or config parsers) fly, while every load-bearing pillar of modern machine learning either grinds to a crawl, crashes virtual memory, or loses all safety guarantees.
Isolated CPU utilities pass straight to verified binaries while ML and GPU paths hit hard architectural walls
Conceptual dataflow of Rattle and its AnTT proof engine derived from compiler CLI guards, MIR intrinsics, and Linux syscall specifications.
Rattle on December 17, Model-Level ML Blocks on December 18
Build logs, Modified by Anthropic file headers, and AnTT's soundness record trace how the release came together. After rewriting the proof stack in six days, Anthropic open-sourced Rattle on December 17, 2026, then published Expanding our safeguards on AI research less than 36 hours later—announcing default blocks and weight-level training caps against external LLM research.
Jun 2026
Covert ML weakening on Fable 5. Anthropic deploys an undisclosed safeguard that weakens Claude's answers on model-development requests, later replacing it with a visible model fallback.
Aug 14 – Oct 15, 2026
AnTT pinned and red-teamed daily. After its August 14 Risk Report, Anthropic pins AnTT to nightly-2026-08-15 ( antt/rust-toolchain.toml ), starts tracking trunk soundness faults on August 31, and runs daily AI-agent attacks from September 3 through October 15 ( antt/docs/overview.md ).
Nov 2026
Fable 5.2 training caps and AnTT audit. Starting with Claude Fable 5.2, Anthropic modifies public-model training to cap gains on pretraining methods, architectures, and kernels. AnTT's soundness log opens November 24, and a November 27 audit exposes 139 "wrong yes" bugs in the original kernel and elaborator ( antt/docs/soundness-record.md ).
Dec 2 – 10, 2026
RSP raises automated AI R&D risk. Anthropic updates its Responsible Scaling Policy and Risk Reports, moving automated AI R&D catastrophic risk from "low" to "uncertain" and warning that its safety arguments may soon fail unless progress in that area slows.
Dec 11 – 16, 2026
Six-day AI rewrite across 9,727 files. Anthropic discards AnTT's original kernel and elaborator, using AI agents to rewrite kernels/judge , kernels/proved , the 410k-line elaborator, and core tactics ( rw , simp , omega , grind ). Four closed proofs of false ( J2–J5 ) are patched December 11–14, tactics are replaced after December 15, 9,727 files receive Modified by Anthropic headers across December 13–15, and line counts freeze December 16.
Dec 17 – 18, 2026
Rattle ships Dec 17; Opus ML blocks follow Dec 18. On December 17 (10:59 AM PST), Sujay Jayakar pushes anthropics/rattle as a single commit ( 3237c149 ), leaving the old kernel, Lean soundness proof, translator patches, reference checker, and ~1,950 open fault records private. Less than 36 hours later, co-founder Sam McCandlish announces default blocks on the next Claude Opus for LLM pretraining data, tokenizers, model architectures, optimizers, and scaling (flagging RL for future models), confirms Fable 5.2+ training caps on architectures and kernels, and exempts Anthropic's internal research models.
Same targets across both releases. Fable 5.2+ training caps throttle kernels and architectures, and the next Opus blocks tokenizers, optimizers, architectures, and scaling. Those are the exact surfaces broken in Rattle: scalar SIMD float casts, the four-way vpdpbusd VNNI/FFI lockout, mandatory subnormal floats for optimizers, 50M-step proof caps on static BPE tokenizer tables, and the 64 GiB tensor VMA ceiling.
The prover dependency closes the loop. Rattle requires agent-authored proofs to preserve memory safety because --unproved breaks it. External engineers verifying ML code with Claude hit the December 18 blocks and Fable 5.2+ caps, while Anthropic's internal models keep unrestricted ML capability alongside the unpublished verification oracles.
Seven Structural Classes That Degrade or Block Machine Learning
Across the compiler, proof kernel, standard library, and Linux syscall model, the restrictions cluster around the exact primitives required to train, quantize, load, and serve neural networks. Seven structural classes account for the impact:
AI-Model Refusals Become the Compiler Gatekeeper
In ordinary languages like Rust or C++, human programmers write code and the compiler checks memory safety automatically. Rattle moves memory safety into mathematical proofs written in AnTT —a brand-new proof language explicitly optimized for "agent-authored code" rather than human readability. If you turn proofs off ( --unproved ), even "safe" Rattle code can corrupt memory. By making non-trivial development dependent on frontier AI agents, Anthropic shifts enforcement out of the open-source compiler and into closed model weights: if Claude refuses to prove an ML kernel or optimizer, the build fails.
Crippled Quantized Math and a VNNI Catch-22
Running local LLMs relies on quantization—storing weights as compact 4-bit or 8-bit integers and converting them in bulk into floating-point numbers inside CPU vector registers ( SIMD ), while half-precision formats ( f16 , bf16 , fp8 ) do not exist in Rattle at all. Rattle converts vector integers to floats one single number at a time via a stack array loop. Even though Anthropic modeled Intel/AMD's dedicated neural-network dot-product instruction ( vpdpbusd , AVX-VNNI), the compiler disables it in normal code, blocks it completely if you link any external C or GPU library, and silently swaps it out for slow fallback code during unproved test builds.
Mandatory 10×–100× Subnormal Float Slowdowns
As neural networks train or run attention layers, millions of tiny numbers shrink close to zero ("denormal" or "subnormal" floats). Standard x86 chips slow down by 10× to 100× on subnormals unless software flips two hardware switches in the CPU's MXCSR control register: Flush-To-Zero ( FTZ ) and Denormals-Are-Zero ( DAZ ). PyTorch, MKL, OpenBLAS, and llama.cpp turn these on automatically. Rattle forbids turning them on—and if you link an ML library that flips FTZ / DAZ on thread startup, it silently invalidates every floating-point proof in your program.
Zero Proofs for Python Extensions or GPU Code
Production ML stacks rarely ship as standalone command-line binaries; teams compile fast native shared libraries ( .so plugins) loaded by Python and PyTorch, or call out to NVIDIA CUDA and AMD ROCm drivers. Rattle's shared-library builder ( rattle_join ) hardcodes --unproved —stripping 100% of formal verification and memory safety, disabling inline assembly, and restricting a process to a single non-reloadable ( -z nodelete ) library. Calling CUDA via C FFI likewise bans all verified inline assembly ( asm fn ) and C callbacks, while Rattle's 6-command ioctl whitelist blocks talking to /dev/nvidia* or /dev/kfd directly.
Blocked Weight Loading and a 64 GiB Tensor Memory Crash
Modern LLM engines open 20 GB to 500 GB weight files ( safetensors or GGUF ) instantly via memory mapping ( mmap ), pin weights in RAM ( mlock ), or stream directly from NVMe SSDs ( O_DIRECT ). Rattle bans all three in verified code, forcing full-file copies into anonymous RAM while competing with the kernel page cache. Once weights or activations live across separate tensor buffers, Rattle's heap assigns conflicting Linux huge-page flags to zero-filled blocks ( ≥ 1.5 MiB ) versus ~2 MiB uninitialized mappings. Linux refuses to merge adjacent mappings with mismatched flags, exhausting its ~65,530 VMA limit and crashing around ~64 GiB—even on a 256 GB server.
Multi-Socket, Multiprocess, and Zero-Copy Network Blocks
Scaling ML across big hardware requires pinning threads to specific CPU chiplets ( sched_setaffinity ), keeping weights on local memory controllers ( mbind NUMA policies), spawning parallel data-loading workers ( fork and shmget shared memory), and streaming tensors straight from network cards into GPU memory (Linux's MSG_SOCK_DEVMEM and MSG_ZEROCOPY ). All of those Linux primitives are excluded or masked out in Rattle's syscall layer, while Ordering::Relaxed atomics are forced to pay full acquire/release barrier semantics and default HashMap s use a public fixed seed vulnerable to HashDoS.
Withheld Verification Oracles and Confidential-VM Exclusions
Anthropic asks external users to trust an AI-written proof kernel rewritten days before launch that "no person has read... line by line," while withholding the Lean soundness proof, translator patches, 9,900-line reference checker, and ~1,950 logged open faults. Simultaneously, Rattle's hardware claim explicitly excludes encrypted confidential VMs ( AMD SEV , Intel TDX —used by labs to shield weights from cloud hosts) and any modern CPU reporting a CPUID leaf newer than Rattle's snapshot, while silently erasing #[forbid(unsafe_code)] in ported Rust files.
Part II: Vetted Code-Level Technical Audit
Exact file paths, line numbers, verbatim code excerpts, and failure mechanics from anthropics/rattle source files, AnTT specifications, Bazel rules, and threat-model disclosures.
Asymmetric Trust, Withheld Oracles, and Unproved Memory Corruption
Rattle's security pitch rests on lowering function contracts ( requires / ensures ) over MIR into proof obligations checked by AnTT , backed by a verified MIR-to-x86 backend. Auditing the actual Trusted Computing Base (TCB) across antt/docs/overview.md , antt/docs/kernel/proved.md , antt/docs/soundness-record.md , and rattle/docs/THREAT_MODEL_DETAILS.md exposes a sharp verification asymmetry between Anthropic and external users.
1. An AI-Written, Unread Kernel With Unpublished Proofs
According to antt/docs/overview.md:12–14, 88–90 , AnTT's main Rust proof kernel ( antt/kernels/judge , 17,238 LOC ), proved rechecker kernel ( antt/kernels/proved , 16,574 LOC ), and elaborator ( 410,123 LOC ) were rewritten by one family of AI models in December 2026, days before public release. No human has read the main kernel line by line ( rattle/docs/THREAT_MODEL.md:21 ). Between December 11 and December 14, four closed proofs of false ( ⊥ ) were discovered on trunk in kernels/judge (rows J2–J5 in antt/docs/soundness-record.md ), two of them 32-bit counter overflows reachable from ordinary source text at 16–51 GiB RAM.
To compensate, Anthropic cites a Lean soundness theorem over kernels/proved via Charon and Aeneas—but keeps the Lean proof, translation scripts, custom Charon/Aeneas patches, 9,900-line reference checker, rival compiled kernel, and internal bug trackers holding ~750 open faults plus ~1,200 post-rewrite faults unpublished ( antt/docs/overview.md:62, 88 ; antt/doc

[truncated]

## Original Extract

A 59,147-file source audit of anthropics/rattle (commit 3237c149) identifies seven design contours that degrade quantized math, block zero-copy weight loading, strip proofs across Python/GPU FFI, and put frontier-model refusal policies in the compiler critical path.

Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work
A 59,147-file source audit of anthropics/rattle (December 20, 2026) identifies seven interlocking design contours that starve AI training and inference of hardware instructions, inflict 10× to 100× numerical slowdowns, strip formal proofs at every Python or GPU boundary, and place frontier-model refusal policies directly in the compiler critical path.
Architectural Contouring Across the Stack
When an AI laboratory announces that future models will actively refuse or disrupt machine learning research it deems sensitive—and simultaneously releases a headline open-source programming language designed for "a world where LLMs write most code"—the obvious security question is whether the language itself is rigged against independent AI builders.
We audited the Rattle repository assuming adversarial intent. Rattle contains no overt tampering: it ships under unmodified Apache 2.0, its Bazel build disables network access by default, it makes no phone-home calls to Anthropic servers, and its bundled AI agent skills contain no hidden prompt-injection tags.
Instead, the obstacles are built into the language's design: architectural contouring . You do not need a keyword censor inside a compiler if the language's math rules, memory allocator, operating-system permissions, and proof engine are shaped so that defensive utilities (like file compressors or config parsers) fly, while every load-bearing pillar of modern machine learning either grinds to a crawl, crashes virtual memory, or loses all safety guarantees.
Isolated CPU utilities pass straight to verified binaries while ML and GPU paths hit hard architectural walls
Conceptual dataflow of Rattle and its AnTT proof engine derived from compiler CLI guards, MIR intrinsics, and Linux syscall specifications.
Rattle on December 17, Model-Level ML Blocks on December 18
Build logs, Modified by Anthropic file headers, and AnTT's soundness record trace how the release came together. After rewriting the proof stack in six days, Anthropic open-sourced Rattle on December 17, 2026, then published Expanding our safeguards on AI research less than 36 hours later—announcing default blocks and weight-level training caps against external LLM research.
Jun 2026
Covert ML weakening on Fable 5. Anthropic deploys an undisclosed safeguard that weakens Claude's answers on model-development requests, later replacing it with a visible model fallback.
Aug 14 – Oct 15, 2026
AnTT pinned and red-teamed daily. After its August 14 Risk Report, Anthropic pins AnTT to nightly-2026-08-15 ( antt/rust-toolchain.toml ), starts tracking trunk soundness faults on August 31, and runs daily AI-agent attacks from September 3 through October 15 ( antt/docs/overview.md ).
Nov 2026
Fable 5.2 training caps and AnTT audit. Starting with Claude Fable 5.2, Anthropic modifies public-model training to cap gains on pretraining methods, architectures, and kernels. AnTT's soundness log opens November 24, and a November 27 audit exposes 139 "wrong yes" bugs in the original kernel and elaborator ( antt/docs/soundness-record.md ).
Dec 2 – 10, 2026
RSP raises automated AI R&D risk. Anthropic updates its Responsible Scaling Policy and Risk Reports, moving automated AI R&D catastrophic risk from "low" to "uncertain" and warning that its safety arguments may soon fail unless progress in that area slows.
Dec 11 – 16, 2026
Six-day AI rewrite across 9,727 files. Anthropic discards AnTT's original kernel and elaborator, using AI agents to rewrite kernels/judge , kernels/proved , the 410k-line elaborator, and core tactics ( rw , simp , omega , grind ). Four closed proofs of false ( J2–J5 ) are patched December 11–14, tactics are replaced after December 15, 9,727 files receive Modified by Anthropic headers across December 13–15, and line counts freeze December 16.
Dec 17 – 18, 2026
Rattle ships Dec 17; Opus ML blocks follow Dec 18. On December 17 (10:59 AM PST), Sujay Jayakar pushes anthropics/rattle as a single commit ( 3237c149 ), leaving the old kernel, Lean soundness proof, translator patches, reference checker, and ~1,950 open fault records private. Less than 36 hours later, co-founder Sam McCandlish announces default blocks on the next Claude Opus for LLM pretraining data, tokenizers, model architectures, optimizers, and scaling (flagging RL for future models), confirms Fable 5.2+ training caps on architectures and kernels, and exempts Anthropic's internal research models.
Same targets across both releases. Fable 5.2+ training caps throttle kernels and architectures, and the next Opus blocks tokenizers, optimizers, architectures, and scaling. Those are the exact surfaces broken in Rattle: scalar SIMD float casts, the four-way vpdpbusd VNNI/FFI lockout, mandatory subnormal floats for optimizers, 50M-step proof caps on static BPE tokenizer tables, and the 64 GiB tensor VMA ceiling.
The prover dependency closes the loop. Rattle requires agent-authored proofs to preserve memory safety because --unproved breaks it. External engineers verifying ML code with Claude hit the December 18 blocks and Fable 5.2+ caps, while Anthropic's internal models keep unrestricted ML capability alongside the unpublished verification oracles.
Seven Structural Classes That Degrade or Block Machine Learning
Across the compiler, proof kernel, standard library, and Linux syscall model, the restrictions cluster around the exact primitives required to train, quantize, load, and serve neural networks. Seven structural classes account for the impact:
AI-Model Refusals Become the Compiler Gatekeeper
In ordinary languages like Rust or C++, human programmers write code and the compiler checks memory safety automatically. Rattle moves memory safety into mathematical proofs written in AnTT —a brand-new proof language explicitly optimized for "agent-authored code" rather than human readability. If you turn proofs off ( --unproved ), even "safe" Rattle code can corrupt memory. By making non-trivial development dependent on frontier AI agents, Anthropic shifts enforcement out of the open-source compiler and into closed model weights: if Claude refuses to prove an ML kernel or optimizer, the build fails.
Crippled Quantized Math and a VNNI Catch-22
Running local LLMs relies on quantization—storing weights as compact 4-bit or 8-bit integers and converting them in bulk into floating-point numbers inside CPU vector registers ( SIMD ), while half-precision formats ( f16 , bf16 , fp8 ) do not exist in Rattle at all. Rattle converts vector integers to floats one single number at a time via a stack array loop. Even though Anthropic modeled Intel/AMD's dedicated neural-network dot-product instruction ( vpdpbusd , AVX-VNNI), the compiler disables it in normal code, blocks it completely if you link any external C or GPU library, and silently swaps it out for slow fallback code during unproved test builds.
Mandatory 10×–100× Subnormal Float Slowdowns
As neural networks train or run attention layers, millions of tiny numbers shrink close to zero ("denormal" or "subnormal" floats). Standard x86 chips slow down by 10× to 100× on subnormals unless software flips two hardware switches in the CPU's MXCSR control register: Flush-To-Zero ( FTZ ) and Denormals-Are-Zero ( DAZ ). PyTorch, MKL, OpenBLAS, and llama.cpp turn these on automatically. Rattle forbids turning them on—and if you link an ML library that flips FTZ / DAZ on thread startup, it silently invalidates every floating-point proof in your program.
Zero Proofs for Python Extensions or GPU Code
Production ML stacks rarely ship as standalone command-line binaries; teams compile fast native shared libraries ( .so plugins) loaded by Python and PyTorch, or call out to NVIDIA CUDA and AMD ROCm drivers. Rattle's shared-library builder ( rattle_join ) hardcodes --unproved —stripping 100% of formal verification and memory safety, disabling inline assembly, and restricting a process to a single non-reloadable ( -z nodelete ) library. Calling CUDA via C FFI likewise bans all verified inline assembly ( asm fn ) and C callbacks, while Rattle's 6-command ioctl whitelist blocks talking to /dev/nvidia* or /dev/kfd directly.
Blocked Weight Loading and a 64 GiB Tensor Memory Crash
Modern LLM engines open 20 GB to 500 GB weight files ( safetensors or GGUF ) instantly via memory mapping ( mmap ), pin weights in RAM ( mlock ), or stream directly from NVMe SSDs ( O_DIRECT ). Rattle bans all three in verified code, forcing full-file copies into anonymous RAM while competing with the kernel page cache. Once weights or activations live across separate tensor buffers, Rattle's heap assigns conflicting Linux huge-page flags to zero-filled blocks ( ≥ 1.5 MiB ) versus ~2 MiB uninitialized mappings. Linux refuses to merge adjacent mappings with mismatched flags, exhausting its ~65,530 VMA limit and crashing around ~64 GiB—even on a 256 GB server.
Multi-Socket, Multiprocess, and Zero-Copy Network Blocks
Scaling ML across big hardware requires pinning threads to specific CPU chiplets ( sched_setaffinity ), keeping weights on local memory controllers ( mbind NUMA policies), spawning parallel data-loading workers ( fork and shmget shared memory), and streaming tensors straight from network cards into GPU memory (Linux's MSG_SOCK_DEVMEM and MSG_ZEROCOPY ). All of those Linux primitives are excluded or masked out in Rattle's syscall layer, while Ordering::Relaxed atomics are forced to pay full acquire/release barrier semantics and default HashMap s use a public fixed seed vulnerable to HashDoS.
Withheld Verification Oracles and Confidential-VM Exclusions
Anthropic asks external users to trust an AI-written proof kernel rewritten days before launch that "no person has read... line by line," while withholding the Lean soundness proof, translator patches, 9,900-line reference checker, and ~1,950 logged open faults. Simultaneously, Rattle's hardware claim explicitly excludes encrypted confidential VMs ( AMD SEV , Intel TDX —used by labs to shield weights from cloud hosts) and any modern CPU reporting a CPUID leaf newer than Rattle's snapshot, while silently erasing #[forbid(unsafe_code)] in ported Rust files.
Part II: Vetted Code-Level Technical Audit
Exact file paths, line numbers, verbatim code excerpts, and failure mechanics from anthropics/rattle source files, AnTT specifications, Bazel rules, and threat-model disclosures.
Asymmetric Trust, Withheld Oracles, and Unproved Memory Corruption
Rattle's security pitch rests on lowering function contracts ( requires / ensures ) over MIR into proof obligations checked by AnTT , backed by a verified MIR-to-x86 backend. Auditing the actual Trusted Computing Base (TCB) across antt/docs/overview.md , antt/docs/kernel/proved.md , antt/docs/soundness-record.md , and rattle/docs/THREAT_MODEL_DETAILS.md exposes a sharp verification asymmetry between Anthropic and external users.
1. An AI-Written, Unread Kernel With Unpublished Proofs
According to antt/docs/overview.md:12–14, 88–90 , AnTT's main Rust proof kernel ( antt/kernels/judge , 17,238 LOC ), proved rechecker kernel ( antt/kernels/proved , 16,574 LOC ), and elaborator ( 410,123 LOC ) were rewritten by one family of AI models in December 2026, days before public release. No human has read the main kernel line by line ( rattle/docs/THREAT_MODEL.md:21 ). Between December 11 and December 14, four closed proofs of false ( ⊥ ) were discovered on trunk in kernels/judge (rows J2–J5 in antt/docs/soundness-record.md ), two of them 32-bit counter overflows reachable from ordinary source text at 16–51 GiB RAM.
To compensate, Anthropic cites a Lean soundness theorem over kernels/proved via Charon and Aeneas—but keeps the Lean proof, translation scripts, custom Charon/Aeneas patches, 9,900-line reference checker, rival compiled kernel, and internal bug trackers holding ~750 open faults plus ~1,200 post-rewrite faults unpublished ( antt/docs/overview.md:62, 88 ; antt/doc

[truncated]
