---
title: "CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37217"
tags: ["CH-Cache", "扩散加速", "特征缓存"]
---

# CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration

提出CH-Cache，用Chebyshev-Hermite双基预测和视界感知融合，实现免训练扩散模型加速。

[阅读原文](https://arxiv.org/abs/2611.37217)

## 内容

arXiv:2611.37217v1 Announce Type: new
Abstract: Diffusion Transformers (DiTs) achieve high-quality image generation but incur substantial computational costs due to repeated network evaluations. Feature caching reduces this cost by reusing or forecasting intermediate features across denoising steps. However, existing forecasting methods often rely on individual predictors or fixed approximation strategies, overlooking the varying reliability of different forecasters across prediction horizons and denoising stages. Even methods employing multiple forecasters, such as RACER, primarily exploit their disagreement to regulate trust in a base prediction and trigger cache refreshes, rather than combining their complementary predictions. To address these limitations, we propose Chebyshev-Hermite Cache (CH-Cache), a training-free framework with three key components: (1) Dual-basis feature forecasting, which combines Chebyshev and Hermite predictors to exploit their complementary approximation capabilities; (2) Horizon-aware adaptive fusion, which leverages relative prediction errors observed at existing Full steps to update fusion weights across nearby prediction horizons, enabling online reliability adaptation without additional network evaluations; and (3) Disagreement-guided budgeted refresh, which uses intermediate-layer predictor disagreement to guide adaptive cache refreshing, together with a refresh-and-repay mechanism that preserves the prescribed computation budget. Experiments on FLUX.1-dev and Stable Diffusion 3.5-Large across five computation budgets demonstrate the effectiveness of our framework. On FLUX.1-dev, our method improves PSNR by 0.57 dB (2.6\%) over RACER at NFE$=10$. On SD3.5-Large, it achieves average PSNR gains of 6.29 dB (63.8\%) and 5.85 dB (56.8\%) over TaylorSeer and HiCache, respectively.
