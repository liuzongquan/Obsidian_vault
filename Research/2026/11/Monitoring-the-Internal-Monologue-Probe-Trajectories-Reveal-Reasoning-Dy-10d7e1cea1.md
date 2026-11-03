---
title: "Monitoring the Internal Monologue: Probe Trajectories Reveal Reasoning Dynamics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18549"
tags: ["探针轨迹", "推理动态", "安全监控"]
---

# Monitoring the Internal Monologue: Probe Trajectories Reveal Reasoning Dynamics

用探针轨迹刻画推理模型内部思维动态，薄弱场景平均提升21.7 AUROC。

[阅读原文](https://arxiv.org/abs/2605.18549)

## 内容

arXiv:2605.18549v2 Announce Type: replace
Abstract: Large Reasoning Models (LRMs) introduce new opportunities for safety monitoring through their Chain-of-Thought (CoT) reasoning. However, CoT is not always faithful to the model's final output, undermining its reliability as a monitoring tool. To address this, we investigate the hidden representations of LRMs to determine whether future behavior can be predicted from prompt and CoT representations. By evaluating a probe at each generated token, we construct a probe trajectory, the continuous evolution of a concept's probability across the reasoning process. To characterize these temporal dynamics, we extract signal-processing features that capture volatility, trend, and steady-state behavior. We find that trajectory features help precisely where the static probe is weakest, adding 21.7 AUROC points on average, and improving in every such case where that probe falls below 70. We also present two methodological insights. First, template-based training data achieves near-parity with dynamically generated model responses, eliminating the need for a costly initial inference and labeling. Second, the use of a pooling operation is necessary: last-token methods achieve poor performance, whereas average and max pooling achieve 78.5% to 97.4% AUROC and yield stable probe trajectories. Across seven reasoning models from three families and six evaluation datasets, we find probe trajectories to be a promising signal for monitoring model behavior.
Warning: This article contains potentially harmful content.
