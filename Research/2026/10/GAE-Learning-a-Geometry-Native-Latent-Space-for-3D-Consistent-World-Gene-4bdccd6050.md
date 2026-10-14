---
title: "GAE: Learning a Geometry-Native Latent Space for 3D-Consistent World Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.24981"
tags: ["GAE", "几何原生潜空间", "3D一致性"]
---

# GAE: Learning a Geometry-Native Latent Space for 3D-Consistent World Generation

提出几何原生自编码器GAE，用其潜空间替换生成器潜变量，FVD最多降23.1%。

[阅读原文](https://arxiv.org/abs/2609.24981)

## 内容

arXiv:2609.24981v3 Announce Type: replace
Abstract: We present a compact geometry-native latent space as a shared foundation for perception and generation. Visual generators can produce photorealistic frames without preserving a consistent 3D scene. We argue that this is not only a modeling problem but also a representation problem: generators typically evolve appearance-centric latents, while perception models recover geometry in a semantically rich space that encodes cross-view structure. Rather than adding geometry as another output, we reparameterize a geometry foundation model's features into a compact latent space for generation. We realize this shift with the geometry-native autoencoder (GAE), whose latent is jointly decodable to appearance, depth, cameras, and point maps. With this state, a standard conditional flow supports diverse generation tasks. In controlled comparisons that hold the generator and training protocol fixed, replacing the latent with GAE improves both visual quality and independently measured 3D coherence: FVD falls by $12.7\%$ and $23.1\%$ on RealEstate10K and DL3DV, and camera-trajectory error is halved on RealEstate10K. Together, these results show that the latent space is central to geometry-consistent generation and can serve as a shared interface between perception and generation.
