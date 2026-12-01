---
title: "Image Diffusion Models Are Training-Free Pixel Art Generators If Constrained"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40102"
tags: ["PAPify", "像素艺术", "免训练约束"]
---

# Image Diffusion Models Are Training-Free Pixel Art Generators If Constrained

提出PAPify，在扩散去噪中投影到固定网格和调色板，免训练生成合规像素艺术。

[阅读原文](https://arxiv.org/abs/2611.40102)

## 内容

arXiv:2611.40102v1 Announce Type: new
Abstract: Pixel art uses a coarse grid and a limited color palette to depict recognizable objects with very few pixels. It remains widely used in video games, digital icons, embroidery, and bead mosaics. General-purpose diffusion models are, on the surface, good pixel art generators. They can reproduce pixel art conventions such as crisp outlines, simplified shading, and dithering. Also, unlike specialized models trained on narrow pixel art datasets, they can follow a wide range of prompt instructions. However, upon closer inspection, the generated pixel art fails to meet the basic requirements for grid alignment, grid size, and color palette that downstream applications depend on. In this work, we propose PAPify, a training-free method that constrains a diffusion model at inference time to meet these requirements. PAPify projects intermediate image predictions onto a fixed grid and palette during denoising, allowing the model to adapt the image to those constraints. Despite being simple, fast, and computationally efficient, PAPify achieves state-of-the-art performance compared with previous specialized pixelization and generation methods.
