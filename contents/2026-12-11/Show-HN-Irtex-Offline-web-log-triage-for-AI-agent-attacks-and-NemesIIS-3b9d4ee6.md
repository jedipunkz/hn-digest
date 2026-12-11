---
source: "https://github.com/xqtrai/irtex"
hn_url: "https://news.ycombinator.com/item?id=50851403"
title: "Show HN: Irtex – Offline web log triage for AI-agent attacks and NemesIIS"
article_title: "GitHub - xqtrai/irtex: Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX). · GitHub"
image: "https://opengraph.githubassets.com/3a95c087bc3f833eafdf510931c91070808d322dedc9f3e79b3579ec08d9cbd1/xqtrai/irtex"
author: "aezakmi7777"
captured_at: "2026-12-11T11:56:02Z"
capture_tool: "hn-digest"
hn_id: 50851403
score: 1
comments: 0
posted_at: "2026-12-11T11:08:49Z"
tags:
  - hacker-news
---

# Show HN: Irtex – Offline web log triage for AI-agent attacks and NemesIIS

- HN: [50851403](https://news.ycombinator.com/item?id=50851403)
- Source: [github.com](https://github.com/xqtrai/irtex)
- Score: 1
- Comments: 0
- Posted: 2026-12-11T11:08:49Z

## Translation

Title: Show HN: Irtex – Offline web log triage for AI-agent attacks and NemesIIS
Article title: GitHub - xqtrai/irtex: Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX). · GitHub
Description: Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX). - xqtrai/irtex
HN text: Open-source Rust CLI that triages web access logs offline. It analyses AI-agent attack patterns, rates each request by the server's response, and detects NemesIIS (CVE-2026-142748) exploitation attempts. Write-up: https://xqtrai.github.io/irtex/2026/12/09/introducing-irtex....

