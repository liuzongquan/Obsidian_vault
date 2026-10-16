---
title: "Imagining Goals with Geometric Horizon Models for Policy Generalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19129"
tags: ["TD-Aug", "几何地平线模型", "策略泛化"]
---

# Imagining Goals with Geometric Horizon Models for Policy Generalization

提出TD-Aug从几何地平线模型采样新目标，提升目标条件BC策略的组合泛化。

[阅读原文](https://arxiv.org/abs/2610.19129)

## 内容

arXiv:2610.19129v1 Announce Type: cross
Abstract: Training from offline data has allowed for substantial progress in domains such as robotics, leading to general-purpose policies that can be easily applied zero-shot or efficiently finetuned for downstream tasks. However, these policies can still have poor generalization, both due to the choice of modeling objective and from learning from a static dataset. In this work, we focus on the challenging task of zero-shot goal generalization, where a policy is evaluated on unseen tasks that require combining its existing knowledge (compositional generalization). An avenue for improving a policy's generalization is by generating new experience with world models; however, such generation has proven difficult for longer horizons. Thus, to alleviate this issue, we propose TD-Aug, which samples from a geometric horizon model and allows for directly imagining novel outcomes that can be achieved by composing existing knowledge. We demonstrate that training on these future outcomes as goals for goal-conditioned BC policies significantly improves generalization in stitching-based OGBench tasks.
