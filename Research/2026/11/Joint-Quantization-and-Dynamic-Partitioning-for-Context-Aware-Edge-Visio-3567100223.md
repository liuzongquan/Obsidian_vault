---
title: "Joint Quantization and Dynamic Partitioning for Context-Aware Edge Vision Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14196"
tags: ["边缘ViT", "量化分区", "V2V"]
---

# Joint Quantization and Dynamic Partitioning for Context-Aware Edge Vision Transformers

联合优化模型切分点、逐层量化位宽与执行位置的MILP框架，V2V通信能耗降低33-36%。

[阅读原文](https://arxiv.org/abs/2611.14196)

## 内容

arXiv:2611.14196v1 Announce Type: new
Abstract: Deploying vision transformer models across connected and automated vehicles (CAVs) requires joint management of computation and Vehicle-to-Vehicle (V2V) communication. Static split-inference methods use fixed partition points and cannot adapt to time-varying link bandwidth, processing load, and concurrent multi-stream traffic. This paper proposes an edge orchestration framework that jointly selects model partition points, per-layer quantization bitwidths, and execution placement across heterogeneous vehicular compute nodes. The joint partitioning and mixed-precision allocation problem is formulated as a Mixed-Integer Linear Program (MILP) that minimizes compute and communication energy subject to end-to-end latency and task-quality constraints. The framework is evaluated on Jetson Orin Nano (8~GB), Jetson Orin NX (16~GB), and Jetson AGX Orin (32~GB) nodes using OPV2V-driven multi-stream workloads with $K \in \{2,4,6,8\}$. Across the evaluated configurations, the proposed formulation reduces V2V communication energy by $33.3$--$36.0\%$ relative to a Uniform INT8 split. At $K=8$, end-to-end task completion latency is reduced by $34.0\%$ on the Orin Nano and $33.1\%$ on the Orin NX relative to the same baseline, while limiting the reduction in 3D detection accuracy to $3.1$--$4.1$ percentage points in $\mathrm{mAP}\_{50}$ relative to FP16 execution.
