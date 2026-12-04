---
title: "Dino Forcing Flow Models: Do not denoise what you can predict"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11751"
tags: ["Dino Forcing", "流匹配", "FID"]
---

# Dino Forcing Flow Models: Do not denoise what you can predict

提出直接预测DINO表征并以自身预测为条件，省去第二条去噪轨迹，收敛更快且FID更优。

[阅读原文](https://arxiv.org/abs/2610.11751)

## 内容

arXiv:2610.11751v2 Announce Type: replace
Abstract: Co-denoising pretrained representations such as DINO can substantially improve the training speed and quality of flow matching models, but it introduces a second denoising trajectory and requires carefully designed schedules. We propose a simpler alternative: predict the pretrained representation directly, then condition the model on its own prediction. This removes the need for a second ODE and any representation-specific denoising schedules, while retaining the benefits of representation guidance. Our approach converges substantially faster and achieves better generation quality as measured by FID score. On ImageNet, it outperforms the state of the art in latent space at 2x fewer epochs than prior methods; in pixel space, it improves FID over comparable prior methods by more than 20%. These results support a simple principle: do not denoise what you can predict. Our code is openly available at https://github.com/arijit-hub/dino\_forcing.
