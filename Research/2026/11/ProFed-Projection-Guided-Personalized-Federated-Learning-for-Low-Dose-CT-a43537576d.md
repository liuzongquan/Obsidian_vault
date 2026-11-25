---
title: "ProFed: Projection-Guided Personalized Federated Learning for Low-Dose CT Denoising"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.13422"
tags: ["ProFed", "联邦学习", "低剂量CT"]
---

# ProFed: Projection-Guided Personalized Federated Learning for Low-Dose CT Denoising

提出投影域引导的个性化联邦学习框架用于低剂量CT去噪，PSNR较SCAN-PhysFed提升约1.2-1.4dB。

[阅读原文](https://arxiv.org/abs/2603.13422)

## 内容

arXiv:2603.13422v2 Announce Type: replace-cross
Abstract: Low-dose computed tomography (CT) reduces radiation exposure but introduces noise and artifacts whose appearance depends on acquisition conditions. Federated learning enables collaborative restoration without centrally pooling images, yet variation in anatomy and scanning protocols complicates learning a shared denoiser. We present ProFed, a personalized federated framework that combines image-domain feature modulation with projection-domain supervision. Anatomy and protocol descriptors condition a shared encoder--decoder, while differentiable forward-projection, backprojection, and cycle-consistency losses encourage agreement with client-local measurements. An uncertainty-weighted aggregation rule combines shared parameters and retains anatomy-specific heads locally. Following the SCAN-PhysFed benchmark, we train on eight Mayo Clinic patients and evaluate two held-out patients under eight known acquisition protocols. ProFed achieves protocol-averaged PSNR of 42.56~dB with RED-CNN and 44.83~dB with Uformer, exceeding SCAN-PhysFed by 1.42~dB and 1.18~dB, respectively. Per-protocol measurements and qualitative comparisons show both improvements and remaining failure cases. The results support projection-guided supervision as a promising component of federated image restoration within this controlled setting; independent deployment validation and larger multi-institutional studies remain necessary.
