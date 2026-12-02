---
title: "Ranking and Partitioning of Attention Heads for Sparse and Continual Reinforcement Learning Fine-tuning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.21336"
tags: ["注意力头排序", "稀疏微调", "持续学习"]
---

# Ranking and Partitioning of Attention Heads for Sparse and Continual Reinforcement Learning Fine-tuning

按梯度范数对注意力头排序做稀疏微调，并按任务划分注意力头，缓解持续学习中的跨任务干扰。

[阅读原文](https://arxiv.org/abs/2610.21336)

## 内容

arXiv:2610.21336v2 Announce Type: replace-cross
Abstract: We study sparse and continual reinforcement learning fine-tuning of language models through attention-head ranking and partitioning. For sparse learning, we rank attention heads by gradient norm to identify a small subset of heads that can be trained effectively. For continual learning, we partition heads across tasks to reduce cross-task interference and preserve previously learned capabilities. Theoretically, we relate gradient norm to training effectiveness, and further characterize why sparse, separated head updates can remain stable. Empirically, across math, instruction-following, and coding tasks, tuning higher-ranked heads consistently outperforms tuning lower-ranked ones while often matching denser baselines, and head partitioning improves retention while preserving adaptation to new tasks.
