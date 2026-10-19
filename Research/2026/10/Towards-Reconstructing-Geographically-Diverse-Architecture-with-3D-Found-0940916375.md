---
title: "Towards Reconstructing Geographically Diverse Architecture with 3D Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22514"
tags: ["ArchWorld", "3D基础模型", "地理差异"]
---

# Towards Reconstructing Geographically Diverse Architecture with 3D Foundation Models

发布具地理覆盖的建筑地标3D基准ArchWorld，误差分析显示3D基础模型表现存在区域差异并提出改进干预方案。

[阅读原文](https://arxiv.org/abs/2610.22514)

## 内容

arXiv:2610.22514v1 Announce Type: new
Abstract: Internet-scale photo collections of real-world landmarks have driven progress in 3D computer vision yet remain highly challenging for modern 3D foundation models (3DFMs) that estimate scene structure in a single feed-forward pass. In this work, we introduce ArchWorld, a benchmark of 3D architectural landmarks with high geographic coverage and rich metadata. We use this benchmark to conduct a thorough error analysis of current 3DFMs to understand where they fall short and how they can be improved. We examine socially relevant disparities in model error and find that model performance varies by geographic region; however, unlike typical fairness regimes, the trends only partially match training data representation. Our investigation reveals that the observed geographic disparities reflect not only differences in data representation and scene size but also differences in region-specific architectural features and background distractors that make scenes from different regions inherently vary in difficulty. Leveraging insights from these model failings, we introduce an intervention scheme that improves 3DFM performance while simultaneously reducing geographic disparities.
