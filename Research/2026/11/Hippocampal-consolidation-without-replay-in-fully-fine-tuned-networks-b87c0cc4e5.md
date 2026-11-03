---
title: "Hippocampal consolidation without replay in fully fine-tuned networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01952"
tags: ["海马体记忆", "无回放", "持续学习"]
---

# Hippocampal consolidation without replay in fully fine-tuned networks

提出训练期海马体记忆索引突触输入几何并限制参数移动，使全量微调网络无需跨任务回放即可持续学习。

[阅读原文](https://arxiv.org/abs/2611.01952)

## 内容

arXiv:2611.01952v1 Announce Type: new
Abstract: Networks that keep learning overwrite what they know. Prevailing remedies replay stored data, distil from old models or freeze the backbone. The brain suggests a different division of labour: the hippocampus indexes where experience lies in cortex while the cortex keeps learning. We show that this division lets a fully trainable network keep learning without cross-task replay, a teacher or inference-time memory. After each task, a training-only hippocampal memory indexes the input geometry of every group of synapses sharing an input, residual energy included, and limits each synapse's movement per direction before and after the optimizer. This class-free geometry carries most of the protection; with conflict detection on top, the method cuts absorption of established classes by near-duplicates several-fold against every compared method. To our knowledge, this is the first demonstration of one principle keeping whole networks learning across four architecture families and models up to 8 billion parameters. Methods that freeze the backbone hold up only as far as its representation already separates the classes; here the whole network keeps learning to tell near-duplicates apart, leading the frozen-backbone baseline by 17.5 points on TACRED. Without the memory, much old knowledge stays decodable but beyond the network's reach.
