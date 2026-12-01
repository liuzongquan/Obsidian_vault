---
title: "WIS3R: Watermarking Images with Zero-Shot Survival across 3D Reconstructors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38206"
tags: ["WIS3R", "图像水印", "3D重建"]
---

# WIS3R: Watermarking Images with Zero-Shot Survival across 3D Reconstructors

提出可跨视角与未见3D重建器盲恢复的图像水印框架，跨7个未见模型平均比特准确率83.7%。

[阅读原文](https://arxiv.org/abs/2611.38206)

## 内容

arXiv:2611.38206v1 Announce Type: new
Abstract: Image-to-3D reconstruction can disrupt image watermarks by regenerating object appearance and rendering it from new viewpoints. We present WIS3R, an image watermarking framework for blind recovery across viewpoint changes and unseen 3D reconstructors. WIS3R embeds a 32-bit message using content-attached RGB carriers computed from frozen DINO and VGG features by a lightweight network shared between its encoder and decoder. A matched decoder re-estimates the carriers from a single render, requiring no source image, 3D asset, camera pose, or reconstructor identity. The encoder and decoder are trained jointly, while embedding is feed-forward and requires no per-image optimization or reconstruction model at deployment. At 35dB foreground PSNR on held-out objects, training with 2D augmentations alone achieves 77.7% mean bit accuracy across eight unseen reconstructors. Training through one frozen reconstructor, TripoSR, yields 86.2% on TripoSR and 83.7% mean bit accuracy across seven unseen models spanning NERFs, textured meshes, and GSplats, outperforming SOTA image-watermarking baselines, which remain near chance.
