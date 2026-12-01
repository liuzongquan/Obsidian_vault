---
title: "ViewCache: Training-Free Acceleration of Multi-View Texture Diffusion via Adaptive View Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.13255"
tags: ["ViewCache", "多视图扩散", "免训练加速"]
---

# ViewCache: Training-Free Acceleration of Multi-View Texture Diffusion via Adaptive View Selection

提出免训练的视图级缓存加速ViewCache，按重要性选择每个去噪步评估的视图数，Hunyuan3D-2.1上提速2.72倍。

[阅读原文](https://arxiv.org/abs/2608.13255)

## 内容

arXiv:2608.13255v2 Announce Type: replace-cross
Abstract: Multi-view diffusion produces high-quality textures for 3D assets, but every denoising step evaluates the network on all views, which makes generation slow. Existing training-free accelerators treat the views of a step as a whole, so a step is skipped or approximated for all views together. We observe that the view level offers a finer unit. Within a step, the views differ in how much they change, and views that show the same surface are similar there. Based on these observations, we propose ViewCache, a training-free accelerator that scores the importance of each view and selects any number of views to evaluate at each step, from none to all, under a synchronization constraint. The remaining views are restored without evaluating the network. On four multi-view texturing backbones, ViewCache achieves a better trade-off between speedup and fidelity than six state-of-the-art training-free accelerators. Within the same fidelity budget, it reaches $2.72\times$ against $2.21\times$ on Hunyuan3D-2.1 and $4.47\times$ against $3.65\times$ on MV-Adapter. It can also be combined with step-level accelerators, which makes them both faster and closer to the original model.
