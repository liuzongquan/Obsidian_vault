---
title: "Robust Explanatory Analysis for Structured Optimization Networks (REASON) in Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19378"
tags: ["残差误差", "双环机制", "分布偏移"]
---

# Robust Explanatory Analysis for Structured Optimization Networks (REASON) in Learning

提出类系统1/系统2的双环推理机制REASON，快环消化可解残差、中环主动获取证据，在分布偏移下以约一半算力优于中环。

[阅读原文](https://arxiv.org/abs/2610.19378)

## 内容

arXiv:2610.19378v1 Announce Type: cross
Abstract: We seek a hierarchical resolution of residual error under a composite learning objective as a principled mechanism for identifying and exploiting additional information, particularly under distribution shift and perturbation. Inspired by the System 1/System 2 paradigm, we formulate this principle as a two-loop mechanism serving a common inference goal. A fast, System 1-like loop resolves the residual addressable by the available evidence; the remaining epistemic residual triggers a medium speed, System 2-like loop that actively acquires additional evidence and measures its informational value through residual reduction. Over nested solution spaces, the medium-loop optimum is provably no worse than the fast-loop optimum. Experiments show that the resulting two-loop model consistently improves upon the fast loop at approximately half the computation of the medium loop, including under unseen corruptions, and, when provided a cleaner observation, outperforms staged classifiers and learning-to-defer methods at equal computational cost.
