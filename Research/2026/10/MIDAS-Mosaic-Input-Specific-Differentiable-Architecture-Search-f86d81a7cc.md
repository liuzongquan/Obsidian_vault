---
title: "MIDAS: Mosaic Input-Specific Differentiable Architecture Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.17700"
tags: ["MIDAS", "可微分NAS", "逐Patch参数"]
---

# MIDAS: Mosaic Input-Specific Differentiable Architecture Search

MIDAS用自注意力生成输入相关架构参数替代DARTS静态参数，CIFAR-10达97.42%。

[阅读原文](https://arxiv.org/abs/2602.17700)

## 内容

arXiv:2602.17700v2 Announce Type: replace-cross
Abstract: Differentiable Neural Architecture Search (NAS) provides efficient, gradient-based methods for automatically designing neural networks, yet its adoption remains limited in practice. We present MIDAS, an approach that modernizes DARTS by replacing static architecture parameters with dynamic, input-specific parameters computed via self-attention. To improve robustness, MIDAS (i) localizes the architecture selection by computing it separately for each spatial patch of the activation map, and (ii) introduces a parameter-free, topology-aware search space that models the two-edge node topology during search. We evaluate MIDAS on the DARTS, NAS-Bench-201, and RDARTS search spaces. In DARTS, it reaches 97.42% top-1 on CIFAR-10 and 83.38% on CIFAR-100. In NAS-Bench-201, it discovers optimal or near-optimal architectures. In RDARTS, it achieves the best reported performance among the compared methods on two of four search spaces on CIFAR-10. We further analyze why MIDAS works, showing that patchwise attention improves discrimination among candidate operations and that the resulting input-specific parameter distributions are class-aware.
