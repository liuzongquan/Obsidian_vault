---
title: "Any 3D Scene is Worth 1K Tokens: 3D-Grounded Representation for Scene Generation at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.11331"
tags: ["3D潜空间", "场景生成", "DiT"]
---

# Any 3D Scene is Worth 1K Tokens: 3D-Grounded Representation for Scene Generation at Scale

提出在3D基础模型派生的隐式3D潜空间中直接扩散建模，用约1K token生成3D一致场景。

[阅读原文](https://arxiv.org/abs/2604.11331)

## 内容

arXiv:2604.11331v2 Announce Type: replace
Abstract: Scene-level 3D generation has long been dominated by 2D multi-view or video diffusion models. Typically, these 2D-based approaches perform scene generation in a 2D latent space, which introduces two fundamental issues: (i) representing 3D scenes via 2D views leads to significant representation redundancy, and (ii) latent space rooted in 2D inherently limits the spatial consistency of the generated scenes. In this paper, we propose to perform 3D scene generation directly within a high-dimensional implicit 3D latent space derived from powerful 2D foundation models (e.g., DINOv2, SigLIP2, DA3). Then we tame diffusion transformers to perform diffusion modeling directly in the 3D latent space, enabling 3D-grounded scene generation. In our experiments, we not only demonstrate the advantages of our method over 2D-based approaches in terms of efficiency and spatial consistency, but also comprehensively analyze the impact of 3D latent representation on 3D scene generation performance. Furthermore, we validate the favorable scalability of our method with respect to representation and model capacity.
