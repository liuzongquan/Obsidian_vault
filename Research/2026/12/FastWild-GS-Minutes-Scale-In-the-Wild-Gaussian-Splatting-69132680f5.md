---
title: "FastWild-GS: Minutes-Scale In-the-Wild Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13808"
tags: ["FastWild-GS", "高斯溅射", "野外重建"]
---

# FastWild-GS: Minutes-Scale In-the-Wild Gaussian Splatting

提出FastWild-GS，为每张图像预测高斯颜色并做颜色匹配评分，在PhotoTourism上比AsymGS训练快24倍且SSIM更高。

[阅读原文](https://arxiv.org/abs/2611.13808)

## 内容

arXiv:2611.13808v2 Announce Type: replace
Abstract: Reconstructing a 3D scene from casual Internet photographs, a setting known as in-the-wild reconstruction, is challenging because the images are captured by different people and cameras at different times, producing large variations in exposure, illumination and white balance. Existing high-quality approaches mostly require hours of per-scene optimization. 3D Gaussian Splatting (3DGS) methods for controlled captures train a scene in minutes, but on photo collections they average the appearance of all images, and their densification and pruning count color differences between images as reconstruction error. We propose FastWild-GS, which adapts both the colors and the density control of a Gaussian scene to each image. Its appearance module predicts the color of every Gaussian for each image, and color-matched scoring applies the per-image color transform of this module to the renders that score Gaussians, which compensates for exposure and white-balance differences in the error that drives densification and pruning. On PhotoTourism, FastWild-GS trains 24x faster than AsymGS, the strongest baseline in PSNR, with a higher SSIM at nearly the same PSNR (25.52 against 25.62 dB), and on NeRF-OSR it reaches the best mean PSNR and SSIM in 9.7 minutes per scene. With the appearance module, six other 3DGS backbones reach 24.6 to 25.1 dB PSNR on PhotoTourism.
