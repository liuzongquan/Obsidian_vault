---
title: "TAPIOCA: Why Task- Aware Pruning Improves OOD model Capability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14738"
tags: ["TAPIOCA", "任务感知剪枝", "OOD泛化"]
---

# TAPIOCA: Why Task- Aware Pruning Improves OOD model Capability

解释任务感知层剪枝为何提升OOD表现：移除放大分布偏移的层，使表示几何重新对齐。

[阅读原文](https://arxiv.org/abs/2605.14738)

## 内容

arXiv:2605.14738v4 Announce Type: replace-cross
Abstract: Recent work [Peer et al., 2022, Naim et al., 2026b] has shown that task-aware layer pruning can improve model performance on particular tasks. We investigate when and why such improvements occur, using small transformers trained from scratch as testbeds on controlled polynomial regression tasks, then confirming our findings on large language models (LLMs). In both cases, such pruning yields no increase in accuracy on in-distribution (ID) data but consistently improves out- of-distribution (OOD) performance and generalizes such gains across multiple distribution shifts. We offer a geometric explanation of this phenomenon. Each task with an ID distribution induces a task-adapted geometry. OOD inputs induce layerwise norm, pairwise-distance and variance structure profiles that can devi- ate from the corresponding ID profiles. Task-aware pruning identifies layers that amplify this distortion; removing these layers shifts OOD profiles toward those of the adapted distribution. We provide causal evidence that this geometric re- alignment improves OOD performance through controlled distribution shifts and residual-scaling interventions. This behavior is consistent across model scales.
