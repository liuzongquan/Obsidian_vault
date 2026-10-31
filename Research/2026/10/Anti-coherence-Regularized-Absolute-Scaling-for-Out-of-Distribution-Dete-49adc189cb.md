---
title: "Anti-coherence Regularized Absolute Scaling for Out-of-Distribution Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32255"
tags: ["OOD检测", "SCALE", "激活整形"]
---

# Anti-coherence Regularized Absolute Scaling for Out-of-Distribution Detection

指出SCALE在负激活下退化，提出绝对值修正与反一致性正则，无需训练数据仍具竞争力。

[阅读原文](https://arxiv.org/abs/2610.32255)

## 内容

arXiv:2610.32255v2 Announce Type: replace-cross
Abstract: Out-of-distribution (OOD) detection is recognized as a critical problem in AI safety. SCALE is an effective post-hoc OOD detection method in the activation-shaping family that requires no training data and rescales penultimate activations using a percentile-based magnitude ratio. However, this ratio is ill-defined when negative activations are present, since positive and negative contributions cancel within the underlying sum, causing SCALE to degenerate on backbones such as ViT. We address this with an Absolute Fix that computes the ratio over absolute-valued activations rather than discarding negative activations through ReLU. Building on this corrected scale, we propose Anti-coherence regularization, which penalizes the scaling factor by the fraction of a sample's max-logit contributions to the max logit that are sign-mismatched and thereby suppresses unreliable evidence for the predicted class. Despite requiring no access to training data or training labels, our method ties or outperforms activation-shaping methods that rely on training data in terms of AUROC and FPR@95 on CIFAR-10 and ImageNet under the OpenOOD v1.5 protocol.
