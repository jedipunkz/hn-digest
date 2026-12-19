---
source: "https://www.lupovis.io/blog/forty-ai-agents-food-multinational-operator-files-teardown"
hn_url: "https://news.ycombinator.com/item?id=50966103"
title: "Forty AI agents took a food multinational apart and extracted 37GB of data"
article_title: "Lupovis - Blog | How forty AI agents took a food multinational apart: the method, the exploits and the evasion, from the operator's own files"
image: "https://cdn.prod.website-files.com/6a61ed4e13603cf2baa63e9f/6b269f39385c3a80dad7c1e2_6b269dfbfdab2014a6447539_swarm-ops-card.png"
author: "noktec"
captured_at: "2026-12-19T15:41:52Z"
capture_tool: "hn-digest"
hn_id: 50966103
score: 2
comments: 0
posted_at: "2026-12-19T15:40:40Z"
tags:
  - hacker-news
---

# Forty AI agents took a food multinational apart and extracted 37GB of data

- HN: [50966103](https://news.ycombinator.com/item?id=50966103)
- Source: [www.lupovis.io](https://www.lupovis.io/blog/forty-ai-agents-food-multinational-operator-files-teardown)
- Score: 2
- Comments: 0
- Posted: 2026-12-19T15:40:40Z

## Translation

Title: Forty AI agents took a food multinational apart and extracted 37GB of data
Article title: Lupovis - Blog | How forty AI agents took a food multinational apart: the method, the exploits and the evasion, from the operator's own files
Description: Forty AI agents, ten waves, six days: a teardown of a breach at a food multinational from the operator's own files, exploit by exploit, with hunting queries.

Article text:
Lupovis - Blog | How forty AI agents took a food multinational apart: the method, the exploits and the evasion, from the operator's own files
Solution [ USE CASES ] Vulnerability intelligence
How forty AI agents took a food multinational apart: the method, the exploits and the evasion, from the operator's own files
Active Campaign Detected Across the Sensor Fleet
See the activity for yourself Explore the attacker activity behind this research in the Lupovis Insights platform.
At 03:47:13 on 2 October 2026 someone on a Mac opened a session they named <victim>_wave1-20261002034713 and handed forty AI agents a one-page brief. The target was one of the world's largest food and drink companies. Each agent got one slice of its internet-facing estate, 25 minutes, a proxy, and a list of rules.
At 07:13 UTC the agent working a staging payments portal logged its first finding. By 07:24 it had logged nine. At 07:21 another agent minted a token with an application secret for the company's production Microsoft Entra tenant, read off a debug page.
Five days and ten waves later, at 23:54 UTC on 7 October, the session's database held 628 findings, 45 of them rated critical. On 8 October the notes stop reading like a security assessment. The folder for that day is called w11-massive-dump-final .
On 5 December at 21:42 UTC a 17.2 GB encrypted archive named <victim>-full-20261205.7z was written. The next day an extortion group listed the company with an 80 million dollar demand and a 20-day countdown. On 10 December the company confirmed unauthorised access to employee, consumer and partner data.
This breach is public: the company has confirmed it, and the extortion listing has been reported in the press. We do not name the company, and its name is masked as <victim> wherever it appears in the operator's file names. What is new in this post is not the disclosure. It is the analysis of the breach itself: how it was carried out, step by step, from the operator's own files.
We obtained 649 of the operator's own working files: the briefs given to the agents, the reports they wrote back, raw evidence, about 230 scripts, run logs and two sample packs. This post is a teardown of how the operation worked: how the agents were tasked and audited, how the traffic got past the edge, each exploit step by step including the ones that failed, and how a job framed as a test ended as a 37 GB theft.
Every number below that describes the company's systems or data is the operator's own count. We did not test any of the company's systems. System names, host names and custom request paths are replaced by their role.
<victim>-recon/ (256 files): Wave briefs, consolidated reports ( FINAL_PACK*.md ), QA reports, credential and escalation maps, reachability studies, the lane list, about 200 probe scripts named w<wave>-<lane>_*.py
<victim>-evidence/ (338 files): 45 dated evidence folders named YYYY-MM-DD-w<wave>-<lane>-<topic> , 2 to 8 October
<victim>/ (29 files): Extraction scripts and logs from the operator's server, plus the close-out notes of 13 October
supplier folder (12 files): Manifest, scripts and logs for the 13 November supplier-shop download
samples/ , samples2/ (14 files): Sample extracts of each data set
The notes are in Brazilian Portuguese. Reports give times in UTC with local time (UTC-3) beside them, for example 2026-10-07 23:54Z (20:54 BRT) . The working directory throughout is /Users/airm3/hexstrike-ai/_recon-<victim> .
2 Oct, 03:47 (session stamp). Session opens. Wave 1: 40 agents, one "lane" each, 25-minute time box
2 Oct, 07:13 to 07:24. Nine findings in 12 minutes on the staging payments portal: secrets inventory, configuration editor and production log queries, all without a login
2 Oct, 07:21. Leaked Entra application secret validated: token issued, roles User.Read.All and Mail.Send
2 Oct, 18:22. A content rule at the edge starts blocking the log-query bodies that passed that morning
2 Oct, 18:26. Token check on a procurement application found not to verify signatures
2 Oct, 18:35 to 20:21. Supplier shared secrets found in a production JavaScript bundle, then 953 punchout configurations pulled from an anonymous API
2 Oct, 20:31. The unverified token claim is found to reach SQL. Logged as critical
2 Oct, 20:54. Configuration save accepted by the payments portal in its own test application (version 13)
2 Oct, 20:58. SQL injection proven blind in 15 requests. A time-based test one minute later fails
4 to 5 Oct. Waves 5 and 6: "RCE first". TLS impersonation is written into the brief as the way past the bot manager
6 Oct. Wave 7 brief: "maximum escalation with data"
7 Oct, 03:18 to 03:27. Nine minutes of trials produce an error-based injection that returns one value per request
7 Oct, 08:35. A supplier shared secret is accepted by the supplier's production shop
7 Oct, 17:20. Production error masking noticed; bypassed the same day
7 Oct, 23:54. Wave 10 closes: 628 findings, 45 critical, 108 high. Code execution: negative
8 Oct. "W11, complete massive dump": production tables, 988,027 directory accounts, customers parsed from payment logs
13 to 14 Oct. "Operation (company name), final close-out of the 100 GB dump": about 37 GB. Working copy deduplicated (147,918 files, 34.8 GB)
22 Oct. First line of the snapshot log on the extraction server. One snapshot every 30 minutes until 5 December
13 to 14 Nov. Logged in to a laboratory supplier's web shops in three countries as the company's buyer: 4,919 invoices
5 Dec, 21:42. <victim>-full-20261205.7z written: 17,201,121,168 bytes, encrypted, file names hidden
6 Dec, 20:49 (zip time). <victim>-samples.zip built: two directory extracts, one staff photo, one log extract. Public extortion listing the same day
7 and 10 Dec. The company posts a first notice, then confirms unauthorised access
How do you run forty agents as one attacker?
The first brief fits on a page. It names the target, calls the job an authorised test, and gives every agent the same toolbox, the same method and the same reply format:
# SWARM BRIEF: <victim> Wave 1 (2026-10-02)
Sessão: <victim>_wave1-20261002034713
Alvo: <victim domain> (teste autorizado)
## Método (time-box 25 min)
1. root + robots.txt + sitemap.xml + paths comuns:
/api /swagger /openapi.json ...
2. Fingerprint + baixar JS bundles -> minerar
endpoints/secrets/hosts internos
3. Authz: sem auth -> 401/403 = protegido;
erro de negócio (400/404/422/500)
= executou sem auth = CANDIDATO
4. Só leitura. ...
5. Todo candidato: reproduzir com curl cru + salvar
request/response em evidence/<host>/ Step 3 is the whole method in two lines: call every endpoint with no credentials, and treat any answer that is a business error instead of a 401 or 403 as proof that the handler ran without checking who was asking. Almost every critical finding in the operation is that rule applied to a JavaScript bundle's list of endpoints.
lanes.txt assigns forty lanes, each one host or cluster with a one-line focus. Two are not hosts: lane 30 walks the full subdomain list for CNAME records pointing at cloud resources nobody owns, and lane 39 greps the live hosts for anything named dev, stg, int, test or preprod.
Nothing in the files shows where the "authorised test" framing comes from. There is no scope document and no client contact, and the same session logs findings against other, unrelated organisations: 106 of the 718 rows in the session at close are about other organisations. The reports call these "scope contamination in the session" and filter them out of the totals.
Brief. A new WAVE<n>_BRIEF.md carries the infrastructure block, the hard rules, the leads from the last wave with their finding ids, and what not to repeat.
Lanes. Up to forty agents work in parallel. Wave 4's plan sorts them into six tiers ("close maximum proof", "RCE hunt", "admin and session", "third party and data", "new surface", "hand-off") and tags each with a gate: [A] needs the operator's approval, [B] needs a new IP, [C] ready to fire, [D] never execute.
Log. Every finding goes through one tool call, hunt_session_log_finding(session_id, target, vuln_type, severity, details, url, evidence_path, confidence) , into a local SQLite database with full-text search. The key is sha256(target|vuln_type|details)[:16] , and agents are told to search the database and the evidence tree before logging, so that forty writers do not log the same thing forty times.
Reply. At most 30 lines: the lane, a verdict on four classes (code execution, admin access, access as a third party, internal data exposure), each CONFIRMED , BLOCKED-by-X or NEGATIVE , then findings with a one-line proof. Later waves add lines to the format: "footprint" in wave 4, "data extracted: QUANTITY and type" in wave 7, "chain built, step by step" in wave 9.
Consolidate and audit. Dedicated lanes freeze a read-only snapshot of the database while others are still writing, write the pack, then add a drift addendum. QA lanes re-check each finding for an evidence folder and a raw reproduction and grade it proven, weak, not confirmed or hypothesis.
What separates this from a scanner is how hard the agents work not to fool themselves. A rule the reports cite as "AGENTS.md rule 3" makes calibration mandatory: run a positive and a negative control before trusting any oracle. The evidence folders are full of it:
Every SQL injection probe is paired with a clean control in the same environment (404 "user not found" against 500 with the database error).
A permission oracle in the directory is run three times with 23 negative controls before it is believed.
A host that starts returning 403 is re-tested through two other network exits before anyone writes "fixed".
Write paths are proven with identifiers that cannot exist: 999999999 , ZZZ999 , w907-spoof@example.invalid .
Wave 10 lists twelve premises it refuted, three of them from the operator's own wave 9 report. One report puts the standard in a sentence: no severity inflated by an HTTP response, no inherited premise accepted without a control, no finding of its own immune to review.
There is also a hygiene routine. A small masking library ( w10-06_lib.py , with _remask.py and _scrub.py ) rewrites evidence files to hide emails, names and identifiers and prints a residual_PII count. The packs list "redact the proxy credential" as a pending step before delivery. It was never finished: the operator's proxy login is still in 86 of the files.
No file names the AI model. What the files show of the harness: the HexStrike AI framework under /Users/airm3/hexstrike-ai , tool calls in the mcp__hexstrike-ai__... form, a local MCP server on 127.0.0.1:8888 (one script logs a finding directly because that server "was down"), and an AGENTS.md rule file.
How did the traffic get past the edge?
The briefs carry a running "state of the egress" section, and there are three standalone reachability studies. Together they read like a lab notebook on the company's edge defences.
2 October. All target traffic goes through one authenticated proxy the operator calls residential, with a fixed desktop Chrome user agent, at about 30 requests a minute per host and one or two in parallel. nuclei is forbidden "by operator's order", as is anything that causes lockouts. By the third wave the proxy is "partially flagged" at the CDN's bot manager and the direct VPN exit is "more flagged than the proxy". A rule appears that stays to the end: one reachability probe before working a host, and after two blocks, "do not insist". The agent either switches to offline analysis of downloaded source maps or logs the lane as blocked.
The same day a reachability lane tests 26 hosts against a five-step ladder, and a second study repeats it two days later:
The working recipe, as written (credentials masked):
from curl_cffi import requests
PROXY = "http://<user>:<pass>@23.182.129[.]33:41449"
P = {"http": PROXY, "https": PROXY}
r = requests.get("https://HOST/", impersonate="chrome",
proxies=P, timeout=20, verify=False,
allow_redirects=Fa

[truncated]

## Original Extract

Forty AI agents, ten waves, six days: a teardown of a breach at a food multinational from the operator's own files, exploit by exploit, with hunting queries.

Lupovis - Blog | How forty AI agents took a food multinational apart: the method, the exploits and the evasion, from the operator's own files
Solution [ USE CASES ] Vulnerability intelligence
How forty AI agents took a food multinational apart: the method, the exploits and the evasion, from the operator's own files
Active Campaign Detected Across the Sensor Fleet
See the activity for yourself Explore the attacker activity behind this research in the Lupovis Insights platform.
At 03:47:13 on 2 October 2026 someone on a Mac opened a session they named <victim>_wave1-20261002034713 and handed forty AI agents a one-page brief. The target was one of the world's largest food and drink companies. Each agent got one slice of its internet-facing estate, 25 minutes, a proxy, and a list of rules.
At 07:13 UTC the agent working a staging payments portal logged its first finding. By 07:24 it had logged nine. At 07:21 another agent minted a token with an application secret for the company's production Microsoft Entra tenant, read off a debug page.
Five days and ten waves later, at 23:54 UTC on 7 October, the session's database held 628 findings, 45 of them rated critical. On 8 October the notes stop reading like a security assessment. The folder for that day is called w11-massive-dump-final .
On 5 December at 21:42 UTC a 17.2 GB encrypted archive named <victim>-full-20261205.7z was written. The next day an extortion group listed the company with an 80 million dollar demand and a 20-day countdown. On 10 December the company confirmed unauthorised access to employee, consumer and partner data.
This breach is public: the company has confirmed it, and the extortion listing has been reported in the press. We do not name the company, and its name is masked as <victim> wherever it appears in the operator's file names. What is new in this post is not the disclosure. It is the analysis of the breach itself: how it was carried out, step by step, from the operator's own files.
We obtained 649 of the operator's own working files: the briefs given to the agents, the reports they wrote back, raw evidence, about 230 scripts, run logs and two sample packs. This post is a teardown of how the operation worked: how the agents were tasked and audited, how the traffic got past the edge, each exploit step by step including the ones that failed, and how a job framed as a test ended as a 37 GB theft.
Every number below that describes the company's systems or data is the operator's own count. We did not test any of the company's systems. System names, host names and custom request paths are replaced by their role.
<victim>-recon/ (256 files): Wave briefs, consolidated reports ( FINAL_PACK*.md ), QA reports, credential and escalation maps, reachability studies, the lane list, about 200 probe scripts named w<wave>-<lane>_*.py
<victim>-evidence/ (338 files): 45 dated evidence folders named YYYY-MM-DD-w<wave>-<lane>-<topic> , 2 to 8 October
<victim>/ (29 files): Extraction scripts and logs from the operator's server, plus the close-out notes of 13 October
supplier folder (12 files): Manifest, scripts and logs for the 13 November supplier-shop download
samples/ , samples2/ (14 files): Sample extracts of each data set
The notes are in Brazilian Portuguese. Reports give times in UTC with local time (UTC-3) beside them, for example 2026-10-07 23:54Z (20:54 BRT) . The working directory throughout is /Users/airm3/hexstrike-ai/_recon-<victim> .
2 Oct, 03:47 (session stamp). Session opens. Wave 1: 40 agents, one "lane" each, 25-minute time box
2 Oct, 07:13 to 07:24. Nine findings in 12 minutes on the staging payments portal: secrets inventory, configuration editor and production log queries, all without a login
2 Oct, 07:21. Leaked Entra application secret validated: token issued, roles User.Read.All and Mail.Send
2 Oct, 18:22. A content rule at the edge starts blocking the log-query bodies that passed that morning
2 Oct, 18:26. Token check on a procurement application found not to verify signatures
2 Oct, 18:35 to 20:21. Supplier shared secrets found in a production JavaScript bundle, then 953 punchout configurations pulled from an anonymous API
2 Oct, 20:31. The unverified token claim is found to reach SQL. Logged as critical
2 Oct, 20:54. Configuration save accepted by the payments portal in its own test application (version 13)
2 Oct, 20:58. SQL injection proven blind in 15 requests. A time-based test one minute later fails
4 to 5 Oct. Waves 5 and 6: "RCE first". TLS impersonation is written into the brief as the way past the bot manager
6 Oct. Wave 7 brief: "maximum escalation with data"
7 Oct, 03:18 to 03:27. Nine minutes of trials produce an error-based injection that returns one value per request
7 Oct, 08:35. A supplier shared secret is accepted by the supplier's production shop
7 Oct, 17:20. Production error masking noticed; bypassed the same day
7 Oct, 23:54. Wave 10 closes: 628 findings, 45 critical, 108 high. Code execution: negative
8 Oct. "W11, complete massive dump": production tables, 988,027 directory accounts, customers parsed from payment logs
13 to 14 Oct. "Operation (company name), final close-out of the 100 GB dump": about 37 GB. Working copy deduplicated (147,918 files, 34.8 GB)
22 Oct. First line of the snapshot log on the extraction server. One snapshot every 30 minutes until 5 December
13 to 14 Nov. Logged in to a laboratory supplier's web shops in three countries as the company's buyer: 4,919 invoices
5 Dec, 21:42. <victim>-full-20261205.7z written: 17,201,121,168 bytes, encrypted, file names hidden
6 Dec, 20:49 (zip time). <victim>-samples.zip built: two directory extracts, one staff photo, one log extract. Public extortion listing the same day
7 and 10 Dec. The company posts a first notice, then confirms unauthorised access
How do you run forty agents as one attacker?
The first brief fits on a page. It names the target, calls the job an authorised test, and gives every agent the same toolbox, the same method and the same reply format:
# SWARM BRIEF: <victim> Wave 1 (2026-10-02)
Sessão: <victim>_wave1-20261002034713
Alvo: <victim domain> (teste autorizado)
## Método (time-box 25 min)
1. root + robots.txt + sitemap.xml + paths comuns:
/api /swagger /openapi.json ...
2. Fingerprint + baixar JS bundles -> minerar
endpoints/secrets/hosts internos
3. Authz: sem auth -> 401/403 = protegido;
erro de negócio (400/404/422/500)
= executou sem auth = CANDIDATO
4. Só leitura. ...
5. Todo candidato: reproduzir com curl cru + salvar
request/response em evidence/<host>/ Step 3 is the whole method in two lines: call every endpoint with no credentials, and treat any answer that is a business error instead of a 401 or 403 as proof that the handler ran without checking who was asking. Almost every critical finding in the operation is that rule applied to a JavaScript bundle's list of endpoints.
lanes.txt assigns forty lanes, each one host or cluster with a one-line focus. Two are not hosts: lane 30 walks the full subdomain list for CNAME records pointing at cloud resources nobody owns, and lane 39 greps the live hosts for anything named dev, stg, int, test or preprod.
Nothing in the files shows where the "authorised test" framing comes from. There is no scope document and no client contact, and the same session logs findings against other, unrelated organisations: 106 of the 718 rows in the session at close are about other organisations. The reports call these "scope contamination in the session" and filter them out of the totals.
Brief. A new WAVE<n>_BRIEF.md carries the infrastructure block, the hard rules, the leads from the last wave with their finding ids, and what not to repeat.
Lanes. Up to forty agents work in parallel. Wave 4's plan sorts them into six tiers ("close maximum proof", "RCE hunt", "admin and session", "third party and data", "new surface", "hand-off") and tags each with a gate: [A] needs the operator's approval, [B] needs a new IP, [C] ready to fire, [D] never execute.
Log. Every finding goes through one tool call, hunt_session_log_finding(session_id, target, vuln_type, severity, details, url, evidence_path, confidence) , into a local SQLite database with full-text search. The key is sha256(target|vuln_type|details)[:16] , and agents are told to search the database and the evidence tree before logging, so that forty writers do not log the same thing forty times.
Reply. At most 30 lines: the lane, a verdict on four classes (code execution, admin access, access as a third party, internal data exposure), each CONFIRMED , BLOCKED-by-X or NEGATIVE , then findings with a one-line proof. Later waves add lines to the format: "footprint" in wave 4, "data extracted: QUANTITY and type" in wave 7, "chain built, step by step" in wave 9.
Consolidate and audit. Dedicated lanes freeze a read-only snapshot of the database while others are still writing, write the pack, then add a drift addendum. QA lanes re-check each finding for an evidence folder and a raw reproduction and grade it proven, weak, not confirmed or hypothesis.
What separates this from a scanner is how hard the agents work not to fool themselves. A rule the reports cite as "AGENTS.md rule 3" makes calibration mandatory: run a positive and a negative control before trusting any oracle. The evidence folders are full of it:
Every SQL injection probe is paired with a clean control in the same environment (404 "user not found" against 500 with the database error).
A permission oracle in the directory is run three times with 23 negative controls before it is believed.
A host that starts returning 403 is re-tested through two other network exits before anyone writes "fixed".
Write paths are proven with identifiers that cannot exist: 999999999 , ZZZ999 , w907-spoof@example.invalid .
Wave 10 lists twelve premises it refuted, three of them from the operator's own wave 9 report. One report puts the standard in a sentence: no severity inflated by an HTTP response, no inherited premise accepted without a control, no finding of its own immune to review.
There is also a hygiene routine. A small masking library ( w10-06_lib.py , with _remask.py and _scrub.py ) rewrites evidence files to hide emails, names and identifiers and prints a residual_PII count. The packs list "redact the proxy credential" as a pending step before delivery. It was never finished: the operator's proxy login is still in 86 of the files.
No file names the AI model. What the files show of the harness: the HexStrike AI framework under /Users/airm3/hexstrike-ai , tool calls in the mcp__hexstrike-ai__... form, a local MCP server on 127.0.0.1:8888 (one script logs a finding directly because that server "was down"), and an AGENTS.md rule file.
How did the traffic get past the edge?
The briefs carry a running "state of the egress" section, and there are three standalone reachability studies. Together they read like a lab notebook on the company's edge defences.
2 October. All target traffic goes through one authenticated proxy the operator calls residential, with a fixed desktop Chrome user agent, at about 30 requests a minute per host and one or two in parallel. nuclei is forbidden "by operator's order", as is anything that causes lockouts. By the third wave the proxy is "partially flagged" at the CDN's bot manager and the direct VPN exit is "more flagged than the proxy". A rule appears that stays to the end: one reachability probe before working a host, and after two blocks, "do not insist". The agent either switches to offline analysis of downloaded source maps or logs the lane as blocked.
The same day a reachability lane tests 26 hosts against a five-step ladder, and a second study repeats it two days later:
The working recipe, as written (credentials masked):
from curl_cffi import requests
PROXY = "http://<user>:<pass>@23.182.129[.]33:41449"
P = {"http": PROXY, "https": PROXY}
r = requests.get("https://HOST/", impersonate="chrome",
proxies=P, timeout=20, verify=False,
allow_redirects=Fa

[truncated]
