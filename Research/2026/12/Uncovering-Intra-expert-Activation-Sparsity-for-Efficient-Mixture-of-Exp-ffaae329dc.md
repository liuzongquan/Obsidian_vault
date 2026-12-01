---
title: "Uncovering Intra-expert Activation Sparsity for Efficient Mixture-of-Expert Model Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08575"
tags: ["MoE", "专家内稀疏", "vLLM加速2.3倍"]
---

# Uncovering Intra-expert Activation Sparsity for Efficient Mixture-of-Expert Model Execution

发现预训练MoE模型存在高达90%的专家内激活稀疏，改造vLLM后MoE层执行提速2.3倍、端到端1.37倍。

[阅读原文](https://arxiv.org/abs/2605.08575)

## 内容

arXiv:2605.08575v2 Announce Type: replace-cross
Abstract: Mixture of Experts (MoE) architecture has become the standard for state-of-the-art large language models, owing to its computational efficiency through sparse expert activation. However, sparsity through finer expert granularity is becoming increasingly difficult to achieve due to fundamental training challenges such as expert collapse and load imbalance. In this work, we explore and leverage intra-expert activation sparsity as a complementary and underexplored dimension of sparsity in MoE models. Surprisingly, substantial intra-expert sparsity is readily available in off-the-shelf pre-trained MoE models, providing up to 90% sparsity on top of existing inter-expert sparsity of the routed experts without significant accuracy loss. We explore intra-expert activation sparsity across six open-source MoE models ranging from 1B to 397B parameters, and extend the MoE execution pipeline of vLLM to leverage intra-expert activation sparsity while preserving the existing MoE layer optimizations, achieving up to 2.3x speedup in MoE layer execution and 1.37x end-to-end speedup compared to the dense vLLM baseline.
