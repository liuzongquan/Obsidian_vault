---
title: "Learning to Group and Order: Cross-Instance Self-Supervised RL for Vision-Centric MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00892"
tags: ["GO-SSL", "自监督RL", "跨实例拼图"]
---

# Learning to Group and Order: Cross-Instance Self-Supervised RL for Vision-Centric MLLMs

论文提出跨实例自监督强化学习GO-SSL，通过混合两实例局部元素的分组与排序任务提升多模态大模型视觉细粒度理解。

[阅读原文](https://arxiv.org/abs/2611.00892)

## 内容

arXiv:2611.00892v1 Announce Type: new
Abstract: Reinforcement learning (RL) post-training has become an important paradigm for improving multimodal large language models (MLLMs), especially with automatically verifiable rewards. Self-supervised visual pretext tasks provide such rewards without human annotations. However, existing methods mainly exploit within-instance structure, offering limited supervision for cross-instance discrimination and fine-grained comparison. We introduce Group-and-Order Self-Supervised Reinforcement Learning (GO-SSL), a cross-instance jigsaw framework for vision-centric MLLM post-training. Given two visual instances, GO-SSL mixes their local elements and trains the model to group them by instance of origin while recovering the order within each group, coupling instance-level comparison with spatial, temporal, or geometric structure recovery. This paired formulation turns the same unlabeled data into richer verifiable supervision through diverse pairings, shuffles, and a random-to-hard curriculum. We instantiate GO-SSL mainly on cross-image jigsaw tasks and further extend it to 3D depth and video temporal ordering. Across diverse benchmarks, GO-SSL consistently improves over the base MLLM and prior self-supervised post-training baselines, with clear gains in fine-grained perception and spatial understanding. Further evaluations across model scales and families support its generality. These results suggest that cross-instance comparison provides a useful self-supervised RL signal for improving transferable visual understanding in MLLMs. Code is available at https://github.com/SEU-VIPGroup/GO-SSL.
