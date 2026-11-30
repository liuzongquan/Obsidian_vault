---
title: "When 3DGS Meets Narrow Baselines"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36925"
tags: ["NBGS", "窄基线3DGS", "深度正则"]
---

# When 3DGS Meets Narrow Baselines

NBGS针对窄基线3DGS用深度表示场景尺度并建模稀疏逆深度分布，在iPhone片段提升PSNR与精度。

[阅读原文](https://arxiv.org/abs/2611.36925)

## 内容

arXiv:2611.36925v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) achieves high-quality, real-time novel-view synthesis, but narrow baselines cannot satisfy the conditions of standard 3DGS. Even when poses and sparse depth can be recovered from such captures, weak parallax leaves the geometry highly uncertain. Previous depth-regularized methods may treat uncertain estimates as exact targets and guide Gaussians to erroneous geometry. More critically, the camera extents, which can be 1%-0.1% of the scene scale, are used to prune the scenes and collapse reconstructions. Beyond this scale mismatch, absolute near cutoffs ignoring reconstruction scale will blur or alias rendering results. To address these challenges, we propose the Narrow-Baseline 3DGS (NBGS). We first represent the scene scale by the depths instead of camera extents to stop the collapse. Then we model each sparse inverse-depth estimate as a normal distribution, and these distributions guide ray supervision. Finally, the near-side bounds of these distributions determine each camera's near plane to remove blurring and aliasing. Across small motion clips, our framework reaches 32.01 dB PSNR, exceeding the SOTA Mip-Splating by 1.38 dB. On narrow-baseline iPhone clips with LiDAR references, it also attains the highest $\delta\_{1.25}$ accuracy (72.5%), exceeding the SOTA Mip-Splating by 1.1%.
