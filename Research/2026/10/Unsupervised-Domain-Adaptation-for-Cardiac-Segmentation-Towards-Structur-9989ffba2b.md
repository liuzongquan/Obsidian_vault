---
title: "Unsupervised Domain Adaptation for Cardiac Segmentation: Towards Structure Mutual Information Maximization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2204.09334"
tags: ["UDA-VAE++", "心脏分割", "域自适应"]
---

# Unsupervised Domain Adaptation for Cardiac Segmentation: Towards Structure Mutual Information Maximization

UDA-VAE++通过结构互信息最大化提升心脏分割跨模态域自适应能力。

[阅读原文](https://arxiv.org/abs/2204.09334)

## 内容

arXiv:2204.09334v4 Announce Type: replace-cross
Abstract: Unsupervised domain adaptation approaches have recently succeeded in various medical image segmentation tasks. The reported works often tackle the domain shift problem by aligning the domain-invariant features and minimizing the domain-specific discrepancies. That strategy works well when the difference between a specific domain and between different domains is slight. However, the generalization ability of these models on diverse imaging modalities remains a significant challenge. This paper introduces UDA-VAE++, an unsupervised domain adaptation framework for cardiac segmentation. We show that the evidence lower bound of VAE-based domain adaptation penalizes the mutual information between the image and the latent space, including the structure information that segmentation relies on. Maximizing the structure mutual information removes this penalty on the structure information, while the remaining information is still compressed. To estimate this term, we develop a novel Structure Mutual Information Estimation (SMIE) block with a global estimator, a local estimator, and a prior information matching estimator to maximize the mutual information between the reconstruction and segmentation tasks. Specifically, we design a novel sequential reparameterization scheme that enables information flow and variance correction from the low-resolution latent space to the high-resolution latent space. Comprehensive experiments on benchmark cardiac segmentation datasets demonstrate that our model outperforms previous state-of-the-art qualitatively and quantitatively. The code is available at https://github.com/LOUEY233/Toward-Mutual-Information
