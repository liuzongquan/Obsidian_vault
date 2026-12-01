---
title: "ConceptBasis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41772"
tags: ["ConceptBasis", "概念方向", "线性表示"]
---

# ConceptBasis

构建概念字典与联合岭回归估计偏概念方向，重叠度由0.124降至0.057，组合检索Recall@5提升。

[阅读原文](https://arxiv.org/abs/2611.41772)

## 内容

arXiv:2611.41772v1 Announce Type: cross
Abstract: The linear representation hypothesis proposes that semantic concepts are encoded as directions in a model's embedding space. Directions estimated with linear probes or differences between group means already support useful concept readout, steering, and debiasing. However, directions that work individually need not form a separable, additive coordinate system. Such a coordinate system would make output embeddings natively interpretable and enable more precise test-time interventions. Group-mean-derived directions can be confounded by co-occurring concepts, while directions estimated after controlling for those co-occurrences can still overlap geometrically. We introduce ConceptBasis, which constructs a fixed concept dictionary and dense label matrix, uses joint ridge regression to estimate partial concept effects, and trains lightweight image and text adapters to reduce the remaining overlap while retaining contrastive retrieval. We evaluate direction overlap and class-disjoint compositional retrieval on the THINGS object dataset. Compared with orthogonality training on group-mean-derived directions, ConceptBasis reduces root-mean-square (RMS) overlap from .124 to .057 and raises ten-attribute compositional Recall@5 from .620 to .728, while bidirectional image-text Recall@5 remains virtually unchanged.
