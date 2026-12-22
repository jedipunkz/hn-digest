---
source: "https://www.garygitton.com/notes/rattle-lineage-audit"
hn_url: "https://news.ycombinator.com/item?id=51010508"
title: "Rattle, Anthropic's new language: 70% from open source, under 6% net-new code?"
article_title: "I Audited Rattle, Anthropic's New Language: 70% From Open Source: Gary Gitton"
image: "https://www.garygitton.com/assets/card_rattle_audit_og.png"
author: "garygitton"
captured_at: "2026-12-22T18:50:36Z"
capture_tool: "hn-digest"
hn_id: 51010508
score: 118
comments: 44
posted_at: "2026-12-22T17:56:45Z"
tags:
  - hacker-news
---

# Rattle, Anthropic's new language: 70% from open source, under 6% net-new code?

- HN: [51010508](https://news.ycombinator.com/item?id=51010508)
- Source: [www.garygitton.com](https://www.garygitton.com/notes/rattle-lineage-audit)
- Score: 118
- Comments: 44
- Posted: 2026-12-22T17:56:45Z

## Translation

Title: Rattle, Anthropic's new language: 70% from open source, under 6% net-new code?
Article title: I Audited Rattle, Anthropic's New Language: 70% From Open Source: Gary Gitton
Description: 52.0% translated/ported OSS, 18.3% re-implemented code, Coq logic & x86 specs, 20.4% AI proof scripts (5.8% net-new), and 0.003% literal overlap vs 68 repos.

Article text:
I Audited Rattle, Anthropic's New Language: 70% From Open Source: Gary Gitton Skip to content GG GG Gary Gitton Home Work Notes Contact FR FORENSIC AUDIT · OPEN SOURCE LINEAGE · 2026-12-21
I Audited Rattle, Anthropic's New Language: 70% From Open Source, Under 6% Net-New Code
On December 17, 2026, Anthropic released 13.28M lines of a new programming language called Rattle. Auditing all 57,870 regular files against 68 cloned repositories shows why text scanners only see 0.003% literal copy-paste: 70.3% (9.33M lines) translates, ports, or re-implements 204+ open-source projects and Coq/Lean specs, 20.4% (2.71M) is AI-generated proof scripts built mostly on published theorem plans, and 9.3% (1.24M) is tests and docs, leaving just 5.8% (~773k lines) of genuinely net-new code and proofs.
What my audit found: Rattle was not built from scratch. Across all 13,280,630 lines (57,870 regular files, excluding symlinks) checked against 68 cloned repositories, 100% of the repo breaks down into four parts: 52.0% (6.90M) directly translated or ported from open source, 18.3% (2.43M) re-implemented compilers, Coq logic (386k), and x86 specs (200k) (70.3% / 9.33M combined), 20.4% (2.71M) AI-generated .antt proof scripts built mostly on CompCert, StarMalloc, and RustHornBelt theorem plans, and 9.3% (1.24M) tests and docs. Across the whole repo, only 5.8% (~773k lines) is genuinely net-new code and proofs. Text scanners see 0.003% literal copy-paste, yet 653 of 668 C++ fast_float constants surfaced in powers.rt under an Anthropic copyright header.
Literal copy-paste seen by scanners
121 / 4.45M 4-line blocks vs. 68 repos · 0 GPL files copied
From 204+ OSS & Coq/Lean projects
52.0% translated/ported (6.90M) + 18.3% re-impl/Coq/x86 (2.43M)
Genuinely net-new code & proofs
~773k / 13.28M lines (rest: 20.4% AI proofs on OSS plans + 9.3% tests)
What is Rattle? Published on GitHub as anthropics/rattle under the permissive Apache-2.0 ⓘ license, Rattle pairs a Rust-inspired systems language with AnTT ⓘ and a formal model of x86 ⓘ chips. Because it is an unmaintained research preview, it gives builders a rare public window into how frontier AI writes large systems beside existing open-source libraries.
1. 653 Open-Source Constants Under Anthropic's Copyright
Pure mathematical constants are not copyrightable on their own, so matching numbers do not allege illegal copying. Yet inside a routine decimal-to-binary float parser ⓘ , 653 out of 668 exact constants match a widely used open-source C++ library character for character, while line 1 carries a fresh Copyright 2026 Anthropic PBC stamp.
Why does that identify provenance? Because rattle/library/core/src/str/parse_float/powers.rt pairs the exact 668-entry packed 128-bit fastfloat/fast_float Eisel-Lemire layout (97.8%; the 15 differing entries reflect exponent-bound offsets) with three sibling files ( estimate.rt , exact.rt , numeral.rt ) that rattle/NOTICE ⓘ already credits to fast_float . Yet powers.rt sits outside third_party/ ⓘ and is omitted from that NOTICE file list — showing how 72-hour attribution triage misses real origins after large-scale translation.
Exhibit A: 653 C++ fast_float Constants Under Anthropic's Copyright
Outside third_party/ and omitted from rattle/NOTICE#L856-L859 (which credits fast_float for estimate.rt, exact.rt, and numeral.rt): 653/668 matching 128-bit power-of-5 table entries stamped // Copyright 2026 Anthropic PBC.
1. Upstream C++ (fastfloat/fast_float) — fast_table.h :: power_of_five_128
41 │ constexpr static uint64_t power_of_five_128[number_of_entries] = {
42 │ 0xeef453d6923bd65a , 0x113faa2906a13b3f ,
43 │ 0x9558b4661b6565f8 , 0x4ac7ca59a424c507 ,
44 │ 0xbaaee17fa23ebf76 , 0x5d79bcf00d2df649 ,
45 │ 0xe95a99df8ace6f53 , 0xf4d82c2c107973dc ,
46 │ 0x91d8a02bb6c10594 , 0x79071b9b8a4be869 , ↓ Power-of-5 digits are mathematical constants, yet powers.rt pairs the same packed 128-bit layout (653/668 matching fast_table.h) with an Eisel-Lemire parser under // Copyright 2026 Anthropic PBC (line 1) while omitted from fast_float's NOTICE list. 2. Rattle (3237c14, Copyright Anthropic) — parse_float/powers.rt :: POWERS
15 │ const POWERS: &[u128; 668] = &[
16 │ 0xeef453d6923bd65a_113faa2906a13b3f ,
17 │ 0x9558b4661b6565f8_4ac7ca59a424c507 ,
18 │ 0xbaaee17fa23ebf76_5d79bcf00d2df649 ,
19 │ 0xe95a99df8ace6f53_f4d82c2c107973dc ,
20 │ 0x91d8a02bb6c10594_79071b9b8a4be869 , LOOK AT LINES 41-60 Upstream C++ fast_float/fast_table.h 64-bit hex table × Upstream C++ fast_float/fast_table.h 64-bit hex table · PNG ↗
Rattle powers.rt stamped // Copyright 2026 Anthropic PBC · PNG ↗
2. Why License Scanners Only See 0.003%
Imagine taking 204 recipes from French or German cookbooks and having a translator rewrite every instruction into a brand-new language with fresh dish names. A text plagiarism checker would report almost zero overlap, unless a table of 668 exact measurements slipped through unchanged under a new copyright stamp. That structural side-effect is syntax scrubbing ⓘ .
When I compared all 4.45 million non-empty, comment-stripped 4-line code blocks ⓘ in Rattle's core (excluding antt/mathlib/ ⓘ , translated from leanprover-community/mathlib4 ) against 68 locally cloned repositories (including Coq/Rocq, F*, HOL4, Lean 4, and Sail formal-verification codebases such as CompCert , Vellvm , promising-seq-coq , llvmtwin-coq , Nola , Iris , VST , StarMalloc , CakeML , and sail-x86 ), automated scanning found only 121 identical blocks: 0.003% apparent copy-paste (and zero 4-line overlaps across all 13 newly cloned Coq/F*/Lean proof repos). Across the full 13.28M-line repository, 204 cataloged open-source libraries appear in our inventory (77 with ported or matched code and 127 LICENSE -only design credits, across 265 third_party/ folders), while 6 NOTICE files cite 245+ projects and papers.
Yet the lineage goes far beyond one lookup table. rattle/NOTICE (line 100) notes that the unpublished internal predecessor ("the earlier Rattle") wrote some bodies such as hash/sip.rt "from memory", while lines 392–416 describe a separate pre-release audit where models compared files side by side against upstream repositories to classify attribution. Every one of the 18 sampled "Nearly its code" entries in rattle/NOTICE ( log.rt , arc.rt , lazy_lock.rt , hints.rt , and others) is a symlink into third_party/ —making powers.rt outside third_party/ stand out even more. Across 649 long string literals in the rewritten core, 648 were reworded while preserving the exact upstream state machines from mimalloc and memchr .
Did Anthropic break copyright or open-source law? No evidence in my audit suggests illegal copying. Copying strict share-alike ( GPL/AGPL ⓘ ) code into an Apache-2.0 release would violate that license, yet I found zero GPL or AGPL source files copied anywhere in Rattle. Notably, the 6 NOTICE files do explicitly cite 8 copyleft projects (Linux/KVM/Xen under GPL-2.0, VirtualBox under GPL-3.0, illumos under CDDL, glibc under LGPL-2.1, Creusot under LGPL-2.1, Gappa under CeCILL-2.1/GPL, GMP under LGPL/GPL, and the 1Lab under AGPL-3.0) consulted strictly for constants, errata, behaviors, or design ideas.
Instead, the team drew ported code from permissive libraries (MIT, Apache-2.0, BSD), credited 245+ projects in NOTICE files, and rewrote logic into a new syntax where 1990s copyright protects literal text rather than underlying algorithms. Nobody had to break the law for 70.3% of a 13.28M-line codebase (52.0% directly translated/ported plus 18.3% re-implemented compilers, Coq-derived separation logic, and XED/Lean x86 specs) to trace to open-source and formal-verification prior art while showing 0.003% apparent copy-paste.
1. SOURCES (204 CATALOGED LIBS) 2. VERIFIED LINEAGE (100% = 13.28M) 3. RATTLE REPOSITORY TARGETS Lean 4 & Agda Proof Libs (30) mathlib4 (5.92M) + maps/port (687k), agda/cubical (60k), lean4, cooltt Coq / Rocq, F* & Formal Specs (13) Iris, Nola (borrow.v), RefinedRust, MiniRust, CompCert, StarMalloc Systems: Rust, C/C++ & Go/Zig (161) 118 Rust + 33 C/C++ + 10 Go/Zig/Other rustc (64k), llvm (26k), xed (17k), fast_float AI Tactic Proofs & New Rattle Glue AI .antt proofs on OSS theorem plans (only 5.8% / 773k repo-wide is net-new) 52.0% (6.90M) · Translated & Ported 44.6% Mathlib4 (5.92M) + 5.2% maps (687k) + 2.2% third_party/ ports (295k · 76 libs) 18.3% (2.43M) · Re-Impl, Coq & x86 1.03M .rt + 814k antt + 386k Coq logic + 200k x86 specs (70.3% w/ translated) 20.4% (2.71M) · AI Proof Scripts (.antt) 2.69M rattle + 23k antt/x86 (CompCert & StarMalloc plans; 0 copied lines vs 68 repos) 9.3% (1.24M) · Tests, Fixtures & Docs 852k antt + 383k rattle + 4k x86 tests/docs antt/ Translated/ported (6.72M), crates (824k), tests, fixtures & docs (852k) 8.39M LOC (63.2%) rattle/ .antt proofs (2.69M), .rt/logic (1.41M), third_party (167k), tests/docs (383k) 4.65M LOC (35.0%) x86-model/ 200k XED/Lean + 18k ports + 16k proofs/docs 234k LOC (1.8%) CC BY 4.0 · Free to reuse with attribution to @garygitton 3. 72 Hours Before Launch: The Last-Minute Triage
Rattle did not start from a blank file in December 2026. Its acknowledgments trace the architecture to academic program logic ⓘ ( Iris , RustBelt , RefinedRust ) and cubical type theory ⓘ ( Agda , cooltt ).
They also cite LLVM 22.1.0 and rustc 1.99.0-nightly (August 2026). Notably, rattle/NOTICE cites "the earlier Rattle" 14 times as an internal toolchain that was never released, alongside an unpublished earlier AnTT kernel ⓘ noted in antt/docs/soundness-record.md .
Up to November 2026 (private development): the unpublished earlier Rattle compiler, float parser, and standard library seeded the self-hosted ⓘ rewrite, while internal red-teaming ⓘ on AnTT ran from late September 2026.
December 13 to 15, 2026 (72-hour attribution triage): bulk Modified by Anthropic headers touched 9,160 files on December 13, 543 files on December 14 (alongside 1,238 symlinks ⓘ pointing into third_party/ out of 1,281 total symlinks, isolating adapted code across 76 libraries while 127 others hold only a LICENSE file crediting design ideas), and 24 files on December 15.
December 14 to 16, 2026 (side-by-side LLM audit): rattle/NOTICE records that models read files beside upstream repositories to classify each file as nearly its code / close / follows.
December 17, 2026 (single squashed commit): the repository was published as one squashed commit ⓘ ( 3237c14 ) with no prior git history, while 43,657 regular files carry standard Anthropic copyright headers (normal under Apache-2.0 for newly written or translated files, though powers.rt also kept one outside third_party/ ).
2010–AUG 2026 OSS & Academic Roots Iris, RustBelt, Agda, cooltt LLVM 22.1 & rustc Aug 2026 UP TO NOV 2026 Earlier Rattle (Private) Unreleased compiler & kernel Red-teamed Sep 28–Dec 15 DEC 13–15, 2026 72-Hour Sweep & Audit 9,160 / 543 / 24 header edits 1,238 third_party symlinks + audit DEC 17, 2026 Squashed Launch Single commit 3237c14 0 prior history; powers.rt missed CC BY 4.0 · Free to reuse with attribution to @garygitton 4. Where the 13 Million Lines Actually Come From
Anthropic deserves credit for releasing Rattle under Apache-2.0 ⓘ , keeping zero GPL/AGPL ⓘ files in the repository, publishing a candid 1,725-line rattle/NOTICE , and openly logging soundness defects in antt/docs/soundness-record.md .
Counting all 57,870 regular files directly (excluding all 1,281 symlinks so nothing is counted twice) yields four clean buckets totaling 13,280,630 lines (100.0%) . First, 52.0% (6.90M) are directly translated or ported from open source: Mathlib4 proofs at 44.6% (5.92M), Lean-to-AnTT name tables, porting tools, and translated antt/port modules at 5.2% (687k), and 76 non-Mathlib third_party/ libraries at 2.2% (295k). Second, 18.3% (2.43M) are re-implemented compilers, proof checkers, Coq logic, and x86 specs: 1.03M lines of Rattle .rt compiler, stdlib, and bootstrap (49k), 814k lines in antt/crates and kernels , 386k lines in rattle/logic/ transmuted from Coq N

[truncated]

## Original Extract

52.0% translated/ported OSS, 18.3% re-implemented code, Coq logic & x86 specs, 20.4% AI proof scripts (5.8% net-new), and 0.003% literal overlap vs 68 repos.

I Audited Rattle, Anthropic's New Language: 70% From Open Source: Gary Gitton Skip to content GG GG Gary Gitton Home Work Notes Contact FR FORENSIC AUDIT · OPEN SOURCE LINEAGE · 2026-12-21
I Audited Rattle, Anthropic's New Language: 70% From Open Source, Under 6% Net-New Code
On December 17, 2026, Anthropic released 13.28M lines of a new programming language called Rattle. Auditing all 57,870 regular files against 68 cloned repositories shows why text scanners only see 0.003% literal copy-paste: 70.3% (9.33M lines) translates, ports, or re-implements 204+ open-source projects and Coq/Lean specs, 20.4% (2.71M) is AI-generated proof scripts built mostly on published theorem plans, and 9.3% (1.24M) is tests and docs, leaving just 5.8% (~773k lines) of genuinely net-new code and proofs.
What my audit found: Rattle was not built from scratch. Across all 13,280,630 lines (57,870 regular files, excluding symlinks) checked against 68 cloned repositories, 100% of the repo breaks down into four parts: 52.0% (6.90M) directly translated or ported from open source, 18.3% (2.43M) re-implemented compilers, Coq logic (386k), and x86 specs (200k) (70.3% / 9.33M combined), 20.4% (2.71M) AI-generated .antt proof scripts built mostly on CompCert, StarMalloc, and RustHornBelt theorem plans, and 9.3% (1.24M) tests and docs. Across the whole repo, only 5.8% (~773k lines) is genuinely net-new code and proofs. Text scanners see 0.003% literal copy-paste, yet 653 of 668 C++ fast_float constants surfaced in powers.rt under an Anthropic copyright header.
Literal copy-paste seen by scanners
121 / 4.45M 4-line blocks vs. 68 repos · 0 GPL files copied
From 204+ OSS & Coq/Lean projects
52.0% translated/ported (6.90M) + 18.3% re-impl/Coq/x86 (2.43M)
Genuinely net-new code & proofs
~773k / 13.28M lines (rest: 20.4% AI proofs on OSS plans + 9.3% tests)
What is Rattle? Published on GitHub as anthropics/rattle under the permissive Apache-2.0 ⓘ license, Rattle pairs a Rust-inspired systems language with AnTT ⓘ and a formal model of x86 ⓘ chips. Because it is an unmaintained research preview, it gives builders a rare public window into how frontier AI writes large systems beside existing open-source libraries.
1. 653 Open-Source Constants Under Anthropic's Copyright
Pure mathematical constants are not copyrightable on their own, so matching numbers do not allege illegal copying. Yet inside a routine decimal-to-binary float parser ⓘ , 653 out of 668 exact constants match a widely used open-source C++ library character for character, while line 1 carries a fresh Copyright 2026 Anthropic PBC stamp.
Why does that identify provenance? Because rattle/library/core/src/str/parse_float/powers.rt pairs the exact 668-entry packed 128-bit fastfloat/fast_float Eisel-Lemire layout (97.8%; the 15 differing entries reflect exponent-bound offsets) with three sibling files ( estimate.rt , exact.rt , numeral.rt ) that rattle/NOTICE ⓘ already credits to fast_float . Yet powers.rt sits outside third_party/ ⓘ and is omitted from that NOTICE file list — showing how 72-hour attribution triage misses real origins after large-scale translation.
Exhibit A: 653 C++ fast_float Constants Under Anthropic's Copyright
Outside third_party/ and omitted from rattle/NOTICE#L856-L859 (which credits fast_float for estimate.rt, exact.rt, and numeral.rt): 653/668 matching 128-bit power-of-5 table entries stamped // Copyright 2026 Anthropic PBC.
1. Upstream C++ (fastfloat/fast_float) — fast_table.h :: power_of_five_128
41 │ constexpr static uint64_t power_of_five_128[number_of_entries] = {
42 │ 0xeef453d6923bd65a , 0x113faa2906a13b3f ,
43 │ 0x9558b4661b6565f8 , 0x4ac7ca59a424c507 ,
44 │ 0xbaaee17fa23ebf76 , 0x5d79bcf00d2df649 ,
45 │ 0xe95a99df8ace6f53 , 0xf4d82c2c107973dc ,
46 │ 0x91d8a02bb6c10594 , 0x79071b9b8a4be869 , ↓ Power-of-5 digits are mathematical constants, yet powers.rt pairs the same packed 128-bit layout (653/668 matching fast_table.h) with an Eisel-Lemire parser under // Copyright 2026 Anthropic PBC (line 1) while omitted from fast_float's NOTICE list. 2. Rattle (3237c14, Copyright Anthropic) — parse_float/powers.rt :: POWERS
15 │ const POWERS: &[u128; 668] = &[
16 │ 0xeef453d6923bd65a_113faa2906a13b3f ,
17 │ 0x9558b4661b6565f8_4ac7ca59a424c507 ,
18 │ 0xbaaee17fa23ebf76_5d79bcf00d2df649 ,
19 │ 0xe95a99df8ace6f53_f4d82c2c107973dc ,
20 │ 0x91d8a02bb6c10594_79071b9b8a4be869 , LOOK AT LINES 41-60 Upstream C++ fast_float/fast_table.h 64-bit hex table × Upstream C++ fast_float/fast_table.h 64-bit hex table · PNG ↗
Rattle powers.rt stamped // Copyright 2026 Anthropic PBC · PNG ↗
2. Why License Scanners Only See 0.003%
Imagine taking 204 recipes from French or German cookbooks and having a translator rewrite every instruction into a brand-new language with fresh dish names. A text plagiarism checker would report almost zero overlap, unless a table of 668 exact measurements slipped through unchanged under a new copyright stamp. That structural side-effect is syntax scrubbing ⓘ .
When I compared all 4.45 million non-empty, comment-stripped 4-line code blocks ⓘ in Rattle's core (excluding antt/mathlib/ ⓘ , translated from leanprover-community/mathlib4 ) against 68 locally cloned repositories (including Coq/Rocq, F*, HOL4, Lean 4, and Sail formal-verification codebases such as CompCert , Vellvm , promising-seq-coq , llvmtwin-coq , Nola , Iris , VST , StarMalloc , CakeML , and sail-x86 ), automated scanning found only 121 identical blocks: 0.003% apparent copy-paste (and zero 4-line overlaps across all 13 newly cloned Coq/F*/Lean proof repos). Across the full 13.28M-line repository, 204 cataloged open-source libraries appear in our inventory (77 with ported or matched code and 127 LICENSE -only design credits, across 265 third_party/ folders), while 6 NOTICE files cite 245+ projects and papers.
Yet the lineage goes far beyond one lookup table. rattle/NOTICE (line 100) notes that the unpublished internal predecessor ("the earlier Rattle") wrote some bodies such as hash/sip.rt "from memory", while lines 392–416 describe a separate pre-release audit where models compared files side by side against upstream repositories to classify attribution. Every one of the 18 sampled "Nearly its code" entries in rattle/NOTICE ( log.rt , arc.rt , lazy_lock.rt , hints.rt , and others) is a symlink into third_party/ —making powers.rt outside third_party/ stand out even more. Across 649 long string literals in the rewritten core, 648 were reworded while preserving the exact upstream state machines from mimalloc and memchr .
Did Anthropic break copyright or open-source law? No evidence in my audit suggests illegal copying. Copying strict share-alike ( GPL/AGPL ⓘ ) code into an Apache-2.0 release would violate that license, yet I found zero GPL or AGPL source files copied anywhere in Rattle. Notably, the 6 NOTICE files do explicitly cite 8 copyleft projects (Linux/KVM/Xen under GPL-2.0, VirtualBox under GPL-3.0, illumos under CDDL, glibc under LGPL-2.1, Creusot under LGPL-2.1, Gappa under CeCILL-2.1/GPL, GMP under LGPL/GPL, and the 1Lab under AGPL-3.0) consulted strictly for constants, errata, behaviors, or design ideas.
Instead, the team drew ported code from permissive libraries (MIT, Apache-2.0, BSD), credited 245+ projects in NOTICE files, and rewrote logic into a new syntax where 1990s copyright protects literal text rather than underlying algorithms. Nobody had to break the law for 70.3% of a 13.28M-line codebase (52.0% directly translated/ported plus 18.3% re-implemented compilers, Coq-derived separation logic, and XED/Lean x86 specs) to trace to open-source and formal-verification prior art while showing 0.003% apparent copy-paste.
1. SOURCES (204 CATALOGED LIBS) 2. VERIFIED LINEAGE (100% = 13.28M) 3. RATTLE REPOSITORY TARGETS Lean 4 & Agda Proof Libs (30) mathlib4 (5.92M) + maps/port (687k), agda/cubical (60k), lean4, cooltt Coq / Rocq, F* & Formal Specs (13) Iris, Nola (borrow.v), RefinedRust, MiniRust, CompCert, StarMalloc Systems: Rust, C/C++ & Go/Zig (161) 118 Rust + 33 C/C++ + 10 Go/Zig/Other rustc (64k), llvm (26k), xed (17k), fast_float AI Tactic Proofs & New Rattle Glue AI .antt proofs on OSS theorem plans (only 5.8% / 773k repo-wide is net-new) 52.0% (6.90M) · Translated & Ported 44.6% Mathlib4 (5.92M) + 5.2% maps (687k) + 2.2% third_party/ ports (295k · 76 libs) 18.3% (2.43M) · Re-Impl, Coq & x86 1.03M .rt + 814k antt + 386k Coq logic + 200k x86 specs (70.3% w/ translated) 20.4% (2.71M) · AI Proof Scripts (.antt) 2.69M rattle + 23k antt/x86 (CompCert & StarMalloc plans; 0 copied lines vs 68 repos) 9.3% (1.24M) · Tests, Fixtures & Docs 852k antt + 383k rattle + 4k x86 tests/docs antt/ Translated/ported (6.72M), crates (824k), tests, fixtures & docs (852k) 8.39M LOC (63.2%) rattle/ .antt proofs (2.69M), .rt/logic (1.41M), third_party (167k), tests/docs (383k) 4.65M LOC (35.0%) x86-model/ 200k XED/Lean + 18k ports + 16k proofs/docs 234k LOC (1.8%) CC BY 4.0 · Free to reuse with attribution to @garygitton 3. 72 Hours Before Launch: The Last-Minute Triage
Rattle did not start from a blank file in December 2026. Its acknowledgments trace the architecture to academic program logic ⓘ ( Iris , RustBelt , RefinedRust ) and cubical type theory ⓘ ( Agda , cooltt ).
They also cite LLVM 22.1.0 and rustc 1.99.0-nightly (August 2026). Notably, rattle/NOTICE cites "the earlier Rattle" 14 times as an internal toolchain that was never released, alongside an unpublished earlier AnTT kernel ⓘ noted in antt/docs/soundness-record.md .
Up to November 2026 (private development): the unpublished earlier Rattle compiler, float parser, and standard library seeded the self-hosted ⓘ rewrite, while internal red-teaming ⓘ on AnTT ran from late September 2026.
December 13 to 15, 2026 (72-hour attribution triage): bulk Modified by Anthropic headers touched 9,160 files on December 13, 543 files on December 14 (alongside 1,238 symlinks ⓘ pointing into third_party/ out of 1,281 total symlinks, isolating adapted code across 76 libraries while 127 others hold only a LICENSE file crediting design ideas), and 24 files on December 15.
December 14 to 16, 2026 (side-by-side LLM audit): rattle/NOTICE records that models read files beside upstream repositories to classify each file as nearly its code / close / follows.
December 17, 2026 (single squashed commit): the repository was published as one squashed commit ⓘ ( 3237c14 ) with no prior git history, while 43,657 regular files carry standard Anthropic copyright headers (normal under Apache-2.0 for newly written or translated files, though powers.rt also kept one outside third_party/ ).
2010–AUG 2026 OSS & Academic Roots Iris, RustBelt, Agda, cooltt LLVM 22.1 & rustc Aug 2026 UP TO NOV 2026 Earlier Rattle (Private) Unreleased compiler & kernel Red-teamed Sep 28–Dec 15 DEC 13–15, 2026 72-Hour Sweep & Audit 9,160 / 543 / 24 header edits 1,238 third_party symlinks + audit DEC 17, 2026 Squashed Launch Single commit 3237c14 0 prior history; powers.rt missed CC BY 4.0 · Free to reuse with attribution to @garygitton 4. Where the 13 Million Lines Actually Come From
Anthropic deserves credit for releasing Rattle under Apache-2.0 ⓘ , keeping zero GPL/AGPL ⓘ files in the repository, publishing a candid 1,725-line rattle/NOTICE , and openly logging soundness defects in antt/docs/soundness-record.md .
Counting all 57,870 regular files directly (excluding all 1,281 symlinks so nothing is counted twice) yields four clean buckets totaling 13,280,630 lines (100.0%) . First, 52.0% (6.90M) are directly translated or ported from open source: Mathlib4 proofs at 44.6% (5.92M), Lean-to-AnTT name tables, porting tools, and translated antt/port modules at 5.2% (687k), and 76 non-Mathlib third_party/ libraries at 2.2% (295k). Second, 18.3% (2.43M) are re-implemented compilers, proof checkers, Coq logic, and x86 specs: 1.03M lines of Rattle .rt compiler, stdlib, and bootstrap (49k), 814k lines in antt/crates and kernels , 386k lines in rattle/logic/ transmuted from Coq N

[truncated]
