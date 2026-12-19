---
source: "https://github.com/elreco/opendive"
hn_url: "https://news.ycombinator.com/item?id=50963623"
title: "Show HN: The Open Source Alternative for Open AI Skydive Powered by Cua Driver"
article_title: "GitHub - elreco/opendive: Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver. · GitHub"
image: "https://repository-images.githubusercontent.com/1499141434/4d7efd3c-8c84-4fb4-bfe2-785ebcd86b99"
author: "elreco"
captured_at: "2026-12-19T10:28:54Z"
capture_tool: "hn-digest"
hn_id: 50963623
score: 1
comments: 0
posted_at: "2026-12-19T10:23:48Z"
tags:
  - hacker-news
---

# Show HN: The Open Source Alternative for Open AI Skydive Powered by Cua Driver

- HN: [50963623](https://news.ycombinator.com/item?id=50963623)
- Source: [github.com](https://github.com/elreco/opendive)
- Score: 1
- Comments: 0
- Posted: 2026-12-19T10:23:48Z

## Translation

Title: Show HN: The Open Source Alternative for Open AI Skydive Powered by Cua Driver
Article title: GitHub - elreco/opendive: Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver. · GitHub
Description: Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver. - elreco/opendive

Article text:
GitHub - elreco/opendive: Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver. · GitHub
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
elreco
opendive Public Notifications You must be signed in to change notification settings
Star 71 ( 71 ) You must be signed in to star a repository
Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver.
elreco.github.io/opendive/ Topics
Readme MIT license Code of conduct
Security policy Activity Stars
10 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
202 Commits 202 Commits Folders and files
.github .github app app assets assets bin bin demo demo docs docs packaging packaging scripts scripts site site test test .editorconfig .editorconfig .gitattributes .gitattributes .gitignore .gitignore .npmrc .npmrc .prettierignore .prettierignore CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md package-lock.json package-lock.json package.json package.json View all files Repository files navigation
OpenDive · AI desktop control by voice or text
OpenDive is a free, open-source desktop agent for Windows, macOS and Linux . Ask it to work across the apps you already use. It can read a window, click a control, move between apps and type a reply. Simple commands run locally. For longer tasks, connect ChatGPT through Codex, talk to Gemini Live or run Ollama and Whisper offline .
Download OpenDive · Quick start · Français · 74 languages · Changelog
Help build an open-source alternative to OpenAI Skydive. Can you help an agent tell when a task is really finished? We welcome JavaScript tests, accessibility fixes and reports from macOS and Linux. You can start without an API key.
Watch a real Windows test (21s) · Help verify saves in Electron
Good first issues · Help wanted · Roadmap · Meet the community
“Find the studio gear that arrived this week. Add it to my expenses and draft a reimbursement email. Leave it in Drafts.”
Watch the 28-second walkthrough · Illustrated with sample orders and an unsent email.
Desktop
Installation
Windows
x64 or ARM64. GitHub installers are unsigned. The Microsoft Store updates separately and may have an earlier version.
macOS
Apple silicon or Intel. Ad hoc signed, without Apple notarization. Check microphone, screen recording and accessibility permissions.
Linux
x64 or ARM64. Install the desktop tools for your session and check the Wayland notes.
SHA-256 checksums and packages · Source ZIP · Setup guides
Already use ChatGPT? Connect your account in Settings → Connection → ChatGPT subscription · Codex . You need Codex CLI and a plan with Codex access. No API key is required. Your plan’s Codex usage limits apply.
Try the bar. Choose Skip for now , enter label Hello and press Enter. Try open downloads . Both work without an account.
Choose a connection for a request like “Where is the export button?” Open Settings → Connection , select a model and check Permissions before speaking.
Preview an action. Turn on Settings → Preferences → Simulate actions and ask for a change. OpenDive shows the first group of proposed actions without executing them. Turn simulation off to run a task.
Use the local MCP server with a stdio client. Each screen image and desktop action requires a separate approval. This feature is available from source and in builds that include the launcher.
While you work
What happens
Background work
In Settings → Preferences, choose Find background windows and select an open window on any display. Review each proposed call. OpenDive stops if the app cannot accept background input. Supported connections and limits
Action review
Review predictable steps together in a native Cua sequence . With local Whisper, you can optionally answer routine prompts by voice. Review settings and limits
Change request
Edit a running request or interrupt by voice. OpenDive stops pending work and includes the prior goal and action types in the next request. Completed actions stay in place.
A window changes
Before sending input, OpenDive can wait for focus to settle or ask the model to look again. It drops stale coordinates. An uncertain click or changed text field can still stop the task.
An app name is approximate
OpenDive asks you to confirm a unique inferred match. If several apps fit, use a more specific name.
Session activity
Inspect up to 50 recent requests in Preferences. Check steps, durations and any usage or costs returned by the provider. Clear the list or quit to discard it.
Model picker · Custom connection · Languages · Suggestion · Vercel
In Settings → Connection , start with the suggested models. You can save a separate preference note for each provider in Settings → Preferences . All compatible expands a long list and keeps your selection when you collapse it. Suggestions use provider capabilities and your saved choice. They are not speed benchmarks. Voice input means the model can receive speech. It does not imply continuous video or spoken replies.
Live screen can keep sending images when the microphone is muted. Snapshots sends images with requests and actions. Use Stop to end a session. Simulation can still send data to a provider. Set Speak replies and the voice in Connection . Speech recognition and spoken replies are separate choices.
Both models ran the same ten tasks in simulated Windows apps. Each task required two correct clicks and a fresh confirmation code.
Explore each result · 50-task benchmark · Recovery and form tests · Test a model on a changing screen
Try open Firefox , scroll down or press space . Built-in commands can act immediately without calling a model. Both command and model paths use Cua Driver for standard app launches and desktop input. Experimental niri and Sway support handles scrolling separately.
Both demos use scripted scenes . For timing data, see the historical replays and engineering notes .
OpenDive is an independent open-source alternative to OpenAI Skydive . You choose the model, speech engine and sharing mode. The online and offline options have different capabilities and response times.
Measure latency on your setup · Test data
Is it free? The app and built-in commands are free. Hosted models, voice services and subscriptions may cost money. A missing cost in Session activity means the provider may have omitted it.
Can I interrupt it? Use Stop in the bar or tray. To approve a reviewed action, check the target and choose Allow once . About action review .
Can I use the keyboard? Type directly in the bar. While it has focus, press Ctrl+D or ⌘D to start voice input or toggle the microphone. The chevron reduces the bar. Click its label to expand it.
Use Node.js 24 and npm. On macOS, install the Xcode command line tools with a macOS 14 or newer SDK. On Linux, follow the desktop setup first.
git clone https://github.com/elreco/opendive.git
cd opendive
npm ci
npm run driver
npm start
Run npm run check for the project checks and npm run smoke for the Electron smoke test.
Thanks to everyone who contributes code , reports issues and tests releases on different desktops. Join the discussion or share a reproducible bug . Use dummy data and remove personal information from screenshots and logs.
OpenDive builds on Opensky . The original measurements, benchmark inputs and engineering article come from that project. OpenDive's illustrated demos use fictional data. Recording credits .
MIT . Third-party software, model weights, media and hosted services have their own terms.
Copyright 2026 Saad Kamal and Opensky contributors.
Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver.
elreco.github.io/opendive/ Topics
Readme MIT license Code of conduct
Security policy Activity Stars
10 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver. - elreco/opendive

GitHub - elreco/opendive: Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver. · GitHub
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
elreco
opendive Public Notifications You must be signed in to change notification settings
Star 71 ( 71 ) You must be signed in to star a repository
Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver.
elreco.github.io/opendive/ Topics
Readme MIT license Code of conduct
Security policy Activity Stars
10 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
202 Commits 202 Commits Folders and files
.github .github app app assets assets bin bin demo demo docs docs packaging packaging scripts scripts site site test test .editorconfig .editorconfig .gitattributes .gitattributes .gitignore .gitignore .npmrc .npmrc .prettierignore .prettierignore CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md package-lock.json package-lock.json package.json package.json View all files Repository files navigation
OpenDive · AI desktop control by voice or text
OpenDive is a free, open-source desktop agent for Windows, macOS and Linux . Ask it to work across the apps you already use. It can read a window, click a control, move between apps and type a reply. Simple commands run locally. For longer tasks, connect ChatGPT through Codex, talk to Gemini Live or run Ollama and Whisper offline .
Download OpenDive · Quick start · Français · 74 languages · Changelog
Help build an open-source alternative to OpenAI Skydive. Can you help an agent tell when a task is really finished? We welcome JavaScript tests, accessibility fixes and reports from macOS and Linux. You can start without an API key.
Watch a real Windows test (21s) · Help verify saves in Electron
Good first issues · Help wanted · Roadmap · Meet the community
“Find the studio gear that arrived this week. Add it to my expenses and draft a reimbursement email. Leave it in Drafts.”
Watch the 28-second walkthrough · Illustrated with sample orders and an unsent email.
Desktop
Installation
Windows
x64 or ARM64. GitHub installers are unsigned. The Microsoft Store updates separately and may have an earlier version.
macOS
Apple silicon or Intel. Ad hoc signed, without Apple notarization. Check microphone, screen recording and accessibility permissions.
Linux
x64 or ARM64. Install the desktop tools for your session and check the Wayland notes.
SHA-256 checksums and packages · Source ZIP · Setup guides
Already use ChatGPT? Connect your account in Settings → Connection → ChatGPT subscription · Codex . You need Codex CLI and a plan with Codex access. No API key is required. Your plan’s Codex usage limits apply.
Try the bar. Choose Skip for now , enter label Hello and press Enter. Try open downloads . Both work without an account.
Choose a connection for a request like “Where is the export button?” Open Settings → Connection , select a model and check Permissions before speaking.
Preview an action. Turn on Settings → Preferences → Simulate actions and ask for a change. OpenDive shows the first group of proposed actions without executing them. Turn simulation off to run a task.
Use the local MCP server with a stdio client. Each screen image and desktop action requires a separate approval. This feature is available from source and in builds that include the launcher.
While you work
What happens
Background work
In Settings → Preferences, choose Find background windows and select an open window on any display. Review each proposed call. OpenDive stops if the app cannot accept background input. Supported connections and limits
Action review
Review predictable steps together in a native Cua sequence . With local Whisper, you can optionally answer routine prompts by voice. Review settings and limits
Change request
Edit a running request or interrupt by voice. OpenDive stops pending work and includes the prior goal and action types in the next request. Completed actions stay in place.
A window changes
Before sending input, OpenDive can wait for focus to settle or ask the model to look again. It drops stale coordinates. An uncertain click or changed text field can still stop the task.
An app name is approximate
OpenDive asks you to confirm a unique inferred match. If several apps fit, use a more specific name.
Session activity
Inspect up to 50 recent requests in Preferences. Check steps, durations and any usage or costs returned by the provider. Clear the list or quit to discard it.
Model picker · Custom connection · Languages · Suggestion · Vercel
In Settings → Connection , start with the suggested models. You can save a separate preference note for each provider in Settings → Preferences . All compatible expands a long list and keeps your selection when you collapse it. Suggestions use provider capabilities and your saved choice. They are not speed benchmarks. Voice input means the model can receive speech. It does not imply continuous video or spoken replies.
Live screen can keep sending images when the microphone is muted. Snapshots sends images with requests and actions. Use Stop to end a session. Simulation can still send data to a provider. Set Speak replies and the voice in Connection . Speech recognition and spoken replies are separate choices.
Both models ran the same ten tasks in simulated Windows apps. Each task required two correct clicks and a fresh confirmation code.
Explore each result · 50-task benchmark · Recovery and form tests · Test a model on a changing screen
Try open Firefox , scroll down or press space . Built-in commands can act immediately without calling a model. Both command and model paths use Cua Driver for standard app launches and desktop input. Experimental niri and Sway support handles scrolling separately.
Both demos use scripted scenes . For timing data, see the historical replays and engineering notes .
OpenDive is an independent open-source alternative to OpenAI Skydive . You choose the model, speech engine and sharing mode. The online and offline options have different capabilities and response times.
Measure latency on your setup · Test data
Is it free? The app and built-in commands are free. Hosted models, voice services and subscriptions may cost money. A missing cost in Session activity means the provider may have omitted it.
Can I interrupt it? Use Stop in the bar or tray. To approve a reviewed action, check the target and choose Allow once . About action review .
Can I use the keyboard? Type directly in the bar. While it has focus, press Ctrl+D or ⌘D to start voice input or toggle the microphone. The chevron reduces the bar. Click its label to expand it.
Use Node.js 24 and npm. On macOS, install the Xcode command line tools with a macOS 14 or newer SDK. On Linux, follow the desktop setup first.
git clone https://github.com/elreco/opendive.git
cd opendive
npm ci
npm run driver
npm start
Run npm run check for the project checks and npm run smoke for the Electron smoke test.
Thanks to everyone who contributes code , reports issues and tests releases on different desktops. Join the discussion or share a reproducible bug . Use dummy data and remove personal information from screenshots and logs.
OpenDive builds on Opensky . The original measurements, benchmark inputs and engineering article come from that project. OpenDive's illustrated demos use fictional data. Recording credits .
MIT . Third-party software, model weights, media and hosted services have their own terms.
Copyright 2026 Saad Kamal and Opensky contributors.
Open source alternative to OpenAI Skydive. Control Windows, macOS and Linux apps by voice or text with ChatGPT, Gemini Live or local models. Powered by Cua Driver.
elreco.github.io/opendive/ Topics
Readme MIT license Code of conduct
Security policy Activity Stars
10 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
