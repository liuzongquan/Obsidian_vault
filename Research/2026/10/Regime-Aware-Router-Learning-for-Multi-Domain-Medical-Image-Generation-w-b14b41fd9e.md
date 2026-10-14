---
title: "Regime-Aware Router Learning for Multi-Domain Medical Image Generation with Diffusion Experts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16082"
tags: ["路由学习", "医学图像生成", "扩散专家"]
---

# Regime-Aware Router Learning for Multi-Domain Medical Image Generation with Diffusion Experts

研究多域医学图像扩散专家路由学习，Anchor-Delta策略优于Server-Only。

[阅读原文](https://arxiv.org/abs/2610.16082)

## 内容

arXiv:2610.16082v1 Announce Type: new
Abstract: Heterogeneous medical image data motivate domain-specialized diffusion experts, but expert specialization alone does not determine how their predictions should be combined during sampling. Learning a global router is particularly challenging when the server has limited, potentially unrepresentative images. We study two router-learning strategies for a fixed expert pool. Server-Only learns input- and timestep-dependent expert assignments from server images with component labels. Anchor-Delta (AD) uses the same images and frozen experts to obtain additional evidence from denoising losses. It distills targets that combine this evidence with the current router's assignments, while a proxy gate controls a subsequent refinement step. Component labels describe data origin; expert losses measure empirical prediction performance. We evaluate these distinct signals through routing analyses and paired medical image generation. An AD-trained router improves generation metrics over Server-Only in a heterogeneous four-domain setting, and a separate server-data study shows gains in held-out routing over a corrected-routing comparator. Additional paired evaluations show that the effect of inference-time evidence mixing varies across benchmarks. These findings establish server-data availability and expert performance as distinct considerations in learning routers for multi-domain diffusion models.
