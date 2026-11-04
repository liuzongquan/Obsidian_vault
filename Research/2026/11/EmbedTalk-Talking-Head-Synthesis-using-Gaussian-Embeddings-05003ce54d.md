---
title: "EmbedTalk: Talking Head Synthesis using Gaussian Embeddings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.07604"
tags: ["EmbedTalk", "高斯嵌入", "说话头合成"]
---

# EmbedTalk: Talking Head Synthesis using Gaussian Embeddings

用逐高斯嵌入替代tri-plane，说话头合成质量提升，笔记本GPU达60+FPS。

[阅读原文](https://arxiv.org/abs/2603.07604)

## 内容

arXiv:2603.07604v3 Announce Type: replace
Abstract: Deformable 3D Gaussian Splatting (3DGS) has emerged as a popular method for real-time talking head synthesis, offering high-quality renderings at low latency. Tri-planes are a common choice for encoding Gaussians prior to deformation since they provide a compact and continuous representation. However, tri-plane encodings are limited by grid resolution and approximation errors introduced by projecting 3D volumetric fields onto 2D subspaces. Recent work has demonstrated the effectiveness of per-Gaussian embeddings for driving temporal deformations in 4D scene reconstruction. We introduce EmbedTalk, which leverages these embeddings to model speech-driven facial deformations for talking head synthesis. Comprehensive experiments show that EmbedTalk improves rendering quality, lip synchronisation, and motion consistency over previous 3DGS-based methods, while remaining competitive with state-of-the-art generative models. Replacing tri-plane features with embeddings also yields significantly more compact models that achieve 60+ FPS on a laptop GPU (RTX 2060 6 GB). Code and further details are available at https://arpita2512.github.io/EmbedTalk/
