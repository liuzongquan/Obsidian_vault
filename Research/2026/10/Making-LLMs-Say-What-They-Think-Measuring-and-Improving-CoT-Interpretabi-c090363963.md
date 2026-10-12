---
title: "Making LLMs Say What They Think: Measuring and Improving CoT-Interpretability Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.38972"
tags: ["CoT可解释性", "CIA指标", "参数忠实"]
---

# Making LLMs Say What They Think: Measuring and Improving CoT-Interpretability Alignment

提出CIA指标衡量思维链与内部推理策略一致性，发现LLM对齐有限，并通过后训练提升参数忠实性。

[阅读原文](https://arxiv.org/abs/2609.38972)

## 内容

arXiv:2609.38972v2 Announce Type: replace-cross
Abstract: Chain-of-thought (CoT) traces often serve as a proxy for how Large Language Models (LLMs) arrive at their answers. However, growing evidence shows that models' CoT often fails to reflect their internal computations and can be changed without affecting their final answers. In this work, we measure and improve the alignment between the reasoning described in an LLM's CoT and what it computes internally. We propose CoT-Interpretability Alignment (CIA), a metric that measures the agreement between a model's CoT traces and its internal reasoning strategies as detected by interpretability tools. We evaluate CIA on three tasks (two-hop question answering, hint intervention, and integer multiplication) across three LLMs, finding that LLMs exhibit limited alignment across all tasks (44.8-75.9%). We then experiment with improving CIA via post-training, setting both the task accuracy and parametric faithfulness signals as a reward. Experiments show that we can substantially improve CoT parametric faithfulness while maintaining or improving the task accuracy. We provide rich analysis, such as their generalization patterns. Our work provides both a framework for auditing CoT parametric faithfulness and a pathway toward making models' explicit reasoning more trustworthy. Code and data are available at https://github.com/yihuaihong/CIA-minimal-repro.
