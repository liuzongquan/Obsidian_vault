---
title: "Estimating great expectations under autoregressive language models with potentials"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 77
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11399"
tags: ["期望估计", "势函数", "方差降低"]
---

# Estimating great expectations under autoregressive language models with potentials

提出用势函数分解测试泛函，利用采样自带的下一个Token条件概率降低期望估计方差。

[阅读原文](https://arxiv.org/abs/2610.11399)

## 内容

arXiv:2610.11399v1 Announce Type: new
Abstract: Many applications of language models hinge not on individual samples but on the expectation of a test functional under the model. Estimating such expectations reliably can be computationally expensive. In this paper, we show how to make estimation more efficient by exploiting the next-token conditional probabilities which are available as a by-product of sampling. We do so through potentials: real-valued functions on prefixes that decompose the test functional additively. We construct an estimator whose variance depends on the chosen potential, and derive conditions under which a potential reduces this variance. We then develop practical potentials for several estimands and applications, and demonstrate substantial variance reductions across several estimands at comparable computational cost.
