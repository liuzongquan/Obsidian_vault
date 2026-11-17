---
title: "TopSDF: Topological Signed Distance Field for High-Quality Triangle Mesh Extraction from 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18708"
tags: ["TopSDF", "3DGS", "网格提取"]
---

# TopSDF: Topological Signed Distance Field for High-Quality Triangle Mesh Extraction from 3D Gaussian Splatting

提出TopSDF把符号距离建模为多元高斯随机场，Mip-NeRF 360上PSNR提升0.86 dB，三角形纵横比0.37升至0.49。

[阅读原文](https://arxiv.org/abs/2611.18708)

## 内容

arXiv:2611.18708v1 Announce Type: new
Abstract: Recent advances in 3D Gaussian Splatting (3DGS) have demonstrated its effectiveness for photorealistic novel view synthesis. However, extracting clean, watertight, explicit surface meshes from 3DGS remains a critical challenge. Previous methods approximate geometry via discrete Marching Tetrahedra, where each grid vertex is assigned a single scalar signed distance value. At complex geometric boundaries and thin structures, this suboptimal parameterization forces severe compromises across shared vertices, causing gradient collisions and geometric frustration. Furthermore, existing optimization objectives neglect element shape conditioning, producing degenerate triangles. We introduce TopSDF, a framework that models the signed distance state as a multivariate Gaussian random field. By learning latent topological covariances across tetrahedral vertices, our formulation expands local degrees of freedom for SDF estimates, allowing the candidate mesh vertices to be placed flexibly along the bipolar edges in the tetrahedra as driven by such topological correlation. Concurrently, we directly integrate variational meshing energies into the joint optimization, coupled with an energy-driven Gaussian densification strategy to improve triangle mesh quality. Our experiments across Mip-NeRF 360, Tanks & Temples, and ScanNet++ show that TopSDF achieves state-of-the-art mesh-based novel view rendering (+0.86 dB PSNR on Mip-NeRF 360) and triangle-mesh quality (from 0.37 to 0.49 aspect ratio).
