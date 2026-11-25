---
title: "Multiscale Aggregated Hierarchical Attention (MAHA): A Constrained and Consensus-Based Approach to Efficient Contextual Modeling in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.14925"
tags: ["MAHA", "分层注意力", "长上下文"]
---

# Multiscale Aggregated Hierarchical Attention (MAHA): A Constrained and Consensus-Based Approach to Efficient Contextual Modeling in Large Language Models

提出MAHA多尺度分层注意力，在N=4096时减少66.8%注意力分数计算并保持竞争力。

[阅读原文](https://arxiv.org/abs/2512.14925)

## 内容

arXiv:2512.14925v3 Announce Type: replace
Abstract: The quadratic computational complexity of Multi-Head Self-Attention (MHSA) remains a fundamental bottleneck in scaling Large Language Models (LLMs) for long-context tasks. While sparse and linearized attention mechanisms attempt to mitigate this, they often compromise the representation of global dependencies or fail to capture multiscale semantic granularity effectively. In this paper, we propose Multiscale Aggregated Hierarchical Attention (MAHA), a novel architectural framework that reformulates the attention mechanism through hierarchical decomposition and explicitly constrained aggregation. Unlike conventional approaches that treat token interactions at a single resolution, MAHA dynamically partitions the input sequence into hierarchical scales via learnable downsampling operators. The aligned scale outputs are combined either by softmax-normalized weights on the probability simplex or by a fixed number of differentiable consensus updates based on scale-to-consensus discrepancy. The latter is a game-inspired update and is not claimed to compute a Nash equilibrium. Implemented within a hybrid dilated-convolutional transformer backbone, MAHA enables end-to-end training. With four compressed scales and a compression ratio of two, MAHA requires 66.8% fewer attention-score computations than full-resolution attention at every sequence length (5.57M versus 16.8M per head at N=4096), and single-run benchmark experiments indicate downstream performance competitive with standard attention. This work offers a scalable multiscale solution for next-generation LLMs.
