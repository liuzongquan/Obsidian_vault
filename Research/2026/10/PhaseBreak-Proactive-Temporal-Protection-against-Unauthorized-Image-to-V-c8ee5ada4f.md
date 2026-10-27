---
title: "PhaseBreak: Proactive Temporal Protection against Unauthorized Image-to-Video Animation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33070"
tags: ["PhaseBreak", "防I2V动画", "频谱重定时"]
---

# PhaseBreak: Proactive Temporal Protection against Unauthorized Image-to-Video Animation

PhaseBreak在图像发布前施加受限扰动，以主体感知掩码在真实时间轴上重排去噪特征相位，从而削弱I2V模型的稳定运动生成。

[阅读原文](https://arxiv.org/abs/2610.33070)

## 内容

arXiv:2610.33070v1 Announce Type: new
Abstract: Image-to-Video (I2V) diffusion models can animate a single portrait or photograph, enabling shared images to be repurposed for motion synthesis without the subject's authorization. We study proactive visual protection against such use: before an image is released, its owner applies a bounded perturbation that preserves the sharing workflow but disrupts downstream motion generation. Existing spectral disruption objectives globally attenuate temporal representations and therefore provide limited control over subtle or spatially localized motion. Our key idea is that generated dynamics depend not only on temporal feature strength, but also on the order in which feature events occur. We propose PhaseBreak, a white-box spectral retiming protection method that matches intermediate denoiser features to a constrained temporal rearrangement of their clean counterparts. PhaseBreak operates along the true temporal axis and uses a subject-aware mask to confine the protective perturbation to the depicted subject. Evaluations on Stable Video Diffusion and DynamiCrafter show that protected images induce greater short-term motion variation and lower temporal regularity, impeding stable motion customization from the released image.