Article text:
GitHub - xqtrai/irtex: Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX). · GitHub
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
xqtrai
irtex Public Notifications You must be signed in to change notification settings
Star 8 ( 8 ) You must be signed in to star a repository
Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX).
xqtrai.github.io/irtex/ Topics
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
.cargo .cargo LICENSES LICENSES config config docs docs iocs iocs kev kev rules rules src src tests tests tools tools .gitignore .gitignore CHANGELOG.md CHANGELOG.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE NOTICE.md NOTICE.md README.md README.md THIRD-PARTY-LICENSES.txt THIRD-PARTY-LICENSES.txt View all files Repository files navigation
Incident response triage for web access logs, built for AI agent attacks.
0.1.1-alpha. An early release. Formats, rules and outputs work and are
tested ( irtex validate ), but option names and output columns can still change before 1.0.
Confirm findings on the affected hosts. Issues and rule contributions are welcome.
IRTEX reads web server and proxy access logs and points you to the requests and IPs worth your
time. It focuses on AI agent attack frameworks such as ARTEX: their reconnaissance,
exploitation, account abuse and, above all, the data they take.
Fast. Rules run once per distinct value and files are read in parallel: millions of
requests in seconds.
One clear label per request , rated by what the server answered, not only by what was asked.
Behaviour per IP. 37 checks for exfiltration, scraping, enumeration, agent patterns, password
spraying and scanning.
Threat intelligence. IOC IPs, networks and ASNs, including offensive.agency's lists of hosts
that run attack agents.
Rules apart from the engine , in Sigma format: IRTEX, ThreatDefence, SigmaHQ and OWASP CRS
rules, with CISA KEV flags, updated on their own.
Outputs for people and machines. A summary, a timeline and per-IP reports for analysts;
CSV for spreadsheets; JSON for a SIEM, Elastic or a notebook.
Evidence-safe. Read-only on logs and offline by default. An audit log records every file
read and every output written, with SHA-256.
irtex scan /cases/web01/logs # wizard: pick rules, levels, top IPs, intel
irtex scan /cases/web01/logs -w -p core # no questions
irtex scan /cases/web01/logs -w -p essential # only the most important outputs
irtex scan /cases/web01/logs -w --json # also JSON for a SIEM or a notebook
irtex scan logs -w --ip 203.0.113.7,198.51.100.0/24 --from 2026-12-01 --to "2026-12-03 12:00"
irtex validate # prove every rule and log format works
Start with summary.txt , then open timeline.csv in a timeline viewer or a spreadsheet.
Install. Download the bundle for your system from the releases page and extract it. The
binary sits next to its rules/ , config/ , iocs/ and kev/ folders. Nothing else is needed to
scan. The updater ( tools/irtex_update.py ) needs Python 3.8+ and PyYAML.
Document
What
This README
Features, outputs, rules, intelligence, options
docs/ARCHITECTURE.md
Components, pipeline, detection engine, rating, diagrams
docs/SOURCES.md
Rule and intelligence sources, and the reporting behind the detections
docs/TESTING.md
Synthetic test logs: generate, scan, validate
docs/SCENARIOS.md
The attacks planted in the test logs and the expected results
CHANGELOG.md
What each release changed
NOTICE.md
Third-party content and licences
What it does
Reads every log. It finds log files under the folders you give, reads .gz .bz2 .xz .zst .zip
by their magic bytes, and detects the format per line. Supported formats:
Apache/Nginx common, combined and vhost_combined (also with a syslog prefix, XFF and request time)
JSON (nginx, caddy, traefik, Cloudflare, GCP, Azure, ECS field names)
AWS ALB, Classic ELB, CloudFront
Zeek http.log (TSV with its #fields header, or JSON)
delimited files ( | , tab, ; , , ) whose first line names the columns, and any other
delimited layout you describe (see Custom log formats )
Runs the rules. Each distinct URL, user agent, referrer and so on is tested once, against all
rules at the same time. URLs are tested both as logged and fully
URL-decoded, so double encoding is caught.
Rates by the server's answer. The answer to each request is classed as SUCCESS, SOFT-404,
REDIRECT, DENIED, NOT-FOUND, REJECTED, SERVER-ERROR or UNKNOWN.
A probe answered 404/403, or with the site's catch-all page, drops to LOW.
The same request answered 2xx keeps its level.
A KEV exploit known from ransomware that got a real answer goes one level up.
Rules that test only the client (user agent, IP) or the status code keep their level.
Finds default pages (soft 404s). A 2xx answer of exactly the same size for 20+ different
paths in 5+ top folders, on the same host, is the catch-all page: SPA fallback, CMS "not found"
page, login page. The same applies to pages whose size grows with the URL they echo back. These
answers are marked SOFT-404, are not counted as success, and are left out of data volumes
( default_pages.csv ).
Checks behaviour per IP. Each IP gets the checks below (37 in all, with KEYWORD for --keyword ;
thresholds in config/irtex.yaml ):
Matches threat intelligence. IPs are checked against IOC lists ( iocs/ , --ioc-file )
and an ASN database. Only an exact IP match can be HIGH or CRITICAL; a network, a neighbour or
an ASN is context and never raises an IP above MEDIUM:
An exact match loses one level for each of these:
the source rated the indicator medium or low (a Tor exit, a "probable" agent detection);
the host was listed for ioc_long_lived_days (30) or more between its first and last
sighting: a long-running host is more often a regular scanner than a one-off attack box;
the activity in the logs ended more than ioc_window_days (30) before the indicator's first
sighting, or began more than 30 days after its last one;
the activity falls outside the indicator's valid_from / valid_until .
A shared CDN address is capped at LOW. The thresholds are in config/irtex.yaml . The IOC
column holds a short text ( EXACT offensive.agency , RANGE 203.0.113.0/24 ); the details,
including first and last seen, are in the IP finding and in ip_summary.csv ( IOCDetail ).
Aggregates per IP and ranks. Each IP gets a level, a score, and a cluster of related IPs. IPs
are linked by the same specific attack request, a rare user agent that is not a tool's default,
the same rarely used script answered 2xx (a webshell reached again from a new address), or the
same /24.
Writes the outputs (below), including a report and a timeline for each of the top IPs.
flowchart LR
LOGS["Web access logs"] --> RD["Reader and parsers<br/>15 layouts + custom"]
RD --> EV[("Events")]
RULES["rules/ + kev/"] --> DE["Detection engine"]
EV --> DE --> AN["Analysis<br/>answer class, soft 404,<br/>behaviour checks"]
IOCS["iocs/"] --> TI["Threat intel"] --> AG
AN --> AG["IP aggregation<br/>level, score, clusters"]
AG --> OUT["summary, timeline, IP reports<br/>CSV tables, JSON, audit log"]
Loading
docs/ARCHITECTURE.md explains every component, with diagrams of the scan
pipeline, the detection engine, how a request gets its level, IP aggregation, updates and the
JSON consumers.
File
What
summary.txt
Overview, top IPs, watched IPs ( --ip ), affected domains and endpoints, activity over time (hour or day bars), key events of the worst IPs, data exfiltration, AI agent activity, rules across IPs, webshells, clusters, default pages, stacking highlights
timeline.csv
Flagged requests (level ≥ --min-level ), every request of IOC-matched IPs, and IP findings ( Kind = ip-finding ), in time order. UTF-8 with BOM, so timeline viewers and spreadsheets read it right. --full-timeline writes every request.
ip_summary.csv
One row per flagged IP: level, score, cluster, IOC, ASN, findings, top rules, answers by class, real data bytes, URLs, user agents, accounts
detections_by_rule.csv
Each rule with requests per answer class (did it work?), IPs, KEV, OWASP, ATT&CK, author
response_stats.csv
Answers by status code, soft 404s apart
default_pages.csv
Catch-all page sizes per host
clusters.csv
Groups of related IPs
stacking/
Long tails and top talkers: user_agents , methods , hosts , referers , paths_2xx , extensions_2xx , errors_5xx_paths , rare_scripts_2xx , hours , top_talkers
ips/NNN_<ip>/
report.txt and timeline.csv for each top IP
affected.csv
Every host and endpoint that got MEDIUM+ requests: worst level, alerts, how many were answered 2xx, IPs, top IPs and rules, first and last time
activity.csv
One row per hour: requests, flagged requests by level, attacking IPs, top IPs and rules
audit.log
What was checked and how: command, settings, rule and config digests, IOC files, every log file read (size, time, SHA-256, lines, formats), files found but not read, and every output with its SHA-256
files.csv
The log files read, one row each, for a spreadsheet
With --json IRTEX also writes json/ (see JSON output ).
With -p essential or --brief IRTEX writes only summary.txt , timeline.csv (HIGH and above),
ip_summary.csv (MEDIUM and above), affected.csv , activity.csv , 10 IP reports, audit.log and
files.csv .
The per-IP report has these sections:
data sent (folders, files and single answers of 1 MB or more, with catch-all pages separated)
scripts it ran and who else did
The timeline columns are, most important first:
Timestamp, Level, ClientIP, Method, Host, URL, Status, Response, Bytes, RuleTitle, RuleID, UserAgent, IPLevel, IOC, Category, User, Referer, MoreRules, Note, Extra, IPFindings, ASN, TimeTaken, XFF, CVE, OWASP, Ruleset, Kind, LogFile, Line . Extra holds the important fields of
custom formats and Zeek ( name=value; ... ).
The label is the matching rule with the highest level, then priority (IRTEX > ThreatDefence > SigmaHQ
CRS; rules with a CVE first), then phase (ioc, webshell, exfil, collection, exploit, creds,
agentic, c2, recon). Every other match is in MoreRules as ID(level) .
In the timeline, group by ClientIP or RuleTitle , filter Level and Response , and use
IPLevel / IPFindings to see the IP's overall picture on every row.
--json (or "yes" to the wizard question) writes the results as JSON as well, for a SIEM
(Elastic, OpenSearch, Splunk), a notebook or a custom interface. The files are newline-delimited
JSON (one object per line). Field names follow the Elastic Common Schema where one exists
( @timestamp , source.ip , url.original , http.response.status_code , user_agent.original ,
rule.id ...). The rest are under irtex.* . Keys are flat dotted names, empty values are l

[truncated]

## Original Extract

Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX). - xqtrai/irtex

