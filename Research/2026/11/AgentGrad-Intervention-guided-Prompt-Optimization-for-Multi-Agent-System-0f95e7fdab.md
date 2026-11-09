---
title: "AgentGrad: Intervention-guided Prompt Optimization for Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.08572"
tags: ["AgentGrad", "多智能体", "提示优化"]
---

# AgentGrad: Intervention-guided Prompt Optimization for Multi-Agent Systems

用逐智能体干预定位失效agent并聚类语义文本梯度，五个MAS基准达SOTA且优化耗时降2.5倍。

[阅读原文](https://arxiv.org/abs/2609.08572)

## 内容

arXiv:2609.08572v3 Announce Type: replace
Abstract: Large language model (LLM)-based multi-agent systems (MAS) achieve strong performance by employing specialized multiple agents, yet their performance depends on the prompt design of each agent. For MAS prompt optimization, textual gradient methods that guide prompt updates using natural-language feedback have emerged as a leading paradigm. In this paper, we identify limitations in two stages of existing textual gradient approaches: gradient extraction and gradient aggregation. In gradient extraction, previous works select a prompt to update without verifying whether modifying it resolves the failure, and derive gradients without agent-level supervision over the corresponding agent's intermediate output. In gradient aggregation, individual gradients are randomly grouped and concatenated, often mixing unrelated failure modes and producing prompts that fail to generalize. To address these limitations, we propose AgentGrad, a prompt optimization framework for multi-agent systems based on sequential intervention and semantic textual gradient abstraction. For each failure, sequential intervention injects a hint into one agent at a time to identify the target agent whose modification resolves the failure. The modified output of the target agent then serves as agent-level supervision for extracting a fine-grained gradient. Semantic textual gradient abstraction clusters semantically similar gradients to prevent mixing unrelated failure modes, and abstracts each cluster into a generalized gradient that captures the shared corrective pattern. Experimental results show that AgentGrad achieves state-of-the-art performance across five MAS benchmarks while reducing wall-clock optimization time by 2.5 times and optimization cost by 21.8% on average compared to the next-best baselines. Our code is available at https://github.com/mlvlab/AgentGrad.
