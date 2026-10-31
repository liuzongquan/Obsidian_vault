---
title: "Efficient Learning of Mechanism Designs and Compositionality"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40005"
tags: ["Assur-KB", "机构设计", "组合性"]
---

# Efficient Learning of Mechanism Designs and Compositionality

研究将可复用约束子装配暴露给模型，Assur-KB表示在50-10000机构预算下样本效率提高1.8倍。

[阅读原文](https://arxiv.org/abs/2610.40005)

## 内容

arXiv:2610.40005v1 Announce Type: new
Abstract: Learning mechanism behaviour requires a representation of how connected parts jointly constrain motion. We study whether exposing reusable constraint subassemblies improves prediction from limited data. Assur-KB represents planar mechanisms through irreducible modules, boundary interfaces, and solve dependencies while retaining source geometry. Our theoretical results characterize transfer through module interfaces and establish physical limits arising from missing interface information and accumulated sensitivity. To test the representation claim directly, the experimental design compares matched mechanism-curve pairs across training budgets within the same multilayer-perceptron family. This controlled comparison establishes the utility of the complete representation in the evaluated learning setting. Assur-derived features provide a geometric-mean $1.8\times$ advantage in sample efficiency over flattened adjacency and position inputs across budgets of 50-10,000 mechanisms. Separate experiments establish invariance under tested joint relabelings, higher valid-generation rates under dyadic composition, and a coarser structural index over 10.02 million mechanisms. In summary, the theory and experiments identify how physical constraint structure supports limited-data prediction and which interface conditions govern compositional reuse.
