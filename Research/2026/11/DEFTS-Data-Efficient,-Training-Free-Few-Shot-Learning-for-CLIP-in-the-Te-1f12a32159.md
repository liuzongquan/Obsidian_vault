---
title: "DEFTS: Data-Efficient, Training-Free Few-Shot Learning for CLIP in the Text Subspace"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21993"
tags: ["DEFTS", "CLIP", "少样本分类"]
---

# DEFTS: Data-Efficient, Training-Free Few-Shot Learning for CLIP in the Text Subspace

提出仅在文本子空间做免训练少样本分类的DEFTS，用贝叶斯后验估计系数，12个基准优于现有免训练方法。

[阅读原文](https://arxiv.org/abs/2611.21993)

## 内容

arXiv:2611.21993v1 Announce Type: new
Abstract: Contrastive Language-Image Pre-training (CLIP) achieves impressive zero-shot image classification performance by comparing image embeddings against class-specific text embeddings. While recent few-shot methods leverage labeled training samples to improve upon this zero-shot baseline, they often predominantly rely on image embeddings and underutilize the semantic structure of the text embeddings. In this paper, we introduce DEFTS, a data-efficient, training-free few-shot classification method strictly in the text subspace. We first demonstrate empirically that while raw text embeddings can be suboptimal as direct classifiers, the linear subspace they span remains highly discriminative. DEFTS therefore proposes to reduce the image-text modality gap by projecting estimated image prototypes directly into this subspace. Importantly, by expressing these prototypes as linear combinations of text embeddings, DEFTS reduces a high-dimensional estimation problem to the derivation of just a few coefficients. These coefficients are then computed via a Bayesian posterior mean, using a prior naturally centered on the original text embedding coordinates. Extensive experiments across 12 image classification benchmarks demonstrate that DEFTS significantly improves upon existing training-free methods.
