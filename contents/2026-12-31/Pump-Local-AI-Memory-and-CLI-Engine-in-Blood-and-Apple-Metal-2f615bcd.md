---
source: "https://github.com/seedmonkey/pump"
hn_url: "https://news.ycombinator.com/item?id=51135817"
title: "Pump–Local AI Memory and CLI Engine in Blood and Apple Metal"
article_title: "GitHub - seedmonkey/pump: PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon · GitHub"
image: "https://opengraph.githubassets.com/157b94739191ca21125b8bdd218f0b35e209c5c7720c510a3e117c5cd8df4c10/seedmonkey/pump"
author: "seedmonkey"
captured_at: "2026-12-31T18:26:50Z"
capture_tool: "hn-digest"
hn_id: 51135817
score: 2
comments: 0
posted_at: "2026-12-31T17:27:32Z"
tags:
  - hacker-news
---

# Pump–Local AI Memory and CLI Engine in Blood and Apple Metal

- HN: [51135817](https://news.ycombinator.com/item?id=51135817)
- Source: [github.com](https://github.com/seedmonkey/pump)
- Score: 2
- Comments: 0
- Posted: 2026-12-31T17:27:32Z

## Translation

Title: Pump–Local AI Memory and CLI Engine in Blood and Apple Metal
Article title: GitHub - seedmonkey/pump: PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon · GitHub
Description: PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon - seedmonkey/pump

Article text:
GitHub - seedmonkey/pump: PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon · GitHub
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
seedmonkey
pump Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
assets assets bin bin docs docs licenses licenses metal metal scripts scripts skills skills src src .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md LICENSE LICENSE README.md README.md SANGULINE_SPEC.md SANGULINE_SPEC.md build.sh build.sh install.sh install.sh package.blood package.blood View all files Repository files navigation
Persistent Unified Memory Pipeline — a zero-Python, local-only circulatory memory engine for Apple Silicon, built with compiled Blood 0.0.28 and Swift Metal 4 ( matmul2d ).
Blood ( blood-lang ) · llama.blood ( Heman10x-NGU/llama.blood ) · Apple Silicon Metal · Obsidian vault · Second Brain
PUMP is a local Second Brain: Sanguline keeps memory as Obsidian-compatible Markdown in an Obsidian vault, Blood ( blood-lang ) runs the memory daemon, and llama.blood by Heman10x-NGU serves the hot model on Apple Silicon Metal.
Network: bound to 127.0.0.1 only
Hardware: any Apple Silicon Mac, from a 16 GB Mac mini or MacBook up to a 128 GB M5 Max
PUMP // Sanguline Pitch Deck (PDF)
PUMP splits local AI into a memory organ and a model:
Sanguline ( :7420 ) stores notes, skills, and chat memory as Markdown and recalls them with Metal 4 hybrid search.
brain-metal ( :7421 ) keeps embeddings in unified memory and scores them on the GPU.
Hot brain ( :8082 ) runs a local GGUF through llama.blood when the model architecture is supported, otherwise through llama-server .
Deep brain ( :8080 ) is an optional larger local model for harder questions.
Chat sessions roll forward and auto-distill when they hit the turn cap.
macOS on Apple Silicon (arm64), macOS 15 or later recommended
Xcode Command Line Tools: xcode-select --install
Blood 0.0.28 on your PATH , or at $HOME/.blood/toolchains/v0.0.28/blood
git , curl , perl , and jq (macOS includes perl ; brew install jq if needed)
1. Build and connect llama.blood
git clone https://github.com/Heman10x-NGU/llama.blood
cd llama.blood
blood pkg fetch
blood build bcpp.main --release -o blood_cpp
blood build llama_blood_server.main --release -o llama-blood-server
cd ..
2. Clone, build, and install PUMP
git clone https://github.com/seedmonkey/pump
cd pump
./build.sh
./install.sh
./build.sh compiles bin/sanguline and bin/brain-metal .
./install.sh copies PUMP to $HOME/.local/pump , links $HOME/.local/bin/pump , and connects llama.blood when that clone sits beside pump , in $HOME/llama.blood , or at $LLAMA_BLOOD_DIR .
If the binaries were not found automatically:
cp ../llama.blood/blood_cpp ../llama.blood/llama-blood-server " $HOME /.local/pump/bin/ "
Add $HOME/.local/bin to your PATH if the installer says it is missing:
export PATH= " $HOME /.local/bin: $PATH "
3. Drop in a local GGUF
The default model folder is $HOME/models .
Nemotron is not one of the architectures llama.blood loads, so PUMP runs it with llama-server ( brew install llama.cpp ).
mkdir -p " $HOME /models "
# place the .gguf files in $HOME/models
4. Onboard and verify
pump onboard
pump daddy
pump onboard asks for your assistant name, your name, reading style, and starter skills. Nothing is pre-filled with someone else's name.
pump onboard --advanced also reviews model folders and writes $HOME/.config/pump/config.env .
pump daddy runs the local health and lock checks.
The installed copy lives in $HOME/.local/pump and is not a git checkout, so the "0 git remotes" check applies to the running install.
Powered by Blood & llama.blood
PUMP stands on two MIT-licensed projects. Please credit them.
llama.blood / blood_cpp by Heman10x-NGU
Project: https://github.com/Heman10x-NGU/llama.blood
License: MIT. The upstream license text is included at licenses/LICENSE-llama.blood.txt .
Role: native Apple Metal inference for PUMP's hot brain on 127.0.0.1:8082 .
llama.blood is written in Blood, uses no Python, and the blood_cpp CLI is built without network capability.
Connect it by placing both binaries where PUMP looks:
$PUMP_HOME/bin/blood_cpp
$PUMP_HOME/bin/llama-blood-server
The default $PUMP_HOME after ./install.sh is $HOME/.local/pump .
git clone https://github.com/Heman10x-NGU/llama.blood
cd llama.blood
blood pkg fetch
blood build bcpp.main --release -o blood_cpp
blood build llama_blood_server.main --release -o llama-blood-server
Blood 0.0.28
Role: compiled systems language for the Sanguline memory daemon on 127.0.0.1:7420 ( src/daemon.blood ).
Verified benchmarks (Apple M5 Max)
Measurement
Result
NVIDIA Nemotron-Labs-Cascade-3-30B-A3B
106.4 tok/s
Meta Llama-3.1-8B-Instruct on native llama.blood Metal
78.2 tok/s
Mistral-Small-24B-Instruct on native llama.blood Metal
28.4 tok/s
Sanguline Metal 4 /flow recall
<2 ms
Live auto-distill
1,408 → 679 tokens
pump daddy
33/33 PASS
These numbers were measured on one M5 Max. Smaller Macs will be slower, and model choice should follow the memory table above.
PUMP stays 100% local unless you opt in. The xAI bridge is OFF on every fresh start , even if a key is already saved. Nothing is sent to xAI until you turn it on inside chat.
Example config line, left blank on purpose:
XAI_API_KEY=
While xAI is ON, chat turns, history, and Sanguline context go to xAI. Requests that contain an API key are blocked, and errors redact key-shaped text. Start a new pump chat to get the default OFF state again.
xAI reasoning models such as grok-4.7 can think for a while before the first visible word. PUMP waits up to PUMP_XAI_TIMEOUT seconds (default 300 ) with a 15 second connect timeout, and does not abort a quiet reasoning stream. curl errors are captured and printed only after the spinner line is cleared. Reasoning deltas ( reasoning_content ) are counted but not shown as the answer; the visible reply comes from content . The default xAI reasoning_effort is low (override with PUMP_XAI_REASONING_EFFORT=medium or high ), and xAI requests get at least 8192 max_tokens so reasoning does not consume the answer budget.
While a turn is routed to xAI, the stats footer shows Grok · xai instead of the local assistant name, and a local-only [VAYNE // LOCAL] header is not requested or shown. While /xai on is active, the prompt reads ♥ pump [Grok] ❯ . /xai off returns the prompt and footer to the local assistant.
/code is OFF by default , so plain chat stays fast.
The model asks for at most one tool per turn in a fenced pump-tool JSON block, for up to 8 tool steps per task:
list_files , read_file , and grep_files are read-only and run automatically.
write_file , edit_file , and run_shell show a preview or the exact command and run only after you answer y or yes at [y/N] . Anything else, or non-interactive input, means NO.
Every file path is resolved with Perl Cwd::realpath . Paths outside the project directory, .. traversal, symlinks that escape it, and protected names ( .ssh , .config/pump , .claude , .codex , Obsidian vaults, SecondBrain , drt , .git ) are refused.
/research sends one explicit research request to xAI Grok through the Responses API with native web_search and x_search . It never runs on its own.
The reply is headed [GROK // RESEARCH] , the footer reads Grok · research , and the findings are saved to Sanguline with tags research and grok-research . Inside /code , the model can ask for ask_grok_research ; that shows a CODE · GROK RESEARCH box and makes the cloud call only after you answer y at [y/N] . Non-interactive input means NO.
Drag an image file ( .png , .jpg , .jpeg , .webp , .heic ) into the Terminal window, optionally followed by a question, or type /img <path> [question] . PUMP reads the text locally with Apple Vision through bin/pump-vision-ocr (built by ./build.sh , offline), indexes it into Sanguline with tags screenshot and vision , prints ▸ screenshot indexed -> sanguline (N chars) , and passes the extracted text plus your question to the assistant. While /xai on is active, the image itself is also attached to Grok so Grok sees the picture.
/persona writes one canonical persona slot, pump-persona-active , and retires older persona files into the vault archive. If the text starts with a sentence word such as You , I , Be , Act , Always , or Never , the assistant name stays unchanged and the text is stored as the persona style. /skills lists active pump-personal skills, personas, and identities with their slugs. /forget <slug> removes the matching personal skill file or files, for example /forget brother-demo .
bin/pump CLI
src/daemon.blood Sanguline daemon (Blood)
metal/ brain-metal worker (Swift, Metal 4) + vision-ocr.swift
scripts/ distill, agent, onboard, guard, check, pack
build.sh compile sanguline + brain-metal + pump-vision-ocr
install.sh install to $HOME/.local/pump
docs/ technical manual and pitch deck
licenses/ llama.blood MIT license
License
PUMP // Sanguline is released under the MIT License .
llama.blood remains under its own MIT license, copyright Heman10x-NGU / Hemant.
PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon - seedmonkey/pump

GitHub - seedmonkey/pump: PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon · GitHub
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
seedmonkey
pump Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
4 Commits 4 Commits Folders and files
assets assets bin bin docs docs licenses licenses metal metal scripts scripts skills skills src src .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md LICENSE LICENSE README.md README.md SANGULINE_SPEC.md SANGULINE_SPEC.md build.sh build.sh install.sh install.sh package.blood package.blood View all files Repository files navigation
Persistent Unified Memory Pipeline — a zero-Python, local-only circulatory memory engine for Apple Silicon, built with compiled Blood 0.0.28 and Swift Metal 4 ( matmul2d ).
Blood ( blood-lang ) · llama.blood ( Heman10x-NGU/llama.blood ) · Apple Silicon Metal · Obsidian vault · Second Brain
PUMP is a local Second Brain: Sanguline keeps memory as Obsidian-compatible Markdown in an Obsidian vault, Blood ( blood-lang ) runs the memory daemon, and llama.blood by Heman10x-NGU serves the hot model on Apple Silicon Metal.
Network: bound to 127.0.0.1 only
Hardware: any Apple Silicon Mac, from a 16 GB Mac mini or MacBook up to a 128 GB M5 Max
PUMP // Sanguline Pitch Deck (PDF)
PUMP splits local AI into a memory organ and a model:
Sanguline ( :7420 ) stores notes, skills, and chat memory as Markdown and recalls them with Metal 4 hybrid search.
brain-metal ( :7421 ) keeps embeddings in unified memory and scores them on the GPU.
Hot brain ( :8082 ) runs a local GGUF through llama.blood when the model architecture is supported, otherwise through llama-server .
Deep brain ( :8080 ) is an optional larger local model for harder questions.
Chat sessions roll forward and auto-distill when they hit the turn cap.
macOS on Apple Silicon (arm64), macOS 15 or later recommended
Xcode Command Line Tools: xcode-select --install
Blood 0.0.28 on your PATH , or at $HOME/.blood/toolchains/v0.0.28/blood
git , curl , perl , and jq (macOS includes perl ; brew install jq if needed)
1. Build and connect llama.blood
git clone https://github.com/Heman10x-NGU/llama.blood
cd llama.blood
blood pkg fetch
blood build bcpp.main --release -o blood_cpp
blood build llama_blood_server.main --release -o llama-blood-server
cd ..
2. Clone, build, and install PUMP
git clone https://github.com/seedmonkey/pump
cd pump
./build.sh
./install.sh
./build.sh compiles bin/sanguline and bin/brain-metal .
./install.sh copies PUMP to $HOME/.local/pump , links $HOME/.local/bin/pump , and connects llama.blood when that clone sits beside pump , in $HOME/llama.blood , or at $LLAMA_BLOOD_DIR .
If the binaries were not found automatically:
cp ../llama.blood/blood_cpp ../llama.blood/llama-blood-server " $HOME /.local/pump/bin/ "
Add $HOME/.local/bin to your PATH if the installer says it is missing:
export PATH= " $HOME /.local/bin: $PATH "
3. Drop in a local GGUF
The default model folder is $HOME/models .
Nemotron is not one of the architectures llama.blood loads, so PUMP runs it with llama-server ( brew install llama.cpp ).
mkdir -p " $HOME /models "
# place the .gguf files in $HOME/models
4. Onboard and verify
pump onboard
pump daddy
pump onboard asks for your assistant name, your name, reading style, and starter skills. Nothing is pre-filled with someone else's name.
pump onboard --advanced also reviews model folders and writes $HOME/.config/pump/config.env .
pump daddy runs the local health and lock checks.
The installed copy lives in $HOME/.local/pump and is not a git checkout, so the "0 git remotes" check applies to the running install.
Powered by Blood & llama.blood
PUMP stands on two MIT-licensed projects. Please credit them.
llama.blood / blood_cpp by Heman10x-NGU
Project: https://github.com/Heman10x-NGU/llama.blood
License: MIT. The upstream license text is included at licenses/LICENSE-llama.blood.txt .
Role: native Apple Metal inference for PUMP's hot brain on 127.0.0.1:8082 .
llama.blood is written in Blood, uses no Python, and the blood_cpp CLI is built without network capability.
Connect it by placing both binaries where PUMP looks:
$PUMP_HOME/bin/blood_cpp
$PUMP_HOME/bin/llama-blood-server
The default $PUMP_HOME after ./install.sh is $HOME/.local/pump .
git clone https://github.com/Heman10x-NGU/llama.blood
cd llama.blood
blood pkg fetch
blood build bcpp.main --release -o blood_cpp
blood build llama_blood_server.main --release -o llama-blood-server
Blood 0.0.28
Role: compiled systems language for the Sanguline memory daemon on 127.0.0.1:7420 ( src/daemon.blood ).
Verified benchmarks (Apple M5 Max)
Measurement
Result
NVIDIA Nemotron-Labs-Cascade-3-30B-A3B
106.4 tok/s
Meta Llama-3.1-8B-Instruct on native llama.blood Metal
78.2 tok/s
Mistral-Small-24B-Instruct on native llama.blood Metal
28.4 tok/s
Sanguline Metal 4 /flow recall
<2 ms
Live auto-distill
1,408 → 679 tokens
pump daddy
33/33 PASS
These numbers were measured on one M5 Max. Smaller Macs will be slower, and model choice should follow the memory table above.
PUMP stays 100% local unless you opt in. The xAI bridge is OFF on every fresh start , even if a key is already saved. Nothing is sent to xAI until you turn it on inside chat.
Example config line, left blank on purpose:
XAI_API_KEY=
While xAI is ON, chat turns, history, and Sanguline context go to xAI. Requests that contain an API key are blocked, and errors redact key-shaped text. Start a new pump chat to get the default OFF state again.
xAI reasoning models such as grok-4.7 can think for a while before the first visible word. PUMP waits up to PUMP_XAI_TIMEOUT seconds (default 300 ) with a 15 second connect timeout, and does not abort a quiet reasoning stream. curl errors are captured and printed only after the spinner line is cleared. Reasoning deltas ( reasoning_content ) are counted but not shown as the answer; the visible reply comes from content . The default xAI reasoning_effort is low (override with PUMP_XAI_REASONING_EFFORT=medium or high ), and xAI requests get at least 8192 max_tokens so reasoning does not consume the answer budget.
While a turn is routed to xAI, the stats footer shows Grok · xai instead of the local assistant name, and a local-only [VAYNE // LOCAL] header is not requested or shown. While /xai on is active, the prompt reads ♥ pump [Grok] ❯ . /xai off returns the prompt and footer to the local assistant.
/code is OFF by default , so plain chat stays fast.
The model asks for at most one tool per turn in a fenced pump-tool JSON block, for up to 8 tool steps per task:
list_files , read_file , and grep_files are read-only and run automatically.
write_file , edit_file , and run_shell show a preview or the exact command and run only after you answer y or yes at [y/N] . Anything else, or non-interactive input, means NO.
Every file path is resolved with Perl Cwd::realpath . Paths outside the project directory, .. traversal, symlinks that escape it, and protected names ( .ssh , .config/pump , .claude , .codex , Obsidian vaults, SecondBrain , drt , .git ) are refused.
/research sends one explicit research request to xAI Grok through the Responses API with native web_search and x_search . It never runs on its own.
The reply is headed [GROK // RESEARCH] , the footer reads Grok · research , and the findings are saved to Sanguline with tags research and grok-research . Inside /code , the model can ask for ask_grok_research ; that shows a CODE · GROK RESEARCH box and makes the cloud call only after you answer y at [y/N] . Non-interactive input means NO.
Drag an image file ( .png , .jpg , .jpeg , .webp , .heic ) into the Terminal window, optionally followed by a question, or type /img <path> [question] . PUMP reads the text locally with Apple Vision through bin/pump-vision-ocr (built by ./build.sh , offline), indexes it into Sanguline with tags screenshot and vision , prints ▸ screenshot indexed -> sanguline (N chars) , and passes the extracted text plus your question to the assistant. While /xai on is active, the image itself is also attached to Grok so Grok sees the picture.
/persona writes one canonical persona slot, pump-persona-active , and retires older persona files into the vault archive. If the text starts with a sentence word such as You , I , Be , Act , Always , or Never , the assistant name stays unchanged and the text is stored as the persona style. /skills lists active pump-personal skills, personas, and identities with their slugs. /forget <slug> removes the matching personal skill file or files, for example /forget brother-demo .
bin/pump CLI
src/daemon.blood Sanguline daemon (Blood)
metal/ brain-metal worker (Swift, Metal 4) + vision-ocr.swift
scripts/ distill, agent, onboard, guard, check, pack
build.sh compile sanguline + brain-metal + pump-vision-ocr
install.sh install to $HOME/.local/pump
docs/ technical manual and pitch deck
licenses/ llama.blood MIT license
License
PUMP // Sanguline is released under the MIT License .
llama.blood remains under its own MIT license, copyright Heman10x-NGU / Hemant.
PUMP (Persistent Unified Memory Pipeline) // Sanguline — Zero-Python Blood + Metal 4 circulatory AI memory engine for Apple Silicon
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
