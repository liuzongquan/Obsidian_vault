---
title: "Quantum Computing Based Image Denoising"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39534"
tags: ["量子去噪", "变分量子电路", "图像修复"]
---

# Quantum Computing Based Image Denoising

提出混合量子经典图像去噪框架，用变分量子电路分块估计噪声，在有限实验中PSNR和SSIM优于部分经典基线。

[阅读原文](https://arxiv.org/abs/2611.39534)

## 内容

arXiv:2611.39534v1 Announce Type: new
Abstract: Image denoising aims to remove noise while preserving structural details and remains a challenging problem in image processing. Existing methods often struggle to balance noise suppression and detail preservation. In this paper, we propose a hybrid quantum-classical image denoising framework based on variational quantum circuits. The input image is divided into 8x8 patches, encoded into quantum states, and processed using a variational quantum circuit to estimate noise components. The denoised image is reconstructed by aggregating processed patches. The proposed approach is evaluated using Peak Signal-to-Noise Ratio (PSNR), Structural Similarity Index (SSIM), and entropy. In a ten-image evaluation using the same clean image content for training and testing with newly generated noise, the complete pipeline achieves higher mean PSNR and SSIM than Gaussian, median, bilateral, and a small CNN baseline. Per-image SSIM is mixed. A second evaluation on 14 held-out BSD68 images places the pipeline behind BM3D and NLM but ahead of classical filtering baselines at low and moderate noise. These results are a limited proof of concept rather than evidence of generalization or quantum advantage.
