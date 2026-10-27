---
title: "MoE-SpAc: Efficient MoE Inference Based on Speculative Activation Utility in Heterogeneous Edge Scenarios"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.09983"
tags: ["MoE-SpAc", "投机激活", "边缘推理"]
---

# MoE-SpAc: Efficient MoE Inference Based on Speculative Activation Utility in Heterogeneous Edge Scenarios

提出MoE-SpAc利用投机解码预测专家激活，在异构边缘场景实现MoE推理，TPS较SOTA基线提升42%。

[阅读原文](https://arxiv.org/abs/2603.09983)

## 内容

arXiv:2603.09983v2 Announce Type: replace-cross
Abstract: Mixture-of-Experts (MoE) models enable scalable performance but face severe memory constraints on edge devices. Existing offloading strategies struggle with I/O bottlenecks due to the dynamic, low-information nature of autoregressive expert activation. In this paper, we propose to repurpose Speculative Decoding (SD) not merely as a compute accelerator, but as an informative lookahead sensor for memory management, supported by our theoretical and empirical analyses. Hence, we introduce MoE-SpAc, an MoE inference framework that integrates a Speculative Utility Estimator to track expert demand, a Heterogeneous Workload Balancer to dynamically partition computation via online integer optimization, and an Asynchronous Execution Engine to unify the prefetching and eviction in the same utility space. Extensive experiments on seven benchmarks demonstrate that MoE-SpAc achieves a 42% improvement in TPS over the SOTA SD-based baseline, and an average 4.04x speedup over all standard baselines. Code is available at https://github.com/lshAlgorithm/MoE-SpAc .
