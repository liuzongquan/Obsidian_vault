---
title: "Beyond Points: Spherical Distributional Part Prototypes for Interpretable Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.27582"
tags: ["vMFProto", "可解释分类", "原型学习"]
---

# Beyond Points: Spherical Distributional Part Prototypes for Interpretable Classification

提出用von Mises-Fisher分布表示部件原型vMFProto，在CUB-200和AP-10K上提供更少冗余的部件解释且分类保持竞争力。

[阅读原文](https://arxiv.org/abs/2606.27582)

## 内容

arXiv:2606.27582v5 Announce Type: replace
Abstract: Prototype-based neural networks aim to make predictions intrinsically explainable by grounding them in a small set of part prototypes. Most methods, however, represent each prototype as a single point in feature space, giving the model a typical appearance to match without describing how much the part varies. Covering that variation with several points can lead multiple prototypes to highlight the same region, making them redundant. We therefore propose vMFProto, which uses a von Mises-Fisher distribution on the hypersphere to capture that variation within a single prototype. To learn these prototypes, we use entropic optimal transport to guide discovery and then fit each distribution to its assigned features. The fitted concentration describes how much those features vary, while a separate weight determines how much a match contributes to a class prediction. This separation lets us extend the class-specific model to a shared pool in which classes draw on the same fitted prototypes but learn their own weights. Experiments with frozen DINO backbones on CUB-200-2011 and AP-10K show that both the class-specific and shared-pool models provide stronger part explanations overall, with less redundant evidence. Classification accuracy remains competitive on both datasets as well as on Stanford Dogs and Stanford Cars.
