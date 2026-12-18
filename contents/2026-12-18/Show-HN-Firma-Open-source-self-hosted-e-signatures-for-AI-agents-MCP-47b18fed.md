---
source: "https://github.com/mmajoris/firma"
hn_url: "https://news.ycombinator.com/item?id=50951857"
title: "Show HN: Firma – Open-source, self-hosted e-signatures for AI agents (MCP)"
article_title: "GitHub - mmajoris/firma: Agent-first, legally binding electronic signature platform (MCP + REST) · GitHub"
image: "https://opengraph.githubassets.com/df57f51c360ca8d23f037159b086586276bdee5b79fe395c5f6f99e3bbe3583f/mmajoris/firma"
author: "mmajoris"
captured_at: "2026-12-18T14:44:25Z"
capture_tool: "hn-digest"
hn_id: 50951857
score: 2
comments: 0
posted_at: "2026-12-18T14:22:32Z"
tags:
  - hacker-news
---

# Show HN: Firma – Open-source, self-hosted e-signatures for AI agents (MCP)

- HN: [50951857](https://news.ycombinator.com/item?id=50951857)
- Source: [github.com](https://github.com/mmajoris/firma)
- Score: 2
- Comments: 0
- Posted: 2026-12-18T14:22:32Z

## Translation

Title: Show HN: Firma – Open-source, self-hosted e-signatures for AI agents (MCP)
Article title: GitHub - mmajoris/firma: Agent-first, legally binding electronic signature platform (MCP + REST) · GitHub
Description: Agent-first, legally binding electronic signature platform (MCP + REST) - mmajoris/firma

Article text:
GitHub - mmajoris/firma: Agent-first, legally binding electronic signature platform (MCP + REST) · GitHub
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
mmajoris
firma Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Agent-first, legally binding electronic signature platform (MCP + REST)
Readme MIT license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
5 Commits 5 Commits Folders and files
docs docs public public scripts scripts src src .env.example .env.example .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md next.config.ts next.config.ts package.json package.json pnpm-lock.yaml pnpm-lock.yaml postcss.config.mjs postcss.config.mjs tsconfig.json tsconfig.json View all files Repository files navigation
Open-source, self-hosted DocuSign alternative built for AI agents — native Streamable HTTP MCP ( /mcp ) + REST ( /api/v1/* ), ESIGN Act & UETA compliant, with tamper-evident PDF flattening and zero-upload SHA-256 verification.
👉 Try the 10-second live signing demo at firma-open.com/demo — draw or type a signature, download the real flattened 3-page PDF + Certificate of Completion, and verify its SHA-256 hash on /verify . Zero signup, zero server storage.
Most e-signature tools are built around clunky web dashboards and per-envelope SaaS pricing. Firma flips the model:
AI agents handle orchestration — draft agreements in Markdown/HTML or upload existing PDFs over MCP or REST , collect unique signing links, send reminders, void drafts, and download sealed PDFs without leaving your coding/agent harness.
Humans get a fast, zero-account signing experience — clean rendered PDF, explicit ESIGN consent, drawn or typed ink signature, and instant sealed PDF download.
Cryptographic proof of integrity — signatures are flattened into the PDF content stream ( pdf-lib ), sealed with a hash-chained Certificate of Completion , and verifiable locally in any browser via Web Crypto SHA-256 (your PDF never leaves your device).
Legal & Cryptographic Guarantees
ESIGN Act (15 U.S.C. § 7001) & UETA Compliant : Explicit electronic records disclosure & affirmative consent capture (versioned + timestamped), right-to-decline with recorded reason, and signer attribution.
Tamper-Evident Flattening : Drawn or typed high-DPI signatures and placed fields are permanently burned into the PDF content stream ( pdf-lib ).
Certificate of Completion : Every executed PDF appends a formal Certificate of Completion listing the original PDF SHA-256 fingerprint, all signer verification details (IP, User-Agent, ESIGN consent timestamp, UTC signing timestamp, signature snapshot), and the full audit log.
Cryptographic Hash-Chained Audit Trail : Every audit event hashes its payload with the previous event's hash ( prev_hash → event_hash ).
Zero-Upload Public Verification ( /verify ) : Any party can drop a signed PDF into /verify — hashed locally in the browser via Web Crypto SHA-256 — to prove it has not been altered by even a single byte.
Self-Hosting on Vercel (2 Minutes)
Click Deploy with Vercel above (or clone and run vercel --prod ), then add your domain (e.g. firma.example.com ) in Vercel Project → Settings → Domains :
Subdomain CNAME : firma → cname.vercel-dns.com
Apex A record : @ → 76.76.21.21
2. Storage (Vercel Marketplace / Storage Tab)
Attach two Vercel-native stores to the project (Vercel automatically injects their env vars):
PostgreSQL (e.g., Neon / Prisma Postgres → injects POSTGRES_URL / DATABASE_URL ; tables are auto-created on first request, or run src/lib/db/schema.sql ).
Vercel Blob (Storage → Blob → injects BLOB_READ_WRITE_TOKEN ).
Set these in Vercel Project → Settings → Environment Variables :
Connecting Your AI Agents (MCP)
Firma exposes a stateless Streamable HTTP MCP server at https://your-firma-domain.com/mcp (see docs/AGENT_INTEGRATION.md for Claude Code, Cursor, Antigravity, Windsurf, and mcp-remote guides).
{
"mcpServers" : {
"firma" : {
"url" : " https://your-firma-domain.com/mcp " ,
"headers" : {
"Authorization" : " Bearer YOUR_FIRMA_API_KEY "
}
}
}
}
Available MCP Tools
Tool
Description
create_document
Create a document from markdown , html , pdf_base64 , or pdf_url with 1+ signers (parallel or sequential) and optional fields . Returns unique signing URLs.
list_documents
List documents filtered by status ( pending , in_progress , completed , declined , voided , expired ).
get_document
Inspect full document status, signer progress, signing links, SHA-256 hashes, and audit chain integrity.
get_signing_links
Quickly fetch all signer statuses and signing URLs for a document.
send_reminder
Re-send email invite (if Resend configured) and return active signing link.
void_document
Void an active document with a recorded reason.
get_signed_pdf
Get the signed PDF download URL (and optional include_base64: true bytes) + SHA-256 hash.
verify_document
Verify a document by document_id or sha256 hash.
REST API Quick Example
curl -X POST https://your-firma-domain.com/api/v1/documents \
-H " Authorization: Bearer $FIRMA_API_KEY " \
-H " Content-Type: application/json " \
-d ' {
"title": "Consulting Agreement",
"markdown": "# Consulting Agreement\n\nServices and terms...",
"sender_name": "Acme LLC",
"signers": [
{ "name": "Jane Doe", "email": "jane@example.com", "role": "Client" }
]
} '
Local Development & Testing
pnpm install
pnpm dev # Uses .firma-data/ locally if DATABASE_URL & BLOB_READ_WRITE_TOKEN are unset
pnpm test:e2e # Runs end-to-end MCP, signing, PDF flattening, demo, and SHA-256 verification suite
Contributing
Contributions are welcome! Check out CONTRIBUTING.md to get started locally.
Agent-first, legally binding electronic signature platform (MCP + REST)
Readme MIT license Contributing
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Agent-first, legally binding electronic signature platform (MCP + REST) - mmajoris/firma

GitHub - mmajoris/firma: Agent-first, legally binding electronic signature platform (MCP + REST) · GitHub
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
mmajoris
firma Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Agent-first, legally binding electronic signature platform (MCP + REST)
Readme MIT license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
5 Commits 5 Commits Folders and files
docs docs public public scripts scripts src src .env.example .env.example .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md next.config.ts next.config.ts package.json package.json pnpm-lock.yaml pnpm-lock.yaml postcss.config.mjs postcss.config.mjs tsconfig.json tsconfig.json View all files Repository files navigation
Open-source, self-hosted DocuSign alternative built for AI agents — native Streamable HTTP MCP ( /mcp ) + REST ( /api/v1/* ), ESIGN Act & UETA compliant, with tamper-evident PDF flattening and zero-upload SHA-256 verification.
👉 Try the 10-second live signing demo at firma-open.com/demo — draw or type a signature, download the real flattened 3-page PDF + Certificate of Completion, and verify its SHA-256 hash on /verify . Zero signup, zero server storage.
Most e-signature tools are built around clunky web dashboards and per-envelope SaaS pricing. Firma flips the model:
AI agents handle orchestration — draft agreements in Markdown/HTML or upload existing PDFs over MCP or REST , collect unique signing links, send reminders, void drafts, and download sealed PDFs without leaving your coding/agent harness.
Humans get a fast, zero-account signing experience — clean rendered PDF, explicit ESIGN consent, drawn or typed ink signature, and instant sealed PDF download.
Cryptographic proof of integrity — signatures are flattened into the PDF content stream ( pdf-lib ), sealed with a hash-chained Certificate of Completion , and verifiable locally in any browser via Web Crypto SHA-256 (your PDF never leaves your device).
Legal & Cryptographic Guarantees
ESIGN Act (15 U.S.C. § 7001) & UETA Compliant : Explicit electronic records disclosure & affirmative consent capture (versioned + timestamped), right-to-decline with recorded reason, and signer attribution.
Tamper-Evident Flattening : Drawn or typed high-DPI signatures and placed fields are permanently burned into the PDF content stream ( pdf-lib ).
Certificate of Completion : Every executed PDF appends a formal Certificate of Completion listing the original PDF SHA-256 fingerprint, all signer verification details (IP, User-Agent, ESIGN consent timestamp, UTC signing timestamp, signature snapshot), and the full audit log.
Cryptographic Hash-Chained Audit Trail : Every audit event hashes its payload with the previous event's hash ( prev_hash → event_hash ).
Zero-Upload Public Verification ( /verify ) : Any party can drop a signed PDF into /verify — hashed locally in the browser via Web Crypto SHA-256 — to prove it has not been altered by even a single byte.
Self-Hosting on Vercel (2 Minutes)
Click Deploy with Vercel above (or clone and run vercel --prod ), then add your domain (e.g. firma.example.com ) in Vercel Project → Settings → Domains :
Subdomain CNAME : firma → cname.vercel-dns.com
Apex A record : @ → 76.76.21.21
2. Storage (Vercel Marketplace / Storage Tab)
Attach two Vercel-native stores to the project (Vercel automatically injects their env vars):
PostgreSQL (e.g., Neon / Prisma Postgres → injects POSTGRES_URL / DATABASE_URL ; tables are auto-created on first request, or run src/lib/db/schema.sql ).
Vercel Blob (Storage → Blob → injects BLOB_READ_WRITE_TOKEN ).
Set these in Vercel Project → Settings → Environment Variables :
Connecting Your AI Agents (MCP)
Firma exposes a stateless Streamable HTTP MCP server at https://your-firma-domain.com/mcp (see docs/AGENT_INTEGRATION.md for Claude Code, Cursor, Antigravity, Windsurf, and mcp-remote guides).
{
"mcpServers" : {
"firma" : {
"url" : " https://your-firma-domain.com/mcp " ,
"headers" : {
"Authorization" : " Bearer YOUR_FIRMA_API_KEY "
}
}
}
}
Available MCP Tools
Tool
Description
create_document
Create a document from markdown , html , pdf_base64 , or pdf_url with 1+ signers (parallel or sequential) and optional fields . Returns unique signing URLs.
list_documents
List documents filtered by status ( pending , in_progress , completed , declined , voided , expired ).
get_document
Inspect full document status, signer progress, signing links, SHA-256 hashes, and audit chain integrity.
get_signing_links
Quickly fetch all signer statuses and signing URLs for a document.
send_reminder
Re-send email invite (if Resend configured) and return active signing link.
void_document
Void an active document with a recorded reason.
get_signed_pdf
Get the signed PDF download URL (and optional include_base64: true bytes) + SHA-256 hash.
verify_document
Verify a document by document_id or sha256 hash.
REST API Quick Example
curl -X POST https://your-firma-domain.com/api/v1/documents \
-H " Authorization: Bearer $FIRMA_API_KEY " \
-H " Content-Type: application/json " \
-d ' {
"title": "Consulting Agreement",
"markdown": "# Consulting Agreement\n\nServices and terms...",
"sender_name": "Acme LLC",
"signers": [
{ "name": "Jane Doe", "email": "jane@example.com", "role": "Client" }
]
} '
Local Development & Testing
pnpm install
pnpm dev # Uses .firma-data/ locally if DATABASE_URL & BLOB_READ_WRITE_TOKEN are unset
pnpm test:e2e # Runs end-to-end MCP, signing, PDF flattening, demo, and SHA-256 verification suite
Contributing
Contributions are welcome! Check out CONTRIBUTING.md to get started locally.
Agent-first, legally binding electronic signature platform (MCP + REST)
Readme MIT license Contributing
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
