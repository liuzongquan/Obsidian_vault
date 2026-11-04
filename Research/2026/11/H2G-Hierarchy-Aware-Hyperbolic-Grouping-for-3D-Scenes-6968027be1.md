---
title: "H2G: Hierarchy-Aware Hyperbolic Grouping for 3D Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11967"
tags: ["H2G", "双曲表示", "3D层次分组"]
---

# H2G: Hierarchy-Aware Hyperbolic Grouping for 3D Scenes

提出双曲亲和场H2G，将2D基础模型线索蒸馏为层次化3D分组特征。

[阅读原文](https://arxiv.org/abs/2605.11967)

## 内容

arXiv:2605.11967v2 Announce Type: replace
Abstract: Hierarchical 3D grouping aims to recover scene groups across multiple granularities, from fine object parts to complete objects, without relying on semantic labels or a fixed vocabulary. The main challenge is to transform 2D foundation-model cues into coherent hierarchy supervision and embed that hierarchy in a 3D representation. We propose H2G, a hyperbolic affinity field for hierarchical 3D grouping. Our method derives semantically organized tree supervision by interpreting foundation-model affinities through Dasgupta's objective for similarity-based hierarchical clustering. This supervision is distilled into a single Lorentz hyperbolic feature field, whose geometry is well suited for tree-like branching structures. A hierarchy-aware objective aligns the field with fine-level assignments, coarse object structure, compact feature clusters, and LCA (Lowest Common Ancestor) ordering. This formulation represents multiple grouping levels in one feature space, enabling semantic hierarchical grouping grounded in 2D foundation-model knowledge. Code is available at https://github.com/Rhqo/H2G.
