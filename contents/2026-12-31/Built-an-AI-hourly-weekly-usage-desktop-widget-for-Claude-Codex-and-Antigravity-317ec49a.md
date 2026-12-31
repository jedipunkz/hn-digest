---
source: "https://github.com/Hilo-Inc/ai-cli-usage"
hn_url: "https://news.ycombinator.com/item?id=51127221"
title: "Built an AI hourly/weekly usage desktop widget for Claude, Codex and Antigravity"
article_title: "GitHub - Hilo-Inc/ai-cli-usage: Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity) · GitHub"
image: "https://opengraph.githubassets.com/201266e1a6b0251c8e4e1d20f7852d50a65a62cc901fed73db29a7c1b08d550a/Hilo-Inc/ai-cli-usage"
author: "Kazamai"
captured_at: "2026-12-31T02:12:33Z"
capture_tool: "hn-digest"
hn_id: 51127221
score: 2
comments: 1
posted_at: "2026-12-31T01:20:17Z"
tags:
  - hacker-news
---

# Built an AI hourly/weekly usage desktop widget for Claude, Codex and Antigravity

- HN: [51127221](https://news.ycombinator.com/item?id=51127221)
- Source: [github.com](https://github.com/Hilo-Inc/ai-cli-usage)
- Score: 2
- Comments: 1
- Posted: 2026-12-31T01:20:17Z

## Translation

Title: Built an AI hourly/weekly usage desktop widget for Claude, Codex and Antigravity
Article title: GitHub - Hilo-Inc/ai-cli-usage: Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity) · GitHub
Description: Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity) - Hilo-Inc/ai-cli-usage

