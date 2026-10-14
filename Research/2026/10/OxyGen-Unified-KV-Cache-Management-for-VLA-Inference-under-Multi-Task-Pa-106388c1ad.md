---
title: "OxyGen: Unified KV Cache Management for VLA Inference under Multi-Task Parallelism"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.14371"
tags: ["OxyGen", "KV缓存管理", "VLA推理"]
---

# OxyGen: Unified KV Cache Management for VLA Inference under Multi-Task Parallelism

提出统一KV缓存管理OxyGen，通过跨任务KV共享和跨帧连续批处理，在RTX4090上实现3.7倍加速和200 tokens/s语言吞吐+70Hz动作频率。

[阅读原文](https://arxiv.org/abs/2603.14371)

## 内容

arXiv:2603.14371v3 Announce Type: replace-cross
Abstract: Embodied AI agents increasingly require parallel execution of multiple tasks, such as manipulation, conversation, and memory construction, from shared observations under distinct time constraints. Recent Mixture-of-Transformers (MoT) Vision-Language-Action Models (VLAs) support such heterogeneous outputs, yet existing inference systems incur redundant computation and resource contention when serving concurrent tasks on-device. We identify isolated KV cache management as the root cause. To address this, we propose unified KV cache management, an inference design that treats the KV cache as a first-class shared resource across tasks and control cycles. This abstraction enables two key optimizations: cross-task KV sharing eliminates redundant prefill of shared observations, while cross-frame continuous batching batches unfinished language requests from different frames and advances them within a per-frame decoding budget. We implement this design in OxyGen and evaluate $\pi\_{0.5}$ on NVIDIA GeForce RTX 4090 and Jetson AGX Thor. OxyGen achieves up to 3.7$\times$ speedup over isolated execution, delivering over 200 tokens/s language throughput and 70 Hz action frequency simultaneously on RTX 4090. We also validate the design on Xiaomi-Robotics-0 and StarVLA across different backbones and expert configurations. We further demonstrate the inference gains on a humanoid robot with on-board Jetson AGX Thor.
