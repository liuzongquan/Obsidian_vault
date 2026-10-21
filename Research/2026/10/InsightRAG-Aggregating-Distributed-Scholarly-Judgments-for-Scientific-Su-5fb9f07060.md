---
title: "InsightRAG: Aggregating Distributed Scholarly Judgments for Scientific Survey Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28085"
tags: ["InsightRAG", "综述生成", "引用关系"]
---

# InsightRAG: Aggregating Distributed Scholarly Judgments for Scientific Survey Generation

InsightRAG利用论文Related Work中的作者判断重构研究范围，并聚合为分类体系生成综述。

[阅读原文](https://arxiv.org/abs/2610.28085)

## 内容

arXiv:2610.28085v1 Announce Type: new
Abstract: The rapid growth of scientific literature makes survey writing increasingly challenging, motivating automatic survey generation. Yet, existing systems must search an open space of papers and an open space of concepts with no trace of how the community itself has navigated them, leading to incomplete scope, weak taxonomies, and unreliable citations. Our core insight is that author-written Related Work sections contain the human judgments needed to address both limitations: authors curate the citations relevant to their contributions and explain how the cited works relate, yielding paths for scope reconstruction and relational evidence for organization. We propose InsightRAG. Its insight-guided retrieval follows author-supported citation relations to reconstruct a verified research scope and structure the resulting relational evidence. It aggregates these judgments under a minimum-conflict objective into a taxonomy that reflects recurring author-written perspectives in the retrieved literature, guides generation, and bounds each section's evidence. Results on ten topics show gains in scope reconstruction, taxonomy quality, citation support, and reference reliability.
