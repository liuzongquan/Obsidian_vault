---
title: "Drop the Details, Get the Gist: Dynamic Conceptual Representation for Video Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36832"
tags: ["概念瓶颈", "视频识别", "时序概念"]
---

# Drop the Details, Get the Gist: Dynamic Conceptual Representation for Video Recognition

将概念瓶颈模型扩展到过程视频，用片段概念序列和Transformer分类，发现粗粒度概念已足够。

[阅读原文](https://arxiv.org/abs/2610.36832)

## 内容

arXiv:2610.36832v1 Announce Type: new
Abstract: Concept Bottleneck Models (CBMs), which route predictions through a layer of human-interpretable concepts, have substantially improved the interpretability of visual classification by exposing an explicit, language-based rationale for each prediction. Most existing work focuses on static images, and temporal dynamics in videos have been underexplored in conceptual representation. We propose a framework that extends concept-based image recognition to procedural video understanding. It represents a multi-step video as a temporal sequence of segment-level concept score vectors and feeds this sequence into a Transformer encoder to predict the class label. We also explore a way to estimate the contribution of each concept for further interpretability. We evaluated three concept sets of different granularities on cooking and household-activity videos and found that coarser-grained concepts are sufficient for classifying these videos, which implies that fine-grained textual descriptions may be unnecessary.
