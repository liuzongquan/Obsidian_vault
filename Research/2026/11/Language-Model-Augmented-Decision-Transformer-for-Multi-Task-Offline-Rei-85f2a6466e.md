---
title: "Language Model Augmented Decision Transformer for Multi-Task Offline Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04031"
tags: ["LaMA-DT", "离线强化学习", "轨迹增广"]
---

# Language Model Augmented Decision Transformer for Multi-Task Offline Reinforcement Learning

用单一LLM同时做任务对齐轨迹增广与语言条件Decision Transformer，多任务离线RL低数据场景持续领先。

[阅读原文](https://arxiv.org/abs/2611.04031)

## 内容

arXiv:2611.04031v1 Announce Type: new
Abstract: Offline multi-task reinforcement learning (MTRL) aims to learn a unified policy from heterogeneous offline datasets that generalizes across tasks. However, existing offline MTRL methods often struggle with two fundamental issues: severe per-task data scarcity and limited cross-task generalization. In this paper, we propose Language-Model Augmented Decision Transformer (LaMA-DT), a unified sequence-modeling framework that leverages a single large language model (LLM) for both trajectory augmentation and multi-task policy learning. LaMA-DT uses natural-language task descriptions to guide task-aligned trajectory augmentation through a set of supervised generation and alignment objectives, and incorporates a scoring-and-filtering mechanism to retain high-quality augmented trajectories. The same LLM is then repurposed as a language-conditioned Decision Transformer and fine-tuned on a mixture of real and augmented data. Experiments on Meta-World and MuJoCo multi-task benchmarks demonstrate that LaMA-DT consistently outperforms competitive baselines, particularly in low-data regimes, showing that language-guided data augmentation substantially improves cross-task generalization.
