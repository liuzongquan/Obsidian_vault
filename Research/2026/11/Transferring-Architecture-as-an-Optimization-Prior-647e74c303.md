---
title: "Transferring Architecture as an Optimization Prior"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34816"
tags: ["初始化对齐", "优化先验", "跨架构迁移"]
---

# Transferring Architecture as an Optimization Prior

论文将网络初始几何视为优化先验，通过对齐随机引导网络表示几何实现跨架构性能迁移。

[阅读原文](https://arxiv.org/abs/2611.34816)

## 内容

arXiv:2611.34816v1 Announce Type: cross
Abstract: Initialization determines the optimization "fate" of a model, going far beyond just setting the scale of its weights. It establishes a fundamental initial geometry over the input data, dictating certain aspects such as which examples are considered close and which representations gradient descent will naturally refine first. In this paper, we view the initial geometry of a network as an optimization prior and ask whether a network can change its optimization prior by referencing a completely different architecture. To investigate this question, we use an initialization procedure where a target network is aligned to the representational geometry of a randomly initialized guide network before any downstream training occurs. Crucially, alignment to the guide network cannot transfer learned features, never receives gradients, and does not use labels. We demonstrate that this cross-architecture transfer of "fate" benefits the target network in two key domains: (1) instilling the optimization benefits of depth into shallow networks by aligning them to deeper networks, and (2) transferring representational granularity by using fine-resolution networks to shape the geometry of networks with coarser representations. In both cases, the alignment results in improved downstream performance of the target network. Ultimately, this demonstrates that a model's architectural destiny can be decoupled from its physical structure and explicitly modified at initialization.
