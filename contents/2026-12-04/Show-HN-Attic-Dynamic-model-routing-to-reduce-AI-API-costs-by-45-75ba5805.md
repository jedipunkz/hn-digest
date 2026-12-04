---
source: "https://attic-pi.vercel.app/"
hn_url: "https://news.ycombinator.com/item?id=50767171"
title: "Show HN: Attic – Dynamic model routing to reduce AI API costs by 45%"
article_title: "Attic | Cheap AI first. Smart AI only if it fails."
image: "https://attic-pi.vercel.app/og.png"
author: "Fares-Solomon"
captured_at: "2026-12-04T22:21:24Z"
capture_tool: "hn-digest"
hn_id: 50767171
score: 1
comments: 0
posted_at: "2026-12-04T21:31:24Z"
tags:
  - hacker-news
---

# Show HN: Attic – Dynamic model routing to reduce AI API costs by 45%

- HN: [50767171](https://news.ycombinator.com/item?id=50767171)
- Source: [attic-pi.vercel.app](https://attic-pi.vercel.app/)
- Score: 1
- Comments: 0
- Posted: 2026-12-04T21:31:24Z

## Translation

Title: Show HN: Attic – Dynamic model routing to reduce AI API costs by 45%
Article title: Attic | Cheap AI first. Smart AI only if it fails.
Description: Attic is a Mac app that splits each AI request into steps: easy steps run on a local Ollama model for $0, hard ones go to Groq. Every run ends with a cost receipt.

Article text:
Attic
How it works Savings Workflows Security FAQ
GitHub
Download
Attic 0.1 · for Apple Silicon and Intel Macs
Most AI requests are easy . You're paying for hard ones .
Attic splits each request into steps. Easy steps run on a local Ollama model for $0; hard steps, and any local step that falls short, go to Groq in the cloud. Every run ends with a cost receipt. You change one line of code.
Download for Mac
See how it works
Ollama (local, $0) Groq (cloud) Bring your own keys
Sample runs with illustrative numbers, not usage data. Costs use Groq's listed gpt-oss-120b price; Ollama runs on your machine for $0.
One line changes. The rest happens in the stream.
Point your app at Attic. Splitting, retries and the receipt happen without more code.
A normal OpenAI-style request. One line changes in your code. 3000 is the default port; if it's taken, Attic uses a free one and shows it in Settings.
Attic plans the request as steps. Easy ones run on your local Ollama model for $0; hard ones go to Groq.
3 Falls short? Retry, then Groq
A local step that errors or gives a weak answer is retried, then handed to Groq automatically. You get a receipt for what it cost.
What counts as a failure Stall Error Cut off Repeating Garbled Invalid JSON
Three numbers, a rough answer. Nothing leaves your browser.
Math: new cost = spend × (cheap price share + escalation rate). Every escalated request is charged for the failed cheap attempt and the full strong answer, so this leans conservative.
This assumes the cheap model's answers are good enough for your task. Attic catches failures, not wrong answers. It is an estimate, not a bill or a guarantee.
The same one-line change, used four ways.
Your keys and prompts stay on your Mac.
Attic has no cloud. It runs locally and talks only to the providers you choose.
Local only The proxy listens on 127.0.0.1 only ( localhost works too). Other machines on your network can't reach it.
Keys in the Keychain Your provider API keys are stored encrypted with the macOS Keychain. The app window can see that a key is saved, but never the key itself.
No cross-site calls Requests from other websites and non-loopback hosts are refused, so a page you visit can't spend your keys.
Direct to providers Prompts go straight from your Mac to the providers you configure. There's no Attic server in between.
A local log The request log is a file on your machine. You can read it, and you can delete it.
Supported providers: Groq (cloud) Ollama (local, $0)
No. Attic runs on your Mac and sends requests straight to the providers you set up. The request log is a local file.
There's no pricing yet. You pay your providers directly, with your own keys.
Yes. It speaks the OpenAI streaming format. The stream continues on the next model without your client having to retry.
Not yet. Today Attic handles text chat completions, including streaming and JSON mode. Tool calling is the next thing on the list.
Text chat completions only (no tool calling or image input yet), Groq and Ollama as providers, and Macs on macOS 13 or later (Apple Silicon or Intel). Attic catches failures like stalls, errors and invalid JSON, not wrong answers.
Download the DMG, drag Attic into Applications, then allow it once in System Settings → Privacy & Security → Open Anyway (the build is unsigned; details ). For a local model, install Ollama and run ollama pull llama3.2 ; for the cloud, create a Groq API key . The app checks both and runs a sample. Developers can also run the proxy from source with Bun.
Easy requests should cost almost nothing. With Attic, they do.
Download for macOS
Or install from Terminal
curl -fsSL https://attic-pi.vercel.app/install.sh | bash Copy
macOS says it can't open Attic?
The build is unsigned, so on macOS Sequoia (15) and later Gatekeeper blocks the first launch. Right-click → Open no longer skips the warning. Allow it once:
Try to open Attic, then click Done on the warning.
Open System Settings → Privacy & Security.
Scroll to Security, find "Attic was blocked", and click Open Anyway.
Confirm with your password, then click Open.
Or run this in Terminal, then open Attic as usual: xattr -cr /Applications/Attic.app
Open the DMG and drag Attic into Applications.
First launch: the build is unsigned, so macOS blocks it once. Allow it in Privacy & Security .
Add a model: install Ollama and run ollama pull llama3.2 , create a Groq API key , or both. Attic checks them and runs a sample.
Get an email when a new version ships.
Release notes only. One email per release, no spam, no sharing.
We'll only use this for release emails.

## Original Extract

Attic is a Mac app that splits each AI request into steps: easy steps run on a local Ollama model for $0, hard ones go to Groq. Every run ends with a cost receipt.

Attic
How it works Savings Workflows Security FAQ
GitHub
Download
Attic 0.1 · for Apple Silicon and Intel Macs
Most AI requests are easy . You're paying for hard ones .
Attic splits each request into steps. Easy steps run on a local Ollama model for $0; hard steps, and any local step that falls short, go to Groq in the cloud. Every run ends with a cost receipt. You change one line of code.
Download for Mac
See how it works
Ollama (local, $0) Groq (cloud) Bring your own keys
Sample runs with illustrative numbers, not usage data. Costs use Groq's listed gpt-oss-120b price; Ollama runs on your machine for $0.
One line changes. The rest happens in the stream.
Point your app at Attic. Splitting, retries and the receipt happen without more code.
A normal OpenAI-style request. One line changes in your code. 3000 is the default port; if it's taken, Attic uses a free one and shows it in Settings.
Attic plans the request as steps. Easy ones run on your local Ollama model for $0; hard ones go to Groq.
3 Falls short? Retry, then Groq
A local step that errors or gives a weak answer is retried, then handed to Groq automatically. You get a receipt for what it cost.
What counts as a failure Stall Error Cut off Repeating Garbled Invalid JSON
Three numbers, a rough answer. Nothing leaves your browser.
Math: new cost = spend × (cheap price share + escalation rate). Every escalated request is charged for the failed cheap attempt and the full strong answer, so this leans conservative.
This assumes the cheap model's answers are good enough for your task. Attic catches failures, not wrong answers. It is an estimate, not a bill or a guarantee.
The same one-line change, used four ways.
Your keys and prompts stay on your Mac.
Attic has no cloud. It runs locally and talks only to the providers you choose.
Local only The proxy listens on 127.0.0.1 only ( localhost works too). Other machines on your network can't reach it.
Keys in the Keychain Your provider API keys are stored encrypted with the macOS Keychain. The app window can see that a key is saved, but never the key itself.
No cross-site calls Requests from other websites and non-loopback hosts are refused, so a page you visit can't spend your keys.
Direct to providers Prompts go straight from your Mac to the providers you configure. There's no Attic server in between.
A local log The request log is a file on your machine. You can read it, and you can delete it.
Supported providers: Groq (cloud) Ollama (local, $0)
No. Attic runs on your Mac and sends requests straight to the providers you set up. The request log is a local file.
There's no pricing yet. You pay your providers directly, with your own keys.
Yes. It speaks the OpenAI streaming format. The stream continues on the next model without your client having to retry.
Not yet. Today Attic handles text chat completions, including streaming and JSON mode. Tool calling is the next thing on the list.
Text chat completions only (no tool calling or image input yet), Groq and Ollama as providers, and Macs on macOS 13 or later (Apple Silicon or Intel). Attic catches failures like stalls, errors and invalid JSON, not wrong answers.
Download the DMG, drag Attic into Applications, then allow it once in System Settings → Privacy & Security → Open Anyway (the build is unsigned; details ). For a local model, install Ollama and run ollama pull llama3.2 ; for the cloud, create a Groq API key . The app checks both and runs a sample. Developers can also run the proxy from source with Bun.
Easy requests should cost almost nothing. With Attic, they do.
Download for macOS
Or install from Terminal
curl -fsSL https://attic-pi.vercel.app/install.sh | bash Copy
macOS says it can't open Attic?
The build is unsigned, so on macOS Sequoia (15) and later Gatekeeper blocks the first launch. Right-click → Open no longer skips the warning. Allow it once:
Try to open Attic, then click Done on the warning.
Open System Settings → Privacy & Security.
Scroll to Security, find "Attic was blocked", and click Open Anyway.
Confirm with your password, then click Open.
Or run this in Terminal, then open Attic as usual: xattr -cr /Applications/Attic.app
Open the DMG and drag Attic into Applications.
First launch: the build is unsigned, so macOS blocks it once. Allow it in Privacy & Security .
Add a model: install Ollama and run ollama pull llama3.2 , create a Groq API key , or both. Attic checks them and runs a sample.
Get an email when a new version ships.
Release notes only. One email per release, no spam, no sharing.
We'll only use this for release emails.
