---
title: "QUADify: Extracting Meshes with Pixel-level Details and Materials from Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00535"
tags: ["QUADify", "四边形网格", "逆向渲染"]
---

# QUADify: Extracting Meshes with Pixel-level Details and Materials from Images

提出可微重网格目标从图像提取四边形为主的网格，并联合位移、材质与光照分解，兼容专业渲染器与游戏引擎。

[阅读原文](https://arxiv.org/abs/2612.00535)

## 内容

arXiv:2612.00535v1 Announce Type: new
Abstract: Despite exciting progress in automatic 3D reconstruction from images, excessive and irregular triangular faces in the resulting meshes still constitute a significant challenge when it comes to adoption in practical artist workflows. Therefore, we propose a method to extract regular quad-dominant meshes from posed images. More specifically, we generate a high-quality 3D model through decomposition into an easily editable quad-dominant mesh with pixel-level details such as displacement, materials, and lighting. To enable end-to-end learning of shape and quad topology, we QUADify a neural implicit representation using our novel differentiable re-meshing objective. Distinct from previous work, our method exploits artifact-free Catmull-Clark subdivision combined with vertex displacement to extract pixel-level details linked to the base geometry. Finally, we apply differentiable rendering techniques for material and lighting decomposition to optimize for image reconstruction. Our experiments show the benefits of end-to-end re-meshing and that our method yields state-of-the-art geometric accuracy while providing lightweight meshes with displacements and textures that are directly compatible with professional renderers and game engines.
