---
title: "SpecValley: Aggregation as Spectral Valley in Dense Heterophilic Graphs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14176"
tags: ["SpecValley", "异配图", "谱滤波"]
---

# SpecValley: Aggregation as Spectral Valley in Dense Heterophilic Graphs

提出SpecValley，学习异配图聚合的谱谷位置与增益，实验将增益归因于聚合算子。

[阅读原文](https://arxiv.org/abs/2611.14176)

## 内容

arXiv:2611.14176v1 Announce Type: new
Abstract: Node classification in heterophilic graphs remains an open problem: aggregating over neighbourhoods can damp precisely the part of the signal that carries the labels. The field has answered with ever more expressive propagation operators, leaving the aggregation step that precedes them fixed by degree normalisation. However, degree normalisation acts as a spectral valley in its own right, attenuating a fixed middle band whose position at lambda equal 1 is set by the normalisation rather than by the data, exactly where the eigenvalues of dense graphs accumulate. We therefore begin with the representations rather than the propagation, in two stages: a learnable aggregation followed by an ordinary spectral filter. The first, SpecValley learns the position, sharpness and flank gains of the valley for every graph. We show formally how the aggregation operator and downstream filter interact. We establish that the response 1 minus lambda of degree normalisation vanishes exactly at that accumulation point. A spectral energy budget shows that what aggregation removes from a band, no linear spectral filter can recover. Crowding alone says nothing about the benefit. That is decided by how much label energy the valley removes, which we measure for every graph. SpecValley achieves strong results across heterophilic benchmarks, and a controlled ablation over aggregation operators and downstream filters attributes the gain to aggregation rather than the filter.
