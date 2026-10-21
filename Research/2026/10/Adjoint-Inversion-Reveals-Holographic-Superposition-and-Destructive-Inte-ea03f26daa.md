---
title: "Adjoint Inversion Reveals Holographic Superposition and Destructive Interference in CNN Classifiers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.27529"
tags: ["伴随反演", "CNN可解释性", "通道选择"]
---

# Adjoint Inversion Reveals Holographic Superposition and Destructive Interference in CNN Classifiers

提出输入条件伴随反演框架，揭示CNN通道呈全息式场景叠加与破坏性干涉，并据此导出协方差体积通道选择方法CovVol。

[阅读原文](https://arxiv.org/abs/2604.27529)

## 内容

arXiv:2604.27529v2 Announce Type: replace
Abstract: How do CNN channels combine scene information into a class-specific response? We develop an input-conditioned adjoint inversion framework that renders individual channels and their combinations in pixel space. Lightweight Local Adjoint Correctors (LACs) calibrate backward signals through a frozen encoder, separating source-channel magnitude from spatial structure. Across four CNN backbones, individual deep-channel inversions retain global scene content, exhibiting a holographic organization that we describe as shared-scene superposition. Positive- and negative-weight class reconstructions each retain foreground and background content, yet their signed sum concentrates on the foreground. A decomposition into shared content and channel-specific residuals explains this recombination through destructive interference. Per-image spectra and reconstruction controls characterize this organization, while region-ranked channel ablations connect its spatial structure to class predictions. This account motivates covariance-volume channel selection (CovVol), which selects channels by the volume spanned by their centered global-average-pooled responses. We establish an exact squared-volume interpretation of the covariance determinant and derive its greedy selection rule. Compression, corruption, and transfer experiments demonstrate the practical value of this geometry. Applying LAC to a pure ViT-B/16 also improves input alignment over untrained LAC and raw vector-Jacobian products.
