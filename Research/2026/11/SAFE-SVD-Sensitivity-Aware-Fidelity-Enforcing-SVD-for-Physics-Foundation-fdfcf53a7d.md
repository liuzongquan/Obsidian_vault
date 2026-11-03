---
title: "SAFE-SVD: Sensitivity-Aware Fidelity-Enforcing SVD for Physics Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17985"
tags: ["SAFE-SVD", "物理基础模型", "模型压缩"]
---

# SAFE-SVD: Sensitivity-Aware Fidelity-Enforcing SVD for Physics Foundation Models

提出敏感度感知的保真压缩方法，物理基础模型在更高压缩比下保持精度与物理保真度。

[阅读原文](https://arxiv.org/abs/2605.17985)

## 内容

arXiv:2605.17985v3 Announce Type: replace-cross
Abstract: We propose a new method for compressing physics foundation models (PFMs) which is a new trend in AI for Science. While model compression is essential for reducing memory use and accelerating inference in large foundation models, it remains under-explored for PFMs, where preserving physical fidelity is crucial. The challenge lies in the functional nature of physics data, where partial derivatives encode spatiotemporal dynamics and exhibit high sensitivity to compression. Conventional compression methods ignore this structure, often causing severe performance degradation or failure. To address this, we introduce a sensitivity-aware fidelity-enforcing compression framework that explicitly models loss-aware layer sensitivity in the output function space during compression. This provides a new route to compressing scientific foundation models while preserving accuracy and physical fidelity. Experiments show substantial gains over existing methods across multiple models and datasets, achieving significantly higher compression ratios while maintaining accuracy, in some cases by orders of magnitude. More broadly, the work potentially leads to a new subfield of efficient, deployable, and sustainable scientific foundation models in AI for Science.
