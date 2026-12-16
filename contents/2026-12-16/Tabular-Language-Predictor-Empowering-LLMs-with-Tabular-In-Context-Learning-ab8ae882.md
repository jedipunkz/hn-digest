---
source: "https://arxiv.org/abs/2612.11190"
hn_url: "https://news.ycombinator.com/item?id=50927901"
title: "Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning"
article_title: "[2612.11190] Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning"
image: "https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png"
author: "tablecurious"
captured_at: "2026-12-16T23:48:02Z"
capture_tool: "hn-digest"
hn_id: 50927901
score: 1
comments: 0
posted_at: "2026-12-16T23:36:20Z"
tags:
  - hacker-news
---

# Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning

- HN: [50927901](https://news.ycombinator.com/item?id=50927901)
- Source: [arxiv.org](https://arxiv.org/abs/2612.11190)
- Score: 1
- Comments: 0
- Posted: 2026-12-16T23:36:20Z

## Translation

Title: Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning
Article title: [2612.11190] Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning
Description: Abstract page for arXiv paper 2612.11190: Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning

Article text:
Skip to main content
Search
Submit
Donate
Log in
Search arXiv
Press Enter to search · Advanced search
Computer Science > Artificial Intelligence
[Submitted on 7 Dec 2026]
Title: Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning
Abstract: Prediction on tabular data is seldom restricted to the table alone. Often it is domain specific information, such as expert domain knowledge, table, column, and task description, that provides valuable signal and complements the tabular data. However, existing models either rely solely on identifying statistical patterns in the data or attempt to combine the external information with the table by serializing its rows into text. Here we introduce Tabular-Language Predictor (TLP), a novel multimodal model that combines the statistical understanding from native tabular data with reasoning over external textual information. TLP uses a tabular encoder to generate query row embeddings, projects them into the LLM input space, and conditions them on external textual information for making predictions. We develop a synthetic alignment recipe for end-end training of TLP by pairing synthetic tables with textual descriptions and labeling rules. In an evaluation on 31 classification tasks, TLP consistently reduces error relative to both its tabular encoder and language/decision model components, outperforming them on context sizes ranging from 2 to 8,192 rows. At binary classification with smaller context sizes (under 32 context rows) TLP offers a 10-20% relative AUROC lift compared to the LLM- or TFM-based approach, with individual tasks seeing over 50% lift. Finally, we demonstrate a collection of novel model capabilities that existing TFMs do not exhibit, such as prediction on unseen classes and utilizing query-specific textual information. Overall, this work points to an exciting path forward for tabular prediction by combining statistical patterns in structured data with semantic understanding, world knowledge, and domain-specific information.
Focus to learn more
arXiv-issued DOI via DataCite (pending registration)
Submission history
Bibliographic and Citation Tools
Code, Data and Media Associated with this Article
arXivLabs: experimental projects with community collaborators
arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.
Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.
Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs .

## Original Extract

Abstract page for arXiv paper 2612.11190: Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning

Skip to main content
Search
Submit
Donate
Log in
Search arXiv
Press Enter to search · Advanced search
Computer Science > Artificial Intelligence
[Submitted on 7 Dec 2026]
Title: Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning
Abstract: Prediction on tabular data is seldom restricted to the table alone. Often it is domain specific information, such as expert domain knowledge, table, column, and task description, that provides valuable signal and complements the tabular data. However, existing models either rely solely on identifying statistical patterns in the data or attempt to combine the external information with the table by serializing its rows into text. Here we introduce Tabular-Language Predictor (TLP), a novel multimodal model that combines the statistical understanding from native tabular data with reasoning over external textual information. TLP uses a tabular encoder to generate query row embeddings, projects them into the LLM input space, and conditions them on external textual information for making predictions. We develop a synthetic alignment recipe for end-end training of TLP by pairing synthetic tables with textual descriptions and labeling rules. In an evaluation on 31 classification tasks, TLP consistently reduces error relative to both its tabular encoder and language/decision model components, outperforming them on context sizes ranging from 2 to 8,192 rows. At binary classification with smaller context sizes (under 32 context rows) TLP offers a 10-20% relative AUROC lift compared to the LLM- or TFM-based approach, with individual tasks seeing over 50% lift. Finally, we demonstrate a collection of novel model capabilities that existing TFMs do not exhibit, such as prediction on unseen classes and utilizing query-specific textual information. Overall, this work points to an exciting path forward for tabular prediction by combining statistical patterns in structured data with semantic understanding, world knowledge, and domain-specific information.
Focus to learn more
arXiv-issued DOI via DataCite (pending registration)
Submission history
Bibliographic and Citation Tools
Code, Data and Media Associated with this Article
arXivLabs: experimental projects with community collaborators
arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.
Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.
Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs .
