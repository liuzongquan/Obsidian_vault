---
title: "LithoWorld: An Endpoint World Model for Lithography Process-Window Recovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23408"
tags: ["LithoWorld", "光刻工艺", "世界模型"]
---

# LithoWorld: An Endpoint World Model for Lithography Process-Window Recovery

提出端点世界模型LithoWorld，用因果预测分支与条件流策略做SEM引导的光刻参数恢复，合格区域成功率88.5%。

[阅读原文](https://arxiv.org/abs/2610.23408)

## 内容

arXiv:2610.23408v1 Announce Type: new
Abstract: Lithography process drift can move a fabricated pattern outside its process window, producing unqualified scanning electron microscopy (SEM) morphology. We present LithoWorld, an endpoint world model for SEM-guided parameter recovery. Interior representative targets jointly determine qualified reference appearance and correction supervision. A causal predictive branch aligns currentimage features with endpoint representations, while a conditional flow policy generates a two-dimensional correction as an action chunk. The model learns from 173 groups of measured SEMs organized as focus-exposure maps, preserving unmeasured cells as unknown. On 200 test pairs from the 73-group subset, LithoWorld achieves 88.5% qualified-region success and 46.0% interior success, exceeding the strongest comparison method by 2.5 and 6.0 percentage points, respectively. Ablations separate the effects of target selection, endpoint alignment, and output parameterization. Qualitative SEM retrieval illustrates recovery to qualified interiors without requiring exact reference-coordinate matching.
