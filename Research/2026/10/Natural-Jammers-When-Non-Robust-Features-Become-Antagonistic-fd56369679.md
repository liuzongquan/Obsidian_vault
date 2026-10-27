---
title: "Natural Jammers: When Non-Robust Features Become Antagonistic"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34785"
tags: ["Natural Jammers", "非鲁棒特征", "频谱锁定"]
---

# Natural Jammers: When Non-Robust Features Become Antagonistic

发现非鲁棒特征可主动误导标准模型，仅当高频成分与空间结构对齐时发生干扰。

[阅读原文](https://arxiv.org/abs/2610.34785)

## 内容

arXiv:2610.34785v1 Announce Type: cross
Abstract: Deep neural networks are known to rely on non-robust features that align poorly with human perception. Prior work has largely framed these features as opportunistic shortcuts that help standard models on clean data. We show instead that non-robust cues can be antagonistic: they can act as Natural Jammers that actively mislead standard models on clean, unmodified images. Using disagreement between a standard model and robust models as an analysis lens, we identify a Jammed Set on which robust models outperform standard models. We provide causal evidence for Spectral-spatial Locking: jamming arises only when high-frequency components are precisely aligned with specific spatial structures. Disrupting this lock through spectral filtering or small geometric shifts can restore correct predictions. Crucially, we uncover a Substitution Paradox: while individual jammers are fragile to geometric shifts, the aggregate prevalence of jamming remains approximately stable and is redistributed rather than eliminated under such transformations. Our results reframe natural non-robustness as a failure field over the empirical model-data geometry: one that redistributes rather than disappears under small transformations.
