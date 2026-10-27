---
title: "OrthoRF: Exploring Orthogonality in Object-Centric Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35203"
tags: ["OrthoRF", "物体中心表示", "正交性"]
---

# OrthoRF: Exploring Orthogonality in Object-Centric Representations

在旋转特征中引入正交性约束，提升无监督物体发现的分组可靠性与遮挡恢复能力。

[阅读原文](https://arxiv.org/abs/2610.35203)

## 内容

arXiv:2610.35203v1 Announce Type: new
Abstract: Neural synchrony is hypothesized to help the brain organize visual scenes into structured multi-object representations. In machine learning, synchrony-based models analogously learn object-centric representations by storing binding in the phase of complex-valued features. Rotating Features (RF) instantiate this idea with vector-valued activations, encoding object presence in magnitudes and affiliation in orientations. We propose Orthogonal Rotating Features (OrthoRF), which enforces orthogonality in RF's orientation space via an inner-product loss and architectural modifications. This yields sharper phase alignment and more reliable grouping. In evaluations of unsupervised object discovery, including settings with overlapping objects, noise, and out-of-distribution tests, OrthoRF matches or outperforms current models while producing more interpretable representations, and it eliminates the post-hoc clustering required by many synchrony-based approaches. Unlike current models, OrthoRF also recovers occluded object parts, indicating stronger grouping under occlusion. Overall, orthogonality emerges as a simple, effective inductive bias for synchrony-based object-centric learning.
