---
title: "Purlin: Separating Orchestration from the Datapath of Collectives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.36954"
tags: ["Purlin", "集合通信", "SGLang加速"]
---

# Purlin: Separating Orchestration from the Datapath of Collectives

提出分离编排与数据通路的集合通信框架，SGLang离线吞吐提升1.13倍、在线交互1.26倍。

[阅读原文](https://arxiv.org/abs/2609.36954)

## 内容

arXiv:2609.36954v3 Announce Type: replace-cross
Abstract: Distributed inference depends on GPU collective communication that must keep pace with evolving hardware and specialized workloads. However, existing works often couple the semantics, orchestration (where and when data moves), and datapath (how data moves) of collective communication. This coupling makes it costly to adopt new hardware mechanisms and customize communication for applications. We present Purlin, a scale-up communication framework that separates these concerns. At the top of Purlin, we specify collectives as a transformation from an input to an output layout. In the middle, we introduce a shared protocol, Stage, Notify, And Consume (SNAC), which derives orchestration from these specifications. Below SNAC sits a hardware-specific datapath we call Atom, which implements two key data movement primitives for collectives: copy and reduce. This separation lets us customize collectives and adopt new hardware mechanisms while reusing orchestration via SNAC. We evaluate Purlin on A100, H200, and B200 GPUs. Across seven collectives, Purlin achieves latency speedups of up to 5.14x and bandwidth improvements of up to 4.50x over baselines. Integrated into SGLang, Purlin improves offline LLM serving throughput and interactivity by 1.13x on average and up to 1.37x over baselines. For online LLM inference, Purlin improves interactivity by 1.26x on average and up to 2.85x, with the largest gain occurring under overload. For diffusion image generation, Purlin reduces end-to-end latency by up to 1.13x.
