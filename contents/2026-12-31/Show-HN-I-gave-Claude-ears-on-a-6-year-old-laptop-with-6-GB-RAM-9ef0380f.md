---
source: "https://github.com/ryman-dev/oreille-mcp"
hn_url: "https://news.ycombinator.com/item?id=51136605"
title: "Show HN: I gave Claude ears on a 6 year old laptop with 6 GB RAM"
article_title: "GitHub - ryman-dev/oreille-mcp: Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key. · GitHub"
image: "https://opengraph.githubassets.com/e14743d14f3d2dea8918e4fe33d404a6a158c9b9ba5d0406223b0f60d1da35e0/ryman-dev/oreille-mcp"
author: "MoneyLovesSpeed"
captured_at: "2026-12-31T18:26:36Z"
capture_tool: "hn-digest"
hn_id: 51136605
score: 1
comments: 0
posted_at: "2026-12-31T18:18:49Z"
tags:
  - hacker-news
---

# Show HN: I gave Claude ears on a 6 year old laptop with 6 GB RAM

- HN: [51136605](https://news.ycombinator.com/item?id=51136605)
- Source: [github.com](https://github.com/ryman-dev/oreille-mcp)
- Score: 1
- Comments: 0
- Posted: 2026-12-31T18:18:49Z

## Translation

Title: Show HN: I gave Claude ears on a 6 year old laptop with 6 GB RAM
Article title: GitHub - ryman-dev/oreille-mcp: Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key. · GitHub
Description: Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key. - ryman-dev/oreille-mcp

Article text:
GitHub - ryman-dev/oreille-mcp: Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key. · GitHub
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
ryman-dev
oreille-mcp Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key.
Readme MIT license Contributing
2 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
5 Commits 5 Commits Folders and files
.github/ workflows .github/ workflows docs docs src/ oreille_mcp src/ oreille_mcp tests tests .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md pyproject.toml pyproject.toml View all files Repository files navigation
Your AI can read. It can see. Now it can hear , even on a 6-year-old laptop.
Paste a YouTube link into Claude and ask what the narrator sounds like. Without help, it can only read the title.
oreille (French for ear ) is a local MCP server that gives any AI assistant ears. It turns sound into things a language model can read:
📝 a timed transcript : who said what, and when
🎙️ voice measures : pitch, monotony, pause rhythm, breaths, sentence melody
🔊 background sounds : 527 AudioSet tags, such as music, laughter, breathing, applause and sirens
🖼️ a spectrogram image with the pitch curve, so multimodal models can look at the sound
It runs 100% locally, on CPU, with no API key , and it was built and tested on a 2019 laptop with 6 GB of RAM.
You need Python 3.10+ and ffmpeg .
pip install git+https://github.com/ryman-dev/oreille-mcp
claude mcp add --scope user oreille -- oreille-mcp
Then ask Claude:
"Listen to 1:00–2:00 of https://youtube.com/watch?v=… and tell me how the narrator sounds."
"Compare the voices in these three videos: is it the same narrator?"
"Transcribe this podcast episode and tell me where the music starts."
🕵️ Look for clues of AI narration in faceless content channels: unnaturally regular pauses, no breaths, the same melody sentence after sentence.
🎧 Chat with podcasts, interviews and lectures : timed transcripts your assistant can quote and jump through.
🗣️ Coach your own speaking : pace, monotony and filler pauses, measured.
🔁 Check that a dubbed track keeps the original voice with track="fr" vs track="original" .
🤖 Give your agents a sense of hearing : any MCP client can call it.
Most audio AI tools assume a GPU, PyTorch, or a paid cloud API. oreille assumes none of them.
The sound classifier ( AST ) runs through onnxruntime , and its input features are computed in pure numpy . A test checks that they match the reference implementation.
Transcription uses faster-whisper with int8 on CPU.
If PyAV can't load, oreille decodes audio with ffmpeg instead.
Measured on a Ryzen 5 3500U with 6 GB of RAM: a 60-second excerpt takes about one minute to analyse.
Tool
What it does
listen
Transcript, voice measures, sound tags and spectrogram for one excerpt
transcribe
Timed transcript only (whole files work, they just take longer)
compare_voices
The same voice measures on several sources, side by side
spectrogram
The spectrogram image only
source can be a URL (YouTube or any of the 1,000+ sites yt-dlp supports ) or a local audio or video file.
start / duration : the excerpt to analyse, in seconds.
track : "original" , or a language code for dubbed tracks.
language : forces the spoken language if detection is wrong.
whisper_model : tiny , base or small .
oreille-mcp listen "https://www.youtube.com/watch?v=iG9CE55wbtY" 60 60 --language en
## Transcript
language en (100%) | 152 words | 3.81 words/s
[01:00.8] The second is that it's put us in a place where we have no idea what's going to happen in terms of the future.
[01:06.9] No idea how this may play out.
...
## Voice
- pauses_from: word timings
- pitch_median_hz: 131.5
- pitch_std_semitones: 4.94
- pauses_per_minute: 19.0
- pause_mean_s: 1.0
- pause_regularity_cv: 0.99
- likely_breaths: 2
- digital_silence_pauses: 0
...
## Sounds (mean over the excerpt)
- Speech: 0.81
- Male speech, man speaking: 0.14
- Narration, monologue: 0.12
- Chuckle, chortle: 0.12
...
Other MCP clients
Claude Desktop, Cursor, or anything that speaks MCP:
{
"mcpServers" : {
"oreille" : { "command" : " oreille-mcp " }
}
}
If your OS blocks the oreille-mcp.exe launcher (Windows Smart App Control can), use "command": "python", "args": ["-m", "oreille_mcp"] instead.
oreille-mcp listen " https://www.youtube.com/watch?v=... " 60 60
oreille-mcp listen interview.mp3 0 90 --language en
oreille-mcp compare a.mp3 b.mp3 c.mp3 --start 30 --duration 60
Downloads and images go to ~/.cache/oreille . You can override that with OREILLE_HOME , and point to a specific ffmpeg with OREILLE_FFMPEG .
This is not an AI-voice detector. The voice measures are clues, not verdicts. Research benchmarks show that even dedicated deepfake detectors generalise poorly to new voice generators, so treat any single number with care. Comparing sources side by side ( compare_voices ) is where it shines.
Background music lowers the accuracy of pitch tracking. Pauses are measured from word timings, so they stay robust.
The model doesn't literally hear . It reads text, numbers and an image, and in practice that is enough to reason about how something sounds.
Downloading from YouTube or other platforms may break their terms of service. Only analyse content you are allowed to process, and respect copyright.
Issues and pull requests are welcome, especially:
benchmarks on other low-end machines (Raspberry Pi, old laptops, ARM)
new voice measures with a clear explanation of what they capture
support for more MCP clients in the docs
faster-whisper (MIT) and OpenAI Whisper (MIT)
AST (BSD-3-Clause), via its ONNX export
MIT. If oreille gave your assistant ears, a ⭐ helps others find it.
Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key.
Readme MIT license Contributing
2 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key. - ryman-dev/oreille-mcp

GitHub - ryman-dev/oreille-mcp: Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key. · GitHub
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
ryman-dev
oreille-mcp Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key.
Readme MIT license Contributing
2 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
5 Commits 5 Commits Folders and files
.github/ workflows .github/ workflows docs docs src/ oreille_mcp src/ oreille_mcp tests tests .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md pyproject.toml pyproject.toml View all files Repository files navigation
Your AI can read. It can see. Now it can hear , even on a 6-year-old laptop.
Paste a YouTube link into Claude and ask what the narrator sounds like. Without help, it can only read the title.
oreille (French for ear ) is a local MCP server that gives any AI assistant ears. It turns sound into things a language model can read:
📝 a timed transcript : who said what, and when
🎙️ voice measures : pitch, monotony, pause rhythm, breaths, sentence melody
🔊 background sounds : 527 AudioSet tags, such as music, laughter, breathing, applause and sirens
🖼️ a spectrogram image with the pitch curve, so multimodal models can look at the sound
It runs 100% locally, on CPU, with no API key , and it was built and tested on a 2019 laptop with 6 GB of RAM.
You need Python 3.10+ and ffmpeg .
pip install git+https://github.com/ryman-dev/oreille-mcp
claude mcp add --scope user oreille -- oreille-mcp
Then ask Claude:
"Listen to 1:00–2:00 of https://youtube.com/watch?v=… and tell me how the narrator sounds."
"Compare the voices in these three videos: is it the same narrator?"
"Transcribe this podcast episode and tell me where the music starts."
🕵️ Look for clues of AI narration in faceless content channels: unnaturally regular pauses, no breaths, the same melody sentence after sentence.
🎧 Chat with podcasts, interviews and lectures : timed transcripts your assistant can quote and jump through.
🗣️ Coach your own speaking : pace, monotony and filler pauses, measured.
🔁 Check that a dubbed track keeps the original voice with track="fr" vs track="original" .
🤖 Give your agents a sense of hearing : any MCP client can call it.
Most audio AI tools assume a GPU, PyTorch, or a paid cloud API. oreille assumes none of them.
The sound classifier ( AST ) runs through onnxruntime , and its input features are computed in pure numpy . A test checks that they match the reference implementation.
Transcription uses faster-whisper with int8 on CPU.
If PyAV can't load, oreille decodes audio with ffmpeg instead.
Measured on a Ryzen 5 3500U with 6 GB of RAM: a 60-second excerpt takes about one minute to analyse.
Tool
What it does
listen
Transcript, voice measures, sound tags and spectrogram for one excerpt
transcribe
Timed transcript only (whole files work, they just take longer)
compare_voices
The same voice measures on several sources, side by side
spectrogram
The spectrogram image only
source can be a URL (YouTube or any of the 1,000+ sites yt-dlp supports ) or a local audio or video file.
start / duration : the excerpt to analyse, in seconds.
track : "original" , or a language code for dubbed tracks.
language : forces the spoken language if detection is wrong.
whisper_model : tiny , base or small .
oreille-mcp listen "https://www.youtube.com/watch?v=iG9CE55wbtY" 60 60 --language en
## Transcript
language en (100%) | 152 words | 3.81 words/s
[01:00.8] The second is that it's put us in a place where we have no idea what's going to happen in terms of the future.
[01:06.9] No idea how this may play out.
...
## Voice
- pauses_from: word timings
- pitch_median_hz: 131.5
- pitch_std_semitones: 4.94
- pauses_per_minute: 19.0
- pause_mean_s: 1.0
- pause_regularity_cv: 0.99
- likely_breaths: 2
- digital_silence_pauses: 0
...
## Sounds (mean over the excerpt)
- Speech: 0.81
- Male speech, man speaking: 0.14
- Narration, monologue: 0.12
- Chuckle, chortle: 0.12
...
Other MCP clients
Claude Desktop, Cursor, or anything that speaks MCP:
{
"mcpServers" : {
"oreille" : { "command" : " oreille-mcp " }
}
}
If your OS blocks the oreille-mcp.exe launcher (Windows Smart App Control can), use "command": "python", "args": ["-m", "oreille_mcp"] instead.
oreille-mcp listen " https://www.youtube.com/watch?v=... " 60 60
oreille-mcp listen interview.mp3 0 90 --language en
oreille-mcp compare a.mp3 b.mp3 c.mp3 --start 30 --duration 60
Downloads and images go to ~/.cache/oreille . You can override that with OREILLE_HOME , and point to a specific ffmpeg with OREILLE_FFMPEG .
This is not an AI-voice detector. The voice measures are clues, not verdicts. Research benchmarks show that even dedicated deepfake detectors generalise poorly to new voice generators, so treat any single number with care. Comparing sources side by side ( compare_voices ) is where it shines.
Background music lowers the accuracy of pitch tracking. Pauses are measured from word timings, so they stay robust.
The model doesn't literally hear . It reads text, numbers and an image, and in practice that is enough to reason about how something sounds.
Downloading from YouTube or other platforms may break their terms of service. Only analyse content you are allowed to process, and respect copyright.
Issues and pull requests are welcome, especially:
benchmarks on other low-end machines (Raspberry Pi, old laptops, ARM)
new voice measures with a clear explanation of what they capture
support for more MCP clients in the docs
faster-whisper (MIT) and OpenAI Whisper (MIT)
AST (BSD-3-Clause), via its ONNX export
MIT. If oreille gave your assistant ears, a ⭐ helps others find it.
Give AI assistants ears on low-end PCs: local MCP server for timed transcripts, voice measures, sound tags and spectrograms. CPU only, no PyTorch, no API key.
Readme MIT license Contributing
2 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
