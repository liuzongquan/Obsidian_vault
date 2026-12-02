---
title: "Inference-Time Search Using Side Information for Diffusion-Based Image Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.03352"
tags: ["扩散重建", "侧信息", "免训练"]
---

# Inference-Time Search Using Side Information for Diffusion-Based Image Reconstruction

提出免训练推理时搜索框架，将参考图、文本或MRI等侧信息注入扩散逆问题求解器。

[阅读原文](https://arxiv.org/abs/2510.03352)

## 内容

arXiv:2510.03352v4 Announce Type: replace-cross
Abstract: Diffusion models have been used as priors for solving inverse problems. However, existing approaches typically overlook side information that could significantly improve reconstruction quality, especially in severely ill-posed settings. In this work, we propose a novel framework that incorporates side information into existing diffusion-based inverse problem solvers via inference-time search, in a plug-and-play, training-free manner. Through extensive experiments across a range of inverse problems, including inpainting, super-resolution, and several deblurring tasks, and across multiple diffusion-based inverse problem solvers (DPS, DAPS, and MPGD), we show that augmenting each solver with our framework consistently improves the quality of the reconstructions over the corresponding original method. To demonstrate the generality of our approach, we consider diverse forms of side information, including reference images, textual descriptions, and anatomical MRI scans. Code is available at https://github.com/mhdfb/sideinfo-search-reconstruction.
