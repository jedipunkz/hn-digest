---
source: "https://www.nextplatform.com/compute/2026/12/07/ibm-releases-pqc-roadmap-amid-ai-quantum-encryption-maelstrom/5315108"
hn_url: "https://news.ycombinator.com/item?id=50808840"
title: "IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom"
article_title: "IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom"
image: "https://image.nextplatform.com/5282095.jpg?imageId=5282095&x=0&y=0&cropw=100&croph=100&panox=0&panoy=0&panow=100&panoh=100&width=1200&height=683"
author: "rbanffy"
captured_at: "2026-12-08T15:23:50Z"
capture_tool: "hn-digest"
hn_id: 50808840
score: 1
comments: 0
posted_at: "2026-12-08T14:32:18Z"
tags:
  - hacker-news
---

# IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom

- HN: [50808840](https://news.ycombinator.com/item?id=50808840)
- Source: [www.nextplatform.com](https://www.nextplatform.com/compute/2026/12/07/ibm-releases-pqc-roadmap-amid-ai-quantum-encryption-maelstrom/5315108)
- Score: 1
- Comments: 0
- Posted: 2026-12-08T14:32:18Z

## Translation

Title: IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom
Description: Anthropic’s statement a week ago that an unreleased Claude AI model was able to solve complex mathem ...

Article text:
Jump to main content
Search
More topics
All the latest news, from all sections
IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom
Anthropic’s statement a week ago that an unreleased Claude AI model was able to solve complex mathematical problems that underpin post-quantum cryptography (PQC) standards unleashed a string of reactions fueled by both the need for organizations to begin securing their sensitive data against the upcoming quantum computing era and the growing concerns about what frontier models and agents mean for cybersecurity.
The four research papers Anthropic released outlined strategies for solving math problems in ML-DSA and ML-KEM, foundational components of lattice-based cryptography and the PQC standards passed in 2024 by the National Institute of Standards and Technology (NIST). Quantum computing will be capable to rapidly crack the encryption standards that are used today to protect sensitive data and applications, putting them at risk when cybercriminals get access to such systems.
The worry is that cybercriminals not only will be able to decrypt such data, but that they already have stolen encrypted data in their possession that they want to decrypt once quantum computing is available to them, a method called “harvest now, decrypt later.” The US government and IT companies are urging organizations to adopt PQC standards by 2029.
No Immediate Threat, But Concerns
Anthropic’s findings were theoretical – organizations will need a fault-tolerant quantum computer to run the computations – and don’t pose an immediate threat. That said, federal security agencies – the Cybersecurity and Infrastructure Security Agency (CISA), National Security Agency (NSA), and Office of the National Cyber Director – two days later issued a statement calling for organizations to accelerate their PQC efforts. The same day, IT giants Amazon, Anthropic, Apple, Cloudflare, Google , Microsoft, OpenAI, and Oracle put out a brief statement backing the government’s push.
What followed was a week of debate about the meaning of Anthropic’s findings, the security of PQC algorithms, and the need to closely regulate the development of increasingly powerful frontier AI models, among other issues. Such discussions are sure to continue after OpenAI and Anthropic in a joint statement over the weekend said they are accelerating their efforts to implement advanced cryptographic capabilities – from “several years out to the first half of 2027” – in their most advanced models after discovering weaknesses in the encoding used now in systems to protect data on the Internet, weaknesses that are separate from what Anthropic wrote about in its November 30 statement and likely helped fuel the earlier message by the US cybersecurity agencies.
They wrote that there was no immediate threat, but warned that “AI is advancing quickly, and American labs are not the only research labs. We and everyone else can address these challenges by taking the steps the NSA has laid out.”
Also over the weekend, Reuters reported that the NSA is considering strict regulations broadly limiting the AI-driven cryptography research that can be done at private AI companies. OpenAI, Google, and Anthropic already have paused such research at the agency’s request.
In the middle of the chaotic week, IBM coincidentally released its own quantum-safe roadmap (below) that outlines a three-phase migration plan that began ten years ago that included contributing to three PQC algorithms under consideration by NIST through developing the migration approach between 2022 and 2024 to executing the plan starting last year and lasting past 2030.
It is an initiative aimed at both internal IBM systems and those used by organizations using them and that supports the NSA directive to accelerate PQC adoption, according to Anne Dames, an IBM Distinguished Engineer focused on cryptographic technology development.
“We know that AI is going to continue to find new things and it's going to speed up attacks potentially,” Dames tells The Next Platform . “There's a lot that we still need to understand, but we know about certain attacks that we can start trying to address, like harvest now, decrypt later. Those kind of attacks could potentially be underway right now, and the work to replace the cryptography that we're using that's potentially vulnerable or that is vulnerable to quantum attack, that work has to start now.”
In response to the statements by the NSA and the UK’s National Cyber Security Centre last week calling for an acceleration of migration, IBM on December 7 announced a series of events – with the first one being on December 9 – to help organizations transition to PQC.
Looking back on the week that was – and the debates and decisions that will arise in the wake of it – she says the industry and enterprises need to understand that AI will continue to find vulnerabilities and weaknesses in encryption algorithms, but that doesn’t create a reason to panic. It will be an advantage to defenders, Dames says, adding that what’s been found to this point doesn’t fundamentally doesn’t change what needs to happen.
“AI has proved to be very good is with cryptanalysis and helping with cryptanalysis, so it's really a good thing to use techniques or technology like AI to help strengthen and find issues with the algorithms that we use to secure our important data and information,” she says. “I don't think using technology like AI to identify vulnerabilities is a bad thing. It's a good thing. It's going to help us come out with algorithms and protocols and things that are going to help us secure our information.”
Despite the reports last week from Anthropic and OpenAI, it’s still important for organizations to continue with their PQC migration plans.
“One of the things about the current cryptographic algorithms that we use is that they derive their strength from the difficulty in solving some very complicated math problems,” Dames says. “These are math problems that require a quantum computer to solve. But it's very important for organizations to continue their PQC journey, to continue considering things like risk, business criticality, thinking about how they need to protect their critical data and assets.”
Migration Is A Years-Long Project
That said, it’s something will happen over years. There’s not a single product to buy and implement that will make a company “quantum-safe.” Instead, “this is something where organizations will be examining the cryptographic posture of their enterprises and the solutions that they use, and then making wise choices about how they prioritize and how they roll out these PQC capabilities,” she says.
She added that the industry also will have to be flexible enough to swap new cryptographic algorithms if one is found to have a vulnerability.
According to a survey by DigiCert, companies worldwide are struggling to move from a strategy to execution. The cybersecurity firm in a report in July found that while 87 percent of 1,101 organizations surveyed said they are planning, testing, or implementing PQC efforts, only 7 percent have deployed quantum-safe or hybrid cryptography across most of their digital certificates.
IBM is putting in place tools and services to help organizations with their migrations. IBM’s Quantum Safe portfolio of software, hardware, and services is aimed at helping organizations find encryption in their environments that are vulnerable, assess their quantum risks, and transition to PQC. It includes that the vendor calls “crypto-agility software” that can support both hybrid classical and PQC. For its z/OS operating system, Application Transparent Transport Layer Security (AT-TLS) separates network security policy from application code, allowing enterprises to change network security via centralized policy management instead of individually modifying each application.
There also are PQC protections in a range of products, including the IBM z17 mainframe system (below), LinuxONE 5 Linux servers, storage systems like SAN and FlashCore Module hardware, Power 11 server s, Red Hat OpenShift Kubernetes middleware, and SDK Java Version 8. In addition, Big Blue’s Crypto Express and 4770 hardware security modules give organizations’ applications access to new quantum-safe algorithms, according to Dames, adding that cryptography “can be done in software, it can be done in hardware, but you have to make sure that the algorithms have been implemented properly. A lot of the rigor that goes into hardware crypto is really, really key.”
“Cryptography underpins our digital society,” she says. “It's used all over the place, and with the fact that it's used all over the place, it is going to take time to roll out the needed cryptography in all the places where it will be needed, and so it's going to take time to get everything updated the way that it .“
IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom
AWS Takes A Different Tack With Ergo Open Weight AI Models
New Survey Data Confirms It: VMs Are More Essential Than Ever in the Age of Agentic AI
PARTNER CONTENT: It turns out boundaries still matter
HPE Takes Aim At AI Tokenomics
AWS Forges Its Own SRAM-Heavy AI Compute Engine For Decode
Nvidia Partners With SpaceX To Launch Datacenters Into Space
HPE Is The Best Barometer For Enterprise GenAI Adoption
The Moving Targets Of AI Spending Forecasts
CONTROL
The Software-Defined Mirage And The Alien Worlds Of Socket Cores And OS Kernels
Dell Is Finally Making Money On GenAI As Traditional Servers Boom
NCSA Gets Supercomputing Capacity With $334 Million Schmidt Sciences Grant
Jensen Huang Back In Charge Of Nvidia
Casing The HPC And AI-Sci Market With Hyperion Research
Nvidia Breaks Revenue And Profit Records, And Will Keep Doing It
COMPUTE
IBM Links Two Nighthawk r3 Chips To Make A 1,040-Qubit Quantum System
COMPUTE
Quantinuum Aligns Software Development For Quantum Hardware Generations
HPC
Supercomputer Installs Take A Dive In The Second Half Of 2026
Cerebras Readies CS-5 Systems For 2027 Launch As It Bags Another Hyperscaler
The Nvidia Machine Is Self-Sustaining – And Was Already Facing A Tougher Future
CoreWeave Is Accelerating To Escape Velocity Thanks To GPU Shortages
How The "Venice" Epycs Measure Up Against Prior AMD Server CPUs
AMD Tunes Up CPUs For Agentic AI With "Venice" Epyc Processors
Datacenter Systems Spending To Go Through The Roof In 2027
Google Rejiggers TPU Accelerators For Broader AI Inference Work
IBM, AMD, And Oak Ridge Unveil Quantum Error Correction Platform
CONNECT
Arista Lines Up Networking For 10 Gigawatts Of AI Systems
COMPUTE
AMD Cannot Catch Nvidia, But It Sure Can Make Some Money
connect
Marvell Cuts To The Front Of The Datacenter Optics Line With Lumentum Deal
AI
Qualcomm Has Eyes On The AI Inference Datacenter With HBC And AI250
In-depth coverage of high end computing
Contact us
Advertise with us
Who we are
Newsletter
The Register
DevClass
Blocks and Files
Cookies Policy
Privacy Policy
Ts & Cs
Do not sell my personal information
Your Consent Options
Copyright. All rights reserved © 1998-2026.

## Original Extract

Anthropic’s statement a week ago that an unreleased Claude AI model was able to solve complex mathem ...

Jump to main content
Search
More topics
All the latest news, from all sections
IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom
Anthropic’s statement a week ago that an unreleased Claude AI model was able to solve complex mathematical problems that underpin post-quantum cryptography (PQC) standards unleashed a string of reactions fueled by both the need for organizations to begin securing their sensitive data against the upcoming quantum computing era and the growing concerns about what frontier models and agents mean for cybersecurity.
The four research papers Anthropic released outlined strategies for solving math problems in ML-DSA and ML-KEM, foundational components of lattice-based cryptography and the PQC standards passed in 2024 by the National Institute of Standards and Technology (NIST). Quantum computing will be capable to rapidly crack the encryption standards that are used today to protect sensitive data and applications, putting them at risk when cybercriminals get access to such systems.
The worry is that cybercriminals not only will be able to decrypt such data, but that they already have stolen encrypted data in their possession that they want to decrypt once quantum computing is available to them, a method called “harvest now, decrypt later.” The US government and IT companies are urging organizations to adopt PQC standards by 2029.
No Immediate Threat, But Concerns
Anthropic’s findings were theoretical – organizations will need a fault-tolerant quantum computer to run the computations – and don’t pose an immediate threat. That said, federal security agencies – the Cybersecurity and Infrastructure Security Agency (CISA), National Security Agency (NSA), and Office of the National Cyber Director – two days later issued a statement calling for organizations to accelerate their PQC efforts. The same day, IT giants Amazon, Anthropic, Apple, Cloudflare, Google , Microsoft, OpenAI, and Oracle put out a brief statement backing the government’s push.
What followed was a week of debate about the meaning of Anthropic’s findings, the security of PQC algorithms, and the need to closely regulate the development of increasingly powerful frontier AI models, among other issues. Such discussions are sure to continue after OpenAI and Anthropic in a joint statement over the weekend said they are accelerating their efforts to implement advanced cryptographic capabilities – from “several years out to the first half of 2027” – in their most advanced models after discovering weaknesses in the encoding used now in systems to protect data on the Internet, weaknesses that are separate from what Anthropic wrote about in its November 30 statement and likely helped fuel the earlier message by the US cybersecurity agencies.
They wrote that there was no immediate threat, but warned that “AI is advancing quickly, and American labs are not the only research labs. We and everyone else can address these challenges by taking the steps the NSA has laid out.”
Also over the weekend, Reuters reported that the NSA is considering strict regulations broadly limiting the AI-driven cryptography research that can be done at private AI companies. OpenAI, Google, and Anthropic already have paused such research at the agency’s request.
In the middle of the chaotic week, IBM coincidentally released its own quantum-safe roadmap (below) that outlines a three-phase migration plan that began ten years ago that included contributing to three PQC algorithms under consideration by NIST through developing the migration approach between 2022 and 2024 to executing the plan starting last year and lasting past 2030.
It is an initiative aimed at both internal IBM systems and those used by organizations using them and that supports the NSA directive to accelerate PQC adoption, according to Anne Dames, an IBM Distinguished Engineer focused on cryptographic technology development.
“We know that AI is going to continue to find new things and it's going to speed up attacks potentially,” Dames tells The Next Platform . “There's a lot that we still need to understand, but we know about certain attacks that we can start trying to address, like harvest now, decrypt later. Those kind of attacks could potentially be underway right now, and the work to replace the cryptography that we're using that's potentially vulnerable or that is vulnerable to quantum attack, that work has to start now.”
In response to the statements by the NSA and the UK’s National Cyber Security Centre last week calling for an acceleration of migration, IBM on December 7 announced a series of events – with the first one being on December 9 – to help organizations transition to PQC.
Looking back on the week that was – and the debates and decisions that will arise in the wake of it – she says the industry and enterprises need to understand that AI will continue to find vulnerabilities and weaknesses in encryption algorithms, but that doesn’t create a reason to panic. It will be an advantage to defenders, Dames says, adding that what’s been found to this point doesn’t fundamentally doesn’t change what needs to happen.
“AI has proved to be very good is with cryptanalysis and helping with cryptanalysis, so it's really a good thing to use techniques or technology like AI to help strengthen and find issues with the algorithms that we use to secure our important data and information,” she says. “I don't think using technology like AI to identify vulnerabilities is a bad thing. It's a good thing. It's going to help us come out with algorithms and protocols and things that are going to help us secure our information.”
Despite the reports last week from Anthropic and OpenAI, it’s still important for organizations to continue with their PQC migration plans.
“One of the things about the current cryptographic algorithms that we use is that they derive their strength from the difficulty in solving some very complicated math problems,” Dames says. “These are math problems that require a quantum computer to solve. But it's very important for organizations to continue their PQC journey, to continue considering things like risk, business criticality, thinking about how they need to protect their critical data and assets.”
Migration Is A Years-Long Project
That said, it’s something will happen over years. There’s not a single product to buy and implement that will make a company “quantum-safe.” Instead, “this is something where organizations will be examining the cryptographic posture of their enterprises and the solutions that they use, and then making wise choices about how they prioritize and how they roll out these PQC capabilities,” she says.
She added that the industry also will have to be flexible enough to swap new cryptographic algorithms if one is found to have a vulnerability.
According to a survey by DigiCert, companies worldwide are struggling to move from a strategy to execution. The cybersecurity firm in a report in July found that while 87 percent of 1,101 organizations surveyed said they are planning, testing, or implementing PQC efforts, only 7 percent have deployed quantum-safe or hybrid cryptography across most of their digital certificates.
IBM is putting in place tools and services to help organizations with their migrations. IBM’s Quantum Safe portfolio of software, hardware, and services is aimed at helping organizations find encryption in their environments that are vulnerable, assess their quantum risks, and transition to PQC. It includes that the vendor calls “crypto-agility software” that can support both hybrid classical and PQC. For its z/OS operating system, Application Transparent Transport Layer Security (AT-TLS) separates network security policy from application code, allowing enterprises to change network security via centralized policy management instead of individually modifying each application.
There also are PQC protections in a range of products, including the IBM z17 mainframe system (below), LinuxONE 5 Linux servers, storage systems like SAN and FlashCore Module hardware, Power 11 server s, Red Hat OpenShift Kubernetes middleware, and SDK Java Version 8. In addition, Big Blue’s Crypto Express and 4770 hardware security modules give organizations’ applications access to new quantum-safe algorithms, according to Dames, adding that cryptography “can be done in software, it can be done in hardware, but you have to make sure that the algorithms have been implemented properly. A lot of the rigor that goes into hardware crypto is really, really key.”
“Cryptography underpins our digital society,” she says. “It's used all over the place, and with the fact that it's used all over the place, it is going to take time to roll out the needed cryptography in all the places where it will be needed, and so it's going to take time to get everything updated the way that it .“
IBM Releases PQC Roadmap Amid AI Quantum Encryption Maelstrom
AWS Takes A Different Tack With Ergo Open Weight AI Models
New Survey Data Confirms It: VMs Are More Essential Than Ever in the Age of Agentic AI
PARTNER CONTENT: It turns out boundaries still matter
HPE Takes Aim At AI Tokenomics
AWS Forges Its Own SRAM-Heavy AI Compute Engine For Decode
Nvidia Partners With SpaceX To Launch Datacenters Into Space
HPE Is The Best Barometer For Enterprise GenAI Adoption
The Moving Targets Of AI Spending Forecasts
CONTROL
The Software-Defined Mirage And The Alien Worlds Of Socket Cores And OS Kernels
Dell Is Finally Making Money On GenAI As Traditional Servers Boom
NCSA Gets Supercomputing Capacity With $334 Million Schmidt Sciences Grant
Jensen Huang Back In Charge Of Nvidia
Casing The HPC And AI-Sci Market With Hyperion Research
Nvidia Breaks Revenue And Profit Records, And Will Keep Doing It
COMPUTE
IBM Links Two Nighthawk r3 Chips To Make A 1,040-Qubit Quantum System
COMPUTE
Quantinuum Aligns Software Development For Quantum Hardware Generations
HPC
Supercomputer Installs Take A Dive In The Second Half Of 2026
Cerebras Readies CS-5 Systems For 2027 Launch As It Bags Another Hyperscaler
The Nvidia Machine Is Self-Sustaining – And Was Already Facing A Tougher Future
CoreWeave Is Accelerating To Escape Velocity Thanks To GPU Shortages
How The "Venice" Epycs Measure Up Against Prior AMD Server CPUs
AMD Tunes Up CPUs For Agentic AI With "Venice" Epyc Processors
Datacenter Systems Spending To Go Through The Roof In 2027
Google Rejiggers TPU Accelerators For Broader AI Inference Work
IBM, AMD, And Oak Ridge Unveil Quantum Error Correction Platform
CONNECT
Arista Lines Up Networking For 10 Gigawatts Of AI Systems
COMPUTE
AMD Cannot Catch Nvidia, But It Sure Can Make Some Money
connect
Marvell Cuts To The Front Of The Datacenter Optics Line With Lumentum Deal
AI
Qualcomm Has Eyes On The AI Inference Datacenter With HBC And AI250
In-depth coverage of high end computing
Contact us
Advertise with us
Who we are
Newsletter
The Register
DevClass
Blocks and Files
Cookies Policy
Privacy Policy
Ts & Cs
Do not sell my personal information
Your Consent Options
Copyright. All rights reserved © 1998-2026.
