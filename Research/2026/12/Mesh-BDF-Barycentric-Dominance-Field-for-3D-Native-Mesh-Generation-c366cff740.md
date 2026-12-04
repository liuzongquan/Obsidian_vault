---
title: "Mesh BDF: Barycentric Dominance Field for 3D Native Mesh Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.31777"
tags: ["Mesh BDF", "重主导场", "原生网格生成"]
---

# Mesh BDF: Barycentric Dominance Field for 3D Native Mesh Generation

提出定义在三角网格表面的连续重主导场BDF编码顶点连接关系，将其接入现有3D扩散管线而无需改架构，生成网格质量与规模优于自回归方法。

[阅读原文](https://arxiv.org/abs/2606.31777)

## 内容

arXiv:2606.31777v2 Announce Type: replace
Abstract: Autoregressive (AR) modeling has recently achieved remarkable progress in native 3D mesh generation, largely due to its natural ability to handle variable-length, discrete data structures. However, the inherent constraints of the AR paradigm severely restrict the generated meshes, leading to limited face counts, bounded vertex resolutions, and difficulties in supporting textures. To overcome these bottlenecks, we propose the Barycentric Dominance Field (BDF), a continuous representation defined on triangular mesh surfaces that elegantly encodes vertex topological connectivity. BDF bridges the fundamental gap between discrete mesh topology and continuous diffusion-based generative modeling by transforming connectivity into a continuous surface signal. As an intrinsic mesh property, BDF shares strong similarities with texture maps, enabling its seamless integration into existing 3D diffusion pipelines without requiring architectural modifications. Extensive experiments demonstrate that BDF empowers diffusion models to generate native meshes with significantly higher quality, greater scalability, and stronger robustness compared to state-of-the-art autoregressive methods.
