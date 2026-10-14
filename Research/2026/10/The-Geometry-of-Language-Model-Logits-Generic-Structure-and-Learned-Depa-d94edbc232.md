---
title: "The Geometry of Language Model Logits: Generic Structure and Learned Departures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18520"
tags: ["logit几何", "对数线性关系", "预训练动力学"]
---

# The Geometry of Language Model Logits: Generic Structure and Learned Departures

发现语言模型排序后的词表logit在各预测上下文与规模下遵循log-linear关系z_(r)≈μ-α log r，训练模型斜率α约1.4-1.7且与预测性能相关。

[阅读原文](https://arxiv.org/abs/2610.18520)

## 内容

arXiv:2610.18520v1 Announce Type: cross
Abstract: Autoregressive language models produce, at every prediction step, a vocabulary-sized logit vector whose structure determines the conditional next-token distribution. We empirically identify that the ordered vocabulary-head logits follow a remarkably consistent log-linear relation
\[ z\_{(r)} \approx \mu - \alpha \log r. \] across prediction contexts, architectures, and scales, emerging progressively during pretraining. To our knowledge, this is the first systematic analysis of the logit geometry underlying the distributional assumptions used in the prior decoding work. While controlled order-statistic baselines spanning bounded, light-tailed, and heavier-tailed distributions can largely explain the observed log-linear geometry, they do not explain the systematic shift in the slope $\alpha$: trained language models exhibit $\alpha \approx 1.4$--$1.7$, sitting well above the initialization baseline ($\alpha \approx 0.2$) . Moreover, $\alpha$ correlates with predictive performance, suggesting that it captures learned structure beyond generic extreme-value effects.
