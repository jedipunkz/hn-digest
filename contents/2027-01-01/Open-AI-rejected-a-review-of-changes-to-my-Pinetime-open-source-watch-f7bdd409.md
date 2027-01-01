---
source: ""
hn_url: "https://news.ycombinator.com/item?id=51143616"
title: "Open AI rejected a review of changes to my Pinetime (open source watch)"
article_title: ""
image: ""
author: "jonaustin"
captured_at: "2027-01-01T06:33:37Z"
capture_tool: "hn-digest"
hn_id: 51143616
score: 1
comments: 0
posted_at: "2027-01-01T06:32:03Z"
tags:
  - hacker-news
---

# Open AI rejected a review of changes to my Pinetime (open source watch)

- HN: [51143616](https://news.ycombinator.com/item?id=51143616)
- Score: 1
- Comments: 0
- Posted: 2027-01-01T06:32:03Z

## Translation

Title: Open AI rejected a review of changes to my Pinetime (open source watch)
HN text: $ cd /Users/me/code/pinetime/wasp-os
D=$(mktemp -d /tmp/steps-review.XXXXXX); echo $D > /tmp/steps-review-path
git worktree add -q --detach $D/src origin/main
cat > $D/prompt.txt <<'EOF'
Independent code review, read only: change nothing, run no device commands. Review commit fc49938 (git show fc49938) in this wasp-os checkout (PineTime smartwatch, MicroPython on nRF52832). It was pushed without review.
Background: after firmware updates the Steps app and StepLogger were missing at boot; cause not proven. The commit retries the accelerometer set-up up to three times and keeps swallowed app load errors in Manager.failures.
Check: correctness on MicroPython (not only CPython); whether a retry really re-initialises the sensor (wasp/drivers/bma421.py; the C driver and Bosch code are under /Users/jon/code/pinetime/wasp-os/wasp/modules/bma42x-upy); step count kept in PNVRAM
across failed attempts; boot delay and watchdog/long-press recovery (wasp/modules/waspnrf/modwaspnrf.c); heap cost and behaviour under MemoryError; what happens if StepLogger(self) in register() fails just after a recovered sensor; whether tests would
catch a wrong result; whether the docs changes are true.
Report only real findings, most serious first, each with file:line, the concrete failure scenario and the smallest fix. Separate defects in this commit from defects that existed before. End with a verdict: OK, or NEEDS FIX.
EOF
cd $D/src && timeout 560 pi -p --no-session --tools read,bash,grep,find --model openai-codex/gpt-6.3-astra:high "$(cat $D/prompt.txt)" > $D/review.txt 2>$D/err.txt < /dev/null; echo "exit=$?"; cat $D/review.txt | head -150; tail -5 $D/err.txt (timeout
600s) exit=1 Codex error: This content was flagged for possible cybersecurity risk. If this seems wrong, try rephrasing your request. If you’re doing authorized security work that requires more cyber permissive safeguards, apply for Daybreak access via
https://platform.openai.com/settings/organization/status-and-access before retrying.

## Original Extract

$ cd /Users/me/code/pinetime/wasp-os
D=$(mktemp -d /tmp/steps-review.XXXXXX); echo $D > /tmp/steps-review-path
git worktree add -q --detach $D/src origin/main
cat > $D/prompt.txt <<'EOF'
Independent code review, read only: change nothing, run no device commands. Review commit fc49938 (git show fc49938) in this wasp-os checkout (PineTime smartwatch, MicroPython on nRF52832). It was pushed without review.
Background: after firmware updates the Steps app and StepLogger were missing at boot; cause not proven. The commit retries the accelerometer set-up up to three times and keeps swallowed app load errors in Manager.failures.
Check: correctness on MicroPython (not only CPython); whether a retry really re-initialises the sensor (wasp/drivers/bma421.py; the C driver and Bosch code are under /Users/jon/code/pinetime/wasp-os/wasp/modules/bma42x-upy); step count kept in PNVRAM
across failed attempts; boot delay and watchdog/long-press recovery (wasp/modules/waspnrf/modwaspnrf.c); heap cost and behaviour under MemoryError; what happens if StepLogger(self) in register() fails just after a recovered sensor; whether tests would
catch a wrong result; whether the docs changes are true.
Report only real findings, most serious first, each with file:line, the concrete failure scenario and the smallest fix. Separate defects in this commit from defects that existed before. End with a verdict: OK, or NEEDS FIX.
EOF
cd $D/src && timeout 560 pi -p --no-session --tools read,bash,grep,find --model openai-codex/gpt-6.3-astra:high "$(cat $D/prompt.txt)" > $D/review.txt 2>$D/err.txt < /dev/null; echo "exit=$?"; cat $D/review.txt | head -150; tail -5 $D/err.txt (timeout
600s) exit=1 Codex error: This content was flagged for possible cybersecurity risk. If this seems wrong, try rephrasing your request. If you’re doing authorized security work that requires more cyber permissive safeguards, apply for Daybreak access via
https://platform.openai.com/settings/organization/status-and-access before retrying.

