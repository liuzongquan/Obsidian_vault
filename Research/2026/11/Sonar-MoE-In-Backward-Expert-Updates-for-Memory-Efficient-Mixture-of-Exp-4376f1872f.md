---
title: "Sonar-MoE: In-Backward Expert Updates for Memory-Efficient Mixture-of-Experts Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03577"
tags: ["Sonar-MoE", "MoE训练", "显存降低22%"]
---

# Sonar-MoE: In-Backward Expert Updates for Memory-Efficient Mixture-of-Experts Training

提出Sonar-MoE在反向传播中即时更新专家张量并释放梯度，微调OLMoE与Granite时峰值显存降19%-22%、每步耗时降17%-23%。

[阅读原文](https://arxiv.org/abs/2611.03577)

## 内容

arXiv:2611.03577v1 Announce Type: cross
Abstract: Most parameters of a Mixture-of-Experts (MoE) model belong to its experts, and standard training keeps every expert gradient in GPU memory until the optimizer step. This memory grows with the number and size of the experts, so it rises as MoE models scale. We introduce Sonar-MoE, which updates each expert tensor during the backward pass and frees its gradient right away. It brings optimizer-in-backward from dense models to batched MoE expert tensors, so the GPU never holds more than one layer of expert gradients. When we fine-tune OLMoE-1B-7B and Granite-3.1-3B-A800M in bf16 with two expert-kernel backends, Sonar-MoE lowers peak memory by 19% to 22%. Its updates are bitwise identical to standard training without expert gradient clipping, and held-out loss stays within 0.003 of all baselines. Each step also takes 17% to 23% less time than standard training with global-norm clipping. Updating whole batched tensors rather than individual experts is what keeps Sonar-MoE fast, as it avoids a 20% to 72% slowdown while using the same memory. Sonar-MoE matches optimizer-in-backward over all parameters in memory and speed while still clipping the dense parameters.
