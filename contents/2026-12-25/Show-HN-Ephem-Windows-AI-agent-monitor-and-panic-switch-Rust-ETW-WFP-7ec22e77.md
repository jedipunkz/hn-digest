---
source: "https://github.com/ZainYoussef/Ephem"
hn_url: "https://news.ycombinator.com/item?id=51048426"
title: "Show HN: Ephem – Windows AI agent monitor and panic switch (Rust, ETW/WFP)"
article_title: "GitHub - ZainYoussef/Ephem: Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules. · GitHub"
image: "https://opengraph.githubassets.com/19834e4d254be32565ee6643aa254937f4fc7b6980e2e7d1a13e921d0be7f7d4/ZainYoussef/Ephem"
author: "xtwiixx"
captured_at: "2026-12-25T12:03:29Z"
capture_tool: "hn-digest"
hn_id: 51048426
score: 1
comments: 1
posted_at: "2026-12-25T11:30:14Z"
tags:
  - hacker-news
---

# Show HN: Ephem – Windows AI agent monitor and panic switch (Rust, ETW/WFP)

- HN: [51048426](https://news.ycombinator.com/item?id=51048426)
- Source: [github.com](https://github.com/ZainYoussef/Ephem)
- Score: 1
- Comments: 1
- Posted: 2026-12-25T11:30:14Z

## Translation

Title: Show HN: Ephem – Windows AI agent monitor and panic switch (Rust, ETW/WFP)
Article title: GitHub - ZainYoussef/Ephem: Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules. · GitHub
Description: Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules. - ZainYoussef/Ephem

Article text:
GitHub - ZainYoussef/Ephem: Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules. · GitHub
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
ZainYoussef
Ephem Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules.
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
7 Commits 7 Commits Folders and files
.github/ workflows .github/ workflows assets assets crates crates scripts scripts .gitattributes .gitattributes .gitignore .gitignore Cargo.lock Cargo.lock Cargo.toml Cargo.toml README.ar.md README.ar.md README.md README.md README.zh-CN.md README.zh-CN.md README.zh-TW.md README.zh-TW.md rules.toml rules.toml View all files Repository files navigation
English ·
العربية ·
简体中文 ·
繁體中文
Windows AI Agent Monitor, Auditor & Panic Switch.
See what AI coding agents (Claude Code, Codex, Aider, Antigravity, custom Python/Node agents) actually do on your machine—process trees, file reads/writes/deletes, network connections—and freeze, kill, or isolate them in one click.
⬇ Download Latest Release ( ephem.exe ) · No installer required · Run as Administrator · v0.1
Scope: Ephem is a user-space monitor and response tool built on ETW and dynamic WFP—not a kernel minifilter, antivirus/EDR, or TLS proxy. It observes events after Windows emits them and lets you stop follow-up damage fast.
Simulated UI walkthrough: self_test_agent.py → .env alert → Ctrl+Alt+Shift+K freeze → dynamic WFP cut & restore
AI coding agents spawn shells, install packages, edit configs, and hit external APIs autonomously. Ephem sits quietly in your Windows system tray at ~22–32 MB RAM and gives you:
Full process-tree tracking: Matches configured agents (and their descendants) across Kernel-Process , Kernel-File , Kernel-Network , and DNS-Client ETW providers—even when a parent exits early.
Plain-English timeline & live rules: Watch file access, child commands, outbound connections, and rule alerts in real time. Edit matchers and rules inside the Rules & Network Cuts tab with instant reload (no restart).
One-click containment & panic switch: Freeze , Resume , or Kill an entire agent tree ( Ctrl+Alt+Shift+K globally), or cut outbound network access via crash-safe dynamic Windows Filtering Platform (WFP) filters (auto-removed when Ephem exits or crashes).
Zero idle GPU bloat: The Timeline viewer runs as a separate on-demand --viewer process—closing the window immediately frees ~88–122 MB of graphics/UI memory while the tray daemon keeps watching.
Local JSONL audit logs: Export on demand or enable continuous rotated recording with pattern-based secret redaction on recognized process-start command lines.
flowchart LR
ETW["Windows ETW<br/>(Process / File / Net / DNS)"] --> PF["Lock-free PidFilter"]
PF --> TDH["TDH Decoder"]
TDH --> R["Router & Rules Engine<br/>(ArcSwap hot reload)"]
R --> S["Bounded Ring Store<br/>+ JSONL Exporter"]
R --> CTRL["Process Control<br/>& Dynamic WFP"]
S <-->|"Hardened Named Pipe<br/>(ACL + client PID check)"| UI["On-demand --viewer<br/>(egui, exits on close)"]
Loading
Hardened IPC: Single-instance overlapped named pipe ( \\.\pipe\Ephem.IPC.v1 ) restricted to SYSTEM and Administrators , verifying the client PID matches the daemon-spawned viewer.
Safety guardrails: Enforces critical-OS and self-executable denylists both at tracking time and on the verified open handle before suspend/terminate. Resume tracks the exact ProcessKey s Ephem itself suspended.
Download: Grab ephem.exe (and optional rules.toml ) from the Latest Release . No installer required.
Launch: Run ephem.exe and accept the UAC prompt (Administrator is required for live ETW and WFP).
Default launch opens the Timeline viewer immediately.
Start hidden in the system tray with .\ephem.exe --tray (alias: --minimized ).
Config lookup order: --rules <PATH> → rules.toml beside ephem.exe → .\rules.toml → embedded defaults.
Badge
Meaning
🟢 Green check
Monitoring (idle)
🟡 Amber dot
Monitoring (1+ active agent sessions)
🔴 Red !
Agent session frozen ( Right-click to resume ) or dynamic WFP network cut active
⚪ Gray pause
Monitoring paused
Left-click opens or focuses the Timeline viewer.
Right-click gives quick access to Resume All Frozen (N) (when frozen), Freeze All , Kill All , Restore All Networks , Pause / Resume , Synthetic Input Hook (Opt-In) , Reload rules , Export JSONL , Safe Self-Test , and Exit Ephem .
Exiting while an agent is frozen prompts Yes (resume all then exit), No (exit leaving frozen—restarting Ephem will not remember previously frozen PIDs), or Cancel .
Built-in Matchers & Default Rules
Starter matchers in rules.toml :
Default rules cover sensitive file reads/writes/deletes ( .env , .ssh , *.pem , credentials JSON, .aws/credentials , .npmrc , .pypirc , Startup folder, .git/config ), suspicious downloaders ( curl , certutil , bitsadmin , PowerShell, mshta ), persistence commands ( schtasks , reg , sc ), unusual outbound ports ( 4444 , 5555 , 6667 , 9001 ), and split shutdown rules ( system-shutdown-cli , powershell-shutdown-command ).
All shipped defaults use non-destructive alert or log actions. Auto suspend_tree , kill_tree , and cut_network_and_alert are opt-in.
Rules editing note: Clicking Save & Apply in the UI validates, creates a one-time .bak backup on first overwrite, writes atomically, and hot-reloads the router. Inline TOML # comments are dropped on rewrite (preserved in the .bak ).
Key [general] settings in rules.toml :
Continuous export flushes and syncs on Critical alerts. Redaction is pattern-based (Bearer tokens, common --api-key / --token / --secret / --password flags, and KEY / TOKEN / SECRET / PASSWORD=... tokens) and limited to process-start command lines—review logs before sharing.
Ephem includes a built-in Rust self-test (offline 127.0.0.1 loopback + temporary %TEMP% sandbox). Trigger it from Run Safe Self-Test in the viewer/tray or directly from a terminal (manifested release builds prompt UAC) :
.\ ephem.exe -- self - test
Note: The default Ephem Self-Test matcher checks exe = ["ephem.exe"] with cmdline_contains = ["--self-test"] . If you rename ephem.exe , update that matcher in rules.toml . Because Ephem refuses to freeze, kill, or WFP-block its own executable path, the built-in self-test verifies telemetry and alerts .
Measured on Windows 10/11 release builds during active Antigravity sessions (reference observations, not guarantees):
Reactive user-space monitoring: ETW fires after Windows dispatches an operation; Ephem detects and reacts rather than intercepting reads before they occur.
No content or TLS inspection: Records file paths and network metadata only—never file contents or HTTPS payloads.
Exe-wide WFP network cuts: Blocking node.exe or python.exe blocks outbound connections for all processes using that executable path. The active socket-reset helper targets established/connecting IPv4 TCP sockets for tracked PIDs (not IPv6 or UDP).
Best-effort DNS & process coverage: DNS correlation uses a short-lived cache; protected processes, lost events, or very short-lived races can leave gaps.
Pause vs. Exit: Pausing suppresses event publication and rule evaluation while keeping tracking/caches warm. Use Exit Ephem to stop the ETW session.
Unsigned binary: Release builds are currently unsigned and may trigger Windows SmartScreen warnings.
Requires Windows 10/11, Rust stable ( x86_64-pc-windows-msvc ), and Visual Studio Build Tools (C++ workload + Windows SDK).
# Run workspace tests (unelevated)
cargo test -- workspace -- features agent - ui / no - manifest
# Build release binary -> target\release\ephem.exe
cargo build -- release
# Validate starter rules (unelevated)
cargo run - p agent - ui -- features no - manifest -- -- validate - rules -- rules rules.toml
# Headless CLI tracer attached to PowerShell
cargo run - p agent - ui -- features " console,no-manifest " -- -- cli -- rules rules.toml
Dev / QA Helpers
scripts/self_test_agent.py (and .ps1 ) remain in the repo strictly for developer testing of Freeze / Resume / Kill Tree , --spawn-storm , and WFP network cut / restore against a disposable python.exe process.
Dual-licensed under MIT OR Apache-2.0 .
Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules.
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules. - ZainYoussef/Ephem

GitHub - ZainYoussef/Ephem: Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules. · GitHub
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
ZainYoussef
Ephem Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules.
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
7 Commits 7 Commits Folders and files
.github/ workflows .github/ workflows assets assets crates crates scripts scripts .gitattributes .gitattributes .gitignore .gitignore Cargo.lock Cargo.lock Cargo.toml Cargo.toml README.ar.md README.ar.md README.md README.md README.zh-CN.md README.zh-CN.md README.zh-TW.md README.zh-TW.md rules.toml rules.toml View all files Repository files navigation
English ·
العربية ·
简体中文 ·
繁體中文
Windows AI Agent Monitor, Auditor & Panic Switch.
See what AI coding agents (Claude Code, Codex, Aider, Antigravity, custom Python/Node agents) actually do on your machine—process trees, file reads/writes/deletes, network connections—and freeze, kill, or isolate them in one click.
⬇ Download Latest Release ( ephem.exe ) · No installer required · Run as Administrator · v0.1
Scope: Ephem is a user-space monitor and response tool built on ETW and dynamic WFP—not a kernel minifilter, antivirus/EDR, or TLS proxy. It observes events after Windows emits them and lets you stop follow-up damage fast.
Simulated UI walkthrough: self_test_agent.py → .env alert → Ctrl+Alt+Shift+K freeze → dynamic WFP cut & restore
AI coding agents spawn shells, install packages, edit configs, and hit external APIs autonomously. Ephem sits quietly in your Windows system tray at ~22–32 MB RAM and gives you:
Full process-tree tracking: Matches configured agents (and their descendants) across Kernel-Process , Kernel-File , Kernel-Network , and DNS-Client ETW providers—even when a parent exits early.
Plain-English timeline & live rules: Watch file access, child commands, outbound connections, and rule alerts in real time. Edit matchers and rules inside the Rules & Network Cuts tab with instant reload (no restart).
One-click containment & panic switch: Freeze , Resume , or Kill an entire agent tree ( Ctrl+Alt+Shift+K globally), or cut outbound network access via crash-safe dynamic Windows Filtering Platform (WFP) filters (auto-removed when Ephem exits or crashes).
Zero idle GPU bloat: The Timeline viewer runs as a separate on-demand --viewer process—closing the window immediately frees ~88–122 MB of graphics/UI memory while the tray daemon keeps watching.
Local JSONL audit logs: Export on demand or enable continuous rotated recording with pattern-based secret redaction on recognized process-start command lines.
flowchart LR
ETW["Windows ETW<br/>(Process / File / Net / DNS)"] --> PF["Lock-free PidFilter"]
PF --> TDH["TDH Decoder"]
TDH --> R["Router & Rules Engine<br/>(ArcSwap hot reload)"]
R --> S["Bounded Ring Store<br/>+ JSONL Exporter"]
R --> CTRL["Process Control<br/>& Dynamic WFP"]
S <-->|"Hardened Named Pipe<br/>(ACL + client PID check)"| UI["On-demand --viewer<br/>(egui, exits on close)"]
Loading
Hardened IPC: Single-instance overlapped named pipe ( \\.\pipe\Ephem.IPC.v1 ) restricted to SYSTEM and Administrators , verifying the client PID matches the daemon-spawned viewer.
Safety guardrails: Enforces critical-OS and self-executable denylists both at tracking time and on the verified open handle before suspend/terminate. Resume tracks the exact ProcessKey s Ephem itself suspended.
Download: Grab ephem.exe (and optional rules.toml ) from the Latest Release . No installer required.
Launch: Run ephem.exe and accept the UAC prompt (Administrator is required for live ETW and WFP).
Default launch opens the Timeline viewer immediately.
Start hidden in the system tray with .\ephem.exe --tray (alias: --minimized ).
Config lookup order: --rules <PATH> → rules.toml beside ephem.exe → .\rules.toml → embedded defaults.
Badge
Meaning
🟢 Green check
Monitoring (idle)
🟡 Amber dot
Monitoring (1+ active agent sessions)
🔴 Red !
Agent session frozen ( Right-click to resume ) or dynamic WFP network cut active
⚪ Gray pause
Monitoring paused
Left-click opens or focuses the Timeline viewer.
Right-click gives quick access to Resume All Frozen (N) (when frozen), Freeze All , Kill All , Restore All Networks , Pause / Resume , Synthetic Input Hook (Opt-In) , Reload rules , Export JSONL , Safe Self-Test , and Exit Ephem .
Exiting while an agent is frozen prompts Yes (resume all then exit), No (exit leaving frozen—restarting Ephem will not remember previously frozen PIDs), or Cancel .
Built-in Matchers & Default Rules
Starter matchers in rules.toml :
Default rules cover sensitive file reads/writes/deletes ( .env , .ssh , *.pem , credentials JSON, .aws/credentials , .npmrc , .pypirc , Startup folder, .git/config ), suspicious downloaders ( curl , certutil , bitsadmin , PowerShell, mshta ), persistence commands ( schtasks , reg , sc ), unusual outbound ports ( 4444 , 5555 , 6667 , 9001 ), and split shutdown rules ( system-shutdown-cli , powershell-shutdown-command ).
All shipped defaults use non-destructive alert or log actions. Auto suspend_tree , kill_tree , and cut_network_and_alert are opt-in.
Rules editing note: Clicking Save & Apply in the UI validates, creates a one-time .bak backup on first overwrite, writes atomically, and hot-reloads the router. Inline TOML # comments are dropped on rewrite (preserved in the .bak ).
Key [general] settings in rules.toml :
Continuous export flushes and syncs on Critical alerts. Redaction is pattern-based (Bearer tokens, common --api-key / --token / --secret / --password flags, and KEY / TOKEN / SECRET / PASSWORD=... tokens) and limited to process-start command lines—review logs before sharing.
Ephem includes a built-in Rust self-test (offline 127.0.0.1 loopback + temporary %TEMP% sandbox). Trigger it from Run Safe Self-Test in the viewer/tray or directly from a terminal (manifested release builds prompt UAC) :
.\ ephem.exe -- self - test
Note: The default Ephem Self-Test matcher checks exe = ["ephem.exe"] with cmdline_contains = ["--self-test"] . If you rename ephem.exe , update that matcher in rules.toml . Because Ephem refuses to freeze, kill, or WFP-block its own executable path, the built-in self-test verifies telemetry and alerts .
Measured on Windows 10/11 release builds during active Antigravity sessions (reference observations, not guarantees):
Reactive user-space monitoring: ETW fires after Windows dispatches an operation; Ephem detects and reacts rather than intercepting reads before they occur.
No content or TLS inspection: Records file paths and network metadata only—never file contents or HTTPS payloads.
Exe-wide WFP network cuts: Blocking node.exe or python.exe blocks outbound connections for all processes using that executable path. The active socket-reset helper targets established/connecting IPv4 TCP sockets for tracked PIDs (not IPv6 or UDP).
Best-effort DNS & process coverage: DNS correlation uses a short-lived cache; protected processes, lost events, or very short-lived races can leave gaps.
Pause vs. Exit: Pausing suppresses event publication and rule evaluation while keeping tracking/caches warm. Use Exit Ephem to stop the ETW session.
Unsigned binary: Release builds are currently unsigned and may trigger Windows SmartScreen warnings.
Requires Windows 10/11, Rust stable ( x86_64-pc-windows-msvc ), and Visual Studio Build Tools (C++ workload + Windows SDK).
# Run workspace tests (unelevated)
cargo test -- workspace -- features agent - ui / no - manifest
# Build release binary -> target\release\ephem.exe
cargo build -- release
# Validate starter rules (unelevated)
cargo run - p agent - ui -- features no - manifest -- -- validate - rules -- rules rules.toml
# Headless CLI tracer attached to PowerShell
cargo run - p agent - ui -- features " console,no-manifest " -- -- cli -- rules rules.toml
Dev / QA Helpers
scripts/self_test_agent.py (and .ps1 ) remain in the repo strictly for developer testing of Freeze / Resume / Kill Tree , --spawn-storm , and WFP network cut / restore against a disposable python.exe process.
Dual-licensed under MIT OR Apache-2.0 .
Lightweight Rust AI agent monitor & panic switch for Windows. Watch process trees, file access, and network connections via ETW, then freeze, kill, or isolate agents with dynamic WFP rules.
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
