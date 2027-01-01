---
source: "https://wyun100.github.io/ai-video-mcp-cookbook/posts/mcp-server-zero-auth-usd-pricing-and-video-generation-claude-cursor/"
hn_url: "https://news.ycombinator.com/item?id=51143572"
title: "Zero-Auth USD Pricing and SSRF Guardrails in an AI Video MCP Server (v0.3.1)"
article_title: "Real-Time Zero-Auth USD Pricing & Video Budget Guardrails in Claude Code, Cursor & Cline (lxmone-mcp-server v0.3.1) | AI Video & Multimodal MCP Engineering Cookbook"
image: "https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2027-01-01/cover_devto_1000x420_en.png"
author: "wyun100"
captured_at: "2027-01-01T06:33:40Z"
capture_tool: "hn-digest"
hn_id: 51143572
score: 1
comments: 0
posted_at: "2027-01-01T06:21:58Z"
tags:
  - hacker-news
---

# Zero-Auth USD Pricing and SSRF Guardrails in an AI Video MCP Server (v0.3.1)

- HN: [51143572](https://news.ycombinator.com/item?id=51143572)
- Source: [wyun100.github.io](https://wyun100.github.io/ai-video-mcp-cookbook/posts/mcp-server-zero-auth-usd-pricing-and-video-generation-claude-cursor/)
- Score: 1
- Comments: 0
- Posted: 2027-01-01T06:21:58Z

## Translation

Title: Zero-Auth USD Pricing and SSRF Guardrails in an AI Video MCP Server (v0.3.1)
Article title: Real-Time Zero-Auth USD Pricing & Video Budget Guardrails in Claude Code, Cursor & Cline (lxmone-mcp-server v0.3.1) | AI Video & Multimodal MCP Engineering Cookbook
Description: Add zero-auth USD quotes, MCP Tool Annotations, and max-USD video budget guardrails to Claude Code, Cursor & Cline with lxmone-mcp-server v0.3.1.

Article text:
AI Video & Multimodal MCP Engineering Cookbook All Guides MCP Server ComfyUI Nodes n8n Node Cost Calculator Models & USD Pricing RSS
2027-01-01 · 10 min read · 2203 words
Real-Time Zero-Auth USD Pricing & Video Budget Guardrails in Claude Code, Cursor & Cline (lxmone-mcp-server v0.3.1)
Real-Time Zero-Auth USD Pricing & Video Budget Guardrails in Claude Code, Cursor & Cline (lxmone-mcp-server v0.3.1)
Ask an autonomous coding agent in Claude Code, Cursor, or Cline to generate a 5-second product hero clip, and two expensive failures happen fast. First, without live price awareness, the agent skips a $0.2430 5s 720p seedance-2.6-flash draft ( 5 x $0.0486/s ) and submits a 10s 4K seedance-2.6-g render at $6.6180 ( 10 x $0.6618/s )—a 27.23x single-clip spend spike , or 34.49x ( $8.3820 ) with a reference video at $0.8382/s . Second, when a GPU render exceeds a 60-second client timeout, a naive retry loop re-submits POST /v1/videos and bills the same prompt twice before an MP4 hits disk.
Disclosure: I maintain lxmone.xyz and lxmone-mcp-server . Every tool signature, MCP Tool Annotation, SSRF rule, npm weekly download figure, and live USD rate below was verified against wyun100/lxmone-mcp-server@0.3.1 and GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en on 2027-01-01.
lxmone-mcp-server@0.3.1 (MIT, active in the Official MCP Registry as io.github.wyun100/lxmone-mcp-server with server.json manifest v0.3.3 , listed on Glama ) separates zero-auth price discovery from billable execution at the protocol layer. From 2026-12-24 to 2026-12-30, lxmone-mcp-server logged 727 weekly npm downloads ( 1,257 over 30 days) alongside 1,317 weekly downloads for n8n-nodes-lxmone .
1. Client Configs: Zero-Auth Discovery First, Paid Renders on Opt-In
In lxmone-mcp-server@0.3.1 , three read-only discovery and pricing tools run with no LXMONE_API_KEY . Connect the server, inspect live availability and USD/s quotes across all 98 currently active models, and add an API key only when you are ready to generate.
Local stdio ( mcp.json for Claude Desktop, Cursor, Windsurf, Cline)
Omit "env" completely for zero-auth model discovery and USD quotes; add LXMONE_API_KEY when unlocking generation and authenticated polling:
{
"mcpServers": {
"lxmone": {
"command": "npx",
"args": ["-y", "lxmone-mcp-server"],
"env": {
"LXMONE_API_KEY": "sk-your-key-from-lxmone-xyz"
}
}
}
}
Hosted Streamable HTTP ( .cursor/mcp.json , Zero Local Install)
To avoid spawning local npx processes and enforce server-side origin pinning, point your client to https://lxmone.xyz/mcp :
{
"mcpServers": {
"lxmone": {
"url": "https://lxmone.xyz/mcp",
"headers": {
"Authorization": "Bearer sk-your-key-from-lxmone-xyz"
}
}
}
}
Claude Code CLI & Companion MIT Agent Skill
# Local stdio (fresh catalog reads per query)
claude mcp add lxmone -e LXMONE_API_KEY=sk-your-key-from-lxmone-xyz -- npx -y lxmone-mcp-server
# Hosted Streamable HTTP (zero local Node process)
claude mcp add --transport http lxmone https://lxmone.xyz/mcp --header "Authorization: Bearer sk-your-key-from-lxmone-xyz"
The repo also ships a companion MIT Agent Skill ( skills/lxmone-multimodal/SKILL.md ) with a zero-dependency Node CLI ( skills/lxmone-multimodal/scripts/lxmone_cli.mjs ), installable via npx skills add wyun100/lxmone-mcp-server and submitted to VoltAgent/claude-code-skills#1936 .
2. The 9 MCP Tools & Tool Annotations ( src/server.ts )
In src/server.ts , every tool declares standard MCP Tool Annotations ( readOnlyHint , destructiveHint , idempotentHint , openWorldHint ) so Claude Code, Cursor, and Cline auto-approve read-only USD lookups while requiring human sign-off—and suppressing automatic retries—on billable generation calls.
Under the hood in src/client.ts :
fetchModelCatalog queries GET /api/v1/docs/model-catalog (filtering available === true , falling back to embedded FALLBACK_MODELS only during an upstream outage), while fetchModelPricing hits GET /api/v1/model-plaza . Both share CATALOG_CACHE_TTL_MS = 60_000 (60s TTL in remote HTTP mode; stdio passes forceRefresh = !isRemote for fresh reads) and an 8,000ms abort timeout.
Marking all four billable tools idempotentHint: false signals MCP hosts never to replay a timed-out render, while get_video_task and get_audio_task stay readOnlyHint: true, idempotentHint: true for safe polling.
3. Zero-Auth Pre-Flight USD Budget Gate (Python 3)
For CI pipelines and autonomous scripts that need a hard numeric ceiling in code, query GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en with zero credentials. The zero-dependency script below verifies available is True , reads pricing_usd.video_tiers_usd , calculates exact 4-decimal USD cost, and raises BudgetExceededError before any POST /v1/videos request leaves your host:
import json
import os
import urllib.request
import uuid
CATALOG_URL = "https://lxmone.xyz/api/v1/docs/model-catalog?lang=en"
VIDEOS_URL = "https://lxmone.xyz/v1/videos"
class BudgetExceededError(RuntimeError):
"""Raised when a live catalog quote exceeds the hard USD cap."""
def fetch_live_video_quote(
model_name: str,
resolution: str,
seconds: int,
has_ref_video: bool = False,
) -> dict:
req = urllib.request.Request(
CATALOG_URL,
headers={"Accept": "application/json", "User-Agent": "lxmone-budget-gate/1.0"},
)
with urllib.request.urlopen(req, timeout=8) as resp:
models = json.loads(resp.read().decode("utf-8"))["data"]["models"]
entry = next((m for m in models if m.get("name") == model_name), None)
if entry is None:
raise ValueError(f"Model not found in live catalog: {model_name}")
if not entry.get("available", False):
raise RuntimeError(f"Model currently paused (available=false): {model_name}")
tiers = entry.get("pricing_usd", {}).get("video_tiers_usd", [])
target = f"{resolution} (with ref video)" if has_ref_video else resolution
tier = next((t for t in tiers if t.get("resolution") == target), None)
if tier is None and has_ref_video:
tier = next((t for t in tiers if t.get("resolution") == resolution), None)
if tier is None:
raise ValueError(f"Tier {target!r} unavailable for {model_name}")
rate = float(tier["price_usd"])
return {
"model": model_name,
"resolution": tier["resolution"],
"seconds": seconds,
"rate_per_sec_usd": rate,
"estimated_usd": round(rate * seconds, 4),
}
def submit_video_with_cap(
model_name: str,
prompt: str,
resolution: str,
seconds: int,
max_usd: float,
has_ref_video: bool = False,
) -> dict:
quote = fetch_live_video_quote(model_name, resolution, seconds, has_ref_video)
if quote["estimated_usd"] > max_usd:
raise BudgetExceededError(
f"Blocked {model_name} ({quote['resolution']}, {seconds}s): "
f"${quote['estimated_usd']:.4f} > cap ${max_usd:.4f}"
)
payload = json.dumps(
{"model": model_name, "prompt": prompt, "resolution": resolution, "seconds"
[truncated]
4. Verified 2027-01-01 Live USD Pricing & 4 Budget Scenarios
On 2027-01-01 ( generated_at: 2027-01-01T14:09:43+08:00 ), the catalog listed 200 total models : 98 LIVE ( available: true ) (52 video, 24 image, 20 language, 2 audio) and 102 PAUSED ( available: false ) . Checking available: true dynamically prevents hardcoded agents from calling paused queues.
Live Per-Second Official-Relay Video Lines ( available: true on 2027-01-01)
(Live flat-rate video lines— minimax-h3-8s $0.0662/req , minimax-h3-15s $0.0882/req , minimax-h3-30s $0.1323/req , seedance-2.6-flash-t $0.7721/req , happywan-prime-fixed $1.0589/req , wan3.0-fixed $1.2132/req , and seedance-2.6-t $1.8750/req —are also live, though per-second official-relay lines remain preferable for predictable queues.)
Live Image & TTS Companion Models : gpt-image-2.6 ( $0.0044/img ), seedream-5.5 ( $0.0264/img ), nano-banana-3 ( $0.0441/img ), Midjourney-v8.2 ( $0.0332/req ), seed-audio-1.5 ( $0.0066/s ), and seed-tts-3.0 ( $0.0662/1K chars ).
4 Python-Verified Agent Budget Tiers
Estimate custom clip combinations interactively in the AI Video API Cost Calculator .
5. Production Guards in src/client.ts , src/http.ts & src/ssrf.ts
Pre-flight pricing stops wrong-tier spend; server-side guards stop double-billing, poll crashes, and SSRF leaks.
At-Most-Once Billable POST & Polling State Machine ( src/client.ts )
Single-attempt POST, zero auto-retry : submitVideoTask sends one POST ( AbortSignal.timeout(90_000) ) and never auto-resubmits. With wait=false , it returns task_id immediately with "Do NOT re-submit blindly" so the agent moves to get_video_task . Note that src/client.ts in v0.3.1 relies on single-attempt POST plus idempotentHint: false rather than injecting an Idempotency-Key header itself; custom workflow wrappers calling REST directly (as shown in Section 3) can attach an optional Idempotency-Key as an extra safeguard.
429 / 409 backoff & unverified terminal halt : With wait=true ( pollIntervalSec def 10s , min 3s ; maxWaitSec def 900s ), HTTP 429 honors Retry-After (def 15s , floor 5s ) and HTTP 409 backs off by pollIntervalMs . Reaching status === "failed" (auto-refunded on lxmone.xyz ) or status === "unverified" halts polling immediately without re-submitting.
Seedance reference handling : Local stdio resolveImageInput reads local paths ( readFile ), accepts https:// URLs and data: URIs, and invokes ensureSeedancePromptTags to auto-inject @image1 bindings on Seedance 2.6 family prompts.
Remote Streamable HTTP & SSRF Defense ( src/http.ts & src/ssrf.ts )
Transport hardening ( src/http.ts ) : Exposes GET /health and stateless StreamableHTTPServerTransport on POST /mcp with a sliding-window rate limiter (default 60 RPM) and 2 MiB JSON body cap. Locks upstream via fixedBaseUrl (ignoring caller base_url ), disables local file reads and save_to_path , and verifies the API key ( verifyRemoteApiKey , 60s SHA-256 cache, max 500 entries) before any outbound DNS lookup.
IPv4/IPv6 BlockLists & DNS-rebinding defense ( src/ssrf.ts ) : Rejects non-HTTP(S) schemes, embedded URL credentials, and blocked hostnames ( localhost , .local , .internal , .home.arpa , metadata.google.internal , trailing-dot normalized). Separate IPv4 and IPv6 net.BlockList s block RFC1918, loopback, CGNAT/Alibaba IMDS ( 100.64.0.0/10 ), link-local/AWS-GCP-Azure IMDS ( 169.254.0.0/16 ), ::ffff:0:0/96 , NAT64 ( 64:ff9b::/96 ), ULA ( fc00::/7 ), Teredo, and 6to4.
Pinned IP lookup & zero-auth redirects : resolveAndValidatePublicHost checks every A/AAAA record, and requestSingleHop pins the validated IP via custom Node lookup to block DNS rebinding. External image fetches cap at 30 MB / 30s , reject non-image MIME types, follow 301 / 302 / 303 / 307 / 308 manually (max 3 hops, re-validating every target), and send zero Authorization headers .
6. Honest Trade-Offs: Choosing the Right Stack
Use fal.ai for low-latency Western GPU inference, corporate card invoicing, and Flux/LoRA fine-tuning ecosystems.
Use Replicate when deploying custom Cog Docker containers or private open-weight checkpoints.
Use OpenRouter when your agent only routes LLM text and code completions without async media generation.
Use lxmone.xyz + lxmone-mcp-server for one OpenAI-compatible API and zero-auth MCP pricing layer spanning live seedance-2.6-flash , seedance-2.6-g , wan3.0-video , kling-4.5-preview , pixverse-v7 , happywan , seedream-5.5 , gpt-image-2.6 , nano-banana-3 , seed-tts-3.0 , and seed-audio-1.5 —with pay-as-you-go on-chain USDT/USDC from $2 , no mainland KYC, credits that never expire, and automatic refunds on failed jobs.
Verification & Quick-Start Links
GitHub & MIT Skill : github.com/wyun100/lxmone-mcp-server ( npx -y lxmone-mcp-server · npx skills add wyun100/lxmone-mcp-server )
Official MCP Registry & Glama : io.github.wyun100/lxmone-mcp-server · glama.ai/mcp/servers/wyun100/lxmone-mcp-server
Live Pricing & Docs : lxmone.xyz/pricing · lxmone.xyz/status · AI Video API Cost Calculator · lxmone.xyz/docs/
Run These Workflows Yourself (Zero Local VRAM)
Pay-As-You-Go · No Monthly Fee · Credits Never Expire · Failed Jobs Auto-Refunded. Top up with on-chain USDT / USDC starting from $2. All MCP, ComfyUI & n8n integrations are MIT open-sourc

[truncated]

## Original Extract

Add zero-auth USD quotes, MCP Tool Annotations, and max-USD video budget guardrails to Claude Code, Cursor & Cline with lxmone-mcp-server v0.3.1.

AI Video & Multimodal MCP Engineering Cookbook All Guides MCP Server ComfyUI Nodes n8n Node Cost Calculator Models & USD Pricing RSS
2027-01-01 · 10 min read · 2203 words
Real-Time Zero-Auth USD Pricing & Video Budget Guardrails in Claude Code, Cursor & Cline (lxmone-mcp-server v0.3.1)
Real-Time Zero-Auth USD Pricing & Video Budget Guardrails in Claude Code, Cursor & Cline (lxmone-mcp-server v0.3.1)
Ask an autonomous coding agent in Claude Code, Cursor, or Cline to generate a 5-second product hero clip, and two expensive failures happen fast. First, without live price awareness, the agent skips a $0.2430 5s 720p seedance-2.6-flash draft ( 5 x $0.0486/s ) and submits a 10s 4K seedance-2.6-g render at $6.6180 ( 10 x $0.6618/s )—a 27.23x single-clip spend spike , or 34.49x ( $8.3820 ) with a reference video at $0.8382/s . Second, when a GPU render exceeds a 60-second client timeout, a naive retry loop re-submits POST /v1/videos and bills the same prompt twice before an MP4 hits disk.
Disclosure: I maintain lxmone.xyz and lxmone-mcp-server . Every tool signature, MCP Tool Annotation, SSRF rule, npm weekly download figure, and live USD rate below was verified against wyun100/lxmone-mcp-server@0.3.1 and GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en on 2027-01-01.
lxmone-mcp-server@0.3.1 (MIT, active in the Official MCP Registry as io.github.wyun100/lxmone-mcp-server with server.json manifest v0.3.3 , listed on Glama ) separates zero-auth price discovery from billable execution at the protocol layer. From 2026-12-24 to 2026-12-30, lxmone-mcp-server logged 727 weekly npm downloads ( 1,257 over 30 days) alongside 1,317 weekly downloads for n8n-nodes-lxmone .
1. Client Configs: Zero-Auth Discovery First, Paid Renders on Opt-In
In lxmone-mcp-server@0.3.1 , three read-only discovery and pricing tools run with no LXMONE_API_KEY . Connect the server, inspect live availability and USD/s quotes across all 98 currently active models, and add an API key only when you are ready to generate.
Local stdio ( mcp.json for Claude Desktop, Cursor, Windsurf, Cline)
Omit "env" completely for zero-auth model discovery and USD quotes; add LXMONE_API_KEY when unlocking generation and authenticated polling:
{
"mcpServers": {
"lxmone": {
"command": "npx",
"args": ["-y", "lxmone-mcp-server"],
"env": {
"LXMONE_API_KEY": "sk-your-key-from-lxmone-xyz"
}
}
}
}
Hosted Streamable HTTP ( .cursor/mcp.json , Zero Local Install)
To avoid spawning local npx processes and enforce server-side origin pinning, point your client to https://lxmone.xyz/mcp :
{
"mcpServers": {
"lxmone": {
"url": "https://lxmone.xyz/mcp",
"headers": {
"Authorization": "Bearer sk-your-key-from-lxmone-xyz"
}
}
}
}
Claude Code CLI & Companion MIT Agent Skill
# Local stdio (fresh catalog reads per query)
claude mcp add lxmone -e LXMONE_API_KEY=sk-your-key-from-lxmone-xyz -- npx -y lxmone-mcp-server
# Hosted Streamable HTTP (zero local Node process)
claude mcp add --transport http lxmone https://lxmone.xyz/mcp --header "Authorization: Bearer sk-your-key-from-lxmone-xyz"
The repo also ships a companion MIT Agent Skill ( skills/lxmone-multimodal/SKILL.md ) with a zero-dependency Node CLI ( skills/lxmone-multimodal/scripts/lxmone_cli.mjs ), installable via npx skills add wyun100/lxmone-mcp-server and submitted to VoltAgent/claude-code-skills#1936 .
2. The 9 MCP Tools & Tool Annotations ( src/server.ts )
In src/server.ts , every tool declares standard MCP Tool Annotations ( readOnlyHint , destructiveHint , idempotentHint , openWorldHint ) so Claude Code, Cursor, and Cline auto-approve read-only USD lookups while requiring human sign-off—and suppressing automatic retries—on billable generation calls.
Under the hood in src/client.ts :
fetchModelCatalog queries GET /api/v1/docs/model-catalog (filtering available === true , falling back to embedded FALLBACK_MODELS only during an upstream outage), while fetchModelPricing hits GET /api/v1/model-plaza . Both share CATALOG_CACHE_TTL_MS = 60_000 (60s TTL in remote HTTP mode; stdio passes forceRefresh = !isRemote for fresh reads) and an 8,000ms abort timeout.
Marking all four billable tools idempotentHint: false signals MCP hosts never to replay a timed-out render, while get_video_task and get_audio_task stay readOnlyHint: true, idempotentHint: true for safe polling.
3. Zero-Auth Pre-Flight USD Budget Gate (Python 3)
For CI pipelines and autonomous scripts that need a hard numeric ceiling in code, query GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en with zero credentials. The zero-dependency script below verifies available is True , reads pricing_usd.video_tiers_usd , calculates exact 4-decimal USD cost, and raises BudgetExceededError before any POST /v1/videos request leaves your host:
import json
import os
import urllib.request
import uuid
CATALOG_URL = "https://lxmone.xyz/api/v1/docs/model-catalog?lang=en"
VIDEOS_URL = "https://lxmone.xyz/v1/videos"
class BudgetExceededError(RuntimeError):
"""Raised when a live catalog quote exceeds the hard USD cap."""
def fetch_live_video_quote(
model_name: str,
resolution: str,
seconds: int,
has_ref_video: bool = False,
) -> dict:
req = urllib.request.Request(
CATALOG_URL,
headers={"Accept": "application/json", "User-Agent": "lxmone-budget-gate/1.0"},
)
with urllib.request.urlopen(req, timeout=8) as resp:
models = json.loads(resp.read().decode("utf-8"))["data"]["models"]
entry = next((m for m in models if m.get("name") == model_name), None)
if entry is None:
raise ValueError(f"Model not found in live catalog: {model_name}")
if not entry.get("available", False):
raise RuntimeError(f"Model currently paused (available=false): {model_name}")
tiers = entry.get("pricing_usd", {}).get("video_tiers_usd", [])
target = f"{resolution} (with ref video)" if has_ref_video else resolution
tier = next((t for t in tiers if t.get("resolution") == target), None)
if tier is None and has_ref_video:
tier = next((t for t in tiers if t.get("resolution") == resolution), None)
if tier is None:
raise ValueError(f"Tier {target!r} unavailable for {model_name}")
rate = float(tier["price_usd"])
return {
"model": model_name,
"resolution": tier["resolution"],
"seconds": seconds,
"rate_per_sec_usd": rate,
"estimated_usd": round(rate * seconds, 4),
}
def submit_video_with_cap(
model_name: str,
prompt: str,
resolution: str,
seconds: int,
max_usd: float,
has_ref_video: bool = False,
) -> dict:
quote = fetch_live_video_quote(model_name, resolution, seconds, has_ref_video)
if quote["estimated_usd"] > max_usd:
raise BudgetExceededError(
f"Blocked {model_name} ({quote['resolution']}, {seconds}s): "
f"${quote['estimated_usd']:.4f} > cap ${max_usd:.4f}"
)
payload = json.dumps(
{"model": model_name, "prompt": prompt, "resolution": resolution, "seconds"
[truncated]
4. Verified 2027-01-01 Live USD Pricing & 4 Budget Scenarios
On 2027-01-01 ( generated_at: 2027-01-01T14:09:43+08:00 ), the catalog listed 200 total models : 98 LIVE ( available: true ) (52 video, 24 image, 20 language, 2 audio) and 102 PAUSED ( available: false ) . Checking available: true dynamically prevents hardcoded agents from calling paused queues.
Live Per-Second Official-Relay Video Lines ( available: true on 2027-01-01)
(Live flat-rate video lines— minimax-h3-8s $0.0662/req , minimax-h3-15s $0.0882/req , minimax-h3-30s $0.1323/req , seedance-2.6-flash-t $0.7721/req , happywan-prime-fixed $1.0589/req , wan3.0-fixed $1.2132/req , and seedance-2.6-t $1.8750/req —are also live, though per-second official-relay lines remain preferable for predictable queues.)
Live Image & TTS Companion Models : gpt-image-2.6 ( $0.0044/img ), seedream-5.5 ( $0.0264/img ), nano-banana-3 ( $0.0441/img ), Midjourney-v8.2 ( $0.0332/req ), seed-audio-1.5 ( $0.0066/s ), and seed-tts-3.0 ( $0.0662/1K chars ).
4 Python-Verified Agent Budget Tiers
Estimate custom clip combinations interactively in the AI Video API Cost Calculator .
5. Production Guards in src/client.ts , src/http.ts & src/ssrf.ts
Pre-flight pricing stops wrong-tier spend; server-side guards stop double-billing, poll crashes, and SSRF leaks.
At-Most-Once Billable POST & Polling State Machine ( src/client.ts )
Single-attempt POST, zero auto-retry : submitVideoTask sends one POST ( AbortSignal.timeout(90_000) ) and never auto-resubmits. With wait=false , it returns task_id immediately with "Do NOT re-submit blindly" so the agent moves to get_video_task . Note that src/client.ts in v0.3.1 relies on single-attempt POST plus idempotentHint: false rather than injecting an Idempotency-Key header itself; custom workflow wrappers calling REST directly (as shown in Section 3) can attach an optional Idempotency-Key as an extra safeguard.
429 / 409 backoff & unverified terminal halt : With wait=true ( pollIntervalSec def 10s , min 3s ; maxWaitSec def 900s ), HTTP 429 honors Retry-After (def 15s , floor 5s ) and HTTP 409 backs off by pollIntervalMs . Reaching status === "failed" (auto-refunded on lxmone.xyz ) or status === "unverified" halts polling immediately without re-submitting.
Seedance reference handling : Local stdio resolveImageInput reads local paths ( readFile ), accepts https:// URLs and data: URIs, and invokes ensureSeedancePromptTags to auto-inject @image1 bindings on Seedance 2.6 family prompts.
Remote Streamable HTTP & SSRF Defense ( src/http.ts & src/ssrf.ts )
Transport hardening ( src/http.ts ) : Exposes GET /health and stateless StreamableHTTPServerTransport on POST /mcp with a sliding-window rate limiter (default 60 RPM) and 2 MiB JSON body cap. Locks upstream via fixedBaseUrl (ignoring caller base_url ), disables local file reads and save_to_path , and verifies the API key ( verifyRemoteApiKey , 60s SHA-256 cache, max 500 entries) before any outbound DNS lookup.
IPv4/IPv6 BlockLists & DNS-rebinding defense ( src/ssrf.ts ) : Rejects non-HTTP(S) schemes, embedded URL credentials, and blocked hostnames ( localhost , .local , .internal , .home.arpa , metadata.google.internal , trailing-dot normalized). Separate IPv4 and IPv6 net.BlockList s block RFC1918, loopback, CGNAT/Alibaba IMDS ( 100.64.0.0/10 ), link-local/AWS-GCP-Azure IMDS ( 169.254.0.0/16 ), ::ffff:0:0/96 , NAT64 ( 64:ff9b::/96 ), ULA ( fc00::/7 ), Teredo, and 6to4.
Pinned IP lookup & zero-auth redirects : resolveAndValidatePublicHost checks every A/AAAA record, and requestSingleHop pins the validated IP via custom Node lookup to block DNS rebinding. External image fetches cap at 30 MB / 30s , reject non-image MIME types, follow 301 / 302 / 303 / 307 / 308 manually (max 3 hops, re-validating every target), and send zero Authorization headers .
6. Honest Trade-Offs: Choosing the Right Stack
Use fal.ai for low-latency Western GPU inference, corporate card invoicing, and Flux/LoRA fine-tuning ecosystems.
Use Replicate when deploying custom Cog Docker containers or private open-weight checkpoints.
Use OpenRouter when your agent only routes LLM text and code completions without async media generation.
Use lxmone.xyz + lxmone-mcp-server for one OpenAI-compatible API and zero-auth MCP pricing layer spanning live seedance-2.6-flash , seedance-2.6-g , wan3.0-video , kling-4.5-preview , pixverse-v7 , happywan , seedream-5.5 , gpt-image-2.6 , nano-banana-3 , seed-tts-3.0 , and seed-audio-1.5 —with pay-as-you-go on-chain USDT/USDC from $2 , no mainland KYC, credits that never expire, and automatic refunds on failed jobs.
Verification & Quick-Start Links
GitHub & MIT Skill : github.com/wyun100/lxmone-mcp-server ( npx -y lxmone-mcp-server · npx skills add wyun100/lxmone-mcp-server )
Official MCP Registry & Glama : io.github.wyun100/lxmone-mcp-server · glama.ai/mcp/servers/wyun100/lxmone-mcp-server
Live Pricing & Docs : lxmone.xyz/pricing · lxmone.xyz/status · AI Video API Cost Calculator · lxmone.xyz/docs/
Run These Workflows Yourself (Zero Local VRAM)
Pay-As-You-Go · No Monthly Fee · Credits Never Expire · Failed Jobs Auto-Refunded. Top up with on-chain USDT / USDC starting from $2. All MCP, ComfyUI & n8n integrations are MIT open-sourc

[truncated]
