---
title: "Merge++: Universal Merge Refinement Through Data-Free Checkpoint Inversion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.22886"
tags: ["Merge++", "模型合并", "无数据蒸馏"]
---

# Merge++: Universal Merge Refinement Through Data-Free Checkpoint Inversion

提出Merge++，通过反演专家检查点合成任务代表性图像再蒸馏，可叠加于任意权重空间合并算法，平均提升最高6.6分。

[阅读原文](https://arxiv.org/abs/2609.22886)

## 内容

arXiv:2609.22886v2 Announce Type: replace-cross
Abstract: Model merging consolidates fine-tuned experts into one multi-task model without retraining. All existing data-free methods approach this problem entirely in weight space. Restricted to arithmetic on parameters, these methods never observe how each expert behaves, a signal that only emerges through forward evaluation. Accessing this behavioural signal requires inputs to evaluate on, which the data-free setting prohibits. We propose Merge++, a post-hoc method that inverts the expert checkpoints to synthesise task-representative images and then uses these images to distill the experts into the merged model. Because all experts are distilled into the same weights, the updates induced by the images of different tasks can interfere with one another. To avoid such interference, we constrain the images of each task to the part of its task vector's subspace that is not shared with other tasks. Merge++ requires no data beyond the checkpoints and can be applied on top of any weight-space merging algorithm. It consistently improves merging algorithms ranging from simple task arithmetic to state-of-the-art spectral and optimisation-based methods across three architectures and three task scales, with average gains of up to 6.6 points.
