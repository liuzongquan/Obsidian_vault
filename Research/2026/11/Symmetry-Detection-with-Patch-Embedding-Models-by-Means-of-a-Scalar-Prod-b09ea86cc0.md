---
title: "Symmetry Detection with Patch Embedding Models by Means of a Scalar Product Transform"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21363"
tags: ["SPT", "对称检测", "DINOv3"]
---

# Symmetry Detection with Patch Embedding Models by Means of a Scalar Product Transform

将patch嵌入做标量积变换用于点反射对称检测，无需专门训练，在DINOv3与Franca上超过EquiSym等基线。

[阅读原文](https://arxiv.org/abs/2611.21363)

## 内容

arXiv:2611.21363v1 Announce Type: new
Abstract: We present a transformation of vector embeddings representing image patches into scores for point reflection symmetry at the crossing points of patches. The transformation is heavily inspired by the Gradient Product Transform, but it uses the vector embeddings instead of the grayscale gradients. We therefore call it the "Scalar Product Transform" (SPT). Unlike deep learning models for symmetry detection, the method does not require a specific training step tailored for symmetry detection, but it works with arbitrary pre-trained patch embedding models. We have tested the method with DINOv3 and Franca. In our tests, the method outperformed the Gradient Product Transform and was even better than EquiSym, a convolutional neural network specifically designed and trained for symmetry detection. Although the runtime of the SPT is greater than that of EquiSym, the SPT has the advantage that it directly yields a bounding box for the symmetric region.
