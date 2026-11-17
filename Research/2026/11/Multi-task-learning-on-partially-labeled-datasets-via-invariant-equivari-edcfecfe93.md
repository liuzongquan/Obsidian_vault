---
title: "Multi-task learning on partially labeled datasets via invariant/equivariant semi-supervised learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17624"
tags: ["FixMatch", "多任务半监督", "Cityscapes"]
---

# Multi-task learning on partially labeled datasets via invariant/equivariant semi-supervised learning

比较不变与等变半监督学习（FixMatch/Dense FixMatch）在部分标注多任务训练中的效果，多数情形优于监督基线。

[阅读原文](https://arxiv.org/abs/2605.17624)

## 内容

arXiv:2605.17624v2 Announce Type: replace
Abstract: We investigate the potential of invariant and equivariant semi-supervised learning for addressing the challenges of training multi-task models on partially labeled datasets with differently structured output tasks. Specifically, we use the popular FixMatch method for invariant semi-supervised learning and its equivariant extension Dense FixMatch. We evaluate their performance on the Cityscapes and BDD100K datasets in the context of the prevalent object detection and semantic segmentation tasks in computer vision. We consider varying sizes of the subsets annotated for each task and different overlaps among them. Our results for both invariant and equivariant semi-supervised learning outperform supervised baselines in most situations, with the most significant improvements observed when fewer labeled samples are available for a task and generally better results for the latter approach. Our study suggests that invariant/equivariant learning is a promising general direction for multi-task learning from limited labeled data.
