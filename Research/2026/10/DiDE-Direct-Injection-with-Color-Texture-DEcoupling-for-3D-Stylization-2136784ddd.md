---
title: "DiDE:Direct Injection with Color-Texture DEcoupling for 3D Stylization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02044"
tags: ["DiDE", "3D风格化", "颜色纹理解耦"]
---

# DiDE:Direct Injection with Color-Texture DEcoupling for 3D Stylization

免训练框架通过通道划分让颜色与纹理走独立分支，实现3D资产颜色与纹理的独立可控迁移。

[阅读原文](https://arxiv.org/abs/2610.02044)

## 内容

arXiv:2610.02044v3 Announce Type: replace
Abstract: Recent advances in rectified flow-based image-to-3D generative models have enabled high-fidelity 3D asset generation. Building on this, a growing line of work has exploited these strong 3D priors for training-free stylization, transferring visual attributes from a reference image onto a generated 3D asset. However, existing methods enforce an all-or-nothing paradigm: color and texture are transferred jointly, with no mechanism to control them independently -- a limitation we formalize as Disentangled 3D Stylization(Disen3D). To address this, we propose DiDE, the first training-free framework for Disen3D. Key to our approach is the observation that the structured latent space of image-to-3D models is overcomplete with respect to texture: texture information occupies only a small subset of the style-significant channels, leaving a free subspace available for independent color encoding. DiDE exploits this via a channel partition mechanism that processes a content image, a texture reference, and a color reference through dedicated branches and composes both style signals interference-free at every self-attention layer, preserving content geometry throughout. Experiments on Disen3D-Bench, our newly collected multi-reference benchmark, show that DiDE consistently outperforms 2D and 3D stylization baselines in color fidelity, texture transfer, and content preservation.
