---
title: "Ranking and Partitioning of Attention Heads for Sparse and Continual Reinforcement Learning Fine-tuning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21336"
tags: ["注意力头", "稀疏微调", "持续学习"]
---

# Ranking and Partitioning of Attention Heads for Sparse and Continual Reinforcement Learning Fine-tuning

研究按梯度范数排序并划分注意力头以支持稀疏与持续强化学习微调，高排名头微调优于低排名头并改善任务保持。

[阅读原文](https://arxiv.org/abs/2610.21336)

## 内容

arXiv:2610.21336v1 Announce Type: cross
Abstract: We study sparse and continual reinforcement learning fine-tuning of language models through attention-head ranking and partitioning. For sparse learning, we rank attention heads by gradient norm to identify a small subset of heads that can be trained effectively. For continual learning, we partition heads across tasks to reduce cross-task interference and preserve previously learned capabilities. Theoretically, we relate gradient norm to training effectiveness, and further characterize why sparse, separated head updates can remain stable. Empirically, across math, instruction-following, and coding tasks, tuning higher-ranked heads consistently outperforms tuning lower-ranked ones while often matching denser baselines, and head partitioning improves retention while preserving adaptation to new tasks.
