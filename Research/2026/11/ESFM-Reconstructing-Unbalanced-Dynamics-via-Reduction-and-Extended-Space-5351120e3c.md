---
title: "ESFM: Reconstructing Unbalanced Dynamics via Reduction and Extended-Space Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36810"
tags: ["ESFM", "流匹配", "不平衡动力学"]
---

# ESFM: Reconstructing Unbalanced Dynamics via Reduction and Extended-Space Flow Matching

提出扩展空间流匹配ESFM，将不平衡动力学转为保守运输并还原状态与丰度变化。

[阅读原文](https://arxiv.org/abs/2611.36810)

## 内容

arXiv:2611.36810v1 Announce Type: cross
Abstract: Biological population dynamics are often unbalanced, involving simultaneous changes in cellular states and population abundance. Existing unbalanced flow-matching methods typically rely on cone geometry-based loss formulations. While mathematically consistent, these formulations often induce biologically unfavorable state evolutions. We propose Extended Space Flow Matching (ESFM), which lifts unbalanced dynamics into conservative transport in an extended space of state and log mass. This jointly models state transitions and abundance changes as a single conservative process, enabling prescribed conditional paths to be integrated with compatible endpoint couplings and simulation-free flow matching objectives. For linear interpolation of state and log mass, ESFM admits an analytical reduction to a tractable optimal transport formulation. On synthetic and real single-cell snapshot datasets, ESFM accurately predicts both state and abundance dynamics. Extended space formulations thus offer a flexible, biologically preferred framework for unbalanced flow matching.
