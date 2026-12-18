---
source: "https://github.com/citizenadam/kingbalancemusic"
hn_url: "https://news.ycombinator.com/item?id=50958682"
title: "Show HN: AI Music Self Hosted Studio"
article_title: "GitHub - citizenadam/kingbalancemusic: Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI · GitHub"
image: "https://opengraph.githubassets.com/606ec515ba89943f08e8c90cc47fb385899002156ec4212c3bec06c098bf4cbf/citizenadam/kingbalancemusic"
author: "citizenpaul"
captured_at: "2026-12-18T23:23:10Z"
capture_tool: "hn-digest"
hn_id: 50958682
score: 1
comments: 0
posted_at: "2026-12-18T23:05:05Z"
tags:
  - hacker-news
---

# Show HN: AI Music Self Hosted Studio

- HN: [50958682](https://news.ycombinator.com/item?id=50958682)
- Source: [github.com](https://github.com/citizenadam/kingbalancemusic)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T23:05:05Z

## Translation

Title: Show HN: AI Music Self Hosted Studio
Article title: GitHub - citizenadam/kingbalancemusic: Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI · GitHub
Description: Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI - citizenadam/kingbalancemusic
HN text: I know there are already a million AI music generators but this one is self hosted and works pretty well. I had fun with it I hope someone else does too. I built in the models expectations as the model creator pages are a bit scattered on details. That way you can start right away. Nvidia Only, sorry. Despite the names I find the "diverse" model tends to stick more strongly to the genre. The "Balance" model tends to be a bid more broad in its interpretations. Full Credit to Model Creator(I did not make the models).
https://huggingface.co/longyu1315 Authors Examples Page:
https://huggingface.co/spaces/longyu1315/king-preview-showca... Vibe coded with SubQ Savant 1.4

Article text:
GitHub - citizenadam/kingbalancemusic: Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI · GitHub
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
citizenadam
kingbalancemusic Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
6 Commits 6 Commits Folders and files
.github .github docs/ screenshots docs/ screenshots frontend frontend py py web web .gitignore .gitignore AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md embed.go embed.go exports.go exports.go go.mod go.mod install.sh install.sh jobs.go jobs.go main.go main.go main_test.go main_test.go media.go media.go models.go models.go run.sh run.sh types.go types.go View all files Repository files navigation
Local web studio for the King Balance preview music models: a Go backend supervises the
Python inference runtime, and a Rust/egui UI compiled to WebAssembly renders everything in a
single browser canvas (no HTML/CSS UI).
Models — king-balance-preview and king-diverse-preview are created by
longyu1315 on Hugging Face:
king-balance-preview ·
king-diverse-preview
Runtime & base model — both checkpoints are built on
ACE-Music-V1-Flash
( Hugging Face ); inference runs through
that project's acemusic package.
License — model weights are released under the ACE Music v1 Flash Community License
Agreement; see each model's model card and its LICENSE* files. This studio's own code is MIT
(see LICENSE ).
NVIDIA GPU with CUDA only. Tested on an RTX 3090 (24 GB). AMD/ROCm is not supported.
Linux. Build tools: Go 1.24+ (builds the server), and the Rust toolchain ( cargo / rustup ) with the wasm32-unknown-unknown target plus trunk (builds the WASM UI). Prebuilt binaries are not published, so both are needed from source.
Python 3.12 with uv (inference runtime)
Disk: ~15 GB per model (~30 GB for both)
./install.sh # Rust wasm target, Python venv and dependencies
./run.sh # builds the WASM UI when stale, then starts the studio
Open the printed address (default http://127.0.0.1:8434 ; if the port is taken the next open
one is used).
The weights are not stored in this repository. Download them either from the studio
(select the model in the Generate rail and press Download now ; it warns before the ~15 GB
transfer, checks free disk space and can be cancelled) or with the HF CLI:
hf download longyu1315/king-balance-preview --local-dir ./models/king-balance-preview
hf download longyu1315/king-diverse-preview --local-dir ./models/king-diverse-preview
Both models are served when present; switching between them reloads the LM, DiT and decoder
(a minute or two).
Live generation with the stage stepper and log
GPU paused: the queue is held and no GPU memory is used
Using the studio
Generate rail : style caption, structured lyrics ( [Verse 1] -style tags; [Instrumental]
or empty for none), seed ( fixed / random / increment + lock), duration cap, model selector.
Advanced / Technical exposes LM sampling, DiT & scheduler, conditioning and runtime flags.
Two-stage : generate a plan (BPM, key, meter, caption) first, edit it, then render audio.
Songs table + inspector: filter/sort/select, waveform (click to play from a point, A/B loop,
transport), provenance with a ✓ per executed field, plan diff, cached-token re-render,
WAV/MP3/FLAC export, run log, delete.
Queue drawer : pending/active jobs, cancellation, presets, copy-request JSON.
GPU button : pauses the queue and (after confirmation) stops the running job, so the app
holds zero GPU memory until resumed.
Songs live on disk under runs/jobs/<job-id>/ ( job.json provenance, run.log ,
output/001/song.wav , cached stage1_tokens.json , generation_manifest.json ); presets are in
runs/presets.json .
(cd frontend && trunk build --release) # rebuild the WASM UI (also done by ./run.sh when stale)
go build -o .kbserver . # rebuild the server (UI embedded)
go vet ./... && go test ./... && staticcheck ./...
(cd frontend && cargo check --target wasm32-unknown-unknown)
Server flags: -addr , -models (comma-separated model directories), -runs , -python ,
-devices .
Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI - citizenadam/kingbalancemusic

I know there are already a million AI music generators but this one is self hosted and works pretty well. I had fun with it I hope someone else does too. I built in the models expectations as the model creator pages are a bit scattered on details. That way you can start right away. Nvidia Only, sorry. Despite the names I find the "diverse" model tends to stick more strongly to the genre. The "Balance" model tends to be a bid more broad in its interpretations. Full Credit to Model Creator(I did not make the models).
https://huggingface.co/longyu1315 Authors Examples Page:
https://huggingface.co/spaces/longyu1315/king-preview-showca... Vibe coded with SubQ Savant 1.4

GitHub - citizenadam/kingbalancemusic: Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI · GitHub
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
citizenadam
kingbalancemusic Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
6 Commits 6 Commits Folders and files
.github .github docs/ screenshots docs/ screenshots frontend frontend py py web web .gitignore .gitignore AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md embed.go embed.go exports.go exports.go go.mod go.mod install.sh install.sh jobs.go jobs.go main.go main.go main_test.go main_test.go media.go media.go models.go models.go run.sh run.sh types.go types.go View all files Repository files navigation
Local web studio for the King Balance preview music models: a Go backend supervises the
Python inference runtime, and a Rust/egui UI compiled to WebAssembly renders everything in a
single browser canvas (no HTML/CSS UI).
Models — king-balance-preview and king-diverse-preview are created by
longyu1315 on Hugging Face:
king-balance-preview ·
king-diverse-preview
Runtime & base model — both checkpoints are built on
ACE-Music-V1-Flash
( Hugging Face ); inference runs through
that project's acemusic package.
License — model weights are released under the ACE Music v1 Flash Community License
Agreement; see each model's model card and its LICENSE* files. This studio's own code is MIT
(see LICENSE ).
NVIDIA GPU with CUDA only. Tested on an RTX 3090 (24 GB). AMD/ROCm is not supported.
Linux. Build tools: Go 1.24+ (builds the server), and the Rust toolchain ( cargo / rustup ) with the wasm32-unknown-unknown target plus trunk (builds the WASM UI). Prebuilt binaries are not published, so both are needed from source.
Python 3.12 with uv (inference runtime)
Disk: ~15 GB per model (~30 GB for both)
./install.sh # Rust wasm target, Python venv and dependencies
./run.sh # builds the WASM UI when stale, then starts the studio
Open the printed address (default http://127.0.0.1:8434 ; if the port is taken the next open
one is used).
The weights are not stored in this repository. Download them either from the studio
(select the model in the Generate rail and press Download now ; it warns before the ~15 GB
transfer, checks free disk space and can be cancelled) or with the HF CLI:
hf download longyu1315/king-balance-preview --local-dir ./models/king-balance-preview
hf download longyu1315/king-diverse-preview --local-dir ./models/king-diverse-preview
Both models are served when present; switching between them reloads the LM, DiT and decoder
(a minute or two).
Live generation with the stage stepper and log
GPU paused: the queue is held and no GPU memory is used
Using the studio
Generate rail : style caption, structured lyrics ( [Verse 1] -style tags; [Instrumental]
or empty for none), seed ( fixed / random / increment + lock), duration cap, model selector.
Advanced / Technical exposes LM sampling, DiT & scheduler, conditioning and runtime flags.
Two-stage : generate a plan (BPM, key, meter, caption) first, edit it, then render audio.
Songs table + inspector: filter/sort/select, waveform (click to play from a point, A/B loop,
transport), provenance with a ✓ per executed field, plan diff, cached-token re-render,
WAV/MP3/FLAC export, run log, delete.
Queue drawer : pending/active jobs, cancellation, presets, copy-request JSON.
GPU button : pauses the queue and (after confirmation) stops the running job, so the app
holds zero GPU memory until resumed.
Songs live on disk under runs/jobs/<job-id>/ ( job.json provenance, run.log ,
output/001/song.wav , cached stage1_tokens.json , generation_manifest.json ); presets are in
runs/presets.json .
(cd frontend && trunk build --release) # rebuild the WASM UI (also done by ./run.sh when stale)
go build -o .kbserver . # rebuild the server (UI embedded)
go vet ./... && go test ./... && staticcheck ./...
(cd frontend && cargo check --target wasm32-unknown-unknown)
Server flags: -addr , -models (comma-separated model directories), -runs , -python ,
-devices .
Local web studio for the King Balance music models: Go backend + Rust/egui WASM UI
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
