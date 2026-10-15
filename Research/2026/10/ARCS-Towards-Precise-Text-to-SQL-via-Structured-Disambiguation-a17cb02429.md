---
title: "ARCS: Towards Precise Text-to-SQL via Structured Disambiguation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.09396"
tags: ["ARCS", "Text-to-SQL", "歧义消解"]
---

# ARCS: Towards Precise Text-to-SQL via Structured Disambiguation

提出结构化消歧范式并构建ARCS基准，覆盖真实数据库上自然出现的歧义及完整标注，gpt-6-sol端到端执行准确率仅51%，开源模型不超27%。

[阅读原文](https://arxiv.org/abs/2610.09396)

## 内容

arXiv:2610.09396v2 Announce Type: replace
Abstract: As text-to-SQL systems move beyond demonstrations toward real-world deployment, ambiguity in user questions becomes a primary source of errors. Such ambiguities are often subtle, domain- or data-specific, and can silently cause system outputs to deviate from the user's true intent. Ambiguity is traditionally addressed through conversational clarification, which is often inefficient, cognitively demanding, and poorly aligned with real-world user workflows. We propose structured disambiguation, a new paradigm in which ambiguity is resolved through explicit, constrained interactions rather than free-form dialogue. We construct ARCS (Ambiguity Resolution Corpus for SQL), the first text-to-SQL benchmark featuring naturally occurring, unconstrained ambiguities over real-world databases, with complete annotations of all valid ambiguity points, interpretations, and SQL queries. Experimental results show that text-to-SQL remains challenging in the presence of ambiguity: gpt-6-sol achieves only 51% end-to-end execution accuracy, and no open-source model exceeds 27%.
