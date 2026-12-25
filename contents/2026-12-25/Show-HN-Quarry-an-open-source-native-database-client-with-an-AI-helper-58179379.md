---
source: "https://github.com/Dipendra-creator/quarry"
hn_url: "https://news.ycombinator.com/item?id=51046113"
title: "Show HN: Quarry – an open-source native database client with an AI helper"
article_title: "GitHub - Dipendra-creator/quarry: Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools. · GitHub"
image: "https://opengraph.githubassets.com/6770a56cb8fe7bd9601d3ce2a515676a2d33c367c97ababd0c5a377da79925ed/Dipendra-creator/quarry"
author: "dipendra18"
captured_at: "2026-12-25T04:59:55Z"
capture_tool: "hn-digest"
hn_id: 51046113
score: 1
comments: 0
posted_at: "2026-12-25T04:24:18Z"
tags:
  - hacker-news
---

# Show HN: Quarry – an open-source native database client with an AI helper

- HN: [51046113](https://news.ycombinator.com/item?id=51046113)
- Source: [github.com](https://github.com/Dipendra-creator/quarry)
- Score: 1
- Comments: 0
- Posted: 2026-12-25T04:24:18Z

## Translation

Title: Show HN: Quarry – an open-source native database client with an AI helper
Article title: GitHub - Dipendra-creator/quarry: Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools. · GitHub
Description: Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools. - Dipendra-creator/quarry

Article text:
GitHub - Dipendra-creator/quarry: Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools. · GitHub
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
Dipendra-creator
quarry Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
16 Commits 16 Commits Folders and files
.github/ workflows .github/ workflows crates crates docs docs examples examples packaging packaging .gitignore .gitignore Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md View all files Repository files navigation
Download
·
Features
·
AI assistant
·
MCP
·
Architecture
·
Contributing
Quarry is a native database client for PostgreSQL, MySQL, MariaDB, Microsoft SQL Server,
SQLite, CockroachDB, YugabyteDB, TiDB, Redis and MongoDB, with ready-made connections for
Supabase, Neon, TimescaleDB, Amazon RDS/Aurora and PlanetScale. It is written in Rust with
GPUI . Its layout, shortcuts and workflows follow
TablePlus for Windows, with no accounts, no license keys and no paywalls. An AI
assistant is built in: it reads your schema before it writes SQL, explains and optimizes
queries from their execution plans, and asks you before it changes anything. The same
tools are available to any AI agent through an MCP server.
A real session on sample data: the assistant read the schema and one of its views, ran two queries, and answered with a table.
Many developers keep a database client open all day. The best ones are fast and pleasant
to use, but they are usually closed source, tied to an account and limited until you buy
a license. AI models, meanwhile, have become good at SQL. But a chat window does not know
your schema, and an agent holding a raw connection string runs whatever it writes.
Quarry brings both together in one open-source app. You get the familiar
TablePlus-style workflow, and an assistant that works through the same engine as the UI.
Anything you can do in the app, an AI can do through a tool, under your rules.
Get the package for your system from the
latest release . Every package
includes the desktop app and the MCP server, and SHA256SUMS.txt covers them all.
From version 0.2.0, Quarry keeps itself up to date from these releases. At launch (at most
every 12 hours) it asks GitHub for the latest release; when there is a newer one, an
Update to x.y.z button appears in the title bar. Quarry then downloads the package for
your system, checks it against the release's SHA256SUMS.txt , installs it and restarts:
macOS: the new Quarry.app replaces the current one, wherever it is installed.
Windows: the new installer upgrades the installation silently; a portable copy has
its files replaced in place.
Linux: a tarball copy has its files replaced in place. A DEB install downloads the
new package and opens it in your software installer, because /usr/bin needs root.
Check by hand with Check for updates… in the menu (or the Quarry menu on macOS), and
turn the automatic check off in Preferences → General. Versions before 0.2.0 cannot
update themselves: install 0.2.0 once by hand.
Windows packages are unsigned. macOS builds are ad hoc signed, not Developer ID signed
or Apple notarized , so macOS asks you to confirm the first launch (see below).
Run QuarrySetup-<version>-<arch>.exe . It installs for the current user without admin
rights, or for all users if you select that. It adds Start menu and optional desktop
shortcuts and an uninstaller. For portable use, extract the ZIP and run quarry.exe .
Uninstalling keeps saved connections and passwords.
Open the matching DMG and drag Quarry to Applications, or extract the app ZIP. If macOS
blocks a download you trust, use System Settings → Privacy & Security → Open Anyway
( Apple's instructions ). The MCP executable is
/Applications/Quarry.app/Contents/MacOS/quarry-mcp .
On Ubuntu/Debian-compatible systems, install the matching DEB with apt:
sudo apt install ./Quarry- < version > -linux-x64.deb
Or extract the tarball and run its quarry executable. Portable builds use the host's
graphics and TLS libraries; on Ubuntu 22.04, install libfontconfig1 libfreetype6 libssl3 libvulkan1 libwayland-client0 libx11-xcb1 libxkbcommon-x11-0 if needed. The DEB
declares its shared-library dependencies automatically. A working X11 or Wayland session
and a Vulkan-capable graphics driver are required.
Settings live in %APPDATA%\Quarry on Windows, ~/Library/Application Support/Quarry on
macOS and ~/.config/Quarry on Linux: connections.json , queries.json ,
history.jsonl , settings.json , keymap.json (your keyboard shortcuts) and known_hosts . Set QUARRY_CONFIG_DIR to use another
folder. Passwords and API keys never go into these files. They are stored in Windows
Credential Manager, the macOS Keychain or the Linux kernel keyring, under the service name
quarry .
examples/demo.sql creates a small, fictional shop in SQLite, so no
database server is needed.
Open Quarry, click Create connection… , choose SQLite and type a path for a new
file, such as demo.db . SQLite creates the file when you connect.
Press Ctrl + E , paste the contents of examples/demo.sql , and run
it all with Ctrl + Shift + Enter . Refresh the sidebar with
Ctrl + R .
Press Ctrl + L and ask: "Which customers haven't ordered in the
last 60 days?" The answer is Robin, and Jordan, who has never ordered.
Ask it to mark those customers inactive. Quarry shows the UPDATE it wants to run and
waits for you to allow or deny it.
The assistant uses the Claude Code CLI by default. To use Codex, the Anthropic API or the
OpenAI API instead, open Preferences → AI ( Ctrl + , ).
Data grid with sorting, paging, a row count, and a filter bar with all 22 operators,
plus "Any column" and "Raw SQL".
Inline editing: add, duplicate and delete rows, set NULL, and follow foreign keys.
Changes are staged and colored yellow, green or red until you commit ( Ctrl + S )
or discard them, and you can preview their SQL first.
Row detail pane showing every field of the selected row, editable for tables.
Structure: columns, indexes and foreign keys. Adding, editing and dropping columns and
indexes are staged as ALTER statements. Plus a DDL view.
Import and export: export to CSV, JSON or SQL, and import CSV.
The two most used non-SQL databases open in a JSON view : documents and values as
pretty-printed, colored JSON, edited as JSON. A Table toggle shows the same data in
the grid, with its filters and inline editing, when you want rows and columns.
MongoDB (and Atlas, DocumentDB): collections and views in the sidebar. Opening one
shows its documents as JSON cards, ObjectId(…) and ISODate(…) included, 20 per page,
with a filter ( {age: {$gt: 30}} ) and a sort ( {name: 1} ). Edit a document as JSON
(shell syntax works), add one, or delete one: Quarry writes the replaceOne ,
insertOne or deleteOne , shows it first, and keeps each field's type, so an ObjectId
stays an ObjectId and a date stays a date. The editor runs mongosh-style calls
( db.users.find({age: {$gt: 30}}).sort({name: 1}) , aggregate , updateMany ,
createIndex , db.runCommand , show collections ) with ObjectId() , ISODate() and
the other shell helpers. The Structure tab shows the fields sampled from the
collection, with their types, and the indexes. Paste a mongodb+srv:// connection
string into Host to connect to Atlas.
Redis (and Valkey, KeyDB, Dragonfly): the sidebar lists keys by type (strings,
hashes, lists, sets, sorted sets, streams). Opening a key shows its value as key-value
JSON (a hash as an object, a list or set as an array, a sorted set as member → score, a
stream as its entries, a JSON string pretty-printed) with its type, size, encoding and
time to live. Edit the whole value as JSON: Quarry rewrites the key in one
MULTI / EXEC and keeps its time to live. In the Table view, each field, item or member
is a row, and edits become HSET , LSET , ZADD and the like. The editor runs
redis-cli style commands, one per line, with results shaped as grids ( HGETALL as
fields and values, INFO by section), and autocompletes commands and key names.
Syntax highlighting and autocomplete for keywords, tables, columns and alias.column .
Run the statement under the cursor or the selection ( Ctrl + Enter ), or
everything ( Ctrl + Shift + Enter ), with an automatic LIMIT .
A result tab per statement, with messages and errors. Export results.
Beautify and uglify, save to the Queries list or to a .sql file, and open .sql files.
Ask AI explains, optimizes or fixes the current query in one click.
Connections: saved connections and groups, search, duplicate, delete, a status
color, an environment tag, SSL modes and bootstrap commands. Passwords are kept in the OS
keychain or asked for each time.
Schemas: switch schema from the bottom of the sidebar (searchable). On PostgreSQL,
SQL you run then resolves unqualified names in that schema ( search_path ), also after
a reconnect. SQL Server has no per-session default schema, so there the editor says
which schema unqualified names use and autocomplete inserts schema-qualified names.
Over SSH , with a password or a key, and host-key checking.
Read only / Full access: a toggle in the title bar of every connection, which
starts in Read only . Then nothing can change the database: no cell edits, no
structure edits, no INSERT/UPDATE/DELETE/DDL in the SQL editor, no imports, truncates,
drops or killed processes, and no changes by the AI assistant or MCP agents. PostgreSQL,
CockroachDB, YugabyteDB, MySQL/MariaDB and SQLite connections are also put in the
server's own read-only mode. TiDB, Redis and MongoDB have no such mode, so there
Quarry's own check refuses every command that is not a read.
Connections tagged production ask before switching to Full access.
Five safe-mode levels , as in the original. Silent sends queries directly. Alert asks
before sending. Safe requires typing the connection name. The "except read" variants
skip the prompt for SELECT / SHOW / EXPLAIN .
Workspace: several connections in one window, preview tabs, an Items / Queries /
History sidebar, a console log, a database switcher ( Ctrl + K ),
Open Anything ( Ctrl + P ) and a process list ( Ctrl + . ).
Everything else: light and dark themes, and backup and restore ( pg_dump ,
ysql_dump , mysqldump , psql , mysql , sqlcmd , redis-cli --rdb , mongodump and
mongorestore from your PATH; SQLite built in). SQL Server and CockroachDB backups are
written by the server itself ( BACKUP DATABASE , BACKUP … INTO ).
Database
Driver
Status
PostgreSQL
tokio-postgres
Passes live t

[truncated]

## Original Extract

Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools. - Dipendra-creator/quarry

GitHub - Dipendra-creator/quarry: Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools. · GitHub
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
Dipendra-creator
quarry Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Open-source native database client built with Rust and GPUI, with PostgreSQL, MySQL, SQLite, and MCP tools.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
16 Commits 16 Commits Folders and files
.github/ workflows .github/ workflows crates crates docs docs examples examples packaging packaging .gitignore .gitignore Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE README.md README.md View all files Repository files navigation
Download
·
Features
·
AI assistant
·
MCP
·
Architecture
·
Contributing
Quarry is a native database client for PostgreSQL, MySQL, MariaDB, Microsoft SQL Server,
SQLite, CockroachDB, YugabyteDB, TiDB, Redis and MongoDB, with ready-made connections for
Supabase, Neon, TimescaleDB, Amazon RDS/Aurora and PlanetScale. It is written in Rust with
GPUI . Its layout, shortcuts and workflows follow
TablePlus for Windows, with no accounts, no license keys and no paywalls. An AI
assistant is built in: it reads your schema before it writes SQL, explains and optimizes
queries from their execution plans, and asks you before it changes anything. The same
tools are available to any AI agent through an MCP server.
A real session on sample data: the assistant read the schema and one of its views, ran two queries, and answered with a table.
Many developers keep a database client open all day. The best ones are fast and pleasant
to use, but they are usually closed source, tied to an account and limited until you buy
a license. AI models, meanwhile, have become good at SQL. But a chat window does not know
your schema, and an agent holding a raw connection string runs whatever it writes.
Quarry brings both together in one open-source app. You get the familiar
TablePlus-style workflow, and an assistant that works through the same engine as the UI.
Anything you can do in the app, an AI can do through a tool, under your rules.
Get the package for your system from the
latest release . Every package
includes the desktop app and the MCP server, and SHA256SUMS.txt covers them all.
From version 0.2.0, Quarry keeps itself up to date from these releases. At launch (at most
every 12 hours) it asks GitHub for the latest release; when there is a newer one, an
Update to x.y.z button appears in the title bar. Quarry then downloads the package for
your system, checks it against the release's SHA256SUMS.txt , installs it and restarts:
macOS: the new Quarry.app replaces the current one, wherever it is installed.
Windows: the new installer upgrades the installation silently; a portable copy has
its files replaced in place.
Linux: a tarball copy has its files replaced in place. A DEB install downloads the
new package and opens it in your software installer, because /usr/bin needs root.
Check by hand with Check for updates… in the menu (or the Quarry menu on macOS), and
turn the automatic check off in Preferences → General. Versions before 0.2.0 cannot
update themselves: install 0.2.0 once by hand.
Windows packages are unsigned. macOS builds are ad hoc signed, not Developer ID signed
or Apple notarized , so macOS asks you to confirm the first launch (see below).
Run QuarrySetup-<version>-<arch>.exe . It installs for the current user without admin
rights, or for all users if you select that. It adds Start menu and optional desktop
shortcuts and an uninstaller. For portable use, extract the ZIP and run quarry.exe .
Uninstalling keeps saved connections and passwords.
Open the matching DMG and drag Quarry to Applications, or extract the app ZIP. If macOS
blocks a download you trust, use System Settings → Privacy & Security → Open Anyway
( Apple's instructions ). The MCP executable is
/Applications/Quarry.app/Contents/MacOS/quarry-mcp .
On Ubuntu/Debian-compatible systems, install the matching DEB with apt:
sudo apt install ./Quarry- < version > -linux-x64.deb
Or extract the tarball and run its quarry executable. Portable builds use the host's
graphics and TLS libraries; on Ubuntu 22.04, install libfontconfig1 libfreetype6 libssl3 libvulkan1 libwayland-client0 libx11-xcb1 libxkbcommon-x11-0 if needed. The DEB
declares its shared-library dependencies automatically. A working X11 or Wayland session
and a Vulkan-capable graphics driver are required.
Settings live in %APPDATA%\Quarry on Windows, ~/Library/Application Support/Quarry on
macOS and ~/.config/Quarry on Linux: connections.json , queries.json ,
history.jsonl , settings.json , keymap.json (your keyboard shortcuts) and known_hosts . Set QUARRY_CONFIG_DIR to use another
folder. Passwords and API keys never go into these files. They are stored in Windows
Credential Manager, the macOS Keychain or the Linux kernel keyring, under the service name
quarry .
examples/demo.sql creates a small, fictional shop in SQLite, so no
database server is needed.
Open Quarry, click Create connection… , choose SQLite and type a path for a new
file, such as demo.db . SQLite creates the file when you connect.
Press Ctrl + E , paste the contents of examples/demo.sql , and run
it all with Ctrl + Shift + Enter . Refresh the sidebar with
Ctrl + R .
Press Ctrl + L and ask: "Which customers haven't ordered in the
last 60 days?" The answer is Robin, and Jordan, who has never ordered.
Ask it to mark those customers inactive. Quarry shows the UPDATE it wants to run and
waits for you to allow or deny it.
The assistant uses the Claude Code CLI by default. To use Codex, the Anthropic API or the
OpenAI API instead, open Preferences → AI ( Ctrl + , ).
Data grid with sorting, paging, a row count, and a filter bar with all 22 operators,
plus "Any column" and "Raw SQL".
Inline editing: add, duplicate and delete rows, set NULL, and follow foreign keys.
Changes are staged and colored yellow, green or red until you commit ( Ctrl + S )
or discard them, and you can preview their SQL first.
Row detail pane showing every field of the selected row, editable for tables.
Structure: columns, indexes and foreign keys. Adding, editing and dropping columns and
indexes are staged as ALTER statements. Plus a DDL view.
Import and export: export to CSV, JSON or SQL, and import CSV.
The two most used non-SQL databases open in a JSON view : documents and values as
pretty-printed, colored JSON, edited as JSON. A Table toggle shows the same data in
the grid, with its filters and inline editing, when you want rows and columns.
MongoDB (and Atlas, DocumentDB): collections and views in the sidebar. Opening one
shows its documents as JSON cards, ObjectId(…) and ISODate(…) included, 20 per page,
with a filter ( {age: {$gt: 30}} ) and a sort ( {name: 1} ). Edit a document as JSON
(shell syntax works), add one, or delete one: Quarry writes the replaceOne ,
insertOne or deleteOne , shows it first, and keeps each field's type, so an ObjectId
stays an ObjectId and a date stays a date. The editor runs mongosh-style calls
( db.users.find({age: {$gt: 30}}).sort({name: 1}) , aggregate , updateMany ,
createIndex , db.runCommand , show collections ) with ObjectId() , ISODate() and
the other shell helpers. The Structure tab shows the fields sampled from the
collection, with their types, and the indexes. Paste a mongodb+srv:// connection
string into Host to connect to Atlas.
Redis (and Valkey, KeyDB, Dragonfly): the sidebar lists keys by type (strings,
hashes, lists, sets, sorted sets, streams). Opening a key shows its value as key-value
JSON (a hash as an object, a list or set as an array, a sorted set as member → score, a
stream as its entries, a JSON string pretty-printed) with its type, size, encoding and
time to live. Edit the whole value as JSON: Quarry rewrites the key in one
MULTI / EXEC and keeps its time to live. In the Table view, each field, item or member
is a row, and edits become HSET , LSET , ZADD and the like. The editor runs
redis-cli style commands, one per line, with results shaped as grids ( HGETALL as
fields and values, INFO by section), and autocompletes commands and key names.
Syntax highlighting and autocomplete for keywords, tables, columns and alias.column .
Run the statement under the cursor or the selection ( Ctrl + Enter ), or
everything ( Ctrl + Shift + Enter ), with an automatic LIMIT .
A result tab per statement, with messages and errors. Export results.
Beautify and uglify, save to the Queries list or to a .sql file, and open .sql files.
Ask AI explains, optimizes or fixes the current query in one click.
Connections: saved connections and groups, search, duplicate, delete, a status
color, an environment tag, SSL modes and bootstrap commands. Passwords are kept in the OS
keychain or asked for each time.
Schemas: switch schema from the bottom of the sidebar (searchable). On PostgreSQL,
SQL you run then resolves unqualified names in that schema ( search_path ), also after
a reconnect. SQL Server has no per-session default schema, so there the editor says
which schema unqualified names use and autocomplete inserts schema-qualified names.
Over SSH , with a password or a key, and host-key checking.
Read only / Full access: a toggle in the title bar of every connection, which
starts in Read only . Then nothing can change the database: no cell edits, no
structure edits, no INSERT/UPDATE/DELETE/DDL in the SQL editor, no imports, truncates,
drops or killed processes, and no changes by the AI assistant or MCP agents. PostgreSQL,
CockroachDB, YugabyteDB, MySQL/MariaDB and SQLite connections are also put in the
server's own read-only mode. TiDB, Redis and MongoDB have no such mode, so there
Quarry's own check refuses every command that is not a read.
Connections tagged production ask before switching to Full access.
Five safe-mode levels , as in the original. Silent sends queries directly. Alert asks
before sending. Safe requires typing the connection name. The "except read" variants
skip the prompt for SELECT / SHOW / EXPLAIN .
Workspace: several connections in one window, preview tabs, an Items / Queries /
History sidebar, a console log, a database switcher ( Ctrl + K ),
Open Anything ( Ctrl + P ) and a process list ( Ctrl + . ).
Everything else: light and dark themes, and backup and restore ( pg_dump ,
ysql_dump , mysqldump , psql , mysql , sqlcmd , redis-cli --rdb , mongodump and
mongorestore from your PATH; SQLite built in). SQL Server and CockroachDB backups are
written by the server itself ( BACKUP DATABASE , BACKUP … INTO ).
Database
Driver
Status
PostgreSQL
tokio-postgres
Passes live t

[truncated]
