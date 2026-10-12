---
title: "DP-MIND: Differentially private memory-guided Long context Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13132"
tags: ["DP-MIND", "差分隐私", "长上下文"]
---

# DP-MIND: Differentially private memory-guided Long context Inference

提出记忆引导的差分隐私推理框架DP-MIND，本地扰动输入并分块处理，用强化学习在扰动输入上优化记忆构建，将隐私长上下文推理扩展至百万token规模。

[阅读原文](https://arxiv.org/abs/2610.13132)

## 内容

arXiv:2610.13132v1 Announce Type: new
Abstract: LLM-as-a-Service has become a dominant paradigm for accessing large language models without requiring local deployment. However, the process raises severe privacy concerns when user queries may include sensitive or confidential contexts. Differential privacy (DP) provides a principled approach to protecting such inputs, but existing DP inference methods are primarily designed for short- or moderate-context settings and struggle with million-token-scale inputs due to limited context capacity and severe utility degradation under DP perturbation.
In this paper, we propose DP-MIND, a memory-guided framework that scales differentially private inference to million-token contexts. DP-MIND enables private long-context inference by locally perturbing the input and processing it chunk by chunk with a compact memory that preserves task-relevant information across the sequence. To make this memory robust to DP noise, we optimize the memory construction policy directly on perturbed inputs using reinforcement learning, guided by both final answer correctness and memory consistency. We further recover perturbation-corrupted answer spans through a local denoising module without exposing the original context to the external model. We provide theoretical privacy analysis of DP-MIND and further conduct extensive empirical analysis across multiple long-context benchmarks with context lengths up to the million-token scale, demonstrating that DP-MIND consistently outperforms existing DP and long-context inference baselines in both scalability and utility.
