---
title: "RAGA: Refreshable Animatable Gaussian Avatars from a Single Photo"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29026"
tags: ["RAGA", "高斯化身", "单图重建"]
---

# RAGA: Refreshable Animatable Gaussian Avatars from a Single Photo

提出可刷新高斯化身RAGA，约1秒从单图创建，后续新图像无需重训即可融合，整体PSNR提升0.49dB。

[阅读原文](https://arxiv.org/abs/2611.29026)

## 内容

arXiv:2611.29026v1 Announce Type: new
Abstract: Avatars created from a single photo are fixed once made: regions the photo never showed, such as the back of a garment, are hallucinated and remain that way. We present Refreshable Animatable Gaussian Avatars (RAGA), a full-body Gaussian avatar that is created from a single image in about one second and can be refreshed whenever new images of the same person become available, without retraining or gradient-based optimization. RAGA maps each new observation into canonical UV space, accumulates it as visibility- and angle-weighted running sums, and re-decodes the fused map with the same decoder used for the photo. Although this decoder is trained only on single images, it makes use of the fused evidence. On 163 clips from five datasets, RAGA created from one photo outperforms LHM, LHM++ and IDOL, including on three datasets never used in training. Refreshing from later frames adds 0.49 dB PSNR overall and 0.68 dB on views turned at least 135{\deg} from the photo, where SSIM and LPIPS also improve. Given the same 16 images on all clips, LHM++ gains 0.15 dB, against 0.48 dB for RAGA. Creating an avatar takes 1.08 s and animating it 48.1 ms per frame on a laptop RTX 3080 GPU, with body fitting and matting included in creation and pose estimation included in animation. Code will be released on GitHub.
