---
title: "Simplifying Multi-Task Architectures Through Task-Specific Normalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.20420"
tags: ["TSσBN", "多任务学习", "归一化"]
---

# Simplifying Multi-Task Architectures Through Task-Specific Normalization

提出任务特定Sigmoid批归一化TSσBN，以软容量分配提升多任务学习稳定性与参数效率。

[阅读原文](https://arxiv.org/abs/2512.20420)

## 内容

arXiv:2512.20420v2 Announce Type: replace-cross
Abstract: Multi-task learning (MTL) aims to leverage shared knowledge across tasks to improve generalization and parameter efficiency, yet balancing resources and mitigating interference remain open challenges. Architectural solutions often introduce elaborate task-specific modules or routing schemes, increasing complexity and overhead. In this work, we show that normalization layers alone offer a remarkably effective and underexplored mechanism for addressing these challenges. Simply replacing shared normalization with task-specific variants already yields competitive performance, suggesting that elaborate task-specific modules are not always required. Building on this insight, we propose Task-Specific Sigmoid Batch Normalization (TS$\sigma$BN), which combines bounded normalization with discriminative learning rates, enabling soft capacity allocation while fully sharing feature extractors. TS$\sigma$BN improves stability across CNNs and Transformers, matching or exceeding performance on NYUv2, Cityscapes, CelebA, and PascalContext, while remaining highly parameter-efficient. Moreover, its learned gates provide a natural framework for analyzing MTL dynamics, offering interpretable insights into capacity allocation, filter specialization, and task relationships. Our findings suggest that task-specific normalization offers a simple, interpretable, and efficient alternative to more complex MTL architectures. Code is available at https://github.com/xapharius/TSsNorm
