---
title: "There Is No Free Loop: When Does Looping a Trained Model Pay for Its Inference Compute?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42030"
tags: ["循环层", "推理成本", "Qwen3"]
---

# There Is No Free Loop: When Does Looping a Trained Model Pay for Its Inference Compute?

研究训练后加循环层是否值得推理算力，仅0.8B模型同时胜过等参数和等FLOPs基线，4B和9B未胜等参数基线。

[阅读原文](https://arxiv.org/abs/2610.42030)

## 内容

arXiv:2610.42030v1 Announce Type: cross
Abstract: Looping re-applies a block of layers so that each token passes through the block more than once. Adding a loop to a trained model is attractive because it leaves the parameter count, and hence the disk size, the memory footprint and the training cost unchanged. Unfortunately, every generated token pays for the loop. Re-applying m of N layers makes each token about (N+m)/N times as expensive. Loops that a model learns during large-scale pretraining justify this price, but whether loops added after pretraining justify this cost remains unclear. We compare a looped model with two simple baselines. We first compare it with the same model trained identically without the loop (equal parameters). Secondly, we compare it with the best unlooped use of the same inference floating-point operations (equal FLOPs). Across Qwen3 and Qwen3.5 models from 0.8B to 9B parameters, only the looped 0.8B model beats both baselines. At 4B and 9B, the looped model does not beat the first baseline, i.e. the same model trained without the loop. This is not because the benchmarks are too easy, since on the same benchmarks the unlooped 9B model still scores up to 13 points higher than the 4B model, showing that there is ample room for improvement. Introducing loops in an already pretrained model therefore only pays for small models with a fixed parameter budget.
