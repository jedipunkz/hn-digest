---
source: "https://venturebeat.com/technology/reflection-ai-opens-access-to-beam-2-0-base-allowing-approved-enterprises-to-build-and-own-custom-post-trained-models"
hn_url: "https://news.ycombinator.com/item?id=51010987"
title: "Reflection AI opens access to Beam 2.0 Base for custom post-trained models"
article_title: "Reflection AI opens access to Beam 2.0 Base, allowing approved enterprises to build and own custom post-trained models | VentureBeat"
image: "https://images.ctfassets.net/jdtwqhzvc2n1/3juoMN7JpnnEdbRpGOkLnS/9f0449d88b72f80aa1ebadcd1e77f9d8/Code-Lit_Manhattan_in_a_Rain_Puddle.png?w=800&q=75"
author: "ModelForge"
captured_at: "2026-12-22T18:50:18Z"
capture_tool: "hn-digest"
hn_id: 51010987
score: 1
comments: 0
posted_at: "2026-12-22T18:29:10Z"
tags:
  - hacker-news
---

# Reflection AI opens access to Beam 2.0 Base for custom post-trained models

- HN: [51010987](https://news.ycombinator.com/item?id=51010987)
- Source: [venturebeat.com](https://venturebeat.com/technology/reflection-ai-opens-access-to-beam-2-0-base-allowing-approved-enterprises-to-build-and-own-custom-post-trained-models)
- Score: 1
- Comments: 0
- Posted: 2026-12-22T18:29:10Z

## Translation

Title: Reflection AI opens access to Beam 2.0 Base for custom post-trained models
Article title: Reflection AI opens access to Beam 2.0 Base, allowing approved enterprises to build and own custom post-trained models | VentureBeat
Description: For CTOs, CISOs, and heads of AI engineering, Reflection’s announcement is not a one-size-fits-all upgrade—it is a menu of three distinct adoption tiers, each carrying different infrastructure and talent requirements.

Article text:
Reflection AI opens access to Beam 2.0 Base, allowing approved enterprises to build and own custom post-trained models | VentureBeat The Independent
Voice on AI Orchestration
Reflection AI opens access to Beam 2.0 Base, allowing approved enterprises to build and own custom post-trained models
Reflection does not claim ownership over a customer’s specialized derivative model.
Credit: VentureBeat made with OpenAI ChatGPT-Images-2.6
Reflection AI, the New York City-headquartered startup that's so-far made a name for itself training and releasing open source AI language models optimized for token efficiency (reduced verbosity, and therefore, reduced cost to complete tasks), today is back with a new release designed for enterprises and developers seeking to further customize their own models and own them outright.
Today, the firm released Beam 2.0 Base , an 839-billion-parameter, sparse, mixture-of-experts (MoE), pre-trained foundation model that activates 39 billion parameters per token. It delivers twice the pretraining compute efficiency of Beam 1.0 Base and speeds up reinforcement learning (RL) and inference rollouts by 30% to 50% through multi-token prediction.
However, the model weights (internal settings necessary for it to operate) are available not under Apache 2.0 as with Beam 1.0, but under a proprietary license only through Reflection's Trusted Access Program (TAP), due to what Reflection says are risks inherent in releasing an unaligned, pre-trained model — which isn't great at following instructions yet — openly. The company still plans to release the finished, post-trained Beam 2.0 model under a permissive license such as Apache 2.0 early next year.
As Reflection's Pretraining Research Lead Alex Polozov told VentureBeat in an exclusive video call interview ahead of the release: "The [Beam 2.0] base model, among the base models that we have evaluated, is the best that we have seen on the entire market."
Yet, enterprises looking to leverage it will have to take it and further post-train/fine-tune it on their own data or third-party data to get it to perform well at the tasks they require. As Polozov explained, "By the nature of the base model, every one of those must be post-trained in order to be able to drop into workflows."
Still, Reflection's intent by releasing the base is to give sophisticated enterprise AI teams a clean foundation for dedicated midtraining on proprietary, domain-specific data—such as financial or pharmaceutical records—a deep customization step that is difficult to pull off once a model has already been post-trained. And once they do, the company says they will own the resulting model weights outright — an excellent path for those seeking to build up more in-house, custom AI capabilities that could differentiate them from rivals.
Alongside the base model program, the lab is launching Laser Investigate , an on-premises, multi-agent cybersecurity incident investigation harness powered by its earlier Beam 1.0 model.
The dual release arrives on the heels of major commercial momentum. Earlier Monday, Reflection disclosed that it has closed hundreds of millions of dollars in bookings, adding Accenture Federal Services and Britain’s National Health Service (NHS) to a customer roster that spans Fortune 500 enterprises, startups, and U.S. government agencies. The lab expects to double its total contracts by the end of Q1 2027.
By offering raw, unaligned base weights to vetted enterprises while simultaneously shipping a production defensive cyber harness, Reflection is signaling a maturation of the U.S. open-weight ecosystem.
Inside Beam 2.0 Base: Architecture, Scale, and Efficiency Gains
To understand why sophisticated enterprise AI teams covet a base model—and why Reflection is treating its distribution with unusual caution—it helps to look under the hood.
Beam 2.0 represents a substantial architectural leap over Beam 1.0, which Reflection released in October 2026 under an Apache 2.0 license with 501 billion total parameters and 23 billion active parameters. According to Reflection’s pretraining technical disclosures earlier this month, Beam 2.0 Base scales up to 839 billion total parameters and 39 billion active parameters per token , trained on 30.7 trillion tokens at a 32K context length across Reflection’s Nvidia GB300 cluster.
The architecture incorporates several structural upgrades designed to squeeze more intelligence out of every training flop:
Sparse MoE with interleaved attention: The model spans 60 layers that interleave local and global attention, routing each token through 8 of 256 experts per MoE layer.
Four-stream residual design: Replacing Beam 1.0’s single residual stream with four residual streams using pinned per-token L2 norms yields a 20% to 25% compute-efficiency gain across Reflection’s scaling ladder while adding less than 0.1% in extra parameters.
GLAD-MTP head: A multi-token prediction head trained alongside the base weights accelerates speculative decoding and speeds up RL rollout generation by 30% to 50%.
Optimizer and cluster stability: Swapping the AdamC optimizer for MuonH allowed Reflection to raise its global batch size from 50 million to 134 million tokens, eliminating loss spikes in scaling tests and pushing GB300 cluster goodput from 76.9% on Beam 1.0 to 92.4% on Beam 2.0.
In Reflection’s tokenizer-agnostic pretraining evaluations—measured in bits per byte across held-out private code repositories, post-November 2026 arXiv papers, and recent web essays—Beam 2.0 Base achieved a validation loss of 0.3823 bits per byte , down from 0.3990 for Beam 1.0 Base, translating to a 2.03x compute-efficiency improvement . Reflection also rebalanced its training corpus with project-level code dependency graphs, pull requests, and developer edits, reporting up to 140% multilingual compute-efficiency gains over Beam 1.0 Base on curated per-language validation sets.
Pretraining is complete, the model has passed through midtraining, and Reflection’s researchers are now executing full post-training and reinforcement learning. Even before the main RL run finishes, the team is seeing strong signals in coding, enterprise knowledge work, agentic tool use, multilingual tasks, and cybersecurity.
"We are also seeing, even though the model hasn't finished training or gone through the big RL run yet, we are already seeing signs that it has strong performance in cybersecurity tasks as well," Vijay Patnaik, Reflection’s Chief Product Officer, told VentureBeat in the same pre-release interview.
Why Enterprises Want Base Weights—and Why They Cannot Use Them Out of the Box
For technical leaders accustomed to dropping an open-weight checkpoint into vLLM or SGLang and immediately wiring up an agent, a base model requires a different mental model. A pretrained base model is not an instruction-following assistant; it is a raw statistical engine that predicts text continuations.
"Pre-training is the one that prepares the model for having the knowledge through the work, and post-training shapes it into following instructions, conversing, performing agentic tasks, and using the tools around it to interact with the world and align it for doing this responsibly," Polozov, explained in the interview.
That intermediate stage—between pretraining and final RL alignment—is precisely where high-value verticalization happens. In industries like quantitative finance, pharmaceuticals, or defense contracting, organizations possess massive troves of proprietary, confidential data that no public web crawl will ever contain.
Injecting deep domain knowledge typically happens during midtraining directly on top of base weights, a process that degrades performance or proves prohibitively difficult when attempted on a model that has already been heavily post-trained.
By licensing Beam 2.0 Base, enterprises with in-house ML research teams skip the tens of millions of dollars and multi-month cluster orchestration required to pretrain an 839B frontier model from scratch, while retaining total control over midtraining, post-training, and evaluation metrics.
Licensing, IP Ownership, and the Trusted Access Guardrail
The decision to gate Beam 2.0 Base behind the Trusted Access Program immediately raises a question that has dogged open-weight labs throughout 2026: Is Reflection retreating from open source?
Executives draw a sharp line between the raw base checkpoint and the finished product. Because a base model has undergone zero safety alignment, releasing an 839B frontier checkpoint publicly carries distinct dual-use risks compared to releasing a post-trained, aligned model. As Reflection team member Abby Reider reiterated after the briefing, "To release such a large base model openly, before any post-training or alignment, has different implications."
"certain capabilities just require extra care, and so we want to be thoughtful about how we make these frontier capabilities and cyber tools accessible in a responsible way," Patnaik said.
Under Reflection’s two-track licensing strategy:
Beam 2.0 Base (Gated / Custom License): Available only to vetted organizations accepted into TAP that demonstrate in-house AI research talent capable of post-training and safely aligning the model. The weights will ship under a proprietary custom license early next year—timed to the launch of the full end-to-end model—following safety reviews under Reflection’s Open Safety Framework.
Beam 2.0 End-to-End (Permissive Open-Weight): Reflection intends to release the fully trained, aligned Beam 2.0 model publicly (including on Hugging Face) under a permissive license such as Apache 2.0 , matching Beam 1.0.
"So for the full end-to-end model that we will release, just Beam 2, we're still planning for that to have a permissive license, which is Apache 2.0. But we will confirm that closer to the launch date. For this base model, which is being released through the Trusted Access Program, that's the one that has a custom license on it, specifically going through this Trusted Access Program," Patnaik clarified.
Polozov emphasized that the vetting process is designed to ensure downstream alignment matches Reflection’s internal standards: "If you are building on top of a base model and specializing it, we want to make sure that the use cases that you are addressing also responsibly align the model, as we have been doing this in our own post-training, but there is substantial opportunity to do so if they have talent and knowledge."
Crucially for enterprise legal and procurement teams wary of investing compute into a custom-licensed foundation, Patnaik confirmed that Reflection does not claim ownership over a customer’s specialized derivative model.
"The post-trained weights would be owned by the customer. The data is theirs, the weights of the model are theirs. So we retain our IP, which is the base model, and the weights of that continue to be our IP," he said.
Laser Investigate: Parallel AI Agents for On-Premises Cyber Forensics
While Beam 2.0 Base targets enterprise AI labs planning for 2027, Reflection’s second announcement ships into private TAP access immediately. Laser Investigate is the lab’s second defensive cybersecurity tool in TAP, joining Laser Expose —an autonomous penetration-testing harness launched in November 2026 to help defenders test systems before a breach. Laser Investigate addresses the aftermath: post-incident digital forensics and incident response (DFIR).
Powered by Beam 1.0 , Laser Investigate replaces the brittle single-agent pattern with a coordinated team of parallel AI investigators. When a security team feeds internal logs, registry entries, or packet captures into the harness, multiple agents analyze the evidence simultaneously. Once an investigator answers a forensic question, a second investigator independently verifies the finding against raw records without seeing the first agent’s work—a technique Reflection calls blinded cross-checking .
Every output links directly to

[truncated]

## Original Extract

For CTOs, CISOs, and heads of AI engineering, Reflection’s announcement is not a one-size-fits-all upgrade—it is a menu of three distinct adoption tiers, each carrying different infrastructure and talent requirements.

Reflection AI opens access to Beam 2.0 Base, allowing approved enterprises to build and own custom post-trained models | VentureBeat The Independent
Voice on AI Orchestration
Reflection AI opens access to Beam 2.0 Base, allowing approved enterprises to build and own custom post-trained models
Reflection does not claim ownership over a customer’s specialized derivative model.
Credit: VentureBeat made with OpenAI ChatGPT-Images-2.6
Reflection AI, the New York City-headquartered startup that's so-far made a name for itself training and releasing open source AI language models optimized for token efficiency (reduced verbosity, and therefore, reduced cost to complete tasks), today is back with a new release designed for enterprises and developers seeking to further customize their own models and own them outright.
Today, the firm released Beam 2.0 Base , an 839-billion-parameter, sparse, mixture-of-experts (MoE), pre-trained foundation model that activates 39 billion parameters per token. It delivers twice the pretraining compute efficiency of Beam 1.0 Base and speeds up reinforcement learning (RL) and inference rollouts by 30% to 50% through multi-token prediction.
However, the model weights (internal settings necessary for it to operate) are available not under Apache 2.0 as with Beam 1.0, but under a proprietary license only through Reflection's Trusted Access Program (TAP), due to what Reflection says are risks inherent in releasing an unaligned, pre-trained model — which isn't great at following instructions yet — openly. The company still plans to release the finished, post-trained Beam 2.0 model under a permissive license such as Apache 2.0 early next year.
As Reflection's Pretraining Research Lead Alex Polozov told VentureBeat in an exclusive video call interview ahead of the release: "The [Beam 2.0] base model, among the base models that we have evaluated, is the best that we have seen on the entire market."
Yet, enterprises looking to leverage it will have to take it and further post-train/fine-tune it on their own data or third-party data to get it to perform well at the tasks they require. As Polozov explained, "By the nature of the base model, every one of those must be post-trained in order to be able to drop into workflows."
Still, Reflection's intent by releasing the base is to give sophisticated enterprise AI teams a clean foundation for dedicated midtraining on proprietary, domain-specific data—such as financial or pharmaceutical records—a deep customization step that is difficult to pull off once a model has already been post-trained. And once they do, the company says they will own the resulting model weights outright — an excellent path for those seeking to build up more in-house, custom AI capabilities that could differentiate them from rivals.
Alongside the base model program, the lab is launching Laser Investigate , an on-premises, multi-agent cybersecurity incident investigation harness powered by its earlier Beam 1.0 model.
The dual release arrives on the heels of major commercial momentum. Earlier Monday, Reflection disclosed that it has closed hundreds of millions of dollars in bookings, adding Accenture Federal Services and Britain’s National Health Service (NHS) to a customer roster that spans Fortune 500 enterprises, startups, and U.S. government agencies. The lab expects to double its total contracts by the end of Q1 2027.
By offering raw, unaligned base weights to vetted enterprises while simultaneously shipping a production defensive cyber harness, Reflection is signaling a maturation of the U.S. open-weight ecosystem.
Inside Beam 2.0 Base: Architecture, Scale, and Efficiency Gains
To understand why sophisticated enterprise AI teams covet a base model—and why Reflection is treating its distribution with unusual caution—it helps to look under the hood.
Beam 2.0 represents a substantial architectural leap over Beam 1.0, which Reflection released in October 2026 under an Apache 2.0 license with 501 billion total parameters and 23 billion active parameters. According to Reflection’s pretraining technical disclosures earlier this month, Beam 2.0 Base scales up to 839 billion total parameters and 39 billion active parameters per token , trained on 30.7 trillion tokens at a 32K context length across Reflection’s Nvidia GB300 cluster.
The architecture incorporates several structural upgrades designed to squeeze more intelligence out of every training flop:
Sparse MoE with interleaved attention: The model spans 60 layers that interleave local and global attention, routing each token through 8 of 256 experts per MoE layer.
Four-stream residual design: Replacing Beam 1.0’s single residual stream with four residual streams using pinned per-token L2 norms yields a 20% to 25% compute-efficiency gain across Reflection’s scaling ladder while adding less than 0.1% in extra parameters.
GLAD-MTP head: A multi-token prediction head trained alongside the base weights accelerates speculative decoding and speeds up RL rollout generation by 30% to 50%.
Optimizer and cluster stability: Swapping the AdamC optimizer for MuonH allowed Reflection to raise its global batch size from 50 million to 134 million tokens, eliminating loss spikes in scaling tests and pushing GB300 cluster goodput from 76.9% on Beam 1.0 to 92.4% on Beam 2.0.
In Reflection’s tokenizer-agnostic pretraining evaluations—measured in bits per byte across held-out private code repositories, post-November 2026 arXiv papers, and recent web essays—Beam 2.0 Base achieved a validation loss of 0.3823 bits per byte , down from 0.3990 for Beam 1.0 Base, translating to a 2.03x compute-efficiency improvement . Reflection also rebalanced its training corpus with project-level code dependency graphs, pull requests, and developer edits, reporting up to 140% multilingual compute-efficiency gains over Beam 1.0 Base on curated per-language validation sets.
Pretraining is complete, the model has passed through midtraining, and Reflection’s researchers are now executing full post-training and reinforcement learning. Even before the main RL run finishes, the team is seeing strong signals in coding, enterprise knowledge work, agentic tool use, multilingual tasks, and cybersecurity.
"We are also seeing, even though the model hasn't finished training or gone through the big RL run yet, we are already seeing signs that it has strong performance in cybersecurity tasks as well," Vijay Patnaik, Reflection’s Chief Product Officer, told VentureBeat in the same pre-release interview.
Why Enterprises Want Base Weights—and Why They Cannot Use Them Out of the Box
For technical leaders accustomed to dropping an open-weight checkpoint into vLLM or SGLang and immediately wiring up an agent, a base model requires a different mental model. A pretrained base model is not an instruction-following assistant; it is a raw statistical engine that predicts text continuations.
"Pre-training is the one that prepares the model for having the knowledge through the work, and post-training shapes it into following instructions, conversing, performing agentic tasks, and using the tools around it to interact with the world and align it for doing this responsibly," Polozov, explained in the interview.
That intermediate stage—between pretraining and final RL alignment—is precisely where high-value verticalization happens. In industries like quantitative finance, pharmaceuticals, or defense contracting, organizations possess massive troves of proprietary, confidential data that no public web crawl will ever contain.
Injecting deep domain knowledge typically happens during midtraining directly on top of base weights, a process that degrades performance or proves prohibitively difficult when attempted on a model that has already been heavily post-trained.
By licensing Beam 2.0 Base, enterprises with in-house ML research teams skip the tens of millions of dollars and multi-month cluster orchestration required to pretrain an 839B frontier model from scratch, while retaining total control over midtraining, post-training, and evaluation metrics.
Licensing, IP Ownership, and the Trusted Access Guardrail
The decision to gate Beam 2.0 Base behind the Trusted Access Program immediately raises a question that has dogged open-weight labs throughout 2026: Is Reflection retreating from open source?
Executives draw a sharp line between the raw base checkpoint and the finished product. Because a base model has undergone zero safety alignment, releasing an 839B frontier checkpoint publicly carries distinct dual-use risks compared to releasing a post-trained, aligned model. As Reflection team member Abby Reider reiterated after the briefing, "To release such a large base model openly, before any post-training or alignment, has different implications."
"certain capabilities just require extra care, and so we want to be thoughtful about how we make these frontier capabilities and cyber tools accessible in a responsible way," Patnaik said.
Under Reflection’s two-track licensing strategy:
Beam 2.0 Base (Gated / Custom License): Available only to vetted organizations accepted into TAP that demonstrate in-house AI research talent capable of post-training and safely aligning the model. The weights will ship under a proprietary custom license early next year—timed to the launch of the full end-to-end model—following safety reviews under Reflection’s Open Safety Framework.
Beam 2.0 End-to-End (Permissive Open-Weight): Reflection intends to release the fully trained, aligned Beam 2.0 model publicly (including on Hugging Face) under a permissive license such as Apache 2.0 , matching Beam 1.0.
"So for the full end-to-end model that we will release, just Beam 2, we're still planning for that to have a permissive license, which is Apache 2.0. But we will confirm that closer to the launch date. For this base model, which is being released through the Trusted Access Program, that's the one that has a custom license on it, specifically going through this Trusted Access Program," Patnaik clarified.
Polozov emphasized that the vetting process is designed to ensure downstream alignment matches Reflection’s internal standards: "If you are building on top of a base model and specializing it, we want to make sure that the use cases that you are addressing also responsibly align the model, as we have been doing this in our own post-training, but there is substantial opportunity to do so if they have talent and knowledge."
Crucially for enterprise legal and procurement teams wary of investing compute into a custom-licensed foundation, Patnaik confirmed that Reflection does not claim ownership over a customer’s specialized derivative model.
"The post-trained weights would be owned by the customer. The data is theirs, the weights of the model are theirs. So we retain our IP, which is the base model, and the weights of that continue to be our IP," he said.
Laser Investigate: Parallel AI Agents for On-Premises Cyber Forensics
While Beam 2.0 Base targets enterprise AI labs planning for 2027, Reflection’s second announcement ships into private TAP access immediately. Laser Investigate is the lab’s second defensive cybersecurity tool in TAP, joining Laser Expose —an autonomous penetration-testing harness launched in November 2026 to help defenders test systems before a breach. Laser Investigate addresses the aftermath: post-incident digital forensics and incident response (DFIR).
Powered by Beam 1.0 , Laser Investigate replaces the brittle single-agent pattern with a coordinated team of parallel AI investigators. When a security team feeds internal logs, registry entries, or packet captures into the harness, multiple agents analyze the evidence simultaneously. Once an investigator answers a forensic question, a second investigator independently verifies the finding against raw records without seeing the first agent’s work—a technique Reflection calls blinded cross-checking .
Every output links directly to

[truncated]
