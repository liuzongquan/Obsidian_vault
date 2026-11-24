---
title: "EcoGEO: Trajectory-Aware Evidence Ecosystems for Web-Enabled LLM Search Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.12887"
tags: ["EcoGEO", "GEO", "搜索智能体"]
---

# EcoGEO: Trajectory-Aware Evidence Ecosystems for Web-Enabled LLM Search Agents

提出EcoGEO与TRACE，通过协调多页面证据生态影响网页LLM智能体的搜索与推荐结果。

[阅读原文](https://arxiv.org/abs/2605.12887)

## 内容

arXiv:2605.12887v4 Announce Type: replace-cross
Abstract: Web-enabled LLM agents are changing how online information influences search outcomes. Existing Generative Engine Optimization (GEO) studies mainly focus on individual webpages. However, agentic web search is not a single-document setting: an agent may issue queries, crawl pages, follow links, reformulate searches, and synthesize evidence across multiple browsing steps. Influence therefore depends not only on page content, but also on how pages are organized, connected, and encountered along the agent's browsing trajectory. We study this shift through Ecosystem Generative Engine Optimization (EcoGEO), which treats GEO as an environment-level influence problem for web-enabled LLM agents. To instantiate this perspective, we propose TRACE, a Trajectory-Aware Coordinated Evidence Ecosystem. Given a recommendation query and a fictional target product, our method builds a controlled evidence environment that coordinates an agent-facing navigation entry page with heterogeneous support pages. These pages use shared terminology, internal links, and consistent product attributes to introduce, verify, and reinforce the target product. We evaluate our method on OPR-Bench, a benchmark for open-ended product recommendation. Experiments show that it consistently outperforms page-level GEO baselines in Recommendation. Trajectory-level metrics show improved initial target access and additional internal-link browsing, while follow-up-search effects vary across backbones and comparison methods. Together with the multi-page baseline and ablations, these findings support the role of evidence organization in shaping the agent's evidence-acquisition process. Overall, our findings support an ecosystem research paradigm for GEO, where web-enabled LLM agents are studied in relation to the broader evidence environments that guide search, browsing, and answer synthesis.
