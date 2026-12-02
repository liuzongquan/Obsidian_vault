---
title: "MM-LeJEPA: Correlated Gaussian Regularization for Multimodal Joint-Embedding Predictive Architectures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.24681"
tags: ["MM-LeJEPA", "音视频嵌入", "相关高斯"]
---

# MM-LeJEPA: Correlated Gaussian Regularization for Multimodal Joint-Embedding Predictive Architectures

MM-LeJEPA用相关高斯正则扩展JEPA到音视频联合嵌入，在AudioSet与VGGSound具竞争力。

[阅读原文](https://arxiv.org/abs/2610.24681)

## 内容

arXiv:2610.24681v2 Announce Type: replace
Abstract: LeJEPA shows that, when nothing is known about the downstream task, an isotropic Gaussian minimizes a bound on the bias of downstream probes, and enforces it with a lightweight regularizer. Its task prior, however, treats every embedding direction alike. Applied to a joint audio-visual embedding, the isotropic target penalizes the cross-modal correlation that shared content induces. We propose MM-LeJEPA, which extends the task prior to multimodal tasks and derives the embedding distribution it implies. We model downstream tasks as weighted mixtures of two readouts: one uses independent information from the two modalities, the other uses the same content from both. Minimizing the same bound, a weighted Fisher information, under a fixed total variance then gives a correlated Gaussian target: each modality stays isotropic, and audio and video are coupled by a single correlation rho. A fixed whitening transform lets SIGReg enforce this target, so the objective keeps LeJEPA's two terms and adds one scalar, with no reconstruction decoder, EMA teacher, or contrastive negatives. On AudioSet and VGGSound, MM-LeJEPA is competitive with open-source audio-visual methods under both frozen probing and fine-tuning. Code will be released.
