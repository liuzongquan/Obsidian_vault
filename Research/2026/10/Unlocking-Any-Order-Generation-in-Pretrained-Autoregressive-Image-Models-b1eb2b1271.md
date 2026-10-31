---
title: "Unlocking Any-Order Generation in Pretrained Autoregressive Image Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39293"
tags: ["任意顺序", "自回归", "图像修补"]
---

# Unlocking Any-Order Generation in Pretrained Autoregressive Image Models

提出适配预训练自回归图像模型的任意顺序生成方法，支持修补与外扩。

[阅读原文](https://arxiv.org/abs/2610.39293)

## 内容

arXiv:2610.39293v1 Announce Type: new
Abstract: Autoregressive (AR) image generators are powerful in principle but inflexible in practice: training with a fixed raster-scan order hardcodes a single factorization of the image distribution into the model, leaving it unable to inpaint, outpaint, or edit at inference time. Existing solutions, including the modern discrete-diffusion family, train from scratch on a mixture of token orderings, paying roughly 3x the compute of standard raster-scan training; discrete diffusion further sacrifices compatibility with the AR inference ecosystem (KV caching, vLLM) by construction. We argue that this cost is unnecessary. A pretrained raster-scan AR model has already learned the joint distribution over image tokens; what it lacks is not knowledge but the ability to express that knowledge through non-sequential conditional pathways. We propose a recipe for adapting pretrained raster-scan models into any-order generators using two components: future-aware positional embeddings that resolve a target-position identifiability problem at negligible overhead, and an ordering curriculum that traces a stable optimization path from the pretrained solution to a good any-order basin. Applied to four base models across two architectures and two scales (LlamaGen-L/XL, RAR-L/XL), the recipe substantially outperforms MaskGIT on ImageNet inpainting (FID 6.21 vs. 10.44) and outpainting, is competitive with MAR-L, trades a 1.2-1.9 increase in class-conditional FID for this flexibility, and costs 13-33% additional compute beyond pretraining, while leaving the standard AR inference stack untouched. Inpainting, outpainting, and editing, our results suggest, need not be added to autoregressive image models. They can be unlocked from the ones that exist. Code is available at https://github.com/Ordered-AR/unlockedadaptation.
