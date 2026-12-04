---
title: "Reformulating Neural Operators in $d+1$ Dimensions for Embedding Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.11766"
tags: ["神经算子", "辅助维度", "傅里叶算子"]
---

# Reformulating Neural Operators in $d+1$ Dimensions for Embedding Evolution

引入辅助函数维度将神经算子重构为d+1维，十余个基准上取得最低相对L2误差。

[阅读原文](https://arxiv.org/abs/2505.11766)

## 内容

arXiv:2505.11766v5 Announce Type: replace-cross
Abstract: Neural Operators (NOs) are powerful architectures for learning mappings between function spaces. While most advances focus on refining kernel parameterizations over the $d$-dimensional physical domain, the evolution of lifted embeddings remains underexplored, which often drives models toward computationally expensive embedding-scaling designs to improve approximation.
In this paper, we introduce an auxiliary function dimension that models embedding evolution in operator form, thereby reformulating the NO pipeline in $d+1$ dimensions. We instantiate this framework via Fourier-based operators acting jointly on the physical and auxiliary domains, yielding a basis-diversified auxiliary evolution module as an alternative to brute-force embedding scaling. Across more than ten increasingly challenging benchmarks, ranging from the 1D heat equation to the highly nonlinear 3D Rayleigh-Taylor instability, our model consistently achieves the lowest relative $L\_2$ error among the evaluated baselines. Crucially, this advantage is empirically supported by (1) controlled budget-aware comparisons against scaled and ablated baselines; (2) robustness under mixed-resolution training and super-resolution inference; and (3) zero-shot generalization to unseen temporal regimes. In addition, we present a broader set of design choices for lifting and recovery operators, demonstrating their impact on our model's predictive performance.
