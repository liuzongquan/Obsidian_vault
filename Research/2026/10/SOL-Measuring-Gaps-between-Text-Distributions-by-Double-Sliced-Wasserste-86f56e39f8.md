---
title: "SOL: Measuring Gaps between Text Distributions by Double Sliced Wasserstein Metrics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06513"
tags: ["SOL", "Wasserstein", "文本分布"]
---

# SOL: Measuring Gaps between Text Distributions by Double Sliced Wasserstein Metrics

提出SOL，用双切片Wasserstein距离比较文本分布，用于非自回归模型评估。

[阅读原文](https://arxiv.org/abs/2610.06513)

## 内容

arXiv:2610.06513v3 Announce Type: replace
Abstract: Evaluating text generation requires measuring how well the generated distribution matches the data distribution. For autoregressive models, this is done by the perplexity. Diffusion and flow-based language models can only provide a likelihood bound, whose tightness differs between model families. Sample-based substitutes such as generative perplexity with entropy do not consider the distribution fit. We propose SOL,
a distance between text distributions. Each sequence is represented by the empirical measure of its hidden states under a fixed transformer and the distributions of these measures are compared by the double sliced Wasserstein distance. We prove that SOL is a metric if the transformer is injective. Experiments show that SOL detects distributional failures, recovers expected model trends, and provides stable sample-based estimates. We put forward SOL to fill the gap in the current evaluation protocol used for non auto-regressive models. As a first step we use SOL to re-evaluate a variety of models trained on OpenWebText.
