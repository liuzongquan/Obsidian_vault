---
title: "ActionFlow: A Pipelined Action Acceleration for Vision Language Models on Edge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.20276"
tags: ["ActionFlow", "VLA推理", "2.55倍加速"]
---

# ActionFlow: A Pipelined Action Acceleration for Vision Language Models on Edge

提出面向边缘设备的VLA推理框架ActionFlow，通过跨请求流水线调度，在OpenVLA-7B上无需重训即提升2.55倍FPS。

[阅读原文](https://arxiv.org/abs/2512.20276)

## 内容

arXiv:2512.20276v2 Announce Type: replace
Abstract: Vision-Language-Action (VLA) models have emerged as a unified paradigm for robotic perception and control, enabling emergent generalization and long-horizon task execution. However, their deployment in dynamic, real-world environments is severely hindered by high inference latency. While smooth robotic interaction requires control frequencies of 20-30 Hz, current VLA models typically operate at only 3-5 Hz on edge devices due to the memory-bound nature of autoregressive decoding. Existing optimizations often require extensive retraining or compromise model accuracy. To bridge this gap, we introduce ActionFlow, a system-level inference framework tailored for resource-constrained edge platforms. At the core of ActionFlow is a Cross-Request Pipelining strategy, a novel scheduler that redefines VLA inference as a macro-pipeline of micro-requests. The strategy intelligently batches memory-bound Decode phases with compute-bound Prefill phases across continuous time steps to maximize hardware utilization. Furthermore, to support this scheduling, we propose a Cross-Request State Packed Forward operator and a Unified KV Ring Buffer, which fuse fragmented memory operations into efficient dense computations. Experimental results demonstrate that ActionFlow achieves a 2.55x improvement in FPS on the OpenVLA-7B model without retraining, enabling real-time dynamic manipulation on edge hardware. Our work is available at https://github.com/Frankd35/Action-Flow.
