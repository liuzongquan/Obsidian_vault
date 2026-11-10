---
title: "Weakly Supervised Segmentation as Semantic-Based Regularization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13674"
tags: ["弱监督分割", "模糊逻辑", "SAM"]
---

# Weakly Supervised Segmentation as Semantic-Based Regularization

用可微模糊逻辑把弱标注与先验统一为连续约束微调SAM，提升伪标签与分割精度。

[阅读原文](https://arxiv.org/abs/2605.13674)

## 内容

arXiv:2605.13674v3 Announce Type: replace-cross
Abstract: Weakly supervised semantic segmentation (WSSS) trains dense pixel-level segmentation models from partial or coarse annotations such as bounding boxes, scribbles, or image-level tags. While recent work leverages foundation models such as the Segment Anything Model (SAM) to generate pseudo-labels, these approaches typically depend on heuristic prompt choices and offer limited ways to incorporate prior knowledge or heterogeneous labels. We address this gap by taking a neurosymbolic perspective: integrating differentiable fuzzy logic with deep segmentation models. Weak annotations and domain-specific priors are unified as continuous logical constraints that fine-tune SAM under weak supervision. The refined foundation model then produces improved pseudo-labels, from which we train a second-stage prompt-free segmentation model. Experiments on Pascal VOC 2012 and the REFUGE2 optic disc/cup segmentation dataset show that our logic-guided fine-tuning yields higher-quality pseudo-labels, leading to state-of-the-art segmentation accuracy that often exceeds densely supervised baselines.
