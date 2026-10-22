---
title: "Estimating Great Expectations Under Autoregressive Language Models with Potentials"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11399"
tags: ["势函数", "方差缩减", "水印检测"]
---

# Estimating Great Expectations Under Autoregressive Language Models with Potentials

利用采样副产品得到下一词条件概率构造势函数估计器，在熵估计与水印检测上显著降方差。

[阅读原文](https://arxiv.org/abs/2610.11399)

## 内容

arXiv:2610.11399v3 Announce Type: replace
Abstract: Many applications of language models require estimating the expectation of a test functional under the model. Obtaining precise estimates can be computationally expensive. We show how to improve estimation precision by exploiting next-token conditional probabilities available as a by-product of sampling. Our approach uses potentials: real-valued functions of prefixes that induce an additive decomposition of the test functional. We construct a family of estimators parameterized by these potentials and derive conditions for variance reduction. Across applications including entropy estimation, watermark detection, and rare-event probability estimation, our estimators achieve substantial variance reductions relative to Monte Carlo and importance sampling baselines at comparable computational cost.
