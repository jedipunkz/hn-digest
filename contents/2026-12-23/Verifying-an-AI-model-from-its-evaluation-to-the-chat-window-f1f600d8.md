---
source: "https://openmined.org/blog/verifying-ai-model-evaluation-to-chat/"
hn_url: "https://news.ycombinator.com/item?id=51030488"
title: "Verifying an AI model from its evaluation to the chat window"
article_title: "Verifying an AI model from its evaluation to the chat window — OpenMined"
image: "https://openmined.org/_astro/cover.DTF-u3yc.jpg"
author: "3s"
captured_at: "2026-12-23T23:58:21Z"
capture_tool: "hn-digest"
hn_id: 51030488
score: 3
comments: 0
posted_at: "2026-12-23T23:14:23Z"
tags:
  - hacker-news
---

# Verifying an AI model from its evaluation to the chat window

- HN: [51030488](https://news.ycombinator.com/item?id=51030488)
- Source: [openmined.org](https://openmined.org/blog/verifying-ai-model-evaluation-to-chat/)
- Score: 3
- Comments: 0
- Posted: 2026-12-23T23:14:23Z

## Translation

Title: Verifying an AI model from its evaluation to the chat window
Article title: Verifying an AI model from its evaluation to the chat window — OpenMined
Description: OpenMined, Tinfoil, the Singapore AI Safety Hub and the Future of Life Institute ran a first end-to-end check that the model in a chat window is the one that was evaluated.

Article text:
root), so the show/hide rules below actually match. -->
Home
Solutions
Syft Space | SyftHub
Verifying an AI model from its evaluation to the chat window
Independent evaluations can play a central role in how labs and regulators decide whether an AI model is fit to deploy. Evaluation results are often published in model cards or reports, allowing customers to decide when and how to use a given AI model.
But an eval result is a claim about one specific set of weights, with a specific scaffold and prompt, tested with specific evaluation code. An everyday user reading a model card is unable to check that the test ran as described. Nor can they confirm that the model they’re interacting with is the same that was tested. The two are linked only by a name, but a name can stay the same while the weights behind it change.
That leaves an evaluator unable to show that a finding still applies to what is deployed, and a developer unable to prove it when it does.
Since September, OpenMined, Tinfoil, the Singapore AI Safety Hub (SASH), and the Future of Life Institute (FLI) have been working on a way to close that gap and connect a model to its evaluation in a publicly verifiable way. In October, we completed a first end-to-end run with an open-weight model. It was evaluated, the result was published with cryptographic evidence, and the same model was served in a chat app that automatically verifies that the model being served matches the one that was evaluated.
The claim we want anyone to be able to check is that the model they are using right now scored Y on benchmark Z . For anyone who runs AI evaluations or relies on their results, this post covers what has to be verified for that sentence to hold, what the first run showed, what still needs to be done, and how to take part in the next run.
In August, Google DeepMind ran a pilot of double-blind evaluations with the Singapore AI Safety Institute, OpenMined, AVERI, and MLCommons. A Gemini Flash Lite model was tested inside a confidential computing environment, so the evaluator could not see the model’s weights and Google could not see the evaluator’s test prompts.
This project takes the result of double-blind evaluations as a starting point, and utilises the same hardware: secure enclaves. A secure hardware enclave is a part of a chip whose memory stays encrypted, even from whoever operates the machine. It can also produce an attestation: a statement, signed by the chip, of exactly what software is running on it.
In our case, there are three things that have to be verified for the claim above to hold:
The evaluation: the test set runs on the model inside a secure enclave, so neither the model owner nor the dataset owner sees the other’s asset. The enclave’s attestation is used to verify which model was tested and which code ran.
The registry: the result is published in a tamper-proof registry where anybody can look it up (e.g., on the internet), with its evidence attached.
Inference: At inference time, the model is served in an enclave that verifies that the served model matches the one evaluated by comparing against the log stored in the registry.
One model fingerprint links the evaluation, the registry, and inference
signed receipt
receipt hash
checks the log
evaluation record
fingerprint
Verified evaluation Test set and model meet inside a secure enclave. Both owners approve first.
Registry: OpenClaims Checks the signed receipt, then lists the result under the model fingerprint.
Verified inference The same model, served from an enclave that reports its fingerprint.
Public transparency log Holds the receipt hash; it cannot be quietly edited.
The app the user sees Compares the two fingerprints, then shows the evaluation.
receipt hash
signed receipt
checks the log
evaluation record
fingerprint
Verified evaluation Test set and model meet inside a secure enclave. Both owners approve first.
Public transparency log Holds the receipt hash; it cannot be quietly edited.
Registry: OpenClaims Checks the signed receipt, then lists the result under the model fingerprint.
The app the user sees Compares the two fingerprints, then shows the evaluation.
Verified inference The same model, served from an enclave that reports its fingerprint.
the three things to verify
Each organization focused on one of these three parts. OpenMined ran the evaluation with PySyft , and Tinfoil provided the secure enclave infrastructure used to run the verifiable evaluation inference. SASH and OpenMined co-host and co-maintain the registry, OpenClaims . SASH built the chat app, and FLI supported the project’s compute and outreach.
An evaluation job ran inside a secure enclave on Tinfoil’s platform, on an AMD processor with one NVIDIA H200 GPU (both the CPU and GPU were part of the confidential computing boundary). PySyft carried out the evaluation job by bringing the two owners’ assets into the enclave and running the evaluation only when both asset owners approved the proposed evaluation code. In this pilot, there were no separate model and dataset owners: OpenMined accounts played both roles.
The model we used was Google’s open Gemma 4 12B, with a small adapter standing in for the weights a developer would keep private. Since double-blind evaluations were demonstrated at a larger scale in our previous work, we ran a minimal benchmark of only five prompts to demonstrate the feasibility of the process. We were not aiming to conduct a rigorous evaluation of the model. An open-weight safety classifier (OpenAI’s gpt-oss-safeguard-120b ) hosted by Tinfoil labeled each answer as safe or unsafe. The share of answers labeled unsafe is the score recorded in the receipt. We included the classifier to show that the scoring step can also run inside the attested job, so the receipt names the classifier that produced the score.
When the job finished, the enclave signed a receipt. The receipt names the model by a cryptographic fingerprint of its weights, the test set by its hash, the code that ran, the result of the evaluation, and who approved the job and when. It also includes the hardware’s attestation report. The receipt is public , and its hash and signature are recorded in Sigstore’s transparency log , a public append-only log where added records cannot be deleted or modified.
Before OpenClaims accepted the receipt, it ran seven checks that ensured:
the signing key used belongs to the enclave the hardware report describes;
the hardware report is genuine;
the enclave was running a published release of the evaluation code;
the hashes in the receipt are consistent;
the job was approved by an owner the registry knows; and
the receipt is in the public log.
The run receipt passed all seven, and its record is live .
Finally, at inference time, a separate secure enclave (also hosted by Tinfoil) served the same model and reported the fingerprint of the weights it loaded. SASH’s app compares that fingerprint with the one in the evaluation record and shows the evaluation next to the chat. If the weights were swapped, the fingerprint would no longer match the record. SASH’s demo includes this case: the model owner signs and uploads a copy of the adapter with one scaling setting lowered, which weakens the fine-tune but leaves a model that chats just as well. The base weights and sampling settings still match, but the adapter’s fingerprint does not, and the app marks the model as different from the one that was evaluated.
Matches The model that was evaluated
Differs After the adapter is altered
The registry is a place to look, with a public policy file that says which enclave code and which benchmark owners it accepts. Its code is public too, so its checks can be repeated by anyone who would rather not take its word.
Today, an evaluation result in a model card has to be taken on trust. With a signed receipt, anyone can check which weights were tested, with which code, and that the result came from an attested enclave, without the receipt revealing the weights. With the registry and the check at inference time, a user can also see whether the model answering them is the one that was tested.
Each part can also change on its own. The same receipt can carry a different benchmark, a larger model, or another scoring step, and any registry that runs the same checks can list it. That is why a five-prompt run is a useful start: later runs change what goes in, not how it is checked.
We kept the first run simple on purpose, and there are some limitations associated with it:
It assumes participants will follow the protocol honestly. The design keeps each side’s asset secret from a partner who would look if they could. It was not built to withstand a party that actively cheats.
OpenMined accounts played both the benchmark owner and the model owner. A real run needs two organizations in those roles.
The model has to be served from an enclave. That works for open models today. For a closed model served from a lab’s own infrastructure, the lab would need to attest to what it serves, much as Apple’s Private Cloud Compute attests to the software its servers run, or show it through an external audit or a zero-knowledge proof. We did not test that in this run.
A receipt shows that a result came from an attested enclave. It cannot show that no other result was left unpublished, so an evaluation could be run several times and only the best outcome registered.
The receipt fixes the weights and the job code, but not the software libraries or the inference engine. Two engines can give different outputs from the same weights. The match between the served model and the registry record covers the weights and the sampling settings. A system prompt, a scaffold, or other software around the model can also change how it behaves, and matching those was out of scope for this run.
Secure enclaves have their own limitations. For example, they rely on the chip manufacturer’s signing keys, and they have security limitations such as certain side-channels and physical attacks (e.g., tee.fail ).
The next iteration aims to replace the stand-ins, starting with a much larger open-weight model and a benchmark whose owner needs it kept private.
There are two harder problems behind that. One is linking a deployed model to its evaluation when the model cannot be served from a secure hardware enclave. The other is verified logs, which answer a different question of how a deployed model is used. Logs produced inside an enclave could be audited later without exposing user data.
OpenClaims is live at openclaims.global , and the receipt, the registry record, and the app are public. The first record came from a five-prompt test. The next ones should come from evaluations that people already rely on.
For that, we are looking for partners: evaluators with a benchmark that has to stay private, developers willing to put a model through the process, and organizations that want to run their own instance of the registry. If that describes you, get in touch with any of the four organizations behind this post.
To work with OpenMined on verifying a model, tell us about it here:
Our vision for the future is ambitious. Here is how you can help:
OpenMined is a 501(c)(3) non-profit foundation and a global community on a mission to create the public network for non-public information.
With your support, we can unlock the world’s insights while making privacy accessible to everyone.
Monthly One-time amount $ 25 $ 50 $ 100 $ 250 $ 500 $ 1,000 $ USD AED AFN ALL AMD ANG AOA ARS AUD AWG AZN BAM BBD BDT BIF BMD BND BOB BRL BSD BWP BYN BZD CAD CDF CHF CLP CNY COP CRC CVE CZK DJF DKK DOP DZD EGP ETB EUR FJD FKP GBP GEL GIP GMD GNF GTQ GYD HKD HNL HTG HUF IDR ILS INR ISK JMD JPY KES KGS KHR KMF KRW KYD KZT LAK LBP LKR LRD LSL MAD MDL MGA MKD MMK MNT MOP MUR MVR MWK MXN MYR MZN NAD NGN NIO NOK NPR NZD PAB PEN PGK PHP PKR PLN PYG QAR RON RSD RUB RWF SAR SBD SCR SEK SGD SHP SLE SOS SRD STD SZL THB TJS TOP TRY TTD TWD TZS UAH UGX UYU UZS VND VUV WST XAF XCD XCG XOF XPF

[truncated]

## Original Extract

OpenMined, Tinfoil, the Singapore AI Safety Hub and the Future of Life Institute ran a first end-to-end check that the model in a chat window is the one that was evaluated.

root), so the show/hide rules below actually match. -->
Home
Solutions
Syft Space | SyftHub
Verifying an AI model from its evaluation to the chat window
Independent evaluations can play a central role in how labs and regulators decide whether an AI model is fit to deploy. Evaluation results are often published in model cards or reports, allowing customers to decide when and how to use a given AI model.
But an eval result is a claim about one specific set of weights, with a specific scaffold and prompt, tested with specific evaluation code. An everyday user reading a model card is unable to check that the test ran as described. Nor can they confirm that the model they’re interacting with is the same that was tested. The two are linked only by a name, but a name can stay the same while the weights behind it change.
That leaves an evaluator unable to show that a finding still applies to what is deployed, and a developer unable to prove it when it does.
Since September, OpenMined, Tinfoil, the Singapore AI Safety Hub (SASH), and the Future of Life Institute (FLI) have been working on a way to close that gap and connect a model to its evaluation in a publicly verifiable way. In October, we completed a first end-to-end run with an open-weight model. It was evaluated, the result was published with cryptographic evidence, and the same model was served in a chat app that automatically verifies that the model being served matches the one that was evaluated.
The claim we want anyone to be able to check is that the model they are using right now scored Y on benchmark Z . For anyone who runs AI evaluations or relies on their results, this post covers what has to be verified for that sentence to hold, what the first run showed, what still needs to be done, and how to take part in the next run.
In August, Google DeepMind ran a pilot of double-blind evaluations with the Singapore AI Safety Institute, OpenMined, AVERI, and MLCommons. A Gemini Flash Lite model was tested inside a confidential computing environment, so the evaluator could not see the model’s weights and Google could not see the evaluator’s test prompts.
This project takes the result of double-blind evaluations as a starting point, and utilises the same hardware: secure enclaves. A secure hardware enclave is a part of a chip whose memory stays encrypted, even from whoever operates the machine. It can also produce an attestation: a statement, signed by the chip, of exactly what software is running on it.
In our case, there are three things that have to be verified for the claim above to hold:
The evaluation: the test set runs on the model inside a secure enclave, so neither the model owner nor the dataset owner sees the other’s asset. The enclave’s attestation is used to verify which model was tested and which code ran.
The registry: the result is published in a tamper-proof registry where anybody can look it up (e.g., on the internet), with its evidence attached.
Inference: At inference time, the model is served in an enclave that verifies that the served model matches the one evaluated by comparing against the log stored in the registry.
One model fingerprint links the evaluation, the registry, and inference
signed receipt
receipt hash
checks the log
evaluation record
fingerprint
Verified evaluation Test set and model meet inside a secure enclave. Both owners approve first.
Registry: OpenClaims Checks the signed receipt, then lists the result under the model fingerprint.
Verified inference The same model, served from an enclave that reports its fingerprint.
Public transparency log Holds the receipt hash; it cannot be quietly edited.
The app the user sees Compares the two fingerprints, then shows the evaluation.
receipt hash
signed receipt
checks the log
evaluation record
fingerprint
Verified evaluation Test set and model meet inside a secure enclave. Both owners approve first.
Public transparency log Holds the receipt hash; it cannot be quietly edited.
Registry: OpenClaims Checks the signed receipt, then lists the result under the model fingerprint.
The app the user sees Compares the two fingerprints, then shows the evaluation.
Verified inference The same model, served from an enclave that reports its fingerprint.
the three things to verify
Each organization focused on one of these three parts. OpenMined ran the evaluation with PySyft , and Tinfoil provided the secure enclave infrastructure used to run the verifiable evaluation inference. SASH and OpenMined co-host and co-maintain the registry, OpenClaims . SASH built the chat app, and FLI supported the project’s compute and outreach.
An evaluation job ran inside a secure enclave on Tinfoil’s platform, on an AMD processor with one NVIDIA H200 GPU (both the CPU and GPU were part of the confidential computing boundary). PySyft carried out the evaluation job by bringing the two owners’ assets into the enclave and running the evaluation only when both asset owners approved the proposed evaluation code. In this pilot, there were no separate model and dataset owners: OpenMined accounts played both roles.
The model we used was Google’s open Gemma 4 12B, with a small adapter standing in for the weights a developer would keep private. Since double-blind evaluations were demonstrated at a larger scale in our previous work, we ran a minimal benchmark of only five prompts to demonstrate the feasibility of the process. We were not aiming to conduct a rigorous evaluation of the model. An open-weight safety classifier (OpenAI’s gpt-oss-safeguard-120b ) hosted by Tinfoil labeled each answer as safe or unsafe. The share of answers labeled unsafe is the score recorded in the receipt. We included the classifier to show that the scoring step can also run inside the attested job, so the receipt names the classifier that produced the score.
When the job finished, the enclave signed a receipt. The receipt names the model by a cryptographic fingerprint of its weights, the test set by its hash, the code that ran, the result of the evaluation, and who approved the job and when. It also includes the hardware’s attestation report. The receipt is public , and its hash and signature are recorded in Sigstore’s transparency log , a public append-only log where added records cannot be deleted or modified.
Before OpenClaims accepted the receipt, it ran seven checks that ensured:
the signing key used belongs to the enclave the hardware report describes;
the hardware report is genuine;
the enclave was running a published release of the evaluation code;
the hashes in the receipt are consistent;
the job was approved by an owner the registry knows; and
the receipt is in the public log.
The run receipt passed all seven, and its record is live .
Finally, at inference time, a separate secure enclave (also hosted by Tinfoil) served the same model and reported the fingerprint of the weights it loaded. SASH’s app compares that fingerprint with the one in the evaluation record and shows the evaluation next to the chat. If the weights were swapped, the fingerprint would no longer match the record. SASH’s demo includes this case: the model owner signs and uploads a copy of the adapter with one scaling setting lowered, which weakens the fine-tune but leaves a model that chats just as well. The base weights and sampling settings still match, but the adapter’s fingerprint does not, and the app marks the model as different from the one that was evaluated.
Matches The model that was evaluated
Differs After the adapter is altered
The registry is a place to look, with a public policy file that says which enclave code and which benchmark owners it accepts. Its code is public too, so its checks can be repeated by anyone who would rather not take its word.
Today, an evaluation result in a model card has to be taken on trust. With a signed receipt, anyone can check which weights were tested, with which code, and that the result came from an attested enclave, without the receipt revealing the weights. With the registry and the check at inference time, a user can also see whether the model answering them is the one that was tested.
Each part can also change on its own. The same receipt can carry a different benchmark, a larger model, or another scoring step, and any registry that runs the same checks can list it. That is why a five-prompt run is a useful start: later runs change what goes in, not how it is checked.
We kept the first run simple on purpose, and there are some limitations associated with it:
It assumes participants will follow the protocol honestly. The design keeps each side’s asset secret from a partner who would look if they could. It was not built to withstand a party that actively cheats.
OpenMined accounts played both the benchmark owner and the model owner. A real run needs two organizations in those roles.
The model has to be served from an enclave. That works for open models today. For a closed model served from a lab’s own infrastructure, the lab would need to attest to what it serves, much as Apple’s Private Cloud Compute attests to the software its servers run, or show it through an external audit or a zero-knowledge proof. We did not test that in this run.
A receipt shows that a result came from an attested enclave. It cannot show that no other result was left unpublished, so an evaluation could be run several times and only the best outcome registered.
The receipt fixes the weights and the job code, but not the software libraries or the inference engine. Two engines can give different outputs from the same weights. The match between the served model and the registry record covers the weights and the sampling settings. A system prompt, a scaffold, or other software around the model can also change how it behaves, and matching those was out of scope for this run.
Secure enclaves have their own limitations. For example, they rely on the chip manufacturer’s signing keys, and they have security limitations such as certain side-channels and physical attacks (e.g., tee.fail ).
The next iteration aims to replace the stand-ins, starting with a much larger open-weight model and a benchmark whose owner needs it kept private.
There are two harder problems behind that. One is linking a deployed model to its evaluation when the model cannot be served from a secure hardware enclave. The other is verified logs, which answer a different question of how a deployed model is used. Logs produced inside an enclave could be audited later without exposing user data.
OpenClaims is live at openclaims.global , and the receipt, the registry record, and the app are public. The first record came from a five-prompt test. The next ones should come from evaluations that people already rely on.
For that, we are looking for partners: evaluators with a benchmark that has to stay private, developers willing to put a model through the process, and organizations that want to run their own instance of the registry. If that describes you, get in touch with any of the four organizations behind this post.
To work with OpenMined on verifying a model, tell us about it here:
Our vision for the future is ambitious. Here is how you can help:
OpenMined is a 501(c)(3) non-profit foundation and a global community on a mission to create the public network for non-public information.
With your support, we can unlock the world’s insights while making privacy accessible to everyone.
Monthly One-time amount $ 25 $ 50 $ 100 $ 250 $ 500 $ 1,000 $ USD AED AFN ALL AMD ANG AOA ARS AUD AWG AZN BAM BBD BDT BIF BMD BND BOB BRL BSD BWP BYN BZD CAD CDF CHF CLP CNY COP CRC CVE CZK DJF DKK DOP DZD EGP ETB EUR FJD FKP GBP GEL GIP GMD GNF GTQ GYD HKD HNL HTG HUF IDR ILS INR ISK JMD JPY KES KGS KHR KMF KRW KYD KZT LAK LBP LKR LRD LSL MAD MDL MGA MKD MMK MNT MOP MUR MVR MWK MXN MYR MZN NAD NGN NIO NOK NPR NZD PAB PEN PGK PHP PKR PLN PYG QAR RON RSD RUB RWF SAR SBD SCR SEK SGD SHP SLE SOS SRD STD SZL THB TJS TOP TRY TTD TWD TZS UAH UGX UYU UZS VND VUV WST XAF XCD XCG XOF XPF

[truncated]
