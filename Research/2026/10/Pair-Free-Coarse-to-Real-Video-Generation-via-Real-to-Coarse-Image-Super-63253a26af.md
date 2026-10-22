---
title: "Pair-Free Coarse-to-Real Video Generation via Real-to-Coarse Image Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28954"
tags: ["C2R#", "视频生成", "DINO特征"]
---

# Pair-Free Coarse-to-Real Video Generation via Real-to-Coarse Image Supervision

提出无需成对视频的粗到真视频生成方法，用真实到粗图像对训练DINO空间转换并合成伪粗视频作为监督。

[阅读原文](https://arxiv.org/abs/2610.28954)

## 内容

arXiv:2610.28954v1 Announce Type: new
Abstract: Coarse-to-real (C2R) video generation converts coarse animation, simulation, or game-rendered videos into photorealistic videos while preserving scene layout, camera motion, and dynamics. Training such models requires aligned (coarse, realistic) video pairs, which are expensive to create and confine prior systems to narrow synthetic domains. We exploit a simple asymmetry: paired videos are hard to obtain, but paired real-to-coarse images are easy to construct with existing editing and 3D reconstruction tools. Using these image pairs, we train the DINO-R2C model to transfer realistic images to coarse images in DINO feature space, and apply it frame-wise to ordinary real videos to synthesize pseudo-coarse videos. The C2R# model then learns to generate each real video from its pseudo-coarse counterpart, free from needing (coarse, realistic) video pairs. At inference, the DINO-R2C model is discarded and actual coarse videos drive the C2R# model directly. Thus, our pair-free training scales with any real-video corpora rather than with paired synthetic videos. We will release the model and project webpage at https://gonzalognogales.github.io/coarse2real-sharp/.
