---
source: "https://arxiv.org/abs/2610.22344"
hn_url: "https://news.ycombinator.com/item?id=50985351"
title: "MLExpert: Towards a Generalist Agentic Model for Autonomous ML Engineering"
article_title: "[2610.22344] MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering"
image: "https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png"
author: "teleforce"
captured_at: "2026-12-21T04:15:50Z"
capture_tool: "hn-digest"
hn_id: 50985351
score: 1
comments: 0
posted_at: "2026-12-21T03:54:16Z"
tags:
  - hacker-news
---

# MLExpert: Towards a Generalist Agentic Model for Autonomous ML Engineering

- HN: [50985351](https://news.ycombinator.com/item?id=50985351)
- Source: [arxiv.org](https://arxiv.org/abs/2610.22344)
- Score: 1
- Comments: 0
- Posted: 2026-12-21T03:54:16Z

## Translation

Title: MLExpert: Towards a Generalist Agentic Model for Autonomous ML Engineering
Article title: [2610.22344] MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering
Description: Abstract page for arXiv paper 2610.22344: MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering

Article text:
Skip to main content
Search
Submit
Donate
Log in
Search arXiv
Press Enter to search · Advanced search
Computer Science > Artificial Intelligence
[Submitted on 15 Oct 2026]
Title: MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering
Abstract: Large language models (LLMs) are expanding from assisting scientific research and engineering to autonomously developing and improving AI systems, advancing AI for AI (AI4AI) as a pathway toward recursive self-improvement (RSI). Workflow-driven machine learning engineering (MLE) systems provide a practical path toward this pursuit through complex orchestration that manages long-horizon experimentation, while recent MLE systems adopt model-directed interaction, allowing models to autonomously organize experiments and adapt optimization strategies based on execution feedback. However, feedback from each experiment reflects several preceding decisions, and a long MLE run contains many such costly experiments. Training must therefore select useful supervision from long interaction trajectories and learn from intermediate outcomes. We propose a post-training method for autonomous long-horizon MLE optimization and apply it to train MLExpert, a 35B Mixture-of-Experts agentic model. We design the Kaggle-MLE Factory to construct executable tasks and an interaction harness for model-directed experimentation. Hierarchical agentic SFT transfers general tool-use and coding capabilities to MLE through outcome-guided supervision. Windowed Interaction RL (WIRL) treats the multi-turn decisions between successive experiment results as an execution window and assigns it a shared outcome-based reward. Asynchronous collection and policy correction support policy updates before the trajectory ends. On MLE-Bench Lite, MLExpert improves the average medal rate of the base model from 37.9% to 72.7%, achieving performance comparable to larger frontier models such as Kimi-K3 and GLM-5.3. Further experiments show that MLExpert improves performance on NatureBench Lite, agent scaffold optimization, and algorithm optimization, suggesting that the learned optimization capability generalizes to other tasks.
Focus to learn more
arXiv-issued DOI via DataCite
Submission history
Bibliographic and Citation Tools
Code, Data and Media Associated with this Article
arXivLabs: experimental projects with community collaborators
arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.
Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.
Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs .

## Original Extract

Abstract page for arXiv paper 2610.22344: MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering

Skip to main content
Search
Submit
Donate
Log in
Search arXiv
Press Enter to search · Advanced search
Computer Science > Artificial Intelligence
[Submitted on 15 Oct 2026]
Title: MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering
Abstract: Large language models (LLMs) are expanding from assisting scientific research and engineering to autonomously developing and improving AI systems, advancing AI for AI (AI4AI) as a pathway toward recursive self-improvement (RSI). Workflow-driven machine learning engineering (MLE) systems provide a practical path toward this pursuit through complex orchestration that manages long-horizon experimentation, while recent MLE systems adopt model-directed interaction, allowing models to autonomously organize experiments and adapt optimization strategies based on execution feedback. However, feedback from each experiment reflects several preceding decisions, and a long MLE run contains many such costly experiments. Training must therefore select useful supervision from long interaction trajectories and learn from intermediate outcomes. We propose a post-training method for autonomous long-horizon MLE optimization and apply it to train MLExpert, a 35B Mixture-of-Experts agentic model. We design the Kaggle-MLE Factory to construct executable tasks and an interaction harness for model-directed experimentation. Hierarchical agentic SFT transfers general tool-use and coding capabilities to MLE through outcome-guided supervision. Windowed Interaction RL (WIRL) treats the multi-turn decisions between successive experiment results as an execution window and assigns it a shared outcome-based reward. Asynchronous collection and policy correction support policy updates before the trajectory ends. On MLE-Bench Lite, MLExpert improves the average medal rate of the base model from 37.9% to 72.7%, achieving performance comparable to larger frontier models such as Kimi-K3 and GLM-5.3. Further experiments show that MLExpert improves performance on NatureBench Lite, agent scaffold optimization, and algorithm optimization, suggesting that the learned optimization capability generalizes to other tasks.
Focus to learn more
arXiv-issued DOI via DataCite
Submission history
Bibliographic and Citation Tools
Code, Data and Media Associated with this Article
arXivLabs: experimental projects with community collaborators
arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.
Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.
Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs .
