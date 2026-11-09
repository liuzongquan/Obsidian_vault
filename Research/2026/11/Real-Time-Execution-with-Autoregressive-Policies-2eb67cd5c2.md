---
title: "Real-Time Execution with Autoregressive Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.13355"
tags: ["自回归策略", "实时执行", "VLA"]
---

# Real-Time Execution with Autoregressive Policies

证明自回归策略可通过调整token化时域与约束解码实现实时执行，在仿真和真机上优于流匹配策略。

[阅读原文](https://arxiv.org/abs/2606.13355)

## 内容

arXiv:2606.13355v2 Announce Type: replace-cross
Abstract: Real-time execution, enabled by asynchronous inference that ensures both smooth action trajectories and fast reactivity, is critical for realistic deployments of large-scale Vision-Language-Action models. However, recent work on real-time execution primarily focuses on variants of diffusion policies, even though it is more critical for autoregressive policies given their slower rollout speed in synchronous inference. In contrast, we demonstrate that autoregressive policies can achieve real-time execution by adjusting the tokenization horizon and applying constrained decoding, thereby guaranteeing strict latency bounds that enable multi-trajectory decoding to maximize performance. Across simulated and real-world environments, we find that the autoregressive policy consistently outperforms its equivalent-level flow-matching policy counterpart while achieving significantly improved task completion speeds from synchronous inference. Coupled with the inherent advantages of autoregressive policies, such as faster convergence and better generalizability in instruction-following, these results confirm that autoregressive policies can remain a competitive policy type supporting real-time execution.
