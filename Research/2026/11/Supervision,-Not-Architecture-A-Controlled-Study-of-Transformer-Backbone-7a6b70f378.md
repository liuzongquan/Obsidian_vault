---
title: "Supervision, Not Architecture: A Controlled Study of Transformer Backbones for Local Feature Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36414"
tags: ["局部特征学习", "监督信号", "Transformer骨干"]
---

# Supervision, Not Architecture: A Controlled Study of Transformer Backbones for Local Feature Learning

控制实验分离Transformer架构与监督影响，发现局部特征性能主要随深度形变监督而非注意力机制变化。

[阅读原文](https://arxiv.org/abs/2611.36414)

## 内容

arXiv:2611.36414v1 Announce Type: new
Abstract: Learned local feature detectors and descriptors remain predominantly convolutional, even as transformers have displaced convolutional backbones across dense prediction more broadly. The strongest published transformer result for local features couples a deformable-attention architecture with a change of training supervision, leaving the two contributions confounded. We separate them. Within a single pipeline built as a drop-in replacement for the R2D2 backbone, we vary the attention mechanism with the supervision held fixed, then vary the supervision with the architecture held fixed, measuring throughout against a convolutional baseline that we retrain ourselves on the same data. Our findings are principally negative. Substituting a transformer backbone redistributes matching accuracy rather than improving it, trading viewpoint accuracy for illumination accuracy in a manner consistent with spatially smoothed descriptors. Multi-scale deformable attention, the natural architectural remedy for that smoothing, is worse than its spatially-reduced counterpart on every measure under synthetic-warp supervision and no better on any under depth-warped supervision, and evidence from the training dynamics argue against an implementation or training failure. Replacing synthetic-warp supervision with depth-warped correspondence on an unchanged architecture instead gains about $4.8$ AUC@$5^{\circ}$ on MegaDepth-1500 and closes about $40\%$ of the gap to the convolutional baseline. We do not overtake that baseline on any benchmark. We conclude that in this design space the supervision pipeline, rather than the attention mechanism, is where performance moves.
