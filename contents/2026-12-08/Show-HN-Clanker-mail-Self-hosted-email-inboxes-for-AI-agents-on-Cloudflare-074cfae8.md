---
source: "https://github.com/kobbe-dev/clanker-mail"
hn_url: "https://news.ycombinator.com/item?id=50809254"
title: "Show HN: Clanker-mail – Self hosted email inboxes for AI agents on Cloudflare"
article_title: "GitHub - kobbe-dev/clanker-mail: Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI. · GitHub"
image: "https://repository-images.githubusercontent.com/1482402857/9515d481-8267-4385-8c35-b2a6496f8708"
author: "tordrt"
captured_at: "2026-12-08T15:23:33Z"
capture_tool: "hn-digest"
hn_id: 50809254
score: 1
comments: 0
posted_at: "2026-12-08T15:04:01Z"
tags:
  - hacker-news
---

# Show HN: Clanker-mail – Self hosted email inboxes for AI agents on Cloudflare

- HN: [50809254](https://news.ycombinator.com/item?id=50809254)
- Source: [github.com](https://github.com/kobbe-dev/clanker-mail)
- Score: 1
- Comments: 0
- Posted: 2026-12-08T15:04:01Z

## Translation

Title: Show HN: Clanker-mail – Self hosted email inboxes for AI agents on Cloudflare
Article title: GitHub - kobbe-dev/clanker-mail: Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI. · GitHub
Description: Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI. - kobbe-dev/clanker-mail
HN text: clanker-mail gives agents their own email address and inbox. It's one Cloudflare worker with a sqlite durable object for the mailbox, and R2 for raw mail, HTML and attachments. Use it via skill + CLI or MCP. Useful for things such as: - Let agents send emails to yourself or send/forward email to your agent for picking up later. - Tasks that require an email account without giving access to your personal email. Using Gmail MCPs connected to my personal account scare me. - Public contact addresses where the agent can filter through spam and forward whats important - Testing sig-up/in flows with real emails. You need a Cloudflare account and a domain on Cloudflare. Its free to receive and send to your own emails. Sending to other email adresses requires the 5$ workers plan. May somebody find this as useful as I have.

Article text:
GitHub - kobbe-dev/clanker-mail: Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI. · GitHub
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
kobbe-dev
clanker-mail Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI.
Readme MIT license Security policy
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
66 Commits 66 Commits Folders and files
.github/ workflows .github/ workflows cli cli docs docs site site skill/ clanker-mail skill/ clanker-mail src src test test .dev.vars.example .dev.vars.example .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md INTEGRATIONS.md INTEGRATIONS.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md install.sh install.sh package-lock.json package-lock.json package.json package.json tsconfig.json tsconfig.json vitest.config.mts vitest.config.mts wrangler.jsonc wrangler.jsonc View all files Repository files navigation
Your agent's own email, so it doesn't need yours.
Let it do tasks that need an email address, without giving it access to your real inbox.
One self-contained Cloudflare Worker · SQLite Durable Object for the mailbox · R2 for raw mail, HTML, and attachments
Set it up ·
Interfaces ·
Guardrails ·
Reference ·
clankermail.com
you › My agents are maxing out the CPU. Make an account on finn.no (a secondhand
marketplace) and save searches for an upgrade in my price range.
agent › Signing up as claude+finn@agent.yourdomain.com …
$ clanker-mail wait --to claude+finn@agent.yourdomain.com --links
✓ FINN · "Verify your email address" [1] https://www.finn.no/…
Verified. Saved searches, with email alerts on:
• Ryzen 9 7950X under 4 000 kr
• Ryzen 7 7700X under 2 500 kr
• AM5 motherboard under 2 000 kr
── next morning, a scheduled agent ──────────────────────────────────
agent › $ clanker-mail inbox --unread --to claude+finn@agent.yourdomain.com
4 new alerts. One fits: Ryzen 9 7950X + AM5 board, 5 200 kr for both.
Sent it to your email: https://www.finn.no/recommerce/forsale/item/…
Example use cases
Tasks that need an email address when you'd rather not give out your personal one, like sign-ups and logins (don't abuse it).
Testing your own app's email flows : sign-up, password reset and magic links, end to end.
Public-facing addresses , like a contact address. The agent triages mail no human wants to read through, and flags or forwards what needs you.
Mail you hand off : forward an email, or send it an idea, and an agent can pick it up later.
Emails to yourself : a daily summary, a finished report or a link it found, with files attached when you need them.
Anything sensitive or critical. Use your real email for those.
Spam , or any mail people wouldn't want from an agent.
Paste this into Claude Code, Codex, or any coding agent:
Help me set up https://github.com/kobbe-dev/clanker-mail so you can have your own email address and inbox
Or do it by hand (about 5 minutes)
Deploy with the button above. Set AGENT_EMAIL and ACCESS_EMAILS .
Turn on email : your Worker's setup page links to Email Sending and Routing.
Install : curl -fsSL https://<your-worker>/install | sh and clanker-mail setup-check .
Every step in detail is under Reference .
Best for
How
CLI + skill (recommended)
Any agent that can run commands on its own machine
clanker-mail inbox | read | wait | send | reply
MCP
Agents without their own machine, or stateless environments
https://<your-worker>/mcp
REST API + webhooks
Your own apps, scripts and services
/api/* , see INTEGRATIONS.md
Web inbox
You
/ui on your Worker, or clanker-mail ui
You need a domain on Cloudflare. Most people pay nothing:
Cloudflare asks for a payment method before it turns on R2, even within the free tier. Email Sending is in beta, so check Cloudflare's pricing for changes.
+tags keep agents apart. Give each agent or site its own address, like claude+finn@… , and filter with --to , so parallel agents only wait for their own mail.
Strangers can't give orders. Mail from outside ACCESS_EMAILS , or failing DMARC, is flagged untrusted and fenced in random tags.
You approve every login by email from your own address.
You decide who it can email : an allow-list of recipients, a daily cap, or ALLOWED_RECIPIENTS=none for receive-only.
You decide what it can attach : allow or block file types with ALLOWED_ATTACHMENT_EXT and BLOCKED_ATTACHMENT_EXT , or set ALLOWED_ATTACHMENT_EXT=none to block attachments.
Recipient, send and attachment limits are optional Worker settings, listed under Reference .
For the trust model and a hardening checklist, see SECURITY.md .
Manual setup in detail
1. Deploy the Worker
Click Deploy to Cloudflare above, keep the defaults, and fill in two settings:
Open your deployed Worker URL ( https://clanker-mail.<subdomain>.workers.dev ) for a live setup checklist and copy-paste install command.
2. Enable Sending & Receiving in Cloudflare
Use AGENT_EMAIL 's exact domain (e.g. agent.yourdomain.com ):
Sending: Email Sending → Onboard Domain → enter that domain.
Receiving: Email Routing → select your domain:
For a subdomain ( claude@agent.yourdomain.com ), first add it under Settings → Subdomains .
Enable Subaddressing (for +tag s), then Routing Rules → Create address for AGENT_EMAIL → Send to a Worker → clanker-mail .
Use the Catch-all rule instead only if the domain is just for the agent: it delivers mail for every address with no rule of its own, such as typos of your own addresses. Then add @yourdomain.com to AGENT_EMAIL so the agent can reply from any of them.
Requires Node 18+. Replace with your Worker URL:
curl -fsSL https://clanker-mail. < subdomain > .workers.dev/install | sh
Installs clanker-mail to ~/.local/bin and the skill to ~/.claude/skills/clanker-mail and ~/.agents/skills/clanker-mail , then runs clanker-mail login (send the 8-character code from your ACCESS_EMAILS address to pair).
clanker-mail setup-check
CLI commands
clanker-mail inbox # what still needs attention
clanker-mail read < id > [--ui-link] # read it, or get links that open it in the web UI
clanker-mail wait --to claude+github@… --links # block until a matching email lands
clanker-mail reply < id > --body " Sounds good "
clanker-mail addresses # which address you gave which site
Run clanker-mail --help for the rest: drafts, attachments, search, screenshots, devices.
Built-in MCP support for CLI-less or MCP-first agents — exposes email_status , email_addresses , email_list , email_read , email_thread , email_wait , email_attachment , email_send , email_update , and email_drafts with the same <untrusted-email-XXXX> guardrails.
Remote HTTP ( /mcp ) — uses the same Bearer token ( API_TOKEN or a device token):
{
"mcpServers" : {
"clanker-mail" : {
"url" : " https://clanker-mail.<subdomain>.workers.dev/mcp " ,
"headers" : { "Authorization" : " Bearer <your-token> " }
}
}
}
Local stdio — reuses your clanker-mail login credentials with no token in config:
{
"mcpServers" : {
"clanker-mail" : {
"command" : " clanker-mail " ,
"args" : [ " mcp " ]
}
}
}
Web inbox
Open https://<your-worker>/ui in any browser (sign in via email-code pairing, token, or Cloudflare Access SSO), or run clanker-mail ui locally on http://127.0.0.1:4123 :
Full inbox — Inbox, Sent, Drafts, Archive, Trash, and ⌘K command palette
1-click Copy ref — copy clanker-mail read <id> or clanker-mail thread <id> straight into an agent prompt
Links to a message — #/m/<id> opens it; agents print one with clanker-mail read <id> --ui-link
Leaves mail unread — opening a message doesn't mark it read, so the agent still sees it; use Mark read
Safe HTML rendering — sandboxed iframes with remote resources blocked
Customizable — clanker-mail ui --eject exports a single-file index.html + API.md
Add any of these in Cloudflare Dashboard → Workers & Pages → clanker-mail → Settings → Variables and Secrets :
External services can integrate using email-code pairing ( /pair/start + /pair/poll ) and device-owned webhooks ( /api/webhooks ) — no manual API_TOKEN or WEBHOOK_URL copy-pasting required:
Scoped pairing ( scope: "read" | "full" ): POST /pair/start accepts optional scope ( "read" for receive-only integrations that can read mail, manage their own webhooks, and revoke themselves).
Device-owned webhooks ( /api/webhooks ): POST /api/webhooks with { url, secret, events? } ( whsec_<base64> Standard Webhooks secret; defaults to ["email.received", "draft.created", "draft.updated"] ). Revoking a device deletes its webhooks.
Standard Webhooks delivery: signed with webhook-id , Idempotency-Key , webhook-timestamp , webhook-signature , and X-Clanker-Mail-Event .
Static env webhooks: optionally set WEBHOOK_URL + WEBHOOK_SECRET in Worker Settings and test via POST /api/webhook/test .
See INTEGRATIONS.md for the full pairing, scopes, and Standard Webhooks API specification.
npm install
npx wrangler login
npx wrangler r2 bucket create clanker-mail
npx wrangler secret put AGENT_EMAIL
npx wrangler secret put ACCESS_EMAILS
npm run deploy
Update
clanker-mail status checks for new releases daily (cached); run clanker-mail update anytime to check immediately.
Updates follow releases , not main . Read the release notes before updating: the mailbox schema only migrates forward.
Deploy button copy (GitHub): Actions → Update from upstream → Run workflow merges the latest release (or git pull https://github.com/kobbe-dev/clanker-mail vX.Y.Z && git push ). Cloudflare redeploys automatically and every CLI + skill auto-updates on next run.
Clone: git pull https://github.com/kobbe-dev/clanker-mail vX.Y.Z && npm run deploy
cp .dev.vars.example .dev.vars # fill in AGENT_EMAIL, ACCESS_EMAILS
npx wrangler dev --var API_TOKEN:devtoken-devtoken
# Simulate an inbound email:
curl -X POST ' localhost:8787/cdn-cgi/handler/email?from=you@example.org&to=claude@agent.example.com ' --data-binary @test.eml
CLANKER_MAIL_URL=http://localhost:8787 CLANKER_MAIL_TOKEN=devtoken-devtoken cli/clanker-mail inbox
npm run verify # typecheck + Worker (Miniflare DO/R2) + CLI tests
Architecture & REST API
inbound: sender → AGENT_EMAIL → Email Routing → Worker email() → Durable Object SQLite + R2 (.eml, html, attachments)
outbound: clanker-mail → Worker /api/send (Bearer token) → env.EMAIL.send() → recipient
All /api/* endpoints require Authorization: Bearer <token> (device token or API_TOKEN ).
Public endpoints: GET / (setup checklist), /og.png , /health , /install , /cli , /skill , POST /pair/start , POST /pair/poll .
Give your AI agents th

[truncated]

## Original Extract

Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI. - kobbe-dev/clanker-mail

clanker-mail gives agents their own email address and inbox. It's one Cloudflare worker with a sqlite durable object for the mailbox, and R2 for raw mail, HTML and attachments. Use it via skill + CLI or MCP. Useful for things such as: - Let agents send emails to yourself or send/forward email to your agent for picking up later. - Tasks that require an email account without giving access to your personal email. Using Gmail MCPs connected to my personal account scare me. - Public contact addresses where the agent can filter through spam and forward whats important - Testing sig-up/in flows with real emails. You need a Cloudflare account and a domain on Cloudflare. Its free to receive and send to your own emails. Sending to other email adresses requires the 5$ workers plan. May somebody find this as useful as I have.

GitHub - kobbe-dev/clanker-mail: Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI. · GitHub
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
kobbe-dev
clanker-mail Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Give your AI agents their own email address and inbox on Cloudflare. 1-click Worker deploy with CLI, MCP server, agent skill, and web UI.
Readme MIT license Security policy
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
66 Commits 66 Commits Folders and files
.github/ workflows .github/ workflows cli cli docs docs site site skill/ clanker-mail skill/ clanker-mail src src test test .dev.vars.example .dev.vars.example .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md INTEGRATIONS.md INTEGRATIONS.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md install.sh install.sh package-lock.json package-lock.json package.json package.json tsconfig.json tsconfig.json vitest.config.mts vitest.config.mts wrangler.jsonc wrangler.jsonc View all files Repository files navigation
Your agent's own email, so it doesn't need yours.
Let it do tasks that need an email address, without giving it access to your real inbox.
One self-contained Cloudflare Worker · SQLite Durable Object for the mailbox · R2 for raw mail, HTML, and attachments
Set it up ·
Interfaces ·
Guardrails ·
Reference ·
clankermail.com
you › My agents are maxing out the CPU. Make an account on finn.no (a secondhand
marketplace) and save searches for an upgrade in my price range.
agent › Signing up as claude+finn@agent.yourdomain.com …
$ clanker-mail wait --to claude+finn@agent.yourdomain.com --links
✓ FINN · "Verify your email address" [1] https://www.finn.no/…
Verified. Saved searches, with email alerts on:
• Ryzen 9 7950X under 4 000 kr
• Ryzen 7 7700X under 2 500 kr
• AM5 motherboard under 2 000 kr
── next morning, a scheduled agent ──────────────────────────────────
agent › $ clanker-mail inbox --unread --to claude+finn@agent.yourdomain.com
4 new alerts. One fits: Ryzen 9 7950X + AM5 board, 5 200 kr for both.
Sent it to your email: https://www.finn.no/recommerce/forsale/item/…
Example use cases
Tasks that need an email address when you'd rather not give out your personal one, like sign-ups and logins (don't abuse it).
Testing your own app's email flows : sign-up, password reset and magic links, end to end.
Public-facing addresses , like a contact address. The agent triages mail no human wants to read through, and flags or forwards what needs you.
Mail you hand off : forward an email, or send it an idea, and an agent can pick it up later.
Emails to yourself : a daily summary, a finished report or a link it found, with files attached when you need them.
Anything sensitive or critical. Use your real email for those.
Spam , or any mail people wouldn't want from an agent.
Paste this into Claude Code, Codex, or any coding agent:
Help me set up https://github.com/kobbe-dev/clanker-mail so you can have your own email address and inbox
Or do it by hand (about 5 minutes)
Deploy with the button above. Set AGENT_EMAIL and ACCESS_EMAILS .
Turn on email : your Worker's setup page links to Email Sending and Routing.
Install : curl -fsSL https://<your-worker>/install | sh and clanker-mail setup-check .
Every step in detail is under Reference .
Best for
How
CLI + skill (recommended)
Any agent that can run commands on its own machine
clanker-mail inbox | read | wait | send | reply
MCP
Agents without their own machine, or stateless environments
https://<your-worker>/mcp
REST API + webhooks
Your own apps, scripts and services
/api/* , see INTEGRATIONS.md
Web inbox
You
/ui on your Worker, or clanker-mail ui
You need a domain on Cloudflare. Most people pay nothing:
Cloudflare asks for a payment method before it turns on R2, even within the free tier. Email Sending is in beta, so check Cloudflare's pricing for changes.
+tags keep agents apart. Give each agent or site its own address, like claude+finn@… , and filter with --to , so parallel agents only wait for their own mail.
Strangers can't give orders. Mail from outside ACCESS_EMAILS , or failing DMARC, is flagged untrusted and fenced in random tags.
You approve every login by email from your own address.
You decide who it can email : an allow-list of recipients, a daily cap, or ALLOWED_RECIPIENTS=none for receive-only.
You decide what it can attach : allow or block file types with ALLOWED_ATTACHMENT_EXT and BLOCKED_ATTACHMENT_EXT , or set ALLOWED_ATTACHMENT_EXT=none to block attachments.
Recipient, send and attachment limits are optional Worker settings, listed under Reference .
For the trust model and a hardening checklist, see SECURITY.md .
Manual setup in detail
1. Deploy the Worker
Click Deploy to Cloudflare above, keep the defaults, and fill in two settings:
Open your deployed Worker URL ( https://clanker-mail.<subdomain>.workers.dev ) for a live setup checklist and copy-paste install command.
2. Enable Sending & Receiving in Cloudflare
Use AGENT_EMAIL 's exact domain (e.g. agent.yourdomain.com ):
Sending: Email Sending → Onboard Domain → enter that domain.
Receiving: Email Routing → select your domain:
For a subdomain ( claude@agent.yourdomain.com ), first add it under Settings → Subdomains .
Enable Subaddressing (for +tag s), then Routing Rules → Create address for AGENT_EMAIL → Send to a Worker → clanker-mail .
Use the Catch-all rule instead only if the domain is just for the agent: it delivers mail for every address with no rule of its own, such as typos of your own addresses. Then add @yourdomain.com to AGENT_EMAIL so the agent can reply from any of them.
Requires Node 18+. Replace with your Worker URL:
curl -fsSL https://clanker-mail. < subdomain > .workers.dev/install | sh
Installs clanker-mail to ~/.local/bin and the skill to ~/.claude/skills/clanker-mail and ~/.agents/skills/clanker-mail , then runs clanker-mail login (send the 8-character code from your ACCESS_EMAILS address to pair).
clanker-mail setup-check
CLI commands
clanker-mail inbox # what still needs attention
clanker-mail read < id > [--ui-link] # read it, or get links that open it in the web UI
clanker-mail wait --to claude+github@… --links # block until a matching email lands
clanker-mail reply < id > --body " Sounds good "
clanker-mail addresses # which address you gave which site
Run clanker-mail --help for the rest: drafts, attachments, search, screenshots, devices.
Built-in MCP support for CLI-less or MCP-first agents — exposes email_status , email_addresses , email_list , email_read , email_thread , email_wait , email_attachment , email_send , email_update , and email_drafts with the same <untrusted-email-XXXX> guardrails.
Remote HTTP ( /mcp ) — uses the same Bearer token ( API_TOKEN or a device token):
{
"mcpServers" : {
"clanker-mail" : {
"url" : " https://clanker-mail.<subdomain>.workers.dev/mcp " ,
"headers" : { "Authorization" : " Bearer <your-token> " }
}
}
}
Local stdio — reuses your clanker-mail login credentials with no token in config:
{
"mcpServers" : {
"clanker-mail" : {
"command" : " clanker-mail " ,
"args" : [ " mcp " ]
}
}
}
Web inbox
Open https://<your-worker>/ui in any browser (sign in via email-code pairing, token, or Cloudflare Access SSO), or run clanker-mail ui locally on http://127.0.0.1:4123 :
Full inbox — Inbox, Sent, Drafts, Archive, Trash, and ⌘K command palette
1-click Copy ref — copy clanker-mail read <id> or clanker-mail thread <id> straight into an agent prompt
Links to a message — #/m/<id> opens it; agents print one with clanker-mail read <id> --ui-link
Leaves mail unread — opening a message doesn't mark it read, so the agent still sees it; use Mark read
Safe HTML rendering — sandboxed iframes with remote resources blocked
Customizable — clanker-mail ui --eject exports a single-file index.html + API.md
Add any of these in Cloudflare Dashboard → Workers & Pages → clanker-mail → Settings → Variables and Secrets :
External services can integrate using email-code pairing ( /pair/start + /pair/poll ) and device-owned webhooks ( /api/webhooks ) — no manual API_TOKEN or WEBHOOK_URL copy-pasting required:
Scoped pairing ( scope: "read" | "full" ): POST /pair/start accepts optional scope ( "read" for receive-only integrations that can read mail, manage their own webhooks, and revoke themselves).
Device-owned webhooks ( /api/webhooks ): POST /api/webhooks with { url, secret, events? } ( whsec_<base64> Standard Webhooks secret; defaults to ["email.received", "draft.created", "draft.updated"] ). Revoking a device deletes its webhooks.
Standard Webhooks delivery: signed with webhook-id , Idempotency-Key , webhook-timestamp , webhook-signature , and X-Clanker-Mail-Event .
Static env webhooks: optionally set WEBHOOK_URL + WEBHOOK_SECRET in Worker Settings and test via POST /api/webhook/test .
See INTEGRATIONS.md for the full pairing, scopes, and Standard Webhooks API specification.
npm install
npx wrangler login
npx wrangler r2 bucket create clanker-mail
npx wrangler secret put AGENT_EMAIL
npx wrangler secret put ACCESS_EMAILS
npm run deploy
Update
clanker-mail status checks for new releases daily (cached); run clanker-mail update anytime to check immediately.
Updates follow releases , not main . Read the release notes before updating: the mailbox schema only migrates forward.
Deploy button copy (GitHub): Actions → Update from upstream → Run workflow merges the latest release (or git pull https://github.com/kobbe-dev/clanker-mail vX.Y.Z && git push ). Cloudflare redeploys automatically and every CLI + skill auto-updates on next run.
Clone: git pull https://github.com/kobbe-dev/clanker-mail vX.Y.Z && npm run deploy
cp .dev.vars.example .dev.vars # fill in AGENT_EMAIL, ACCESS_EMAILS
npx wrangler dev --var API_TOKEN:devtoken-devtoken
# Simulate an inbound email:
curl -X POST ' localhost:8787/cdn-cgi/handler/email?from=you@example.org&to=claude@agent.example.com ' --data-binary @test.eml
CLANKER_MAIL_URL=http://localhost:8787 CLANKER_MAIL_TOKEN=devtoken-devtoken cli/clanker-mail inbox
npm run verify # typecheck + Worker (Miniflare DO/R2) + CLI tests
Architecture & REST API
inbound: sender → AGENT_EMAIL → Email Routing → Worker email() → Durable Object SQLite + R2 (.eml, html, attachments)
outbound: clanker-mail → Worker /api/send (Bearer token) → env.EMAIL.send() → recipient
All /api/* endpoints require Authorization: Bearer <token> (device token or API_TOKEN ).
Public endpoints: GET / (setup checklist), /og.png , /health , /install , /cli , /skill , POST /pair/start , POST /pair/poll .
Give your AI agents th

[truncated]
