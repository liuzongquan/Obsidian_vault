---
title: "KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01474"
tags: ["KENT", "3D头像", "隐私保护"]
---

# KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars

提出KENT，仅优化3D高斯头像佩戴的配饰而不改脸面以规避人脸识别，平均保护率0.62且仅改变8.4%可见面部像素。

[阅读原文](https://arxiv.org/abs/2612.01474)

## 内容

arXiv:2612.01474v1 Announce Type: new
Abstract: Every frame a photorealistic head avatar renders shows its subject's face, and the avatars we evaluate verify as their subjects at a 100% true-accept rate. Most facial-privacy methods would protect such an avatar by modifying its face, at the cost of the resemblance it is built to provide. We present KENT, which protects a 3D Gaussian head avatar from face recognition by optimizing only the accessory it wears, leaving the face unmodified. KENT optimizes all parameters of the accessory's Gaussians to lower the rendered avatar's similarity to a photograph of the subject under an ensemble of recognizers and sampled camera poses. To make the accessory appear deliberately chosen, we stylize it from a user's text prompt, adapting CLIP-guided Gaussian stylization. On 62 NeRSemble avatars and against held-out recognizers, KENT reaches a mean protection rate of 0.62, the highest among the compared accessory-based methods. The optimized accessory changes 8.4% of the visible face pixels, yet matches the protection of CLIP2Protect (0.61), which changes 75.4%. In a user study with 72 participants, KENT is rated the most natural of the protection methods and is ranked first in 57.3% of image and 65.3% of video rankings.
