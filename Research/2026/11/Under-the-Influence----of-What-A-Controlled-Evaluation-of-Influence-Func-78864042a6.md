---
title: "Under the Influence -- of What? A Controlled Evaluation of Influence Functions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34373"
tags: ["影响函数", "GradSim", "训练数据归因"]
---

# Under the Influence -- of What? A Controlled Evaluation of Influence Functions

首次用受控数据重训系统评估三种Hessian近似的influence function，发现“有影响”样本确实相关但不总具备目标属性。

[阅读原文](https://arxiv.org/abs/2611.34373)

## 内容

arXiv:2611.34373v1 Announce Type: new
Abstract: Influence functions are a promising way to identify which training examples are responsible for a model's output. However, so far empirical evaluations on LLM pretraining level only assumed that they work as intended. This is the first work to systematically evaluate whether the 'influential' examples actually have properties relevant to a language model output, based on re-training with controlled data splits. We investigate three prominent Hessian approximation methods (GradSim, TrackStar, K-FAC) in two settings (linguistic phenomena and factual knowledge) in GPT-2 type models (68M-5.6B training tokens). We find that on average, the `influential' examples are indeed relevant, but they do not always bear the target properties directly, and the ratio and kind of relevance varies by setting.
