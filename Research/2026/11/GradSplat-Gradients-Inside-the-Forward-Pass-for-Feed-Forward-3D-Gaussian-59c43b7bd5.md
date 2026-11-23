---
title: "GradSplat: Gradients Inside the Forward Pass for Feed-Forward 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.38951"
tags: ["GradSplat", "3D高斯泼溅", "梯度精化"]
---

# GradSplat: Gradients Inside the Forward Pass for Feed-Forward 3D Gaussian Splatting

提出GradSplat，在前向传播内用输入视图梯度循环更新高斯颜色、不透明度与形状，在多个基准取得最佳PSNR/SSIM。

[阅读原文](https://arxiv.org/abs/2610.38951)

## 内容

arXiv:2610.38951v2 Announce Type: replace
Abstract: Feed-forward 3D Gaussian Splatting (3DGS) reconstructs a scene from a few images in a single pass, yet per-scene optimization on the same images can still improve its predicted Gaussians substantially. We show that refining the Gaussian shapes (scales and rotations) recovers nearly all of this improvement. Building upon this finding, we propose $\textbf{GradSplat}$, a feed-forward model that performs gradient-conditioned Gaussian refinement within its forward pass, without requiring target views. It combines $\textit{log-anisotropy correction}$, which changes the aspect ratios of each Gaussian at constant volume, with $\textit{gradient-conditioned refinement}$, which feeds the gradient of the input-view loss to a learned recurrent update, first for opacity and color and then for the shape. GradSplat achieves the best PSNR and SSIM on RealEstate10K with input poses. Without input poses, it leads from $12$ views onward and, at six views, it only trails YoNoSplat, which, unlike GradSplat, requires ground-truth intrinsics. It also achieves the best results on DL3DV and the best PSNR and SSIM on ScanNet++ without fine-tuning. Project page: https://jingong-chen.github.io/GradSplat/
