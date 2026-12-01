---
title: "PixIE: Prompted Pixel-Space Low-Light Image Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.23531"
tags: ["PixIE", "低光增强", "像素空间"]
---

# PixIE: Prompted Pixel-Space Low-Light Image Enhancement

提出像素空间低光增强框架PixIE，用基础模型特征提示和跨尺度去噪，在LOLv2-Real上取得最佳PSNR、SSIM和LPIPS。

[阅读原文](https://arxiv.org/abs/2605.23531)

## 内容

arXiv:2605.23531v4 Announce Type: replace
Abstract: Low-light images suffer from severe noise, contrast loss, and semantic ambiguity, making enhancement a joint problem of denoising and detail recovery. We propose PixIE, a feed-forward pixel-space LLIE framework semantically prompted by a foundation model (FM). PixIE first performs cross-scale denoising to suppress noise while preserving structure, then refines details using Prompted Pixel Blocks (PPBs), which inject intermediate FM features via spatially continuous modulation (SCMo). For efficient pixel-space attention, we introduce Spatial-Channel Compaction (SCC) to jointly reduce spatial tokens and channel dimensions. We further propose Multi-Receptive-Field Pixel Embedding (MRPE) to provide neighborhood-aware pixel representations before prompting. Experiments demonstrate state-of-the-art performance on standard LLIE benchmarks, achieving the best PSNR, SSIM, and LPIPS on LOLv2-Real, with sharper details and more consistent textures. Code will be publicly available.
