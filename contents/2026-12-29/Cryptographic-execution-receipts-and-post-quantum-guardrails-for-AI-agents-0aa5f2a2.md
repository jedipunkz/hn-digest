---
source: "https://github.com/cxp-oss/cxp"
hn_url: "https://news.ycombinator.com/item?id=51097581"
title: "Cryptographic execution receipts and post-quantum guardrails for AI agents"
article_title: "GitHub - cxp-oss/cxp: CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model.\n[truncated]"
image: "https://opengraph.githubassets.com/331b17f5d037a1dc3bb0c61b9515718cf6b0b5d2ce6215385d3360aa49cca944/cxp-oss/cxp"
author: "cxp-oss"
captured_at: "2026-12-29T02:12:01Z"
capture_tool: "hn-digest"
hn_id: 51097581
score: 1
comments: 0
posted_at: "2026-12-29T01:36:56Z"
tags:
  - hacker-news
---

# Cryptographic execution receipts and post-quantum guardrails for AI agents

- HN: [51097581](https://news.ycombinator.com/item?id=51097581)
- Source: [github.com](https://github.com/cxp-oss/cxp)
- Score: 1
- Comments: 0
- Posted: 2026-12-29T01:36:56Z

## Translation

Title: Cryptographic execution receipts and post-quantum guardrails for AI agents
Article title: GitHub - cxp-oss/cxp: CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model.
[truncated]
Description: CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model. One line to deploy — T
[truncated]

Article text:
GitHub - cxp-oss/cxp: CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model. One line to deploy — TypeScript + Python SDKs. · GitHub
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
cxp-oss
cxp Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model. One line to deploy — TypeScript + Python SDKs.
Readme MIT license Security policy
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.github/ workflows .github/ workflows examples examples packages packages scripts scripts specs specs .gitignore .gitignore LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md package-lock.json package-lock.json package.json package.json View all files Repository files navigation
CXP — Signed, checked, enforced — before your agent acts
CXP (Cryptographic eXecution Profile) is an MIT, zero-custody authorization
profile and execution-receipt layer with reference SDKs that check every
AI-agent tool call against a signed, single-use permission before it runs. It
adds no new token format: CXP profiles OAuth RAR and SD-JWT, and adds the trust
state and tamper-evident receipts around them.
A prompt-injected agent can ask for anything. It cannot forge a permission it was
never granted. CXP enforces that outside the model: over MCP tools/call , plain
JSON HTTP, and CI/CD mutations.
This repository contains the reference implementations, integration examples,
and wire specifications, and nothing else:
@cxp-js/* — eight TypeScript/ESM packages for Node 22+ with no third-party runtime dependencies (same-version @cxp-js/* siblings only), including the one-call guard and cxp-proxy wrap stdio CLI.
cxp-py — the same gate, one-call protect_mcp_server guard, CrewAI hooks, stdio wrap CLI, Merkle ledger, offline verifier, distributed stores, and integration wrappers in Python (import package cxp_gate ).
examples/ — fifteen-line guard quickstarts in TypeScript and Python plus first-class integration examples for MCP servers, Claude tool use, Claude ↔ MCP, LangGraph, and sub-agent handoffs. Each integration example has a minimal runnable script, a production deployment stack, and a security test.
specs/ — CXP-001, the IETF drafts for the CXP profile and agent tool gate, and cross-language KAT fixtures under specs/kat/ (vendor- and model-provider-neutral).
The documentation site and playground live at https://cxp.dev and are not part
of this repository.
No rebuild, no new stack. One call wraps your MCP tool registry, evaluates every
call against a signed, single-use permission before the handler runs, and returns
a signed receipt you can verify offline.
import { protectMcpServer } from "@cxp-js/adapters" ;
const server = await protectMcpServer (
{ refund : ( { amount_usd } ) => ( { refunded : amount_usd } ) } ,
{ store : "memory" , pqMode : "compliance" , budgetUsd : 50 ,
tools : { refund : { maxAmountUsd : 50 } } }
) ;
const res = await server . callTool ( "refund" , { amount_usd : 5000 , env : "default" } ) ;
console . log ( res . decision , res . reason , res . receipt_sha256 ) ;
// DENY amount_cap_exceeded <sha256> — the handler never ran
from cxp_gate import protect_mcp_server
server = protect_mcp_server (
{ "refund" : lambda args : { "refunded" : args [ "amount_usd" ]}},
store = "memory" , pq_mode = "compliance" , budget_usd = 50 ,
tools = { "refund" : { "maxAmountUsd" : 50 }},
)
res = server . call_tool ( "refund" , { "amount_usd" : 5000 , "env" : "default" })
print ( res [ "decision" ], res [ "reason" ], res [ "receipt_sha256" ])
# DENY amount_cap_exceeded <sha256> — the handler never ran
A $5,000 refund above the $50 budget is denied with amount_cap_exceeded ; a
DROP TABLE is denied by tools: { run_sql: { allowSql: "read" } } while
SELECT 1 is allowed; the signed receipt verifies offline with
verifyExecutionReceipt . The store is fail-closed: only the literal "memory"
selects in-process stores, and redis://… or postgresql://… DSNs are probed at
startup.
Wrap an existing MCP server with no code changes
npx @cxp-js/cli wrap --store memory --pq compliance -- your-mcp-server --flag
python -m cxp_gate.cli wrap --store memory --pq compliance -- your-mcp-server --flag
The wrapper signs outbound JSON-RPC tools/call frames in
params._meta.cxp_mandate and passes lifecycle frames through untouched.
--pq classical fails closed; use compliance ( hybrid-ecdsa-p256-mldsa65 ) or
cnsa20 . Python also ships CrewAI global before_tool_call /
after_tool_call hooks via protect_crewai_agent .
node examples/quickstart-ts/main.ts
python examples/quickstart-py/main.py
There are no accounts, no signup, no pricing, and no service to stand up. The
full copy-paste quickstart — Node and Python — is at https://cxp.dev/docs .
Docs and quickstart : https://cxp.dev/docs
Watch a hijacked agent get stopped : https://cxp.dev
npm packages (canonical install) : @cxp-js/* 0.3.0
Specification : CXP-001 (execution mandates,
argument constraints, algorithm matrix, principal discovery, circuit breakers,
receipts, and the reason registry)
Source repository : github.com/cxp-oss/cxp
GitHub Packages mirrors (optional) : @cxp-oss/* 0.3.0 (same code, republished to GitHub Packages; requires auth)
Linked artifacts : cxp-oss/artifacts (organization-wide provenance and storage records)
The @cxp-js/* packages declare no third-party runtime dependencies (only
same-version @cxp-js/* siblings). The Python package declares
cryptography>=51.0.1 only, for its native primitives. Everything else builds
on node:crypto , the Web Crypto API, and native ESM.
Canonical install: use @cxp-js/*
from npm. GitHub Packages does not allow an npm scope that differs from the
organization owner, so optional mirrors of the eight npm packages are also
published there under
@cxp-oss/*
( @cxp-oss/canonicalize , @cxp-oss/sign , @cxp-oss/merkle , @cxp-oss/gate ,
@cxp-oss/gate-store , @cxp-oss/verify , @cxp-oss/adapters , @cxp-oss/cli ). They are self-contained mirrors of the @cxp-js/* packages:
internal imports and sibling dependencies point at @cxp-oss/* . GitHub Packages
requires authentication even for public packages; configure npm with a GitHub
token scoped to read:packages and @cxp-oss:registry=https://npm.pkg.github.com
before installing them. The mirrors are not the recommended install path; the
canonical packages remain @cxp-js/*
on npm.
Each package has its own README with a worked example. Release v0.3.0 is
published to npm ( @cxp-js/* 0.3.0) with Sigstore provenance, mirrored to GitHub
Packages ( @cxp-oss/* 0.3.0), and published to PyPI ( cxp-py 0.3.0) via trusted
publishing with PEP 740 attestations. All eight npm packages and cxp-py are
linked in the
organization's linked artifacts .
./scripts/pack.sh builds the identical artifacts locally into dist/npm/
and dist/pypi/ .
Framework and agent integrations
@cxp-js/adapters wraps the shapes MCP servers, Claude, LangGraph, and
multi-agent systems already use, with no SDK imports and matching Python
wrappers in cxp_gate . Python also ships CrewAI global before_tool_call /
after_tool_call hooks via protect_crewai_agent .
Each example directory includes a minimal runnable main.ts , an adversarial
security/attack.ts covering scope escalation, replay, rapid-fire spend, and
tampered receipts, and a production deploy/ Compose/Caddy stack. Run any
example from the repository root with Node 22:
node examples/mcp/main.ts
node examples/mcp/security/attack.ts
Integration tests live in packages/adapters/test/adapters.test.ts and
packages/python/tests/test_adapters.py ; they cover every adapter surface,
including fail-closed denial before the underlying handler executes.
Security model in one paragraph
Every hash and signature covers RFC 8785 canonical bytes. Algorithms are keyed on
the principal class rather than globally: machine principals ( ai-agent ,
ci-runner , external-saas ) and witnesses require hybrid ECDSA P-256
and ML-DSA-65 with both verifying (strict AND); a human approver uses
hardware-bound ecdsa-p256 only, because no WebAuthn authenticator or PIV token
can produce ML-DSA. Any chain containing a hybrid hop must be hybrid at every
hop — downgrade is forbidden. Delegation is strictly monotonic: a child scope must
satisfy child_scope ⊆ parent_scope at every hop. Mandates are single-use,
TTL-bounded, and bound to one payload hash, with cumulative spend and call-velocity
checks across a rolling window. Receipts are self-contained and verifiable
offline, and can be sealed into a Merkle log for tamper evidence.
Node.js 22 or newer ( node --version ). The packages are TypeScript sources run
directly by Node's type stripping; there is no compile step for development.
# Zero third-party runtime deps (only same-version @cxp-js/*; cryptography only in Python)
./scripts/check-zero-deps.sh
# Test suite (Node.js 22+)
node --test packages/ * /test/ * .test.ts packages/ * /src/ * .test.ts
# Python: ML-DSA requires cryptography >= 51 (declared: >=51.0.1)
python3 -m venv .venv
.venv/bin/pip install ' cryptography>=51.0.1 '
.venv/bin/python -m unittest discover -s packages/python/tests -v
Packaging and releases
./scripts/pack.sh # compile + pack into dist/ (never contacts a registry)
./scripts/publish-check.sh # install the artifacts into a clean consumer and verify them
scripts/publish-check.sh is the release gate: it installs every tarball and the
wheel into a throwaway project, asserts no third-party runtime dependency is
present, and exercises canonicalization, hybrid signing, a gate allow/deny pair,
receipt verification, replay rejection and both CLIs.
Publishing runs from .github/workflows/publish.yml when a new v* tag is
pushed, with npm provenance, PyPI trusted publishing with PEP 740 attestations,
and @cxp-oss/* mirrors published to GitHub Packages with GITHUB_TOKEN .
It never publishes from a workstation, and the workflow refuses a tag whose
version does not match all eight package.json files, their @cxp-js/*
dependency pins, and pyproject.toml . The workflow can also be dispatched
manually to backfill linked-artifact metadata or GitHub Packages mirrors for an
already-published version. Never move or force-push a published tag;
supersede a release with a new version and

[truncated]

## Original Extract

CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model. One line to deploy — T
[truncated]

GitHub - cxp-oss/cxp: CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model. One line to deploy — TypeScript + Python SDKs. · GitHub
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
cxp-oss
cxp Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
CXP is a vendor-neutral, MIT-licensed authorization profile and execution-receipt layer for AI agents, MCP tools, CI runners, and sub-agent handoffs. It stops prompt injection, sub-agent escalation, and spend loops by enforcing signed, single-use permissions outside the model. One line to deploy — TypeScript + Python SDKs.
Readme MIT license Security policy
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1 Commit 1 Commit Folders and files
.github/ workflows .github/ workflows examples examples packages packages scripts scripts specs specs .gitignore .gitignore LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md package-lock.json package-lock.json package.json package.json View all files Repository files navigation
CXP — Signed, checked, enforced — before your agent acts
CXP (Cryptographic eXecution Profile) is an MIT, zero-custody authorization
profile and execution-receipt layer with reference SDKs that check every
AI-agent tool call against a signed, single-use permission before it runs. It
adds no new token format: CXP profiles OAuth RAR and SD-JWT, and adds the trust
state and tamper-evident receipts around them.
A prompt-injected agent can ask for anything. It cannot forge a permission it was
never granted. CXP enforces that outside the model: over MCP tools/call , plain
JSON HTTP, and CI/CD mutations.
This repository contains the reference implementations, integration examples,
and wire specifications, and nothing else:
@cxp-js/* — eight TypeScript/ESM packages for Node 22+ with no third-party runtime dependencies (same-version @cxp-js/* siblings only), including the one-call guard and cxp-proxy wrap stdio CLI.
cxp-py — the same gate, one-call protect_mcp_server guard, CrewAI hooks, stdio wrap CLI, Merkle ledger, offline verifier, distributed stores, and integration wrappers in Python (import package cxp_gate ).
examples/ — fifteen-line guard quickstarts in TypeScript and Python plus first-class integration examples for MCP servers, Claude tool use, Claude ↔ MCP, LangGraph, and sub-agent handoffs. Each integration example has a minimal runnable script, a production deployment stack, and a security test.
specs/ — CXP-001, the IETF drafts for the CXP profile and agent tool gate, and cross-language KAT fixtures under specs/kat/ (vendor- and model-provider-neutral).
The documentation site and playground live at https://cxp.dev and are not part
of this repository.
No rebuild, no new stack. One call wraps your MCP tool registry, evaluates every
call against a signed, single-use permission before the handler runs, and returns
a signed receipt you can verify offline.
import { protectMcpServer } from "@cxp-js/adapters" ;
const server = await protectMcpServer (
{ refund : ( { amount_usd } ) => ( { refunded : amount_usd } ) } ,
{ store : "memory" , pqMode : "compliance" , budgetUsd : 50 ,
tools : { refund : { maxAmountUsd : 50 } } }
) ;
const res = await server . callTool ( "refund" , { amount_usd : 5000 , env : "default" } ) ;
console . log ( res . decision , res . reason , res . receipt_sha256 ) ;
// DENY amount_cap_exceeded <sha256> — the handler never ran
from cxp_gate import protect_mcp_server
server = protect_mcp_server (
{ "refund" : lambda args : { "refunded" : args [ "amount_usd" ]}},
store = "memory" , pq_mode = "compliance" , budget_usd = 50 ,
tools = { "refund" : { "maxAmountUsd" : 50 }},
)
res = server . call_tool ( "refund" , { "amount_usd" : 5000 , "env" : "default" })
print ( res [ "decision" ], res [ "reason" ], res [ "receipt_sha256" ])
# DENY amount_cap_exceeded <sha256> — the handler never ran
A $5,000 refund above the $50 budget is denied with amount_cap_exceeded ; a
DROP TABLE is denied by tools: { run_sql: { allowSql: "read" } } while
SELECT 1 is allowed; the signed receipt verifies offline with
verifyExecutionReceipt . The store is fail-closed: only the literal "memory"
selects in-process stores, and redis://… or postgresql://… DSNs are probed at
startup.
Wrap an existing MCP server with no code changes
npx @cxp-js/cli wrap --store memory --pq compliance -- your-mcp-server --flag
python -m cxp_gate.cli wrap --store memory --pq compliance -- your-mcp-server --flag
The wrapper signs outbound JSON-RPC tools/call frames in
params._meta.cxp_mandate and passes lifecycle frames through untouched.
--pq classical fails closed; use compliance ( hybrid-ecdsa-p256-mldsa65 ) or
cnsa20 . Python also ships CrewAI global before_tool_call /
after_tool_call hooks via protect_crewai_agent .
node examples/quickstart-ts/main.ts
python examples/quickstart-py/main.py
There are no accounts, no signup, no pricing, and no service to stand up. The
full copy-paste quickstart — Node and Python — is at https://cxp.dev/docs .
Docs and quickstart : https://cxp.dev/docs
Watch a hijacked agent get stopped : https://cxp.dev
npm packages (canonical install) : @cxp-js/* 0.3.0
Specification : CXP-001 (execution mandates,
argument constraints, algorithm matrix, principal discovery, circuit breakers,
receipts, and the reason registry)
Source repository : github.com/cxp-oss/cxp
GitHub Packages mirrors (optional) : @cxp-oss/* 0.3.0 (same code, republished to GitHub Packages; requires auth)
Linked artifacts : cxp-oss/artifacts (organization-wide provenance and storage records)
The @cxp-js/* packages declare no third-party runtime dependencies (only
same-version @cxp-js/* siblings). The Python package declares
cryptography>=51.0.1 only, for its native primitives. Everything else builds
on node:crypto , the Web Crypto API, and native ESM.
Canonical install: use @cxp-js/*
from npm. GitHub Packages does not allow an npm scope that differs from the
organization owner, so optional mirrors of the eight npm packages are also
published there under
@cxp-oss/*
( @cxp-oss/canonicalize , @cxp-oss/sign , @cxp-oss/merkle , @cxp-oss/gate ,
@cxp-oss/gate-store , @cxp-oss/verify , @cxp-oss/adapters , @cxp-oss/cli ). They are self-contained mirrors of the @cxp-js/* packages:
internal imports and sibling dependencies point at @cxp-oss/* . GitHub Packages
requires authentication even for public packages; configure npm with a GitHub
token scoped to read:packages and @cxp-oss:registry=https://npm.pkg.github.com
before installing them. The mirrors are not the recommended install path; the
canonical packages remain @cxp-js/*
on npm.
Each package has its own README with a worked example. Release v0.3.0 is
published to npm ( @cxp-js/* 0.3.0) with Sigstore provenance, mirrored to GitHub
Packages ( @cxp-oss/* 0.3.0), and published to PyPI ( cxp-py 0.3.0) via trusted
publishing with PEP 740 attestations. All eight npm packages and cxp-py are
linked in the
organization's linked artifacts .
./scripts/pack.sh builds the identical artifacts locally into dist/npm/
and dist/pypi/ .
Framework and agent integrations
@cxp-js/adapters wraps the shapes MCP servers, Claude, LangGraph, and
multi-agent systems already use, with no SDK imports and matching Python
wrappers in cxp_gate . Python also ships CrewAI global before_tool_call /
after_tool_call hooks via protect_crewai_agent .
Each example directory includes a minimal runnable main.ts , an adversarial
security/attack.ts covering scope escalation, replay, rapid-fire spend, and
tampered receipts, and a production deploy/ Compose/Caddy stack. Run any
example from the repository root with Node 22:
node examples/mcp/main.ts
node examples/mcp/security/attack.ts
Integration tests live in packages/adapters/test/adapters.test.ts and
packages/python/tests/test_adapters.py ; they cover every adapter surface,
including fail-closed denial before the underlying handler executes.
Security model in one paragraph
Every hash and signature covers RFC 8785 canonical bytes. Algorithms are keyed on
the principal class rather than globally: machine principals ( ai-agent ,
ci-runner , external-saas ) and witnesses require hybrid ECDSA P-256
and ML-DSA-65 with both verifying (strict AND); a human approver uses
hardware-bound ecdsa-p256 only, because no WebAuthn authenticator or PIV token
can produce ML-DSA. Any chain containing a hybrid hop must be hybrid at every
hop — downgrade is forbidden. Delegation is strictly monotonic: a child scope must
satisfy child_scope ⊆ parent_scope at every hop. Mandates are single-use,
TTL-bounded, and bound to one payload hash, with cumulative spend and call-velocity
checks across a rolling window. Receipts are self-contained and verifiable
offline, and can be sealed into a Merkle log for tamper evidence.
Node.js 22 or newer ( node --version ). The packages are TypeScript sources run
directly by Node's type stripping; there is no compile step for development.
# Zero third-party runtime deps (only same-version @cxp-js/*; cryptography only in Python)
./scripts/check-zero-deps.sh
# Test suite (Node.js 22+)
node --test packages/ * /test/ * .test.ts packages/ * /src/ * .test.ts
# Python: ML-DSA requires cryptography >= 51 (declared: >=51.0.1)
python3 -m venv .venv
.venv/bin/pip install ' cryptography>=51.0.1 '
.venv/bin/python -m unittest discover -s packages/python/tests -v
Packaging and releases
./scripts/pack.sh # compile + pack into dist/ (never contacts a registry)
./scripts/publish-check.sh # install the artifacts into a clean consumer and verify them
scripts/publish-check.sh is the release gate: it installs every tarball and the
wheel into a throwaway project, asserts no third-party runtime dependency is
present, and exercises canonicalization, hybrid signing, a gate allow/deny pair,
receipt verification, replay rejection and both CLIs.
Publishing runs from .github/workflows/publish.yml when a new v* tag is
pushed, with npm provenance, PyPI trusted publishing with PEP 740 attestations,
and @cxp-oss/* mirrors published to GitHub Packages with GITHUB_TOKEN .
It never publishes from a workstation, and the workflow refuses a tag whose
version does not match all eight package.json files, their @cxp-js/*
dependency pins, and pyproject.toml . The workflow can also be dispatched
manually to backfill linked-artifact metadata or GitHub Packages mirrors for an
already-published version. Never move or force-push a published tag;
supersede a release with a new version and

[truncated]
