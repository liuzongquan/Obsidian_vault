---
title: "PersonaFactor: Preference Factors with Dynamic Selection for LLM Personalization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16372"
tags: ["PersonaFactor", "个性化", "偏好因子"]
---

# PersonaFactor: Preference Factors with Dynamic Selection for LLM Personalization

提出PersonaFactors框架，从用户交互中蒸馏13类可复现偏好因子并动态选择，在四个个性化基准全部指标最优。

[阅读原文](https://arxiv.org/abs/2610.16372)

## 内容

arXiv:2610.16372v2 Announce Type: replace
Abstract: Although users may express different personalization needs across tasks, these task-specific behaviors can reflect shared underlying preference mechanisms. Existing LLM personalization methods often focus on surface-level interactions or undifferentiated histories, overlooking the shared mechanisms underlying these behaviors. We introduce PersonaFactors, a framework that distills reusable and interpretable personalization factors from heterogeneous user interactions. We construct a library of thirteen PersonaFactors by extracting evidence-grounded rationales and clustering recurring patterns across tasks, and develop a dynamic factor-guided generation framework that selects factors relevant to each user's history and current request. Across four personalization benchmarks and four backbone models, Dynamic PersonaFactor achieves the best score on every reported metric. Representation analyses further show that PersonaFactors and user history induce partially overlapping low-dimensional representations, and that their joint use yields complementary shifts. Taken together, these findings suggest that factor-based and history-based personalization can mutually reinforce each other.
