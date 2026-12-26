---
source: "https://kosinatti.com/blog/ending-the-two-database-tax/"
hn_url: "https://news.ycombinator.com/item?id=51059870"
title: "NaatiDB – Forking Postgres 18 for fast analytics and AI queries in one database"
article_title: "Ending the Two-Database Tax: Columnar Analytics Inside a PostgreSQL 18.7 Kernel — NaatiDB"
image: ""
author: "naatiproxy"
captured_at: "2026-12-26T11:28:33Z"
capture_tool: "hn-digest"
hn_id: 51059870
score: 1
comments: 0
posted_at: "2026-12-26T11:19:18Z"
tags:
  - hacker-news
---

# NaatiDB – Forking Postgres 18 for fast analytics and AI queries in one database

- HN: [51059870](https://news.ycombinator.com/item?id=51059870)
- Source: [kosinatti.com](https://kosinatti.com/blog/ending-the-two-database-tax/)
- Score: 1
- Comments: 0
- Posted: 2026-12-26T11:19:18Z

## Translation

Title: NaatiDB – Forking Postgres 18 for fast analytics and AI queries in one database
Article title: Ending the Two-Database Tax: Columnar Analytics Inside a PostgreSQL 18.7 Kernel — NaatiDB
Description: How we built native sorted columnar storage and vectorized execution directly inside a PostgreSQL 18.7 kernel — finishing 43 ClickBench 100M-row queries in 5.43s on 8 vCPU / 16 GiB while keeping 1.34 ms B-tree point lookups and zero OLTP slowdown.

Article text:
NaatiDB
Home
Benchmarks
Verification
Docs
Light / Dark
Join Waitlist
Engineering Note · 2 min read
Ending the Two-Database Tax: Columnar Analytics Inside a PostgreSQL 18.7 Kernel
At five million rows, PostgreSQL handles almost everything in one database. Cross a hundred million rows on an events, ledger, or telemetry table, and a single dashboard query starts taking forty seconds, evicting hot indexes from memory, and stalling live writes.
For fifteen years, the standard fix has been to split your stack: keep operational state in Postgres, stand up ClickHouse or Snowflake beside it, maintain a replication pipeline, and pay two cloud bills. Databricks and Snowflake recently spent over $1B combined acquiring Neon, Mooncake, and Crunchy Data around that two-engine split.
We built NaatiDB ( kosinatti.com — now open in Private Beta ) because two engines shouldn't be necessary.
Instead of emulating the Postgres wire protocol in a separate C++/Rust rewrite (which breaks C extensions like pgvector , triggers, Row-Level Security, and pg_dump ) or bolting an external engine onto upstream's row-at-a-time executor, we forked PostgreSQL 18.7 to add native sorted columnar storage ( USING naati ) and vectorized execution directly inside the kernel:
CREATE TABLE events (
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
tenant_id TEXT NOT NULL,
payload JSONB NOT NULL
) USING naati WITH (sorted_by = 'created_at');
\copy events FROM 'events.parquet' WITH (FORMAT parquet)
Mutable app tables stay on standard USING heap . Large analytical tables opt into USING naati in the same catalog, query planner, and ACID transaction — joining live rows against 100M+ events with zero ETL.
Key Results on 100M Rows & Continuous Verification
#1 pound-for-pound on ClickBench: An 8-vCPU / 16 GiB node finishes all 43 unmodified Postgres queries in 5.43s (every query under 1s) — 6.7× faster than 16 GiB ClickHouse Cloud and nearly 4× faster than pg_duckdb on 192 bare-metal cores.
Still a transactional table, zero OLTP slowdown: That same 100M-row table serves 1.34 ms B-tree primary-key lookups and full ACID mutations, while bypassing shared_buffers so concurrent analytical bursts cause 0% drop in live pgbench throughput.
8.2×–36× smaller & safe for AI agents: Shrinks 99 GiB of heap data to 12 GiB , and runs unindexed 100M-row LIKE queries in ~200 ms inside row-level-secured, rollback-safe transactions.
6 / 6 public verification tracks passing: Tested continuously via open-source pg-engine-verify across Jepsen/Elle ( 4,465 transactions under live HA failover, 0 anomalies), Hermitage ( 24/24 ), Java SQLancer + SQLsmith + SQLLogicTest ( 5,487 checks, 0 bugs), CMU BenchBase (3h TPC-C) & HammerDB harness support, a 1.07M-op endurance soak ( 0 errors), and exact naati == heap parity across TPC-H , TPC-DS , IMDB JOB , and ClickBench .
Small, write-heavy row tables and pgvector HNSW indexes stay on heap ; USING naati handles the 10M–1B+ row tables they join against.
Full benchmark tables & ClickBench PR #4372: kosinatti.com/benchmarks · PR #4372
Live 6/6 verification hub & open-source harness: malotho.github.io/naatidb/ · github.com/malotho/pg-engine-verify
Architecture docs & design-partner waitlist: kosinatti.com/docs/ · kosinatti.com

## Original Extract

How we built native sorted columnar storage and vectorized execution directly inside a PostgreSQL 18.7 kernel — finishing 43 ClickBench 100M-row queries in 5.43s on 8 vCPU / 16 GiB while keeping 1.34 ms B-tree point lookups and zero OLTP slowdown.

NaatiDB
Home
Benchmarks
Verification
Docs
Light / Dark
Join Waitlist
Engineering Note · 2 min read
Ending the Two-Database Tax: Columnar Analytics Inside a PostgreSQL 18.7 Kernel
At five million rows, PostgreSQL handles almost everything in one database. Cross a hundred million rows on an events, ledger, or telemetry table, and a single dashboard query starts taking forty seconds, evicting hot indexes from memory, and stalling live writes.
For fifteen years, the standard fix has been to split your stack: keep operational state in Postgres, stand up ClickHouse or Snowflake beside it, maintain a replication pipeline, and pay two cloud bills. Databricks and Snowflake recently spent over $1B combined acquiring Neon, Mooncake, and Crunchy Data around that two-engine split.
We built NaatiDB ( kosinatti.com — now open in Private Beta ) because two engines shouldn't be necessary.
Instead of emulating the Postgres wire protocol in a separate C++/Rust rewrite (which breaks C extensions like pgvector , triggers, Row-Level Security, and pg_dump ) or bolting an external engine onto upstream's row-at-a-time executor, we forked PostgreSQL 18.7 to add native sorted columnar storage ( USING naati ) and vectorized execution directly inside the kernel:
CREATE TABLE events (
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
tenant_id TEXT NOT NULL,
payload JSONB NOT NULL
) USING naati WITH (sorted_by = 'created_at');
\copy events FROM 'events.parquet' WITH (FORMAT parquet)
Mutable app tables stay on standard USING heap . Large analytical tables opt into USING naati in the same catalog, query planner, and ACID transaction — joining live rows against 100M+ events with zero ETL.
Key Results on 100M Rows & Continuous Verification
#1 pound-for-pound on ClickBench: An 8-vCPU / 16 GiB node finishes all 43 unmodified Postgres queries in 5.43s (every query under 1s) — 6.7× faster than 16 GiB ClickHouse Cloud and nearly 4× faster than pg_duckdb on 192 bare-metal cores.
Still a transactional table, zero OLTP slowdown: That same 100M-row table serves 1.34 ms B-tree primary-key lookups and full ACID mutations, while bypassing shared_buffers so concurrent analytical bursts cause 0% drop in live pgbench throughput.
8.2×–36× smaller & safe for AI agents: Shrinks 99 GiB of heap data to 12 GiB , and runs unindexed 100M-row LIKE queries in ~200 ms inside row-level-secured, rollback-safe transactions.
6 / 6 public verification tracks passing: Tested continuously via open-source pg-engine-verify across Jepsen/Elle ( 4,465 transactions under live HA failover, 0 anomalies), Hermitage ( 24/24 ), Java SQLancer + SQLsmith + SQLLogicTest ( 5,487 checks, 0 bugs), CMU BenchBase (3h TPC-C) & HammerDB harness support, a 1.07M-op endurance soak ( 0 errors), and exact naati == heap parity across TPC-H , TPC-DS , IMDB JOB , and ClickBench .
Small, write-heavy row tables and pgvector HNSW indexes stay on heap ; USING naati handles the 10M–1B+ row tables they join against.
Full benchmark tables & ClickBench PR #4372: kosinatti.com/benchmarks · PR #4372
Live 6/6 verification hub & open-source harness: malotho.github.io/naatidb/ · github.com/malotho/pg-engine-verify
Architecture docs & design-partner waitlist: kosinatti.com/docs/ · kosinatti.com
