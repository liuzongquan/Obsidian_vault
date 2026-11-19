---
title: "Horizontal Flow Matching for Single-Cell Spatiotemporal Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24764"
tags: ["HORIZON", "流匹配", "空间转录组"]
---

# Horizontal Flow Matching for Single-Cell Spatiotemporal Dynamics

提出水平流匹配与HORIZON模型，去除共享刚体运动干扰，从单个快照连续生成组织几何、基因表达与细胞丰度。

[阅读原文](https://arxiv.org/abs/2611.24764)

## 内容

arXiv:2611.24764v1 Announce Type: cross
Abstract: Learning the spatiotemporal dynamics of cells from spatial transcriptomics requires connecting snapshots of different cells acquired in different coordinate frames. A rotation or translation of a section can appear as cell movement and distort the inferred correspondence. We introduce horizontal flow matching, which learns changes in tissue organization, molecular state, and cell abundance up to shared rigid motion. The dynamics follow a continuity--reaction equation whose action assigns no cost to shared rigid motion, and the resulting horizontal projector removes this component from spatial prediction errors during learning and from predicted velocities during generation. An equivalent endpoint problem jointly estimates correspondence and relative pose in Wasserstein--Fisher--Rao geometry and yields analytic paths whose velocity and growth serve as regression targets. Regressing these targets recovers the horizontal dynamics under ideal population conditions. Our model, HORIZON, uses an equivariant transformer to predict velocity and growth from the current tissue, so that a tissue can be generated continuously from a single initial snapshot. On a simulated tissue observed in perturbed coordinate frames, alignment improves reconstruction and projection reduces rigid drift. On four spatial transcriptomics time courses, HORIZON reconstructs tissue geometry, gene expression, and cell abundance more accurately than existing spatial and unbalanced trajectory methods, and interpolates held-out developmental stages.
