---
title: "Modeling Spatial Transformations Instead of Memorizing Transformed Appearances"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03709"
tags: ["TP-INR", "空间变换", "组合泛化"]
---

# Modeling Spatial Transformations Instead of Memorizing Transformed Appearances

系统比较学习外观与空间变换的成本，提出TP-INR显式建模变换参数，提升数据效率并缓解组合泛化失败。

[阅读原文](https://arxiv.org/abs/2612.03709)

## 内容

arXiv:2612.03709v1 Announce Type: new
Abstract: How difficult is it to learn appearance variation versus spatial variation? We systematically compare learning appearance versus spatial-transformations and measure their costs in data efficiency, parameter efficiency, and their generalization ability. We evaluate Vision Transformers, ConvNeXts, Spatial Transformer Networks, and C4 rotation-invariant CNNs. Even with spatial inductive biases and training-time augmentation, classifiers remain substantially less data-efficient than when the applied transformations are known and inverted. Increasing classifier capacity improves recognition but does not eliminate this gap, while reducing capacity does not automatically encourage transformation invariance. We further find a striking failure of compositional generalization: classifiers trained on affine-transformed even digits and aligned odd digits almost completely fail to recognize transformed odd digits, despite having encountered both the classes and the transformation distribution during training. To investigate whether explicitly representing transformations can mitigate these costs, we introduce Transform-Parameterized Implicit Neural Representations (TP-INR), which learn an appearance initialization and jointly fit appearance and six affine parameters to each observation through reconstruction. TP-INR preprocessing substantially improves data efficiency across architectures, benefits classifiers with limited capacity, and partially mitigates the failure to generalize to unseen class-transformation combinations. Together, these results expose the limitations of learning spatial robustness solely from transformed examples and demonstrate the potential of modeling transformation structure.
