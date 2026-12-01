---
title: "Monkey Jump : MoE-Style PEFT for Efficient Multi-Task Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.06356"
tags: ["Monkey Jump", "MoE-PEFT", "k-means路由"]
---

# Monkey Jump : MoE-Style PEFT for Efficient Multi-Task Learning

提出Monkey Jump，把块内已有PEFT适配器当隐式专家并用k-means路由，可训练参数比MoE-PEFT少5.3-9.2倍。

[阅读原文](https://arxiv.org/abs/2601.06356)

## 内容

arXiv:2601.06356v2 Announce Type: replace-cross
Abstract: Mixture-of-experts variants of parameter-efficient fine-tuning enable per-token specialization, but they introduce additional trainable routers and expert parameters, increasing memory and training costs. This undermines the core goal of parameter-efficient fine-tuning. We propose Monkey Jump, which brings MoE-style specialization to PEFT without adding extra trainable parameters for experts and routers. Instead of introducing new PEFT adapters as experts, Monkey Jump treats the PEFT adapters already present in each Transformer block (e.g., query, key, value, up, and down projections) as implicit experts and routes tokens among them. Routing is performed via k-means clustering with EMA-updated centers, with no gradients and no learned parameters. We give an idealized analysis motivating why token-wise routing can preserve adapter capacity that uniform application cancels. In multi-task experiments spanning 14 text, 14 image, and 19 video benchmarks, Monkey Jump achieves competitive performance with MoE-PEFT methods while using 5.3-9.2x fewer trainable parameters than the MoE variant of the same base method, up to 48% lower memory, and 1.5-2x faster training. Monkey Jump is architecture-agnostic and can be applied to any adapter-based PEFT method.
