---
title: "Agentic In-Context Learning: What Algorithms Can Transformers Learn in Closed-Loop Interaction?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.23051"
tags: ["Agentic ICL", "交互学习", "过程奖励"]
---

# Agentic In-Context Learning: What Algorithms Can Transformers Learn in Closed-Loop Interaction?

提出Agentic ICL视角，研究Transformer在闭环交互中可学习哪些主动学习与RL算法。

[阅读原文](https://arxiv.org/abs/2610.23051)

## 内容

arXiv:2610.23051v2 Announce Type: replace
Abstract: The learning algorithm view of in-context learning (ICL) studies how fixed-parameter Transformers learn from supplied examples. Language model agents extend this setting through interaction: their actions determine what evidence enters context next. We call this regime Agentic In-Context Learning (Agentic ICL). Existing studies largely depend on externally supplied contexts or reward-bearing interaction histories, while work on general tool-using agents lacks a learning algorithm view. We represent an interactive learner by its state, update, and decision rule, covering active learning, bandits, and online reinforcement learning (RL). For expressivity, we construct causal Transformers that approximate these algorithms over a finite horizon, and bound the resulting loss in return. For training, we characterize when optimizing process rewards preserves behavior that maximizes the final outcome. Distillation experiments show that Transformers can learn to execute three representative recursions. We then train models from outcome or process rewards without oracle action or state targets, as in RL post-training. Different rewards yield distinct decision policies. Improving the alignment of process supervision with outcome-optimal action preferences shifts learned decisions accordingly. Such behavioral differences persist in a pretrained language model across textual paraphrases.
