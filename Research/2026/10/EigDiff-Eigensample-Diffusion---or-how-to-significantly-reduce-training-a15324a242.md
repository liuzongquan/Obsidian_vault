---
title: "EigDiff: Eigensample Diffusion - or how to significantly reduce training dataset size with marginal performance variation?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20999"
tags: ["EigDiff", "扩散模型", "训练数据缩减"]
---

# EigDiff: Eigensample Diffusion - or how to significantly reduce training dataset size with marginal performance variation?

利用CLIP空间特征向量挑选代表性样本，EigDiff将扩散模型训练数据最多减少14倍且性能变化有限。

[阅读原文](https://arxiv.org/abs/2610.20999)

## 内容

arXiv:2610.20999v1 Announce Type: cross
Abstract: Diffusion models are notoriously expensive to train, requiring large-scale datasets to learn how to gradually reverse the noise from images over multiple small denoising steps. Current approaches focus on distilling the number of diffusion steps, neglecting potential redundancies of the training data. In this paper, we explore the potential of harnessing eigensamples to train diffusion models on significantly smaller datasets, while preserving model performance. To mitigate the sensitivity to affine transformations of eigenimages, we harness the latent space of a pre-trained CLIP model. We next compute latent eigenvectors by performing principal component analysis (PCA) in CLIP space. Further, we employ eigenvectors as reference points to guide the selection of a representative training set comprising comprising both exemplars (images whose embeddings are closest to eigenvectors) and diverse images. Our comprehensive experiments with different diffusion models applied on multiple datasets indicate that our approach (EigDiff) can reduce training data by up to 14x and accelerate subset selection by up to 1607x, with marginal performance differences.
