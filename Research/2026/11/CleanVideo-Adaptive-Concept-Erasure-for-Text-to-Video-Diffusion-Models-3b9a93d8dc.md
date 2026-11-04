---
title: "CleanVideo: Adaptive Concept Erasure for Text-to-Video Diffusion Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.20267"
tags: ["CleanVideo", "概念擦除", "文生视频"]
---

# CleanVideo: Adaptive Concept Erasure for Text-to-Video Diffusion Models

提出三模态门控的低维子空间干预实现视频概念擦除，在三种视频扩散模型上保持画质与时序一致性。

[阅读原文](https://arxiv.org/abs/2609.20267)

## 内容

arXiv:2609.20267v2 Announce Type: replace-cross
Abstract: Concept erasure aims to selectively eliminate undesired visual semantics from pre-trained generative models without compromising their general utility. Extending concept erasure from images to video is nontrivial. Target concepts emerge gradually and vary across frames and denoising steps. As a result, fixed interventions may miss the target or introduce blurring, jitter, and content distortion. We propose CleanVideo, a selective erasure framework that performs low-dimensional subspace intervention controlled by a tri-modal gating mechanism. By jointly processing spatiotemporal visual features, timestep signals, and textual semantics, CleanVideo determines where, when, and whether to intervene, steering erased content toward natural surrogate concepts when such surrogates can be clearly defined while preserving non-target content. Experiments on three video diffusion models show that CleanVideo effectively erases target concepts while maintaining visual fidelity and temporal coherence, outperforming existing baselines under frame-level and video-level evaluations and under concept-recovery attacks when the protected pipeline remains intact.
