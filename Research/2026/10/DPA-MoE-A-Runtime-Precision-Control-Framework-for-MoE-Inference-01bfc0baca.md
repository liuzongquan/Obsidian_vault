---
title: "DPA-MoE: A Runtime Precision Control Framework for MoE Inference"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21378"
tags: ["DPA-MoE", "任意精度", "MoE推理"]
---

# DPA-MoE: A Runtime Precision Control Framework for MoE Inference

提出MoE运行时精度控制框架DPA-MoE，按路由器门控分数在线分配权重块，在Qwen3-30B-A3B等模型上优于均匀分配。

[阅读原文](https://arxiv.org/abs/2610.21378)

## 内容

arXiv:2610.21378v1 Announce Type: new
Abstract: Mixture-of-Experts (MoE) models reduce computation by routing each token to a small set of experts, but each selected expert is still used at a fixed precision. We present DPA-MoE, a runtime precision control framework that makes routed experts any-precision. DPA-MoE encodes expert feed-forward weights as prefix-decodable chunks using SharedScale AnyBCQ, profiles per-expert reconstruction residuals offline, and allocates chunks at inference time using live router gate scores. This post-routing allocation lets a single encoded MoE checkpoint operate at multiple effective weight budgets without retraining or re-encoding. Experiments on Qwen3-30B-A3B and DeepSeekMoE-16B show that DPA-MoE improves KL divergence and downstream accuracy over uniform chunk allocation at matched budgets, with modest steady-state throughput overhead in our prototype.
