---
source: "https://github.com/EmpoweredHouse/eh-os"
hn_url: "https://news.ycombinator.com/item?id=51124323"
title: "Empowered House OS: A self-hosted platform for running AI-built business apps"
article_title: "GitHub - EmpoweredHouse/eh-os: The platform for apps your company builds. Source-available, runs on your own infrastructure. · GitHub"
image: "https://opengraph.githubassets.com/324c7b9f6caafddd0e76535d83568349d533b1a48c4df1c0ccf983486294f238/EmpoweredHouse/eh-os"
author: "karolwojtaszek"
captured_at: "2026-12-30T21:50:30Z"
capture_tool: "hn-digest"
hn_id: 51124323
score: 1
comments: 0
posted_at: "2026-12-30T21:01:02Z"
tags:
  - hacker-news
---

# Empowered House OS: A self-hosted platform for running AI-built business apps

- HN: [51124323](https://news.ycombinator.com/item?id=51124323)
- Source: [github.com](https://github.com/EmpoweredHouse/eh-os)
- Score: 1
- Comments: 0
- Posted: 2026-12-30T21:01:02Z

## Translation

Title: Empowered House OS: A self-hosted platform for running AI-built business apps
Article title: GitHub - EmpoweredHouse/eh-os: The platform for apps your company builds. Source-available, runs on your own infrastructure. · GitHub
Description: The platform for apps your company builds. Source-available, runs on your own infrastructure. - EmpoweredHouse/eh-os

Article text:
GitHub - EmpoweredHouse/eh-os: The platform for apps your company builds. Source-available, runs on your own infrastructure. · GitHub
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
EmpoweredHouse
eh-os Public Notifications You must be signed in to change notification settings
Star 38 ( 38 ) You must be signed in to star a repository
The platform for apps your company builds. Source-available, runs on your own infrastructure.
Readme License Code of conduct
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
9,632 Commits 9,632 Commits Folders and files
.changes .changes .claude .claude .github .github assets assets config config conformance conformance deploy deploy docs docs lib lib priv priv rel rel test test tools tools .changie.yaml .changie.yaml .credo.exs .credo.exs .dockerignore .dockerignore .editorconfig .editorconfig .formatter.exs .formatter.exs .gitignore .gitignore .hadolint.yaml .hadolint.yaml .markdownlint-cli2.jsonc .markdownlint-cli2.jsonc .sobelow-conf .sobelow-conf .tool-versions .tool-versions AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CLA.md CLA.md CLAUDE.md CLAUDE.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md SUPPORT.md SUPPORT.md TRADEMARKS.md TRADEMARKS.md docker-compose.yml docker-compose.yml lychee.toml lychee.toml mix.exs mix.exs mix.lock mix.lock View all files Repository files navigation
EmpoweredHouse.mp4
Empowered House OS is a platform for the software that a company builds and owns. It deploys,
secures, records and connects the applications of the company, so that the company does not build
these functions again for each application.
It runs on your own infrastructure. Each application that you deploy gets a PostgreSQL database,
sign-in and access control, and you can open it to AI assistants, such as Claude, through MCP.
Empowered House OS is written in Elixir with Phoenix, and runs on Kubernetes. The documentation and
the commands call it EHOS for short.
Empowered House OS is before version 1.0. Applications in production use run on it. A database
at a cloud provider gets its backups from the provider, as the company sets them. Empowered House
OS does not yet back up a database that it runs on its own server. A server on AWS or OVHcloud is
not yet proven. What it does not do yet has the full
list.
Which problem does Empowered House OS solve?
AI agents make it fast to write a business application. They do not make it cheaper to run one.
Each application still needs deployment, access control, a record of who did what, connections to
the other systems of the company, and monitoring.
Because of this cost, a company often buys a SaaS product. The company then pays for each user and
for functions that it does not use. It changes its own process to fit the product.
Empowered House OS does the common work one time, for each application that the company deploys on
it. The company builds only the part of the software that is specific to its business. Why build
company software on Empowered House OS gives the full reason, with an example.
A team describes one part of the business as a contract: its commands, events and queries.
The contract language and its engine are in
ehos_contract .
The team, or an AI agent, generates an application around the contract with ehosctl , from the
application template. Both are in ehos-tools ,
with the design system that the application uses.
Empowered House OS, this repository, deploys the application to an ephemeral environment with
sample data. People try it there.
The process owner approves the promotion of the version to production.
People, other applications and AI assistants use the application. Each one can do only what
its roles allow.
The glossary defines the words of this page.
What does Empowered House OS do now?
Access from the contract. The engine derives a capability from each command and query.
A person binds people to the roles of an application in the console.
One directory of people. People sign in to the console and to each application through
Empowered House OS.
A record of each decision. Each application records each allowed and each refused request.
Events between applications. Empowered House OS refuses a promotion that stops an event that
another application uses.
A map of the applications. The console shows the applications of an environment, their
contracts and the events between them.
Environments. A pull request can get an ephemeral environment of its own.
Databases. Each application gets PostgreSQL, in the installation or from a cloud provider.
Logs and data. People read the logs of an application, and open its data, through Empowered
House OS.
AI assistants. A person uses an application from an AI assistant, such as Claude, through
MCP. The person signs in as themselves. The assistant can use only the capabilities that the
contract opens to assistants and that the person has.
A command line. ehosctl does what the console does.
Empowered House OS compares what a contract declares with what the application does.
Applications reach AI models through a gateway of Empowered House OS.
A company turns a requirement, such as one of ISO 13485, into a control that Empowered House OS
applies.
The architecture shows how real each part is, and
the roadmap shows what comes next.
You need mise and Docker. You do not need Erlang or Elixir: ehosctl
carries its own runtime.
mise use -g github:EmpoweredHouse/ehos-tools
Generate an application and prepare it:
ehosctl init shop
cd shop
mix setup
init takes about 2 minutes. It ends with the next steps of the new project.
Continue with step 3 of the golden
path .
It takes this project to an application deployed on Empowered House OS and in use. Its step 0
says what you need first: an installation of Empowered House OS and an account on it.
To install Empowered House OS on a server of your own, follow Installing Empowered House OS on a
server . From an empty account on Oracle Cloud or GCP to an application that
answers, it takes about 25 minutes.
Install the ehos-app plugin to get help from Claude Code before
and after ehosctl init :
claude plugin marketplace add EmpoweredHouse/ehos-tools
claude plugin install ehos-app@ehos-tools
If Claude Code already has the marketplace ehos-tools , run only the second command. The agent
then knows the order of the golden path, and the page of each step and each ehosctl command.
Build with an AI agent in
ehos-tools says more.
You need Docker and
asdf . The file .tool-versions gives every other
tool and its version.
for plugin in erlang elixir kubectl k3d helm kubeconform helm-docs opentofu nodejs changie; do asdf plugin add "$plugin"; done
asdf install
mix setup
mix phx.server
mix setup checks the machine, starts PostgreSQL and prepares the database. Empowered House OS then
runs at http://localhost:4000 . mix test runs the tests. mix ehos.cluster up runs Empowered
House OS as it runs in production, on a local Kubernetes cluster.
DEVELOPMENT.md describes both.
Read CONTRIBUTING.md before your first pull request. It gives the rules for code,
tests, commits and decision records.
Understand the product: why Empowered House OS , the
vision and a reference workflow .
Review the design: the architecture ,
the decision records and the requirements .
Run Empowered House OS on a server: Installing Empowered House OS on a
server .
Use the command line or the API: Empowered House OS's API and ehosctl .
Change Empowered House OS: How Empowered House OS is built and
CONTRIBUTING.md .
See what changed: the changelog .
Talk with the team and other users on Discord .
Ask a question or share an idea in GitHub Discussions .
Report a bug or propose a function in a new issue .
Report a vulnerability privately, as SECURITY.md says. Do not open a public issue.
SUPPORT.md says what to include, and what support to expect.
The code of conduct applies in each of these places.
Empowered House OS is fair-code under the Elastic License 2.0 . You may read, run, change
and distribute it, and build a business around it. You may not provide Empowered House OS to others
as a hosted or managed service without an agreement with EmpoweredHouse. You may not remove or work
around the license check. Empowered House OS is source-available, not open source as the Open Source
Initiative defines it.
Community, which is free, has everything that one team needs. An Enterprise license adds the
features that an organization needs around them.
ehosctl , the application template, the design system and ehos_contract are under the Apache
License 2.0. The code that they put into your application is yours.
Licensing Empowered House OS answers what a company, a partner and a
contributor may do.
The trademark policy says how you may use the names EHOS and EmpoweredHouse.
The contributor license agreement is what you sign before your first contribution.
The platform for apps your company builds. Source-available, runs on your own infrastructure.
Readme License Code of conduct
Security policy Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

The platform for apps your company builds. Source-available, runs on your own infrastructure. - EmpoweredHouse/eh-os

GitHub - EmpoweredHouse/eh-os: The platform for apps your company builds. Source-available, runs on your own infrastructure. · GitHub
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
EmpoweredHouse
eh-os Public Notifications You must be signed in to change notification settings
Star 38 ( 38 ) You must be signed in to star a repository
The platform for apps your company builds. Source-available, runs on your own infrastructure.
Readme License Code of conduct
Security policy Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
9,632 Commits 9,632 Commits Folders and files
.changes .changes .claude .claude .github .github assets assets config config conformance conformance deploy deploy docs docs lib lib priv priv rel rel test test tools tools .changie.yaml .changie.yaml .credo.exs .credo.exs .dockerignore .dockerignore .editorconfig .editorconfig .formatter.exs .formatter.exs .gitignore .gitignore .hadolint.yaml .hadolint.yaml .markdownlint-cli2.jsonc .markdownlint-cli2.jsonc .sobelow-conf .sobelow-conf .tool-versions .tool-versions AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CLA.md CLA.md CLAUDE.md CLAUDE.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Dockerfile Dockerfile LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md SUPPORT.md SUPPORT.md TRADEMARKS.md TRADEMARKS.md docker-compose.yml docker-compose.yml lychee.toml lychee.toml mix.exs mix.exs mix.lock mix.lock View all files Repository files navigation
EmpoweredHouse.mp4
Empowered House OS is a platform for the software that a company builds and owns. It deploys,
secures, records and connects the applications of the company, so that the company does not build
these functions again for each application.
It runs on your own infrastructure. Each application that you deploy gets a PostgreSQL database,
sign-in and access control, and you can open it to AI assistants, such as Claude, through MCP.
Empowered House OS is written in Elixir with Phoenix, and runs on Kubernetes. The documentation and
the commands call it EHOS for short.
Empowered House OS is before version 1.0. Applications in production use run on it. A database
at a cloud provider gets its backups from the provider, as the company sets them. Empowered House
OS does not yet back up a database that it runs on its own server. A server on AWS or OVHcloud is
not yet proven. What it does not do yet has the full
list.
Which problem does Empowered House OS solve?
AI agents make it fast to write a business application. They do not make it cheaper to run one.
Each application still needs deployment, access control, a record of who did what, connections to
the other systems of the company, and monitoring.
Because of this cost, a company often buys a SaaS product. The company then pays for each user and
for functions that it does not use. It changes its own process to fit the product.
Empowered House OS does the common work one time, for each application that the company deploys on
it. The company builds only the part of the software that is specific to its business. Why build
company software on Empowered House OS gives the full reason, with an example.
A team describes one part of the business as a contract: its commands, events and queries.
The contract language and its engine are in
ehos_contract .
The team, or an AI agent, generates an application around the contract with ehosctl , from the
application template. Both are in ehos-tools ,
with the design system that the application uses.
Empowered House OS, this repository, deploys the application to an ephemeral environment with
sample data. People try it there.
The process owner approves the promotion of the version to production.
People, other applications and AI assistants use the application. Each one can do only what
its roles allow.
The glossary defines the words of this page.
What does Empowered House OS do now?
Access from the contract. The engine derives a capability from each command and query.
A person binds people to the roles of an application in the console.
One directory of people. People sign in to the console and to each application through
Empowered House OS.
A record of each decision. Each application records each allowed and each refused request.
Events between applications. Empowered House OS refuses a promotion that stops an event that
another application uses.
A map of the applications. The console shows the applications of an environment, their
contracts and the events between them.
Environments. A pull request can get an ephemeral environment of its own.
Databases. Each application gets PostgreSQL, in the installation or from a cloud provider.
Logs and data. People read the logs of an application, and open its data, through Empowered
House OS.
AI assistants. A person uses an application from an AI assistant, such as Claude, through
MCP. The person signs in as themselves. The assistant can use only the capabilities that the
contract opens to assistants and that the person has.
A command line. ehosctl does what the console does.
Empowered House OS compares what a contract declares with what the application does.
Applications reach AI models through a gateway of Empowered House OS.
A company turns a requirement, such as one of ISO 13485, into a control that Empowered House OS
applies.
The architecture shows how real each part is, and
the roadmap shows what comes next.
You need mise and Docker. You do not need Erlang or Elixir: ehosctl
carries its own runtime.
mise use -g github:EmpoweredHouse/ehos-tools
Generate an application and prepare it:
ehosctl init shop
cd shop
mix setup
init takes about 2 minutes. It ends with the next steps of the new project.
Continue with step 3 of the golden
path .
It takes this project to an application deployed on Empowered House OS and in use. Its step 0
says what you need first: an installation of Empowered House OS and an account on it.
To install Empowered House OS on a server of your own, follow Installing Empowered House OS on a
server . From an empty account on Oracle Cloud or GCP to an application that
answers, it takes about 25 minutes.
Install the ehos-app plugin to get help from Claude Code before
and after ehosctl init :
claude plugin marketplace add EmpoweredHouse/ehos-tools
claude plugin install ehos-app@ehos-tools
If Claude Code already has the marketplace ehos-tools , run only the second command. The agent
then knows the order of the golden path, and the page of each step and each ehosctl command.
Build with an AI agent in
ehos-tools says more.
You need Docker and
asdf . The file .tool-versions gives every other
tool and its version.
for plugin in erlang elixir kubectl k3d helm kubeconform helm-docs opentofu nodejs changie; do asdf plugin add "$plugin"; done
asdf install
mix setup
mix phx.server
mix setup checks the machine, starts PostgreSQL and prepares the database. Empowered House OS then
runs at http://localhost:4000 . mix test runs the tests. mix ehos.cluster up runs Empowered
House OS as it runs in production, on a local Kubernetes cluster.
DEVELOPMENT.md describes both.
Read CONTRIBUTING.md before your first pull request. It gives the rules for code,
tests, commits and decision records.
Understand the product: why Empowered House OS , the
vision and a reference workflow .
Review the design: the architecture ,
the decision records and the requirements .
Run Empowered House OS on a server: Installing Empowered House OS on a
server .
Use the command line or the API: Empowered House OS's API and ehosctl .
Change Empowered House OS: How Empowered House OS is built and
CONTRIBUTING.md .
See what changed: the changelog .
Talk with the team and other users on Discord .
Ask a question or share an idea in GitHub Discussions .
Report a bug or propose a function in a new issue .
Report a vulnerability privately, as SECURITY.md says. Do not open a public issue.
SUPPORT.md says what to include, and what support to expect.
The code of conduct applies in each of these places.
Empowered House OS is fair-code under the Elastic License 2.0 . You may read, run, change
and distribute it, and build a business around it. You may not provide Empowered House OS to others
as a hosted or managed service without an agreement with EmpoweredHouse. You may not remove or work
around the license check. Empowered House OS is source-available, not open source as the Open Source
Initiative defines it.
Community, which is free, has everything that one team needs. An Enterprise license adds the
features that an organization needs around them.
ehosctl , the application template, the design system and ehos_contract are under the Apache
License 2.0. The code that they put into your application is yours.
Licensing Empowered House OS answers what a company, a partner and a
contributor may do.
The trademark policy says how you may use the names EHOS and EmpoweredHouse.
The contributor license agreement is what you sign before your first contribution.
The platform for apps your company builds. Source-available, runs on your own infrastructure.
Readme License Code of conduct
Security policy Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
