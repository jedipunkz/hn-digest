---
source: "https://github.com/upsidelab/suvereo"
hn_url: "https://news.ycombinator.com/item?id=50851744"
title: "Show HN: Suvereo, a self-hosted framework for AI agents built on Django"
article_title: "GitHub - upsidelab/suvereo: Open-source framework for AI agents that run on your own infrastructure, with the models you choose. · GitHub"
image: "https://repository-images.githubusercontent.com/1278175335/7b186da3-6c92-4e3c-a5a3-579ee9829823"
author: "mateus-po"
captured_at: "2026-12-11T11:55:51Z"
capture_tool: "hn-digest"
hn_id: 50851744
score: 1
comments: 0
posted_at: "2026-12-11T11:52:53Z"
tags:
  - hacker-news
---

# Show HN: Suvereo, a self-hosted framework for AI agents built on Django

- HN: [50851744](https://news.ycombinator.com/item?id=50851744)
- Source: [github.com](https://github.com/upsidelab/suvereo)
- Score: 1
- Comments: 0
- Posted: 2026-12-11T11:52:53Z

## Translation

Title: Show HN: Suvereo, a self-hosted framework for AI agents built on Django
Article title: GitHub - upsidelab/suvereo: Open-source framework for AI agents that run on your own infrastructure, with the models you choose. · GitHub
Description: Open-source framework for AI agents that run on your own infrastructure, with the models you choose. - upsidelab/suvereo

Article text:
GitHub - upsidelab/suvereo: Open-source framework for AI agents that run on your own infrastructure, with the models you choose. · GitHub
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
upsidelab
suvereo Public Notifications You must be signed in to change notification settings
Star 14 ( 14 ) You must be signed in to star a repository
Open-source framework for AI agents that run on your own infrastructure, with the models you choose.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
761 Commits 761 Commits Folders and files
.agents/ skills .agents/ skills .claude/ skills .claude/ skills .github .github adrs adrs docs docs frontend frontend plugins plugins scripts/ lint scripts/ lint server server specs specs .gitignore .gitignore .pre-commit-config.yaml .pre-commit-config.yaml AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE.md LICENSE.md README.md README.md docker-compose.development.yml docker-compose.development.yml docker-compose.yml docker-compose.yml pyproject.toml pyproject.toml View all files Repository files navigation
Production Ready Agentic AI Framework.
Suvereo is an open-source framework for putting AI agents to work on your own systems. It gives agents access to your data, lets them act in your connected services, and gives your team a place to manage them, without building that infrastructure from scratch.
The core is domain-agnostic: it works for any field, from e-commerce to healthcare. You describe your domain in a domain definition , a package that adds its entities, its integration types and the way agents reach them. Suvereo provides everything else. You can also start without one and give agents the tools of any MCP server.
Conversations - chat with an agent in the web UI or through the API, with streamed answers and saved history.
Agentic executions - autonomous, API-triggered agent runs with structured input and result, checked by validators that send the agent back to correct its answer.
Search across your content - content is split, embedded and searched by meaning, so agents answer from your data (RAG).
Integrations - connect external systems to pull data in or to let agents act there through tools, MCP servers included.
Evaluation - run an agent on a suite of cases, compare models and prompts, and catch regressions in CI.
Access control - roles, groups and service accounts, scoped globally or to a data set.
Choice of AI models - OpenAI, Azure OpenAI, Anthropic, Google Gemini, Mistral and self-hosted models through Ollama.
Plugins - models, integrations, agents and domain definitions are installable packages built on shared contracts.
A standard stack - Python, Django, PostgreSQL with pgvector, and React, with Docker Compose for development and production.
The Suvereo starter runs the server and the management panel with Docker Compose, and gives you a place for your own code:
git clone https://github.com/upsidelab/suvereo-starter
cd suvereo-starter
cp server/config/sample.env server/config/.env
cp frontend/config/sample.env frontend/config/.env
# set OPENAI_API_KEY in server/config/.env
docker compose build && docker compose up
Open the management panel at http://localhost:10001 and sign in as admin@example.com with the password changeme . The installation guide covers the details.
A data set scopes everything: its agents, its integrations, its content, and the model and embedding settings used for it.
An agent is a configured instance of an agent type, with its prompt and tools. Users talk to it in conversations , and the API starts it in agentic executions .
An integration connects a data set to an external system: it syncs content in, or gives agents tools to act there.
A domain definition adds the entities of a domain, such as recipes or products, and the retrievers and integration types agents use to reach them.
Everything you add, from a model provider to a domain definition, is a plugin registered in the instance settings. See Concepts for the full picture.
Any field your agents need to work in. A domain definition adds the domain's records, the systems they come from and the tools agents use on them, for example:
Healthcare - agents that de-identify patient data before it reaches a model, or check answers against approved medical sources.
Legal - agents that review contracts against a firm's clause library.
Customer support - agents that answer from product manuals and open tickets in the help desk.
Enthusiast is the domain definition we maintain for e-commerce, with integrations for store platforms and agents for product search, order intake and catalog enrichment.
To onboard your own domain, follow the tutorial . It builds a diet advice domain definition step by step, and the starter ships the finished one as a working example. The plugins page lists everything ready to install.
Topic
Where
Install and run Suvereo
Getting started
Build agents, tools and prompts
Agents
Add a domain, integrations and entities
Customization and the tutorial
Test agents across models and prompts
Evaluate
Developing Suvereo
This repository holds the framework itself:
To run it from source, create server/.env from server/sample.env , then start PostgreSQL with pgvector, Redis, the API, the worker and the frontend:
docker compose -f docker-compose.development.yml up
The API runs at http://localhost:10000 and the management panel at http://localhost:10001 . To run the server without Docker, follow server/README.md . AGENTS.md , with one each in server/ , frontend/ and plugins/suvereo-common/ , describes the layout, the commands and the conventions.
Suvereo is a fully open-source agentic AI framework that will always remain free under the MIT License .
Open-source framework for AI agents that run on your own infrastructure, with the models you choose.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Open-source framework for AI agents that run on your own infrastructure, with the models you choose. - upsidelab/suvereo

GitHub - upsidelab/suvereo: Open-source framework for AI agents that run on your own infrastructure, with the models you choose. · GitHub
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
upsidelab
suvereo Public Notifications You must be signed in to change notification settings
Star 14 ( 14 ) You must be signed in to star a repository
Open-source framework for AI agents that run on your own infrastructure, with the models you choose.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
761 Commits 761 Commits Folders and files
.agents/ skills .agents/ skills .claude/ skills .claude/ skills .github .github adrs adrs docs docs frontend frontend plugins plugins scripts/ lint scripts/ lint server server specs specs .gitignore .gitignore .pre-commit-config.yaml .pre-commit-config.yaml AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE.md LICENSE.md README.md README.md docker-compose.development.yml docker-compose.development.yml docker-compose.yml docker-compose.yml pyproject.toml pyproject.toml View all files Repository files navigation
Production Ready Agentic AI Framework.
Suvereo is an open-source framework for putting AI agents to work on your own systems. It gives agents access to your data, lets them act in your connected services, and gives your team a place to manage them, without building that infrastructure from scratch.
The core is domain-agnostic: it works for any field, from e-commerce to healthcare. You describe your domain in a domain definition , a package that adds its entities, its integration types and the way agents reach them. Suvereo provides everything else. You can also start without one and give agents the tools of any MCP server.
Conversations - chat with an agent in the web UI or through the API, with streamed answers and saved history.
Agentic executions - autonomous, API-triggered agent runs with structured input and result, checked by validators that send the agent back to correct its answer.
Search across your content - content is split, embedded and searched by meaning, so agents answer from your data (RAG).
Integrations - connect external systems to pull data in or to let agents act there through tools, MCP servers included.
Evaluation - run an agent on a suite of cases, compare models and prompts, and catch regressions in CI.
Access control - roles, groups and service accounts, scoped globally or to a data set.
Choice of AI models - OpenAI, Azure OpenAI, Anthropic, Google Gemini, Mistral and self-hosted models through Ollama.
Plugins - models, integrations, agents and domain definitions are installable packages built on shared contracts.
A standard stack - Python, Django, PostgreSQL with pgvector, and React, with Docker Compose for development and production.
The Suvereo starter runs the server and the management panel with Docker Compose, and gives you a place for your own code:
git clone https://github.com/upsidelab/suvereo-starter
cd suvereo-starter
cp server/config/sample.env server/config/.env
cp frontend/config/sample.env frontend/config/.env
# set OPENAI_API_KEY in server/config/.env
docker compose build && docker compose up
Open the management panel at http://localhost:10001 and sign in as admin@example.com with the password changeme . The installation guide covers the details.
A data set scopes everything: its agents, its integrations, its content, and the model and embedding settings used for it.
An agent is a configured instance of an agent type, with its prompt and tools. Users talk to it in conversations , and the API starts it in agentic executions .
An integration connects a data set to an external system: it syncs content in, or gives agents tools to act there.
A domain definition adds the entities of a domain, such as recipes or products, and the retrievers and integration types agents use to reach them.
Everything you add, from a model provider to a domain definition, is a plugin registered in the instance settings. See Concepts for the full picture.
Any field your agents need to work in. A domain definition adds the domain's records, the systems they come from and the tools agents use on them, for example:
Healthcare - agents that de-identify patient data before it reaches a model, or check answers against approved medical sources.
Legal - agents that review contracts against a firm's clause library.
Customer support - agents that answer from product manuals and open tickets in the help desk.
Enthusiast is the domain definition we maintain for e-commerce, with integrations for store platforms and agents for product search, order intake and catalog enrichment.
To onboard your own domain, follow the tutorial . It builds a diet advice domain definition step by step, and the starter ships the finished one as a working example. The plugins page lists everything ready to install.
Topic
Where
Install and run Suvereo
Getting started
Build agents, tools and prompts
Agents
Add a domain, integrations and entities
Customization and the tutorial
Test agents across models and prompts
Evaluate
Developing Suvereo
This repository holds the framework itself:
To run it from source, create server/.env from server/sample.env , then start PostgreSQL with pgvector, Redis, the API, the worker and the frontend:
docker compose -f docker-compose.development.yml up
The API runs at http://localhost:10000 and the management panel at http://localhost:10001 . To run the server without Docker, follow server/README.md . AGENTS.md , with one each in server/ , frontend/ and plugins/suvereo-common/ , describes the layout, the commands and the conventions.
Suvereo is a fully open-source agentic AI framework that will always remain free under the MIT License .
Open-source framework for AI agents that run on your own infrastructure, with the models you choose.
Readme MIT license Contributing
Contributing Activity Custom properties Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
