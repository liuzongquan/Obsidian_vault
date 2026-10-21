---
title: "CityPaint: A Free Lunch from 2D Diffusion for City-Scale 3D Texturing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27564"
tags: ["CityPaint", "3D纹理", "扩散模型"]
---

# CityPaint: A Free Lunch from 2D Diffusion for City-Scale 3D Texturing

提出CityPaint，利用2D扩散模型与几何先验生成城市级一致3D纹理，无需城市级3D训练数据。

[阅读原文](https://arxiv.org/abs/2610.27564)

## 内容

arXiv:2610.27564v1 Announce Type: cross
Abstract: Generating high-fidelity, city-scale 3D environments plays a crucial role in applications such as virtual reality, gaming, and urban digital twins. However, the scarcity of real-world city-scale 3D training data forces existing methods to either stitch independently generated assets or learn from synthetic urban corpora, often sacrificing realism and global consistency. In contrast, 2D image data and their corresponding generative models are abundant and encode rich visual priors. To bridge this gap, we propose CityPaint, a novel framework that leverages 2D diffusion models to generate globally consistent city-scale 3D textures without relying on city-scale 3D training data. Specifically, CityPaint integrates geometric priors with the generative power of 2D diffusion models, introducing a robust top-$K$ camera baking strategy for iterative texture projection. To address the artifacts of 2D-to-3D projection, we further propose a decoupled refinement mechanism that separately optimizes terrain and building textures. Extensive experiments show that CityPaint produces globally coherent textures with fine local details and achieves favorable results against strong baselines in both visual quality and cross-view consistency.
