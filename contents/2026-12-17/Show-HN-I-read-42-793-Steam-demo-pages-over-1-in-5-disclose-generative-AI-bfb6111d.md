---
source: "https://github.com/inoion/Stream-Next-Fest"
hn_url: "https://news.ycombinator.com/item?id=50933884"
title: "Show HN: I read 42,793 Steam demo pages; over 1 in 5 disclose generative AI"
article_title: "GitHub - inoion/Stream-Next-Fest · GitHub"
image: "https://opengraph.githubassets.com/2f26271bfeac2e7bb568af7653cc6c54868a62b20d8aea301b9f34dadd808e22/inoion/Stream-Next-Fest"
author: "inoion"
captured_at: "2026-12-17T11:28:19Z"
capture_tool: "hn-digest"
hn_id: 50933884
score: 3
comments: 0
posted_at: "2026-12-17T10:51:28Z"
tags:
  - hacker-news
---

# Show HN: I read 42,793 Steam demo pages; over 1 in 5 disclose generative AI

- HN: [50933884](https://news.ycombinator.com/item?id=50933884)
- Source: [github.com](https://github.com/inoion/Stream-Next-Fest)
- Score: 3
- Comments: 0
- Posted: 2026-12-17T10:51:28Z

## Translation

Title: Show HN: I read 42,793 Steam demo pages; over 1 in 5 disclose generative AI
Article title: GitHub - inoion/Stream-Next-Fest · GitHub
Description: Contribute to inoion/Stream-Next-Fest development by creating an account on GitHub.

Article text:
GitHub - inoion/Stream-Next-Fest · GitHub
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
inoion
Stream-Next-Fest Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
medium.com/@inoion/i-wanted-one-number-about-steam-demos-i-learned-how-often-it-worked-is-a-lie-3151f3872434?postPublishedType=initial Resources
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
config config docs/ images docs/ images scripts scripts src/ nextfest src/ nextfest tests tests .env.example .env.example .gitignore .gitignore LICENSE LICENSE METHODOLOGY.md METHODOLOGY.md Makefile Makefile README.md README.md conftest.py conftest.py pyproject.toml pyproject.toml requirements.txt requirements.txt View all files Repository files navigation
A small, free tool that downloads the public store pages of Steam demos and answers a few simple questions:
How many demos say they used generative AI?
How many demos have nearly identical store pages?
Is the demo pool dominated by a few developers or publishers?
Do demos that state AI use get fewer reviews?
It also builds a spreadsheet with one row per demo (26 columns: name, developer, genres, price, reviews, AI disclosure and so on).
Important: this looks at the Steam demo pool (every demo Steam lists), not the confirmed list of Steam Next Fest entrants. Steam doesn't publish that list. Please don't describe the results as "Next Fest entrants".
What we found (December 2026 run)
43,226 demos, 42,793 store pages read.
Full numbers: data/out/REPORT_SUMMARY.md after you run the project. How everything is defined: METHODOLOGY.md .
The terminal pictures in this README are drawn from real command output, not captured from a screen.
Finding the data source: Steam's search scroll is fed by a JSON endpoint.
What one request does on the network:
About 2 GB of free disk space for a full run (cached pages plus the database)
Optional: a ScrapeOps API key, only if you want the fast bulk download (see below)
Everything else is free and open source.
git clone https://github.com/inoion/Stream-Next-Fest.git
cd Stream-Next-Fest
python -m venv .venv
# Windows:
.venv \S cripts \a ctivate
# Mac / Linux:
source .venv/bin/activate
pip install -r requirements.txt
API keys (read this before spending money)
You can run the whole project without any key . A key only makes the big download faster.
You can use any proxy aggregator or scraping API (ScrapeOps, ScraperAPI, ZenRows, ScrapingBee and others). The code is written for ScrapeOps' URL format; for another one, change scrapeops.proxy_endpoint in config/config.yaml and _raw_get in src/nextfest/http_client.py .
Copy .env.example to a new file called .env
Paste your key after the = , with no quotes:
SCRAPEOPS_API_KEY=your_key_here
Save. .env is already in .gitignore , so it won't be uploaded to GitHub. Never post your key anywhere.
The ScrapeOps key is read only from .env , never from your shell environment, so it can't be picked up by accident.
Every step can be stopped and restarted. Finished work is cached and skipped.
# set this so Python finds the code
# PowerShell: $env:PYTHONPATH = "src"
# cmd.exe: set PYTHONPATH=src
# Mac/Linux: export PYTHONPATH=src
python -m nextfest.cli discover # 1. find all demos (about 12 min)
python -m nextfest.cli fetch-meta # 2. names, reviews, tags for each demo (about 12 min)
python -m nextfest.cli sample # 3. pick a random sample (seeded, so repeatable)
Now get the store pages. Pick one :
A. Free, slow, sample only (about 6,000 pages, a few hours):
python -m nextfest.cli fetch-html
B. Fast, whole pool, uses ScrapeOps credits (needs the key in .env ):
python -m nextfest.cli fetch-html --all-pool --proxy-only --workers 200 --scrapeops-budget 45000
--scrapeops-budget is a hard cap on requests, so you can't overspend. The run also stops by itself if more than 5% of requests fail. Try a small run first by adding --limit 100 .
What the fast run looked like:
Then build the results (offline, free):
python -m nextfest.cli parse # read the downloaded pages
python scripts/fix_us_prices.py # make every price US dollars (free)
python -m nextfest.cli features --step all
python -m nextfest.cli export # the spreadsheet
python -m nextfest.cli analyze # the statistics
python -m nextfest.cli report # charts and summary
What
File
Spreadsheet, one row per demo
data/out/dataset/steam_demo_dataset.csv (open in Excel or Google Sheets)
Plain-text summary
data/out/REPORT_SUMMARY.md
7 charts
data/out/charts/*.png
Detail tables
data/out/*.csv
Everything in a database
data/steam.db (open with any SQLite viewer)
Raw downloaded pages
data/raw/
The data/ folder is not uploaded to GitHub (too big, and you can recreate it).
steam_followers : Steam doesn't make it public, so it's always blank.
next_fest_event_name : filled only if the store page itself names the event, which almost none do.
Screenshot similarity: only filled for pages whose text was already similar to another page.
AI disclosure is self-reported. Developers who left it blank count as "no AI", so the 22% is a minimum, not the real rate. Steam added the field in 2024, so older demos can't show it.
Review differences are not causal. AI-stating demos tend to be newer and in different genres. We adjust for some of that, but not all.
No wishlist numbers. They aren't public, and we never guess them.
Be polite to Steam. The default speed is gentle (about 0.6 requests per second). No logins, and the only age-gate handling is the standard birth-date cookie.
Please don't publish names of small developers. The project reports totals; named publishers only with 20+ demos and only after checking by hand.
The labels used to check the AI-disclosure categories were written by the author, not by an independent reviewer. If you plan to publish, have someone check a sample first.
python -m pytest -q # tests (offline, use saved example pages)
python -m ruff check . # lint
Settings live in config/config.yaml . Code is in src/nextfest/ .
MIT, see LICENSE . Not affiliated with Valve or Steam.
medium.com/@inoion/i-wanted-one-number-about-steam-demos-i-learned-how-often-it-worked-is-a-lie-3151f3872434?postPublishedType=initial Resources
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Contribute to inoion/Stream-Next-Fest development by creating an account on GitHub.

GitHub - inoion/Stream-Next-Fest · GitHub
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
inoion
Stream-Next-Fest Public Notifications You must be signed in to change notification settings
Star 3 ( 3 ) You must be signed in to star a repository
medium.com/@inoion/i-wanted-one-number-about-steam-demos-i-learned-how-often-it-worked-is-a-lie-3151f3872434?postPublishedType=initial Resources
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
config config docs/ images docs/ images scripts scripts src/ nextfest src/ nextfest tests tests .env.example .env.example .gitignore .gitignore LICENSE LICENSE METHODOLOGY.md METHODOLOGY.md Makefile Makefile README.md README.md conftest.py conftest.py pyproject.toml pyproject.toml requirements.txt requirements.txt View all files Repository files navigation
A small, free tool that downloads the public store pages of Steam demos and answers a few simple questions:
How many demos say they used generative AI?
How many demos have nearly identical store pages?
Is the demo pool dominated by a few developers or publishers?
Do demos that state AI use get fewer reviews?
It also builds a spreadsheet with one row per demo (26 columns: name, developer, genres, price, reviews, AI disclosure and so on).
Important: this looks at the Steam demo pool (every demo Steam lists), not the confirmed list of Steam Next Fest entrants. Steam doesn't publish that list. Please don't describe the results as "Next Fest entrants".
What we found (December 2026 run)
43,226 demos, 42,793 store pages read.
Full numbers: data/out/REPORT_SUMMARY.md after you run the project. How everything is defined: METHODOLOGY.md .
The terminal pictures in this README are drawn from real command output, not captured from a screen.
Finding the data source: Steam's search scroll is fed by a JSON endpoint.
What one request does on the network:
About 2 GB of free disk space for a full run (cached pages plus the database)
Optional: a ScrapeOps API key, only if you want the fast bulk download (see below)
Everything else is free and open source.
git clone https://github.com/inoion/Stream-Next-Fest.git
cd Stream-Next-Fest
python -m venv .venv
# Windows:
.venv \S cripts \a ctivate
# Mac / Linux:
source .venv/bin/activate
pip install -r requirements.txt
API keys (read this before spending money)
You can run the whole project without any key . A key only makes the big download faster.
You can use any proxy aggregator or scraping API (ScrapeOps, ScraperAPI, ZenRows, ScrapingBee and others). The code is written for ScrapeOps' URL format; for another one, change scrapeops.proxy_endpoint in config/config.yaml and _raw_get in src/nextfest/http_client.py .
Copy .env.example to a new file called .env
Paste your key after the = , with no quotes:
SCRAPEOPS_API_KEY=your_key_here
Save. .env is already in .gitignore , so it won't be uploaded to GitHub. Never post your key anywhere.
The ScrapeOps key is read only from .env , never from your shell environment, so it can't be picked up by accident.
Every step can be stopped and restarted. Finished work is cached and skipped.
# set this so Python finds the code
# PowerShell: $env:PYTHONPATH = "src"
# cmd.exe: set PYTHONPATH=src
# Mac/Linux: export PYTHONPATH=src
python -m nextfest.cli discover # 1. find all demos (about 12 min)
python -m nextfest.cli fetch-meta # 2. names, reviews, tags for each demo (about 12 min)
python -m nextfest.cli sample # 3. pick a random sample (seeded, so repeatable)
Now get the store pages. Pick one :
A. Free, slow, sample only (about 6,000 pages, a few hours):
python -m nextfest.cli fetch-html
B. Fast, whole pool, uses ScrapeOps credits (needs the key in .env ):
python -m nextfest.cli fetch-html --all-pool --proxy-only --workers 200 --scrapeops-budget 45000
--scrapeops-budget is a hard cap on requests, so you can't overspend. The run also stops by itself if more than 5% of requests fail. Try a small run first by adding --limit 100 .
What the fast run looked like:
Then build the results (offline, free):
python -m nextfest.cli parse # read the downloaded pages
python scripts/fix_us_prices.py # make every price US dollars (free)
python -m nextfest.cli features --step all
python -m nextfest.cli export # the spreadsheet
python -m nextfest.cli analyze # the statistics
python -m nextfest.cli report # charts and summary
What
File
Spreadsheet, one row per demo
data/out/dataset/steam_demo_dataset.csv (open in Excel or Google Sheets)
Plain-text summary
data/out/REPORT_SUMMARY.md
7 charts
data/out/charts/*.png
Detail tables
data/out/*.csv
Everything in a database
data/steam.db (open with any SQLite viewer)
Raw downloaded pages
data/raw/
The data/ folder is not uploaded to GitHub (too big, and you can recreate it).
steam_followers : Steam doesn't make it public, so it's always blank.
next_fest_event_name : filled only if the store page itself names the event, which almost none do.
Screenshot similarity: only filled for pages whose text was already similar to another page.
AI disclosure is self-reported. Developers who left it blank count as "no AI", so the 22% is a minimum, not the real rate. Steam added the field in 2024, so older demos can't show it.
Review differences are not causal. AI-stating demos tend to be newer and in different genres. We adjust for some of that, but not all.
No wishlist numbers. They aren't public, and we never guess them.
Be polite to Steam. The default speed is gentle (about 0.6 requests per second). No logins, and the only age-gate handling is the standard birth-date cookie.
Please don't publish names of small developers. The project reports totals; named publishers only with 20+ demos and only after checking by hand.
The labels used to check the AI-disclosure categories were written by the author, not by an independent reviewer. If you plan to publish, have someone check a sample first.
python -m pytest -q # tests (offline, use saved example pages)
python -m ruff check . # lint
Settings live in config/config.yaml . Code is in src/nextfest/ .
MIT, see LICENSE . Not affiliated with Valve or Steam.
medium.com/@inoion/i-wanted-one-number-about-steam-demos-i-learned-how-often-it-worked-is-a-lie-3151f3872434?postPublishedType=initial Resources
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
