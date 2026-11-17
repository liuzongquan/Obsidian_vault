---
title: "DeXplicit: Making Physical State Explicit in Dexterous Manipulation World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.30781"
tags: ["DeXplicit", "灵巧操作", "世界模型"]
---

# DeXplicit: Making Physical State Explicit in Dexterous Manipulation World Models

DeXplicit在度量3D空间显式预测物体运动再渲染，移动点误差降27%至40%，视频合成快57倍。

[阅读原文](https://arxiv.org/abs/2610.30781)

## 内容

arXiv:2610.30781v2 Announce Type: replace
Abstract: Before acting on an object, a robot needs to anticipate how its hand motion will change the physical world and what the resulting scene will look like. Existing approaches typically entangle action-conditioned dynamics, camera motion, and visual synthesis within a video generation model, or represent dynamics as point trajectories without explicit object structure. We introduce DeXplicit, a dexterous manipulation world model that predicts how the world evolves explicitly in metric 3D before rendering its visual consequences. Given an initial scene and a future hand trajectory, a lightweight 3D dynamics network predicts object-centric motion and deformation, providing structured and geometrically grounded future world states. These predictions guide video generation through appearance transport and geometric projection, allowing the renderer to focus on uncertain and newly visible content rather than implicitly learning object dynamics from pixels. To retain these controls in an efficient autoregressive generator, we develop a two-stage causal adaptation procedure: alignment of the transferred geometry, hand, and appearance conditions to a frozen few-step backbone, followed by on-policy distillation with a conditional video critic. The resulting model generates four-frame latent blocks with two denoising steps while conditioning on its generated history. Across HOT3D, OakInk2, and PhysTwin, DeXplicit reduces moved-point error by 27-40% relative to PointWorld and improves object IoU+ by 47% on HOT3D under a shared renderer. Causal-DeXplicit retains an object IoU+ of 0.490 while accelerating video synthesis by 57 times relative to our 14B bidirectional configuration.
