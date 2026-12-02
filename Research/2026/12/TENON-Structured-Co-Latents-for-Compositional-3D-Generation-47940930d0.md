---
title: "TENON: Structured Co-Latents for Compositional 3D Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00147"
tags: ["TENON", "部件级3D", "共潜变量"]
---

# TENON: Structured Co-Latents for Compositional 3D Generation

TENON用联合编码几何与部件归属的结构化共潜变量，从单图或部分点云生成带部件分离的3D资产。

[阅读原文](https://arxiv.org/abs/2612.00147)

## 内容

arXiv:2612.00147v1 Announce Type: new
Abstract: Modern 3D generative models synthesize high-fidelity shapes but typically produce monolithic meshes without explicit part structure. We present TENON, which generates 3D assets with separate parts from a single image or a partial point cloud. Our method uses a structured co-latent representation that jointly encodes geometry and part membership. The decoder reconstructs geometry and predicts a continuous part embedding at each active voxel. An intra-object contrastive objective supervises the embeddings independently of how the parts are numbered. Conditional flow models learn to generate this co-latent from the input observation. Clustering the embeddings partitions the generated surface into parts, allowing the decomposition granularity to be chosen afterward without regenerating the geometry. On our two main benchmarks, our method achieves higher segmentation accuracy than the class-agnostic segmenters and generates more faithful shapes and parts from a single image than the evaluated 3D part generators.
