---
source: "https://grupavii.eu/blog/lost-in-ghost-trails-seasonal-architecture/"
hn_url: "https://news.ycombinator.com/item?id=50976706"
title: "Lost in Ghost Trails: Seasonal Architecture After AI Software Factories"
article_title: "Seasonal Architecture: Beyond AI Software Factories | Grupa VII"
image: "https://grupavii.eu/assets/blog/lost-in-ghost-trails-seasonal-architecture-og.png"
author: "szymonkaczorows"
captured_at: "2026-12-20T14:06:46Z"
capture_tool: "hn-digest"
hn_id: 50976706
score: 1
comments: 0
posted_at: "2026-12-20T13:28:54Z"
tags:
  - hacker-news
---

# Lost in Ghost Trails: Seasonal Architecture After AI Software Factories

- HN: [50976706](https://news.ycombinator.com/item?id=50976706)
- Source: [grupavii.eu](https://grupavii.eu/blog/lost-in-ghost-trails-seasonal-architecture/)
- Score: 1
- Comments: 0
- Posted: 2026-12-20T13:28:54Z

## Translation

Title: Lost in Ghost Trails: Seasonal Architecture After AI Software Factories
Article title: Seasonal Architecture: Beyond AI Software Factories | Grupa VII
Description: Why AI software factories leave abandoned code behind, and a 4-state lifecycle model (Trails, Outposts, Bases, Seed Packs) matching rigor to maturity.

Article text:
Seasonal Architecture: Beyond AI Software Factories | Grupa VII
GRUPA VII
Work
Back to the Trail
December 17, 2026 11 min read Beyond AI Software Factories · Part 2 of 2 Lost in Ghost Trails: Seasonal Architecture After AI Software Factories
When code generation gets cheap, flat AI software factories produce code faster than teams can verify, own, or retire it. Here is a four-state lifecycle model (Trails, Outposts, Bases, and Seed Packs) matching governance rigor, data isolation, and retirement to maturity.
(Note: this is an architectural working note rather than a finished playbook. I have been pressure-testing this model against mid-sized organizational constraints, roughly 50 business users and 30 engineers, and would welcome further counter-examples.)
Six months after turning on coding agents across an org, pull requests move faster than ever, internal scripts and vibe-coded mini-apps multiply across cloud accounts, and nobody can answer three simple questions: which of those tools are still used, who owns them, and what breaks if we delete them?
Most of the 2026 conversation around AI delivery treats software as manufactured goods coming off an assembly line: a Light Factory (human-in-the-loop inside golden paths, which I wrote about in Laying the Track Before the Factory ), a Dim Factory, or a Dark Factory (lights-out spec-to-production).
That assembly-line metaphor has a catch. Every generated module adds maintenance surface, security scope, and comprehension debt. Light factories run into verification fatigue as senior engineers turn into PR triage desks ( Teaching the Trail ). Dark factories run into specification and comprehension debt : tested code solving a slightly wrong problem at high speed until nobody understands it well enough to modify or remove it.
The Fixed-Cost Governance Trap
The usual reaction to agent sprawl is adding heavier verification in front of every change: formal specs, shadow replays, strict CI gates.
Policing everything uniformly costs too much. Put payment-core rigor in front of every internal experiment on day one and you kill exploration guarding software that will not last 90 days. Drop verification to move fast and unguarded prototypes leak straight into critical workflows.
None of the underlying physics here is new. Wardley Maps ( Pioneers, Settlers, Town Planners ), Gartner Pace Layering, and Kent Beck’s 3X ( Explore, Expand, Extract ) all make the same point: applying one uniform process across every maturity stage fails. Cheap AI code generation makes knowing when to promote, and when to delete, code urgent.
I originally started sketching this as a seasonal model (Spring, Summer, Autumn, Winter) because software needs a built-in dormancy phase rather than endless growth. Once I pressure-tested the state machine against real teams, the calendar metaphor broke down. Capabilities do not advance on a fixed schedule, and 80% of internal tools should stay small rather than marching toward the core.
What survived the stress test is a four-state operational lifecycle: Trails → Outposts → Bases → Retirement (Seed Packs) . One decoupling holds the whole thing together: lifecycle tier defines permanence, isolation, and governance rigor , while the execution engine (LLM skill, deterministic script, or stateless UI) follows the problem.
The Four-State Lifecycle Model (Trails, Outposts, Bases, Seed Packs)
The core bet is straightforward: scale permanence and governance cost with proven usage and blast radius, and treat retiring dead tools as a funded architectural state.
1. Trails: An Ephemeral Sandbox Without Spinning Up a Repo
Suppose finance wants a daily margin-anomaly check across regional pricing feeds, or operations wants an exception workbench to review invoice mismatches. Before creating a repository, private database, and CI pipeline for an unproven need, run it behind a thin internal gateway ( Perimeter ).
Running an LLM to compare two pricing tables makes no sense when 25 lines of sandboxed SQL do it cleanly. Meanwhile, an exception queue needs a table UI rather than a Slack command. In this model, a Trail can be an LLM skill , a sandboxed SQL/Python script , or a generated stateless UI shell . All three obey the same five Perimeter invariants:
Zero private state: reads only from 10–15 pre-exposed, masked read-only domain views. Free-text columns (tickets, emails, invoice notes) pass through an automated PII redactor before reaching any LLM or buffer.
Scoped identity intersection: runtime tokens carry caller_sso_permissions ∩ capability_min_scope instead of full SSO pass-through or god-mode service accounts. A buggy generated UI or script cannot move laterally to other internal capabilities.
Strict egress and resource limits: egress: deny on backend execution, strict CSP ( default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self' ) with local bundled assets and zero external CDNs on ephemeral UI, markdown sanitization blocking external image loads in drafts, and hard timeouts plus byte-scan quotas on scripts and SQL.
Read-only or draft-only by default: outputs a draft (report, ticket, invoice draft) requiring human confirmation or a deterministic gateway contract for any real write. Hard financial thresholds stay in deterministic gateway code, never inside prompts.
Two-sided clock plus SSO-bound ownership: a 30–45 day inactivity TTL expires unused Trails automatically, while an upper renewal cap (for example, 90 days or 500 runs) stops high-volume experiments from living in the sandbox forever. Binding owner_id to active IdP identity pings the domain lead if the creator leaves the company.
Default UX stays zero-UI wherever possible: a generic schema-to-form launcher, Slack/Teams buttons, or spreadsheet triggers returning a draft with Approve and Edit actions. Ephemeral UI shells are reserved for interactive workbenches that otherwise push staff straight into unmonitored vibe-coding tools.
Every invocation emits lightweight telemetry:
{
"capability_id" : "margin-anomaly-check" ,
"tier" : "trail" ,
"engine" : "llm_skill" ,
"team" : "finance" ,
"actor_hash" : "h_9f1c" ,
"duration_ms" : 9200 ,
"review_latency_ms" : 18400 ,
"cost_usd" : 0.18 ,
"outcome" : "accepted" ,
"input_shape_hash" : "a9f2c1" ,
"timestamp" : "2026-12-15T17:30:00Z"
}
Three design details carry most of the weight here:
Separate security audit from lifecycle analytics: raw actor_id stays strictly in the security/RBAC audit log. Lifecycle dashboards aggregate by team and unique actor count so telemetry never turns into individual HR surveillance.
Track convergence: input_shape_hash (normalized JSON field names and types, stripping free-text values) and outcome ( accepted | human_edited | failed ) show when request shape and output quality stabilize.
Detect rubber-stamping: review_latency_ms measures time from draft display to approval. For the first three weeks, finance reads every margin draft carefully. By month four, the trail has been right 97% of the time, and a tired analyst on Friday afternoon clicks Approve in 1.4 seconds without reading row twelve. If acceptance crosses 95% while median review latency drops below 3–5 seconds, human-in-the-loop has collapsed into automation bias. That is an alarm to graduate the workflow to an Outpost, not a reason to leave an unverified LLM running in the sandbox.
2. Outposts: Crystallize Proven Workflows Into Owned Small Cells
Promotion from Trail to Outpost works best as user pull rather than top-down mandate. Trails are intentionally slow (5–15 seconds for LLM calls), draft-only, and bill token spend to the owning domain. Outposts deliver ~100 ms latency, automated or batch writes, and predictable cost, with time and budget savings staying in that domain.
You graduate a Trail once telemetry shows stable convergence, rubber-stamping appears, or high-stakes determinism requires hard guarantees. Depending on the task, crystallization takes one of two paths behind the exact same capability_id :
Deterministic code cell: pull 20–50 redacted or synthetic (input -> accepted output) pairs from a short-lived VPC buffer (for example, 14-day retention, restricted to the same access scope to prevent privilege bleed) as contract tests. Replace the Trail workflow with small deterministic code mounted under the same gateway interface. Finance clicks the exact same button and gets a 100 ms response with zero hallucination.
Eval-gated LLM cell: for irreducibly semantic work (messy PDF extraction, unstructured complaint triage), keep the LLM behind a strict I/O schema, pinned model snapshot, automated regression evals harvested from the Trail buffer, fallback rules, and cost caps. If an ephemeral UI graduates alongside it, review or rebuild that frontend on the standard internal toolkit rather than carrying unreviewed generated React into production.
Two operational rules keep Outposts removable later:
Stateless-first, with explicit read contracts when state is needed: most internal Outposts should read from existing marts and write back to existing systems of record (ERP, CRM, Jira). When an Outpost does need local state, enforce database schema isolation ( Lost in a Forest You Built ) so BI tools and sibling services cannot SELECT from outpost_<id>_internal . Any analytics consumption goes through an explicit, versioned Published Read Contract ( pub_<id>_v1 view or event) with registered consumers. BI keeps normal SQL joins while downstream fan-in stays visible.
Design for deletion at birth: provision every Outpost from one isolated infrastructure template (dedicated schema, IAM role, runtime unit), cap support at best-effort during business hours, and require an explicit cadence declaration ( daily | weekly | monthly | quarterly | annual ) with no default value.
3. Bases: Pay for Heavy Rigor Only on Blast Radius
Typically only 10–20% of capabilities warrant full enterprise rigor: hardened CI/CD, load tests, formal security audits, strict contract versioning, and off-hours on-call ownership.
Volume alone is the wrong promotion trigger. A tag-suggestion tool running 50,000 times a month can stay an Outpost if a three-hour outage hurts nobody; a payroll or DORA regulatory reporting flow running 12 times a year belongs in Bases. Qualify an Outpost for Base status strictly on blast radius :
Direct financial, customer-facing, or regulatory impact.
Structural fan-in (for example, three or more downstream services or executive pub_* contracts depend on it).
Hard SLA or off-hours RTO beyond an Outpost’s business-hours boundary.
Two guardrails keep Bases healthy as an organization scales:
An explicit Entry Toll against Base Bloat: once domain Slot Budgets exist for Outposts, department leads have a strong political incentive to lobby for promoting Outposts into Bases just to free a slot and shift maintenance onto Core engineering. Prevent that by deciding Base promotions quarterly at leadership level with a visible Core roadmap trade-off ( “hardening Outpost X takes five Core weeks and displaces Y” ). Make clear that Bases trade two-day Outpost iteration speed for formal change controls.
A joint 2–4 week Hardening Sprint instead of throwing code over the wall: pair one Core engineer with one Outpost author to clear a focused Production Readiness Review (idempotency, load tests, runbooks, threat model, UI cleanup). Core takes on-call only once that checklist passes. Bases still have a physical cognitive-load ceiling: if three or four capabilities legitimately enter Bases every year, that is an honest signal to expand Core headcount or fund planned decommissioning of older Base systems.
4. Retirement and Seed Packs: Funded Deletion Without Burning Knowledge
When code is cheap to generate, retiring unused tools has to be mechanical for Trails and Outposts (retiring a Base remains a separately budgeted migration project, not a 30-day scream test):
capability_id : margin-anomaly-check
domain : finance
tier : outpost
engine : determi

[truncated]

## Original Extract

Why AI software factories leave abandoned code behind, and a 4-state lifecycle model (Trails, Outposts, Bases, Seed Packs) matching rigor to maturity.

Seasonal Architecture: Beyond AI Software Factories | Grupa VII
GRUPA VII
Work
Back to the Trail
December 17, 2026 11 min read Beyond AI Software Factories · Part 2 of 2 Lost in Ghost Trails: Seasonal Architecture After AI Software Factories
When code generation gets cheap, flat AI software factories produce code faster than teams can verify, own, or retire it. Here is a four-state lifecycle model (Trails, Outposts, Bases, and Seed Packs) matching governance rigor, data isolation, and retirement to maturity.
(Note: this is an architectural working note rather than a finished playbook. I have been pressure-testing this model against mid-sized organizational constraints, roughly 50 business users and 30 engineers, and would welcome further counter-examples.)
Six months after turning on coding agents across an org, pull requests move faster than ever, internal scripts and vibe-coded mini-apps multiply across cloud accounts, and nobody can answer three simple questions: which of those tools are still used, who owns them, and what breaks if we delete them?
Most of the 2026 conversation around AI delivery treats software as manufactured goods coming off an assembly line: a Light Factory (human-in-the-loop inside golden paths, which I wrote about in Laying the Track Before the Factory ), a Dim Factory, or a Dark Factory (lights-out spec-to-production).
That assembly-line metaphor has a catch. Every generated module adds maintenance surface, security scope, and comprehension debt. Light factories run into verification fatigue as senior engineers turn into PR triage desks ( Teaching the Trail ). Dark factories run into specification and comprehension debt : tested code solving a slightly wrong problem at high speed until nobody understands it well enough to modify or remove it.
The Fixed-Cost Governance Trap
The usual reaction to agent sprawl is adding heavier verification in front of every change: formal specs, shadow replays, strict CI gates.
Policing everything uniformly costs too much. Put payment-core rigor in front of every internal experiment on day one and you kill exploration guarding software that will not last 90 days. Drop verification to move fast and unguarded prototypes leak straight into critical workflows.
None of the underlying physics here is new. Wardley Maps ( Pioneers, Settlers, Town Planners ), Gartner Pace Layering, and Kent Beck’s 3X ( Explore, Expand, Extract ) all make the same point: applying one uniform process across every maturity stage fails. Cheap AI code generation makes knowing when to promote, and when to delete, code urgent.
I originally started sketching this as a seasonal model (Spring, Summer, Autumn, Winter) because software needs a built-in dormancy phase rather than endless growth. Once I pressure-tested the state machine against real teams, the calendar metaphor broke down. Capabilities do not advance on a fixed schedule, and 80% of internal tools should stay small rather than marching toward the core.
What survived the stress test is a four-state operational lifecycle: Trails → Outposts → Bases → Retirement (Seed Packs) . One decoupling holds the whole thing together: lifecycle tier defines permanence, isolation, and governance rigor , while the execution engine (LLM skill, deterministic script, or stateless UI) follows the problem.
The Four-State Lifecycle Model (Trails, Outposts, Bases, Seed Packs)
The core bet is straightforward: scale permanence and governance cost with proven usage and blast radius, and treat retiring dead tools as a funded architectural state.
1. Trails: An Ephemeral Sandbox Without Spinning Up a Repo
Suppose finance wants a daily margin-anomaly check across regional pricing feeds, or operations wants an exception workbench to review invoice mismatches. Before creating a repository, private database, and CI pipeline for an unproven need, run it behind a thin internal gateway ( Perimeter ).
Running an LLM to compare two pricing tables makes no sense when 25 lines of sandboxed SQL do it cleanly. Meanwhile, an exception queue needs a table UI rather than a Slack command. In this model, a Trail can be an LLM skill , a sandboxed SQL/Python script , or a generated stateless UI shell . All three obey the same five Perimeter invariants:
Zero private state: reads only from 10–15 pre-exposed, masked read-only domain views. Free-text columns (tickets, emails, invoice notes) pass through an automated PII redactor before reaching any LLM or buffer.
Scoped identity intersection: runtime tokens carry caller_sso_permissions ∩ capability_min_scope instead of full SSO pass-through or god-mode service accounts. A buggy generated UI or script cannot move laterally to other internal capabilities.
Strict egress and resource limits: egress: deny on backend execution, strict CSP ( default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self' ) with local bundled assets and zero external CDNs on ephemeral UI, markdown sanitization blocking external image loads in drafts, and hard timeouts plus byte-scan quotas on scripts and SQL.
Read-only or draft-only by default: outputs a draft (report, ticket, invoice draft) requiring human confirmation or a deterministic gateway contract for any real write. Hard financial thresholds stay in deterministic gateway code, never inside prompts.
Two-sided clock plus SSO-bound ownership: a 30–45 day inactivity TTL expires unused Trails automatically, while an upper renewal cap (for example, 90 days or 500 runs) stops high-volume experiments from living in the sandbox forever. Binding owner_id to active IdP identity pings the domain lead if the creator leaves the company.
Default UX stays zero-UI wherever possible: a generic schema-to-form launcher, Slack/Teams buttons, or spreadsheet triggers returning a draft with Approve and Edit actions. Ephemeral UI shells are reserved for interactive workbenches that otherwise push staff straight into unmonitored vibe-coding tools.
Every invocation emits lightweight telemetry:
{
"capability_id" : "margin-anomaly-check" ,
"tier" : "trail" ,
"engine" : "llm_skill" ,
"team" : "finance" ,
"actor_hash" : "h_9f1c" ,
"duration_ms" : 9200 ,
"review_latency_ms" : 18400 ,
"cost_usd" : 0.18 ,
"outcome" : "accepted" ,
"input_shape_hash" : "a9f2c1" ,
"timestamp" : "2026-12-15T17:30:00Z"
}
Three design details carry most of the weight here:
Separate security audit from lifecycle analytics: raw actor_id stays strictly in the security/RBAC audit log. Lifecycle dashboards aggregate by team and unique actor count so telemetry never turns into individual HR surveillance.
Track convergence: input_shape_hash (normalized JSON field names and types, stripping free-text values) and outcome ( accepted | human_edited | failed ) show when request shape and output quality stabilize.
Detect rubber-stamping: review_latency_ms measures time from draft display to approval. For the first three weeks, finance reads every margin draft carefully. By month four, the trail has been right 97% of the time, and a tired analyst on Friday afternoon clicks Approve in 1.4 seconds without reading row twelve. If acceptance crosses 95% while median review latency drops below 3–5 seconds, human-in-the-loop has collapsed into automation bias. That is an alarm to graduate the workflow to an Outpost, not a reason to leave an unverified LLM running in the sandbox.
2. Outposts: Crystallize Proven Workflows Into Owned Small Cells
Promotion from Trail to Outpost works best as user pull rather than top-down mandate. Trails are intentionally slow (5–15 seconds for LLM calls), draft-only, and bill token spend to the owning domain. Outposts deliver ~100 ms latency, automated or batch writes, and predictable cost, with time and budget savings staying in that domain.
You graduate a Trail once telemetry shows stable convergence, rubber-stamping appears, or high-stakes determinism requires hard guarantees. Depending on the task, crystallization takes one of two paths behind the exact same capability_id :
Deterministic code cell: pull 20–50 redacted or synthetic (input -> accepted output) pairs from a short-lived VPC buffer (for example, 14-day retention, restricted to the same access scope to prevent privilege bleed) as contract tests. Replace the Trail workflow with small deterministic code mounted under the same gateway interface. Finance clicks the exact same button and gets a 100 ms response with zero hallucination.
Eval-gated LLM cell: for irreducibly semantic work (messy PDF extraction, unstructured complaint triage), keep the LLM behind a strict I/O schema, pinned model snapshot, automated regression evals harvested from the Trail buffer, fallback rules, and cost caps. If an ephemeral UI graduates alongside it, review or rebuild that frontend on the standard internal toolkit rather than carrying unreviewed generated React into production.
Two operational rules keep Outposts removable later:
Stateless-first, with explicit read contracts when state is needed: most internal Outposts should read from existing marts and write back to existing systems of record (ERP, CRM, Jira). When an Outpost does need local state, enforce database schema isolation ( Lost in a Forest You Built ) so BI tools and sibling services cannot SELECT from outpost_<id>_internal . Any analytics consumption goes through an explicit, versioned Published Read Contract ( pub_<id>_v1 view or event) with registered consumers. BI keeps normal SQL joins while downstream fan-in stays visible.
Design for deletion at birth: provision every Outpost from one isolated infrastructure template (dedicated schema, IAM role, runtime unit), cap support at best-effort during business hours, and require an explicit cadence declaration ( daily | weekly | monthly | quarterly | annual ) with no default value.
3. Bases: Pay for Heavy Rigor Only on Blast Radius
Typically only 10–20% of capabilities warrant full enterprise rigor: hardened CI/CD, load tests, formal security audits, strict contract versioning, and off-hours on-call ownership.
Volume alone is the wrong promotion trigger. A tag-suggestion tool running 50,000 times a month can stay an Outpost if a three-hour outage hurts nobody; a payroll or DORA regulatory reporting flow running 12 times a year belongs in Bases. Qualify an Outpost for Base status strictly on blast radius :
Direct financial, customer-facing, or regulatory impact.
Structural fan-in (for example, three or more downstream services or executive pub_* contracts depend on it).
Hard SLA or off-hours RTO beyond an Outpost’s business-hours boundary.
Two guardrails keep Bases healthy as an organization scales:
An explicit Entry Toll against Base Bloat: once domain Slot Budgets exist for Outposts, department leads have a strong political incentive to lobby for promoting Outposts into Bases just to free a slot and shift maintenance onto Core engineering. Prevent that by deciding Base promotions quarterly at leadership level with a visible Core roadmap trade-off ( “hardening Outpost X takes five Core weeks and displaces Y” ). Make clear that Bases trade two-day Outpost iteration speed for formal change controls.
A joint 2–4 week Hardening Sprint instead of throwing code over the wall: pair one Core engineer with one Outpost author to clear a focused Production Readiness Review (idempotency, load tests, runbooks, threat model, UI cleanup). Core takes on-call only once that checklist passes. Bases still have a physical cognitive-load ceiling: if three or four capabilities legitimately enter Bases every year, that is an honest signal to expand Core headcount or fund planned decommissioning of older Base systems.
4. Retirement and Seed Packs: Funded Deletion Without Burning Knowledge
When code is cheap to generate, retiring unused tools has to be mechanical for Trails and Outposts (retiring a Base remains a separately budgeted migration project, not a 30-day scream test):
capability_id : margin-anomaly-check
domain : finance
tier : outpost
engine : determi

[truncated]
