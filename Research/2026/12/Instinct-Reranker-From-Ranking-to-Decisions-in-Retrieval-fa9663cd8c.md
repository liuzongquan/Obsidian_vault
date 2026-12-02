---
title: "Instinct-Reranker: From Ranking to Decisions in Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00868"
tags: ["Instinct-Reranker", "检索决策", "0.8B-4B"]
---

# Instinct-Reranker: From Ranking to Decisions in Retrieval

发布0.8B/2B/4B的Instinct-Reranker，单次前向输出P(yes)兼顾排序与保留决策，4B在答案触发等任务上匹配或超过前沿决策模型。

[阅读原文](https://arxiv.org/abs/2612.00868)

## 内容

arXiv:2612.00868v1 Announce Type: new
Abstract: Retrieval systems and agents use reranker scores not only to order candidates but as decisions: which documents to keep, and whether any is relevant. Current models trade one use for the other: rerankers order well but decide poorly at one threshold, and a dedicated decision model decides well but ranks worse. Instinct-Reranker (0.8B, 2B, and 4B) judges each candidate on its own under a task instruction and returns $P(\text{yes})$ in one forward pass, trained so that its score level stays stable across retrains. As rankers, our models match or outperform open rerankers of their size on most of nine benchmark families. As decision models, our 4B model outperforms open rerankers and matches or outperforms frontier decision models on tasks such as answer triggering, budget constraints, and decisions across broad retrieval tasks, while ranking at least as well. We release all three models on Hugging Face.
