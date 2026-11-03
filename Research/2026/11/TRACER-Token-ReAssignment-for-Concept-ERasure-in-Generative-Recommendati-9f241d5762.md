---
title: "TRACER: Token ReAssignment for Concept ERasure in Generative Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.07688"
tags: ["TRACER", "概念遗忘", "生成式推荐"]
---

# TRACER: Token ReAssignment for Concept ERasure in Generative Recommendation

通过重分配概念相关物品的语义ID实现概念遗忘，比现有遗忘基线更好保留推荐效用。

[阅读原文](https://arxiv.org/abs/2606.07688)

## 内容

arXiv:2606.07688v2 Announce Type: replace-cross
Abstract: Generative recommendation formulates next-item prediction as autoregressive generation over semantic ID (SID) sequences derived from users' historical interactions, making modern recommender systems structurally similar to large language models (LLMs). As privacy and safety concerns grow, these systems increasingly require concept unlearning to remove sensitive or harmful concepts associated with items. However, existing LLM unlearning methods cannot be directly applied to generative recommendation. Unlike word tokens with explicit semantics, SIDs are abstract identifiers that are often shared by both forget and retain items, leading to severe conflicts between concept removal and recommendation utility preservation.
To address this challenge, we propose TRACER, an end-to-end concept unlearning framework based on token reassignment. Rather than directly suppressing shared SIDs, TRACER reassigns concept-related items to alternative tokens that better facilitate forgetting while minimizing side effects on retained items. We further introduce a coherence regularizer to preserve semantic consistency among retain items during unlearning. Experiments on real-world recommendation datasets demonstrate that TRACER effectively removes target concepts while substantially better preserving recommendation utility than existing unlearning baselines.
