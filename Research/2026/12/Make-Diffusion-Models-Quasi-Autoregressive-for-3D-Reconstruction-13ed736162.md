---
title: "Make Diffusion Models Quasi-Autoregressive for 3D Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01566"
tags: ["MADAR", "多视图扩散", "3D重建"]
---

# Make Diffusion Models Quasi-Autoregressive for 3D Reconstruction

提出准自回归微调方案MADAR，将多视图扩散模型最大角度外推距离减半并抑制跨阶段误差累积。

[阅读原文](https://arxiv.org/abs/2612.01566)

## 内容

arXiv:2612.01566v1 Announce Type: cross
Abstract: Multi-view diffusion models generate images from a single reference view for 3D reconstruction, yet their one-shot parallel generation paradigm forces extrapolation up to 180$^\circ$, causing geometric consistency to degrade sharply at large angular distances. Autoregressive methods alleviate this by conditioning on nearby views but introduce unbounded error accumulation. We propose MADAR (MAke Diffusion models quasi-Autoregressive for 3D Reconstruction), a lightweight and general fine-tuning scheme that adapts conventional multi-view diffusion models into a two-stage quasi-autoregressive generation paradigm. Through five transferable components---a four-mode mixed training curriculum, general LoRA architecture adaptation, pixel-level reference pathway expansion, dual camera pose injection (absolute and relative), and a cross-stage feature bridge---MADAR halves the maximum angular extrapolation distance, enabling each generation step to rely on nearby reference frames while suppressing cross-stage error accumulation through feature-space structural priors. Experiments on V3D, Zero123++, and SyncDreamer demonstrate consistent improvements in both 2D multi-view quality and downstream 3D reconstruction, with MEt3R metric analysis confirming substantially enhanced cross-view consistency, particularly at distant angular ranges.
