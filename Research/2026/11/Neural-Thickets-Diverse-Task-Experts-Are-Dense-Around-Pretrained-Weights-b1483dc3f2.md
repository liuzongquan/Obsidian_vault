---
title: "Neural Thickets: Diverse Task Experts Are Dense Around Pretrained Weights"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.12228"
tags: ["Neural Thickets", "后训练", "参数扰动"]
---

# Neural Thickets: Diverse Task Experts Are Dense Around Pretrained Weights

发现大模型预训练权重邻域密集分布任务专家，随机扰动加多数投票可媲美PPO/GRPO。

[阅读原文](https://arxiv.org/abs/2603.12228)

## 内容

arXiv:2603.12228v2 Announce Type: replace-cross
Abstract: Pretraining produces a learned parameter vector that is typically treated as a starting point for further iterative adaptation. In this work, we instead view the outcome of pretraining as a distribution over parameter vectors, whose support already contains task-specific experts. We show that in small models such expert solutions occupy a negligible fraction of the volume of this distribution, making their discovery reliant on structured optimization methods such as gradient descent. In contrast, in large, well-pretrained models the density of task-experts increases dramatically, so that diverse, task-improving specialists populate a substantial fraction of the neighborhood around the pretrained weights. Motivated by this perspective, we explore a simple, fully parallel post-training method that samples $N$ parameter perturbations at random, selects the top $K$, and ensembles predictions via majority vote. Despite its simplicity, this approach is competitive with standard post-training methods such as PPO, GRPO, and ES for contemporary large-scale models.
