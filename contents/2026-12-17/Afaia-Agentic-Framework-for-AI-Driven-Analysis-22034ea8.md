---
source: "https://github.com/rodispantelis/AFAIA"
hn_url: "https://news.ycombinator.com/item?id=50943190"
title: "Afaia: Agentic Framework for AI-Driven Analysis"
article_title: "GitHub - rodispantelis/AFAIA: A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation. · GitHub"
image: "https://opengraph.githubassets.com/80424e7d5280f333768394beece33d716b36be02ba0f490762f06e5b3be64f55/rodispantelis/AFAIA"
author: "pantelisrodis"
captured_at: "2026-12-17T21:50:28Z"
capture_tool: "hn-digest"
hn_id: 50943190
score: 1
comments: 1
posted_at: "2026-12-17T21:42:18Z"
tags:
  - hacker-news
---

# Afaia: Agentic Framework for AI-Driven Analysis

- HN: [50943190](https://news.ycombinator.com/item?id=50943190)
- Source: [github.com](https://github.com/rodispantelis/AFAIA)
- Score: 1
- Comments: 1
- Posted: 2026-12-17T21:42:18Z

## Translation

Title: Afaia: Agentic Framework for AI-Driven Analysis
Article title: GitHub - rodispantelis/AFAIA: A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation. · GitHub
Description: A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation. - rodispantelis/AFAIA

Article text:
GitHub - rodispantelis/AFAIA: A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation. · GitHub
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
rodispantelis
AFAIA Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation.
pantelisrodis.blogspot.com/ Topics
Readme Apache-2.0 license Cite this repository Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
29 Commits 29 Commits Folders and files
_layouts _layouts agentic_framework agentic_framework dataset dataset metadata metadata risk_analysis risk_analysis CITATION.cff CITATION.cff ChartFlow.jpeg ChartFlow.jpeg LICENSE LICENSE README.md README.md View all files Repository files navigation
Agentic Framework for AI-driven Analysis
A F A I A * implements the guided LLM-based risk analysis framework introduced in [1] . It aims to automate data analysis workflows using generative AI models. The framework features a four-stage pipeline and requires a human supervisor (Human-in-the-Loop), as sketched in the workflow.
In every stage the supervisor has the following choices:
Approve output and continue to next stage.
Refine / Re-run current stage with guidance feedback.
Allow the supervisor to manually edit workspace artifacts and then continue.
Quit and save current pipeline state.
The supervisor can modify the predefined prompts to request for additional features from the agents, e.g. specific Deep Learning analysis methods, define connection parameters to databases or provide additional information.
The framework consists of a deterministic workflow Orchestrator Agent that coordinates:
LLM-powered cognitive agents that analyze the dataset structure and produce executable code.
A deterministic execution runner that runs locally the code that produces the analysis results.
On this design the framework maintains data privacy. The agents and the generated scripts never upload your raw dataset to the AI models; all data processing, clustering and risk fusion operations are executed strictly locally. The model only consider metadata, schema profiles and aggregate summary statistics.
Clone or download the repository and then run
cd agentic_framework
python -m venv .venv
python -m pip install -r requirements.txt
The following will be installed
google-genai>=1.0.0
openai>=1.50.0
anthropic>=0.40.0
pandas>=2.0.0
numpy>=1.24.0
scikit-learn>=1.3.0
pypdf>=4.0.0
python-dotenv>=1.0.0
json-repair
Modify the .env file to set as an environmental variable the API key for the model that will be used.
Currently the framework supports models of Google, OpenAI and Anthropic and is extensively tested with Gemini 4 neon and hydrogen models.
Customize settings.txt to suit your setup. If the dataset is in a database server, prompt the code generation agent to generate scripts that can connect to the database or manually modify the generated code. Do not add connection settings in the settings.txt.
Provider: Gemini
Model: gemini-4-hydrogen
workspace: "../risk_analysis"
metadata: "../metadata"
dataset: "../dataset"
Then just run
.venv\Scripts\python.exe main.py
DISCLAIMER OF WARRANTY AND LIMITATION OF LIABILITY
This software is provided "as is", without warranty of any kind, express or implied,
including but not limited to the warranties of merchantability, fitness for a particular
purpose, title, and non-infringement.
In no event shall the authors, copyright holders, or contributors be liable for any
direct, indirect, incidental, special, exemplary, or consequential damages (including,
but not limited to, procurement of substitute goods or services; loss of use, data, or
profits; or business interruption) however caused and on any theory of liability, whether
in contract, strict liability, or tort (including negligence or otherwise) arising in any
way out of the use of this software, even if advised of the possibility of such damage.
* The project name is inspired by ΑΦΑΙΑ
[1] Rodis P. (2026). "Towards automated data analysis: A guided framework for LLM-based risk estimation",
arXiv:2603.04631, https://doi.org/10.48550/arXiv.2603.04631 .
A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation.
pantelisrodis.blogspot.com/ Topics
Readme Apache-2.0 license Cite this repository Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation. - rodispantelis/AFAIA

GitHub - rodispantelis/AFAIA: A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation. · GitHub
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
rodispantelis
AFAIA Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation.
pantelisrodis.blogspot.com/ Topics
Readme Apache-2.0 license Cite this repository Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
29 Commits 29 Commits Folders and files
_layouts _layouts agentic_framework agentic_framework dataset dataset metadata metadata risk_analysis risk_analysis CITATION.cff CITATION.cff ChartFlow.jpeg ChartFlow.jpeg LICENSE LICENSE README.md README.md View all files Repository files navigation
Agentic Framework for AI-driven Analysis
A F A I A * implements the guided LLM-based risk analysis framework introduced in [1] . It aims to automate data analysis workflows using generative AI models. The framework features a four-stage pipeline and requires a human supervisor (Human-in-the-Loop), as sketched in the workflow.
In every stage the supervisor has the following choices:
Approve output and continue to next stage.
Refine / Re-run current stage with guidance feedback.
Allow the supervisor to manually edit workspace artifacts and then continue.
Quit and save current pipeline state.
The supervisor can modify the predefined prompts to request for additional features from the agents, e.g. specific Deep Learning analysis methods, define connection parameters to databases or provide additional information.
The framework consists of a deterministic workflow Orchestrator Agent that coordinates:
LLM-powered cognitive agents that analyze the dataset structure and produce executable code.
A deterministic execution runner that runs locally the code that produces the analysis results.
On this design the framework maintains data privacy. The agents and the generated scripts never upload your raw dataset to the AI models; all data processing, clustering and risk fusion operations are executed strictly locally. The model only consider metadata, schema profiles and aggregate summary statistics.
Clone or download the repository and then run
cd agentic_framework
python -m venv .venv
python -m pip install -r requirements.txt
The following will be installed
google-genai>=1.0.0
openai>=1.50.0
anthropic>=0.40.0
pandas>=2.0.0
numpy>=1.24.0
scikit-learn>=1.3.0
pypdf>=4.0.0
python-dotenv>=1.0.0
json-repair
Modify the .env file to set as an environmental variable the API key for the model that will be used.
Currently the framework supports models of Google, OpenAI and Anthropic and is extensively tested with Gemini 4 neon and hydrogen models.
Customize settings.txt to suit your setup. If the dataset is in a database server, prompt the code generation agent to generate scripts that can connect to the database or manually modify the generated code. Do not add connection settings in the settings.txt.
Provider: Gemini
Model: gemini-4-hydrogen
workspace: "../risk_analysis"
metadata: "../metadata"
dataset: "../dataset"
Then just run
.venv\Scripts\python.exe main.py
DISCLAIMER OF WARRANTY AND LIMITATION OF LIABILITY
This software is provided "as is", without warranty of any kind, express or implied,
including but not limited to the warranties of merchantability, fitness for a particular
purpose, title, and non-infringement.
In no event shall the authors, copyright holders, or contributors be liable for any
direct, indirect, incidental, special, exemplary, or consequential damages (including,
but not limited to, procurement of substitute goods or services; loss of use, data, or
profits; or business interruption) however caused and on any theory of liability, whether
in contract, strict liability, or tort (including negligence or otherwise) arising in any
way out of the use of this software, even if advised of the possibility of such damage.
* The project name is inspired by ΑΦΑΙΑ
[1] Rodis P. (2026). "Towards automated data analysis: A guided framework for LLM-based risk estimation",
arXiv:2603.04631, https://doi.org/10.48550/arXiv.2603.04631 .
A multi-agent framework that utilizes dedicated agents for guided data analysis and automated risk estimation.
pantelisrodis.blogspot.com/ Topics
Readme Apache-2.0 license Cite this repository Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
