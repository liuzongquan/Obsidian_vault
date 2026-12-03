---
title: "ICCF: Learning In Context Consistent Features via Discriminative Objective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03826"
tags: ["ICCF", "上下文一致特征", "多视图"]
---

# ICCF: Learning In Context Consistent Features via Discriminative Objective

提出ICCF融合语义与几何特征，学习上下文内3D一致且具判别性的特征。

[阅读原文](https://arxiv.org/abs/2612.03826)

## 内容

arXiv:2612.03826v1 Announce Type: cross
Abstract: Modern computer vision and scene understanding has been heavily influenced by potent image encoders, such as DINO family. Outside of high level tasks, they become important part of multi-view geometry estimation models. While very capable, reliable scene understanding requires the model to be able to infer using context rather than single view. In this work, we introduce a framework for fusing semantic and geometric features from 2D visual model and reconstruction model respectively, to obtain in context 3D consistent features. Through our discriminative objective, we train small neural network to learn features that are both locally distinctive and 3D consistent within context window. At the same time, learned features are enforced to stay aligned with the feature space of original image encoder to retain their high level properties. Our method is causal by design and can be trained in self-supervised regime, providing needed flexibility. To demonstrate capabilities of our approach, we evaluate it on the comprehensive set of experiments spanning: feature matching, label propagation, segmentation, 3D lifting and camera pose estimation. Across those, our method produces informative features that can be reliably correlated across context, working in both 2D and 3D regime. The project page is available under: https://swirtab.github.io/ICCF/
