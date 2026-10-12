---
title: "Estimating Great Expectations Under Autoregressive Language Models with Potentials"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11399"
tags: ["自回归LM", "势函数", "方差缩减"]
---

# Estimating Great Expectations Under Autoregressive Language Models with Potentials

论文利用采样的下一Token条件概率构造势函数估计器，在同等算力下大幅降低期望估计方差。

[阅读原文](https://arxiv.org/abs/2610.11399)

## 内容

arXiv:2610.11399v2 Announce Type: replace
Abstract: Many applications of language models hinge not on individual samples but on the expectation of a test functional under the model. Estimating such expectations reliably can be computationally expensive. In this paper, we show how to make estimation more efficient by exploiting the next-token conditional probabilities which are available as a by-product of sampling. We do so through potentials: real-valued functions on prefixes that decompose the test functional additively. We construct an estimator whose variance depends on the chosen potential, and derive conditions under which a potential reduces this variance. We then develop practical potentials for several estimands and applications, and demonstrate substantial variance reductions across several estimands at comparable computational cost.
