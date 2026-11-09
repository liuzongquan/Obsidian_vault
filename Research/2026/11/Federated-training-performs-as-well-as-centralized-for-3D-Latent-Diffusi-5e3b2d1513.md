---
title: "Federated training performs as well as centralized for 3D Latent Diffusion for Diagnosis-Conditioned Brain MRI Synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08771"
tags: ["联邦学习", "3D潜在扩散", "脑MRI"]
---

# Federated training performs as well as centralized for 3D Latent Diffusion for Diagnosis-Conditioned Brain MRI Synthesis

显示3D条件潜在扩散模型联邦训练在条件保真度、多样性与真实性三项指标上与集中式训练效果相当。

[阅读原文](https://arxiv.org/abs/2611.08771)

## 内容

arXiv:2611.08771v1 Announce Type: cross
Abstract: Generative models of brain MRI are useful to understand brain conditions, and to enrich scarce and imbalanced neuroimaging data. However, training these models requires large, multi-site training sets, which is challenging. Federated learning (FL) allows for training deep learning models without sharing data. We show that training a 3D conditional latent model federatedly (where data is kept private at each site) performs similarly to centralized training (where all the data have been copied to a single site). We evaluate three metrics: conditional fidelity (how well generated MRIs perform in classification), diversity (how the generated images match the real data distribution, using MultiScale-SSIM), and realism (how close generated images are to real images, using Fr\'{e}chet Inception Distance). Our results show that federated training is a viable route to develop multi-site generative models of brain MRI.
