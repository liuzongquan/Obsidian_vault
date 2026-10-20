---
title: "FisherEdit: Fisher Information Guided Knowledge Editing for Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25914"
tags: ["FisherEdit", "知识编辑", "Llama-3"]
---

# FisherEdit: Fisher Information Guided Knowledge Editing for Large Language Models

提出FisherEdit，揭示投影类知识编辑鲁棒性源自更新正则，在Llama-3等上达SOTA。

[阅读原文](https://arxiv.org/abs/2610.25914)

## 内容

arXiv:2610.25914v1 Announce Type: new
Abstract: Sequential knowledge editing in Large Language Models (LLMs) often leads to a degradation of general capabilities due to cumulative parameter interference. In this paper, we revisit prominent projection-based methods like AlphaEdit and reveal a surprising mismatch: their robustness is primarily driven by update regularization rather than the intended null-space projection. Based on this insight, we propose FisherEdit, a theoretically grounded method built on Fisher geometry, which replaces coarse activation-space projections with importance-aware regularization in parameter space. It penalizes changes to sensitive parameters more strongly while retaining flexibility for new facts, and admits an efficient row-wise closed-form solution. Experiments on Llama-3, Qwen2.5, and Olmo-3 across multiple benchmarks demonstrate that FisherEdit achieves state-of-the-art performance while better preserving model stability and downstream task accuracy.
