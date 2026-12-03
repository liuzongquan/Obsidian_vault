---
title: "Skip Now, Correct Later: Hindsight Integration for Step-Skipping Diffusion Caching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02624"
tags: ["HINT", "扩散缓存", "步跳过"]
---

# Skip Now, Correct Later: Hindsight Integration for Step-Skipping Diffusion Caching

论文提出免训练的事后整合HINT与缓存方法HintCache，在八种图像视频模型上最多降低77%的LPIPS偏差并提速至7倍。

[阅读原文](https://arxiv.org/abs/2612.02624)

## 内容

arXiv:2612.02624v1 Announce Type: new
Abstract: Diffusion models underpin state-of-the-art image and video generation, but their iterative sampling remains expensive. Many caching methods offset the cost of repeated network evaluations by reusing or skipping network outputs, at the price of error that accumulates and samples that drift from their uncached counterparts. We show that the network outputs already computed during sampling can also correct much of this drift, by re-integrating the skipped steps once the next output arrives. We call this hindsight integration (HINT), a training-free correction that plugs into any step-skipping caching method and adds at most 1.4% to generation time. Building on HINT, we introduce HintCache, a caching method that uses the correction to skip more network evaluations, with one tunable hyperparameter and no per-model calibration. On eight image and video models under Euler and multistep solvers, HINT improves each of seven existing caching methods on LPIPS, PSNR and SSIM, reducing LPIPS distance to uncached outputs by up to 77%. HintCache outperforms all seven, with a median 1.5 to 7.2x lower LPIPS at the same speed-up, and runs up to 7x faster than uncached sampling.