Article text:
GitHub - Hilo-Inc/ai-cli-usage: Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity) · GitHub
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
Hilo-Inc
ai-cli-usage Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity)
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
20 Commits 20 Commits Folders and files
Models Models Native Native Services Services docs docs macos macos tests/ CliUsageWidget.Tests tests/ CliUsageWidget.Tests .gitignore .gitignore App.xaml App.xaml App.xaml.cs App.xaml.cs CliUsageWidget.csproj CliUsageWidget.csproj LICENSE LICENSE MainWindow.xaml MainWindow.xaml MainWindow.xaml.cs MainWindow.xaml.cs README.md README.md TaskbarPanelWindow.xaml TaskbarPanelWindow.xaml TaskbarPanelWindow.xaml.cs TaskbarPanelWindow.xaml.cs app.manifest app.manifest View all files Repository files navigation
CLI Usage Widget (Windows 11 & macOS)
Shown on Windows 11. Open the full video
Download:
Windows 11 (.exe) ·
macOS 13+ (.zip)
A lightweight native floating desktop widget that auto-detects your installed AI CLIs and displays live 5-hour session and weekly remaining usage with reset countdowns.
Both apps show the same cards, themes and settings, and use the same settings.json format.
Supported CLIs (Auto-Detected)
Claude Code ( claude ) — reads OAuth session from ~/.claude/.credentials.json (on macOS, from the login Keychain item Claude Code-credentials ) and queries Anthropic's OAuth usage endpoint ( five_hour + seven_day + plan tier badge).
Codex CLI ( codex ) — reads OAuth session from ~/.codex/auth.json and queries ChatGPT's WHAM usage endpoint ( primary_window 5h + secondary_window 7d), with automatic fallback to local ~/.codex/sessions/**/*.jsonl rate-limit snapshots.
Antigravity ( agy ) — runs agy usage --json silently in the background to display both Gemini and Claude & GPT 5-hour and weekly quota pools.
Native translucent backdrop with rounded corners: Windows 11 Acrylic (hidden from Alt+Tab and Taskbar) or macOS vibrancy (no Dock icon, hidden from Cmd+Tab)
In-widget Settings & Themes panel ( ⚙ ) with live preview and 8 built-in themes: Glass , Frost , Tokyo Night , Cyberpunk , Forest , Ocean , Sunset , and Nord
Drag the header bar (Windows) or any empty part of the widget (macOS) to reposition (position persists across restarts)
Pin modes : Float (normal), On Top (always above windows), or Desktop (pinned behind open windows)
One-click Left / Used toggle for % remaining vs % used
Compact strip collapse mode for minimal screen footprint
Taskbar panel (Windows 11): session and weekly usage for each CLI in the free space of the taskbar ( 20% / 10% , session bar above weekly bar), as % left or % used like the rest of the widget
› lasts comfortably until the reset, ›› will be close, ››› runs out before the reset, with the time until empty; no arrow while idle
Each percentage and bar turns to the warning color at 35% left and the danger color at 15%
Hover for details, left-click to show or hide the full widget, right-click for the menu
Hides for fullscreen apps, and while Start is open because Windows then raises the taskbar above other windows
Rename or hide CLIs : give each CLI your own name, or hide it, in Settings; applies to the cards, compact strip, Windows taskbar panel, and tray or menu bar tooltip
System tray icon (Windows) / menu bar icon (macOS) & right-click context menu (Settings & Themes, Theme switcher, Refresh, Pin Mode, Auto-Refresh Interval, Start with Windows / Start at Login, Reset Position, Exit)
Hover any progress bar for exact percentages and local reset timestamps
Download the latest CliUsageWidget.exe (or zip archive) from the Releases page.
Move it to a permanent folder of your choice (for example, C:\Users\<you>\AppData\Local\Programs\CliUsageWidget\ ).
Double-click CliUsageWidget.exe to launch.
If you downloaded a framework-dependent build and Windows prompts for a runtime, install the .NET 9 Desktop Runtime (x64) .
If Windows SmartScreen appears for an unsigned binary, click More info → Run anyway .
(Optional) Click the ⚙ icon (or right-click the widget / system tray icon) and enable Start with Windows .
Prerequisites
Windows 11 (Windows 10 also works, without native Acrylic/rounded DWM chrome)
git clone https: // github.com / Hilo - Inc / ai - cli - usage.git
cd ai - cli - usage
dotnet build - c Release
.\bin\Release\net9. 0 - windows\ CliUsageWidget.exe
Run the Tests
dotnet test tests / CliUsageWidget.Tests
Publish a Standalone Single-File EXE
To produce a portable self-contained CliUsageWidget.exe that does not require the .NET runtime to be installed on the target machine:
dotnet publish - c Release - r win - x64 -- self - contained true - p:PublishSingleFile = true - p:IncludeNativeLibrariesForSelfExtract = true
The standalone executable will be output to bin\Release\net9.0-windows\win-x64\publish\CliUsageWidget.exe .
Download CliUsageWidget-1.2.1-macos-universal.zip (Apple silicon and Intel).
Unzip it and move CliUsageWidget.app to /Applications .
Open it. The app is not notarized, so macOS blocks the first launch: go to System Settings → Privacy & Security and click Open Anyway .
(Optional) Click the menu bar icon and enable Start at Login .
Prerequisites
macOS 13 Ventura or later
Xcode 15+ or the Xcode Command Line Tools ( xcode-select --install ) for the Swift toolchain
git clone https://github.com/Hilo-Inc/ai-cli-usage.git
cd ai-cli-usage/macos
./build-app.sh
open dist/CliUsageWidget.app
build-app.sh compiles a release build, generates the app icon, and assembles an ad-hoc signed dist/CliUsageWidget.app for your Mac's architecture. Run UNIVERSAL=1 ./build-app.sh for a universal (Apple silicon + Intel) app; that requires full Xcode. Move the app to /Applications before enabling Start at Login , so the login item points at a permanent location.
The widget appears in the top-right corner and adds a three-bar icon to the menu bar. Click the menu bar icon, or right-click the widget, for the full menu. The ✕ button hides the widget; choose Show / Bring to Front from the menu bar icon to bring it back.
macOS has no counterpart to the Windows taskbar panel: the menu bar is too crowded for it. For a small always-visible readout, use the Compact layout with the On Top pin mode.
Claude Code credentials live in the login Keychain on macOS. The widget reads them through /usr/bin/security , the same tool Claude Code uses, so it does not show its own Keychain prompt. If the token has expired, run claude once to refresh it.
CLI detection searches your PATH plus the usual install locations ( ~/.local/bin , /opt/homebrew/bin , /usr/local/bin , ~/.npm-global/bin , ~/.bun/bin , ~/.volta/bin , nvm's Node versions), because apps launched from Finder do not inherit your shell's PATH .
Pin to Desktop places the widget just above the desktop icons and behind all app windows, on every Space.
The app is not notarized. If you download a build rather than compiling it yourself, macOS Gatekeeper will block the first launch; allow it under System Settings → Privacy & Security → Open Anyway .
cd macos
swift test # unit tests for parsing, formatting, settings and themes
swift run CliUsageWidget # run without bundling (Start at Login is unavailable)
swift run CliUsageWidget --snapshot out.png # render the widget to a PNG with sample data
--snapshot also accepts --view cards|compact|settings , --theme <id> , --used , and --live (query the installed CLIs instead of using sample data). --rename <cli>=<name> and --hide <cli> preview custom names and hidden CLIs.
The package has two targets: CliUsageCore (models, themes, settings, CLI detection, and usage providers, with no UI dependencies) and CliUsageWidget (the AppKit panel, SwiftUI views and menu bar item).
Settings (theme, layout, window position, pin mode, display mode, refresh interval, and CLI names and visibility) are saved automatically to:
Windows: %LOCALAPPDATA%\CliUsageWidget\settings.json
macOS: ~/Library/Application Support/CliUsageWidget/settings.json
License
Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity)
Readme MIT license Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity) - Hilo-Inc/ai-cli-usage

