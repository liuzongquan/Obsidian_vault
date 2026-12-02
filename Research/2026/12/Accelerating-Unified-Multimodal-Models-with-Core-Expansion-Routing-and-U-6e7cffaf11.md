---
title: "Accelerating Unified Multimodal Models with Core-Expansion Routing and Unified Computation Scheduling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.29291"
tags: ["CE-Router", "统一多模态", "推理加速"]
---

# Accelerating Unified Multimodal Models with Core-Expansion Routing and Unified Computation Scheduling

提出核心扩展路由CE-Router与统一计算调度，统一多模态模型保留98.03%理解性能并加速1.93倍。

[阅读原文](https://arxiv.org/abs/2608.29291)

## 内容

arXiv:2608.29291v4 Announce Type: replace
Abstract: Unified multimodal models jointly support understanding and generation, but incur substantial redundant computation across tokens, layers, and generation timesteps. Through token-importance probing, we identify an asymmetric core-expansion structure: understanding exhibits a stable importance component, while generation largely shares this component but requires progress-dependent corrections. We therefore propose CE-Router, which uses a task-shared core scorer and progress-conditioned generation expansions, optimized through generation decomposition and cross-task core alignment. At inference, CE-Router compacts token computation and supplies a learned routing signal to Unified Computation Scheduling, which coordinates layer skipping, FFN pruning, diffusion-head cache reuse, and denoising-step early exit. Experiments on two representative UMM architectures demonstrate consistent quality--efficiency improvements across both tasks, retaining 98.03\% of dense understanding performance with a 1.93$\times$ end-to-end inference speedup.
