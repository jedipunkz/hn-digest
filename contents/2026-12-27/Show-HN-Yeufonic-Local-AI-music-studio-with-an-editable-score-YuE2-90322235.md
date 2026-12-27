---
source: "https://github.com/yeufonic/yeufonic"
hn_url: "https://news.ycombinator.com/item?id=51074767"
title: "Show HN: Yeufonic – Local AI music studio with an editable score (YuE2)"
article_title: "GitHub - yeufonic/yeufonic: Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker. · GitHub"
image: "https://repository-images.githubusercontent.com/1389869226/ae77d8e6-901b-4fe4-937f-0563cb819221"
author: "DigitalDynosaur"
captured_at: "2026-12-27T15:54:06Z"
capture_tool: "hn-digest"
hn_id: 51074767
score: 1
comments: 1
posted_at: "2026-12-27T15:25:04Z"
tags:
  - hacker-news
---

# Show HN: Yeufonic – Local AI music studio with an editable score (YuE2)

- HN: [51074767](https://news.ycombinator.com/item?id=51074767)
- Source: [github.com](https://github.com/yeufonic/yeufonic)
- Score: 1
- Comments: 1
- Posted: 2026-12-27T15:25:04Z

## Translation

Title: Show HN: Yeufonic – Local AI music studio with an editable score (YuE2)
Article title: GitHub - yeufonic/yeufonic: Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker. · GitHub
Description: Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker. - yeufonic/yeufonic
HN text: Yeufonic is a web app to generate music and optionally video. The user can put in as much or as little of their own talent as they wish. I wrote this as a previously active Suno user who is also a songwriter and got fed up with the limitations, and basically wanted something I could run locally and without any arbitrary restrictions. It's since been expanded to offer things like karaoke, music videos, and audio processing, and yue2.cpp for those who don't like the idea of ComfyUI as the engine (I partly wanted to create Yeufonic as I also don't like ComfyUI's spaghetti wiring paradigm). Mostly written in Python at the backend and RUST for audio DSP. YuE2 itself is a pretty cool song generator but it was a bit limiting in output. Yeufonic has various features to push the audio generation away from generic repetitive loops. It can get pretty wacky if pushed all the way, which I guess some people may still tap their feet to. You can also modify the score via MIDI/piano roll/ABC if you wanted to get into the weeds. Music video examples: https://yeufonic.com/videos/
Audio examples: https://yeufonic.com/examples/ Hardware & licensing: - Runs on Windows, Linux with NVIDIA GPU (native installers or Docker), and macOS (Apple Silicon via Metal, though slower than NVIDIA). - The code is available for free non-commercial personal use like the upstream YuE2 weights, which are CC BY-NC 4.0.

Article text:
GitHub - yeufonic/yeufonic: Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker. · GitHub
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
yeufonic
yeufonic Public Notifications You must be signed in to change notification settings
Star 86 ( 86 ) You must be signed in to star a repository
Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker.
Contributing Activity Custom properties Stars
8 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,548 Commits 1,548 Commits Folders and files
.github/ workflows .github/ workflows app app browser-tests browser-tests docs docs dsp dsp engine-cpp engine-cpp engine-pictures engine-pictures engine engine examples examples linux linux macos macos scripts scripts tests tests tools tools voice voice windows windows .dockerignore .dockerignore .gitattributes .gitattributes .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE.md LICENSE.md README.ar.md README.ar.md README.de.md README.de.md README.es.md README.es.md README.fr.md README.fr.md README.it.md README.it.md README.ja.md README.ja.md README.ko.md README.ko.md README.md README.md README.nl.md README.nl.md README.pt.md README.pt.md README.ru.md README.ru.md README.zh-CN.md README.zh-CN.md README.zh-TW.md README.zh-TW.md THIRD_PARTY_NOTICES.md THIRD_PARTY_NOTICES.md VERSION VERSION compose.cpp-build.yml compose.cpp-build.yml compose.cpp.yml compose.cpp.yml compose.override.yml.example compose.override.yml.example compose.split.yml compose.split.yml compose.yml compose.yml eslint.config.mjs eslint.config.mjs pytest.ini pytest.ini requirements-dev.txt requirements-dev.txt requirements.txt requirements.txt View all files Repository files navigation
Full songs with an editable score, made with YuE2 on your own GPU.
English · Deutsch · Español · Français · Italiano · Nederlands · Português · Русский · 日本語 · 한국어 · 简体中文 · 繁體中文 · العربية
Watch the 4-minute feature tour on YouTube (1440p) — all music in the video was created locally in Yeufonic.
⭐ Enjoying Yeufonic? Star it on GitHub : it helps other people find it.
A web interface for YuE2 , the open music
model. Write a song from a prompt, or cover your own recording. Create a local LoRA trained on
a corpus of music. Edit the score either way, then pull the stems out of the result.
Song from a prompt: write a score plan from a style and lyrics, edit it, render it.
Choose your engine: ComfyUI with the YuE2 nodes, or yue2.cpp (GGUF) for smaller GPUs.
Cover a recording: transcribe your song, change its melody and chords, render a new version. Or cover one of your own takes, with its score and words.
Instrumentals: build the structure section by section, or play a recording's score.
Record a tune: sing, hum or play one on an instrument, and expand a few bars into a whole song.
MIDI import for covers and instrumentals: MIDI editing with piano roll and sf2.
Style LoRAs: use published ones, or, with the ComfyUI engine, train your own from a folder of songs.
Recorded voices: train a voice from your own singing or a corpus's singer, and have any take sung in it (Docker and Windows); see Recorded voices .
Jam: give your takes another spin without stopping the music: change the sound, mood, tempo or singer, roll short passes that keep the song's melody and chords, and keep the one you like; see Jam .
Refine: clean the artefacts a neural render can leave (squeaks, whistles, a glassy shimmer, hiss) out of any take, and compare the original, the refined take and what was taken out, with a spectrogram and loops that follow the settings as you change them; see Refine .
Karaoke (experimental): render cover backing tracks without a lead vocal or promote any separated instruments stem into a karaoke take, filter them separately in the library, force-align lyrics directly to the vocal waveform across 1,130+ languages with Sync to audio (MMS-FA + uroman), sing along with the Karaoke visualiser (including an optional Guide vocal cue with a hover mixing-desk balance fader), and export synced Karaoke MP4 videos with custom backgrounds, titles, and countdown timers; see Karaoke backing tracks .
Lyrics: draft them from a sentence, or extract them from a recording.
Duets: cue a man, a woman or both for any lines of the lyrics, and the melody is set where that voice sings.
Music videos: make a video for any take: a singer whose lips follow the words, scenes that tell a story, and cuts in time with the music, all made on your own PC (NVIDIA card, ComfyUI engine); see Music videos .
Languages: the app and its user guide in sixteen languages, machine-translated: English (US and UK), Simplified and Traditional Chinese, Japanese, Korean, German, Dutch, French, Italian, Russian, Spanish (Spain and Latin America), Portuguese (Brazil and Portugal) and Arabic.
Vintage mastering rack: a skeuomorphic channel strip with Master and Vocal buses (live Vocal/Backing volume balance and Solo, automatic reuse of kept recorded-voice halves or separated stems), DS-201 Noise Suppressor & Gate (adaptive broadband de-noiser plus sidechain-filtered expander/hysteresis gate), a 1073-style EQ, a seven-band parametric equalizer over a live spectrum, 76-LN compressor, 501 Chorus Echo (multi-head tape delay with Sound-on-Sound and BPM Sync, BBD stereo chorus, and 3-spring tank reverb), stereo imager, 480L Mastering Reverb , and 670 limiter with tube warmth, running in Rust WebAssembly with automatic Web Audio fallback.
3D Space: a module of the mastering rack that places a take around you on headphones, from the mix or stem by stem, and saves it for headphones or as 5.1 (FLAC or AC-3) for surround speakers.
Desktop windows: studios, editors, and utility panels open as draggable, 8-way resizable floating windows with Aero edge snapping, unified top-right minimise/maximise/close controls, a left-aligned multi-window switcher dock above the player, and remembered geometry so you can work across multiple tools (such as Refine and the Mastering Rack) side by side.
An MCP server (off by default): let an AI agent such as Claude Code make songs, covers and instrumentals, sing them in your recorded voices, add vocal harmony, try them other ways, jam on them, give them pictures, gather them into playlists and tidy the library, in your own words. See Using Yeufonic from an AI agent .
Stems: split any take into vocals, drums, bass and more, or into vocals and a backing track, using either classic Demucs or optional RoFormer (BS-RoFormer and Mel-Band RoFormer Karaoke to preserve backing vocals), and promote an instruments stem straight into a karaoke take.
For a DAW: save a take as one zip of its audio, stems, MIDI, score and chord chart.
A library: spaces, stars, and every take's settings kept so it can be made again.
A take panel and an editor: the left panel shows how the selected take was made, and a large
window, in three columns or as steps, is where takes are made and changed.
Song art: Create song/album art using local models (Flux.2, Gemma), or for better quality plug in your own external LLM API
Windows without Docker: an installer that sets it all up natively, for people who would
rather not use Docker.
macOS: a disk image for Macs with Apple silicon that sets it all up natively, running on the
Mac's GPU through Metal, with either engine, LoRA training, style LoRAs and recorded voices. It is much
slower than an NVIDIA card: see
yeufonic.com/macos .
Native Linux: Install Yeufonic without Docker. See Native Linux .
Docker (Linux and Windows WSL2): Install and run Yeufonic in Docker. See Quick start .
Install, update, change : the one step for each, on every platform.
Example LoRAs and songs generated with Yeufonic: examples
Everything runs on one machine, in two parts: the app and the engine. With Docker they are two
containers; the Windows installer runs the same two natively. No cloud and no accounts; an
external LLM for lyrics is optional.
browser -> app (this project) http://localhost:8090
|
v
engine (ComfyUI + the YuE2 nodes, or yue2.cpp) owns the GPU
Install, update, change
Install
Update
Change the engine, model size or add-ons
Windows
Run Yeufonic-Setup-<version>.exe from the latest release ( more )
Run the newer installer. The app offers it when there is one
Run the installer again and choose differently
Native Linux
Run yeufonic-<version>-linux-x86_64.run from the latest release ( more )
Run the newer .run
yeufonic setup
Mac
Drag Yeufonic.app from the disk image into Applications ( more )
Drag the newer app over it
Quit Yeufonic, then bash /Applications/Yeufonic.app/Contents/Resources/setup.sh with what to change, such as --engine yue2cpp
Docker
git clone , sh scripts/fetch-models.sh , docker compose up -d --build ( more )
git pull && docker compose up -d --build
sh scripts/fetch-models.sh with what to change, such as --cpp or --low-vram , then docker compose up -d --build
An update keeps your library, settings, LoRAs, models and choices, and downloads only what changed.
If you enjoy using this app, then please give it a ⭐️, and if you want to buy me a coffee, then please use Buy Me a Coffee .
Covering a recording: the editor window on its Score page, with the transcribed score and its chord
chart:
The library at the window's full width with comfy cards, and the take panel on the left showing how the selected
take was made. The cards are wider, with room for more of the title and prompt; hover over a card's title, settings or
prompt to read all of it. Compact cards are what you start with, and the chevron beside the panel
folds it away:
The same in the Light theme, one of five in Settings → Theme:
Writing a song from a prompt, in the editor's three columns:
Writing an instrumental, with the structure built section by section:
Vocal harmony on the words you choose: a third above on most of a chorus, a third below only on the ends of its
lines:
Organising playlists and liked songs: gather favourite takes into custom collections, browse starred tracks, sort columns by clicking their headers, and jump directly to any track's space in the library:
To hear what it makes, there are example songs in examples , made with style LoRAs
trained in the app. They play on that page, and the MP3s can be downloaded.
Cover a recording. Upload a song, transcribe it once, edit the melody and chords, render.
Or pick a song from one of your corpora: its analysis already has the score and the words.
Or one of your own takes (Save → Use as a recording ), with its score and words, in no extra space.
You can also bring any uploaded recording straight into the library a

[truncated]

## Original Extract

Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker. - yeufonic/yeufonic

Yeufonic is a web app to generate music and optionally video. The user can put in as much or as little of their own talent as they wish. I wrote this as a previously active Suno user who is also a songwriter and got fed up with the limitations, and basically wanted something I could run locally and without any arbitrary restrictions. It's since been expanded to offer things like karaoke, music videos, and audio processing, and yue2.cpp for those who don't like the idea of ComfyUI as the engine (I partly wanted to create Yeufonic as I also don't like ComfyUI's spaghetti wiring paradigm). Mostly written in Python at the backend and RUST for audio DSP. YuE2 itself is a pretty cool song generator but it was a bit limiting in output. Yeufonic has various features to push the audio generation away from generic repetitive loops. It can get pretty wacky if pushed all the way, which I guess some people may still tap their feet to. You can also modify the score via MIDI/piano roll/ABC if you wanted to get into the weeds. Music video examples: https://yeufonic.com/videos/
Audio examples: https://yeufonic.com/examples/ Hardware & licensing: - Runs on Windows, Linux with NVIDIA GPU (native installers or Docker), and macOS (Apple Silicon via Metal, though slower than NVIDIA). - The code is available for free non-commercial personal use like the upstream YuE2 weights, which are CC BY-NC 4.0.

GitHub - yeufonic/yeufonic: Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker. · GitHub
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
yeufonic
yeufonic Public Notifications You must be signed in to change notification settings
Star 86 ( 86 ) You must be signed in to star a repository
Make songs, covers and music videos on your own PC with YuE2. Editable scores, stems, voices and LoRA training. Windows, macOS, Linux and Docker.
Contributing Activity Custom properties Stars
8 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,548 Commits 1,548 Commits Folders and files
.github/ workflows .github/ workflows app app browser-tests browser-tests docs docs dsp dsp engine-cpp engine-cpp engine-pictures engine-pictures engine engine examples examples linux linux macos macos scripts scripts tests tests tools tools voice voice windows windows .dockerignore .dockerignore .gitattributes .gitattributes .gitignore .gitignore CHANGELOG.md CHANGELOG.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE.md LICENSE.md README.ar.md README.ar.md README.de.md README.de.md README.es.md README.es.md README.fr.md README.fr.md README.it.md README.it.md README.ja.md README.ja.md README.ko.md README.ko.md README.md README.md README.nl.md README.nl.md README.pt.md README.pt.md README.ru.md README.ru.md README.zh-CN.md README.zh-CN.md README.zh-TW.md README.zh-TW.md THIRD_PARTY_NOTICES.md THIRD_PARTY_NOTICES.md VERSION VERSION compose.cpp-build.yml compose.cpp-build.yml compose.cpp.yml compose.cpp.yml compose.override.yml.example compose.override.yml.example compose.split.yml compose.split.yml compose.yml compose.yml eslint.config.mjs eslint.config.mjs pytest.ini pytest.ini requirements-dev.txt requirements-dev.txt requirements.txt requirements.txt View all files Repository files navigation
Full songs with an editable score, made with YuE2 on your own GPU.
English · Deutsch · Español · Français · Italiano · Nederlands · Português · Русский · 日本語 · 한국어 · 简体中文 · 繁體中文 · العربية
Watch the 4-minute feature tour on YouTube (1440p) — all music in the video was created locally in Yeufonic.
⭐ Enjoying Yeufonic? Star it on GitHub : it helps other people find it.
A web interface for YuE2 , the open music
model. Write a song from a prompt, or cover your own recording. Create a local LoRA trained on
a corpus of music. Edit the score either way, then pull the stems out of the result.
Song from a prompt: write a score plan from a style and lyrics, edit it, render it.
Choose your engine: ComfyUI with the YuE2 nodes, or yue2.cpp (GGUF) for smaller GPUs.
Cover a recording: transcribe your song, change its melody and chords, render a new version. Or cover one of your own takes, with its score and words.
Instrumentals: build the structure section by section, or play a recording's score.
Record a tune: sing, hum or play one on an instrument, and expand a few bars into a whole song.
MIDI import for covers and instrumentals: MIDI editing with piano roll and sf2.
Style LoRAs: use published ones, or, with the ComfyUI engine, train your own from a folder of songs.
Recorded voices: train a voice from your own singing or a corpus's singer, and have any take sung in it (Docker and Windows); see Recorded voices .
Jam: give your takes another spin without stopping the music: change the sound, mood, tempo or singer, roll short passes that keep the song's melody and chords, and keep the one you like; see Jam .
Refine: clean the artefacts a neural render can leave (squeaks, whistles, a glassy shimmer, hiss) out of any take, and compare the original, the refined take and what was taken out, with a spectrogram and loops that follow the settings as you change them; see Refine .
Karaoke (experimental): render cover backing tracks without a lead vocal or promote any separated instruments stem into a karaoke take, filter them separately in the library, force-align lyrics directly to the vocal waveform across 1,130+ languages with Sync to audio (MMS-FA + uroman), sing along with the Karaoke visualiser (including an optional Guide vocal cue with a hover mixing-desk balance fader), and export synced Karaoke MP4 videos with custom backgrounds, titles, and countdown timers; see Karaoke backing tracks .
Lyrics: draft them from a sentence, or extract them from a recording.
Duets: cue a man, a woman or both for any lines of the lyrics, and the melody is set where that voice sings.
Music videos: make a video for any take: a singer whose lips follow the words, scenes that tell a story, and cuts in time with the music, all made on your own PC (NVIDIA card, ComfyUI engine); see Music videos .
Languages: the app and its user guide in sixteen languages, machine-translated: English (US and UK), Simplified and Traditional Chinese, Japanese, Korean, German, Dutch, French, Italian, Russian, Spanish (Spain and Latin America), Portuguese (Brazil and Portugal) and Arabic.
Vintage mastering rack: a skeuomorphic channel strip with Master and Vocal buses (live Vocal/Backing volume balance and Solo, automatic reuse of kept recorded-voice halves or separated stems), DS-201 Noise Suppressor & Gate (adaptive broadband de-noiser plus sidechain-filtered expander/hysteresis gate), a 1073-style EQ, a seven-band parametric equalizer over a live spectrum, 76-LN compressor, 501 Chorus Echo (multi-head tape delay with Sound-on-Sound and BPM Sync, BBD stereo chorus, and 3-spring tank reverb), stereo imager, 480L Mastering Reverb , and 670 limiter with tube warmth, running in Rust WebAssembly with automatic Web Audio fallback.
3D Space: a module of the mastering rack that places a take around you on headphones, from the mix or stem by stem, and saves it for headphones or as 5.1 (FLAC or AC-3) for surround speakers.
Desktop windows: studios, editors, and utility panels open as draggable, 8-way resizable floating windows with Aero edge snapping, unified top-right minimise/maximise/close controls, a left-aligned multi-window switcher dock above the player, and remembered geometry so you can work across multiple tools (such as Refine and the Mastering Rack) side by side.
An MCP server (off by default): let an AI agent such as Claude Code make songs, covers and instrumentals, sing them in your recorded voices, add vocal harmony, try them other ways, jam on them, give them pictures, gather them into playlists and tidy the library, in your own words. See Using Yeufonic from an AI agent .
Stems: split any take into vocals, drums, bass and more, or into vocals and a backing track, using either classic Demucs or optional RoFormer (BS-RoFormer and Mel-Band RoFormer Karaoke to preserve backing vocals), and promote an instruments stem straight into a karaoke take.
For a DAW: save a take as one zip of its audio, stems, MIDI, score and chord chart.
A library: spaces, stars, and every take's settings kept so it can be made again.
A take panel and an editor: the left panel shows how the selected take was made, and a large
window, in three columns or as steps, is where takes are made and changed.
Song art: Create song/album art using local models (Flux.2, Gemma), or for better quality plug in your own external LLM API
Windows without Docker: an installer that sets it all up natively, for people who would
rather not use Docker.
macOS: a disk image for Macs with Apple silicon that sets it all up natively, running on the
Mac's GPU through Metal, with either engine, LoRA training, style LoRAs and recorded voices. It is much
slower than an NVIDIA card: see
yeufonic.com/macos .
Native Linux: Install Yeufonic without Docker. See Native Linux .
Docker (Linux and Windows WSL2): Install and run Yeufonic in Docker. See Quick start .
Install, update, change : the one step for each, on every platform.
Example LoRAs and songs generated with Yeufonic: examples
Everything runs on one machine, in two parts: the app and the engine. With Docker they are two
containers; the Windows installer runs the same two natively. No cloud and no accounts; an
external LLM for lyrics is optional.
browser -> app (this project) http://localhost:8090
|
v
engine (ComfyUI + the YuE2 nodes, or yue2.cpp) owns the GPU
Install, update, change
Install
Update
Change the engine, model size or add-ons
Windows
Run Yeufonic-Setup-<version>.exe from the latest release ( more )
Run the newer installer. The app offers it when there is one
Run the installer again and choose differently
Native Linux
Run yeufonic-<version>-linux-x86_64.run from the latest release ( more )
Run the newer .run
yeufonic setup
Mac
Drag Yeufonic.app from the disk image into Applications ( more )
Drag the newer app over it
Quit Yeufonic, then bash /Applications/Yeufonic.app/Contents/Resources/setup.sh with what to change, such as --engine yue2cpp
Docker
git clone , sh scripts/fetch-models.sh , docker compose up -d --build ( more )
git pull && docker compose up -d --build
sh scripts/fetch-models.sh with what to change, such as --cpp or --low-vram , then docker compose up -d --build
An update keeps your library, settings, LoRAs, models and choices, and downloads only what changed.
If you enjoy using this app, then please give it a ⭐️, and if you want to buy me a coffee, then please use Buy Me a Coffee .
Covering a recording: the editor window on its Score page, with the transcribed score and its chord
chart:
The library at the window's full width with comfy cards, and the take panel on the left showing how the selected
take was made. The cards are wider, with room for more of the title and prompt; hover over a card's title, settings or
prompt to read all of it. Compact cards are what you start with, and the chevron beside the panel
folds it away:
The same in the Light theme, one of five in Settings → Theme:
Writing a song from a prompt, in the editor's three columns:
Writing an instrumental, with the structure built section by section:
Vocal harmony on the words you choose: a third above on most of a chorus, a third below only on the ends of its
lines:
Organising playlists and liked songs: gather favourite takes into custom collections, browse starred tracks, sort columns by clicking their headers, and jump directly to any track's space in the library:
To hear what it makes, there are example songs in examples , made with style LoRAs
trained in the app. They play on that page, and the MP3s can be downloaded.
Cover a recording. Upload a song, transcribe it once, edit the melody and chords, render.
Or pick a song from one of your corpora: its analysis already has the score and the words.
Or one of your own takes (Save → Use as a recording ), with its score and words, in no extra space.
You can also bring any uploaded recording straight into the library a

[truncated]
