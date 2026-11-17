---
title: "Scaling Retrieval-Augmented Reasoning with Parallel Search and Explicit Merging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13534"
tags: ["MultiSearch", "并行检索", "RAG推理"]
---

# Scaling Retrieval-Augmented Reasoning with Parallel Search and Explicit Merging

提出MultiSearch强化学习框架，每步多视角并行检索并显式合并信息，七个基准上提升检索信噪比与推理表现。

[阅读原文](https://arxiv.org/abs/2605.13534)

## 内容

arXiv:2605.13534v2 Announce Type: replace
Abstract: Deep search agents have proven effective in enhancing LLMs by retrieving external knowledge during multi-step reasoning. However, existing methods often generate a single query for retrieval at each reasoning step, limiting information coverage and introducing high noise. This may result in low signal-to-noise ratios (SNR) during search, degrading reasoning accuracy and leading to unnecessary reasoning steps. In this paper, we introduce MultiSearch, an RL-based framework that addresses these limitations through multi-query retrieval and explicit merging of retrieved information. At each reasoning step, MultiSearch generates queries from multiple perspectives and retrieves external information in parallel, expanding the scope of relevant information and mitigating the reliance on any single retrieval result. Then, the agent consolidates and refines retrieved information at the merging process, improving the SNR and ensuring more accurate reasoning. Additionally, we propose a reinforcement learning framework with a multi-process reward design to optimize agents for both multi-query retrieval and information consolidation. Extensive experiments on seven benchmarks demonstrate that MultiSearch outperforms baseline methods, enhancing the SNR of retrieval and improving reasoning performance in question-answering tasks.
