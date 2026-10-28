---
title: "Role-Augmented Intent-Driven Generative Search Engine Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.11158"
tags: ["G-SEO", "检索意图", "内容改写"]
---

# Role-Augmented Intent-Driven Generative Search Engine Optimization

提出无需目标查询的角色增强意图驱动生成式搜索优化方法RAID，客观总体RIS提升3.00%。

[阅读原文](https://arxiv.org/abs/2508.11158)

## 内容

arXiv:2508.11158v3 Announce Type: replace-cross
Abstract: Generative search engines (GSEs), which combine large language models (LLMs) with retrieval-augmented generation (RAG), are reshaping how users access Web information and making source visibility and influence in generated responses new optimization objectives. Existing generative search engine optimization (G-SEO) methods seek to improve content visibility, but many rely on direct access to target queries or GSE feedback elicited by those queries. However, Web content is typically optimized and published before future user queries are known, making G-SEO without access to target queries or their associated feedback an important yet underexplored problem. To address this, we propose RAID, a Role-Augmented Intent-Driven G-SEO method that operates without access to target queries or query-dependent GSE feedback. RAID infers a primary retrieval intent from source content, refines it through 4W multi-role deep reflection on prospective searchers' information needs, and uses both the primary and refined intents to jointly plan and rewrite source content. We further extend GEO-BENCH with diverse topic-related query variants, using both the original queries and their variants exclusively for evaluation to assess generalization to queries unseen during optimization. Across 100 samples and 500 evaluation queries, RAID achieves Relative Improvement Scores (RIS) of 3.00\% for Objective Overall and 1.32\% for Subjective Average, exceeding the best corresponding results among the nine predefined GEO rewriting strategies by 1.31 and 0.74 percentage points, respectively. With an optimization considered effective when $\mathrm{RIS}>0$, its effective optimization rates for Objective Overall and Subjective Average average 58.0\%, exceeding the highest corresponding average among the predefined strategies by 4.5 percentage points.
