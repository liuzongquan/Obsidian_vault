---
title: "TrajCFG: Token-Wise Classifier-Free Guidance via Denoising Trajectory Feedback"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14153"
tags: ["TrajCFG", "无分类器引导", "token级"]
---

# TrajCFG: Token-Wise Classifier-Free Guidance via Denoising Trajectory Feedback

提出免训练TrajCFG，依据去噪轨迹方向变化做token级引导尺度分配，VBench总分提升0.30-0.75。

[阅读原文](https://arxiv.org/abs/2610.14153)

## 内容

arXiv:2610.14153v2 Announce Type: replace
Abstract: Classifier-free guidance (CFG) typically applies a shared scale to all latent tokens, although their velocity predictions evolve differently during sampling. We introduce Trajectory-Adaptive Classifier-Free Guidance (TrajCFG), a training-free method for flow-matching models that adapts token-wise guidance using historical changes in guided velocity direction. TrajCFG maps this feedback to bounded scales, assigning stronger guidance to larger directional changes and weaker guidance to more consistent directions. It combines adjacent-step and interval-normalized longer-span feedback, reusing standard CFG predictions without additional model evaluations. Controlled diagnostics and ablations examine the roles of directional feedback, token-wise allocation, and history-span fusion. Experiments on text-to-video, image-to-video, text-to-audio-video, text-to-image, and image-to-3D generation show improvements over base samplers across multiple backbones. For text-to-video generation, TrajCFG improves VBench Total scores by 0.30-0.75 points over the strongest evaluated baseline on each of three backbones. These results support historical directional feedback as a broadly applicable signal for fine-grained guidance allocation. The project page is available at https://jyliu-98.github.io/trajcfg-project-page/.
