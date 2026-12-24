---
source: "https://github.com/dominikbraun/antitype"
hn_url: "https://news.ycombinator.com/item?id=51043912"
title: "Create an AI clone of yourself that uses your computer and answers video calls"
article_title: "GitHub - dominikbraun/antitype: Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls. · GitHub"
image: "https://opengraph.githubassets.com/8465b516bfc49d0436f5de51f7b8d5bfb556cd273963532911c9202aff1b2aab/dominikbraun/antitype"
author: "EspressoGPT"
captured_at: "2026-12-24T23:56:35Z"
capture_tool: "hn-digest"
hn_id: 51043912
score: 1
comments: 2
posted_at: "2026-12-24T23:01:09Z"
tags:
  - hacker-news
---

# Create an AI clone of yourself that uses your computer and answers video calls

- HN: [51043912](https://news.ycombinator.com/item?id=51043912)
- Source: [github.com](https://github.com/dominikbraun/antitype)
- Score: 1
- Comments: 2
- Posted: 2026-12-24T23:01:09Z

## Translation

Title: Create an AI clone of yourself that uses your computer and answers video calls
Article title: GitHub - dominikbraun/antitype: Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls. · GitHub
Description: Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls. - dominikbraun/antitype

Article text:
GitHub - dominikbraun/antitype: Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls. · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
dominikbraun
antitype Public Notifications You must be signed in to change notification settings
Star 237 ( 237 ) You must be signed in to star a repository
Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls.
Readme Apache-2.0 license Activity Stars
48 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
41 Commits 41 Commits Folders and files
antitype antitype spikes spikes tests tests web web .env.example .env.example .gitignore .gitignore .python-version .python-version LICENSE LICENSE README.md README.md antitype.toml antitype.toml pyproject.toml pyproject.toml uv.lock uv.lock View all files Repository files navigation
A live AI clone with your face, voice, and computer.
Spawn a clone of yourself, give it a task to work on, hand over your computer, and call it from your phone.
Live avatar: Antitype uploads a single photo of you to Anam for the live clone video stream
Local voice: Qwen3-TTS runs as a local model on Apple Silicon MLX with your voice
Computer use: The clone uses your mouse and keyboard asynchronously and autonomously
Video calls: Start a video call with the clone from your phone or computer via LiveKit
Brain and eyes: Use Sonnet 5.5 via the Claude API to track tasks and inspect the computer screen
Safety and privacy: Antitype has a kill switch, configrable blocked apps, and token authentication
Currently available for macOS.
macOS on Apple Silicon + uv (Python 3.12 auto-managed by uv )
API keys for LiveKit Cloud , Anam , and Anthropic
Optional, for the snap-avatar command: ffmpeg ( brew install ffmpeg )
For desktop control & kill-switch: enable your Terminal in System Settings → Privacy & Security under Screen & System Audio Recording , Accessibility , and Input Monitoring
# 1. Install all dependencies (Python 3.12 + voice + LiveKit/Anam/Anthropic + macOS Quartz)
uv sync
# 2. Configure credentials
#
# Fill in LIVEKIT_URL, LIVEKIT_API_KEY, LIVEKIT_API_SECRET, ANTHROPIC_API_KEY, ANAM_API_KEY
# Optionally set [avatar].avatar_id in antitype.toml (or ANAM_AVATAR_ID in .env)
cp .env.example .env
# 3. Add an 8-12s mono 24 kHz declarative voice sample + exact literal transcript:
# data/voice_ref.wav and data/voice_ref.txt
# 4. Pre-download local MLX voice/STT models + Silero VAD
uv run antitype prefetch
# 5. Verify setup, audio format, model cache & macOS permissions
uv run antitype onboard
# 6. Optional: Snap a live webcam photo to create a custom Anam avatar on the fly
uv run antitype snap-avatar --list-cameras
uv run antitype snap-avatar --camera 0
# 7. Benchmark local voice cloning
uv run antitype test-voice
# 8. Spawn the full clone
uv run antitype spawn --task " Open TextEdit and draft a short coffee-break summary "
Interactive Mac & iPhone Setup
Interactive Mac Browser ( /stage?mic=1 ): Open http://127.0.0.1:8787/stage?k=<token>&mic=1 on your Mac to watch the avatar/HUD and talk in one tab using the Talk (M) pill (or press M ), with no HTTPS tunnel required.
iPhone Safari ( /phone ): iOS Safari requires HTTPS for getUserMedia() . Expose port 8787 privately to your own devices with tailscale serve https / http://127.0.0.1:8787 (recommended), or use cloudflared tunnel --url http://127.0.0.1:8787 (keep the ?k=<token> URL private and stop the tunnel after your session). Open <https-url>/phone?k=<token> and tap Call Clone .
Other LiveKit Clients: Any non-agent participant that publishes microphone audio to the active LiveKit room (such as LiveKit Agents Playground or LiveKit SIP) is automatically linked as the active voice caller.
/api/token requires the per-session bearer/query token ( ?k=<token> or ANTITYPE_WEB_TOKEN ) and is locked to the active LiveKit room. Never share tunnel URLs with ?k= publicly while desktop control is enabled.
Press Cmd+Shift+Esc anywhere on macOS to immediately halt all desktop input (runs on an independent Quartz OS thread outside asyncio ).
Apps listed in [safety].blocked_apps in antitype.toml (e.g. 1Password , Keychain Access ) are refused automatically for both desktop input and screen capture.
Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls.
Readme Apache-2.0 license Activity Stars
48 forks Report repository Contributors
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls. - dominikbraun/antitype

GitHub - dominikbraun/antitype: Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls. · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
dominikbraun
antitype Public Notifications You must be signed in to change notification settings
Star 237 ( 237 ) You must be signed in to star a repository
Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls.
Readme Apache-2.0 license Activity Stars
48 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
41 Commits 41 Commits Folders and files
antitype antitype spikes spikes tests tests web web .env.example .env.example .gitignore .gitignore .python-version .python-version LICENSE LICENSE README.md README.md antitype.toml antitype.toml pyproject.toml pyproject.toml uv.lock uv.lock View all files Repository files navigation
A live AI clone with your face, voice, and computer.
Spawn a clone of yourself, give it a task to work on, hand over your computer, and call it from your phone.
Live avatar: Antitype uploads a single photo of you to Anam for the live clone video stream
Local voice: Qwen3-TTS runs as a local model on Apple Silicon MLX with your voice
Computer use: The clone uses your mouse and keyboard asynchronously and autonomously
Video calls: Start a video call with the clone from your phone or computer via LiveKit
Brain and eyes: Use Sonnet 5.5 via the Claude API to track tasks and inspect the computer screen
Safety and privacy: Antitype has a kill switch, configrable blocked apps, and token authentication
Currently available for macOS.
macOS on Apple Silicon + uv (Python 3.12 auto-managed by uv )
API keys for LiveKit Cloud , Anam , and Anthropic
Optional, for the snap-avatar command: ffmpeg ( brew install ffmpeg )
For desktop control & kill-switch: enable your Terminal in System Settings → Privacy & Security under Screen & System Audio Recording , Accessibility , and Input Monitoring
# 1. Install all dependencies (Python 3.12 + voice + LiveKit/Anam/Anthropic + macOS Quartz)
uv sync
# 2. Configure credentials
#
# Fill in LIVEKIT_URL, LIVEKIT_API_KEY, LIVEKIT_API_SECRET, ANTHROPIC_API_KEY, ANAM_API_KEY
# Optionally set [avatar].avatar_id in antitype.toml (or ANAM_AVATAR_ID in .env)
cp .env.example .env
# 3. Add an 8-12s mono 24 kHz declarative voice sample + exact literal transcript:
# data/voice_ref.wav and data/voice_ref.txt
# 4. Pre-download local MLX voice/STT models + Silero VAD
uv run antitype prefetch
# 5. Verify setup, audio format, model cache & macOS permissions
uv run antitype onboard
# 6. Optional: Snap a live webcam photo to create a custom Anam avatar on the fly
uv run antitype snap-avatar --list-cameras
uv run antitype snap-avatar --camera 0
# 7. Benchmark local voice cloning
uv run antitype test-voice
# 8. Spawn the full clone
uv run antitype spawn --task " Open TextEdit and draft a short coffee-break summary "
Interactive Mac & iPhone Setup
Interactive Mac Browser ( /stage?mic=1 ): Open http://127.0.0.1:8787/stage?k=<token>&mic=1 on your Mac to watch the avatar/HUD and talk in one tab using the Talk (M) pill (or press M ), with no HTTPS tunnel required.
iPhone Safari ( /phone ): iOS Safari requires HTTPS for getUserMedia() . Expose port 8787 privately to your own devices with tailscale serve https / http://127.0.0.1:8787 (recommended), or use cloudflared tunnel --url http://127.0.0.1:8787 (keep the ?k=<token> URL private and stop the tunnel after your session). Open <https-url>/phone?k=<token> and tap Call Clone .
Other LiveKit Clients: Any non-agent participant that publishes microphone audio to the active LiveKit room (such as LiveKit Agents Playground or LiveKit SIP) is automatically linked as the active voice caller.
/api/token requires the per-session bearer/query token ( ?k=<token> or ANTITYPE_WEB_TOKEN ) and is locked to the active LiveKit room. Never share tunnel URLs with ?k= publicly while desktop control is enabled.
Press Cmd+Shift+Esc anywhere on macOS to immediately halt all desktop input (runs on an independent Quartz OS thread outside asyncio ).
Apps listed in [safety].blocked_apps in antitype.toml (e.g. 1Password , Keychain Access ) are refused automatically for both desktop input and screen capture.
Spawn a live AI clone of yourself that looks and sounds like you, uses your computer, and answers video calls.
Readme Apache-2.0 license Activity Stars
48 forks Report repository Contributors
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
