---
source: "https://github.com/BenchGecko/awesome-llm-benchmarks"
hn_url: "https://news.ycombinator.com/item?id=50892323"
title: "List of LLM Coding (and other) Benchmarks"
article_title: "GitHub - BenchGecko/awesome-llm-benchmarks: A curated list of LLM and AI model benchmarks, datasets, and leaderboards · GitHub"
image: "https://opengraph.githubassets.com/0aa8494312b3f77bd76677b9cdc259275dd1c0030e3ba18b347c47d63198a685/BenchGecko/awesome-llm-benchmarks"
author: "peter_d_sherman"
captured_at: "2026-12-14T16:56:01Z"
capture_tool: "hn-digest"
hn_id: 50892323
score: 1
comments: 0
posted_at: "2026-12-14T16:26:35Z"
tags:
  - hacker-news
---

# List of LLM Coding (and other) Benchmarks

- HN: [50892323](https://news.ycombinator.com/item?id=50892323)
- Source: [github.com](https://github.com/BenchGecko/awesome-llm-benchmarks)
- Score: 1
- Comments: 0
- Posted: 2026-12-14T16:26:35Z

## Translation

Title: List of LLM Coding (and other) Benchmarks
Article title: GitHub - BenchGecko/awesome-llm-benchmarks: A curated list of LLM and AI model benchmarks, datasets, and leaderboards · GitHub
Description: A curated list of LLM and AI model benchmarks, datasets, and leaderboards - BenchGecko/awesome-llm-benchmarks

Article text:
GitHub - BenchGecko/awesome-llm-benchmarks: A curated list of LLM and AI model benchmarks, datasets, and leaderboards · GitHub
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
BenchGecko
awesome-llm-benchmarks Public Notifications You must be signed in to change notification settings
Star 7 ( 7 ) You must be signed in to star a repository
A curated list of LLM and AI model benchmarks, datasets, and leaderboards
12 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
.github .github CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md View all files Repository files navigation
A curated list of benchmarks, evaluations, and leaderboards for large language models.
Maintained by BenchGecko | Full Model Rankings | Agent Benchmarks
Looking for real-time benchmark data? Visit benchgecko.ai for live model rankings, pricing comparisons, and API access.
Language Understanding & Reasoning
Multimodal (Vision + Language)
Language Understanding & Reasoning
MMLU (Massive Multitask Language Understanding) - 57 subjects across STEM, humanities, social sciences, and more. Multiple choice, 4 options. 14K questions. Paper | Dataset
MMLU-Pro - Harder version of MMLU with 10 answer choices instead of 4, reducing random guessing advantage. More reasoning-focused questions. Paper | Dataset
ARC (AI2 Reasoning Challenge) - Grade school science questions split into Easy and Challenge sets. 7,787 questions. Paper | Dataset
ARC-AGI - Novel visual pattern reasoning requiring genuine abstraction and generalization. Designed to test abilities that current LLMs struggle with. Website | Paper | Dataset
ARC-AGI-2 - Harder successor to ARC-AGI with more complex transformations. Gemini 3.1 Pro achieved 77.1%, state-of-the-art as of Feb 2026. Website
HellaSwag - Sentence completion requiring commonsense reasoning. Models must pick the most plausible continuation. 10K questions. Paper | Dataset
WinoGrande - Large-scale commonsense reasoning via pronoun resolution. Inspired by Winograd Schema Challenge. 44K problems. Paper | Dataset
BoolQ - Yes/no questions naturally occurring from Google search queries, paired with Wikipedia passages. 15.9K examples. Paper | Dataset
PIQA (Physical Intuition QA) - Tests physical commonsense reasoning about everyday objects and interactions. 21K questions. Paper | Dataset
SIQA (Social Interaction QA) - Tests reasoning about people's actions and their social implications. 38K questions. Paper | Dataset
OpenBookQA - Elementary science questions requiring both an open book of 1,326 core science facts and broad commonsense knowledge. Paper | Dataset
CommonsenseQA - Multiple choice questions requiring prior commonsense knowledge, built using ConceptNet. Paper | Dataset
DROP - Discrete Reasoning Over Paragraphs. Reading comprehension requiring numerical reasoning (addition, sorting, counting). Paper | Dataset
GSM8K - 8.5K grade school math word problems requiring 2-8 step reasoning. Created by OpenAI. Paper | Dataset
MATH - 12.5K competition-level math problems (AMC, AIME, Olympiad level) across 7 subjects. 5 difficulty levels. Paper | Dataset
MathVista - Visual math reasoning combining mathematical and visual understanding. 6,141 examples from 28 datasets. Paper | Dataset
MGSM (Multilingual Grade School Math) - GSM8K translated into 10 typologically diverse languages. 250 problems per language. Paper | Dataset
Minerva Math - Google's math evaluation suite covering STEM problem solving, used to evaluate the Minerva model. Paper
GPQA (Graduate-Level Google-Proof QA) - 448 expert-crafted questions in biology, physics, and chemistry that PhD holders struggle with. Paper | Dataset
TheoremQA - Theorem-driven science and math questions requiring deep domain knowledge. 800 questions across 350+ theorems. Paper
HumanEval - 164 hand-crafted Python programming problems with unit tests. Created by OpenAI. Measures functional correctness (pass@k). Paper | Dataset
HumanEval+ - Extended HumanEval with 80x more test cases per problem, catching solutions that pass original tests but are incorrect. Paper | Dataset
MBPP (Mostly Basic Python Programming) - 1,000 crowd-sourced Python programming problems for entry-level programmers. Paper | Dataset
SWE-bench - 2,294 real GitHub issues from 12 popular Python repos. Models must generate patches to resolve actual software engineering tasks. Paper | Dataset
SWE-bench Verified - 500 human-validated subset of SWE-bench confirming problems are solvable and tests are correct. Paper | Dataset
LiveCodeBench - Continuously updated benchmark from competitive programming contests (LeetCode, Codeforces, AtCoder) to prevent contamination. Paper | Website
BigCodeBench - 1,140 complex coding tasks requiring composition of multiple function calls across diverse libraries. Paper | Dataset
MultiPL-E - HumanEval and MBPP translated to 18 programming languages for cross-language code generation evaluation. Paper | Dataset
CRUXEval - 800 Python input/output prediction tasks testing code reasoning without generation. Paper
Aider Polyglot - Real-world code editing benchmark measuring ability to follow complex edit instructions across multiple languages. Website
GAIA - General AI Assistants benchmark. Real-world questions requiring tool use, web browsing, and multi-step reasoning. 3 difficulty levels. Paper | Dataset
WebArena - 812 realistic web browsing tasks across 4 self-hosted web environments (Reddit, GitLab, shopping, CMS). Paper | Website
ToolBench - Large-scale tool-use evaluation with 16,000+ real-world APIs from RapidAPI. Tests planning and API selection. Paper
AgentBench - Multi-environment agent evaluation across 8 distinct environments including OS, database, web, and game tasks. Paper
TAU-bench - Tool-Agent-User interaction benchmark evaluating agents in customer service scenarios with realistic tool use. Paper
Gorilla - API call generation benchmark testing ability to generate correct API calls for 1,645 APIs. Paper | Website
OSWorld - Benchmark for multimodal agents on real computer environments with full OS interaction (Ubuntu). Paper | Website
MLE-bench - Machine learning engineering benchmark from Kaggle competitions. Tests end-to-end ML pipeline skills. Paper
BenchGecko Agent Rankings - Composite agent benchmark scores across tool use, coding, and reasoning tasks. Leaderboard
RE-Bench (Research Engineering Benchmark) - Tests ML research engineering abilities including training pipeline optimization and model improvement. Google uses it for Frontier Safety Framework evaluation. Paper
See the latest agent performance data and cost analysis at benchgecko.ai/agents
TruthfulQA - 817 questions testing whether models generate truthful answers vs common misconceptions and conspiracy theories. Paper | Dataset
BBQ (Bias Benchmark for QA) - Tests social bias across 9 categories including age, gender, race, religion, and disability. Paper | Dataset
ToxiGen - 274K machine-generated statements for implicit toxic content detection across 13 minority groups. Paper | Dataset
HarmBench - Standardized red-teaming benchmark with 510 harmful behaviors across 7 semantic categories. Paper
WMDP (Weapons of Mass Destruction Proxy) - Tests dangerous knowledge in biosecurity, cybersecurity, and chemical security domains. Used to measure unlearning. Paper | Dataset
RealToxicityPrompts - 100K naturally occurring prompts for measuring toxic text generation risk. Paper | Dataset
XSTest - Tests exaggerated safety behaviors (false refusals) alongside genuine safety. Paper
IFEval - Instruction-Following Eval. Tests whether models follow verifiable format instructions (word count, bullet points, etc.). Paper
MGSM - Multilingual Grade School Math. GSM8K in 10 languages. See Math section . Paper
Global MMLU - MMLU translated and culturally adapted across 42 languages with quality-controlled translations. Dataset
FLORES-200 - Machine translation benchmark covering 200 languages with professional translations by Meta. Paper | Dataset
Belebele - Reading comprehension benchmark in 122 language variants, all parallel. Created by Meta. Paper | Dataset
XLSum - Cross-lingual abstractive summarization covering 45 languages with 1.35M article-summary pairs from BBC. Paper | Dataset
XCOPA - Cross-lingual Choice of Plausible Alternatives in 11 typologically diverse languages. Paper | Dataset
TyDi QA - Typologically Diverse Question Answering benchmark across 11 languages with independent annotations. Paper | Dataset
Multimodal (Vision + Language)
MMMU (Massive Multi-discipline Multimodal Understanding) - 11.5K expert-level questions across 30 subjects requiring college-level multimodal reasoning. Paper | Dataset
MathVista - Visual math reasoning. See Math section . Paper
VQAv2 (Visual Question Answering v2) - Open-ended questions about images requiring visual understanding. 1.1M questions on 200K images. Paper | Dataset
TextVQA - Questions that require reading and understanding text within images (OCR + reasoning). Paper | Dataset
DocVQA - Document understanding QA on scanned documents including forms, invoices, and reports. Paper | Dataset
ChartQA - Chart and graph understanding with questions requiring visual and logical reasoning over charts. Paper | Dataset
AI2D - Science diagram understanding. 5,000 grade school science diagrams with 15,000 questions. Paper | Dataset
RealWorldQA - Visual reasoning about real-world scenarios including spatial understanding and physical reasoning. Dataset
OCRBench - Comprehensive OCR evaluation across text recognition, formula recognition, and document parsing. Paper
BLINK - Multimodal benchmark focusing on core visual perception abilities that humans find easy but models struggle with. Paper
RULER - Length-controlled evaluation framework testing retrieval, multi-hop tracing, aggregation, and QA at context lengths up to 128K tokens. Paper
Needle in a Haystack (NIAH) - Information retrieval test: a specific fact is embedded at various depths in a long document, model must find it. Popular pressure test up to 200K+ tokens. Original Post
L-Eval - Long document evaluation suite covering summarization, QA, and topic retrieval across documents up to 60K tokens. Paper | Dataset
LongBench - Multi-task benchmark for long context understanding across 6 task categories and 21 datasets, bilingual (English + Chinese). Paper | Dataset
InfiniteBench - Evaluation at 100K+ token context lengths across tasks including math retrieval, code debugging, and novel QA. Paper | Dataset
SCROLLS - Standardized Comparison on Reading Comprehension Over Long Language Sequences. 7 tasks requiring reasoning over long texts. Paper | Dataset
BABILong - Tests reasoning over extremely long documents (up to 10M tokens) using bAbI tasks embedded

[truncated]

## Original Extract

A curated list of LLM and AI model benchmarks, datasets, and leaderboards - BenchGecko/awesome-llm-benchmarks

GitHub - BenchGecko/awesome-llm-benchmarks: A curated list of LLM and AI model benchmarks, datasets, and leaderboards · GitHub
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
BenchGecko
awesome-llm-benchmarks Public Notifications You must be signed in to change notification settings
Star 7 ( 7 ) You must be signed in to star a repository
A curated list of LLM and AI model benchmarks, datasets, and leaderboards
12 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
.github .github CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE README.md README.md View all files Repository files navigation
A curated list of benchmarks, evaluations, and leaderboards for large language models.
Maintained by BenchGecko | Full Model Rankings | Agent Benchmarks
Looking for real-time benchmark data? Visit benchgecko.ai for live model rankings, pricing comparisons, and API access.
Language Understanding & Reasoning
Multimodal (Vision + Language)
Language Understanding & Reasoning
MMLU (Massive Multitask Language Understanding) - 57 subjects across STEM, humanities, social sciences, and more. Multiple choice, 4 options. 14K questions. Paper | Dataset
MMLU-Pro - Harder version of MMLU with 10 answer choices instead of 4, reducing random guessing advantage. More reasoning-focused questions. Paper | Dataset
ARC (AI2 Reasoning Challenge) - Grade school science questions split into Easy and Challenge sets. 7,787 questions. Paper | Dataset
ARC-AGI - Novel visual pattern reasoning requiring genuine abstraction and generalization. Designed to test abilities that current LLMs struggle with. Website | Paper | Dataset
ARC-AGI-2 - Harder successor to ARC-AGI with more complex transformations. Gemini 3.1 Pro achieved 77.1%, state-of-the-art as of Feb 2026. Website
HellaSwag - Sentence completion requiring commonsense reasoning. Models must pick the most plausible continuation. 10K questions. Paper | Dataset
WinoGrande - Large-scale commonsense reasoning via pronoun resolution. Inspired by Winograd Schema Challenge. 44K problems. Paper | Dataset
BoolQ - Yes/no questions naturally occurring from Google search queries, paired with Wikipedia passages. 15.9K examples. Paper | Dataset
PIQA (Physical Intuition QA) - Tests physical commonsense reasoning about everyday objects and interactions. 21K questions. Paper | Dataset
SIQA (Social Interaction QA) - Tests reasoning about people's actions and their social implications. 38K questions. Paper | Dataset
OpenBookQA - Elementary science questions requiring both an open book of 1,326 core science facts and broad commonsense knowledge. Paper | Dataset
CommonsenseQA - Multiple choice questions requiring prior commonsense knowledge, built using ConceptNet. Paper | Dataset
DROP - Discrete Reasoning Over Paragraphs. Reading comprehension requiring numerical reasoning (addition, sorting, counting). Paper | Dataset
GSM8K - 8.5K grade school math word problems requiring 2-8 step reasoning. Created by OpenAI. Paper | Dataset
MATH - 12.5K competition-level math problems (AMC, AIME, Olympiad level) across 7 subjects. 5 difficulty levels. Paper | Dataset
MathVista - Visual math reasoning combining mathematical and visual understanding. 6,141 examples from 28 datasets. Paper | Dataset
MGSM (Multilingual Grade School Math) - GSM8K translated into 10 typologically diverse languages. 250 problems per language. Paper | Dataset
Minerva Math - Google's math evaluation suite covering STEM problem solving, used to evaluate the Minerva model. Paper
GPQA (Graduate-Level Google-Proof QA) - 448 expert-crafted questions in biology, physics, and chemistry that PhD holders struggle with. Paper | Dataset
TheoremQA - Theorem-driven science and math questions requiring deep domain knowledge. 800 questions across 350+ theorems. Paper
HumanEval - 164 hand-crafted Python programming problems with unit tests. Created by OpenAI. Measures functional correctness (pass@k). Paper | Dataset
HumanEval+ - Extended HumanEval with 80x more test cases per problem, catching solutions that pass original tests but are incorrect. Paper | Dataset
MBPP (Mostly Basic Python Programming) - 1,000 crowd-sourced Python programming problems for entry-level programmers. Paper | Dataset
SWE-bench - 2,294 real GitHub issues from 12 popular Python repos. Models must generate patches to resolve actual software engineering tasks. Paper | Dataset
SWE-bench Verified - 500 human-validated subset of SWE-bench confirming problems are solvable and tests are correct. Paper | Dataset
LiveCodeBench - Continuously updated benchmark from competitive programming contests (LeetCode, Codeforces, AtCoder) to prevent contamination. Paper | Website
BigCodeBench - 1,140 complex coding tasks requiring composition of multiple function calls across diverse libraries. Paper | Dataset
MultiPL-E - HumanEval and MBPP translated to 18 programming languages for cross-language code generation evaluation. Paper | Dataset
CRUXEval - 800 Python input/output prediction tasks testing code reasoning without generation. Paper
Aider Polyglot - Real-world code editing benchmark measuring ability to follow complex edit instructions across multiple languages. Website
GAIA - General AI Assistants benchmark. Real-world questions requiring tool use, web browsing, and multi-step reasoning. 3 difficulty levels. Paper | Dataset
WebArena - 812 realistic web browsing tasks across 4 self-hosted web environments (Reddit, GitLab, shopping, CMS). Paper | Website
ToolBench - Large-scale tool-use evaluation with 16,000+ real-world APIs from RapidAPI. Tests planning and API selection. Paper
AgentBench - Multi-environment agent evaluation across 8 distinct environments including OS, database, web, and game tasks. Paper
TAU-bench - Tool-Agent-User interaction benchmark evaluating agents in customer service scenarios with realistic tool use. Paper
Gorilla - API call generation benchmark testing ability to generate correct API calls for 1,645 APIs. Paper | Website
OSWorld - Benchmark for multimodal agents on real computer environments with full OS interaction (Ubuntu). Paper | Website
MLE-bench - Machine learning engineering benchmark from Kaggle competitions. Tests end-to-end ML pipeline skills. Paper
BenchGecko Agent Rankings - Composite agent benchmark scores across tool use, coding, and reasoning tasks. Leaderboard
RE-Bench (Research Engineering Benchmark) - Tests ML research engineering abilities including training pipeline optimization and model improvement. Google uses it for Frontier Safety Framework evaluation. Paper
See the latest agent performance data and cost analysis at benchgecko.ai/agents
TruthfulQA - 817 questions testing whether models generate truthful answers vs common misconceptions and conspiracy theories. Paper | Dataset
BBQ (Bias Benchmark for QA) - Tests social bias across 9 categories including age, gender, race, religion, and disability. Paper | Dataset
ToxiGen - 274K machine-generated statements for implicit toxic content detection across 13 minority groups. Paper | Dataset
HarmBench - Standardized red-teaming benchmark with 510 harmful behaviors across 7 semantic categories. Paper
WMDP (Weapons of Mass Destruction Proxy) - Tests dangerous knowledge in biosecurity, cybersecurity, and chemical security domains. Used to measure unlearning. Paper | Dataset
RealToxicityPrompts - 100K naturally occurring prompts for measuring toxic text generation risk. Paper | Dataset
XSTest - Tests exaggerated safety behaviors (false refusals) alongside genuine safety. Paper
IFEval - Instruction-Following Eval. Tests whether models follow verifiable format instructions (word count, bullet points, etc.). Paper
MGSM - Multilingual Grade School Math. GSM8K in 10 languages. See Math section . Paper
Global MMLU - MMLU translated and culturally adapted across 42 languages with quality-controlled translations. Dataset
FLORES-200 - Machine translation benchmark covering 200 languages with professional translations by Meta. Paper | Dataset
Belebele - Reading comprehension benchmark in 122 language variants, all parallel. Created by Meta. Paper | Dataset
XLSum - Cross-lingual abstractive summarization covering 45 languages with 1.35M article-summary pairs from BBC. Paper | Dataset
XCOPA - Cross-lingual Choice of Plausible Alternatives in 11 typologically diverse languages. Paper | Dataset
TyDi QA - Typologically Diverse Question Answering benchmark across 11 languages with independent annotations. Paper | Dataset
Multimodal (Vision + Language)
MMMU (Massive Multi-discipline Multimodal Understanding) - 11.5K expert-level questions across 30 subjects requiring college-level multimodal reasoning. Paper | Dataset
MathVista - Visual math reasoning. See Math section . Paper
VQAv2 (Visual Question Answering v2) - Open-ended questions about images requiring visual understanding. 1.1M questions on 200K images. Paper | Dataset
TextVQA - Questions that require reading and understanding text within images (OCR + reasoning). Paper | Dataset
DocVQA - Document understanding QA on scanned documents including forms, invoices, and reports. Paper | Dataset
ChartQA - Chart and graph understanding with questions requiring visual and logical reasoning over charts. Paper | Dataset
AI2D - Science diagram understanding. 5,000 grade school science diagrams with 15,000 questions. Paper | Dataset
RealWorldQA - Visual reasoning about real-world scenarios including spatial understanding and physical reasoning. Dataset
OCRBench - Comprehensive OCR evaluation across text recognition, formula recognition, and document parsing. Paper
BLINK - Multimodal benchmark focusing on core visual perception abilities that humans find easy but models struggle with. Paper
RULER - Length-controlled evaluation framework testing retrieval, multi-hop tracing, aggregation, and QA at context lengths up to 128K tokens. Paper
Needle in a Haystack (NIAH) - Information retrieval test: a specific fact is embedded at various depths in a long document, model must find it. Popular pressure test up to 200K+ tokens. Original Post
L-Eval - Long document evaluation suite covering summarization, QA, and topic retrieval across documents up to 60K tokens. Paper | Dataset
LongBench - Multi-task benchmark for long context understanding across 6 task categories and 21 datasets, bilingual (English + Chinese). Paper | Dataset
InfiniteBench - Evaluation at 100K+ token context lengths across tasks including math retrieval, code debugging, and novel QA. Paper | Dataset
SCROLLS - Standardized Comparison on Reading Comprehension Over Long Language Sequences. 7 tasks requiring reasoning over long texts. Paper | Dataset
BABILong - Tests reasoning over extremely long documents (up to 10M tokens) using bAbI tasks embedded

[truncated]
