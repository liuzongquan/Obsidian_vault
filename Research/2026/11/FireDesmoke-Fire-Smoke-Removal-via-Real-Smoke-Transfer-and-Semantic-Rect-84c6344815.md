---
title: "FireDesmoke: Fire Smoke Removal via Real Smoke Transfer and Semantic Rectification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30057"
tags: ["FireDesmoke", "火场烟雾", "图像复原"]
---

# FireDesmoke: Fire Smoke Removal via Real Smoke Transfer and Semantic Rectification

FireDesmoke用真实烟雾迁移与语义校正复原火场图像，浓烟PSNR提升3.73 dB且减少幻觉。

[阅读原文](https://arxiv.org/abs/2611.30057)

## 内容

arXiv:2611.30057v1 Announce Type: new
Abstract: Fire smoke removal must restore dense and medium smoke regions while preserving the clear (smoke-free) content. Existing methods either leave the smoke or alter the visible content, and generative models may hallucinate people or remove flames. Real fire smoke is spatially local: the degradation and its corruption of semantic features are both concentrated in the smoke regions. We propose FireDesmoke, built on this locality: Real Smoke Transfer calibrates smoke fields on real-fire recordings and transfers their spatial layout onto clean images to synthesize training pairs, and Semantic Rectification uses pixel features to rectify the tokens of a frozen foundation encoder where smoke corrupts them. With matched training budgets, replacing the transferred pairs with SmokeBench pairs lowers dense-smoke PSNR by 0.74 dB, and removing Semantic Rectification leaves clear regions 1.31 dB below the input. On what is, to the best of our knowledge, the first paired dataset of real fire smoke for image restoration, with 1,500 test frames from a held-out viewpoint, FireDesmoke improves dense- and medium-smoke PSNR by 3.73 and 2.63 dB while keeping clear regions at the input level (+0.41 dB); no other compared method gains at least 1 dB in dense smoke without lowering clear-region PSNR, and no hallucinated person is found in its outputs. It achieves state-of-the-art overall results on this benchmark and, trained on SmokeBench, the highest PSNR with the second-best SSIM and LPIPS.
