---
title: "Do Frontier Model Ingredients Add Up? A Replicated Factorial Study of Small Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24540"
tags: ["小模型", "MoE", "Muon优化"]
---

# Do Frontier Model Ingredients Add Up? A Replicated Factorial Study of Small Language Models

以相同数据与预算复现比较五项小模型改进，发现MoE、Muon优化与Gated DeltaNet混合收益最大，且多数增益可叠加。

[阅读原文](https://arxiv.org/abs/2611.24540)

## 内容

arXiv:2611.24540v1 Announce Type: cross
Abstract: Building a small language model requires choosing which published improvements to combine. We compare five changes in the same model, using the same data and training budget. We test selected combinations and repeat each one with a second random seed. Mixture-of-experts layers, Muon optimisation and a Gated DeltaNet hybrid give the largest gains. Extra normalisation also helps, while an attention gate with a matched parameter budget adds little on average. The gains mostly combine, but small interactions between changes appear again in the repeated runs. Repetition also reveals benefits that an initial statistical estimate treated as noise. These findings apply to our small-model training setting; the expert models also have greater total capacity. The practical lesson is to test promising components together and repeat the comparisons before deciding which ones to keep.
