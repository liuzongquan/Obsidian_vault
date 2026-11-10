---
title: "HSGNav: Hypothesis Scene Graphs for Multi-Scale Lifelong Navigation under Object Relocation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10547"
tags: ["HSGNav", "场景图", "终身导航"]
---

# HSGNav: Hypothesis Scene Graphs for Multi-Scale Lifelong Navigation under Object Relocation

提出假设场景图HSG与HSGNav，分离持久家具与可修正表面物体假设，并发布FAROS-Bench。

[阅读原文](https://arxiv.org/abs/2611.10547)

## 内容

arXiv:2611.10547v1 Announce Type: cross
Abstract: In real homes, assistive robots must repeatedly locate targets from large furniture to tiny tabletop items, as people move objects between household surfaces. Uniformly instantiating detections at different scales as 3D objects can be brittle for small on-surface items; without explicit object-state validation, stale entries may persist after scene changes. Our key insight is to separate persistent 3D furniture entities from revisable surface-object hypotheses, retaining their visual evidence without requiring independent object geometry. We formalize this design as the Hypothesis Scene Graph (HSG), which preserves small-object evidence and supports local revision without rebuilding the stable entity topology. Building on HSG, HSGNav uses this separation for multi-scale lifelong navigation: retrieval selects entity or hypothesis evidence according to target scale, exploration acquires additional surface observations, and verification confirms target presence or invalidates contradicted hypothesis records. Because existing lifelong benchmarks such as GOAT-Bench rarely require mid-episode memory invalidation or multi-scale search, we introduce FAROS-Bench (Find And Re-find Objects across Scales) for mid-episode relocation of surface objects and multi-scale find goals. Experiments show that HSGNav performs competitively on GOAT-Bench while substantially outperforming prior methods on FAROS-Bench.
