---
title: "EnergyCal: Taming Loss Spikes in Muon-Family Optimizers for Sparse MoE Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37062"
tags: ["EnergyCal", "Muon", "MoE训练"]
---

# EnergyCal: Taming Loss Spikes in Muon-Family Optimizers for Sparse MoE Training

提出EnergyCal按路由专家更新范数衰减Muon族优化器更新，4B MoE上较MuonH将阈值损失尖峰负担降99.51%、最终困惑度降4.06%。

[阅读原文](https://arxiv.org/abs/2610.37062)

## 内容

arXiv:2610.37062v1 Announce Type: cross
Abstract: Sparse mixture-of-experts (MoE) language-model training can exhibit large loss spikes with Muon-family optimizers. We introduce EnergyCal, a lightweight rule that attenuates routed-expert updates according to the normalized squared Frobenius norm of their finite-step Newton-Schulz directions. EnergyCal leaves the spectral transform unchanged and adds no persistent optimizer state. We evaluate it on a 4B-parameter MoE model. Against a development-selected, lower-learning-rate MuonH recipe, EnergyCal-MuonH reduces mean thresholded loss-spike burden by 99.51% and final geometric-mean perplexity by 4.06%, with a modest throughput cost. With plain Muon at matched nominal learning rate and weight decay, the reduction in mean spike burden averages 95.98% across the two tested exponents, accompanied by small endpoint improvements. These findings support stabilization both with and without Hyperball in the evaluated setting.
