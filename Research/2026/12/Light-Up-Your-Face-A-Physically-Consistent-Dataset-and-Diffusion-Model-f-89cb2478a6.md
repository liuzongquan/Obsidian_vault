---
title: "Light Up Your Face: A Physically Consistent Dataset and Diffusion Model for Face Fill-Light Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04300"
tags: ["面部补光", "扩散模型", "LYF-160K"]
---

# Light Up Your Face: A Physically Consistent Dataset and Diffusion Model for Face Fill-Light Enhancement

发布LYF-160K物理一致的人脸补光配对数据集，并提出物理感知光照提示与单步补光扩散模型FiLitDiff，保持背景光照。

[阅读原文](https://arxiv.org/abs/2602.04300)

## 内容

arXiv:2602.04300v2 Announce Type: replace
Abstract: Face fill-light enhancement (FFE) brightens underexposed faces by adding virtual fill light while keeping the original scene illumination and background unchanged. Most face relighting methods aim to reshape overall lighting, which can suppress the input illumination or modify the entire scene, leading to foreground-background inconsistency and mismatching practical FFE needs. To support scalable learning, we introduce LightYourFace-160K (LYF-160K), a large-scale paired dataset built with a physically consistent renderer that injects a disk-shaped area fill light controlled by six disentangled factors, producing 160K before-and-after pairs. We first pretrain a physics-aware lighting prompt (PALP) that embeds the 6D parameters into conditioning tokens, using an auxiliary planar-light reconstruction objective. Building on a pretrained diffusion backbone, we then train a fill-light diffusion (FiLitDiff), an efficient one-step model conditioned on physically grounded lighting codes, enabling controllable and high-fidelity fill lighting at low computational cost. Experiments on held-out paired sets demonstrate strong perceptual quality and competitive full-reference metrics, while better preserving background illumination. The dataset and model will be at https://github.com/gobunu/Light-Up-Your-Face.
