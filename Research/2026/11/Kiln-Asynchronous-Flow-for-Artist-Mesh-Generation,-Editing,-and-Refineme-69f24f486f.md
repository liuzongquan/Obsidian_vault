---
title: "Kiln: Asynchronous Flow for Artist Mesh Generation, Editing, and Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37349"
tags: ["Kiln", "网格生成", "异步流匹配"]
---

# Kiln: Asynchronous Flow for Artist Mesh Generation, Editing, and Refinement

提出Kiln形状条件网格生成框架，用空间可寻址网格VAE和异步流匹配支持局部编辑与拓扑细化。

[阅读原文](https://arxiv.org/abs/2611.37349)

## 内容

arXiv:2611.37349v1 Announce Type: new
Abstract: Recent advances in artist-style mesh generation have demonstrated the potential of diffusion models built on continuous mesh representations. Despite this progress, preserving topological integrity while enabling local editing and explicit complexity control remains challenging: existing methods frequently suffer from fragmented surfaces or holes, and offer limited support for localized revisions. In this paper, we present Kiln, a shape-conditioned framework for mesh generation, editing, and refinement. Specifically, Kiln introduces a spatially addressable mesh variational autoencoder (VAE) that binds vertex latents to 3D anchors, paired with an asynchronous flow matching model that selectively updates target states while keeping the rest fixed. This design enables seamless local editing, topology refinement, and explicit control over vertex count within a unified architecture supporting both triangle and quad meshes. Extensive experiments demonstrate that Kiln achieves competitive geometric fidelity and superior topological quality across both triangle and quad mesh generation tasks, while showcasing strong capabilities in local editing and topology refinement.
