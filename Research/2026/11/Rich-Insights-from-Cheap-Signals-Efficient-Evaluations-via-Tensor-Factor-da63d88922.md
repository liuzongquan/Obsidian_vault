---
title: "Rich Insights from Cheap Signals: Efficient Evaluations via Tensor Factorization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.02029"
tags: ["张量分解", "模型评测", "autorater"]
---

# Rich Insights from Cheap Signals: Efficient Evaluations via Tensor Factorization

用张量分解融合廉价自动评分与少量人工标注，实现提示级细粒度模型评测并给出置信区间。

[阅读原文](https://arxiv.org/abs/2603.02029)

## 内容

arXiv:2603.02029v3 Announce Type: replace
Abstract: Moving beyond evaluations that collapse performance across heterogeneous prompts toward fine-grained evaluation at the prompt level, or within relatively homogeneous subsets, is necessary to diagnose generative models' strengths and weaknesses. Such fine-grained evaluations, however, suffer from a data bottleneck: human gold-standard labels are too costly at this scale, while automated ratings are often misaligned with human judgment. To resolve this challenge, we propose a novel statistical model based on tensor factorization that merges cheap autorater data with a limited set of human gold-standard labels. Specifically, our approach uses autorater scores to pretrain latent representations of prompts and generative models, and then aligns those pretrained representations to human preferences using a small calibration set. This sample-efficient methodology is robust to autorater quality, matches or improves on strong baselines in predicting per-prompt human preferences, and provides confidence intervals for key statistical parameters of interest. We also showcase the practical utility of our method by constructing granular leaderboards based on prompt qualities and by estimating model performance solely from autorater scores, eliminating the need for extra human annotations.
