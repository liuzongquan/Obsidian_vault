---
title: "TIVS: Mapping the Sensitivity Landscape of Visual Token Transformations in MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19745"
tags: ["TIVS", "视觉Token", "MLLM"]
---

# TIVS: Mapping the Sensitivity Landscape of Visual Token Transformations in MLLMs

TIVS系统干预MLLM视觉Token的排列、保留、精度与统计替换，分析冻结解码器对Token变换的敏感性。

[阅读原文](https://arxiv.org/abs/2611.19745)

## 内容

arXiv:2611.19745v1 Announce Type: new
Abstract: Recent efforts to improve the efficiency of multimodal large language models (MLLMs) have explored visual token pruning, quantization, and feature compression. However, the properties that determine whether transformed visual tokens remain usable by a frozen decoder are not well characterized. We introduce \textbf{TIVS (Token Identity Versus Statistics)}, a training-free intervention framework that separately studies sequence permutation, token retention, numerical precision, and statistical replacement under controlled conditions. On 192 POPE questions, three token permutations change TinyLLaVA accuracy by only $-0.17$ percentage points on average, while changing 4.69\% of individual predictions. Diagonal and rank-64 Gaussian replacements decrease accuracy by 25.0 and 28.1 points on the same subset. Further experiments with exact moment constraints, quantization error, token retention, and additional visual tasks reveal how strongly the effects depend on the original feature values and the evaluation setting. These findings provide an empirical basis for assessing visual token transformations in frozen MLLMs and designing more reliable multimodal interfaces.
