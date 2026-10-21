---
title: "FisherEdit: Fisher Information Guided Knowledge Editing for Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25914"
tags: ["FisherEdit", "知识编辑", "Fisher信息"]
---

# FisherEdit: Fisher Information Guided Knowledge Editing for Large Language Models

提出FisherEdit用Fisher几何的参数重要性正则替代零空间投影，在Llama-3等模型上实现更稳的序列知识编辑。

[阅读原文](https://arxiv.org/abs/2610.25914)

## 内容

arXiv:2610.25914v1 Announce Type: new
Abstract: Sequential knowledge editing in Large Language Models (LLMs) often leads to a degradation of general capabilities due to cumulative parameter interference. In this paper, we revisit prominent projection-based methods like AlphaEdit and reveal a surprising mismatch: their robustness is primarily driven by update regularization rather than the intended null-space projection. Based on this insight, we propose FisherEdit, a theoretically grounded method built on Fisher geometry, which replaces coarse activation-space projections with importance-aware regularization in parameter space. It penalizes changes to sensitive parameters more strongly while retaining flexibility for new facts, and admits an efficient row-wise closed-form solution. Experiments on Llama-3, Qwen2.5, and Olmo-3 across multiple benchmarks demonstrate that FisherEdit achieves state-of-the-art performance while better preserving model stability and downstream task accuracy.
