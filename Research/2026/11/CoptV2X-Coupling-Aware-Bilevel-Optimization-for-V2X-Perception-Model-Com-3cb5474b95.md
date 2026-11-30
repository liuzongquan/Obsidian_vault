---
title: "CoptV2X: Coupling-Aware Bilevel Optimization for V2X Perception Model Compression and Backend Scheduling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37501"
tags: ["CoptV2X", "V2X感知", "模型压缩"]
---

# CoptV2X: Coupling-Aware Bilevel Optimization for V2X Perception Model Compression and Backend Scheduling

提出耦合感知的双层优化框架CoptV2X，联合搜索压缩配置与后端执行调度，精度损失约束下延迟与能耗平均降28.03%与32.94%。

[阅读原文](https://arxiv.org/abs/2611.37501)

## 内容

arXiv:2611.37501v1 Announce Type: new
Abstract: Cooperative vehicle-to-everything (V2X) perception extends sensing coverage, but deploying its computationally demanding models on resource-constrained edge devices requires balancing accuracy, latency, and energy consumption. Model compression and backend scheduling are often optimized separately, even though pruning and quantization reshape operators and execution paths, while backend capabilities determine whether those changes yield deployment gains. We present CoptV2X, a coupling-aware bilevel optimization framework that coordinates hardware-aware compression search with candidate-specific execution-schedule optimization. Computation-graph dependencies and hardware capabilities jointly define a compact feasible search space. Within this space, an outer loop explores pruning and quantization configurations, an inner loop tunes backend execution, and multi-metric cost models prioritize promising candidates under a limited hardware-measurement budget. Measured results feed back into subsequent search rounds. We evaluate three representative cooperative-perception models on DAIR-V2X and OPV2V, using 1,789 and 2,170 evaluation samples, respectively, across NVIDIA H800 and Jetson AGX Orin platforms. Under an accuracy-loss budget of $\Delta\mathrm{AP}\_{70}\leq0.10$, CoptV2X reduces latency and energy consumption by 28.03\% and 32.94\% on average, respectively, over the strongest feasible decoupled baseline across the two H800 backend profiles, while achieving an average inference speedup of $12.94\times$ over the original deployments on Jetson AGX Orin. These results demonstrate the value of jointly optimizing model compression and backend execution for efficient V2X perception deployment.
