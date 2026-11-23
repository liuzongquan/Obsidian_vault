---
title: "Same Pixels, Different Documents: Measuring Part-Level Editability in Image Vectorization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10088"
tags: ["Pass@k", "图像矢量化", "可编辑性评估"]
---

# Same Pixels, Different Documents: Measuring Part-Level Editability in Image Vectorization

提出Pass@k和八项文档诊断，评估图像矢量化部件编辑性；高保真不保证高Pass@1，多形状部件失败率64-88%。

[阅读原文](https://arxiv.org/abs/2611.10088)

## 内容

arXiv:2611.10088v2 Announce Type: replace
Abstract: Image vectorization is often evaluated by rendering fidelity, which cannot distinguish documents that render identically but support different edits. Edit-based evaluation tests outcomes, but an oracle that gathers a part's fragments can conceal the cost of selecting them. We introduce Pass@k, which tests whether a prescribed edit can succeed using objects selectable within k clicks under a specified interaction model. Eight document diagnostics characterize properties relevant to editing beyond these tasks. We assess structural sensitivity through controlled perturbations, practical relevance through designer operations, and reference dependence through alternative drawings. We evaluate twelve open and commercial methods on 211 references, with 635 edit tasks on 93 of them. In each of four reference sets, including two drawn by designers, 64-88% of oracle-passed tasks on parts composed of multiple shapes fail at Pass@1, against 6-40% for single shapes, pooling counts over configurations. Higher fidelity does not guarantee higher Pass@1, while selected diagnostics are associated with designers' effort in our study.
