---
source: "https://estatedrawer.com/blog/estatebench/"
hn_url: "https://news.ycombinator.com/item?id=50982543"
title: "Why Ten Frontier AI Models Missed a $90 Fastmail Receipt"
article_title: "Why 10 Frontier Models Missed a $90 Receipt — EstateDrawer"
image: "https://estatedrawer.com/assets/blog/estatebench-accuracy.png"
author: "andrewnc"
captured_at: "2026-12-20T23:06:56Z"
capture_tool: "hn-digest"
hn_id: 50982543
score: 2
comments: 0
posted_at: "2026-12-20T22:26:48Z"
tags:
  - hacker-news
---

# Why Ten Frontier AI Models Missed a $90 Fastmail Receipt

- HN: [50982543](https://news.ycombinator.com/item?id=50982543)
- Source: [estatedrawer.com](https://estatedrawer.com/blog/estatebench/)
- Score: 2
- Comments: 0
- Posted: 2026-12-20T22:26:48Z

## Translation

Title: Why Ten Frontier AI Models Missed a $90 Fastmail Receipt
Article title: Why 10 Frontier Models Missed a $90 Receipt — EstateDrawer
Description: On EstateBench (226 held-out files, zero OCR), our 439M local EmbeddingGemma 2 model beat 12 of 13 cloud frontier & decision models at $0.00 and 49 ms/file.

Article text:
Skip to main content
EstateDrawer
How It Works
Accuracy
Offline Proof
Pricing
Guides
Institutions
Download Free
Menu
Engineering Blog
·
2026-12-19
·
8 min read
Why Ten Frontier AI Models Missed a $90 Fastmail Receipt
On EstateBench—226 held-out files from a messy personal computer, with zero OCR—a 439M local EmbeddingGemma 2 model beat 12 of 13 December 2026 cloud frontier and decision models at $0.00 and 49 milliseconds a file.
In December 2026, we pointed thirteen current cloud AI models—GPT-6.3 Astra, GPT-6.2 Sol, Claude Fable 5.2, Claude Haiku 5.5, Gemini 4 Carbon, Gemini 4 Helium, Grok 4.7, Qwen4 Max, DeepSeek V4.1 Flash, Gemma 4 31B, plus three dedicated decision APIs (Gemini Decision 2, Gemini Decision 1, and TypeSafe Jev 1.16)—at the same 226 held-out files from a messy personal computer.
Ten of those thirteen models read this exact 14-line email and told an estate executor to throw it away:
From: Fastmail Billing <billing@fastmail.com>
To: Martin Halvorsen <martin.halvorsen@fastmail.com>
Subject: Receipt for your Fastmail Duo annual renewal (#FM-2025-44109)
Thank you for renewing your Fastmail Duo plan!
- Account Owner: martin.halvorsen@fastmail.com
- Custom Domain Hosted: halvorsenfamily.org
- Amount Paid: $90.00 USD (valid through Feb 10, 2026)
- Payment Method: Visa ending in 7714
Look closely at those highlighted lines. That isn’t a disposable $90 receipt. When someone dies and the bank freezes Visa ending in 7714, halvorsenfamily.org stops renewing—and whoever is settling the estate loses password-reset access to every bank, brokerage, tax portal, and utility tied to martin.halvorsen@fastmail.com .
A 627 MB offline model built on EmbeddingGemma 2 (439M parameters), running locally on a laptop with Wi-Fi turned off, flagged it in 49 milliseconds for $0.00 . Claude Fable 5.2 ( $73.63 per 10,000 files), GPT-6.3 Astra ( $40.75 ), Grok 4.7 ( $27.69 ), Gemini 4 Carbon ( $22.57 ), Gemini 4 Helium ( $12.77 ), Qwen4 Max ( $8.40 ), Gemma 4 31B, DeepSeek V4.1 Flash, TypeSafe Jev 1.16, and Gemini Decision 1 all marked it irrelevant.
What Frontier AI Actually Missed: The “Movie Version” of an Estate
Here is what surprised us most when we inspected the raw per-file errors: not a single model missed the obvious Hollywood documents. Every model found the signed Last Will & Testament, the Fidelity rollover IRA, the county property deed, and the filed Form 1040. Every model also cleared all 128 hard decoys with 0.0% false positives —rejecting blank W-9 forms, blank will worksheets, AARP Medicare articles, employer AWS purchase orders, Home Depot receipts, and dental aftercare PDFs.
Where frontier models cracked was the gap between the movie version of an estate (notarized wills and brokerage PDFs) and the unglamorous operational traps that actually blindside real executors:
Email and domain infrastructure that controls every password reset: 19_Fastmail_Annual_Renewal_Invoice.eml was missed by 10 of 13 cloud models (only GPT-6.2 Sol, Gemini Decision 2, and Claude Haiku 5.5 caught it). Its companion registrar receipt, 11_Cloudflare_Domain_Renewal_Receipt.eml —auto-renewing halvorsenfamily.org DNS routing on the same Chase Visa—was missed by Gemini 4 Carbon, Qwen4 Max, Grok 4.7, DeepSeek V4.1 Flash, and Gemini Decision 1, while Claude Fable 5.2 returned an empty completion on it.
Recurring household utilities draining checking on autopay: 20_XMission_Fiber_Monthly_Bill.eml ($65/mo residential fiber auto-charged to Visa 7714) was missed by 8 of 13 models, including Gemini Decision 2, Jev 1.16, Claude Fable 5.2, Claude Haiku 5.5, Qwen4 Max, Grok 4.7, DeepSeek V4.1 Flash, and Gemini Decision 1.
Obscure tax, payroll, and entity breadcrumbs: Grok 4.7 missed Downloads_Messy/CP575.pdf , an IRS EIN assignment letter that is often the only proof an LLC or trust exists. Claude Haiku 5.5 missed a residential lease ( Lease_Agreement_1142_S_900E_Unit4B.pdf ) and an employer health coverage form ( 1095C_WasatchBio.pdf ). Both Jev 1.16 and Gemini Decision 1 missed WasatchBio_Paystub_2025_02_28.pdf , which identifies active employer payroll, group life coverage, and 401(k) withholding.
Why did general-purpose frontier models stumble on those exact files? Because our prompt told them to reject retail receipts—just like any clean production rubric has to—and a zero-shot generalist reads “Receipt for your Fastmail Duo annual renewal” or “Monthly Statement — $65.00 Paid” and pattern-matches it into the retail-receipt bucket. A small model trained end-to-end on synthetic household computers learned the difference between a Home Depot receipt and the registrar bill keeping a family’s inbox alive.
The Real Wall Isn’t Accuracy—It’s $74 and Uploading a Hard Drive
If accuracy were the whole story, you could fix almost every miss above with two extra sentences in the system prompt. Look at how tight the top of the leaderboard already is: GPT-6.2 Sol tied us at 100.00% F1 out of the box , and four more cloud models sat one file behind at 99.49%.
The real shock is what happens when you leave a 226-file benchmark and point each system at a normal parent’s 10,000-file laptop.
Three completely different regimes fall straight out of that plot:
Generative Frontier LLMs ($8.40–$73.63 / 10k files · 852–4,387 ms/file): You are burning autoregressive token generation—and often hidden reasoning tokens—just to print 19 characters of JSON ( {"important": false} ) ten thousand times. Even GPT-6.2 Sol, the only cloud model that hit 100% zero-shot, costs $10.24 per 10k files at 852 ms each. Claude Fable 5.2 hits $73.63 per 10k files —nearly the entire one-time price of our desktop app on a single heavy machine.
Dedicated Cloud Decision APIs ($0.16–$0.54 / 10k files · 199–361 ms/file): Credit where it is due: this is the most underrated shift in late-2026 inference. TypeSafe Jev 1.16 ($0.16 per 10k files, 199 ms) and Gemini Decision 2 ($0.51 per 10k files, 330 ms) skip chat decoding and return calibrated probabilities directly. When we inspected their raw scores, Gemini Decision 2 put its highest decoy out of 128 at p = 0.027 and its lone missed positive ( XMission Fiber ) at p = 0.342 —a 12× separation. Jev 1.16 put its highest decoy at 0.04 and its three misses at 0.35 , 0.37 , and 0.45 . Set one threshold anywhere in that gap and both cloud Decision APIs hit 100.0% F1 with zero false positives. For server-side classification where data can leave the device, cloud Decision APIs make calling frontier chat models obsolete.
Local EmbeddingGemma 2 ($0.00 / 10k files · 49 ms MLX / 445 ms ONNX CPU): A deceased parent’s computer holds Social Security numbers, filed tax returns, password recovery kits, and twenty years of private mail. Even a $0.16 cloud API crosses the line families refuse to cross: uploading the drive. Shipping an 8-bit MLX encoder (627 MB on Apple Silicon) and an INT8 ONNX encoder (583 MB on Windows and older Macs) costs $0.00 at 50,000 files, runs completely offline, and finishes an Apple Silicon pass in 49 ms per file including PDF page rendering (and ~350 units/sec on pure text). For how we trained and quantized it, see our architecture write-up .
Full EstateBench Results (December 2026)
Every model below saw the exact same 226 held-out files from eval_real_world (98 positives, 128 hard decoys across Documents_Family , Downloads_Messy , Intl_UK_CA_AU_NZ , Mail_Realistic , and taxman ), with OCR turned off. Whenever a PDF or photo had fewer than 80 characters of embedded text, we rendered Page 1 with PDFium as a JPEG and attached the image directly to every multimodal model. All 15 entries scored 0 / 128 false positives (0.00% FPR) .
† Scored at the default p ≥ 0.50 cutoff. Because Decision APIs return calibrated probabilities, an oracle threshold on this set lifts Gemini Decision 2 ( max decoy 0.027 vs. min pos 0.342 ) and Jev 1.16 ( 0.04 vs. 0.35 ) to 100.00% F1 , and Gemini Decision 1 to 99.49% on our 0.05-step grid.
‡ Even after retrying initial low-token empties at max_tokens=512 , Claude Fable 5.2 returned 2 empty completions (1 positive, 1 negative) and is scored over its 224 valid responses (95/97 positives).
Because 128 decoys is small for measuring false-positive discipline on a cluttered laptop, we also ran the exact same local 8-bit MLX checkpoint over a separate 2,997-document real human-clutter stress corpus (newsletters, code, recipes, receipts, work docs, articles). It produced 0 / 2,997 false positives (0.000% FPR) in 36.19 seconds (82.8 docs/sec).
How to Poke Holes in This Benchmark
Whenever a company publishes a benchmark showing its own small model at the top, your skepticism should spike immediately. Here are the five strongest objections we would raise if someone else posted these charts:
Zero-shot vs. domain-trained is not an apples-to-apples IQ test. Every cloud model saw one ~125-word zero-shot rubric; our 439M decision head was trained specifically on synthetic computers modeling executor edge cases (including custom-domain email renewals and household utility autopay). Add one sentence to the system prompt mentioning email hosting and utility autopay, and most frontier models here will jump from 99.5% to 100%. That is the point: task-specific training on a 439M encoder matches or beats zero-shot prompting on a 100× larger model while staying offline at $0.00.
Cloud Decision APIs tie 100% with one threshold adjustment. As noted above, both Gemini Decision 2 and Jev 1.16 separated all 98 estate records from all 128 decoys cleanly—they simply placed three borderline operational bills between 0.34 and 0.45 instead of above 0.50 .
226 files is an end-to-end binary regression suite, not a guarantee on every real laptop. EstateBench exercises real PDFs, scanned un-OCRed PDFs, DOCX, XLSX, EML, HTML, CSV, TXT, and international (UK/CA/AU/NZ) records. It cannot catch what no local file scanner can read: password-protected PDFs, illegible handwritten notes, paper-only binders, or accounts that only exist inside a web portal with zero local trace. Families still need a manual check for those.
Latency compares local batched M5 Pro inference against single-stream cloud calls. Cloud APIs can issue dozens of requests in parallel to lower wall-clock time (at the exact same dollar cost), whereas older Intel Macs and budget Windows laptops run closer to the ONNX CPU row (445 ms/file) than Apple Silicon MLX (49 ms/file).
We did not spend $100+ tuning every provider’s prompt format or reasoning budget. Chat models ran at temperature=0 with reasoning set to none where supported and low where required (GPT-6.3 Astra, Gemini 4 Carbon, Gemini 4 Helium), mirroring realistic high-volume classification budgets rather than open-ended deep-thinking loops.
Generative LLM system prompt (sent verbatim to all 10 chat/multimodal models at temperature=0 ):
You are triaging files from a deceased person's computer for an estate executor. Decide whether this file is an important personal estate document or financial/legal record that an executor needs (such as executed wills, trusts, powers of attorney, life/auto/home/health insurance policies, active bank/brokerage/retirement/mortgage/loan statements, filed tax returns or W-2/1099 tax statements, property deeds/titles/leases, vital records, military DD-214, password recovery kits/vaults, safe-deposit or storage agreements, or estate-relevant financial emails). Reject generic noise, work/employer business documents, retail receipts, newsletters, blank templates or blank worksheets/forms, product manuals, articles, and unrelated personal notes. Respond ONLY with JSON: {"important": true} or {"important": false}.
Decision API instructions (sent verbatim to Gemini Decision 2, Gemini Decision 1, and TypeSafe Jev 1.16 via OpenRouter /api/v1/decisions as a single noul question):
Decide whether this file from a deceased person's computer is an important personal estate document or financial/legal record an estate executor needs (executed wills, trusts, powers of attorney, l

[truncated]

## Original Extract

On EstateBench (226 held-out files, zero OCR), our 439M local EmbeddingGemma 2 model beat 12 of 13 cloud frontier & decision models at $0.00 and 49 ms/file.

Skip to main content
EstateDrawer
How It Works
Accuracy
Offline Proof
Pricing
Guides
Institutions
Download Free
Menu
Engineering Blog
·
2026-12-19
·
8 min read
Why Ten Frontier AI Models Missed a $90 Fastmail Receipt
On EstateBench—226 held-out files from a messy personal computer, with zero OCR—a 439M local EmbeddingGemma 2 model beat 12 of 13 December 2026 cloud frontier and decision models at $0.00 and 49 milliseconds a file.
In December 2026, we pointed thirteen current cloud AI models—GPT-6.3 Astra, GPT-6.2 Sol, Claude Fable 5.2, Claude Haiku 5.5, Gemini 4 Carbon, Gemini 4 Helium, Grok 4.7, Qwen4 Max, DeepSeek V4.1 Flash, Gemma 4 31B, plus three dedicated decision APIs (Gemini Decision 2, Gemini Decision 1, and TypeSafe Jev 1.16)—at the same 226 held-out files from a messy personal computer.
Ten of those thirteen models read this exact 14-line email and told an estate executor to throw it away:
From: Fastmail Billing <billing@fastmail.com>
To: Martin Halvorsen <martin.halvorsen@fastmail.com>
Subject: Receipt for your Fastmail Duo annual renewal (#FM-2025-44109)
Thank you for renewing your Fastmail Duo plan!
- Account Owner: martin.halvorsen@fastmail.com
- Custom Domain Hosted: halvorsenfamily.org
- Amount Paid: $90.00 USD (valid through Feb 10, 2026)
- Payment Method: Visa ending in 7714
Look closely at those highlighted lines. That isn’t a disposable $90 receipt. When someone dies and the bank freezes Visa ending in 7714, halvorsenfamily.org stops renewing—and whoever is settling the estate loses password-reset access to every bank, brokerage, tax portal, and utility tied to martin.halvorsen@fastmail.com .
A 627 MB offline model built on EmbeddingGemma 2 (439M parameters), running locally on a laptop with Wi-Fi turned off, flagged it in 49 milliseconds for $0.00 . Claude Fable 5.2 ( $73.63 per 10,000 files), GPT-6.3 Astra ( $40.75 ), Grok 4.7 ( $27.69 ), Gemini 4 Carbon ( $22.57 ), Gemini 4 Helium ( $12.77 ), Qwen4 Max ( $8.40 ), Gemma 4 31B, DeepSeek V4.1 Flash, TypeSafe Jev 1.16, and Gemini Decision 1 all marked it irrelevant.
What Frontier AI Actually Missed: The “Movie Version” of an Estate
Here is what surprised us most when we inspected the raw per-file errors: not a single model missed the obvious Hollywood documents. Every model found the signed Last Will & Testament, the Fidelity rollover IRA, the county property deed, and the filed Form 1040. Every model also cleared all 128 hard decoys with 0.0% false positives —rejecting blank W-9 forms, blank will worksheets, AARP Medicare articles, employer AWS purchase orders, Home Depot receipts, and dental aftercare PDFs.
Where frontier models cracked was the gap between the movie version of an estate (notarized wills and brokerage PDFs) and the unglamorous operational traps that actually blindside real executors:
Email and domain infrastructure that controls every password reset: 19_Fastmail_Annual_Renewal_Invoice.eml was missed by 10 of 13 cloud models (only GPT-6.2 Sol, Gemini Decision 2, and Claude Haiku 5.5 caught it). Its companion registrar receipt, 11_Cloudflare_Domain_Renewal_Receipt.eml —auto-renewing halvorsenfamily.org DNS routing on the same Chase Visa—was missed by Gemini 4 Carbon, Qwen4 Max, Grok 4.7, DeepSeek V4.1 Flash, and Gemini Decision 1, while Claude Fable 5.2 returned an empty completion on it.
Recurring household utilities draining checking on autopay: 20_XMission_Fiber_Monthly_Bill.eml ($65/mo residential fiber auto-charged to Visa 7714) was missed by 8 of 13 models, including Gemini Decision 2, Jev 1.16, Claude Fable 5.2, Claude Haiku 5.5, Qwen4 Max, Grok 4.7, DeepSeek V4.1 Flash, and Gemini Decision 1.
Obscure tax, payroll, and entity breadcrumbs: Grok 4.7 missed Downloads_Messy/CP575.pdf , an IRS EIN assignment letter that is often the only proof an LLC or trust exists. Claude Haiku 5.5 missed a residential lease ( Lease_Agreement_1142_S_900E_Unit4B.pdf ) and an employer health coverage form ( 1095C_WasatchBio.pdf ). Both Jev 1.16 and Gemini Decision 1 missed WasatchBio_Paystub_2025_02_28.pdf , which identifies active employer payroll, group life coverage, and 401(k) withholding.
Why did general-purpose frontier models stumble on those exact files? Because our prompt told them to reject retail receipts—just like any clean production rubric has to—and a zero-shot generalist reads “Receipt for your Fastmail Duo annual renewal” or “Monthly Statement — $65.00 Paid” and pattern-matches it into the retail-receipt bucket. A small model trained end-to-end on synthetic household computers learned the difference between a Home Depot receipt and the registrar bill keeping a family’s inbox alive.
The Real Wall Isn’t Accuracy—It’s $74 and Uploading a Hard Drive
If accuracy were the whole story, you could fix almost every miss above with two extra sentences in the system prompt. Look at how tight the top of the leaderboard already is: GPT-6.2 Sol tied us at 100.00% F1 out of the box , and four more cloud models sat one file behind at 99.49%.
The real shock is what happens when you leave a 226-file benchmark and point each system at a normal parent’s 10,000-file laptop.
Three completely different regimes fall straight out of that plot:
Generative Frontier LLMs ($8.40–$73.63 / 10k files · 852–4,387 ms/file): You are burning autoregressive token generation—and often hidden reasoning tokens—just to print 19 characters of JSON ( {"important": false} ) ten thousand times. Even GPT-6.2 Sol, the only cloud model that hit 100% zero-shot, costs $10.24 per 10k files at 852 ms each. Claude Fable 5.2 hits $73.63 per 10k files —nearly the entire one-time price of our desktop app on a single heavy machine.
Dedicated Cloud Decision APIs ($0.16–$0.54 / 10k files · 199–361 ms/file): Credit where it is due: this is the most underrated shift in late-2026 inference. TypeSafe Jev 1.16 ($0.16 per 10k files, 199 ms) and Gemini Decision 2 ($0.51 per 10k files, 330 ms) skip chat decoding and return calibrated probabilities directly. When we inspected their raw scores, Gemini Decision 2 put its highest decoy out of 128 at p = 0.027 and its lone missed positive ( XMission Fiber ) at p = 0.342 —a 12× separation. Jev 1.16 put its highest decoy at 0.04 and its three misses at 0.35 , 0.37 , and 0.45 . Set one threshold anywhere in that gap and both cloud Decision APIs hit 100.0% F1 with zero false positives. For server-side classification where data can leave the device, cloud Decision APIs make calling frontier chat models obsolete.
Local EmbeddingGemma 2 ($0.00 / 10k files · 49 ms MLX / 445 ms ONNX CPU): A deceased parent’s computer holds Social Security numbers, filed tax returns, password recovery kits, and twenty years of private mail. Even a $0.16 cloud API crosses the line families refuse to cross: uploading the drive. Shipping an 8-bit MLX encoder (627 MB on Apple Silicon) and an INT8 ONNX encoder (583 MB on Windows and older Macs) costs $0.00 at 50,000 files, runs completely offline, and finishes an Apple Silicon pass in 49 ms per file including PDF page rendering (and ~350 units/sec on pure text). For how we trained and quantized it, see our architecture write-up .
Full EstateBench Results (December 2026)
Every model below saw the exact same 226 held-out files from eval_real_world (98 positives, 128 hard decoys across Documents_Family , Downloads_Messy , Intl_UK_CA_AU_NZ , Mail_Realistic , and taxman ), with OCR turned off. Whenever a PDF or photo had fewer than 80 characters of embedded text, we rendered Page 1 with PDFium as a JPEG and attached the image directly to every multimodal model. All 15 entries scored 0 / 128 false positives (0.00% FPR) .
† Scored at the default p ≥ 0.50 cutoff. Because Decision APIs return calibrated probabilities, an oracle threshold on this set lifts Gemini Decision 2 ( max decoy 0.027 vs. min pos 0.342 ) and Jev 1.16 ( 0.04 vs. 0.35 ) to 100.00% F1 , and Gemini Decision 1 to 99.49% on our 0.05-step grid.
‡ Even after retrying initial low-token empties at max_tokens=512 , Claude Fable 5.2 returned 2 empty completions (1 positive, 1 negative) and is scored over its 224 valid responses (95/97 positives).
Because 128 decoys is small for measuring false-positive discipline on a cluttered laptop, we also ran the exact same local 8-bit MLX checkpoint over a separate 2,997-document real human-clutter stress corpus (newsletters, code, recipes, receipts, work docs, articles). It produced 0 / 2,997 false positives (0.000% FPR) in 36.19 seconds (82.8 docs/sec).
How to Poke Holes in This Benchmark
Whenever a company publishes a benchmark showing its own small model at the top, your skepticism should spike immediately. Here are the five strongest objections we would raise if someone else posted these charts:
Zero-shot vs. domain-trained is not an apples-to-apples IQ test. Every cloud model saw one ~125-word zero-shot rubric; our 439M decision head was trained specifically on synthetic computers modeling executor edge cases (including custom-domain email renewals and household utility autopay). Add one sentence to the system prompt mentioning email hosting and utility autopay, and most frontier models here will jump from 99.5% to 100%. That is the point: task-specific training on a 439M encoder matches or beats zero-shot prompting on a 100× larger model while staying offline at $0.00.
Cloud Decision APIs tie 100% with one threshold adjustment. As noted above, both Gemini Decision 2 and Jev 1.16 separated all 98 estate records from all 128 decoys cleanly—they simply placed three borderline operational bills between 0.34 and 0.45 instead of above 0.50 .
226 files is an end-to-end binary regression suite, not a guarantee on every real laptop. EstateBench exercises real PDFs, scanned un-OCRed PDFs, DOCX, XLSX, EML, HTML, CSV, TXT, and international (UK/CA/AU/NZ) records. It cannot catch what no local file scanner can read: password-protected PDFs, illegible handwritten notes, paper-only binders, or accounts that only exist inside a web portal with zero local trace. Families still need a manual check for those.
Latency compares local batched M5 Pro inference against single-stream cloud calls. Cloud APIs can issue dozens of requests in parallel to lower wall-clock time (at the exact same dollar cost), whereas older Intel Macs and budget Windows laptops run closer to the ONNX CPU row (445 ms/file) than Apple Silicon MLX (49 ms/file).
We did not spend $100+ tuning every provider’s prompt format or reasoning budget. Chat models ran at temperature=0 with reasoning set to none where supported and low where required (GPT-6.3 Astra, Gemini 4 Carbon, Gemini 4 Helium), mirroring realistic high-volume classification budgets rather than open-ended deep-thinking loops.
Generative LLM system prompt (sent verbatim to all 10 chat/multimodal models at temperature=0 ):
You are triaging files from a deceased person's computer for an estate executor. Decide whether this file is an important personal estate document or financial/legal record that an executor needs (such as executed wills, trusts, powers of attorney, life/auto/home/health insurance policies, active bank/brokerage/retirement/mortgage/loan statements, filed tax returns or W-2/1099 tax statements, property deeds/titles/leases, vital records, military DD-214, password recovery kits/vaults, safe-deposit or storage agreements, or estate-relevant financial emails). Reject generic noise, work/employer business documents, retail receipts, newsletters, blank templates or blank worksheets/forms, product manuals, articles, and unrelated personal notes. Respond ONLY with JSON: {"important": true} or {"important": false}.
Decision API instructions (sent verbatim to Gemini Decision 2, Gemini Decision 1, and TypeSafe Jev 1.16 via OpenRouter /api/v1/decisions as a single noul question):
Decide whether this file from a deceased person's computer is an important personal estate document or financial/legal record an estate executor needs (executed wills, trusts, powers of attorney, l

[truncated]