GitHub - Hilo-Inc/ai-cli-usage: Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity) · GitHub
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
Hilo-Inc
ai-cli-usage Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity)
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
20 Commits 20 Commits Folders and files
Models Models Native Native Services Services docs docs macos macos tests/ CliUsageWidget.Tests tests/ CliUsageWidget.Tests .gitignore .gitignore App.xaml App.xaml App.xaml.cs App.xaml.cs CliUsageWidget.csproj CliUsageWidget.csproj LICENSE LICENSE MainWindow.xaml MainWindow.xaml MainWindow.xaml.cs MainWindow.xaml.cs README.md README.md TaskbarPanelWindow.xaml TaskbarPanelWindow.xaml TaskbarPanelWindow.xaml.cs TaskbarPanelWindow.xaml.cs app.manifest app.manifest View all files Repository files navigation
CLI Usage Widget (Windows 11 & macOS)
Shown on Windows 11. Open the full video
Download:
Windows 11 (.exe) ·
macOS 13+ (.zip)
A lightweight native floating desktop widget that auto-detects your installed AI CLIs and displays live 5-hour session and weekly remaining usage with reset countdowns.
Both apps show the same cards, themes and settings, and use the same settings.json format.
Supported CLIs (Auto-Detected)
Claude Code ( claude ) — reads OAuth session from ~/.claude/.credentials.json (on macOS, from the login Keychain item Claude Code-credentials ) and queries Anthropic's OAuth usage endpoint ( five_hour + seven_day + plan tier badge).
Codex CLI ( codex ) — reads OAuth session from ~/.codex/auth.json and queries ChatGPT's WHAM usage endpoint ( primary_window 5h + secondary_window 7d), with automatic fallback to local ~/.codex/sessions/**/*.jsonl rate-limit snapshots.
Antigravity ( agy ) — runs agy usage --json silently in the background to display both Gemini and Claude & GPT 5-hour and weekly quota pools.
Native translucent backdrop with rounded corners: Windows 11 Acrylic (hidden from Alt+Tab and Taskbar) or macOS vibrancy (no Dock icon, hidden from Cmd+Tab)
In-widget Settings & Themes panel ( ⚙ ) with live preview and 8 built-in themes: Glass , Frost , Tokyo Night , Cyberpunk , Forest , Ocean , Sunset , and Nord
Drag the header bar (Windows) or any empty part of the widget (macOS) to reposition (position persists across restarts)
Pin modes : Float (normal), On Top (always above windows), or Desktop (pinned behind open windows)
One-click Left / Used toggle for % remaining vs % used
Compact strip collapse mode for minimal screen footprint
Taskbar panel (Windows 11): session and weekly usage for each CLI in the free space of the taskbar ( 20% / 10% , session bar above weekly bar), as % left or % used like the rest of the widget
› lasts comfortably until the reset, ›› will be close, ››› runs out before the reset, with the time until empty; no arrow while idle
Each percentage and bar turns to the warning color at 35% left and the danger color at 15%
Hover for details, left-click to show or hide the full widget, right-click for the menu
Hides for fullscreen apps, and while Start is open because Windows then raises the taskbar above other windows
Rename or hide CLIs : give each CLI your own name, or hide it, in Settings; applies to the cards, compact strip, Windows taskbar panel, and tray or menu bar tooltip
System tray icon (Windows) / menu bar icon (macOS) & right-click context menu (Settings & Themes, Theme switcher, Refresh, Pin Mode, Auto-Refresh Interval, Start with Windows / Start at Login, Reset Position, Exit)
Hover any progress bar for exact percentages and local reset timestamps
Download the latest CliUsageWidget.exe (or zip archive) from the Releases page.
Move it to a permanent folder of your choice (for example, C:\Users\<you>\AppData\Local\Programs\CliUsageWidget\ ).
Double-click CliUsageWidget.exe to launch.
If you downloaded a framework-dependent build and Windows prompts for a runtime, install the .NET 9 Desktop Runtime (x64) .
If Windows SmartScreen appears for an unsigned binary, click More info → Run anyway .
(Optional) Click the ⚙ icon (or right-click the widget / system tray icon) and enable Start with Windows .
Prerequisites
Windows 11 (Windows 10 also works, without native Acrylic/rounded DWM chrome)
git clone https: // github.com / Hilo - Inc / ai - cli - usage.git
cd ai - cli - usage
dotnet build - c Release
.\bin\Release\net9. 0 - windows\ CliUsageWidget.exe
Run the Tests
dotnet test tests / CliUsageWidget.Tests
Publish a Standalone Single-File EXE
To produce a portable self-contained CliUsageWidget.exe that does not require the .NET runtime to be installed on the target machine:
dotnet publish - c Release - r win - x64 -- self - contained true - p:PublishSingleFile = true - p:IncludeNativeLibrariesForSelfExtract = true
The standalone executable will be output to bin\Release\net9.0-windows\win-x64\publish\CliUsageWidget.exe .
Download CliUsageWidget-1.2.1-macos-universal.zip (Apple silicon and Intel).
Unzip it and move CliUsageWidget.app to /Applications .
Open it. The app is not notarized, so macOS blocks the first launch: go to System Settings → Privacy & Security and click Open Anyway .
(Optional) Click the menu bar icon and enable Start at Login .
Prerequisites
macOS 13 Ventura or later
Xcode 15+ or the Xcode Command Line Tools ( xcode-select --install ) for the Swift toolchain
git clone https://github.com/Hilo-Inc/ai-cli-usage.git
cd ai-cli-usage/macos
./build-app.sh
open dist/CliUsageWidget.app
build-app.sh compiles a release build, generates the app icon, and assembles an ad-hoc signed dist/CliUsageWidget.app for your Mac's architecture. Run UNIVERSAL=1 ./build-app.sh for a universal (Apple silicon + Intel) app; that requires full Xcode. Move the app to /Applications before enabling Start at Login , so the login item points at a permanent location.
The widget appears in the top-right corner and adds a three-bar icon to the menu bar. Click the menu bar icon, or right-click the widget, for the full menu. The ✕ button hides the widget; choose Show / Bring to Front from the menu bar icon to bring it back.
macOS has no counterpart to the Windows taskbar panel: the menu bar is too crowded for it. For a small always-visible readout, use the Compact layout with the On Top pin mode.
Claude Code credentials live in the login Keychain on macOS. The widget reads them through /usr/bin/security , the same tool Claude Code uses, so it does not show its own Keychain prompt. If the token has expired, run claude once to refresh it.
CLI detection searches your PATH plus the usual install locations ( ~/.local/bin , /opt/homebrew/bin , /usr/local/bin , ~/.npm-global/bin , ~/.bun/bin , ~/.volta/bin , nvm's Node versions), because apps launched from Finder do not inherit your shell's PATH .
Pin to Desktop places the widget just above the desktop icons and behind all app windows, on every Space.
The app is not notarized. If you download a build rather than compiling it yourself, macOS Gatekeeper will block the first launch; allow it under System Settings → Privacy & Security → Open Anyway .
cd macos
swift test # unit tests for parsing, formatting, settings and themes
swift run CliUsageWidget # run without bundling (Start at Login is unavailable)
swift run CliUsageWidget --snapshot out.png # render the widget to a PNG with sample data
--snapshot also accepts --view cards|compact|settings , --theme <id> , --used , and --live (query the installed CLIs instead of using sample data). --rename <cli>=<name> and --hide <cli> preview custom names and hidden CLIs.
The package has two targets: CliUsageCore (models, themes, settings, CLI detection, and usage providers, with no UI dependencies) and CliUsageWidget (the AppKit panel, SwiftUI views and menu bar item).
Settings (theme, layout, window position, pin mode, display mode, refresh interval, and CLI names and visibility) are saved automatically to:
Windows: %LOCALAPPDATA%\CliUsageWidget\settings.json
macOS: ~/Library/Application Support/CliUsageWidget/settings.json
License
Windows 11 floating desktop widget displaying 5-hour session and weekly remaining usage for installed AI CLIs (Claude Code, Codex CLI, Antigravity)
Readme MIT license Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
