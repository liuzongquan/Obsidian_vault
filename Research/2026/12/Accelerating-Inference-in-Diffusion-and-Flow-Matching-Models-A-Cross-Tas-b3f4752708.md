---
title: "Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40667"
tags: ["扩散模型", "推理加速", "综述"]
---

# Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution

综述300余种扩散与流匹配模型推理加速方法，涵盖采样、注意力、缓存与系统优化。

[阅读原文](https://arxiv.org/abs/2611.40667)

## 内容

arXiv:2611.40667v1 Announce Type: new
Abstract: Diffusion and flow-matching models generate images, video, audio, 3D content, world models, and text, but iterative inference is costly. Fewer model evaluations or sparser attention often yield smaller end-to-end gains than their computational savings suggest, and methods that work well in one task may transfer poorly to another. This survey reviews over 300 methods and organizes acceleration for continuous models into five categories: sampling and trajectory optimization, efficient attention and sparsity, caching and computation reuse, model compression and low-precision computation, and system optimization and parallel execution. We examine how these methods reduce model evaluations, per-step computation, memory traffic, communication, and scheduling overhead, and assess their adaptation requirements and trade-offs among quality, latency, and memory. We extend the analysis to diffusion language models (dLLMs), where bidirectional attention allows committed token representations to evolve across rounds, and review parallel commitment, selective state reuse, speculative verification, and specialized serving. Across tasks, structural dependencies determine which approximations preserve properties such as temporal coherence in video and geometric fidelity in 3D. The pipeline's critical path, including decoding and communication, determines realized speedups. Reliable evaluation therefore requires explicit baselines, matched workloads, clear timing boundaries, and task-specific quality criteria. We also examine how errors interact when optimizations are combined and identify open challenges in joint computation allocation, cross-task transfer, hardware-aware serving, and reliable parallel progress for long-horizon, real-time, and multimodal generation.
