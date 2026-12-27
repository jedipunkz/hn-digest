---
source: "https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/"
hn_url: "https://news.ycombinator.com/item?id=51074534"
title: "Dedicated Cryptanalysis Safeguards for Gemini"
article_title: "Dedicated cryptanalysis safeguards for Gemini — Google DeepMind"
image: ""
author: "rbinv"
captured_at: "2026-12-27T15:54:08Z"
capture_tool: "hn-digest"
hn_id: 51074534
score: 59
comments: 42
posted_at: "2026-12-27T15:01:07Z"
tags:
  - hacker-news
---

# Dedicated Cryptanalysis Safeguards for Gemini

- HN: [51074534](https://news.ycombinator.com/item?id=51074534)
- Source: [deepmind.google](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)
- Score: 59
- Comments: 42
- Posted: 2026-12-27T15:01:07Z

## Translation

Title: Dedicated Cryptanalysis Safeguards for Gemini
Article title: Dedicated cryptanalysis safeguards for Gemini — Google DeepMind

Article text:
Skip to main content Explore our next generation AI systems
Our latest AI breakthroughs and updates from the lab
Unlocking a new era of discovery with AI
Our mission is to build AI responsibly to benefit humanity
Explore our next generation AI systems
Our latest AI breakthroughs and updates from the lab
Unlocking a new era of discovery with AI
Our mission is to build AI responsibly to benefit humanity
Google AI Learn about all our AI Google DeepMind Explore the frontier of AI Google Labs Try our AI experiments Google Research Explore our research Products and apps Gemini app Chat with Gemini Google AI Studio Build with our next-gen models Google Antigravity Our agentic development platform Gemini for business Use Gemini grounded in your business data Models Research Science About Build with Gemini Try Gemini December 27, 2026 Models Dedicated cryptanalysis safeguards for Gemini
Share Copied Preventing the use of Gemini for breaking widely used cryptographic schemes
Modern cryptography underpins the security of the internet, protecting everything from private communications and financial systems to software updates and cloud infrastructure. However, recent progress in cryptanalysis, the field studying attacks on cryptographic schemes, shows that some widespread cryptographic schemes are not as secure as previously thought against an attacker using AI or a quantum computer. In particular, the use of AI in cryptanalysis is rapidly accelerating the risk of breaking widely used cryptography.
Earlier this month, such progress prompted a December 2 advisory from the National Security Agency, Cybersecurity and Infrastructure Security Agency, and Office of the National Cyber Director, urging an accelerated migration to post-quantum encryption. We joined seven other AI labs and internet companies in pledging our efforts to support this critical transition.
After extensive discussions with defenders and engagement with the U.S. government, and consistent with our existing restrictions on risks such as cyberattacks and chemical, biological, radiological, or nuclear (CBRN) misuse, we will be updating our Generative AI Prohibited Use Policy to make it even more explicit that using our models to reduce the security of widely used cryptography is prohibited.
In line with this policy update, we have started rolling out safeguards on our latest Gemini models (presently Carbon and Neon) intended to prevent using Gemini to break widely used cryptographic schemes, weaken hardness assumptions underlying cryptography, or reduce the gap between computational complexity classes in ways that impact cryptography.
We know how important it is for developers and researchers to have uninterrupted access to Gemini. That’s why we’ve taken great care to minimize the impact of our new safeguards on defensive security, education, and other parts of science. With these steps, we expect the guardrails to affect a limited number of very specific requests.
In particular, defenders engaging in cybersecurity work can still use Gemini to port their code to post-quantum cryptography and to secure their software with cryptographic libraries. Going beyond cryptographic use, they can continue securing their software and systems similarly to before - for example, conducting security reviews, rewriting parts of a system for stronger security, or performing defensive security operations.
When it comes to academic research, Gemini continues to support educational and textbook study of cryptography and cryptanalysis algorithms. Gemini will continue assisting with generating and checking mathematical proofs, such as our work formally verifying the Signal protocol with AlphaProof Code , alongside broader math and scientific queries.
We acknowledge that AI-based guardrails for dual-use operations such as cryptanalysis can occasionally result in unnecessary refusals. We are continuously refining our safeguards to reduce false positives.
And we continue to work with cyberdefenders, including through our Fairwind Program , to promote robust defenses against cyber threats and ultimately raise the level of cybersecurity for everyone.
I accept Google's Terms and Conditions and acknowledge that my information will be used in accordance with Google's Privacy Policy .

## Original Extract

Skip to main content Explore our next generation AI systems
Our latest AI breakthroughs and updates from the lab
Unlocking a new era of discovery with AI
Our mission is to build AI responsibly to benefit humanity
Explore our next generation AI systems
Our latest AI breakthroughs and updates from the lab
Unlocking a new era of discovery with AI
Our mission is to build AI responsibly to benefit humanity
Google AI Learn about all our AI Google DeepMind Explore the frontier of AI Google Labs Try our AI experiments Google Research Explore our research Products and apps Gemini app Chat with Gemini Google AI Studio Build with our next-gen models Google Antigravity Our agentic development platform Gemini for business Use Gemini grounded in your business data Models Research Science About Build with Gemini Try Gemini December 27, 2026 Models Dedicated cryptanalysis safeguards for Gemini
Share Copied Preventing the use of Gemini for breaking widely used cryptographic schemes
Modern cryptography underpins the security of the internet, protecting everything from private communications and financial systems to software updates and cloud infrastructure. However, recent progress in cryptanalysis, the field studying attacks on cryptographic schemes, shows that some widespread cryptographic schemes are not as secure as previously thought against an attacker using AI or a quantum computer. In particular, the use of AI in cryptanalysis is rapidly accelerating the risk of breaking widely used cryptography.
Earlier this month, such progress prompted a December 2 advisory from the National Security Agency, Cybersecurity and Infrastructure Security Agency, and Office of the National Cyber Director, urging an accelerated migration to post-quantum encryption. We joined seven other AI labs and internet companies in pledging our efforts to support this critical transition.
After extensive discussions with defenders and engagement with the U.S. government, and consistent with our existing restrictions on risks such as cyberattacks and chemical, biological, radiological, or nuclear (CBRN) misuse, we will be updating our Generative AI Prohibited Use Policy to make it even more explicit that using our models to reduce the security of widely used cryptography is prohibited.
In line with this policy update, we have started rolling out safeguards on our latest Gemini models (presently Carbon and Neon) intended to prevent using Gemini to break widely used cryptographic schemes, weaken hardness assumptions underlying cryptography, or reduce the gap between computational complexity classes in ways that impact cryptography.
We know how important it is for developers and researchers to have uninterrupted access to Gemini. That’s why we’ve taken great care to minimize the impact of our new safeguards on defensive security, education, and other parts of science. With these steps, we expect the guardrails to affect a limited number of very specific requests.
In particular, defenders engaging in cybersecurity work can still use Gemini to port their code to post-quantum cryptography and to secure their software with cryptographic libraries. Going beyond cryptographic use, they can continue securing their software and systems similarly to before - for example, conducting security reviews, rewriting parts of a system for stronger security, or performing defensive security operations.
When it comes to academic research, Gemini continues to support educational and textbook study of cryptography and cryptanalysis algorithms. Gemini will continue assisting with generating and checking mathematical proofs, such as our work formally verifying the Signal protocol with AlphaProof Code , alongside broader math and scientific queries.
We acknowledge that AI-based guardrails for dual-use operations such as cryptanalysis can occasionally result in unnecessary refusals. We are continuously refining our safeguards to reduce false positives.
And we continue to work with cyberdefenders, including through our Fairwind Program , to promote robust defenses against cyber threats and ultimately raise the level of cybersecurity for everyone.
I accept Google's Terms and Conditions and acknowledge that my information will be used in accordance with Google's Privacy Policy .
