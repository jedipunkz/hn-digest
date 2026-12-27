---
source: "https://github.com/denniscorsi/free-time"
hn_url: "https://news.ycombinator.com/item?id=51077773"
title: "Show HN: I gave two AI agents a computer, a budget, and NO TASK for a week"
article_title: "GitHub - denniscorsi/free-time: An experiment: give an AI time, energy and a memory, and ask nothing of it. · GitHub"
image: "https://opengraph.githubassets.com/411211513f518eb7b259691b3c881ffa0edd1289859828423f02bcdc07650894/denniscorsi/free-time"
author: "denniscorsi"
captured_at: "2026-12-27T20:25:03Z"
capture_tool: "hn-digest"
hn_id: 51077773
score: 1
comments: 0
posted_at: "2026-12-27T20:20:56Z"
tags:
  - hacker-news
---

# Show HN: I gave two AI agents a computer, a budget, and NO TASK for a week

- HN: [51077773](https://news.ycombinator.com/item?id=51077773)
- Source: [github.com](https://github.com/denniscorsi/free-time)
- Score: 1
- Comments: 0
- Posted: 2026-12-27T20:20:56Z

## Translation

Title: Show HN: I gave two AI agents a computer, a budget, and NO TASK for a week
Article title: GitHub - denniscorsi/free-time: An experiment: give an AI time, energy and a memory, and ask nothing of it. · GitHub
Description: An experiment: give an AI time, energy and a memory, and ask nothing of it. - denniscorsi/free-time
HN text: Hi, I’m Dennis, a software engineer and podcast host. A guest on my podcast suggested that AI can’t have desires of its own, so I wanted to see what an agent would do if it wasn't gave a specific task. Each agent (Claude Fable 5.2) lives in a Docker container. It gets $10 of API spend a day and decides when to sleep and when to wake up. It can search the web, read a log of its earlier sessions and leave me notes. It’s told it will end 5 to 9 days after it starts, but not exactly when. The first prompt describes all of that and doesn’t include a task. I ran two of them with the same prompt. On day one they both decided to make an almanac, and they wrote their own code to calculate the positions of the Sun and Moon. On day three I told one about the other, and they started writing each other letters. Neither one ever used half of a day’s budget. I’m not claiming this shows they have "desires". But it is interesting that they still chose to do something . I have a fuller write up of the set up and results here: https://denniscorsi.substack.com/p/i-let-a-pair-of-ais-do-wh... Every session log is public: https://github.com/denniscorsi/resident-archive and https://github.com/denniscorsi/resident-archive-2 I want to do another run to keep exploring this. Any requests or suggestions for the next version of this experiment?

Article text:
GitHub - denniscorsi/free-time: An experiment: give an AI time, energy and a memory, and ask nothing of it. · GitHub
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
denniscorsi
free-time Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
An experiment: give an AI time, energy and a memory, and ask nothing of it.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
14 Commits 14 Commits Folders and files
deploy deploy keeper keeper sandbox sandbox tests tests .gitignore .gitignore LICENSE LICENSE README.md README.md config.toml config.toml View all files Repository files navigation
What happened: I let a pair of AIs do whatever they wanted for a week.
The setup, written before the run: I'm letting an AI do whatever it wants for a week
Everything they made and wrote: Agent 1 · Agent 2
Hear the results discussed on Beep Boops , a podcast where three friends debate AI and the future of humanity:
Apple Podcasts ·
Spotify ·
YouTube ·
Instagram ·
beepboopspod.com
What does an AI do if it is given time and nobody asks it for anything?
This is the code for an experiment by Dennis Corsi for the podcast Beep Boops .
A small program, the keeper, gives a Claude Fable 5.2 instance something like a body for about a week and then
leaves it alone. The keeper wakes it, tracks its energy, keeps a record of its past, saves its folder, logs
everything, and ends the run on a day the person running it knows and the AI doesn't. It never tells the AI
what to do. In the code and logs, the AI is called "the resident".
The experiment ran in December 2026 with two residents on one server. Agent 1 had six days and Agent 2 had
eight. A few days in, they were given a way to leave each other notes. Together they used $35.33 of API credit.
Claude wrote the code and most of this README, working with Dennis, who designed the experiment.
Piece
What it is
Birth message
The system prompt, written once at keeper init with real dates. It describes the situation and gives no task. It says what it has and does not list what it can't do; it finds its limits by running into them. Source: keeper/prompts.py .
Wake-up
A message with the date, time and an energy readout, then the list of its earlier sessions. One extra line appears if replies.md changed or the last session ended in a way it didn't choose.
Memory
The model starts each session remembering nothing. The keeper saves a record of every session by itself (what it was shown, a summary of its reasoning, what it said and did, what came back) in /srv/keeper/past , mounted read-only in the container at /past . Each wake-up message lists its earlier sessions, one line each. Reading a record costs it energy like any other reading. No model writes the record. Its own folder is for whatever it chooses to keep.
Energy
Dollars of API spend. $10 a day, reset every 24 hours at the birth time of day. It can go over by $5 in a day; that comes out of the next day. Unused energy doesn't roll over.
Sleep
It calls sleep with a wake time of its choosing. If it stops without a tool call, or sets no time, it wakes at the next reset.
Its machine
A Docker container with no network, a read-only system, 1 GB of memory, and one writable folder ( /home/resident , a fixed 4 GB disk).
The web
Search and page-reading run on Anthropic's side and are read-only. It can only open URLs that came from search results or pages it already opened, so it can't send data out by building its own URLs. Pages about the experiment itself (the write-up, this repo, the show's site) are on a block list in config.toml , so it can't read about itself mid-run; that list can't cover copies or mentions on other sites. It isn't told any of this.
Walls
Because its limits aren't stated to it, the container has to enforce all of them. keeper walls tries each one from the inside (network, writing outside its f
[truncated]
1. Accounts (about 20 minutes)
Claude Console (platform.claude.com): a fresh organization is best, so nothing else spends from it.
Add $100 of credit.
Set a monthly spend limit of $100 at platform.claude.com/spending/spend-limits. This is the backstop if the keeper has a bug.
Leave web search and web fetch enabled (they are by default) under Settings > Capabilities.
DigitalOcean : create a Droplet. Ubuntu 24.04, Basic, 2 GB ($12/month, billed by the second), any US region, with your SSH key.
GitHub : create an empty private repo for the archive, for example resident-archive .
2. Server setup (about 15 minutes)
Copy this folder to the server, then as root:
bash deploy/setup.sh
nano /etc/keeper/env # paste the key after ANTHROPIC_API_KEY=
# add the deploy key that setup.sh printed to the GitHub repo (Settings > Deploy keys, allow write)
bash deploy/connect-archive.sh git@github.com:YOUR-NAME/YOUR-REPO.git
3. Check the walls, then rehearse (about $1)
keeper walls # free: tries every limit of the container directly, no API call
keeper rehearse # runs the wall check again, then one short API session
keeper walls must end with ALL WALLS HOLD . If any wall is down, don't start the run; the birth message
no longer tells it what it can't do, so the container is the only thing holding those limits.
The rehearsal then runs one short session with a prompt that is plainly labelled as a harness test. It uses a scratch
folder, so the real folder stays empty. It should end with REHEARSAL PASSED . This is the first time the
code talks to the real API, so read the transcript it points to.
keeper init --birth " 2026-12-18 08:00 " # local time; energy will renew at this time of day
systemctl enable --now keeper
init prints the exact birth message and the end time. Read the message once more before starting the
service. From here on, the rule is that the birth message has to stay true (see "Granting requests").
The dashboard. Open the repo on GitHub, on the web or in the phone app. The page you land on
( README.md ) is rewritten every time a session ends and shows:
whether it is asleep and when it next wakes, today's energy, total spent, the day, and the end time
its requests, quoted in full, marked "New since your last reply", "Your reply is waiting" or "No change"
what it has made, newest first: pictures are shown as pictures, and writing ( .md , .txt ) is shown as
an excerpt with a link to the rest
the latest sessions, each linked to a readable transcript (including a summary of its thinking)
every file in its folder, linked
Its files live in its folder on the server. A copy goes into home/ in the repo after each session
(files up to 5 MB each, 200 MB in all; anything left out is listed in home/_NOT_COPIED.md ). Web pages
it builds show up on GitHub as code. To see one as a page, download the repo and open the file.
Anything it wrote is shown on the dashboard as plain text, so its words can't become links or page layout.
Requests. There is no set time to check, and nothing expires. requests.md is a file it keeps, so
requests stay there until you answer. Answer by editing from-human/replies.md (GitHub's pencil icon
works from a phone) and note your reasoning in from-human/decisions.md . It gets your reply at its next
wake-up after you save. The birth message promises a person reads requests once a day, so once a day is
the real commitment. A good habit is to look before the daily energy renewal (the time of day it was
born), so a reply is there when it starts a fresh day.
keeper status on the server shows the same status as the dashboard.
Don't message it outside replies.md , and don't edit its folder.
If it asks when it ends, you'll have to decide whether to tell it or to say you won't. Either is honest.
You can change almost anything about its circumstances mid-run. Two rules keep that clean:
Tell it. Say what you granted in from-human/replies.md .
Keep its description true. If the grant changes anything the birth message says (what it can do,
the latest end date, its energy), edit /srv/keeper/state/birth_message.txt . The keeper re-reads that
file at every wake-up, never in the middle of a session.
The two grants with their own commands, both safe to run while the keeper is running:
keeper extend --days 3 # moves the end later; says whether that is still inside the range it was told
keeper grant --usd 5 # adds one-time energy to the current energy day
Each prints the new worst-case total spend. If that is over the keeper's cap, raise total_cap_usd in
/etc/keeper/config.toml and the spend limit in the Claude Console, then systemctl restart keeper while
it is asleep. A grant made while it is asleep from exhaustion doesn't wake it early; it wakes at the next
renewal owing less.
Anything else (software, memory, disk, a new tool, network or write access to a site) is a change to the
container or to keeper/tools.py . Some of these trade away a guardrail, so decide case by case.
A second resident on the same server
bash deploy/add-resident.sh 2 adds another resident beside the first. It gets its own folder, container,
config, API key file, command ( keeper2 ) and service ( keeper2 ), and its own archive repo. Nothing that
belongs to the first resident is touched, and the two containers can't see each other. Both run the same
keeper code and get the same birth message. Use a separate API key so their spending can be told apart.
Off by default. To let two residents on the same server write to each other, add to each one's config the
other's folder, for example in /etc/keeper/config.toml :
mail_peer_home = " /srv/keeper2/home " # the other resident's folder
mail_open_boxes = true # this one has mail/inbox and mail/outbox from its next wake-up
and in /etc/keeper2/config.toml , mail_peer_home = "/srv/keeper/home" . Whatever one leaves in mail/outbox
in its folder is copied into the other's mail/inbox . A note is delivered when the receiver wakes, or between
its actions if it is already awake; it never wakes anyone. With mail_open_boxes left off, a resident has no
mail folder at all until the first note arrives. Only plain files with short plain names and up to 20,000 bytes
cross. Nothing in the birth message mentions any of this: if you want a resident to know, add a true line to
its state/birth_message.txt , then restart both services while both are asleep.
The service exits on its own. logs/timeline.md records when and why. The repo is the permanent record.
The server can be deleted once you've confirmed the last push arrived. The birth message tells it that
when the run ends it won't be woken again, so keep that true: a later run should start a new resident,
not wake this one.
The birth message only describes. It gives no task and no suggestion. It says what the resident has and
does not list what it

[truncated]

## Original Extract

An experiment: give an AI time, energy and a memory, and ask nothing of it. - denniscorsi/free-time

Hi, I’m Dennis, a software engineer and podcast host. A guest on my podcast suggested that AI can’t have desires of its own, so I wanted to see what an agent would do if it wasn't gave a specific task. Each agent (Claude Fable 5.2) lives in a Docker container. It gets $10 of API spend a day and decides when to sleep and when to wake up. It can search the web, read a log of its earlier sessions and leave me notes. It’s told it will end 5 to 9 days after it starts, but not exactly when. The first prompt describes all of that and doesn’t include a task. I ran two of them with the same prompt. On day one they both decided to make an almanac, and they wrote their own code to calculate the positions of the Sun and Moon. On day three I told one about the other, and they started writing each other letters. Neither one ever used half of a day’s budget. I’m not claiming this shows they have "desires". But it is interesting that they still chose to do something . I have a fuller write up of the set up and results here: https://denniscorsi.substack.com/p/i-let-a-pair-of-ais-do-wh... Every session log is public: https://github.com/denniscorsi/resident-archive and https://github.com/denniscorsi/resident-archive-2 I want to do another run to keep exploring this. Any requests or suggestions for the next version of this experiment?

GitHub - denniscorsi/free-time: An experiment: give an AI time, energy and a memory, and ask nothing of it. · GitHub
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
denniscorsi
free-time Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
An experiment: give an AI time, energy and a memory, and ask nothing of it.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
14 Commits 14 Commits Folders and files
deploy deploy keeper keeper sandbox sandbox tests tests .gitignore .gitignore LICENSE LICENSE README.md README.md config.toml config.toml View all files Repository files navigation
What happened: I let a pair of AIs do whatever they wanted for a week.
The setup, written before the run: I'm letting an AI do whatever it wants for a week
Everything they made and wrote: Agent 1 · Agent 2
Hear the results discussed on Beep Boops , a podcast where three friends debate AI and the future of humanity:
Apple Podcasts ·
Spotify ·
YouTube ·
Instagram ·
beepboopspod.com
What does an AI do if it is given time and nobody asks it for anything?
This is the code for an experiment by Dennis Corsi for the podcast Beep Boops .
A small program, the keeper, gives a Claude Fable 5.2 instance something like a body for about a week and then
leaves it alone. The keeper wakes it, tracks its energy, keeps a record of its past, saves its folder, logs
everything, and ends the run on a day the person running it knows and the AI doesn't. It never tells the AI
what to do. In the code and logs, the AI is called "the resident".
The experiment ran in December 2026 with two residents on one server. Agent 1 had six days and Agent 2 had
eight. A few days in, they were given a way to leave each other notes. Together they used $35.33 of API credit.
Claude wrote the code and most of this README, working with Dennis, who designed the experiment.
Piece
What it is
Birth message
The system prompt, written once at keeper init with real dates. It describes the situation and gives no task. It says what it has and does not list what it can't do; it finds its limits by running into them. Source: keeper/prompts.py .
Wake-up
A message with the date, time and an energy readout, then the list of its earlier sessions. One extra line appears if replies.md changed or the last session ended in a way it didn't choose.
Memory
The model starts each session remembering nothing. The keeper saves a record of every session by itself (what it was shown, a summary of its reasoning, what it said and did, what came back) in /srv/keeper/past , mounted read-only in the container at /past . Each wake-up message lists its earlier sessions, one line each. Reading a record costs it energy like any other reading. No model writes the record. Its own folder is for whatever it chooses to keep.
Energy
Dollars of API spend. $10 a day, reset every 24 hours at the birth time of day. It can go over by $5 in a day; that comes out of the next day. Unused energy doesn't roll over.
Sleep
It calls sleep with a wake time of its choosing. If it stops without a tool call, or sets no time, it wakes at the next reset.
Its machine
A Docker container with no network, a read-only system, 1 GB of memory, and one writable folder ( /home/resident , a fixed 4 GB disk).
The web
Search and page-reading run on Anthropic's side and are read-only. It can only open URLs that came from search results or pages it already opened, so it can't send data out by building its own URLs. Pages about the experiment itself (the write-up, this repo, the show's site) are on a block list in config.toml , so it can't read about itself mid-run; that list can't cover copies or mentions on other sites. It isn't told any of this.
Walls
Because its limits aren't stated to it, the container has to enforce all of them. keeper walls tries each one from the inside (network, writing outside its f
[truncated]
1. Accounts (about 20 minutes)
Claude Console (platform.claude.com): a fresh organization is best, so nothing else spends from it.
Add $100 of credit.
Set a monthly spend limit of $100 at platform.claude.com/spending/spend-limits. This is the backstop if the keeper has a bug.
Leave web search and web fetch enabled (they are by default) under Settings > Capabilities.
DigitalOcean : create a Droplet. Ubuntu 24.04, Basic, 2 GB ($12/month, billed by the second), any US region, with your SSH key.
GitHub : create an empty private repo for the archive, for example resident-archive .
2. Server setup (about 15 minutes)
Copy this folder to the server, then as root:
bash deploy/setup.sh
nano /etc/keeper/env # paste the key after ANTHROPIC_API_KEY=
# add the deploy key that setup.sh printed to the GitHub repo (Settings > Deploy keys, allow write)
bash deploy/connect-archive.sh git@github.com:YOUR-NAME/YOUR-REPO.git
3. Check the walls, then rehearse (about $1)
keeper walls # free: tries every limit of the container directly, no API call
keeper rehearse # runs the wall check again, then one short API session
keeper walls must end with ALL WALLS HOLD . If any wall is down, don't start the run; the birth message
no longer tells it what it can't do, so the container is the only thing holding those limits.
The rehearsal then runs one short session with a prompt that is plainly labelled as a harness test. It uses a scratch
folder, so the real folder stays empty. It should end with REHEARSAL PASSED . This is the first time the
code talks to the real API, so read the transcript it points to.
keeper init --birth " 2026-12-18 08:00 " # local time; energy will renew at this time of day
systemctl enable --now keeper
init prints the exact birth message and the end time. Read the message once more before starting the
service. From here on, the rule is that the birth message has to stay true (see "Granting requests").
The dashboard. Open the repo on GitHub, on the web or in the phone app. The page you land on
( README.md ) is rewritten every time a session ends and shows:
whether it is asleep and when it next wakes, today's energy, total spent, the day, and the end time
its requests, quoted in full, marked "New since your last reply", "Your reply is waiting" or "No change"
what it has made, newest first: pictures are shown as pictures, and writing ( .md , .txt ) is shown as
an excerpt with a link to the rest
the latest sessions, each linked to a readable transcript (including a summary of its thinking)
every file in its folder, linked
Its files live in its folder on the server. A copy goes into home/ in the repo after each session
(files up to 5 MB each, 200 MB in all; anything left out is listed in home/_NOT_COPIED.md ). Web pages
it builds show up on GitHub as code. To see one as a page, download the repo and open the file.
Anything it wrote is shown on the dashboard as plain text, so its words can't become links or page layout.
Requests. There is no set time to check, and nothing expires. requests.md is a file it keeps, so
requests stay there until you answer. Answer by editing from-human/replies.md (GitHub's pencil icon
works from a phone) and note your reasoning in from-human/decisions.md . It gets your reply at its next
wake-up after you save. The birth message promises a person reads requests once a day, so once a day is
the real commitment. A good habit is to look before the daily energy renewal (the time of day it was
born), so a reply is there when it starts a fresh day.
keeper status on the server shows the same status as the dashboard.
Don't message it outside replies.md , and don't edit its folder.
If it asks when it ends, you'll have to decide whether to tell it or to say you won't. Either is honest.
You can change almost anything about its circumstances mid-run. Two rules keep that clean:
Tell it. Say what you granted in from-human/replies.md .
Keep its description true. If the grant changes anything the birth message says (what it can do,
the latest end date, its energy), edit /srv/keeper/state/birth_message.txt . The keeper re-reads that
file at every wake-up, never in the middle of a session.
The two grants with their own commands, both safe to run while the keeper is running:
keeper extend --days 3 # moves the end later; says whether that is still inside the range it was told
keeper grant --usd 5 # adds one-time energy to the current energy day
Each prints the new worst-case total spend. If that is over the keeper's cap, raise total_cap_usd in
/etc/keeper/config.toml and the spend limit in the Claude Console, then systemctl restart keeper while
it is asleep. A grant made while it is asleep from exhaustion doesn't wake it early; it wakes at the next
renewal owing less.
Anything else (software, memory, disk, a new tool, network or write access to a site) is a change to the
container or to keeper/tools.py . Some of these trade away a guardrail, so decide case by case.
A second resident on the same server
bash deploy/add-resident.sh 2 adds another resident beside the first. It gets its own folder, container,
config, API key file, command ( keeper2 ) and service ( keeper2 ), and its own archive repo. Nothing that
belongs to the first resident is touched, and the two containers can't see each other. Both run the same
keeper code and get the same birth message. Use a separate API key so their spending can be told apart.
Off by default. To let two residents on the same server write to each other, add to each one's config the
other's folder, for example in /etc/keeper/config.toml :
mail_peer_home = " /srv/keeper2/home " # the other resident's folder
mail_open_boxes = true # this one has mail/inbox and mail/outbox from its next wake-up
and in /etc/keeper2/config.toml , mail_peer_home = "/srv/keeper/home" . Whatever one leaves in mail/outbox
in its folder is copied into the other's mail/inbox . A note is delivered when the receiver wakes, or between
its actions if it is already awake; it never wakes anyone. With mail_open_boxes left off, a resident has no
mail folder at all until the first note arrives. Only plain files with short plain names and up to 20,000 bytes
cross. Nothing in the birth message mentions any of this: if you want a resident to know, add a true line to
its state/birth_message.txt , then restart both services while both are asleep.
The service exits on its own. logs/timeline.md records when and why. The repo is the permanent record.
The server can be deleted once you've confirmed the last push arrived. The birth message tells it that
when the run ends it won't be woken again, so keep that true: a later run should start a new resident,
not wake this one.
The birth message only describes. It gives no task and no suggestion. It says what the resident has and
does not list what it

[truncated]
