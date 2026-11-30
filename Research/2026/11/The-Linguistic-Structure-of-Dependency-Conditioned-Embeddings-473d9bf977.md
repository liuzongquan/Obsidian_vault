---
title: "The Linguistic Structure of Dependency-Conditioned Embeddings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 66
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25909"
tags: ["依存嵌入", "几何分析", "PPMI"]
---

# The Linguistic Structure of Dependency-Conditioned Embeddings

分析四种依存条件词嵌入的全局与局部几何，发现全局结构主要由上下文词性决定。

[阅读原文](https://arxiv.org/abs/2611.25909)

## 内容

arXiv:2611.25909v3 Announce Type: replace
Abstract: Dependency-based distributional models capture syntactically informed lexical similarities, but the geometric organisation of dependency-conditioned lexical representations remains underexplored. We investigate the global and local geometry of lemma-dependency relation embeddings using 4 representations trained on WikiText-103: 2 count-based PPMI configurations and 2 Skip-Gram with Negative Sampling (SGNS) configurations. At the global level, we analyse dependency-relation centroids, control for lexical identity through within-lemma centring, and examine their alignment with part-of-speech (POS) distributions. At the local level, we evaluate cross-relation geometric consistency, cross-method agreement, lexical similarity, and polysemous usages. Results show that global geometry is structured strongly by the context POS across all representations. Locally, broader lexical similarity structures are partially preserved across dependency relations, while immediate neighbourhoods vary substantially, highlighting different usages. PPMI-based representations exhibit greater cross-relation consistency than SGNS-based representations, with cross-method agreement varying by relation. These findings demonstrate that dependency-conditioned embeddings exhibit systematic global linguistic organisation alongside relation-sensitive local lexical structures, with the extent of geometric consistency varying across representation methods.
