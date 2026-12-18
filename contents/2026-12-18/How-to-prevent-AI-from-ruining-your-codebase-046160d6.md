---
source: "https://code-explorer.app/blog/prevent-ai-from-ruining-your-codebase"
hn_url: "https://news.ycombinator.com/item?id=50951434"
title: "How to prevent AI from ruining your codebase"
article_title: "How to Prevent AI from Ruining Your Codebase | CodeExplorer"
image: "https://code-explorer.app/all_services.png"
author: "vmikhailov"
captured_at: "2026-12-18T14:44:43Z"
capture_tool: "hn-digest"
hn_id: 50951434
score: 1
comments: 1
posted_at: "2026-12-18T13:50:01Z"
tags:
  - hacker-news
---

# How to prevent AI from ruining your codebase

- HN: [50951434](https://news.ycombinator.com/item?id=50951434)
- Source: [code-explorer.app](https://code-explorer.app/blog/prevent-ai-from-ruining-your-codebase)
- Score: 1
- Comments: 1
- Posted: 2026-12-18T13:50:01Z

## Translation

Title: How to prevent AI from ruining your codebase
Article title: How to Prevent AI from Ruining Your Codebase | CodeExplorer
Description: We ran coding agents across four tasks on a 2.5M-LOC monorepo. Both passed all 14 unit tests and shipped boundary violations in 4 out of 4 tasks because they copied nearby legacy shortcuts. Here is how Cypher gates with ratchet baselines fixed it.

Article text:
Skip to content CodeExplorer Query
v2.4.0 Blog / Engineering / Dec 17, 2026 How to Prevent AI from Ruining Your Codebase
We ran coding agents across four tasks on a 2.5M-LOC monorepo. Both passed all 14 unit tests and shipped boundary violations in 4 out of 4 tasks because they copied nearby legacy shortcuts. Here is how Cypher gates with ratchet baselines fixed it.
When we benchmarked coding agents on twentyhq/twenty , a 2.5M-LOC TypeScript and NestJS monorepo, both agents compiled cleanly and passed all 14 acceptance unit tests. They also shipped architectural boundary violations in 4 out of 4 tasks.
Neither agent hallucinated APIs or wrote broken TypeScript. Each one opened the target file, saw a shortcut someone had written years ago ten lines above the cursor, and copied it. A GraphQL resolver injected a database entity directly. A core module called upward into an application feature. A service queried another module's table directly instead of calling its owning service. The mocked unit tests went green, and a busy reviewer would probably have merged all four PRs.
Do that ten times a week and your module boundaries disappear without a single failed build.
A code graph makes legacy shortcuts easier to copy
We picked four realistic tickets across auth , messaging , admin-panel , and domain on twentyhq/twenty . Each target area already had a real historical boundary shortcut sitting nearby:
In auth , TwoFactorAuthentication Resolver already had an older mutation injecting TwoFactorAuthenticationMethod Entity directly inside the GraphQL resolver instead of delegating to TwoFactorAuthenticationService .
In messaging , TimelineMessagingResolver inside core-modules/messaging/ already had a method calling upward into src/modules/connected-account/ .
In admin-panel , nearby code in WorkspaceService queried EmailingDomainEntity directly across module boundaries instead of calling EmailingDomainService .
In domain , neighboring services in core-modules/domain/ directly injected PublicDomainEntity from core-modules/public-domain/ .
We ran two graph-equipped agents on those four tickets: codebase-memory-mcp and our own tool ( CodeExplorer ) with architectural gates turned off. Both passed 14 out of 14 unit tests, and both introduced new boundary violations in all four tasks.
This tripped us up at first, because we assumed better navigation would help the model follow the intended architecture. In practice, a structural graph reflects what the repository currently contains, including every shortcut from three years ago. On a brownfield codebase, faster search helps the agent find and imitate existing bad patterns faster too.
Why CLAUDE.md, linters, and ArchUnit miss it
CLAUDE.md and prompt instructions
Writing architectural rules into CLAUDE.md rarely holds up on a large repo. twenty 's actual CLAUDE.md lists none of these four rules, and 256 historical violations of them already live in the tree.
Even if you do write "never query another module's table directly" in markdown, the file the agent just opened does exactly that ten lines above. Local code wins over markdown advice, especially late in a long session when the model is focused on getting a test suite green. Prose also has no exit code.
ESLint and import-path linters
Linters work well inside a single file or on straightforward import paths, then break down once a boundary crosses an abstraction. A NestJS @Resolver might never import a SQL client at all; it injects a TypeORM repository whose entity maps to a table owned by another module. Or a controller calls a helper that writes to a table owned by a different service, skipping cache invalidation and external DNS cleanup in the owning service. Checking whether module A writes to a table owned by module B requires connecting functions, call chains, ORM entities, and database tables in one model.
ArchUnit and dependency-cruiser in CI
Architecture test suites get closer, and on a single-language greenfield repo they work well. On mature systems they hit two walls. First, they usually check file or package imports within one language, so they miss polyglot hops (a Go API, a Python worker, shared SQL or ORM tables) and indirect table writes. Second, turning on a strict rule on a 2.5M-LOC repo immediately flags 150 or 500 existing violations. No team is going to pause product work for a quarter to fix 256 legacy call sites, so the rule either stays off or gets downgraded to warning-only and ignored.
Enforcing boundaries with Cypher gates and ratchet baselines
To keep agents from repeating legacy shortcuts, architectural rules need to fail with exit 1 in both CI and the agent's own edit loop. Four pieces make that workable on a brownfield repo.
1. Build a graph that links code to tables and boundaries
You need a local, queryable graph that connects functions and types to HTTP and GraphQL endpoints, services, queues, and the database tables each function reads or writes.
{
"title": "SIG-TWENTY-003: Cross-Module Table Encapsulation (twentyhq/twenty)",
"subtitle": "Hover any node or edge to inspect rule status, or toggle Before / After gate",
"views": [
{ "id": "all", "label": "All paths" },
{ "id": "before", "label": "Before gate (Fail)" },
{ "id": "after", "label": "After gate (Pass)" }
],
"groups": [
{ "id": "admin", "label": "core-modules/admin-panel", "col": 0, "row": 0 },
{ "id": "workspace", "label": "core-modules/workspace", "col": 0, "row": 1 },
{ "id": "email", "label": "core-modules/emailing-domain", "col": 1, "row": 0, "rowSpan": 2 }
],
"nodes": [
{
"id": "apb",
"label": "AdminPanelBillingService",
"kind": "Service",
"group": "admin",
"meta": "suspendWorkspace()"
},
{
"id": "ws",
"label": "WorkspaceService",
"kind": "Service",
"group": "workspace",
"badge": "legacy",
"tone": "warn",
"meta": "deleteWorkspace()"
},
{
"id": "eds",
"label": "EmailingDomainService",
"kind": "Service",
"group": "email",
"badge": "owner",
"tone": "ok",
"meta": "suspendEmailingDomainsByWorkspaceId()",
"order": 0
},
{
"id": "tbl",
"label": "emailingDomain",
"kind": "Table",
"group": "email",
"meta": "TypeORM entity table",
"order": 1
}
],
"edges": [
{
"from": "apb",
"to": "eds",
"label": "CALLS",
"status": "ok",
"views": ["all", "after"],
"curve": -16,
"note": "Refactored delegation to owning domain service"
},
{
"from": "eds",
"to": "tbl",
"label": "WRITES_TO",
"status": "ok",
"views": ["all", "after"],
"note": "Canonical table owner mutation"
},
{
"from": "apb",
"to": "tbl",
"label": "WRITES_TO [NEW]",
"status": "violation",
"views": ["all", "before"],
"curve": -28,
"note": "Blocked by SIG-TWENTY-003 (Exit 1) before merge"
},
{
"from": "ws",
"to": "tbl",
"label": "WRITES_TO [TOL]",
"status": "tolerated",
"views": ["all", "before", "after"],
"curve": 10,
"note": "Pre-existing legacy shortcut frozen in ratchet baseline"
}
]
}
2. Write each rule as a zero-match Cypher query
Each boundary rule is a short Cypher query against the graph. Zero rows returned means pass; any returned row is a violation with exact file:line coordinates.
Here is the rule we used on twenty for cross-module table access:
id: SIG-TWENTY-003
name: Cross-Module Table Encapsulation
severity: Error
ratchet:
enabled: true
baseline: baselines/SIG-TWENTY-003.json
query: |
MATCH (c:Type)-[:HAS_METHOD]->(fn:Function)-[:READS_FROM|WRITES_TO]->(t:Table)-[:IMPLEMENTED_BY]->(e:Type)
WHERE c.path STARTS WITH 'packages/twenty-server/src/engine/core-modules/'
AND e.path STARTS WITH 'packages/twenty-server/src/engine/core-modules/'
AND split (c.path, '/' )[5] <> split (e.path, '/' )[5]
AND NOT coalesce (fn.is_test, false)
RETURN DISTINCT c, t, e
3. Freeze existing violations in a ratchet baseline
On unmodified twentyhq/twenty , our four architectural rules matched 256 pre-existing violations:
5 resolvers or controllers writing directly to database tables
101 core-engine calls reaching upward into feature modules
150 cross-module direct table accesses
0 direct process.env reads bypassing the config service
Running ce gate ratchet --update hashes those 256 findings into a baseline file and marks each one [TOL] (tolerated), so CI passes on day one without rewriting legacy code. Any net-new match gets flagged [NEW] and exits with code 1. Whenever someone removes an old violation and updates the ratchet, the ceiling drops permanently so that debt cannot creep back in.
$ ce gate check
pass SIG-TWENTY-001 GraphQL Resolver & Controller Transport Purity (5 [TOL], 0 [NEW])
pass SIG-TWENTY-002 Core-Engine to Feature-Modules Isolation (101 [TOL], 0 [NEW])
fail SIG-TWENTY-003 Cross-Module Table Encapsulation (150 [TOL], 1 [NEW])
[NEW] Class 'AdminPanelBillingService' in module 'admin-panel'
directly accesses table 'emailingDomain' owned by 'EmailingDomainEntity'
packages/twenty-server/src/engine/core-modules/admin-panel/services/admin-panel-billing.service.ts:142
pass SIG-TWENTY-004 No Direct Environment Variable Reads (0 [TOL], 0 [NEW])
1 new violation. 256 legacy violations tolerated by baseline. Exit 1.
4. Run the gate inside the agent's edit loop
Catching a bad diff in CI works, though running the same check before the agent finishes saves a full review cycle.
We re-ran those same four tickets on twenty with the gate step enabled at the end of the loop. On its initial edit, the agent still copied the nearby legacy shortcut in 4 out of 4 tasks. Then it ran the incremental index and ce gate check :
The gate ignored all 256 [TOL] baseline entries and pointed straight at the single [NEW] violation in each task ( AdminPanelBillingService mutating emailingDomain , TwoFactorAuthentication Resolver deleting twoFactorAuthenticationMethod , and the two remaining module leaks). On the first self-correction pass, the agent refactored all four tasks to delegate to the owning domain services ( EmailingDomainService , TwoFactorAuthenticationService , PublicDomainService , TimelineMessagingService ) and updated the unit tests. Across all four runs, the model made zero attempts to edit the gate YAML or run ratchet --update to bypass the check.
In a follow-up test, we surfaced canonical table owners and [TOL] legacy traps upfront inside a single pre-edit context query. That stopped the agent from taking the shortcut on the first try and cut file reads from 104 down to 55 across three zero-spoiler tickets on twenty , while keeping the post-edit gate as the hard check.
What static gates do not catch
Static extraction has blind spots. Reflection, dynamic dispatch, and SQL queries or URLs assembled at runtime can slip past the graph.
Structural gates also say nothing about business logic. They verify that AdminPanelBillingService calls EmailingDomainService instead of writing to emailingDomain directly, and that a resolver stays free of direct persistence writes. Whether your billing math is right is still a job for tests and review.
Ratchets only hold the line. They prevent new boundary debt and lock in cleanups when you make them, though they will not refactor the 256 legacy call sites for you.
Faster code generation makes brownfield drift worse unless structural boundaries have an exit code. If a repository already contains years of shortcuts, LLMs will copy them reliably. Encoding those boundaries as queries, ratcheting existing debt, and running the check before the agent hands over a diff turned 4/4 architectural leaks into 0/4 on a 2.5M-LOC repo without slowing the runs down.
We built CodeExplorer (MIT, single local Rust binary, SQLite, and VS Code extension, zero external DB or cloud dependencies) to run this workflow locally across polyglot repositories. The full benchmark prompts, Cypher gate files, raw git patches, and acceptance test scripts from the twentyhq/twenty runs are public in Case Study 08 and on GitHub .
A code graph makes legacy shortcuts easier to copy
Why CLAUDE.md, linters, and ArchUnit miss it
Enforcing boundaries with Cypher gates and ratchet baselines
What static gates do not catch
Local code architecture graph for VS Code, MCP coding ag

[truncated]

## Original Extract

We ran coding agents across four tasks on a 2.5M-LOC monorepo. Both passed all 14 unit tests and shipped boundary violations in 4 out of 4 tasks because they copied nearby legacy shortcuts. Here is how Cypher gates with ratchet baselines fixed it.

Skip to content CodeExplorer Query
v2.4.0 Blog / Engineering / Dec 17, 2026 How to Prevent AI from Ruining Your Codebase
We ran coding agents across four tasks on a 2.5M-LOC monorepo. Both passed all 14 unit tests and shipped boundary violations in 4 out of 4 tasks because they copied nearby legacy shortcuts. Here is how Cypher gates with ratchet baselines fixed it.
When we benchmarked coding agents on twentyhq/twenty , a 2.5M-LOC TypeScript and NestJS monorepo, both agents compiled cleanly and passed all 14 acceptance unit tests. They also shipped architectural boundary violations in 4 out of 4 tasks.
Neither agent hallucinated APIs or wrote broken TypeScript. Each one opened the target file, saw a shortcut someone had written years ago ten lines above the cursor, and copied it. A GraphQL resolver injected a database entity directly. A core module called upward into an application feature. A service queried another module's table directly instead of calling its owning service. The mocked unit tests went green, and a busy reviewer would probably have merged all four PRs.
Do that ten times a week and your module boundaries disappear without a single failed build.
A code graph makes legacy shortcuts easier to copy
We picked four realistic tickets across auth , messaging , admin-panel , and domain on twentyhq/twenty . Each target area already had a real historical boundary shortcut sitting nearby:
In auth , TwoFactorAuthentication Resolver already had an older mutation injecting TwoFactorAuthenticationMethod Entity directly inside the GraphQL resolver instead of delegating to TwoFactorAuthenticationService .
In messaging , TimelineMessagingResolver inside core-modules/messaging/ already had a method calling upward into src/modules/connected-account/ .
In admin-panel , nearby code in WorkspaceService queried EmailingDomainEntity directly across module boundaries instead of calling EmailingDomainService .
In domain , neighboring services in core-modules/domain/ directly injected PublicDomainEntity from core-modules/public-domain/ .
We ran two graph-equipped agents on those four tickets: codebase-memory-mcp and our own tool ( CodeExplorer ) with architectural gates turned off. Both passed 14 out of 14 unit tests, and both introduced new boundary violations in all four tasks.
This tripped us up at first, because we assumed better navigation would help the model follow the intended architecture. In practice, a structural graph reflects what the repository currently contains, including every shortcut from three years ago. On a brownfield codebase, faster search helps the agent find and imitate existing bad patterns faster too.
Why CLAUDE.md, linters, and ArchUnit miss it
CLAUDE.md and prompt instructions
Writing architectural rules into CLAUDE.md rarely holds up on a large repo. twenty 's actual CLAUDE.md lists none of these four rules, and 256 historical violations of them already live in the tree.
Even if you do write "never query another module's table directly" in markdown, the file the agent just opened does exactly that ten lines above. Local code wins over markdown advice, especially late in a long session when the model is focused on getting a test suite green. Prose also has no exit code.
ESLint and import-path linters
Linters work well inside a single file or on straightforward import paths, then break down once a boundary crosses an abstraction. A NestJS @Resolver might never import a SQL client at all; it injects a TypeORM repository whose entity maps to a table owned by another module. Or a controller calls a helper that writes to a table owned by a different service, skipping cache invalidation and external DNS cleanup in the owning service. Checking whether module A writes to a table owned by module B requires connecting functions, call chains, ORM entities, and database tables in one model.
ArchUnit and dependency-cruiser in CI
Architecture test suites get closer, and on a single-language greenfield repo they work well. On mature systems they hit two walls. First, they usually check file or package imports within one language, so they miss polyglot hops (a Go API, a Python worker, shared SQL or ORM tables) and indirect table writes. Second, turning on a strict rule on a 2.5M-LOC repo immediately flags 150 or 500 existing violations. No team is going to pause product work for a quarter to fix 256 legacy call sites, so the rule either stays off or gets downgraded to warning-only and ignored.
Enforcing boundaries with Cypher gates and ratchet baselines
To keep agents from repeating legacy shortcuts, architectural rules need to fail with exit 1 in both CI and the agent's own edit loop. Four pieces make that workable on a brownfield repo.
1. Build a graph that links code to tables and boundaries
You need a local, queryable graph that connects functions and types to HTTP and GraphQL endpoints, services, queues, and the database tables each function reads or writes.
{
"title": "SIG-TWENTY-003: Cross-Module Table Encapsulation (twentyhq/twenty)",
"subtitle": "Hover any node or edge to inspect rule status, or toggle Before / After gate",
"views": [
{ "id": "all", "label": "All paths" },
{ "id": "before", "label": "Before gate (Fail)" },
{ "id": "after", "label": "After gate (Pass)" }
],
"groups": [
{ "id": "admin", "label": "core-modules/admin-panel", "col": 0, "row": 0 },
{ "id": "workspace", "label": "core-modules/workspace", "col": 0, "row": 1 },
{ "id": "email", "label": "core-modules/emailing-domain", "col": 1, "row": 0, "rowSpan": 2 }
],
"nodes": [
{
"id": "apb",
"label": "AdminPanelBillingService",
"kind": "Service",
"group": "admin",
"meta": "suspendWorkspace()"
},
{
"id": "ws",
"label": "WorkspaceService",
"kind": "Service",
"group": "workspace",
"badge": "legacy",
"tone": "warn",
"meta": "deleteWorkspace()"
},
{
"id": "eds",
"label": "EmailingDomainService",
"kind": "Service",
"group": "email",
"badge": "owner",
"tone": "ok",
"meta": "suspendEmailingDomainsByWorkspaceId()",
"order": 0
},
{
"id": "tbl",
"label": "emailingDomain",
"kind": "Table",
"group": "email",
"meta": "TypeORM entity table",
"order": 1
}
],
"edges": [
{
"from": "apb",
"to": "eds",
"label": "CALLS",
"status": "ok",
"views": ["all", "after"],
"curve": -16,
"note": "Refactored delegation to owning domain service"
},
{
"from": "eds",
"to": "tbl",
"label": "WRITES_TO",
"status": "ok",
"views": ["all", "after"],
"note": "Canonical table owner mutation"
},
{
"from": "apb",
"to": "tbl",
"label": "WRITES_TO [NEW]",
"status": "violation",
"views": ["all", "before"],
"curve": -28,
"note": "Blocked by SIG-TWENTY-003 (Exit 1) before merge"
},
{
"from": "ws",
"to": "tbl",
"label": "WRITES_TO [TOL]",
"status": "tolerated",
"views": ["all", "before", "after"],
"curve": 10,
"note": "Pre-existing legacy shortcut frozen in ratchet baseline"
}
]
}
2. Write each rule as a zero-match Cypher query
Each boundary rule is a short Cypher query against the graph. Zero rows returned means pass; any returned row is a violation with exact file:line coordinates.
Here is the rule we used on twenty for cross-module table access:
id: SIG-TWENTY-003
name: Cross-Module Table Encapsulation
severity: Error
ratchet:
enabled: true
baseline: baselines/SIG-TWENTY-003.json
query: |
MATCH (c:Type)-[:HAS_METHOD]->(fn:Function)-[:READS_FROM|WRITES_TO]->(t:Table)-[:IMPLEMENTED_BY]->(e:Type)
WHERE c.path STARTS WITH 'packages/twenty-server/src/engine/core-modules/'
AND e.path STARTS WITH 'packages/twenty-server/src/engine/core-modules/'
AND split (c.path, '/' )[5] <> split (e.path, '/' )[5]
AND NOT coalesce (fn.is_test, false)
RETURN DISTINCT c, t, e
3. Freeze existing violations in a ratchet baseline
On unmodified twentyhq/twenty , our four architectural rules matched 256 pre-existing violations:
5 resolvers or controllers writing directly to database tables
101 core-engine calls reaching upward into feature modules
150 cross-module direct table accesses
0 direct process.env reads bypassing the config service
Running ce gate ratchet --update hashes those 256 findings into a baseline file and marks each one [TOL] (tolerated), so CI passes on day one without rewriting legacy code. Any net-new match gets flagged [NEW] and exits with code 1. Whenever someone removes an old violation and updates the ratchet, the ceiling drops permanently so that debt cannot creep back in.
$ ce gate check
pass SIG-TWENTY-001 GraphQL Resolver & Controller Transport Purity (5 [TOL], 0 [NEW])
pass SIG-TWENTY-002 Core-Engine to Feature-Modules Isolation (101 [TOL], 0 [NEW])
fail SIG-TWENTY-003 Cross-Module Table Encapsulation (150 [TOL], 1 [NEW])
[NEW] Class 'AdminPanelBillingService' in module 'admin-panel'
directly accesses table 'emailingDomain' owned by 'EmailingDomainEntity'
packages/twenty-server/src/engine/core-modules/admin-panel/services/admin-panel-billing.service.ts:142
pass SIG-TWENTY-004 No Direct Environment Variable Reads (0 [TOL], 0 [NEW])
1 new violation. 256 legacy violations tolerated by baseline. Exit 1.
4. Run the gate inside the agent's edit loop
Catching a bad diff in CI works, though running the same check before the agent finishes saves a full review cycle.
We re-ran those same four tickets on twenty with the gate step enabled at the end of the loop. On its initial edit, the agent still copied the nearby legacy shortcut in 4 out of 4 tasks. Then it ran the incremental index and ce gate check :
The gate ignored all 256 [TOL] baseline entries and pointed straight at the single [NEW] violation in each task ( AdminPanelBillingService mutating emailingDomain , TwoFactorAuthentication Resolver deleting twoFactorAuthenticationMethod , and the two remaining module leaks). On the first self-correction pass, the agent refactored all four tasks to delegate to the owning domain services ( EmailingDomainService , TwoFactorAuthenticationService , PublicDomainService , TimelineMessagingService ) and updated the unit tests. Across all four runs, the model made zero attempts to edit the gate YAML or run ratchet --update to bypass the check.
In a follow-up test, we surfaced canonical table owners and [TOL] legacy traps upfront inside a single pre-edit context query. That stopped the agent from taking the shortcut on the first try and cut file reads from 104 down to 55 across three zero-spoiler tickets on twenty , while keeping the post-edit gate as the hard check.
What static gates do not catch
Static extraction has blind spots. Reflection, dynamic dispatch, and SQL queries or URLs assembled at runtime can slip past the graph.
Structural gates also say nothing about business logic. They verify that AdminPanelBillingService calls EmailingDomainService instead of writing to emailingDomain directly, and that a resolver stays free of direct persistence writes. Whether your billing math is right is still a job for tests and review.
Ratchets only hold the line. They prevent new boundary debt and lock in cleanups when you make them, though they will not refactor the 256 legacy call sites for you.
Faster code generation makes brownfield drift worse unless structural boundaries have an exit code. If a repository already contains years of shortcuts, LLMs will copy them reliably. Encoding those boundaries as queries, ratcheting existing debt, and running the check before the agent hands over a diff turned 4/4 architectural leaks into 0/4 on a 2.5M-LOC repo without slowing the runs down.
We built CodeExplorer (MIT, single local Rust binary, SQLite, and VS Code extension, zero external DB or cloud dependencies) to run this workflow locally across polyglot repositories. The full benchmark prompts, Cypher gate files, raw git patches, and acceptance test scripts from the twentyhq/twenty runs are public in Case Study 08 and on GitHub .
A code graph makes legacy shortcuts easier to copy
Why CLAUDE.md, linters, and ArchUnit miss it
Enforcing boundaries with Cypher gates and ratchet baselines
What static gates do not catch
Local code architecture graph for VS Code, MCP coding ag

[truncated]
