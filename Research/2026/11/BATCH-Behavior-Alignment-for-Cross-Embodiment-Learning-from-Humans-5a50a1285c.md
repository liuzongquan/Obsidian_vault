---
title: "BATCH: Behavior Alignment for Cross-Embodiment Learning from Humans"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10148"
tags: ["BATCH", "跨具身学习", "行为对齐"]
---

# BATCH: Behavior Alignment for Cross-Embodiment Learning from Humans

提出BATCH跨具身框架，以循环一致性学习人机行为对应关系，提升真实操作任务的泛化能力。

[阅读原文](https://arxiv.org/abs/2611.10148)

## 内容

arXiv:2611.10148v1 Announce Type: cross
Abstract: Human demonstrations provide a scalable source of diverse manipulation data, but leveraging them for robot learning remains challenging due to differences in embodiment, viewpoint, action spaces, and temporal structure. We introduce BATCH, a cross-embodiment learning framework that explicitly aligns human and robot behaviors. BATCH learns self-supervised temporal representations with a cycle-consistency objective to establish cross-embodiment correspondences without manual annotation. We further introduce two complementary training objectives that leverage these correspondences within an autoregressive videoaction diffusion model: behavior-aligned co-training and human-to-robot style transfer. On real-world manipulation tasks, BATCH improves generalization to unseen task configurations compared with training on unaligned data and prior cross-embodiment baselines, with additional gains from the style-transfer objective. Our results demonstrate that explicit behavior alignment enables more effective transfer from human demonstrations to robot policies.
