---
title: "A Differentiable 3D Scene Graph Metric via Contextual Hellinger Triplet Geometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17705"
tags: ["Hellinger三元组", "3D场景图", "图级监督"]
---

# A Differentiable 3D Scene Graph Metric via Contextual Hellinger Triplet Geometry

提出上下文Hellinger三元组几何图级监督目标，可插入现有3D场景图预测架构。

[阅读原文](https://arxiv.org/abs/2610.17705)

## 内容

arXiv:2610.17705v1 Announce Type: new
Abstract: 3D scene graph prediction is commonly supervised with local object and predicate classification losses. Although effective for slot-wise label prediction, this formulation does not provide a graph-level semantic distance between a predicted scene graph and its ground truth: semantically mild label errors and structurally disruptive relational errors can be treated similarly, and subject-predicate-object facts are not compared as scene-level units. We propose Contextual Hellinger Triplet Geometry, a graph-level supervision objective that measures the semantic and structural discrepancy between 3D scene graphs. Our key idea is to reinterpret the conventional classifier outputs of a 3D scene graph predictor as an aligned probabilistic scene graph field, where object and predicate predictions jointly define contextual subject-predicate-object facts. This formulation yields a differentiable metric-based training objective with an efficient factorized implementation and can be applied to existing 3D scene graph prediction architectures without modifying their network design. Experiments on 3DSSG demonstrate that our supervision improves downstream graph-conditioned 3D scene generation, while ablation studies confirm the complementary roles of the proposed graph-level terms and user studies show better graph descriptiveness, relation plausibility, and structural preservation.
