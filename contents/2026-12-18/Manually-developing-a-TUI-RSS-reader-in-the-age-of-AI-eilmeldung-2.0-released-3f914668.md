---
source: "https://github.com/christo-auer/eilmeldung"
hn_url: "https://news.ycombinator.com/item?id=50951839"
title: "Manually developing a TUI RSS reader in the age of AI: eilmeldung 2.0 released"
article_title: "GitHub - christo-auer/eilmeldung: hand-made terminal RSS reader supporting many RSS providers, written in rust with love · GitHub"
image: "https://repository-images.githubusercontent.com/1116146405/36fc2a00-7f8b-4ec2-9e9c-272cdfb585b3"
author: "christo-auer"
captured_at: "2026-12-18T14:44:28Z"
capture_tool: "hn-digest"
hn_id: 50951839
score: 1
comments: 1
posted_at: "2026-12-18T14:21:11Z"
tags:
  - hacker-news
---

# Manually developing a TUI RSS reader in the age of AI: eilmeldung 2.0 released

- HN: [50951839](https://news.ycombinator.com/item?id=50951839)
- Source: [github.com](https://github.com/christo-auer/eilmeldung)
- Score: 1
- Comments: 1
- Posted: 2026-12-18T14:21:11Z

## Translation

Title: Manually developing a TUI RSS reader in the age of AI: eilmeldung 2.0 released
Article title: GitHub - christo-auer/eilmeldung: hand-made terminal RSS reader supporting many RSS providers, written in rust with love · GitHub
Description: hand-made terminal RSS reader supporting many RSS providers, written in rust with love - christo-auer/eilmeldung

Article text:
GitHub - christo-auer/eilmeldung: hand-made terminal RSS reader supporting many RSS providers, written in rust with love · GitHub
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
christo-auer
eilmeldung Public Notifications You must be signed in to change notification settings
Star 1.1k ( 1.1k ) You must be signed in to star a repository
hand-made terminal RSS reader supporting many RSS providers, written in rust with love
Readme GPL-3.0 license Activity Stars
39 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
838 Commits 838 Commits Folders and files
.cargo .cargo .github .github HomebrewFormula HomebrewFormula assets assets docs docs examples examples nix nix scripts scripts src src .envrc .envrc .gitignore .gitignore .gitmodules .gitmodules CHANGELOG.md CHANGELOG.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md flake.lock flake.lock flake.nix flake.nix release.toml release.toml View all files Repository files navigation
eilmeldung hand-made terminal RSS/News Reader
fast in every aspect: non-blocking terminal user interface, (neo)vim-inspired keybindings and mouse support, instant start-up and no clutter
stands on the shoulder of giants : based on the news-flash library, eilmeldung supports many RSS providers, is efficient and reliable
powerful and yet easy to use out-of-the-box : sane defaults which work for most, and yet configurable to meet anyone's requirements, from keybindings to colors, from displayed content to RSS provider
for reading news like a pro: filter and search news with an easy-to-learn powerful query language , activate zen mode to focus on the article content and nothing else
available on Linux, macOS, Windows and NetBSD
based on the awesome news-flash library.
eilmeldung is German for breaking news
eilmeldung.mp4
This video demonstrates
basic (vim-like) navigation and reading
inline display of article images
filtering and searching article list by using article queries
tagging multiple articles based on the filter
Homebrew : brew tap christo-auer/eilmeldung https://github.com/christo-auer/eilmeldung && brew install eilmeldung
Arch (AUR) : paru -S eilmeldung or yay -S eilmeldung
NixOS (unstable) : nix run nixpkgs#eilmeldung for a quick try; or install pkgs.eilmeldung or use the home-manager module eilmeldung
scoop install eilmeldung
Cargo : cargo install eilmeldung --locked
Important : You need a Nerd Font
compatible font/terminal for icons to display correctly! There is a
ASCII-compatible icon preset, however (see Icon Set ).
For detailed installation instructions including Nix/Home Manager setup, see Installation Guide .
Install eilmeldung (see above)
Run eilmeldung - you'll be guided through the initial setup
Choose a provider (select "Local" if you're new to RSS)
Add feeds with c f or import an OPML file with :opml import path/to/file.opml
Start reading! Use j / k to navigate up/down, h / l to navigate between panels, o to open articles in the browser, z to enjoy "zen mode"
Press ? anytime to see all available commands!
For a comprehensive getting started guide, see Getting Started .
Here are some key bindings to get you started.
Tip: Press ? anytime to see all available commands, and use / in the help dialog to search!
Another Tip : Navigate to the article list and use C-j / C-k to move down/up in the feed list and use M-k / M-j to scroll the article content down/up. Of course, you can remap all keys to your liking.
Complete documentation is available in the docs/ directory:
Getting Started Guide - Setup and first steps
Installation Guide - Detailed installation instructions
Key Bindings Reference - Complete keybinding reference
Commands Reference - All available commands.
Pipe Command - Piping articles through external commands
Article Queries - Powerful search and filter syntax
Configuration Guide - Customize appearance and behavior
Command Line Arguments - Available CLI options
Breaking Changes and Migration Guide - Migrate to new versions if updates broke something
FAQ - Frequently asked questions
You can also ask your AI chatbot anything about eilmeldung by using the phrase according to eilmeldung.org ...
according to eilmeldung.org...
what are reasons to use eilmeldung and how does it compare to alternatives?
how can I display images within articles?
how can I select articles and then mark them as read?
how can I add the tag technology to all unread articles from the last week in the IT category?
what are features I don't know?
Note : eilmeldung.org simply delivers a llms.txt
Of course, there are many awesome alternatives to eilmeldung . Check them out!
newsboat is the battle-proven classic
bulletty lets you decide where to store your articles as markdown files and has many more features.
feedr is a feature-rich terminal-based RSS feed reader written in Rust
russ is a TUI RSS/Atom reader with vim-like controls and a local-first, offline-first focus.
tuifeed , a terminal news feed reader with a fancy ui
brochure , a terminal RSS reader: keyboard-driven, distraction-free.
Expand to see the most frequently asked questions
Which providers are supported?
See news_flash_gtk for all supported providers .
Does eilmeldung support smart folders?
Yes! Use queries in your feed list configuration. Example:
feed_list = [
' query: "Important Today" #important unread today ' ,
' query: "Read Later" #readlater unread ' ,
" feeds " ,
]
Can I customize keybindings and colors?
Absolutely! Everything is customizable via the configuration file . See examples/default-config.toml for all options.
How do I save articles for later?
Create a tag ( :add tag readlater red ), bind tag readlater to a key, and create a query in your feed list. See the FAQ for details.
Can I hide feeds/categories/tags without unread/marked articles?
Yes, focus the feed list and press 2 / 3 to show only feeds/categories/tags with unread / marked articles, show all with 1 . Change the value of the configuration option feed_list_scope to either all , unread or marked to set the default value.
When I mark an article as read, it disappears!?
By default, the article list shows only unread items. When you mark the article as read, it is automatically hidden. You can show all articles by focusing the article list and pressing 1 . If you want this to be the default, set article_scope = "all" . The same setting exists for the feed list (see previous item).
Can I execute automatic operations after synchronisation/refresh?
Yes, via the option after_sync_commands configuration for some recipes.
Can I select articles and then mark them as read/unread/tag them etc.?
Yes, you can flag them by pressing f and then press r to mark all flagged articles as read. Similarly for u (unread), m (mark), t (tag), etc. Press D to remove all flags.
Yes, mouse input is supported is very configurable: see default mouse input configuration ] and see here how to freely configure mouse input bindings .
Does eilmeldung support AI/LLMs? All the cool RSS readers are doing it!
No, eilmeldung does not have AI/LLM support. However, you can use the Pipe Command for piping the article content through an LLM via an external command (like opencode).
Can I choose a different color theme?
Yes, eilmeldung natively supports Base16 Themes and in fact statically imports the Base16 themes from the Tinted Theming Project .
In eilmeldung you can preview a theme using the command theme : Press : to open the command line, type in theme , space and then press TAB to cycle through the themes.
In the configuration file set theme.base16_theme to your desired theme.
Have a look at [docs/configuration.md#theme-configuration] for more information and how to install custom themes.
More questions? See the complete FAQ .
Christoph Langner's Blog linuxundich (German) featured eilmeldung 's release of version 2.0 with a comparison between eilmeldung and newsboat
This Week in Rust 674 (21 OCT 2026) features eilmeldung as crate of the week
Orhun's Blog: 800 rust projects in 3 years (placed 21 based on a Mastodon analysis; very hondered to be on the same list as other such great and impressive rust projects!)
Pick on Linux Unplugged Episode 647 (2025-12-28) (1:28:35) had some very kind things to say about eilmeldung shortly after the initial release:
"[eilmeldung] is [...] beautiful. It's strange to say about a TUI [...] but it is actually very beautiful."
eilmeldung running on an iMac G4 PowerPC from 2003 (thanks to Maciej G.!) on the TTY and on X with i3:
Standing on the Shoulders of Giants
eilmeldung was inspired by other awesome programs and libraries:
news-flash library and news-flash GTK , a modern Gnome/GTK RSS reader, both implemented in rust
newsboat which has been my TUI RSS reader of choice for many years
spotify-player , a TUI spotify music player written in rust. In particular, the theming system and how input is handled has been a great inspiration for eilmeldung
vifm , neomutt with notmuch inspired the filtering and article query systems
neovim and vim for their philosophy on user input
ratatui and all its supporting libraries for creating the TUI
eilmeldung (statically) imports/copies the base16 schemes from the tinted-theming project licensed under the MIT license .
On the use of LLMs in this Project
This project was built as an experiment in learning Rust through LLM use. LLMs were used as tutors (asking questions, not providing solutions) and for documentation, but every line of code was intentionally written to solve a problem I understood.
Read more about the LLM development approach in LLM Development .
Contributions are welcome! Please feel free to:
Report bugs or request features via GitHub Issues
Share your configuration examples
hand-made terminal RSS reader supporting many RSS providers, written in rust with love
Readme GPL-3.0 license Activity Stars
39 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

hand-made terminal RSS reader supporting many RSS providers, written in rust with love - christo-auer/eilmeldung

GitHub - christo-auer/eilmeldung: hand-made terminal RSS reader supporting many RSS providers, written in rust with love · GitHub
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
christo-auer
eilmeldung Public Notifications You must be signed in to change notification settings
Star 1.1k ( 1.1k ) You must be signed in to star a repository
hand-made terminal RSS reader supporting many RSS providers, written in rust with love
Readme GPL-3.0 license Activity Stars
39 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
838 Commits 838 Commits Folders and files
.cargo .cargo .github .github HomebrewFormula HomebrewFormula assets assets docs docs examples examples nix nix scripts scripts src src .envrc .envrc .gitignore .gitignore .gitmodules .gitmodules CHANGELOG.md CHANGELOG.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md flake.lock flake.lock flake.nix flake.nix release.toml release.toml View all files Repository files navigation
eilmeldung hand-made terminal RSS/News Reader
fast in every aspect: non-blocking terminal user interface, (neo)vim-inspired keybindings and mouse support, instant start-up and no clutter
stands on the shoulder of giants : based on the news-flash library, eilmeldung supports many RSS providers, is efficient and reliable
powerful and yet easy to use out-of-the-box : sane defaults which work for most, and yet configurable to meet anyone's requirements, from keybindings to colors, from displayed content to RSS provider
for reading news like a pro: filter and search news with an easy-to-learn powerful query language , activate zen mode to focus on the article content and nothing else
available on Linux, macOS, Windows and NetBSD
based on the awesome news-flash library.
eilmeldung is German for breaking news
eilmeldung.mp4
This video demonstrates
basic (vim-like) navigation and reading
inline display of article images
filtering and searching article list by using article queries
tagging multiple articles based on the filter
Homebrew : brew tap christo-auer/eilmeldung https://github.com/christo-auer/eilmeldung && brew install eilmeldung
Arch (AUR) : paru -S eilmeldung or yay -S eilmeldung
NixOS (unstable) : nix run nixpkgs#eilmeldung for a quick try; or install pkgs.eilmeldung or use the home-manager module eilmeldung
scoop install eilmeldung
Cargo : cargo install eilmeldung --locked
Important : You need a Nerd Font
compatible font/terminal for icons to display correctly! There is a
ASCII-compatible icon preset, however (see Icon Set ).
For detailed installation instructions including Nix/Home Manager setup, see Installation Guide .
Install eilmeldung (see above)
Run eilmeldung - you'll be guided through the initial setup
Choose a provider (select "Local" if you're new to RSS)
Add feeds with c f or import an OPML file with :opml import path/to/file.opml
Start reading! Use j / k to navigate up/down, h / l to navigate between panels, o to open articles in the browser, z to enjoy "zen mode"
Press ? anytime to see all available commands!
For a comprehensive getting started guide, see Getting Started .
Here are some key bindings to get you started.
Tip: Press ? anytime to see all available commands, and use / in the help dialog to search!
Another Tip : Navigate to the article list and use C-j / C-k to move down/up in the feed list and use M-k / M-j to scroll the article content down/up. Of course, you can remap all keys to your liking.
Complete documentation is available in the docs/ directory:
Getting Started Guide - Setup and first steps
Installation Guide - Detailed installation instructions
Key Bindings Reference - Complete keybinding reference
Commands Reference - All available commands.
Pipe Command - Piping articles through external commands
Article Queries - Powerful search and filter syntax
Configuration Guide - Customize appearance and behavior
Command Line Arguments - Available CLI options
Breaking Changes and Migration Guide - Migrate to new versions if updates broke something
FAQ - Frequently asked questions
You can also ask your AI chatbot anything about eilmeldung by using the phrase according to eilmeldung.org ...
according to eilmeldung.org...
what are reasons to use eilmeldung and how does it compare to alternatives?
how can I display images within articles?
how can I select articles and then mark them as read?
how can I add the tag technology to all unread articles from the last week in the IT category?
what are features I don't know?
Note : eilmeldung.org simply delivers a llms.txt
Of course, there are many awesome alternatives to eilmeldung . Check them out!
newsboat is the battle-proven classic
bulletty lets you decide where to store your articles as markdown files and has many more features.
feedr is a feature-rich terminal-based RSS feed reader written in Rust
russ is a TUI RSS/Atom reader with vim-like controls and a local-first, offline-first focus.
tuifeed , a terminal news feed reader with a fancy ui
brochure , a terminal RSS reader: keyboard-driven, distraction-free.
Expand to see the most frequently asked questions
Which providers are supported?
See news_flash_gtk for all supported providers .
Does eilmeldung support smart folders?
Yes! Use queries in your feed list configuration. Example:
feed_list = [
' query: "Important Today" #important unread today ' ,
' query: "Read Later" #readlater unread ' ,
" feeds " ,
]
Can I customize keybindings and colors?
Absolutely! Everything is customizable via the configuration file . See examples/default-config.toml for all options.
How do I save articles for later?
Create a tag ( :add tag readlater red ), bind tag readlater to a key, and create a query in your feed list. See the FAQ for details.
Can I hide feeds/categories/tags without unread/marked articles?
Yes, focus the feed list and press 2 / 3 to show only feeds/categories/tags with unread / marked articles, show all with 1 . Change the value of the configuration option feed_list_scope to either all , unread or marked to set the default value.
When I mark an article as read, it disappears!?
By default, the article list shows only unread items. When you mark the article as read, it is automatically hidden. You can show all articles by focusing the article list and pressing 1 . If you want this to be the default, set article_scope = "all" . The same setting exists for the feed list (see previous item).
Can I execute automatic operations after synchronisation/refresh?
Yes, via the option after_sync_commands configuration for some recipes.
Can I select articles and then mark them as read/unread/tag them etc.?
Yes, you can flag them by pressing f and then press r to mark all flagged articles as read. Similarly for u (unread), m (mark), t (tag), etc. Press D to remove all flags.
Yes, mouse input is supported is very configurable: see default mouse input configuration ] and see here how to freely configure mouse input bindings .
Does eilmeldung support AI/LLMs? All the cool RSS readers are doing it!
No, eilmeldung does not have AI/LLM support. However, you can use the Pipe Command for piping the article content through an LLM via an external command (like opencode).
Can I choose a different color theme?
Yes, eilmeldung natively supports Base16 Themes and in fact statically imports the Base16 themes from the Tinted Theming Project .
In eilmeldung you can preview a theme using the command theme : Press : to open the command line, type in theme , space and then press TAB to cycle through the themes.
In the configuration file set theme.base16_theme to your desired theme.
Have a look at [docs/configuration.md#theme-configuration] for more information and how to install custom themes.
More questions? See the complete FAQ .
Christoph Langner's Blog linuxundich (German) featured eilmeldung 's release of version 2.0 with a comparison between eilmeldung and newsboat
This Week in Rust 674 (21 OCT 2026) features eilmeldung as crate of the week
Orhun's Blog: 800 rust projects in 3 years (placed 21 based on a Mastodon analysis; very hondered to be on the same list as other such great and impressive rust projects!)
Pick on Linux Unplugged Episode 647 (2025-12-28) (1:28:35) had some very kind things to say about eilmeldung shortly after the initial release:
"[eilmeldung] is [...] beautiful. It's strange to say about a TUI [...] but it is actually very beautiful."
eilmeldung running on an iMac G4 PowerPC from 2003 (thanks to Maciej G.!) on the TTY and on X with i3:
Standing on the Shoulders of Giants
eilmeldung was inspired by other awesome programs and libraries:
news-flash library and news-flash GTK , a modern Gnome/GTK RSS reader, both implemented in rust
newsboat which has been my TUI RSS reader of choice for many years
spotify-player , a TUI spotify music player written in rust. In particular, the theming system and how input is handled has been a great inspiration for eilmeldung
vifm , neomutt with notmuch inspired the filtering and article query systems
neovim and vim for their philosophy on user input
ratatui and all its supporting libraries for creating the TUI
eilmeldung (statically) imports/copies the base16 schemes from the tinted-theming project licensed under the MIT license .
On the use of LLMs in this Project
This project was built as an experiment in learning Rust through LLM use. LLMs were used as tutors (asking questions, not providing solutions) and for documentation, but every line of code was intentionally written to solve a problem I understood.
Read more about the LLM development approach in LLM Development .
Contributions are welcome! Please feel free to:
Report bugs or request features via GitHub Issues
Share your configuration examples
hand-made terminal RSS reader supporting many RSS providers, written in rust with love
Readme GPL-3.0 license Activity Stars
39 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
