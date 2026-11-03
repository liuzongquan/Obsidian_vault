---
title: "Delivered, Not Used: Evaluating Agent Memory at Its Point of Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01718"
tags: ["MemUse", "代理记忆", "SWE-bench"]
---

# Delivered, Not Used: Evaluating Agent Memory at Its Point of Use

提出MemUse在使用点评估代理记忆，发现8000个SWE-bench轨迹中多数投递记忆无关，解决率与无记忆基线接近。

[阅读原文](https://arxiv.org/abs/2611.01718)

## 内容

arXiv:2611.01718v1 Announce Type: new
Abstract: Task success, retrieval quality, and cost do not show whether an LLM agent used a delivered memory or what followed from that use. We introduce MemUse, which evaluates memory at its point of use in recorded trajectories: each memory delivery is compared with what the agent could already see and followed through the agent's later actions and their consequences. An agentic judge rates each delivered entry's relevance, accuracy, novelty, influence, and observed effect; programmatic checks enforce complete reading of cited evidence, and fixed rules aggregate the ratings into verdicts linked to memory histories and delivery cost. On 8,000 SWE-bench Verified episodes from three memory systems, resolve rates stay within 0.4 percentage points of a no-memory baseline, yet MemUse shows that most delivered entries were irrelevant, most relevant entries went unused, and in two systems most deliveries restated content the agent could still see. It also surfaces effects that outcomes hide: 23.2\% of episodes with beneficial memory use still failed, and 5 of 16 with harmful use still succeeded.
