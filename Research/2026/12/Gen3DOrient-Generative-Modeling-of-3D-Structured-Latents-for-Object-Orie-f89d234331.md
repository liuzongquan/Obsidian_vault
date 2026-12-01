---
title: "Gen3DOrient: Generative Modeling of 3D-Structured Latents for Object Orientation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39378"
tags: ["Gen3DOrient", "物体朝向", "生成式潜变量"]
---

# Gen3DOrient: Generative Modeling of 3D-Structured Latents for Object Orientation

提出Gen3DOrient学习规范对齐的3D结构潜变量，用流匹配从单图生成表示，在零样本朝向估计上泛化到未见物体。

[阅读原文](https://arxiv.org/abs/2611.39378)

## 内容

arXiv:2611.39378v1 Announce Type: new
Abstract: Analysis-by-synthesis has long been a fundamental approach to 3D perception, enabling geometric reasoning by rendering and comparing hypotheses against visual observations. However, its reliance on explicit 3D representations and rendering assumptions has limited its applicability to diverse, unseen objects. Recent advances in visual foundation models and generative modeling offer an opportunity to revisit this classical paradigm. In this paper, we propose Gen3DOrient, a generative approach to 3D object parsing through canonically aligned, 3D-structured latents. Instead of directly predicting geometric annotations, Gen3DOrient learns canonical 3D feature volumes from multi-view images through differentiable feature rendering supervision. Then we train an image-conditioned flow matching model to generate these representations from a single image. The resulting latents enable analysis-by-synthesis in feature space, where object orientations are inferred through render-and-compare optimization. We evaluate Gen3DOrient on zero-shot absolute orientation and relative rotation estimation across diverse out-of-distribution benchmarks, demonstrating strong generalization to unseen objects and visual domains.
