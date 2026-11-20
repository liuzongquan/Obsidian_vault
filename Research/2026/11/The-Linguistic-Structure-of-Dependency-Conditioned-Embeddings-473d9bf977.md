---
title: "The Linguistic Structure of Dependency-Conditioned Embeddings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25909"
tags: ["依存嵌入", "几何分析", "PPMI"]
---

# The Linguistic Structure of Dependency-Conditioned Embeddings

比较PPMI与SGNS的依存条件词向量几何结构，发现全局受词性主导、局部邻域差异显著。

[阅读原文](https://arxiv.org/abs/2611.25909)

## 内容

arXiv:2611.25909v1 Announce Type: new
Abstract: Dependency-based distributional models capture syntactically informed lexical similarities, but the geometric organisation of dependency-conditioned lexical representations remains underexplored. We investigate the global and local geometry of lemma-dependency relation embeddings using four representations trained on WikiText-103: two count-based PPMI configurations and two Skip-Gram with Negative Sampling (SGNS) configurations. At the global level, we analyse dependency-relation centroids, control for lexical identity through within-lemma centring, and examine their alignment with part-of-speech (POS) distributions. At the local level, we evaluate cross-relation geometric consistency, cross-method agreement, lexical similarity, and polysemous usages. Results show that global geometry is structured strongly by context POS across all representations. Locally, broader lexical similarity structures are partially preserved across dependency relations, while immediate neighbourhoods vary substantially, highlighting different usages. PPMI-based representations exhibit greater cross-relation consistency than SGNS-based representations, with cross-method agreement varying by relation. These findings reveal systematic linguistic organisation at multiple geometric scales and its sensitivity to representation choices.
