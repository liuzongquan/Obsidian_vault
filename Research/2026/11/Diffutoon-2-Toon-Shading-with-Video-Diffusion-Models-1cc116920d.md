---
title: "Diffutoon-2: Toon Shading with Video Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30945"
tags: ["Diffutoon-2", "卡通渲染", "视频扩散"]
---

# Diffutoon-2: Toon Shading with Video Diffusion Models

提出Diffutoon-2视频扩散卡通渲染框架，通过动画重建学习，无需跨域训练对或外部风格参考。

[阅读原文](https://arxiv.org/abs/2611.30945)

## 内容

arXiv:2611.30945v1 Announce Type: new
Abstract: Toon shading renders objects with a flat, stylized appearance. Diffusion models open a new route to this task by transforming photorealistic videos into an anime style. However, existing approaches often rely on curated source and style training pairs or additional visual references. Diffutoon avoids these requirements through structure guidance and colorization, but builds on an image diffusion backbone with short-window motion modules and repeated overlapping-window denoising. We present Diffutoon-2, a video diffusion framework that learns toon shading through animation reconstruction. Two complementary modules independently reconstruct animation clips from outlines and blurred colors, with the video backbone frozen. At inference, the modules jointly guide generation using the same types of conditions extracted from photorealistic footage, requiring neither cross-domain training pairs nor external style references. Extensive experiments demonstrate that Diffutoon-2 outperforms both general-purpose and domain-specific baselines, across quantitative metrics and human evaluation.
