---
title: "The limits of reconstruction fidelity and evaluation in medical image synthesis with latent diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38239"
tags: ["潜扩散", "医学图像合成", "评价指标"]
---

# The limits of reconstruction fidelity and evaluation in medical image synthesis with latent diffusion

在233种失效设定与51条医学LDM流水线上检验重建保真选型与生成指标的一致性，发现二者不匹配。

[阅读原文](https://arxiv.org/abs/2611.38239)

## 内容

arXiv:2611.38239v1 Announce Type: cross
Abstract: Latent diffusion models (LDMs) enable efficient, high-quality medical image synthesis by learning data distributions in an autoencoder's latent space. In practice, this autoencoder is selected for reconstruction fidelity and frozen before generator training. Whether this yields the best generator is rarely tested, and generative evaluation is uncertain, as common metrics depend on pretrained feature extractors and capture only specific properties. We address both in 3D lung CT and 2D chest radiography. First, across 233 controlled failure settings, no single metric detected every failure, detection depended on the feature extractor, and combining metrics improved severity prediction. Second, across 27 CT and 24 radiographic LDM pipelines, the autoencoder with the lowest reconstruction error did not yield the lowest Fr\'echet Inception Distance, the most widely used generative metric, and changing generator capacity or architecture did not consistently resolve this mismatch. Autoencoders should therefore be jointly evaluated with their generators using complementary, representation-aware metrics.
