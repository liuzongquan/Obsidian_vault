---
title: "Bayesian PET Reconstruction with Learned Flow Matching Priors via Langevin Sampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41337"
tags: ["PET重建", "流匹配先验", "Langevin"]
---

# Bayesian PET Reconstruction with Learned Flow Matching Priors via Langevin Sampling

提出贝叶斯PET重建框架，以流匹配生成先验和潜空间Langevin采样实现重建与不确定性量化。

[阅读原文](https://arxiv.org/abs/2610.41337)

## 内容

arXiv:2610.41337v1 Announce Type: cross
Abstract: Image reconstruction for positron emission tomography (PET) is a challenging inverse problem due to its inherent ill-posedness and Poisson counting noise, particularly in low-dose acquisitions. In this work, we introduce a novel Bayesian PET reconstruction framework that leverages a flow-matching generative prior learned from high-quality PET images. By incorporating this prior, we formulate PET reconstruction as a Bayesian inference problem and solve it via latent-space posterior sampling using the unadjusted Langevin algorithm. We evaluate the proposed method through numerical experiments and benchmark it against classical reconstruction methods and state-of-the-art deep learning-based baselines. The proposed method achieves improved reconstruction performance while enabling posterior uncertainty quantification.
