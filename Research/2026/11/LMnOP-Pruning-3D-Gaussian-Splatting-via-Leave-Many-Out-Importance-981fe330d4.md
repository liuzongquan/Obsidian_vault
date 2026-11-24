---
title: "LMnOP: Pruning 3D Gaussian Splatting via Leave-Many-Out Importance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30102"
tags: ["LMnOP", "3D高斯剪枝", "留多重要性"]
---

# LMnOP: Pruning 3D Gaussian Splatting via Leave-Many-Out Importance

LMnOP用留多重要性估计高斯冗余，在90%和99%剪枝率下18项指标中16项最佳。

[阅读原文](https://arxiv.org/abs/2611.30102)

## 内容

arXiv:2611.30102v1 Announce Type: new
Abstract: 3D Gaussian Splatting renders photorealistic views in real time. However, a single scene often needs millions of Gaussians, so these models are costly to store and render. Pruning reduces this cost by keeping a subset of the Gaussians. A common score is the leave-one-out importance, which is the loss increase when a Gaussian alone is removed. At high pruning ratios, many Gaussians are removed together, so Gaussians that are redundant alone but essential together are lost. We present LMnOP (Leave-Many-Out Pruning), which estimates the importance of each Gaussian under the removal of the other Gaussians. This leave-many-out importance is the average loss increase when a Gaussian is removed while the others are also removed at random. We compute the exact mean and variance of each pixel's color under random removal in closed form, and approximate the importance from them without sampling removal patterns. We refine each Gaussian's probability of remaining with its importance and prune once at the end. Without fine-tuning, LMnOP achieves the best results in 16 of 18 metrics on three datasets at 90% and 99% removal. It improves SSIM and LPIPS over GaussianPOP in all 13 scenes.
