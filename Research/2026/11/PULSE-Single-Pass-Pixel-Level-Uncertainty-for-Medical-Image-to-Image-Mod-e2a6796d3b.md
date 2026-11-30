---
title: "PULSE: Single-Pass Pixel-Level Uncertainty for Medical Image-to-Image Models with a Beta Output Head"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36411"
tags: ["PULSE", "像素不确定性", "医学影像"]
---

# PULSE: Single-Pass Pixel-Level Uncertainty for Medical Image-to-Image Models with a Beta Output Head

提出PULSE Beta输出头，在单次前向中为医学图像到图像模型提供像素级不确定性。

[阅读原文](https://arxiv.org/abs/2611.36411)

## 内容

arXiv:2611.36411v1 Announce Type: cross
Abstract: Medical image-to-image models, such as those used for low-dose CT denoising and nucleus segmentation, produce dense predictions without indicating where those predictions may be unreliable. A clinician reviewing a denoised scan therefore cannot readily distinguish faithful anatomy from model error, which limits trust and hinders clinical deployment. Existing pixel-level uncertainty methods either require multiple forward passes, adding computational cost on clinical workstations, or use a Gaussian likelihood that assigns probability mass outside the valid [0,1] intensity range. We propose PULSE (Pixel-level Uncertainty via Learned Single-pass Estimation), a drop-in output head that models each pixel with a Beta distribution whose support matches the normalized intensity range, yielding pixel-level uncertainty maps in a single forward pass at negligible cost. On low-dose CT denoising, PULSE uncertainty is rank-correlated with reconstruction error within soft tissue and bone (Spearman 0.634) and attains 90.3% coverage at the nominal 90% level there, and it remains rank-correlated with error with a transformer backbone (0.617). On nucleus segmentation, the same head and training objective rank errors better than a Bernoulli (sigmoid + BCE) head (AUSE 0.032 vs. 0.049). We also compare PULSE with Gaussian, truncated Gaussian, logit-normal, Kumaraswamy, multi-pass, and distribution-free heads. The Gaussian-likelihood heads in our implementation, including those inside the multi-pass baselines, use a log-variance floor that is active on CT, so the Gaussian comparisons on CT should be read with this constraint in mind.
