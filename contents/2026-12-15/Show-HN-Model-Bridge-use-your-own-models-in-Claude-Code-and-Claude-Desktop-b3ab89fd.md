---
source: "https://github.com/vahapogut/claude-add-model"
hn_url: "https://news.ycombinator.com/item?id=50904271"
title: "Show HN: Model Bridge – use your own models in Claude Code and Claude Desktop"
article_title: "GitHub - vahapogut/claude-add-model: Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows\n[truncated]"
image: "https://opengraph.githubassets.com/6577078b2081f5b64db8f58c879aabfca7b6d8402d8c58dddf6de05f61a4257f/vahapogut/claude-add-model"
author: "vahapogut"
captured_at: "2026-12-15T13:11:54Z"
capture_tool: "hn-digest"
hn_id: 50904271
score: 1
comments: 0
posted_at: "2026-12-15T12:59:32Z"
tags:
  - hacker-news
---

# Show HN: Model Bridge – use your own models in Claude Code and Claude Desktop

- HN: [50904271](https://news.ycombinator.com/item?id=50904271)
- Source: [github.com](https://github.com/vahapogut/claude-add-model)
- Score: 1
- Comments: 0
- Posted: 2026-12-15T12:59:32Z

## Translation

Title: Show HN: Model Bridge – use your own models in Claude Code and Claude Desktop
Article title: GitHub - vahapogut/claude-add-model: Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows
[truncated]
Description: Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows, macOS, Linux. - vahapogut/claude-ad
[truncated]

Article text:
GitHub - vahapogut/claude-add-model: Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows, macOS, Linux. · GitHub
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
vahapogut
claude-add-model Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows, macOS, Linux.
Readme Apache-2.0 license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
26 Commits 26 Commits Folders and files
.github/ workflows .github/ workflows assets assets build build scripts scripts src src .gitignore .gitignore LICENSE LICENSE README.md README.md README_ar.md README_ar.md README_es.md README_es.md README_hi.md README_hi.md README_ru.md README_ru.md README_tr.md README_tr.md README_zh.md README_zh.md package-lock.json package-lock.json package.json package.json tsconfig.json tsconfig.json View all files Repository files navigation
Claude Desktop & Claude Code CLI Custom Model Enabler
Your providers. Your models. In Claude Desktop and Claude Code CLI.
A local gateway for Windows, macOS, and Linux that connects Claude's model pickers to hosted and local providers.
English · 简体中文 · Español · Türkçe · Русский · हिन्दी · العربية
Quick start ·
Quick links ·
Screenshots ·
References ·
Report an issue
Use your own providers and models from Claude Desktop's and Claude Code's model pickers . Model Bridge runs a gateway on your computer, translates Claude's requests to the API your provider speaks, and configures each client through its supported settings.
It uses Claude Desktop's official third-party inference setting and Claude Code's documented Anthropic-compatible gateway API and model discovery. Neither client is patched, repackaged, or modified.
It is the sister project of antigravity-add-model , which does the same job for Google Antigravity.
Get started
Configure and connect
Help and project
Installation
Add a provider
Translation limits
Screenshots
Connect Claude Desktop
Security
What you can do
Connect Claude Code
References
Provider presets
Desktop Code picker
Report an issue
One gateway, every provider
A single gateway serves all enabled providers. Models from Ollama, OpenRouter, Gemini, and the rest can appear in both Claude Desktop and Claude Code.
Model management
Add models by hand, or fetch the provider's list and tick the ones you want. Search, edit, duplicate, switch a model or a whole provider on and off, and set the name shown in the picker.
Connection test
Test sends one short request to the model and shows the answer or the provider's error.
Per-model limits
The Claude model it behaves like, the highest effort level, and whether a 1M-context variant is offered. An output token limit and a context window keep each request within what a smaller model accepts.
Images for models that cannot read them
Switch off Reads images for a model that cannot read images, and choose one of your models under Describe images with . Each image sent to it is then described by that model, and the description goes in its place. With no model chosen, a note says the image was left out, so the provider does not answer with an error.
Web search for your models
Claude Code's web search runs only on Anthropic's API. Choose one of your models whose provider can search (OpenAI with the Responses format, Anthropic, Google Gemini, or OpenRouter) under Search the web with , and Claude Code's searches run on it, with the pages it found as links. A model whose own provider can search does its own searches. Any other model answers that no search was done, instead of answering from memory.
Retries and fallbacks
Network errors, rate limits, and server errors are retried. If a model keeps failing before it starts answering, up to three fallback models are tried in order, across providers. A model that still fails is set aside for a minute, longer if it fails again, so its fallbacks answer without waiting for it.
Models for each Claude Code job
Choose which of your models Claude Code uses for new sessions, subagents, background tasks, and when something asks for s
[truncated]
The app screenshots show demo data and are produced by npm run e2e , which drives the real app against simulated providers. The Claude Desktop Code picker below is a live screenshot.
A model set aside after failing
Claude Code terminal and IDE setup
A model for each Claude Code job
Claude Desktop Code model picker
Verified on Windows with Claude Code v2.1.216 : the gateway model appeared in /model and completed a terminal request.
Claude Desktop: Chat + Code tab ──Anthropic Messages──▶ Model Bridge gateway ──▶ your provider
(model pickers) 127.0.0.1:4317 OpenAI / Gemini / Anthropic format
Claude Code CLI / IDE ──Anthropic Messages───────────▶ ▲
(More models)
You add providers and models in Model Bridge. Each model gets an internal route alias, such as qwen3-coder .
Model Bridge exports a configuration file that tells Claude Desktop to use a gateway on this computer. Because Desktop validates gateway IDs, it publishes a stable opaque claude-… compatibility ID and maps it to your internal route.
Claude Desktop imports the file and shows those models in its picker. Each request goes to the gateway, which sends it to the right provider in the right format and streams the answer back.
The Code tab in Claude Desktop uses the same third-party provider configuration as Desktop Chat: import the exported file, and its inferenceModels list supplies the available picker entries. Desktop rejects model IDs that do not look Anthropic-related, so Model Bridge exports stable opaque claude-… compatibility IDs and maps them to your real provider routes. For the separate Claude Code CLI and IDE, the app writes supported gateway settings to your user settings.json ; the CLI/IDE uses a separate Claude Code-compatible ID and maps requests back to your configured routes.
Download the package for your system from the latest release . Model Bridge builds packages for Windows x64, macOS (universal for Intel and Apple Silicon), and Linux x64. The macOS build is unsigned and not notarized, so Gatekeeper may ask you to approve it on first launch; automatic launch may not work reliably until the app is signed and notarized. Linux needs a working Secret Service keyring such as GNOME Keyring or KWallet to save provider keys securely; Model Bridge refuses to save keys when Electron reports its insecure basic_text fallback. The .deb includes libsecret-1-0 ; AppImage users must install it and a keyring themselves.
Model Bridge tells you in Settings when a newer release is out. To update, download the new package from the release page.
To run from source, install Git and Node.js 22 or newer, then run:
git clone https://github.com/vahapogut/claude-add-model.git
cd claude-add-model
npm ci
npm run dev
Build packages on the matching operating system:
The CI workflow builds these packages on every push to main ; versioned downloads are published on the Releases page . Claude Desktop and Claude Code were manually verified on Windows; the macOS and Linux builds still need client-session verification on those systems.
Open Providers and select Add provider . Pick a preset, or keep Custom endpoint .
Check the API format and URL, then paste the provider's API key.
Select Save and fetch models . Tick the models you want, then select Add selected . To add a model by hand, select Add model on the Models page.
On the Models page, select Test on a model to confirm that the provider answers.
Aliases must be unique across all providers, because Claude Desktop identifies a model by its alias.
To keep a copy of your providers and models, or to move them to another computer, select Export list on the Providers page. The file holds no API keys. Import list adds the providers and models that are missing and leaves the ones you have as they are; a model whose alias is already in use is left out. An imported provider that needs an API key is marked API key missing , and its models are not listed until you enter the key on its card.
To see an estimated cost on the Usage page, open a model with Edit and enter its input and output prices in USD per million tokens, as your provider lists them. The cached input price is optional; without it, cached input is counted at the input price. Model Bridge has no built-in price list.
Claude Desktop and Claude Code size their requests for the Claude model a route behaves like. For a model that accepts less, open it with Edit and enter its Output token limit and Context window , in tokens, as your provider lists them. A request that asks for more output is lowered to the limit, and to the room the prompt leaves in the window. A prompt that leaves no room for an answer is not sent: the gateway answers with the Anthropic API's "prompt is too long" error, which Claude Code responds to by compacting the conversation. If the model has fallback models, they are tried first. The size of a prompt is estimated from its length, not counted by the provider. Neither client can be told the window of a single model, so a window too small for the client's own instructions and tool list cannot be used.
In Model Bridge, open Claude Desktop and select Export configuration file .
In Claude Desktop, open Help , then Troubleshooting , then Enable Developer Mode .
Open Developer , then Configure Third-Party Inference… . Choose Import configuration… , pick the exported file, then Apply Changes and Relaunch now .
Repeat these steps only after you add, remove, or rename a model. Changes to keys, URLs, retries, and fallbacks apply at once, without a new export or a gateway restart.
The exported file looks like this:
{
"inferenceProvider" : " gateway " ,
"inferenceCredentialKind" : " static " ,
"inferenceGatewayBaseUrl" : " http://127.0.0.1:4317 " ,
"inferenceGatewayApiKey" : " <generated on your computer> " ,
"inferenceGatewayAuthScheme" : " bearer " ,
"modelDiscoveryEnabled" : false ,
"toolSearchEnabled" : false ,
"inferenceGatewayAutoModeServerChecks" : false ,
"inferenceModels" : [
{ "name" : " claude-7d12f58b6e24a193 " , "labelOverride" : " Qwen3 Coder 30B (local) " , "behavesAs" : " claude-sonnet-5 " },
{ "name" : " claude-a9c4136f0b1e7d32 " , "labelOverride" : " Gemini 3 Pro " , "behavesAs" : " claude-opus-5-5 " , "supports1m" : tru

[truncated]

## Original Extract

Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows, macOS, Linux. - vahapogut/claude-ad
[truncated]

GitHub - vahapogut/claude-add-model: Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows, macOS, Linux. · GitHub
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
vahapogut
claude-add-model Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Use your own models in Claude Desktop and Claude Code: Ollama, LM Studio, vLLM, OpenRouter, Gemini, DeepSeek, Kimi, OpenAI and any OpenAI- or Anthropic-compatible API. A desktop app with a local gateway, fallback models, web search and image descriptions. Windows, macOS, Linux.
Readme Apache-2.0 license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
26 Commits 26 Commits Folders and files
.github/ workflows .github/ workflows assets assets build build scripts scripts src src .gitignore .gitignore LICENSE LICENSE README.md README.md README_ar.md README_ar.md README_es.md README_es.md README_hi.md README_hi.md README_ru.md README_ru.md README_tr.md README_tr.md README_zh.md README_zh.md package-lock.json package-lock.json package.json package.json tsconfig.json tsconfig.json View all files Repository files navigation
Claude Desktop & Claude Code CLI Custom Model Enabler
Your providers. Your models. In Claude Desktop and Claude Code CLI.
A local gateway for Windows, macOS, and Linux that connects Claude's model pickers to hosted and local providers.
English · 简体中文 · Español · Türkçe · Русский · हिन्दी · العربية
Quick start ·
Quick links ·
Screenshots ·
References ·
Report an issue
Use your own providers and models from Claude Desktop's and Claude Code's model pickers . Model Bridge runs a gateway on your computer, translates Claude's requests to the API your provider speaks, and configures each client through its supported settings.
It uses Claude Desktop's official third-party inference setting and Claude Code's documented Anthropic-compatible gateway API and model discovery. Neither client is patched, repackaged, or modified.
It is the sister project of antigravity-add-model , which does the same job for Google Antigravity.
Get started
Configure and connect
Help and project
Installation
Add a provider
Translation limits
Screenshots
Connect Claude Desktop
Security
What you can do
Connect Claude Code
References
Provider presets
Desktop Code picker
Report an issue
One gateway, every provider
A single gateway serves all enabled providers. Models from Ollama, OpenRouter, Gemini, and the rest can appear in both Claude Desktop and Claude Code.
Model management
Add models by hand, or fetch the provider's list and tick the ones you want. Search, edit, duplicate, switch a model or a whole provider on and off, and set the name shown in the picker.
Connection test
Test sends one short request to the model and shows the answer or the provider's error.
Per-model limits
The Claude model it behaves like, the highest effort level, and whether a 1M-context variant is offered. An output token limit and a context window keep each request within what a smaller model accepts.
Images for models that cannot read them
Switch off Reads images for a model that cannot read images, and choose one of your models under Describe images with . Each image sent to it is then described by that model, and the description goes in its place. With no model chosen, a note says the image was left out, so the provider does not answer with an error.
Web search for your models
Claude Code's web search runs only on Anthropic's API. Choose one of your models whose provider can search (OpenAI with the Responses format, Anthropic, Google Gemini, or OpenRouter) under Search the web with , and Claude Code's searches run on it, with the pages it found as links. A model whose own provider can search does its own searches. Any other model answers that no search was done, instead of answering from memory.
Retries and fallbacks
Network errors, rate limits, and server errors are retried. If a model keeps failing before it starts answering, up to three fallback models are tried in order, across providers. A model that still fails is set aside for a minute, longer if it fails again, so its fallbacks answer without waiting for it.
Models for each Claude Code job
Choose which of your models Claude Code uses for new sessions, subagents, background tasks, and when something asks for s
[truncated]
The app screenshots show demo data and are produced by npm run e2e , which drives the real app against simulated providers. The Claude Desktop Code picker below is a live screenshot.
A model set aside after failing
Claude Code terminal and IDE setup
A model for each Claude Code job
Claude Desktop Code model picker
Verified on Windows with Claude Code v2.1.216 : the gateway model appeared in /model and completed a terminal request.
Claude Desktop: Chat + Code tab ──Anthropic Messages──▶ Model Bridge gateway ──▶ your provider
(model pickers) 127.0.0.1:4317 OpenAI / Gemini / Anthropic format
Claude Code CLI / IDE ──Anthropic Messages───────────▶ ▲
(More models)
You add providers and models in Model Bridge. Each model gets an internal route alias, such as qwen3-coder .
Model Bridge exports a configuration file that tells Claude Desktop to use a gateway on this computer. Because Desktop validates gateway IDs, it publishes a stable opaque claude-… compatibility ID and maps it to your internal route.
Claude Desktop imports the file and shows those models in its picker. Each request goes to the gateway, which sends it to the right provider in the right format and streams the answer back.
The Code tab in Claude Desktop uses the same third-party provider configuration as Desktop Chat: import the exported file, and its inferenceModels list supplies the available picker entries. Desktop rejects model IDs that do not look Anthropic-related, so Model Bridge exports stable opaque claude-… compatibility IDs and maps them to your real provider routes. For the separate Claude Code CLI and IDE, the app writes supported gateway settings to your user settings.json ; the CLI/IDE uses a separate Claude Code-compatible ID and maps requests back to your configured routes.
Download the package for your system from the latest release . Model Bridge builds packages for Windows x64, macOS (universal for Intel and Apple Silicon), and Linux x64. The macOS build is unsigned and not notarized, so Gatekeeper may ask you to approve it on first launch; automatic launch may not work reliably until the app is signed and notarized. Linux needs a working Secret Service keyring such as GNOME Keyring or KWallet to save provider keys securely; Model Bridge refuses to save keys when Electron reports its insecure basic_text fallback. The .deb includes libsecret-1-0 ; AppImage users must install it and a keyring themselves.
Model Bridge tells you in Settings when a newer release is out. To update, download the new package from the release page.
To run from source, install Git and Node.js 22 or newer, then run:
git clone https://github.com/vahapogut/claude-add-model.git
cd claude-add-model
npm ci
npm run dev
Build packages on the matching operating system:
The CI workflow builds these packages on every push to main ; versioned downloads are published on the Releases page . Claude Desktop and Claude Code were manually verified on Windows; the macOS and Linux builds still need client-session verification on those systems.
Open Providers and select Add provider . Pick a preset, or keep Custom endpoint .
Check the API format and URL, then paste the provider's API key.
Select Save and fetch models . Tick the models you want, then select Add selected . To add a model by hand, select Add model on the Models page.
On the Models page, select Test on a model to confirm that the provider answers.
Aliases must be unique across all providers, because Claude Desktop identifies a model by its alias.
To keep a copy of your providers and models, or to move them to another computer, select Export list on the Providers page. The file holds no API keys. Import list adds the providers and models that are missing and leaves the ones you have as they are; a model whose alias is already in use is left out. An imported provider that needs an API key is marked API key missing , and its models are not listed until you enter the key on its card.
To see an estimated cost on the Usage page, open a model with Edit and enter its input and output prices in USD per million tokens, as your provider lists them. The cached input price is optional; without it, cached input is counted at the input price. Model Bridge has no built-in price list.
Claude Desktop and Claude Code size their requests for the Claude model a route behaves like. For a model that accepts less, open it with Edit and enter its Output token limit and Context window , in tokens, as your provider lists them. A request that asks for more output is lowered to the limit, and to the room the prompt leaves in the window. A prompt that leaves no room for an answer is not sent: the gateway answers with the Anthropic API's "prompt is too long" error, which Claude Code responds to by compacting the conversation. If the model has fallback models, they are tried first. The size of a prompt is estimated from its length, not counted by the provider. Neither client can be told the window of a single model, so a window too small for the client's own instructions and tool list cannot be used.
In Model Bridge, open Claude Desktop and select Export configuration file .
In Claude Desktop, open Help , then Troubleshooting , then Enable Developer Mode .
Open Developer , then Configure Third-Party Inference… . Choose Import configuration… , pick the exported file, then Apply Changes and Relaunch now .
Repeat these steps only after you add, remove, or rename a model. Changes to keys, URLs, retries, and fallbacks apply at once, without a new export or a gateway restart.
The exported file looks like this:
{
"inferenceProvider" : " gateway " ,
"inferenceCredentialKind" : " static " ,
"inferenceGatewayBaseUrl" : " http://127.0.0.1:4317 " ,
"inferenceGatewayApiKey" : " <generated on your computer> " ,
"inferenceGatewayAuthScheme" : " bearer " ,
"modelDiscoveryEnabled" : false ,
"toolSearchEnabled" : false ,
"inferenceGatewayAutoModeServerChecks" : false ,
"inferenceModels" : [
{ "name" : " claude-7d12f58b6e24a193 " , "labelOverride" : " Qwen3 Coder 30B (local) " , "behavesAs" : " claude-sonnet-5 " },
{ "name" : " claude-a9c4136f0b1e7d32 " , "labelOverride" : " Gemini 3 Pro " , "behavesAs" : " claude-opus-5-5 " , "supports1m" : tru

[truncated]
