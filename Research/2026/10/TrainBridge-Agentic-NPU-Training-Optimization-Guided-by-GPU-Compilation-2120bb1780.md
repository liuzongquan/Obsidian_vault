---
title: "TrainBridge: Agentic NPU Training Optimization Guided by GPU Compilation Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29171"
tags: ["TrainBridge", "昇腾NPU", "1.7倍加速"]
---

# TrainBridge: Agentic NPU Training Optimization Guided by GPU Compilation Evidence

提出以GPU编译证据引导的智能体式NPU训练优化方法，四类负载平均加速1.7倍，NanoGPT速通记录近2倍。

[阅读原文](https://arxiv.org/abs/2610.29171)

## 内容

arXiv:2610.29171v1 Announce Type: cross
Abstract: We study how to improve training efficiency on Ascend NPUs. In the NPU training programs we study, framework-level compilation optimizations such as operator fusion are only partially applied, leaving fragmented computation and avoidable execution overheads. Profiling-guided tuning can address these inefficiencies, but it often requires costly trial and error. To make training on NPUs more efficient, we propose TrainBridge, an agentic approach for transferring GPU optimization guidance to NPU training. TrainBridge uses the highly optimized execution produced by mature GPU compilation stacks as a task-specific reference for NPU tuning. It extracts optimization intents from the GPU training execution to guide NPU program rewrites and further refines the rewritten program through iterative profiling. Our GPU-to-NPU migration experiments show that TrainBridge achieves an average 1.7x speedup across four workloads covering LLM pretraining, image classification, and vision-language training, and an average speedup of nearly 2.0x across 27 Modded-NanoGPT speedrun records with highly optimized GPU implementations.
