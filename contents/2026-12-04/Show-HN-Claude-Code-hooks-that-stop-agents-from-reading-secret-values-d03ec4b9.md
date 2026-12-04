---
source: "https://github.com/alittlenerdy/claude-code-safety-hooks"
hn_url: "https://news.ycombinator.com/item?id=50760961"
title: "Show HN: Claude Code hooks that stop agents from reading secret values"
article_title: "GitHub - alittlenerdy/claude-code-safety-hooks: Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not. · GitHub"
image: "https://opengraph.githubassets.com/6326fb0174c74f01b43f7710657dab1f390d32e8a9c46c215c05614a830d97a5/alittlenerdy/claude-code-safety-hooks"
author: "j1mmyhackett"
captured_at: "2026-12-04T14:24:28Z"
capture_tool: "hn-digest"
hn_id: 50760961
score: 1
comments: 1
posted_at: "2026-12-04T14:07:38Z"
tags:
  - hacker-news
---

# Show HN: Claude Code hooks that stop agents from reading secret values

- HN: [50760961](https://news.ycombinator.com/item?id=50760961)
- Source: [github.com](https://github.com/alittlenerdy/claude-code-safety-hooks)
- Score: 1
- Comments: 1
- Posted: 2026-12-04T14:07:38Z

## Translation

Title: Show HN: Claude Code hooks that stop agents from reading secret values
Article title: GitHub - alittlenerdy/claude-code-safety-hooks: Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not. · GitHub
Description: Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not. - alittlenerdy/claude-code-safety-hooks

Article text:
GitHub - alittlenerdy/claude-code-safety-hooks: Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not. · GitHub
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
alittlenerdy
claude-code-safety-hooks Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
.github/ workflows .github/ workflows examples examples hooks hooks tests tests .gitignore .gitignore LICENSE LICENSE README.md README.md View all files Repository files navigation
Stop your AI agent from reading secret values out of .env , vercel env pull , printenv and 30+ workarounds. Names are free, values are not.
Four small, dependency-free Python hooks for Claude Code :
An agent that needs to know which environment variables exist almost never needs their values. But the obvious commands ( vercel env pull , cat .env.local , printenv ) dump every value into the session transcript. Transcripts persist, and rotating a credential does not scrub history. The cheap fix is to never read the value at all.
Telling the agent "be careful with .env files" does not hold up. It works around the instruction with grep , python -c "open(...)" , find -exec cat or a while read loop. These hooks enforce the rule at the tool-call boundary, and every block message hands the agent a safe command, so it can keep working.
A guard that matches vercel env pull has to match it however it is launched. In our own setup an agent ran timeout 60 vercel env pull ... --environment=production to read a few counters, and the guard let it through: it stripped bare wrappers like env or nice , but not a wrapper that takes its own arguments. Every production value for four projects landed on disk (deleted within minutes, nothing printed, logged as an incident). The guard now strips timeout / gtimeout DURATION , flock LOCK , taskset , chrt , ionice , doas , chronic , unbuffer and watch , including their options and option values ( nice -n 10 , timeout -k 5 ). Six new test cases cover the exact shape plus allow cases ( timeout 60 npm run build , timeout 60 vercel env ls ).
Blocking shell reads doesn't cover an agent that opens a vendor's API-key page in a browser and reads the page text. It happened twice in one afternoon before chrome-secret-redact.py existed. The redactor rewrites the tool output, so the key never reaches the transcript. It can't redact a screenshot: pair it with a rule never to screenshot key pages.
Requires Python 3.9+ on your PATH as python3 . No packages.
git clone https://github.com/alittlenerdy/claude-code-safety-hooks.git
mkdir -p ~ /.claude/hooks
cp claude-code-safety-hooks/hooks/ * .py ~ /.claude/hooks/
Then merge this into ~/.claude/settings.json (global) or .claude/settings.json (one project). The same block is in examples/settings.json . Use only the hooks you want.
{
"hooks" : {
"UserPromptSubmit" : [
{ "hooks" : [ { "type" : " command " , "command" : " python3 \" $HOME/.claude/hooks/secret-guard.py \" " , "timeout" : 10 } ] }
],
"PreToolUse" : [
{
"matcher" : " Bash|Read|Edit|NotebookEdit " ,
"hooks" : [ { "type" : " command " , "command" : " python3 \" $HOME/.claude/hooks/secret-exposure-guard.py \" " , "timeout" : 10 } ]
}
],
"Stop" : [
{ "hooks" : [ { "type" : " command " , "command" : " python3 \" $HOME/.claude/hooks/needs-you-gate.py \" " , "timeout" : 10 } ] }
]
}
}
Notes, checked against the hooks reference :
The PreToolUse matcher must list Read , Edit and NotebookEdit as well as Bash . Those tools take a file path rather than a shell command, so they leak a dotenv just as cat does.
Stop and UserPromptSubmit do not take a matcher.
Run /hooks inside Claude Code to confirm they loaded.
HOOKS_DIR= ~ /.claude/hooks claude-code-safety-hooks/tests/run-hook-tests.sh
What secret-exposure-guard blocks
vercel env pull and vercel env get (use vercel env ls )
Whole-environment dumps: printenv , bare env , bare set , export -p , declare -p
Printers on a dotenv ( .env , .env.local , .env.production at any path): cat , head , tail , less , more , bat , strings , xxd , od , base64 , nl , open , tee , pbcopy
Copiers on a dotenv: cp , scp , rsync , install , ditto
Matchers that print the matching line, which carries the value: grep , rg , awk , sed , perl , jq , and cut on any field but 1
git show , git log -p and git diff on a dotenv path, including HEAD:.env
The same readers on other credential files: ~/.aws/credentials , .netrc , .npmrc , .pgpass , .pypirc , .git-credentials , ~/.ssh/id_* , ~/.config/gh/hosts.yml , ~/.kube/config , *.pem , *.p12 , service-account*.json , client_secret*.json ( *.pub keys are allowed)
Evasions: find -exec cat , | xargs cat , cat < .env.local , python3 -c "print(open('.env.local').read())" , node -e "...readFileSync('.env.local')..." , a while read loop over a dotenv, bash -lc "..." wrappers, env-var prefixes, backslash-escaped commands, subshells and chains
echo or printf of a secret-named variable ( $API_KEY , ${SLACK_BOT_TOKEN} )
curl -v or --trace on a request that carries an Authorization header
Secret managers: supabase secrets list --reveal , gh secret list --json ...,value , security find-generic-password -w , op read , bw get password , aws secretsmanager get-secret-value , aws ssm get-parameter --with-decryption , gcloud secrets versions access , kubectl get secret -o yaml|json , doppler secrets , heroku config , stripe config --list
The Read , Edit and NotebookEdit tools on a dotenv or credential file. Write is allowed, because creating a dotenv sends a value out of the session, not in.
Explicitly allowed (covered by the self-test, so agents always have a legal move):
vercel env ls # names only
grep -oE ' ^[A-Z_]+ ' .env.local | sort -u # names only
grep -c ' ^STRIPE_SECRET_KEY= ' .env.local # is it set? 0 or 1
cut -d= -f1 .env.local # names only
printenv | cut -d= -f1 # names only
compgen -v # shell variable names
node --env-file=.env.local script.js # loads without printing
source .env.local # loads without printing
v= " $API_KEY " ; echo " len= ${ # v} ... ${v : -4} " # fingerprint, not value
grep -rn API_KEY src/ # searching code for a name
Known gaps, on purpose: grep -r SOME_NAME . across a tree that happens to contain a dotenv looks exactly like a legitimate code search. A guard that fires on every code search gets switched off, so this one stays open. And nothing here can retract a value that has already reached a transcript. If that happens, rotate it.
The human can bypass secret-exposure-guard deliberately:
CLAUDE_ALLOW_SECRET_EXPOSURE=1 vercel env pull .env.local
The hook honors the variable inline, as a prefix anywhere in the command, or exported in the environment Claude Code runs in. The exported form is the only one the path-addressed tools ( Read , Edit ) can see. Nothing stops an agent from typing the prefix itself. This is a speed bump against accidents, which covers almost every real leak, not a sandbox.
It works with no configuration. To personalize it:
{ "user" : " Sam " , "decisions_path" : " docs/DECISIONS.md " , "extra_triggers" : [ " \\ bover to you \\ b " ] }
Environment variables override the file. The gate blocks at most once per turn: the second stop ( stop_hook_active: true ) always goes through, so it cannot loop.
Fail open. Malformed input, an internal error or a missing file allows the call. A guard that breaks sessions gets deleted.
Never echo the secret. Block messages name the pattern, never the value. secret-guard shows at most a three-character masked preview.
Every block names a safe alternative , and the self-test covers each alternative, so the guard cannot block its own advice.
tests/run-hook-tests.sh
This runs every hook's --self-test , then checks that each hook fails open on malformed stdin. Current counts: secret-exposure-guard 136 cases (80 block, 51 allow, 5 end-to-end), secret-guard 15, needs-you-gate 13, chrome-secret-redact 5 (synthetic fixtures). CI runs the same script on Linux and macOS with Python 3.10, 3.12 and 3.13.
Built by Playground Giants · @j1mmyhackett
Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not. - alittlenerdy/claude-code-safety-hooks

GitHub - alittlenerdy/claude-code-safety-hooks: Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not. · GitHub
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
alittlenerdy
claude-code-safety-hooks Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
.github/ workflows .github/ workflows examples examples hooks hooks tests tests .gitignore .gitignore LICENSE LICENSE README.md README.md View all files Repository files navigation
Stop your AI agent from reading secret values out of .env , vercel env pull , printenv and 30+ workarounds. Names are free, values are not.
Four small, dependency-free Python hooks for Claude Code :
An agent that needs to know which environment variables exist almost never needs their values. But the obvious commands ( vercel env pull , cat .env.local , printenv ) dump every value into the session transcript. Transcripts persist, and rotating a credential does not scrub history. The cheap fix is to never read the value at all.
Telling the agent "be careful with .env files" does not hold up. It works around the instruction with grep , python -c "open(...)" , find -exec cat or a while read loop. These hooks enforce the rule at the tool-call boundary, and every block message hands the agent a safe command, so it can keep working.
A guard that matches vercel env pull has to match it however it is launched. In our own setup an agent ran timeout 60 vercel env pull ... --environment=production to read a few counters, and the guard let it through: it stripped bare wrappers like env or nice , but not a wrapper that takes its own arguments. Every production value for four projects landed on disk (deleted within minutes, nothing printed, logged as an incident). The guard now strips timeout / gtimeout DURATION , flock LOCK , taskset , chrt , ionice , doas , chronic , unbuffer and watch , including their options and option values ( nice -n 10 , timeout -k 5 ). Six new test cases cover the exact shape plus allow cases ( timeout 60 npm run build , timeout 60 vercel env ls ).
Blocking shell reads doesn't cover an agent that opens a vendor's API-key page in a browser and reads the page text. It happened twice in one afternoon before chrome-secret-redact.py existed. The redactor rewrites the tool output, so the key never reaches the transcript. It can't redact a screenshot: pair it with a rule never to screenshot key pages.
Requires Python 3.9+ on your PATH as python3 . No packages.
git clone https://github.com/alittlenerdy/claude-code-safety-hooks.git
mkdir -p ~ /.claude/hooks
cp claude-code-safety-hooks/hooks/ * .py ~ /.claude/hooks/
Then merge this into ~/.claude/settings.json (global) or .claude/settings.json (one project). The same block is in examples/settings.json . Use only the hooks you want.
{
"hooks" : {
"UserPromptSubmit" : [
{ "hooks" : [ { "type" : " command " , "command" : " python3 \" $HOME/.claude/hooks/secret-guard.py \" " , "timeout" : 10 } ] }
],
"PreToolUse" : [
{
"matcher" : " Bash|Read|Edit|NotebookEdit " ,
"hooks" : [ { "type" : " command " , "command" : " python3 \" $HOME/.claude/hooks/secret-exposure-guard.py \" " , "timeout" : 10 } ]
}
],
"Stop" : [
{ "hooks" : [ { "type" : " command " , "command" : " python3 \" $HOME/.claude/hooks/needs-you-gate.py \" " , "timeout" : 10 } ] }
]
}
}
Notes, checked against the hooks reference :
The PreToolUse matcher must list Read , Edit and NotebookEdit as well as Bash . Those tools take a file path rather than a shell command, so they leak a dotenv just as cat does.
Stop and UserPromptSubmit do not take a matcher.
Run /hooks inside Claude Code to confirm they loaded.
HOOKS_DIR= ~ /.claude/hooks claude-code-safety-hooks/tests/run-hook-tests.sh
What secret-exposure-guard blocks
vercel env pull and vercel env get (use vercel env ls )
Whole-environment dumps: printenv , bare env , bare set , export -p , declare -p
Printers on a dotenv ( .env , .env.local , .env.production at any path): cat , head , tail , less , more , bat , strings , xxd , od , base64 , nl , open , tee , pbcopy
Copiers on a dotenv: cp , scp , rsync , install , ditto
Matchers that print the matching line, which carries the value: grep , rg , awk , sed , perl , jq , and cut on any field but 1
git show , git log -p and git diff on a dotenv path, including HEAD:.env
The same readers on other credential files: ~/.aws/credentials , .netrc , .npmrc , .pgpass , .pypirc , .git-credentials , ~/.ssh/id_* , ~/.config/gh/hosts.yml , ~/.kube/config , *.pem , *.p12 , service-account*.json , client_secret*.json ( *.pub keys are allowed)
Evasions: find -exec cat , | xargs cat , cat < .env.local , python3 -c "print(open('.env.local').read())" , node -e "...readFileSync('.env.local')..." , a while read loop over a dotenv, bash -lc "..." wrappers, env-var prefixes, backslash-escaped commands, subshells and chains
echo or printf of a secret-named variable ( $API_KEY , ${SLACK_BOT_TOKEN} )
curl -v or --trace on a request that carries an Authorization header
Secret managers: supabase secrets list --reveal , gh secret list --json ...,value , security find-generic-password -w , op read , bw get password , aws secretsmanager get-secret-value , aws ssm get-parameter --with-decryption , gcloud secrets versions access , kubectl get secret -o yaml|json , doppler secrets , heroku config , stripe config --list
The Read , Edit and NotebookEdit tools on a dotenv or credential file. Write is allowed, because creating a dotenv sends a value out of the session, not in.
Explicitly allowed (covered by the self-test, so agents always have a legal move):
vercel env ls # names only
grep -oE ' ^[A-Z_]+ ' .env.local | sort -u # names only
grep -c ' ^STRIPE_SECRET_KEY= ' .env.local # is it set? 0 or 1
cut -d= -f1 .env.local # names only
printenv | cut -d= -f1 # names only
compgen -v # shell variable names
node --env-file=.env.local script.js # loads without printing
source .env.local # loads without printing
v= " $API_KEY " ; echo " len= ${ # v} ... ${v : -4} " # fingerprint, not value
grep -rn API_KEY src/ # searching code for a name
Known gaps, on purpose: grep -r SOME_NAME . across a tree that happens to contain a dotenv looks exactly like a legitimate code search. A guard that fires on every code search gets switched off, so this one stays open. And nothing here can retract a value that has already reached a transcript. If that happens, rotate it.
The human can bypass secret-exposure-guard deliberately:
CLAUDE_ALLOW_SECRET_EXPOSURE=1 vercel env pull .env.local
The hook honors the variable inline, as a prefix anywhere in the command, or exported in the environment Claude Code runs in. The exported form is the only one the path-addressed tools ( Read , Edit ) can see. Nothing stops an agent from typing the prefix itself. This is a speed bump against accidents, which covers almost every real leak, not a sandbox.
It works with no configuration. To personalize it:
{ "user" : " Sam " , "decisions_path" : " docs/DECISIONS.md " , "extra_triggers" : [ " \\ bover to you \\ b " ] }
Environment variables override the file. The gate blocks at most once per turn: the second stop ( stop_hook_active: true ) always goes through, so it cannot loop.
Fail open. Malformed input, an internal error or a missing file allows the call. A guard that breaks sessions gets deleted.
Never echo the secret. Block messages name the pattern, never the value. secret-guard shows at most a three-character masked preview.
Every block names a safe alternative , and the self-test covers each alternative, so the guard cannot block its own advice.
tests/run-hook-tests.sh
This runs every hook's --self-test , then checks that each hook fails open on malformed stdin. Current counts: secret-exposure-guard 136 cases (80 block, 51 allow, 5 end-to-end), secret-guard 15, needs-you-gate 13, chrome-secret-redact 5 (synthetic fixtures). CI runs the same script on Linux and macOS with Python 3.10, 3.12 and 3.13.
Built by Playground Giants · @j1mmyhackett
Stop your AI agent from reading secret values out of .env, vercel env pull, printenv and 30+ workarounds. Names are free, values are not.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
