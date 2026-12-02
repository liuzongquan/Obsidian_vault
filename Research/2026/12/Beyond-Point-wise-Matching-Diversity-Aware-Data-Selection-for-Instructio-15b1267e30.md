---
title: "Beyond Point-wise Matching: Diversity-Aware Data Selection for Instruction Tuning via Gradient Subspace Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01578"
tags: ["GSO-DDS", "指令微调数据选择", "梯度子空间"]
---

# Beyond Point-wise Matching: Diversity-Aware Data Selection for Instruction Tuning via Gradient Subspace Optimization

提出基于梯度子空间优化的数据选择框架GSO-DDS，仅用5%指令数据即在MMLU、TyDiQA、BBH上优于现有方法。

[阅读原文](https://arxiv.org/abs/2612.01578)

## 内容

arXiv:2612.01578v1 Announce Type: cross
Abstract: Targeted data selection is crucial for improving the performance of instruction tuning. Existing gradient-based selection methods can effectively estimate sample importance, yet they suffer from either validation gradient distribution shift in influence estimation or the point-wise ranking strategy that neglects sample diversity. To address these issues, we propose GSO-DDS, a Data Selection framework based on Gradient Subspace Optimization. Specifically, during the influence estimation stage, we construct an augmented gradient matrix by applying controlled perturbations to validation gradients and obtain a more stable gradient representation to measure the alignment between training samples and the target task. Furthermore, we reformulate traditional point-wise ranking as diversity-aware set optimization, introduce a Facility Location function to measure the coverage of candidate data, and adopt a greedy algorithm to maximize marginal gains, reducing data redundancy while preserving high influence. Experiments on multiple benchmarks, including MMLU, TyDiQA, and BBH, demonstrate that GSO-DDS outperforms existing state-of-the-art data selection methods under the same data budget. With only 5\% of the instruction data, GSO-DDS still achieves better task performance, demonstrating its effectiveness for efficient instruction tuning. We will release the Code upon acceptance.
