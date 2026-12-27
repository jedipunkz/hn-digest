---
source: "https://github.com/sergiotapia/vrakhir"
hn_url: "https://news.ycombinator.com/item?id=51074530"
title: "Vrakhir – The AI-agent-first Yoast alternative. Fast native CLI"
article_title: "GitHub - sergiotapia/vrakhir: The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history. · GitHub"
image: "https://opengraph.githubassets.com/99bd96057a32a97458e4210b62543902b9c076212f449ca8b958c62c75a650e6/sergiotapia/vrakhir"
author: "sergiotapia"
captured_at: "2026-12-27T15:54:11Z"
capture_tool: "hn-digest"
hn_id: 51074530
score: 1
comments: 0
posted_at: "2026-12-27T15:00:43Z"
tags:
  - hacker-news
---

# Vrakhir – The AI-agent-first Yoast alternative. Fast native CLI

- HN: [51074530](https://news.ycombinator.com/item?id=51074530)
- Source: [github.com](https://github.com/sergiotapia/vrakhir)
- Score: 1
- Comments: 0
- Posted: 2026-12-27T15:00:43Z

## Translation

Title: Vrakhir – The AI-agent-first Yoast alternative. Fast native CLI
Article title: GitHub - sergiotapia/vrakhir: The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history. · GitHub
Description: The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history. - sergiotapia/vrakhir

Article text:
GitHub - sergiotapia/vrakhir: The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history. · GitHub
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
sergiotapia
vrakhir Public Notifications You must be signed in to change notification settings
Star 4 ( 4 ) You must be signed in to star a repository
The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history.
Readme MIT license Activity Stars
0 forks Report repository master Branches Tags Go to file Code Open more actions menu Latest commit
100 Commits 100 Commits Folders and files
.github/ workflows .github/ workflows src src .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md LICENSE LICENSE README.md README.md install.sh install.sh package.blood package.blood View all files Repository files navigation
vrakhir is the CLI you hand your AI agent whenever you want it to check SEO, readability, or AI search readiness.
It replaces Yoast SEO (and similar WordPress plugins) without WordPress and without a $118/yr subscription. Point it at a local HTML file, a live URL, stdin, or an entire site. It gives your agent exact scores, the issues that actually matter, and a concrete fix: line for each one.
Search and social previews: Checks your <title> length and pixel width, meta description, canonical URL (including self-canonical mismatches via seo-canonical-mismatch and live canonical target redirects/404s via seo-canonical-target ), noindex accidents, mobile viewport , charset , hreflang , and Open Graph / Twitter cards (flagging relative image URLs and broken live og:image targets via seo-og-image-status ).
Keywords without robotic stuffing: Checks up to 5 target keyphrases plus synonyms across your title, URL path, headings, intro, body density, and image alt text. Understands natural phrasing and English/Spanish plurals so normal writing is not penalized.
Structured data: Validates JSON-LD ( @graph , Article , FAQPage , HowTo , BreadcrumbList , WebSite , Organization , LocalBusiness and common subtypes like Plumber / Dentist / Restaurant , Product , ItemList , RealEstateListing ), catching missing nested fields, relative URLs, and schema-to-page content drift ( seo-schema-content-mismatch ).
Readability for real prose (EN and ES): Computes Flesch Reading Ease (English) and Fernandez Huerta (Spanish), sentence and paragraph length, subheading spacing, transition words, and passive voice. Automatically ignores navigation, footers, forms, tables, and clickable card grids so it only grades real writing.
AI search readiness (AEO): Checks direct-answer structure, local business AI-answer basics ( --location / --town and --service for aeo-local-title and aeo-local-basics , plus zero-config town inference from LocalBusiness JSON-LD), FAQPage / HowTo schema, robots.txt rules for 10 major AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended, CCBot, Applebot-Extended, Bytespider, Meta-ExternalAgent, Amazonbot), optional --probe-ai-bots live WAF/CDN block detection ( aeo-crawler-waf-block ), llms.txt structure, links, and live link resolution ( aeo-llms-links-health for broken or redirecting URLs), XML sitemaps (including <sitemapindex> and site-sitemap-health checks for non-200, redirected, noindex , or canonical-mismatched URLs), and Markdown twins ( Accept: text/markdown or <link rel="alternate" type="text/markdown"> ).
Fast whole-site audits: Fetches live pages in parallel and flags duplicate titles, duplicate meta descriptions, keyword cannibalization, broken internal links, orphan pages, redirects/redirect chains, and high-signal internal link opportunities.
Built for AI agent context windows: Compact output sorts errors first, groups repeated per-page site issues with one fix: line, and supports --errors-only , --top N , --no-link-check , --format json , and --format markdown .
Automatic SQLite history and diffs: Saves every run to vrakhir.db next to the binary (override with --db PATH or $VRAKHIR_DB , or skip with --no-save ). Attach a --note to any run to see score deltas, fixed checks, regressions, persistent and flapping checks, and crawl noise on the next run, or gate CI with --fail-on-regression .
vrakhir ships as a ~1.6 MB stripped native binary with zero interpreter or runtime startup overhead.
Measured on 368 to 472 KB pages running all SEO, readability, and AEO checks ( v0.2.4 ):
Because a single-page check takes ~0.6 ms and a 30-page site audit finishes in ~4 ms, you can let your AI agent run vrakhir after every edit or save in its tight feedback loop without waiting on the tool.
Install a prebuilt native binary (Linux x86_64, Linux arm64, or Windows x86_64). Only curl and sqlite3 are needed at runtime (no Blood toolchain required):
curl -fsSL https://raw.githubusercontent.com/sergiotapia/vrakhir/master/install.sh | sh
Build from source
Requires Blood ( v0.0.24+ ), curl , and sqlite3 :
blood build --release --opt 3 --lto full -o ~ /.local/bin/vrakhir
vrakhir --version
Quick Start
# Audit a local HTML file (compact output, default)
vrakhir check ./index.html --keyphrase " technical seo,site speed " --synonyms " crawl optimization "
# Audit a local business page for AI-answer basics (town + service in title, H1/intro, schema, tel:)
vrakhir check ./index.html --location " Austin, TX " --service " emergency plumbing,water heater repair "
# Audit a live URL as JSON
vrakhir check https://example.com/guide --format json
# Pipe HTML from stdin and fail CI on errors
curl -fsSL https://example.com | vrakhir check - --url https://example.com --fail-on error
# Audit a whole site directory or live site (parallel HTTP fetches, grouped compact output)
vrakhir site ./dist --max-pages 50
vrakhir site https://example.com --max-pages 30 --no-link-check --errors-only --top 10
vrakhir site https://example.com --max-pages 20 --format markdown
Run vrakhir <subcommand> --help for all options on check , site , history , diff , and note .
# Baseline run with a note
vrakhir check ./landing.html --project mysite --note " baseline before rewrite "
# Re-run after edits to see the score delta and fixed checks
vrakhir check ./landing.html --project mysite --note " shortened title and added FAQ schema "
# View past runs, compare two runs, or update a note
vrakhir history ./landing.html --project mysite
vrakhir diff ./landing.html --project mysite
vrakhir diff 1 2 --format json
vrakhir note last " verified in production "
Give It to Your AI Agent
Drop this into your AGENTS.md or system prompt:
For SEO, readability, or AEO work, run `vrakhir`:
- Before editing: `vrakhir check <file-or-url> --keyphrase "<k1,k2>" --note "baseline"`
- For a whole-site sweep: `vrakhir site <url-or-dir> --max-pages 30 --top 15`
- Fix the reported errors and warnings using the `fix:` lines.
- After editing: `vrakhir check <file-or-url> --keyphrase "<k1,k2>" --note "<what changed>" --fail-on error`
- Check the printed delta to confirm scores improved with no regressions.
Contributing
Feel free to open an issue for bug reports, false positives, or feature requests. Please note that we do not accept pull requests on this repository.
1 : Failed --fail-on error , --fail-on warning , or --fail-on-regression
2 : CLI usage, HTTP, or IO error
The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history. - sergiotapia/vrakhir

GitHub - sergiotapia/vrakhir: The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history. · GitHub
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
sergiotapia
vrakhir Public Notifications You must be signed in to change notification settings
Star 4 ( 4 ) You must be signed in to star a repository
The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history.
Readme MIT license Activity Stars
0 forks Report repository master Branches Tags Go to file Code Open more actions menu Latest commit
100 Commits 100 Commits Folders and files
.github/ workflows .github/ workflows src src .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md LICENSE LICENSE README.md README.md install.sh install.sh package.blood package.blood View all files Repository files navigation
vrakhir is the CLI you hand your AI agent whenever you want it to check SEO, readability, or AI search readiness.
It replaces Yoast SEO (and similar WordPress plugins) without WordPress and without a $118/yr subscription. Point it at a local HTML file, a live URL, stdin, or an entire site. It gives your agent exact scores, the issues that actually matter, and a concrete fix: line for each one.
Search and social previews: Checks your <title> length and pixel width, meta description, canonical URL (including self-canonical mismatches via seo-canonical-mismatch and live canonical target redirects/404s via seo-canonical-target ), noindex accidents, mobile viewport , charset , hreflang , and Open Graph / Twitter cards (flagging relative image URLs and broken live og:image targets via seo-og-image-status ).
Keywords without robotic stuffing: Checks up to 5 target keyphrases plus synonyms across your title, URL path, headings, intro, body density, and image alt text. Understands natural phrasing and English/Spanish plurals so normal writing is not penalized.
Structured data: Validates JSON-LD ( @graph , Article , FAQPage , HowTo , BreadcrumbList , WebSite , Organization , LocalBusiness and common subtypes like Plumber / Dentist / Restaurant , Product , ItemList , RealEstateListing ), catching missing nested fields, relative URLs, and schema-to-page content drift ( seo-schema-content-mismatch ).
Readability for real prose (EN and ES): Computes Flesch Reading Ease (English) and Fernandez Huerta (Spanish), sentence and paragraph length, subheading spacing, transition words, and passive voice. Automatically ignores navigation, footers, forms, tables, and clickable card grids so it only grades real writing.
AI search readiness (AEO): Checks direct-answer structure, local business AI-answer basics ( --location / --town and --service for aeo-local-title and aeo-local-basics , plus zero-config town inference from LocalBusiness JSON-LD), FAQPage / HowTo schema, robots.txt rules for 10 major AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended, CCBot, Applebot-Extended, Bytespider, Meta-ExternalAgent, Amazonbot), optional --probe-ai-bots live WAF/CDN block detection ( aeo-crawler-waf-block ), llms.txt structure, links, and live link resolution ( aeo-llms-links-health for broken or redirecting URLs), XML sitemaps (including <sitemapindex> and site-sitemap-health checks for non-200, redirected, noindex , or canonical-mismatched URLs), and Markdown twins ( Accept: text/markdown or <link rel="alternate" type="text/markdown"> ).
Fast whole-site audits: Fetches live pages in parallel and flags duplicate titles, duplicate meta descriptions, keyword cannibalization, broken internal links, orphan pages, redirects/redirect chains, and high-signal internal link opportunities.
Built for AI agent context windows: Compact output sorts errors first, groups repeated per-page site issues with one fix: line, and supports --errors-only , --top N , --no-link-check , --format json , and --format markdown .
Automatic SQLite history and diffs: Saves every run to vrakhir.db next to the binary (override with --db PATH or $VRAKHIR_DB , or skip with --no-save ). Attach a --note to any run to see score deltas, fixed checks, regressions, persistent and flapping checks, and crawl noise on the next run, or gate CI with --fail-on-regression .
vrakhir ships as a ~1.6 MB stripped native binary with zero interpreter or runtime startup overhead.
Measured on 368 to 472 KB pages running all SEO, readability, and AEO checks ( v0.2.4 ):
Because a single-page check takes ~0.6 ms and a 30-page site audit finishes in ~4 ms, you can let your AI agent run vrakhir after every edit or save in its tight feedback loop without waiting on the tool.
Install a prebuilt native binary (Linux x86_64, Linux arm64, or Windows x86_64). Only curl and sqlite3 are needed at runtime (no Blood toolchain required):
curl -fsSL https://raw.githubusercontent.com/sergiotapia/vrakhir/master/install.sh | sh
Build from source
Requires Blood ( v0.0.24+ ), curl , and sqlite3 :
blood build --release --opt 3 --lto full -o ~ /.local/bin/vrakhir
vrakhir --version
Quick Start
# Audit a local HTML file (compact output, default)
vrakhir check ./index.html --keyphrase " technical seo,site speed " --synonyms " crawl optimization "
# Audit a local business page for AI-answer basics (town + service in title, H1/intro, schema, tel:)
vrakhir check ./index.html --location " Austin, TX " --service " emergency plumbing,water heater repair "
# Audit a live URL as JSON
vrakhir check https://example.com/guide --format json
# Pipe HTML from stdin and fail CI on errors
curl -fsSL https://example.com | vrakhir check - --url https://example.com --fail-on error
# Audit a whole site directory or live site (parallel HTTP fetches, grouped compact output)
vrakhir site ./dist --max-pages 50
vrakhir site https://example.com --max-pages 30 --no-link-check --errors-only --top 10
vrakhir site https://example.com --max-pages 20 --format markdown
Run vrakhir <subcommand> --help for all options on check , site , history , diff , and note .
# Baseline run with a note
vrakhir check ./landing.html --project mysite --note " baseline before rewrite "
# Re-run after edits to see the score delta and fixed checks
vrakhir check ./landing.html --project mysite --note " shortened title and added FAQ schema "
# View past runs, compare two runs, or update a note
vrakhir history ./landing.html --project mysite
vrakhir diff ./landing.html --project mysite
vrakhir diff 1 2 --format json
vrakhir note last " verified in production "
Give It to Your AI Agent
Drop this into your AGENTS.md or system prompt:
For SEO, readability, or AEO work, run `vrakhir`:
- Before editing: `vrakhir check <file-or-url> --keyphrase "<k1,k2>" --note "baseline"`
- For a whole-site sweep: `vrakhir site <url-or-dir> --max-pages 30 --top 15`
- Fix the reported errors and warnings using the `fix:` lines.
- After editing: `vrakhir check <file-or-url> --keyphrase "<k1,k2>" --note "<what changed>" --fail-on error`
- Check the printed delta to confirm scores improved with no regressions.
Contributing
Feel free to open an issue for bug reports, false positives, or feature requests. Please note that we do not accept pull requests on this repository.
1 : Failed --fail-on error , --fail-on warning , or --fail-on-regression
2 : CLI usage, HTTP, or IO error
The AI-agent-first Yoast alternative. A fast native CLI in Blood for SEO, readability, schema, and AEO audits with built-in SQLite history.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