Open-source Rust CLI that triages web access logs offline. It analyses AI-agent attack patterns, rates each request by the server's response, and detects NemesIIS (CVE-2026-142748) exploitation attempts. Write-up: https://xqtrai.github.io/irtex/2026/12/09/introducing-irtex....

GitHub - xqtrai/irtex: Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX). · GitHub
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
xqtrai
irtex Public Notifications You must be signed in to change notification settings
Star 8 ( 8 ) You must be signed in to star a repository
Find the fifty requests that matter in fifty million. Fast, offline incident response for web access logs, built for AI agent attacks (ARTEX).
xqtrai.github.io/irtex/ Topics
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
.cargo .cargo LICENSES LICENSES config config docs docs iocs iocs kev kev rules rules src src tests tests tools tools .gitignore .gitignore CHANGELOG.md CHANGELOG.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE NOTICE.md NOTICE.md README.md README.md THIRD-PARTY-LICENSES.txt THIRD-PARTY-LICENSES.txt View all files Repository files navigation
Incident response triage for web access logs, built for AI agent attacks.
0.1.1-alpha. An early release. Formats, rules and outputs work and are
tested ( irtex validate ), but option names and output columns can still change before 1.0.
Confirm findings on the affected hosts. Issues and rule contributions are welcome.
IRTEX reads web server and proxy access logs and points you to the requests and IPs worth your
time. It focuses on AI agent attack frameworks such as ARTEX: their reconnaissance,
exploitation, account abuse and, above all, the data they take.
Fast. Rules run once per distinct value and files are read in parallel: millions of
requests in seconds.
One clear label per request , rated by what the server answered, not only by what was asked.
Behaviour per IP. 37 checks for exfiltration, scraping, enumeration, agent patterns, password
spraying and scanning.
Threat intelligence. IOC IPs, networks and ASNs, including offensive.agency's lists of hosts
that run attack agents.
Rules apart from the engine , in Sigma format: IRTEX, ThreatDefence, SigmaHQ and OWASP CRS
rules, with CISA KEV flags, updated on their own.
Outputs for people and machines. A summary, a timeline and per-IP reports for analysts;
CSV for spreadsheets; JSON for a SIEM, Elastic or a notebook.
Evidence-safe. Read-only on logs and offline by default. An audit log records every file
read and every output written, with SHA-256.
irtex scan /cases/web01/logs # wizard: pick rules, levels, top IPs, intel
irtex scan /cases/web01/logs -w -p core # no questions
irtex scan /cases/web01/logs -w -p essential # only the most important outputs
irtex scan /cases/web01/logs -w --json # also JSON for a SIEM or a notebook
irtex scan logs -w --ip 203.0.113.7,198.51.100.0/24 --from 2026-12-01 --to "2026-12-03 12:00"
irtex validate # prove every rule and log format works
Start with summary.txt , then open timeline.csv in a timeline viewer or a spreadsheet.
Install. Download the bundle for your system from the releases page and extract it. The
binary sits next to its rules/ , config/ , iocs/ and kev/ folders. Nothing else is needed to
scan. The updater ( tools/irtex_update.py ) needs Python 3.8+ and PyYAML.
Document
What
This README
Features, outputs, rules, intelligence, options
docs/ARCHITECTURE.md
Components, pipeline, detection engine, rating, diagrams
docs/SOURCES.md
Rule and intelligence sources, and the reporting behind the detections
docs/TESTING.md
Synthetic test logs: generate, scan, validate
docs/SCENARIOS.md
The attacks planted in the test logs and the expected results
CHANGELOG.md
What each release changed
NOTICE.md
Third-party content and licences
What it does
Reads every log. It finds log files under the folders you give, reads .gz .bz2 .xz .zst .zip
by their magic bytes, and detects the format per line. Supported formats:
Apache/Nginx common, combined and vhost_combined (also with a syslog prefix, XFF and request time)
JSON (nginx, caddy, traefik, Cloudflare, GCP, Azure, ECS field names)
AWS ALB, Classic ELB, CloudFront
Zeek http.log (TSV with its #fields header, or JSON)
delimited files ( | , tab, ; , , ) whose first line names the columns, and any other
delimited layout you describe (see Custom log formats )
Runs the rules. Each distinct URL, user agent, referrer and so on is tested once, against all
rules at the same time. URLs are tested both as logged and fully
URL-decoded, so double encoding is caught.
Rates by the server's answer. The answer to each request is classed as SUCCESS, SOFT-404,
REDIRECT, DENIED, NOT-FOUND, REJECTED, SERVER-ERROR or UNKNOWN.
A probe answered 404/403, or with the site's catch-all page, drops to LOW.
The same request answered 2xx keeps its level.
A KEV exploit known from ransomware that got a real answer goes one level up.
Rules that test only the client (user agent, IP) or the status code keep their level.
Finds default pages (soft 404s). A 2xx answer of exactly the same size for 20+ different
paths in 5+ top folders, on the same host, is the catch-all page: SPA fallback, CMS "not found"
page, login page. The same applies to pages whose size grows with the URL they echo back. These
answers are marked SOFT-404, are not counted as success, and are left out of data volumes
( default_pages.csv ).
Checks behaviour per IP. Each IP gets the checks below (37 in all, with KEYWORD for --keyword ;
thresholds in config/irtex.yaml ):
Matches threat intelligence. IPs are checked against IOC lists ( iocs/ , --ioc-file )
and an ASN database. Only an exact IP match can be HIGH or CRITICAL; a network, a neighbour or
an ASN is context and never raises an IP above MEDIUM:
An exact match loses one level for each of these:
the source rated the indicator medium or low (a Tor exit, a "probable" agent detection);
the host was listed for ioc_long_lived_days (30) or more between its first and last
sighting: a long-running host is more often a regular scanner than a one-off attack box;
the activity in the logs ended more than ioc_window_days (30) before the indicator's first
sighting, or began more than 30 days after its last one;
the activity falls outside the indicator's valid_from / valid_until .
A shared CDN address is capped at LOW. The thresholds are in config/irtex.yaml . The IOC
column holds a short text ( EXACT offensive.agency , RANGE 203.0.113.0/24 ); the details,
including first and last seen, are in the IP finding and in ip_summary.csv ( IOCDetail ).
Aggregates per IP and ranks. Each IP gets a level, a score, and a cluster of related IPs. IPs
are linked by the same specific attack request, a rare user agent that is not a tool's default,
the same rarely used script answered 2xx (a webshell reached again from a new address), or the
same /24.
Writes the outputs (below), including a report and a timeline for each of the top IPs.
flowchart LR
LOGS["Web access logs"] --> RD["Reader and parsers<br/>15 layouts + custom"]
RD --> EV[("Events")]
RULES["rules/ + kev/"] --> DE["Detection engine"]
EV --> DE --> AN["Analysis<br/>answer class, soft 404,<br/>behaviour checks"]
IOCS["iocs/"] --> TI["Threat intel"] --> AG
AN --> AG["IP aggregation<br/>level, score, clusters"]
AG --> OUT["summary, timeline, IP reports<br/>CSV tables, JSON, audit log"]
Loading
docs/ARCHITECTURE.md explains every component, with diagrams of the scan
pipeline, the detection engine, how a request gets its level, IP aggregation, updates and the
JSON consumers.
File
What
summary.txt
Overview, top IPs, watched IPs ( --ip ), affected domains and endpoints, activity over time (hour or day bars), key events of the worst IPs, data exfiltration, AI agent activity, rules across IPs, webshells, clusters, default pages, stacking highlights
timeline.csv
Flagged requests (level ≥ --min-level ), every request of IOC-matched IPs, and IP findings ( Kind = ip-finding ), in time order. UTF-8 with BOM, so timeline viewers and spreadsheets read it right. --full-timeline writes every request.
ip_summary.csv
One row per flagged IP: level, score, cluster, IOC, ASN, findings, top rules, answers by class, real data bytes, URLs, user agents, accounts
detections_by_rule.csv
Each rule with requests per answer class (did it work?), IPs, KEV, OWASP, ATT&CK, author
response_stats.csv
Answers by status code, soft 404s apart
default_pages.csv
Catch-all page sizes per host
clusters.csv
Groups of related IPs
stacking/
Long tails and top talkers: user_agents , methods , hosts , referers , paths_2xx , extensions_2xx , errors_5xx_paths , rare_scripts_2xx , hours , top_talkers
ips/NNN_<ip>/
report.txt and timeline.csv for each top IP
affected.csv
Every host and endpoint that got MEDIUM+ requests: worst level, alerts, how many were answered 2xx, IPs, top IPs and rules, first and last time
activity.csv
One row per hour: requests, flagged requests by level, attacking IPs, top IPs and rules
audit.log
What was checked and how: command, settings, rule and config digests, IOC files, every log file read (size, time, SHA-256, lines, formats), files found but not read, and every output with its SHA-256
files.csv
The log files read, one row each, for a spreadsheet
With --json IRTEX also writes json/ (see JSON output ).
With -p essential or --brief IRTEX writes only summary.txt , timeline.csv (HIGH and above),
ip_summary.csv (MEDIUM and above), affected.csv , activity.csv , 10 IP reports, audit.log and
files.csv .
The per-IP report has these sections:
data sent (folders, files and single answers of 1 MB or more, with catch-all pages separated)
scripts it ran and who else did
The timeline columns are, most important first:
Timestamp, Level, ClientIP, Method, Host, URL, Status, Response, Bytes, RuleTitle, RuleID, UserAgent, IPLevel, IOC, Category, User, Referer, MoreRules, Note, Extra, IPFindings, ASN, TimeTaken, XFF, CVE, OWASP, Ruleset, Kind, LogFile, Line . Extra holds the important fields of
custom formats and Zeek ( name=value; ... ).
The label is the matching rule with the highest level, then priority (IRTEX > ThreatDefence > SigmaHQ
CRS; rules with a CVE first), then phase (ioc, webshell, exfil, collection, exploit, creds,
agentic, c2, recon). Every other match is in MoreRules as ID(level) .
In the timeline, group by ClientIP or RuleTitle , filter Level and Response , and use
IPLevel / IPFindings to see the IP's overall picture on every row.
--json (or "yes" to the wizard question) writes the results as JSON as well, for a SIEM
(Elastic, OpenSearch, Splunk), a notebook or a custom interface. The files are newline-delimited
JSON (one object per line). Field names follow the Elastic Common Schema where one exists
( @timestamp , source.ip , url.original , http.response.status_code , user_agent.original ,
rule.id ...). The rest are under irtex.* . Keys are flat dotted names, empty values are l

[truncated]
