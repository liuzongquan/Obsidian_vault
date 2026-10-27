---
title: "Intuition with Evidence: Adaptive Dual Memory for Multimodal Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33019"
tags: ["双记忆", "多模态Agent", "JSD路由"]
---

# Intuition with Evidence: Adaptive Dual Memory for Multimodal Agents

提出融合模型原生潜记忆与多索引情景记忆的双记忆框架，用JSD敏感度与置信度做无训练路由，多模态基准总体较情景记忆基线+4.67%。

[阅读原文](https://arxiv.org/abs/2610.33019)

## 内容

arXiv:2610.33019v1 Announce Type: new
Abstract: As multimodal agents engage in sustained interactions, long-term memory serves two distinct but complementary functions: fine-grained evidence recall and internalized interpretation for global understanding. Although episodic and latent memory address these demands through explicit historical records and internalized experience, neither paradigm alone can accommodate the diverse memory affinities across tasks, owing to limitations in episodic evidence coverage and integration, and in latent factual grounding. To bridge this divide, we propose a dual-memory framework, unifying a model-native latent memory as an intuitive prior with a multi-indexed episodic memory for exact evidence reconstruction via retrieval-conditioned joint alignment. At inference, the framework adaptively composes these memories through a training-free routing mechanism driven by Jensen-Shannon Divergence (JSD) sensitivity and confidence proxies for query-dependent memory affinity. Extensive evaluations across multimodal benchmarks demonstrate state-of-the-art performance, outperforming single-paradigm baselines overall (+4.67\% over vanilla Episodic), with further analysis highlighting episodic strengths in evidence-localized tasks and latent contributions to integrating dispersed information and compensating for imperfect retrieval.
