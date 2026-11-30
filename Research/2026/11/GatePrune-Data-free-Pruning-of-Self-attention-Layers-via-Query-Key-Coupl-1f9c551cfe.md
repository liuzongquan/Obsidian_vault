---
title: "GatePrune: Data-free Pruning of Self-attention Layers via Query-Key Coupling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.20636"
tags: ["GatePrune", "注意力剪枝", "无数据"]
---

# GatePrune: Data-free Pruning of Self-attention Layers via Query-Key Coupling

提出无数据一次性剪枝GatePrune，移除最多40%自注意力层，推理加速1.3倍。

[阅读原文](https://arxiv.org/abs/2512.20636)

## 内容

arXiv:2512.20636v3 Announce Type: replace-cross
Abstract: Although the Self-Attention mechanism is a primary contributor to the inference latency of large language models (LLMs), many Self-Attention layers can be removed with little loss in accuracy. We attribute this to the Attention Suppression Hypothesis: during pre-training, deeper Self-Attention layers learn to suppress their outputs, making them redundant. Leveraging this insight, we propose GatePrune, a one-shot, data-free method that scores and removes redundant Self-Attention layers from pre-trained weights alone-with zero calibration data, zero forward passes, and no fine-tuning. Free of the calibration-set dependence of data-driven methods, GatePrune can prune a 13B-parameter model in 30s only on a CPU when the model does not fit in GPU memory. It removes up to 40% of the Self-Attention layers at a cost of at most 1.5 percentage points in average zero-shot accuracy, while speeding up inference by $1.30\times$ and accelerating pruning by $\mathbf{1000\times}$.
