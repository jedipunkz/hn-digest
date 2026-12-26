---
source: "http://github.com/carbongotfound/hench"
hn_url: "https://news.ycombinator.com/item?id=51063163"
title: "Show HN: Hench, a crew of AI bots working with you"
article_title: "GitHub - carbongotfound/hench · GitHub"
image: "https://opengraph.githubassets.com/803be069e57cb06a3096c8e419f872b1f0bb133732e786fd26278b74e05f6d64/carbongotfound/hench"
author: "carbongotfound"
captured_at: "2026-12-26T17:24:55Z"
capture_tool: "hn-digest"
hn_id: 51063163
score: 1
comments: 0
posted_at: "2026-12-26T16:38:12Z"
tags:
  - hacker-news
---

# Show HN: Hench, a crew of AI bots working with you

- HN: [51063163](https://news.ycombinator.com/item?id=51063163)
- Source: [github.com](http://github.com/carbongotfound/hench)
- Score: 1
- Comments: 0
- Posted: 2026-12-26T16:38:12Z

## Translation

Title: Show HN: Hench, a crew of AI bots working with you
Article title: GitHub - carbongotfound/hench · GitHub
Description: Contribute to carbongotfound/hench development by creating an account on GitHub.
HN text: Grok bot had a problem. I couldn't do much after I hit my usage limit. I created my own agent, with a mac mini I already own as the server. I created Hench, a crew of little guys working alongside you, with you, for you. It can work while you are gone, it can work from multiple devices. With Hench, I code a lot with Claude code. Instead of having to SSH into my Mac Mini to run Claude, I use Hench to run Claude Code and tell me when it's done. One of the annoying parts of Hench was that the Bots asked permissions for everything. Now they only stop and ask before buying, sending, deleting for good and a few risky stuff. Hench doesn't have Voice yet and Hench isn't checked by Apple. free and MIT licensed Windows, or a Mac with M1 or newer runs on a Claude or ChatGPT plan, an API key, or a local model

Article text:
GitHub - carbongotfound/hench · GitHub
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
carbongotfound
hench Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.github .github docs docs mac mac test test ui ui vendor vendor win win .gitignore .gitignore AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE LICENSE README.md README.md api.go api.go apps_test.go apps_test.go away.go away.go brain.go brain.go build.sh build.sh consent.go consent.go consent_test.go consent_test.go frame_windows_test.go frame_windows_test.go go.mod go.mod help.go help.go hench_test.go hench_test.go icon.icns icon.icns icon.ico icon.ico install.sh install.sh job.go job.go learn.go learn.go learn_test.go learn_test.go link.go link.go link_test.go link_test.go main.go main.go mcp.go mcp.go plan.go plan.go plat_unix.go plat_unix.go plat_windows.go plat_windows.go providers.go providers.go routines.go routines.go rsrc_windows_amd64.syso rsrc_windows_amd64.syso screen.go screen.go screen_test.go screen_test.go screen_unix_test.go screen_unix_test.go screen_windows.go screen_windows.go store.go store.go tools.go tools.go update.go update.go update_test.go update_test.go vault.go vault.go vault_test.go vault_test.go web.go web.go View all files Repository files navigation
Hench is a small desktop app with a crew of AI bots in it. You tell one what you need, it does the work on your own computer, and it tells you when it's finished. They think with the Claude or ChatGPT plan you already pay for, with an API key, or with a model that runs at home.
Guv
Runs your day and bosses the others around
Snoop
Looks things up and shows where it read them
Kludge
Reads, writes and runs code
Blurb
Writes drafts that sound like you
Smudge
Finds junk, big files and slow startup apps
Budge
Spreadsheets and sums it actually checks
Noggin
Explains things until they stick
Whim
Weird ideas, plus the reason they might fail
Hire who you like, fire who you don't, or make your own.
Windows: Hench-Setup.exe . If Windows says it protected your PC: More info, Run anyway.
Mac (M1 or newer): paste this into Terminal.
curl -fsSL https://raw.githubusercontent.com/carbongotfound/hench/main/install.sh | sh
Or take Hench.dmg . macOS stops that one the first time, because Apple hasn't checked it. Press Done, not Move to Trash , then:
Open it, say your name, and Guv does the rest. If Claude Code or Codex is already on the computer, that's all the setup there is.
When there's a new version, it asks if you want it. It waits until your bots are done, then starts again by itself.
Just a MacBook, a Windows PC or a Mac mini? Everything lives there: the bots, the chats and the window. You're done.
More than one? Pick one to be the brain, best the one that's always on. The others open the same chats and lend the bots their files and commands. "Put that file on my PC" just works.
Put both on the same Tailscale or NordVPN Meshnet. One of the two, not both.
On the brain: Settings, Devices, Get a code.
On the other one: "My bots already live on another computer", or Settings, Devices, Connect.
The brain only listens on Tailscale and Meshnet addresses (port 4647). A code works once, for ten minutes and five guesses. Everything is encrypted with a certificate the other computer pins when it links. Each one has its own key, can be cut off in Settings, and can switch off bot access to itself.
Real work on your computer. Files, commands, documents, spreadsheets, web research.
Use your apps. When there's no command or connection for it, they open the app, press the buttons and type, like you would. You see the bot itself following the mouse, and it waits while you're using the mouse. Password boxes stay yours. macOS asks you to allow it first, and again after an update.
Hand jobs to each other. Guv asks Snoop for prices, Budge does the sums, you get one answer.
Stay on slow jobs. An upload or a render? They wait, and say so when it's finished. Ask "how far is it?" meanwhile and you get an answer.
Routines. "Every weekday at 8, tell me what's due." Or watch a page or a file and only speak up when it changes.
Apps. GitHub, Gmail, Calendar, Drive, Sheets, Notion, Linear and more, plus anything with an MCP server. An app only says it works after Hench has tried it.
Help with themselves. Ask a bot how to set something up in Hench and it links the exact setting. Ask how much of your Claude plan is left and it knows, or look under Settings, Usage limits. From 80% on you get a warning above the message box.
Google makes everybody bring their own key. Hench walks you through it once, for all four. Gmail can read, sort and draft, but not send.
They get on with things. They stop before sending, buying, deleting for good, opening places with passwords, and a few risky tricks. If you already said "send it", there's no card. Buying always needs a clear yes.
What a bot changes outside its own folder keeps its old version for two weeks. The check reads commands, not the insides of a script a bot writes and then runs, so keep an eye on those.
Each bot has its own memory. Correct it once and it sticks. You can read, change and delete all of it under Bot settings, Knows.
Chats, memory, routines and files sit in a folder on your computer, and keys are locked with your Windows account or the Mac's keychain. There's no Hench server and no Hench account. What you write does go to the AI you picked, and so do pictures of your screen when a bot uses it, like with any other AI app, unless that one runs at home.
Windows: %APPDATA%\Hench . Mac: ~/Library/Application Support/Hench .
Go and plain JavaScript, no Electron, everything it needs is in vendor . You need Go 1.27 or newer and makensis . The Mac window needs swiftc , so build that one on a Mac.
./build.sh
go test .
python3 test/window/run.py # clicks through the real window
What is where
brain.go : how a bot thinks, what gets sent, summaries, hand-offs, groups
tools.go : what bots can do. consent.go : when they have to ask
screen.go : using the apps on a screen, with screen_windows.go and mac/screen.swift doing the clicking
job.go : the work itself, on whichever computer it happens
link.go : the brain's side of linking. away.go : the other computer's side
providers.go : Claude Code, Codex, Anthropic, and every OpenAI-style API
routines.go : schedules, watching pages and files, webhooks
learn.go : learning from chats, and a bot's own files. vault.go : names for what's in the vault. help.go : what bots know about Hench. plan.go : how full the Claude plan is
update.go : gets updates from GitHub and installs them when you say yes. win/setup.nsi : the Windows installer. mac/window.swift : the Mac window
plat_windows.go , plat_unix.go : what differs per system
ui/ : the whole interface. avatar.js draws the crew, scene.js the hill, sound.js the beeps, news.js what's new
To put out a version, change version in main.go and push to main . GitHub tests it on a real Mac and a real Windows machine, and only then releases it.
Working on this with an AI? Everything it needs is in AGENTS.md .
In Hench: Settings, Report a bug. It fills in the form for you, or lets a bot write it. Or tell any bot "report this bug". Or open an issue yourself.
MIT, see LICENSE . Use it, change it, sell it, just keep the notice. The fonts have their own license in ui/font-license.txt , the libraries in vendor keep theirs, and the sounds are public domain recordings (CC0).
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Contribute to carbongotfound/hench development by creating an account on GitHub.

Grok bot had a problem. I couldn't do much after I hit my usage limit. I created my own agent, with a mac mini I already own as the server. I created Hench, a crew of little guys working alongside you, with you, for you. It can work while you are gone, it can work from multiple devices. With Hench, I code a lot with Claude code. Instead of having to SSH into my Mac Mini to run Claude, I use Hench to run Claude Code and tell me when it's done. One of the annoying parts of Hench was that the Bots asked permissions for everything. Now they only stop and ask before buying, sending, deleting for good and a few risky stuff. Hench doesn't have Voice yet and Hench isn't checked by Apple. free and MIT licensed Windows, or a Mac with M1 or newer runs on a Claude or ChatGPT plan, an API key, or a local model

GitHub - carbongotfound/hench · GitHub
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
carbongotfound
hench Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.github .github docs docs mac mac test test ui ui vendor vendor win win .gitignore .gitignore AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE LICENSE README.md README.md api.go api.go apps_test.go apps_test.go away.go away.go brain.go brain.go build.sh build.sh consent.go consent.go consent_test.go consent_test.go frame_windows_test.go frame_windows_test.go go.mod go.mod help.go help.go hench_test.go hench_test.go icon.icns icon.icns icon.ico icon.ico install.sh install.sh job.go job.go learn.go learn.go learn_test.go learn_test.go link.go link.go link_test.go link_test.go main.go main.go mcp.go mcp.go plan.go plan.go plat_unix.go plat_unix.go plat_windows.go plat_windows.go providers.go providers.go routines.go routines.go rsrc_windows_amd64.syso rsrc_windows_amd64.syso screen.go screen.go screen_test.go screen_test.go screen_unix_test.go screen_unix_test.go screen_windows.go screen_windows.go store.go store.go tools.go tools.go update.go update.go update_test.go update_test.go vault.go vault.go vault_test.go vault_test.go web.go web.go View all files Repository files navigation
Hench is a small desktop app with a crew of AI bots in it. You tell one what you need, it does the work on your own computer, and it tells you when it's finished. They think with the Claude or ChatGPT plan you already pay for, with an API key, or with a model that runs at home.
Guv
Runs your day and bosses the others around
Snoop
Looks things up and shows where it read them
Kludge
Reads, writes and runs code
Blurb
Writes drafts that sound like you
Smudge
Finds junk, big files and slow startup apps
Budge
Spreadsheets and sums it actually checks
Noggin
Explains things until they stick
Whim
Weird ideas, plus the reason they might fail
Hire who you like, fire who you don't, or make your own.
Windows: Hench-Setup.exe . If Windows says it protected your PC: More info, Run anyway.
Mac (M1 or newer): paste this into Terminal.
curl -fsSL https://raw.githubusercontent.com/carbongotfound/hench/main/install.sh | sh
Or take Hench.dmg . macOS stops that one the first time, because Apple hasn't checked it. Press Done, not Move to Trash , then:
Open it, say your name, and Guv does the rest. If Claude Code or Codex is already on the computer, that's all the setup there is.
When there's a new version, it asks if you want it. It waits until your bots are done, then starts again by itself.
Just a MacBook, a Windows PC or a Mac mini? Everything lives there: the bots, the chats and the window. You're done.
More than one? Pick one to be the brain, best the one that's always on. The others open the same chats and lend the bots their files and commands. "Put that file on my PC" just works.
Put both on the same Tailscale or NordVPN Meshnet. One of the two, not both.
On the brain: Settings, Devices, Get a code.
On the other one: "My bots already live on another computer", or Settings, Devices, Connect.
The brain only listens on Tailscale and Meshnet addresses (port 4647). A code works once, for ten minutes and five guesses. Everything is encrypted with a certificate the other computer pins when it links. Each one has its own key, can be cut off in Settings, and can switch off bot access to itself.
Real work on your computer. Files, commands, documents, spreadsheets, web research.
Use your apps. When there's no command or connection for it, they open the app, press the buttons and type, like you would. You see the bot itself following the mouse, and it waits while you're using the mouse. Password boxes stay yours. macOS asks you to allow it first, and again after an update.
Hand jobs to each other. Guv asks Snoop for prices, Budge does the sums, you get one answer.
Stay on slow jobs. An upload or a render? They wait, and say so when it's finished. Ask "how far is it?" meanwhile and you get an answer.
Routines. "Every weekday at 8, tell me what's due." Or watch a page or a file and only speak up when it changes.
Apps. GitHub, Gmail, Calendar, Drive, Sheets, Notion, Linear and more, plus anything with an MCP server. An app only says it works after Hench has tried it.
Help with themselves. Ask a bot how to set something up in Hench and it links the exact setting. Ask how much of your Claude plan is left and it knows, or look under Settings, Usage limits. From 80% on you get a warning above the message box.
Google makes everybody bring their own key. Hench walks you through it once, for all four. Gmail can read, sort and draft, but not send.
They get on with things. They stop before sending, buying, deleting for good, opening places with passwords, and a few risky tricks. If you already said "send it", there's no card. Buying always needs a clear yes.
What a bot changes outside its own folder keeps its old version for two weeks. The check reads commands, not the insides of a script a bot writes and then runs, so keep an eye on those.
Each bot has its own memory. Correct it once and it sticks. You can read, change and delete all of it under Bot settings, Knows.
Chats, memory, routines and files sit in a folder on your computer, and keys are locked with your Windows account or the Mac's keychain. There's no Hench server and no Hench account. What you write does go to the AI you picked, and so do pictures of your screen when a bot uses it, like with any other AI app, unless that one runs at home.
Windows: %APPDATA%\Hench . Mac: ~/Library/Application Support/Hench .
Go and plain JavaScript, no Electron, everything it needs is in vendor . You need Go 1.27 or newer and makensis . The Mac window needs swiftc , so build that one on a Mac.
./build.sh
go test .
python3 test/window/run.py # clicks through the real window
What is where
brain.go : how a bot thinks, what gets sent, summaries, hand-offs, groups
tools.go : what bots can do. consent.go : when they have to ask
screen.go : using the apps on a screen, with screen_windows.go and mac/screen.swift doing the clicking
job.go : the work itself, on whichever computer it happens
link.go : the brain's side of linking. away.go : the other computer's side
providers.go : Claude Code, Codex, Anthropic, and every OpenAI-style API
routines.go : schedules, watching pages and files, webhooks
learn.go : learning from chats, and a bot's own files. vault.go : names for what's in the vault. help.go : what bots know about Hench. plan.go : how full the Claude plan is
update.go : gets updates from GitHub and installs them when you say yes. win/setup.nsi : the Windows installer. mac/window.swift : the Mac window
plat_windows.go , plat_unix.go : what differs per system
ui/ : the whole interface. avatar.js draws the crew, scene.js the hill, sound.js the beeps, news.js what's new
To put out a version, change version in main.go and push to main . GitHub tests it on a real Mac and a real Windows machine, and only then releases it.
Working on this with an AI? Everything it needs is in AGENTS.md .
In Hench: Settings, Report a bug. It fills in the form for you, or lets a bot write it. Or tell any bot "report this bug". Or open an issue yourself.
MIT, see LICENSE . Use it, change it, sell it, just keep the notice. The fonts have their own license in ui/font-license.txt , the libraries in vendor keep theirs, and the sounds are public domain recordings (CC0).
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
