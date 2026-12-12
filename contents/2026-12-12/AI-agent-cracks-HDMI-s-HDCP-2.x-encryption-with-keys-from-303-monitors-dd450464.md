---
source: "https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/"
hn_url: "https://news.ycombinator.com/item?id=50869724"
title: "AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors"
article_title: "AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors | MLQ.ai"
image: "https://mlq.ai/media/news_images/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models.jpg"
author: "xnx"
captured_at: "2026-12-12T21:40:43Z"
capture_tool: "hn-digest"
hn_id: 50869724
score: 2
comments: 0
posted_at: "2026-12-12T21:18:38Z"
tags:
  - hacker-news
---

# AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors

- HN: [50869724](https://news.ycombinator.com/item?id=50869724)
- Source: [mlq.ai](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/)
- Score: 2
- Comments: 0
- Posted: 2026-12-12T21:18:38Z

## Translation

Title: AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors
Article title: AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors | MLQ.ai
Description: Security researcher Xusheng Li of Vector 35 used an AI agent to scan 814 public monitor firmware images across 303 models, extracting 12 HDCP 2.x private keys …

Article text:
Skip to content
MLQ
Home News Analysis Companies Models Investors Filings Infrastructure Tools Academy Following API
Subscribe Sign in
MLQ Home News Analysis Companies Models Investors Filings Infrastructure Tools Academy Following API Search companies
Back to News
TECH
AI AGENTS
BINARY NINJA
CYBERSECURITY
DRM
HDCP
HDMI
AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors
Vector 35 researcher Xusheng Li used an AI agent to analyze 814 monitor firmware files covering 303 models from Samsung, LG, Asus, Gigabyte, and others, recovering 12 HDCP 2.x private keys.
The AI agent rooted a used OnePlus 7 Pro in about 5.5 hours to recover the shared 16-byte LC128 secret (later also found in 627 firmware files) and spent over 24 hours writing an HDCP 2.x receiver onto an AMD/Xilinx ZCU104 FPGA board.
All 12 keys passed verification and decrypted protected 4K HDMI streams including Netflix in Safari, leaving licensing body DCP with a dilemma because revoking the keys could break 4K playback on up to 303 retail monitor models.
A security researcher used an AI agent to crack HDCP 2.x HDMI video copy protection by pulling 12 private keys from public monitor firmware covering up to 303 models from Samsung, LG, Asus, and other major brands, according to research published on the Binary Ninja blog [1] [2] .
Xusheng Li of Vector 35 initially used ChatGPT to check whether desktop monitors phone home about on-screen content like smart TVs, before stumbling onto an exposed HDCP receiver key [2] . His AI agent went on to scan 814 public firmware images across 303 monitor models, uncovering 12 private keys and later spotting the shared 16-byte LC128 global secret inside 627 firmware files [1] [2] .
AI-built FPGA decryptor passes 4K Netflix check
Before finding LC128 in monitor firmware, Li's AI agent rooted a used OnePlus 7 Pro in roughly 5.5 hours using a known bug to brute-force the 16-byte secret one byte at a time [2] . The agent then spent more than 24 hours writing an HDCP 2.x receiver from scratch onto an AMD/Xilinx ZCU104 FPGA development board [2] .
All 12 extracted keys passed authentication, allowing the board to decrypt protected HDMI video, including Blender's Sintel in Chrome and 4K Netflix streams in Safari [2] . Live handshake tests with a MacBook confirmed that retail units of the Samsung U32J590 and Pixio PX278 Wave actively use the exposed firmware keys; Pixio confirmed the issue and pulled its firmware downloads [2] .
Revocation dilemma for up to 303 monitor models
Li reported the leak to affected display makers and to Digital Content Protection (DCP), which licenses HDCP and can assess up to $1 million in damages against licensees that leak keys [2] . While DCP can blocklist compromised receiver IDs, its published HDCP 2.x revocation list currently contains zero entries because revoking shared keys could cut off legitimate owners of up to 303 monitor models from legal 4K playback [2] . Li withheld the raw keys from publication [1] [2] .
Advanced Micro Devices
AMD
Netflix
NFLX
Samsung Electronics
Private
Pull AMD SEC statements, segments & 13F data programmatically
Try AMD in MLQ API & MCP →
Further sources
This article was produced by MLQ.ai's AI newsroom and checked against primary sources such as company filings, official releases and court documents. Reports from a single outlet are attributed. Editor: Peter Foy . How we work · Spotted an error? Tell us .
The stories that matter, in one email. Free, unsubscribe anytime.
News, research and data on frontier tech: AI, infrastructure and the companies behind them.
© 2026 MLQ.ai. Not investment advice. Data from SEC EDGAR and company filings.

## Original Extract

Security researcher Xusheng Li of Vector 35 used an AI agent to scan 814 public monitor firmware images across 303 models, extracting 12 HDCP 2.x private keys …

Skip to content
MLQ
Home News Analysis Companies Models Investors Filings Infrastructure Tools Academy Following API
Subscribe Sign in
MLQ Home News Analysis Companies Models Investors Filings Infrastructure Tools Academy Following API Search companies
Back to News
TECH
AI AGENTS
BINARY NINJA
CYBERSECURITY
DRM
HDCP
HDMI
AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors
Vector 35 researcher Xusheng Li used an AI agent to analyze 814 monitor firmware files covering 303 models from Samsung, LG, Asus, Gigabyte, and others, recovering 12 HDCP 2.x private keys.
The AI agent rooted a used OnePlus 7 Pro in about 5.5 hours to recover the shared 16-byte LC128 secret (later also found in 627 firmware files) and spent over 24 hours writing an HDCP 2.x receiver onto an AMD/Xilinx ZCU104 FPGA board.
All 12 keys passed verification and decrypted protected 4K HDMI streams including Netflix in Safari, leaving licensing body DCP with a dilemma because revoking the keys could break 4K playback on up to 303 retail monitor models.
A security researcher used an AI agent to crack HDCP 2.x HDMI video copy protection by pulling 12 private keys from public monitor firmware covering up to 303 models from Samsung, LG, Asus, and other major brands, according to research published on the Binary Ninja blog [1] [2] .
Xusheng Li of Vector 35 initially used ChatGPT to check whether desktop monitors phone home about on-screen content like smart TVs, before stumbling onto an exposed HDCP receiver key [2] . His AI agent went on to scan 814 public firmware images across 303 monitor models, uncovering 12 private keys and later spotting the shared 16-byte LC128 global secret inside 627 firmware files [1] [2] .
AI-built FPGA decryptor passes 4K Netflix check
Before finding LC128 in monitor firmware, Li's AI agent rooted a used OnePlus 7 Pro in roughly 5.5 hours using a known bug to brute-force the 16-byte secret one byte at a time [2] . The agent then spent more than 24 hours writing an HDCP 2.x receiver from scratch onto an AMD/Xilinx ZCU104 FPGA development board [2] .
All 12 extracted keys passed authentication, allowing the board to decrypt protected HDMI video, including Blender's Sintel in Chrome and 4K Netflix streams in Safari [2] . Live handshake tests with a MacBook confirmed that retail units of the Samsung U32J590 and Pixio PX278 Wave actively use the exposed firmware keys; Pixio confirmed the issue and pulled its firmware downloads [2] .
Revocation dilemma for up to 303 monitor models
Li reported the leak to affected display makers and to Digital Content Protection (DCP), which licenses HDCP and can assess up to $1 million in damages against licensees that leak keys [2] . While DCP can blocklist compromised receiver IDs, its published HDCP 2.x revocation list currently contains zero entries because revoking shared keys could cut off legitimate owners of up to 303 monitor models from legal 4K playback [2] . Li withheld the raw keys from publication [1] [2] .
Advanced Micro Devices
AMD
Netflix
NFLX
Samsung Electronics
Private
Pull AMD SEC statements, segments & 13F data programmatically
Try AMD in MLQ API & MCP →
Further sources
This article was produced by MLQ.ai's AI newsroom and checked against primary sources such as company filings, official releases and court documents. Reports from a single outlet are attributed. Editor: Peter Foy . How we work · Spotted an error? Tell us .
The stories that matter, in one email. Free, unsubscribe anytime.
News, research and data on frontier tech: AI, infrastructure and the companies behind them.
© 2026 MLQ.ai. Not investment advice. Data from SEC EDGAR and company filings.
